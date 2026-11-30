# Roteador FreeBSD na Raspberry Pi

**Trabalho 02 · Camada de Rede: NAT, DHCP e DNAT**
Fundamentos de Redes de Computadores · UnB Gama · Prof. Tiago Alves

| Participante | Matrícula |
| --- | --- |
| Caio Soares de Andrade | 232014638 |
| Vitor Feijó Leonardo | 221008516 |
| Lucas Machado Peres Ricarte | 232014093 |
| Pedro Felipe Silva Vargas | 231039178 |

Uma Raspberry Pi com duas interfaces de rede faz o papel de roteador entre a rede de acesso do laboratório (WAN) e uma rede privada criada por nós (LAN). Ela entrega endereços na LAN (DHCP), traduz o endereço de quem sai (NAT) e encaminha a porta 80 da WAN para um host da LAN (DNAT).

![Topologia](img/topologia.svg)

## 1. Resumo

| Item | Valor |
| --- | --- |
| Sistema operacional | FreeBSD 15.1-RELEASE arm64, imagem oficial para Raspberry Pi |
| Hardware | Raspberry Pi 3B+ e um adaptador USB-Ethernet TP-Link |
| Aplicações | `pf`: NAT, DNAT e filtro; `dnsmasq`: DHCP; `sshd`: acesso remoto |
| WAN `ue0` | IP da rede de acesso 192.168.X.0/24, recebido por DHCP |
| LAN `ue1` | 10.10.0.1/16, dentro da faixa privada 10.0.0.0/8 |
| DHCP na LAN | Faixa 10.10.0.100 a 10.10.0.200 e máquina de testes fixa em 10.10.0.10 |
| DNS entregue aos clientes | 164.41.101.4 e 164.41.101.11 |
| DNAT | `IP_DA_WAN:80` → `10.10.0.10:8080` |

## 2. Requisitos do enunciado

| Requisito | Onde está | Como verificar |
| --- | --- | --- |
| WAN com IP da rede de acesso | `rc.conf`: `ifconfig_ue0="DHCP"` | [5.1](#51-roteador) |
| LAN /16 em faixa privada | `rc.conf`: `ifconfig_ue1="inet 10.10.0.1/16"` | [5.1](#51-roteador) |
| DHCP para os clientes da LAN, com DNS | `dnsmasq.conf`: `dhcp-range`, `option:router`, `option:dns-server` | [5.2](#52-dhcp) |
| Máquina de testes sempre com o mesmo IP | `dnsmasq.conf`: `dhcp-host` | [5.2](#52-dhcp) |
| Leases conferidas em arquivo de log | `dnsmasq.conf`: `dhcp-leasefile`, `log-facility` | [5.2](#52-dhcp) |
| NAT: conectividade | `pf.conf`: regra `nat` | [5.3](#53-nat) |
| NAT: tradução de endereço | `pf.conf`: regra `nat` | [5.3](#53-nat) |
| NAT: isolamento de segmento | `pf.conf`: `block in on $ext_if all` | [5.3](#53-nat) |
| DNAT da porta 80 para a 8080, testado com netcat e telnet | `pf.conf`: `rdr` e `pass ... tagged DNAT` | [5.4](#54-dnat) |

## 3. Os três arquivos de configuração

A configuração foi feita em três arquivos. Nos três, `ue0` é a WAN e `ue1` é a LAN. O IP 10.10.0.1 aparece no `dnsmasq.conf` (reserva) e no `pf.conf` (alvo do DNAT).

| Arquivo | Destino na Pi | Validar a sintaxe |
| --- | --- | --- |
| [rc.conf](rc.conf) | `/etc/rc.conf` | `sh -n /etc/rc.conf` |
| [dnsmasq.conf](dnsmasq.conf) | `/usr/local/etc/dnsmasq.conf` | `dnsmasq --test` |
| [pf.conf](pf.conf) | `/etc/pf.conf` | `pfctl -nf /etc/pf.conf` |

### rc.conf: interfaces e serviços do boot

```sh
hostname="roteador"

ifconfig_ue0="DHCP"
ifconfig_ue1="inet 10.10.0.1/16"

gateway_enable="YES"

sshd_enable="YES"
dnsmasq_enable="YES"
pf_enable="YES"
pflog_enable="YES"

ntpd_enable="YES"
ntpd_sync_on_start="YES"
growfs_enable="YES"
powerd_enable="YES"
sendmail_enable="NONE"
```

- `ifconfig_ue0="DHCP"`: a WAN pede um IP à rede de acesso e recebe também a rota padrão.
- `ifconfig_ue1="inet 10.10.0.1/16"`: IP fixo da LAN, que é o gateway dos clientes.
- `gateway_enable="YES"`: liga o repasse de pacotes entre `ue0` e `ue1`. Sem essa linha, a Pi não funciona como roteador.
- `*_enable="YES"`: inicia no boot o SSH, o DHCP (`dnsmasq`), o firewall (`pf`) e o registro do firewall (`pflog`).
- As demais linhas são manutenção da Pi e não afetam a rede: hora pelo NTP, expansão do cartão, frequência da CPU e e-mail local desligado.

### dnsmasq.conf: DHCP da LAN

```ini
port=0
interface=ue1
dhcp-authoritative

dhcp-range=10.10.0.100,10.10.0.200,255.255.0.0,12h
dhcp-option=option:router,10.10.0.1
dhcp-option=option:dns-server,164.41.101.4,164.41.101.11

dhcp-host=18:4a:53:14:de:6d,maquina-teste,10.10.0.10

dhcp-leasefile=/var/db/dnsmasq.leases
log-dhcp
log-facility=/var/log/dnsmasq.log
```

- `port=0`, `interface=ue1` e `dhcp-authoritative`: o dnsmasq faz só DHCP (sem DNS), só na LAN, e se apresenta como o único servidor DHCP da rede.
- `dhcp-range`: faixa de 10.10.0.100 a 10.10.0.200, máscara /16 e concessão de 12 horas.
- `option:router` e `option:dns-server`: gateway (10.10.0.1) e DNS entregues aos clientes. Para usar o DNS do gateway da rede de acesso, troque por `option:dns-server,192.168.X.1`. Depois de mudar qualquer opção, reinicie o serviço com `service dnsmasq restart`. O cliente só recebe o valor novo quando renova o IP.
- `dhcp-host`: reserva por MAC. A máquina de testes sempre recebe 10.10.0.10, um endereço fora da faixa dinâmica.
- `dhcp-leasefile`, `log-dhcp` e `log-facility`: as concessões ficam em `/var/db/dnsmasq.leases`, e cada etapa do DHCP fica registrada em `/var/log/dnsmasq.log`.

### pf.conf: NAT, DNAT e filtro

```sh
ext_if = "ue0"
int_if = "ue1"
lan_net = "10.10.0.0/16"
servidor_lan = "10.10.0.10"

set skip on lo0

nat on $ext_if inet from $lan_net to any -> ($ext_if)
rdr on $ext_if inet proto tcp from any to ($ext_if) port 80 tag DNAT -> $servidor_lan port 8080

# block in quick log on $int_if inet proto icmp from $lan_net to ! $lan_net icmp-type echoreq

pass in on $int_if all
pass out on $int_if all

block in on $ext_if all
pass in on $ext_if inet proto udp from any port 67 to any port 68
pass in on $ext_if inet proto tcp from any to ($ext_if) port 22
pass in on $ext_if inet proto icmp from any to ($ext_if) icmp-type echoreq
pass in on $ext_if inet proto tcp tagged DNAT

pass out on $ext_if all
```

- **Macros:** as quatro primeiras linhas são apelidos usados no resto do arquivo. `set skip on lo0` deixa sem filtro o tráfego interno da própria Pi.
- **NAT** (`nat on $ext_if ... -> ($ext_if)`): todo pacote da LAN que sai pela WAN passa a ter como origem o IP da `ue0`. Os parênteses fazem a regra acompanhar esse IP, que vem por DHCP.
- **DNAT** (`rdr on $ext_if ... port 80 tag DNAT -> $servidor_lan port 8080`): uma conexão TCP na porta 80 da WAN é redirecionada para 10.10.0.10:8080, e o pacote recebe a marca `DNAT`.
- **LAN** (`pass in/out on $int_if all`): o tráfego da LAN passa livremente.
- **Isolamento** (`block in on $ext_if all`): nada entra pela WAN, exceto o que as linhas seguintes liberam. Passam a resposta do DHCP da rede de acesso, o SSH e o ping destinados à própria Pi, e os pacotes marcados pelo `rdr` (`tagged DNAT`). Um pacote enviado direto para 10.10.0.10, sem passar pelo DNAT, não tem a marca e é bloqueado.
- **Bloqueio de ping (opcional):** a linha comentada `# block in quick log ...` bloqueia o ping que sai da LAN para fora dela, enquanto o ping para a própria LAN (10.10.0.1) continua funcionando. Para ativá-la:
  1. Retire o `#` do início da linha.
  2. Copie o arquivo para `/etc/pf.conf` na Pi.
  3. Recarregue as regras com `pfctl -f /etc/pf.conf`.

  O `quick` faz a regra valer antes do `pass in on $int_if all`, e o `log` registra cada ping bloqueado.

## 4. Como implementar

1. **Sistema.** Grave a imagem `FreeBSD-15.1-RELEASE-arm64-aarch64-RPI.img.xz` no cartão microSD. Ligue o cabo da rede de acesso na porta RJ45 da Pi (`ue0`) e o adaptador TP-Link numa porta USB (`ue1`).
2. **Aplicação.** Na Pi, como root, instale o servidor DHCP:

   ```sh
   pkg install -y dnsmasq
   ```

3. **Arquivos.** Copie os três arquivos do computador para a Pi e coloque cada um no seu destino:

   ```sh
   scp rc.conf dnsmasq.conf pf.conf freebsd@IP_DA_PI:/tmp/      # no computador
   cp /tmp/rc.conf /tmp/pf.conf /etc/                          # na Pi, como root
   cp /tmp/dnsmasq.conf /usr/local/etc/
   ```

4. **Validar e reiniciar.** Na Pi, como root:

   ```sh
   sh -n /etc/rc.conf && kldload -n pf && pfctl -nf /etc/pf.conf && dnsmasq --test && shutdown -r now
   ```

   Cada comando confere um arquivo. Se algum falhar, a cadeia para e mostra a linha com erro. O `kldload` carrega o módulo do pf, de que o `pfctl` precisa para validar o arquivo.

## 5. Como validar

Os testes usam três máquinas:

- **Pi:** acessada por SSH, como root.
- **LAN:** a máquina de testes, ligada no TP-Link, com IP 10.10.0.10.
- **WAN:** outro computador na rede de acesso.

`IP_DA_WAN` é o IP que aparece em `ifconfig ue0` na Pi.

> No Windows, use `ncat -l -k 8080` (vem com o Nmap) no lugar de `nc -lk 8080`. O macOS não tem `telnet`: use `nc`. O firewall do host da LAN precisa liberar a porta 8080.

### 5.1 Roteador

**Prova:** a Pi tem um IP em cada rede e repassa pacotes entre elas.

Na **Pi**:

```sh
ifconfig ue0
ifconfig ue1
sysctl net.inet.ip.forwarding
```

**Esperado:**

- `ue0` com `inet 192.168.X.Y`;
- `ue1` com `inet 10.10.0.1 netmask 0xffff0000`;
- `net.inet.ip.forwarding: 1`.

### 5.2 DHCP

![As quatro etapas do DHCP](img/dhcp-4-etapas.svg)

**Prova:** o host da LAN recebe IP, gateway e DNS da Pi, sempre com o mesmo IP, e a concessão fica registrada.

1. Na **LAN**, conecte o cabo e veja a configuração recebida (`ifconfig`, ou `ipconfig /all` no Windows).
2. Na **Pi**, confira a concessão e o log:

   ```sh
   cat /var/db/dnsmasq.leases
   tail /var/log/dnsmasq.log
   ```

**Esperado:**

- O host tem IP 10.10.0.10, gateway 10.10.0.1 e DNS 164.41.101.4.
- O arquivo de leases tem uma linha com o MAC `18:4a:53:14:de:6d` e o IP `10.10.0.10`.
- O log registra `DHCPACK(ue1) 10.10.0.10 18:4a:53:14:de:6d maquina-teste`.

Se o host receber outro IP, o MAC dele não está na reserva. Copie o MAC da linha de leases para o `dhcp-host` e reinicie o dnsmasq.

### 5.3 NAT

![NAT no roteador](img/nat-traducao.svg)

**Conectividade.** Na **LAN**:

```sh
ping 8.8.8.8
nslookup www.freebsd.org
curl -I http://www.freebsd.org
```

**Esperado:** o ping responde, o nome é resolvido e o `curl` mostra `HTTP/1.1 301 Moved Permanently`.

**Tradução de endereço.** Na **Pi**, logo após o `curl`:

```sh
pfctl -s state | grep 10.10.0.10
```

**Esperado:** uma linha como `all tcp 192.168.X.Y:PORTA (10.10.0.10:PORTA) -> DESTINO:80`. O endereço entre parênteses é o original, da LAN. A conexão saiu para fora com o IP da WAN.

**Isolamento de segmento.** Com `nc -lk 8080` rodando na **LAN**, a **WAN** força uma rota para a LAN pela Pi e tenta alcançar o host diretamente:

```sh
sudo route add -net 10.10.0.0/16 IP_DA_WAN       # Linux: sudo ip route add 10.10.0.0/16 via IP_DA_WAN
nc -vz 10.10.0.10 8080
sudo route delete -net 10.10.0.0/16              # remove a rota de teste
```

**Esperado:** a conexão falha e nada chega ao servidor da LAN. O pacote não passou pelo DNAT, então não tem a marca, e a regra `block in on ue0 all` o descarta.

### 5.4 DNAT

![DNAT da porta 80 para a 8080](img/dnat.svg)

1. Na **LAN**, inicie o servidor TCP: `nc -lk 8080`.
2. Na **WAN**, conecte-se à porta 80 da Pi: `telnet IP_DA_WAN 80`.
3. Digite uma linha em cada lado. O texto aparece do outro lado.
4. Na **Pi**, veja a conexão:

   ```sh
   pfctl -s state | grep 8080
   ```

**Esperado:** uma linha como `all tcp 10.10.0.10:8080 (192.168.X.Y:80) <- 192.168.X.Z:PORTA`. A máquina da WAN se conectou à porta 80 da Pi, e quem atendeu foi 10.10.0.10:8080.

## 6. Limitações conhecidas

- **Apenas IPv4:** NAT, DHCP e filtro não tratam IPv6.
- **Vazão baixa:** as duas interfaces dividem o barramento USB 2.0 da Pi.
- **DNAT para um único destino:** só 10.10.0.10:8080, e só para quem chega pela WAN. Esse host precisa usar a Pi (10.10.0.1) como gateway para a resposta voltar traduzida.
- **Pi exposta na WAN:** SSH e ping para a própria Pi continuam liberados.
- **Nomes das interfaces:** `ue0` e `ue1` dependem da ordem em que o FreeBSD detecta as placas. Se aparecerem invertidas, troque os cabos.

---

Referências: [pf.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pf.conf&sektion=5) · [dnsmasq(8)](https://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) · [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) (endereços privados) · [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) (NAT)
