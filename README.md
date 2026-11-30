# Roteador FreeBSD na Raspberry Pi

**Trabalho 02 · Camada de Rede: NAT, DHCP e DNAT**
Fundamentos de Redes de Computadores · UnB Gama · Prof. Tiago Alves

Este projeto transforma uma Raspberry Pi com duas interfaces de rede em um roteador entre uma rede de acesso (WAN) e uma rede privada (LAN). Todo o tráfego entre as duas atravessa a Pi, que entrega endereços na LAN (DHCP), traduz o endereço de quem sai (NAT), encaminha uma porta da WAN para um serviço interno (DNAT) e filtra o que pode passar.

Este documento descreve os requisitos, os conceitos envolvidos, cada linha dos três arquivos de configuração, a instalação, a operação e os procedimentos de validação.

![Topologia do trabalho](img/topologia.svg)

## Sumário

1. [Requisitos](#1-requisitos)
2. [Visão geral da solução](#2-visão-geral-da-solução)
3. [Conceitos essenciais](#3-conceitos-essenciais)
4. [Os arquivos de configuração, linha a linha](#4-os-arquivos-de-configuração-linha-a-linha)
5. [Instalação](#5-instalação)
6. [Operação](#6-operação)
7. [Validação](#7-validação)
8. [Solução de problemas](#8-solução-de-problemas)
9. [Limitações conhecidas](#9-limitações-conhecidas)
10. [Empacotar o projeto](#10-empacotar-o-projeto)
11. [Fontes](#11-fontes)

---

## 1. Requisitos

A especificação completa está em [referencias/enunciado-trabalho-02.pdf](referencias/enunciado-trabalho-02.pdf). A rede de acesso é uma rede cabeada 192.168.X.0/24, com gateway em 192.168.X.1, em que X depende da rede de implantação.

| Tema | Requisito | Onde está resolvido |
| --- | --- | --- |
| Roteador | A interface WAN assume um IP da rede de acesso | `ifconfig_ue0="DHCP"` no `rc.conf` |
| Roteador | A LAN é uma sub-rede /16 em faixa reservada para redes privadas | `10.10.0.0/16`, `ifconfig_ue1` no `rc.conf` |
| NAT | Mapear o IP da rede de acesso para os IPs da LAN | Regra `nat` no `pf.conf` |
| NAT | Testes de conectividade, tradução de endereço e isolamento de segmento | [Seção 7.3](#73-nat-e-interfaces) |
| DHCP | Entregar a configuração de rede aos clientes da LAN | `dhcp-range` e `option:router` no `dnsmasq.conf` |
| DHCP | Usar como DNS o servidor da rede de acesso: 192.168.X.1, 164.41.101.4 ou 164.41.101.11 | `option:dns-server` no `dnsmasq.conf` |
| DHCP | A máquina de testes recebe sempre o mesmo IP | `dhcp-host` no `dnsmasq.conf` |
| DHCP | Conferir as concessões (*leases*) em arquivo de log | `dhcp-leasefile` e `log-facility` no `dnsmasq.conf` |
| DNAT | A porta TCP 80 da WAN vai para a porta 8080 de um cliente da LAN | Regra `rdr` no `pf.conf` |
| DNAT | Servidor e cliente TCP com netcat e telnet, a partir da WAN | [Seção 7.4](#74-dnat-da-porta-80-para-a-8080) |
| Filtro | Bloquear o ping da LAN para destinos externos (recurso adicional) | Regra `block in quick log ... icmp` no `pf.conf` |
| Documentação | Procedimentos para testar e validar | Este documento |

## 2. Visão geral da solução

**Sistema operacional:** FreeBSD 15.1-RELEASE, arm64, a partir da imagem oficial para Raspberry Pi. O filtro de pacotes (pf) e o repasse IP fazem parte do sistema base, sem distribuições derivadas nem pacotes prontos de gateway.

**Hardware:** Raspberry Pi 3B+ e adaptador USB-Ethernet TP-Link.

**Aplicações:**

| Aplicação | Origem | Papel |
| --- | --- | --- |
| pf | Sistema base | NAT, DNAT e filtro de pacotes |
| pflog | Sistema base | Registro dos pacotes de regras com `log` |
| dnsmasq | Pacote (`pkg install dnsmasq`) | Servidor DHCP da LAN |
| sshd | Sistema base | Administração remota |
| ntpd | Sistema base | Hora certa nos logs, porque a Pi não tem relógio com bateria |
| ee ou nano | Sistema base (`ee`) ou pacote (`nano`) | Editar os arquivos na Pi |

Nos hosts de teste: `nc` ou `ncat`, `telnet`, `ping`, `nslookup` e `curl`.

**Endereços:**

| Item | Valor |
| --- | --- |
| WAN, `ue0` (porta de rede da própria Pi, driver `muge`) | IP da rede de acesso, recebido por DHCP (192.168.X.Y) |
| LAN, `ue1` (adaptador TP-Link, driver `ure`) | 10.10.0.1/16 |
| Rede da LAN | 10.10.0.0/16 (65.536 endereços) |
| Faixa dinâmica do DHCP | 10.10.0.100 a 10.10.0.200, concessão de 12 horas |
| Máquina de testes (reserva) | 10.10.0.10 |
| Gateway entregue aos clientes | 10.10.0.1 |
| DNS entregue aos clientes | 164.41.101.4 e 164.41.101.11 |
| DNAT | `IP_DA_WAN:80` → `10.10.0.10:8080` |

**Arquivos:**

| Arquivo do projeto | Destino na Pi | Quem lê |
| --- | --- | --- |
| [rc.conf](rc.conf) | `/etc/rc.conf` | Scripts de boot do FreeBSD |
| [dnsmasq.conf](dnsmasq.conf) | `/usr/local/etc/dnsmasq.conf` | dnsmasq |
| [pf.conf](pf.conf) | `/etc/pf.conf` | `pfctl`, que carrega as regras no kernel |

## 3. Conceitos essenciais

Esta seção resume os conceitos necessários para entender o roteador. As páginas citadas são do Kurose e Ross, *Computer Networking: A Top-Down Approach*, 8ª ed.

### 3.1 Repasse e tabela de repasse

A camada de rede leva um pacote da origem ao destino. Ela tem duas funções (p. 304–306):

- **Repasse:** ação local de mover o pacote da interface de entrada para a de saída. Dura nanossegundos.
- **Roteamento:** processo da rede inteira que calcula os caminhos. Dura segundos.

O roteador decide a saída consultando a **tabela de repasse** pelo IP de destino. Quando mais de uma linha casa, vence a de **prefixo mais longo**, a mais específica (p. 315).

A Pi só faz repasse. Ela não roda protocolo de roteamento, e a tabela tem três linhas:

| Destino | Sai por | Origem da linha |
| --- | --- | --- |
| 10.10.0.0/16 | `ue1` | IP da interface |
| Rede da WAN (192.168.X.0/24) | `ue0` | IP da interface |
| `default` (todo o resto) | `ue0`, rumo ao gateway da WAN | DHCP da WAN |

### 3.2 Sub-rede, máscara e faixa privada

**Sub-rede** é o conjunto de interfaces que se alcançam sem atravessar um roteador (p. 334–336). Em 10.10.0.0/16, os 16 primeiros bits identificam a rede, e os 16 restantes, o equipamento.

Um host decide para onde mandar aplicando a máscara ao destino. Se o resultado é a própria sub-rede, a entrega é direta, sem gateway. Senão, o pacote vai ao gateway. Por isso um host da LAN alcança 10.10.0.1 mesmo com o gateway errado, como mostra o [procedimento de troca de gateway](#72-dhcp).

A faixa 10.0.0.0/8 é reservada para redes privadas pelo RFC 1918: esses endereços só têm sentido dentro da própria rede. O bloco 192.168.0.0/16 não serviria, porque contém a rede de acesso (192.168.X.0/24).

### 3.3 DHCP

O DHCP entrega ao host tudo o que ele precisa para usar a rede: IP, máscara, gateway e DNS. Para um cliente novo, são quatro etapas sobre UDP, da porta 68 para a 67 (p. 341–344):

1. **Descoberta (DHCPDISCOVER):** o cliente ainda não tem IP. Envia de 0.0.0.0 para a difusão 255.255.255.255.
2. **Oferta (DHCPOFFER):** o servidor propõe um IP e um tempo de concessão.
3. **Solicitação (DHCPREQUEST):** o cliente aceita a oferta.
4. **Confirmação (DHCPACK):** o servidor confirma e envia os parâmetros.

Numa **renovação**, o cliente já conhece o servidor e costuma enviar só o REQUEST, respondido com um ACK. É nesse ACK que um gateway novo chega ao cliente. O servidor não notifica os clientes quando a configuração muda: cada cliente recebe os novos valores na próxima renovação.

![As quatro etapas do DHCP](img/dhcp-4-etapas.svg)

### 3.4 NAT

Os endereços da LAN são privados e não valem na Internet. O roteador com NAT se apresenta para fora como um único equipamento, com o IP da WAN (p. 344–346):

1. Na saída, troca a origem `10.10.0.10:porta` pelo `IP_DA_WAN:outra_porta`.
2. Guarda o par numa **tabela de tradução**.
3. Na resposta, consulta a tabela e devolve o pacote ao host certo.

Como a porta tem 16 bits, um único IP de WAN sustenta mais de 60 mil conexões (p. 346).

![NAT no roteador](img/nat-traducao.svg)

### 3.5 DNAT

Uma conexão que nasce na WAN não encontra par na tabela, então a LAN fica inalcançável por padrão. O **DNAT** cria esse par antes da chegada do pacote, como um mapeamento estático (RFC 3022): tudo que chega a `IP_DA_WAN:80` segue para `10.10.0.10:8080`. Só o destino muda, então o host da LAN vê o IP real do cliente.

O host responde pelo seu gateway, a Pi. É por isso que o gateway entregue pelo DHCP precisa ser 10.10.0.1: se a resposta não passar pela Pi, a tradução não é desfeita e a conexão não se completa.

![DNAT e tentativa direta bloqueada](img/dnat.svg)

### 3.6 Como o pf avalia um pacote

- **Estado.** O primeiro pacote aceito de uma conexão cria um estado, que guarda a tradução. Os pacotes seguintes passam direto pelo estado, sem reler as regras. A tabela de estados cumpre o papel da tabela de tradução NAT.
- **Tradução antes do filtro.** As regras `pass` e `block` já enxergam o destino reescrito pelo `rdr`.
- **Ordem.** Na tradução, vence a **primeira** regra que casa. No filtro, vence a **última**, a menos que uma regra `quick` encerre a avaliação na hora.
- **NAT não é firewall.** Quem isola a LAN de uma tentativa direta, com rota forçada, é a regra `block`, e não o NAT (p. 347).

![Avaliação de um pacote no pf](img/pf-avaliacao.svg)

## 4. Os arquivos de configuração, linha a linha

Os arquivos não contêm comentários; cada linha é explicada nesta seção. Eles não se leem entre si, então a ligação depende de valores repetidos:

| Valor | rc.conf | dnsmasq.conf | pf.conf |
| --- | --- | --- | --- |
| `ue0` é a WAN | `ifconfig_ue0` | — | `ext_if = "ue0"` |
| `ue1` é a LAN | `ifconfig_ue1` | `interface=ue1` | `int_if = "ue1"` |
| Rede 10.10.0.0/16 | `inet 10.10.0.1/16` | máscara do `dhcp-range` | `lan_net` |
| Gateway 10.10.0.1 | IP da `ue1` | `option:router` | — |
| Máquina de testes 10.10.0.10 | — | `dhcp-host` | `servidor_lan` |

Trocar um desses valores num arquivo exige trocar nos outros.

### 4.1 rc.conf

Define quem a Pi é na rede e o que sobe no boot. Validar: `sh -n /etc/rc.conf`. Aplicar: reiniciar.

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

| Linha | O que faz | Sem ela |
| --- | --- | --- |
| `hostname="roteador"` | Nome da máquina, visto no prompt `root@roteador` | Fica com o nome padrão da imagem |
| `ifconfig_ue0="DHCP"` | A WAN pede um IP à rede de acesso e recebe também a rota `default` e o DNS da própria Pi | A Pi fica sem acesso à rede externa |
| `ifconfig_ue1="inet 10.10.0.1/16"` | IP fixo da LAN; o /16 define a sub-rede 10.10.0.0/16 | O dnsmasq não tem rede para atender e os clientes não têm gateway |
| `gateway_enable="YES"` | Liga `net.inet.ip.forwarding`: a Pi repassa pacotes entre `ue0` e `ue1` | A Pi descarta os pacotes que não são destinados a ela e deixa de atuar como roteador |
| `sshd_enable="YES"` | Inicia o servidor SSH | A administração exige monitor e teclado |
| `dnsmasq_enable="YES"` | Inicia o DHCP no boot | Os clientes da LAN não recebem IP |
| `pf_enable="YES"` | Carrega `/etc/pf.conf` e liga o pf no boot | Sem NAT, DNAT e filtro |
| `pflog_enable="YES"` | Cria a interface `pflog0` e grava os pacotes das regras com `log` em `/var/log/pflog` | Sem registro dos pings bloqueados |
| `ntpd_enable="YES"` | Mantém a hora certa pela Internet | Logs com hora errada |
| `ntpd_sync_on_start="YES"` | Permite corrigir uma diferença grande de hora no boot | A hora errada do boot não é corrigida |
| `growfs_enable="YES"` | Expande o sistema de arquivos no primeiro boot; padrão da imagem | Nada muda depois do primeiro boot |
| `powerd_enable="YES"` | Ajusta a frequência da CPU à carga; padrão da imagem | A CPU fica na frequência fixa |
| `sendmail_enable="NONE"` | Desliga o serviço de e-mail local | Um serviço desnecessário permanece ativo |

**Rede de acesso com IP fixo.** Substitua a linha `ifconfig_ue0="DHCP"` por estas duas, com os valores de X e Y atribuídos pelo administrador da rede:

```sh
ifconfig_ue0="inet 192.168.X.Y/24"
defaultrouter="192.168.X.1"
```

### 4.2 dnsmasq.conf

Define o que os clientes da LAN recebem. Validar: `dnsmasq --test`. Aplicar: `service dnsmasq restart`.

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

| Linha | O que faz | Sem ela |
| --- | --- | --- |
| `port=0` | Desliga o servidor DNS do dnsmasq: ele faz só DHCP | O dnsmasq também responderia DNS na porta 53 |
| `interface=ue1` | Atende apenas a LAN | O dnsmasq escuta em todas as interfaces, inclusive a WAN. Ele só oferece endereços onde há faixa compatível, mas restringir à LAN evita qualquer interferência na rede de acesso |
| `dhcp-authoritative` | Declara que é o único servidor da rede e responde imediatamente, inclusive a clientes com concessões antigas | Clientes vindos de outra rede demoram mais para receber IP |
| `dhcp-range=10.10.0.100,10.10.0.200,255.255.0.0,12h` | Faixa dinâmica, máscara /16 e tempo de concessão de 12 horas | Não há endereços para distribuir |
| `dhcp-option=option:router,10.10.0.1` | Gateway padrão dos clientes (opção 3 do DHCP) | Os clientes não saem da própria sub-rede |
| `dhcp-option=option:dns-server,164.41.101.4,164.41.101.11` | Servidores DNS dos clientes (opção 6) | Os clientes não resolvem nomes |
| `dhcp-host=18:4a:53:14:de:6d,maquina-teste,10.10.0.10` | Reserva: o MAC informado sempre recebe 10.10.0.10, o alvo do DNAT. O IP fica fora da faixa dinâmica, para nunca ser concedido a outra máquina | A máquina de testes recebe um IP qualquer da faixa e o DNAT deixa de alcançá-la |
| `dhcp-leasefile=/var/db/dnsmasq.leases` | Arquivo com as concessões ativas | O dnsmasq usa o caminho padrão de compilação, que pode variar |
| `log-dhcp` | Registra cada etapa do DHCP e as opções enviadas | O log mostra só o essencial |
| `log-facility=/var/log/dnsmasq.log` | Grava o log em um arquivo próprio | O log vai para o registro geral do sistema |

**Variações:**

| Situação | Linha |
| --- | --- |
| DNS no gateway da rede de acesso | `dhcp-option=option:dns-server,192.168.X.1` |
| Fora da rede da UnB, onde 164.41.101.4 e .11 podem não responder | `dhcp-option=option:dns-server,8.8.8.8,1.1.1.1` |
| Vários hosts de teste, um ligado por vez | `dhcp-host=MAC_1,MAC_2,MAC_3,maquina-teste,10.10.0.10` |

O MAC deve ser o do adaptador de rede conectado à LAN. Em um notebook com adaptador USB-Ethernet, vale o MAC do adaptador.

### 4.3 pf.conf

Define o que acontece com cada pacote na fronteira entre as redes. Validar: `pfctl -nf /etc/pf.conf`. Aplicar: `pfctl -f /etc/pf.conf`.

O arquivo precisa seguir a ordem macros, opções, tradução e filtragem; fora dela, o `pfctl` recusa a carga.

```sh
ext_if = "ue0"
int_if = "ue1"
lan_net = "10.10.0.0/16"
servidor_lan = "10.10.0.10"

set skip on lo0

nat on $ext_if inet from $lan_net to any -> ($ext_if)
rdr on $ext_if inet proto tcp from any to ($ext_if) port 80 tag DNAT -> $servidor_lan port 8080

block in quick log on $int_if inet proto icmp from $lan_net to ! $lan_net icmp-type echoreq

pass in on $int_if all
pass out on $int_if all

block in on $ext_if all
pass in on $ext_if inet proto udp from any port 67 to any port 68
pass in on $ext_if inet proto tcp from any to ($ext_if) port 22
pass in on $ext_if inet proto icmp from any to ($ext_if) icmp-type echoreq
pass in on $ext_if inet proto tcp tagged DNAT

pass out on $ext_if all
```

**Macros.** São apelidos usados no resto do arquivo, com `$`. Se as interfaces inverterem, só estas linhas mudam.

| Macro | Valor | Significado |
| --- | --- | --- |
| `ext_if` | `ue0` | Interface externa (WAN) |
| `int_if` | `ue1` | Interface interna (LAN) |
| `lan_net` | `10.10.0.0/16` | Rede da LAN |
| `servidor_lan` | `10.10.0.10` | Alvo do DNAT; precisa bater com a reserva do `dnsmasq.conf` |

**Opção.** `set skip on lo0` não filtra a interface de loopback, o tráfego interno da própria Pi.

**Tradução.**

`nat on $ext_if inet from $lan_net to any -> ($ext_if)`

| Trecho | Significado |
| --- | --- |
| `nat on $ext_if` | Vale para pacotes que saem pela WAN |
| `inet` | Só IPv4 |
| `from $lan_net to any` | Origem na LAN, qualquer destino |
| `-> ($ext_if)` | A origem passa a ser o IP da `ue0`. Os parênteses fazem a regra acompanhar o IP atual, que vem por DHCP e muda de rede para rede |

`rdr on $ext_if inet proto tcp from any to ($ext_if) port 80 tag DNAT -> $servidor_lan port 8080`

| Trecho | Significado |
| --- | --- |
| `rdr on $ext_if` | Vale para pacotes que entram pela WAN |
| `proto tcp from any to ($ext_if) port 80` | Conexões TCP de qualquer origem para a porta 80 da Pi |
| `tag DNAT` | Marca o pacote redirecionado |
| `-> $servidor_lan port 8080` | O destino passa a ser 10.10.0.10:8080 |

**Filtragem.** As regras são lidas de cima para baixo, e vale a última que casa, a menos que uma regra `quick` encerre a avaliação antes.

| Regra | O que faz |
| --- | --- |
| `block in quick log on $int_if inet proto icmp from $lan_net to ! $lan_net icmp-type echoreq` | Bloqueia o ping (`icmp-type echoreq`, o pedido de eco) que entra pela LAN rumo a fora dela (`! $lan_net`). O `quick` encerra a avaliação na hora; sem ele, o `pass in on $int_if all` logo abaixo prevaleceria. O `log` copia cada ping bloqueado para `pflog0`. Ping para a própria LAN, como 10.10.0.1, continua funcionando |
| `pass in on $int_if all` | Libera tudo que entra pela LAN |
| `pass out on $int_if all` | Libera tudo que sai pela LAN, inclusive o que veio do DNAT |
| `block in on $ext_if all` | Política padrão da WAN: nada entra, exceto o que as regras seguintes liberarem |
| `pass in on $ext_if inet proto udp from any port 67 to any port 68` | Respostas do servidor DHCP da rede de acesso, para a Pi manter o IP da WAN |
| `pass in on $ext_if inet proto tcp from any to ($ext_if) port 22` | SSH para a própria Pi, vindo da WAN |
| `pass in on $ext_if inet proto icmp from any to ($ext_if) icmp-type echoreq` | Ping para o IP da WAN da Pi |
| `pass in on $ext_if inet proto tcp tagged DNAT` | Libera, vindo da WAN, só o que passou pelo `rdr`. Sem a marca, quem forçasse uma rota alcançaria 10.10.0.10:8080 diretamente, porque o filtro vê o destino já traduzido e não distingue os dois casos |
| `pass out on $ext_if all` | Libera a saída pela WAN; as respostas voltam pelo estado |

Toda regra `pass` cria estado por padrão. Para TCP, o estado nasce do primeiro SYN da conexão. Por isso o `pfctl -s rules` mostra as regras com `flags S/SA keep state`, que é o comportamento padrão escrito por extenso. Ele também pode mostrar as regras em outra ordem, agrupadas pelo otimizador, sem mudar o resultado.

## 5. Instalação

Do cartão vazio ao roteador em funcionamento. Cada passo termina com o resultado esperado; avance somente após obtê-lo.

![Montagem física](img/montagem-fisica.svg)

### 5.1 Material

Raspberry Pi 3B+ com fonte de 5 V / 2,5 A, cartão microSD de marca com 16 GB ou mais, adaptador USB-Ethernet TP-Link, dois cabos de rede, monitor HDMI e teclado USB para o primeiro boot, e um computador para gravar o cartão e acessar a Pi.

### 5.2 Gravar o cartão

1. Baixe `FreeBSD-15.1-RELEASE-arm64-aarch64-RPI.img.xz` na [área de downloads do FreeBSD 15.1](https://download.freebsd.org/releases/ISO-IMAGES/15.1/).
2. Confira o SHA-256. O resultado deve ser `707bfa60224c548d0d37ffaaf80d85c750c7e943397737a0448a6f31942711a6`:

   | Sistema | Comando |
   | --- | --- |
   | Windows | `Get-FileHash .\FreeBSD-15.1-RELEASE-arm64-aarch64-RPI.img.xz -Algorithm SHA256` |
   | macOS | `shasum -a 256 FreeBSD-15.1-RELEASE-arm64-aarch64-RPI.img.xz` |
   | Linux | `sha256sum FreeBSD-15.1-RELEASE-arm64-aarch64-RPI.img.xz` |

3. No Raspberry Pi Imager: dispositivo **Raspberry Pi 3**, sistema **Use custom** com o arquivo baixado, o cartão certo e **Write**.

### 5.3 Primeiro boot

Conecte apenas o cabo da porta de rede da Pi à rede de acesso, o monitor e o teclado; ligue a fonte por último. Entre com o usuário `root`, senha `root` (padrão da imagem), e execute um comando por vez:

```sh
passwd
passwd freebsd
tzsetup
date AAMMDDhhmm
pkg update
sysrc -f /boot/loader.conf boot_serial="NO"
shutdown -r now
```

Troque `AAMMDDhhmm` pela data e hora atuais, como `2611141530`. O `boot_serial="NO"` deixa o monitor como console, para que erros de boot apareçam na tela.

**Resultado esperado:** a Pi volta ao `login:`.

### 5.4 Acessar por SSH

Obtenha o IP da WAN com `ifconfig ue0` no console e conecte-se a partir de um computador na mesma rede:

```sh
ssh freebsd@IP_DA_PI
su -
```

O SSH não aceita login direto como root: entre como `freebsd` e use `su -`. Se o cliente SSH acusar mudança na identidade da máquina, o que ocorre após regravar o cartão, remova a chave antiga e conecte novamente:

```sh
ssh-keygen -R IP_DA_PI
```

### 5.5 Identificar as interfaces

Conecte o adaptador TP-Link a uma porta USB e execute:

```sh
dmesg | grep -E '^(muge|ure|ue)[0-9]'
ifconfig -l
```

**Resultado esperado:** `ue0` ligada a `muge0` (porta da Pi, WAN) e `ue1` ligada a `ure0` (TP-Link, LAN). Se aparecerem invertidas, troque os cabos de porta.

### 5.6 Instalar as aplicações

```sh
pkg install -y dnsmasq nano
```

O pf faz parte do sistema base. O `nano` é opcional; o editor `ee` já vem instalado.

### 5.7 Copiar, validar e aplicar os arquivos

No computador, na pasta do projeto:

```sh
scp rc.conf dnsmasq.conf pf.conf freebsd@IP_DA_PI:/tmp/
```

Na Pi, como root:

```sh
cp /etc/rc.conf /etc/rc.conf.orig
install -m 644 /tmp/rc.conf /etc/rc.conf
install -m 644 /tmp/pf.conf /etc/pf.conf
install -m 644 /tmp/dnsmasq.conf /usr/local/etc/dnsmasq.conf
sh -n /etc/rc.conf && kldload -n pf && pfctl -nf /etc/pf.conf && dnsmasq --test && shutdown -r now
```

O `kldload` carrega o módulo que o `pfctl` usa para conferir o arquivo. Se algum validador acusar erro, a cadeia para e mostra a linha do problema.

A Pi reinicia em vez de usar `service pf start` porque ligar o pf com o SSH aberto congela a sessão ([seção 6.4](#64-por-que-o-ssh-cai)).

**Resultado esperado:** `dnsmasq: syntax check OK.`, seguido do reinício da Pi.

### 5.8 Conferir

Após o boot, acesse a Pi novamente e confira:

| Comando | Deve mostrar |
| --- | --- |
| `ifconfig ue1` | `inet 10.10.0.1 netmask 0xffff0000` |
| `sysctl net.inet.ip.forwarding` | `net.inet.ip.forwarding: 1` |
| `netstat -rn -f inet` | `default` pela `ue0` e `10.10.0.0/16` pela `ue1` |
| `service pf status` | `Status: Enabled` |
| `service dnsmasq status` | `dnsmasq is running` |
| `pfctl -s nat` | Uma regra `nat on ue0` e uma `rdr on ue0` |

### 5.9 Reservar o IP da máquina de testes

Conecte a máquina de testes ao adaptador TP-Link, com o Wi-Fi desligado. Na Pi, `cat /var/db/dnsmasq.leases` mostra a concessão recebida:

```text
1793885708 18:4a:53:14:de:6d 10.10.0.183 host-teste 01:18:4a:53:14:de:6d
```

Os campos são validade, MAC, IP, nome e identificador do cliente. Inclua o MAC na linha `dhcp-host` do `dnsmasq.conf`, aplique com `dnsmasq --test && service dnsmasq restart` e renove o IP na máquina de testes. Ela passa a receber 10.10.0.10.

### 5.10 Implantação em outra rede de acesso

Ao mudar de rede, só a WAN e o DNS mudam; a LAN e o `pf.conf` continuam iguais.

1. Obtenha com o administrador da rede o valor de X, se a WAN usa DHCP ou IP fixo e qual DNS usar.
2. Com DHCP, nada muda no `rc.conf`. Com IP fixo, execute como root:

   ```sh
   sysrc ifconfig_ue0="inet 192.168.X.Y/24" defaultrouter="192.168.X.1"
   echo "nameserver 164.41.101.4" > /etc/resolv.conf
   shutdown -r now
   ```

3. Confira a linha de DNS do `dnsmasq.conf`.
4. Do host da LAN, acesse a Pi com `ssh freebsd@10.10.0.1`, sem precisar saber o IP da WAN, e veja o IP recebido com `ifconfig ue0`.

## 6. Operação

Comandos para alterar a configuração na Pi e aplicar a alteração. Execute como root (`su -`).

### 6.1 Editar um arquivo

| Arquivo | Caminho na Pi |
| --- | --- |
| rc.conf | `/etc/rc.conf` |
| pf.conf | `/etc/pf.conf` |
| dnsmasq.conf | `/usr/local/etc/dnsmasq.conf` |

O dnsmasq lê só `/usr/local/etc/dnsmasq.conf`; um arquivo em `/etc/dnsmasq.conf` é ignorado.

| Editor | Abrir | Salvar e sair |
| --- | --- | --- |
| `nano` | `nano /usr/local/etc/dnsmasq.conf` | `Ctrl+O`, Enter, depois `Ctrl+X` |
| `ee` | `ee /usr/local/etc/dnsmasq.conf` | `Esc`, escolha `leave editor` e depois `save changes` |

Para trocar uma linha sem abrir o editor, use `sed`. No FreeBSD, o `-i` exige o argumento `''`:

```sh
sed -i '' 's/option:router,10.10.0.1$/option:router,10.10.0.254/' /usr/local/etc/dnsmasq.conf
grep router /usr/local/etc/dnsmasq.conf
```

Se o `nano` travar, ele pode deixar um arquivo `.save` ao lado do original. Confira o original e apague o `.save`.

Alterações feitas diretamente na Pi devem ser copiadas de volta para o projeto, para que o repositório reflita a configuração em uso: `scp freebsd@IP_DA_PI:/etc/pf.conf .` (e o mesmo para os outros arquivos).

### 6.2 Aplicar a mudança

| Arquivo | Validar e aplicar | Derruba o SSH? |
| --- | --- | --- |
| `pf.conf` | `pfctl -nf /etc/pf.conf && pfctl -f /etc/pf.conf` | Não: o recarregamento mantém os estados |
| `dnsmasq.conf` | `dnsmasq --test && service dnsmasq restart` | Não |
| `rc.conf` | `sh -n /etc/rc.conf && shutdown -r now` | Sim: a Pi reinicia |

O `service dnsmasq restart` equivale a `service dnsmasq stop` seguido de `service dnsmasq start`. Os clientes só recebem a configuração nova quando renovam a concessão ([seção 3.3](#33-dhcp)).

### 6.3 Serviços e registros

| Comando | Para quê |
| --- | --- |
| `service dnsmasq status` | Verificar se o serviço está em execução (vale para `pf`, `pflog`, `sshd` e `ntpd`) |
| `service dnsmasq start`, `stop` ou `restart` | Iniciar, parar ou reiniciar. Com o dnsmasq parado, a LAN não recebe nem renova concessões, mas os clientes que já têm IP continuam funcionando |
| `pfctl -s info` | Estado do pf e contadores gerais |
| `pfctl -d` e `pfctl -e` | Desligar e religar o pf sem apagar as regras (para emergências) |
| `cat /var/db/dnsmasq.leases` | Concessões ativas |
| `tail -f /var/log/dnsmasq.log` | Log do DHCP em tempo real; `Ctrl+C` encerra |
| `less /var/log/dnsmasq.log` | Log inteiro; as setas navegam e `q` sai |
| `shutdown -r now` | Reiniciar |
| `shutdown -p now` | Desligar. Aguarde o desligamento completo antes de retirar a alimentação, para não corromper o cartão |

### 6.4 Por que o SSH cai

| Situação | Por que cai | Como evitar |
| --- | --- | --- |
| Ligar o pf com `service pf start` | O pf só cria estado a partir do SYN que abre uma conexão TCP. A sessão já aberta não envia outro e passa a ser descartada | Ligar o pf pelo boot (`pf_enable`) ou reconectar. Recarregar regras com `pfctl -f` não derruba |
| Renovar o DHCP no host de onde o SSH saiu | Desconectar o cabo, `ipconfig /release` ou `sudo ipconfig set IF DHCP` **liberam** o IP do host. A conexão TCP perde o endereço de origem e cai. Isso vale mesmo para o SSH a 10.10.0.1, que não depende do gateway | Abrir o SSH a partir da máquina da WAN (`ssh freebsd@IP_DA_WAN`) ou renovar **sem liberar** o IP: `ipconfig /renew` no Windows, ou o botão **Renovar Concessão DHCP** em Ajustes do Sistema > Rede > porta cabeada > Detalhes > TCP/IP no macOS |
| Reiniciar a Pi | O sistema é reiniciado | Reconectar após o boot |

Parar e iniciar o dnsmasq **não** derruba o SSH: são serviços independentes.

## 7. Validação

Procedimentos para verificar cada serviço. Cada um traz o objetivo, os comandos, o resultado esperado e o funcionamento envolvido.

**Papéis:**

- **Roteador:** a Pi, por SSH como root. Deixe duas sessões abertas: uma para editar e aplicar, outra para acompanhar os logs.
- **LAN:** a máquina de testes ligada no TP-Link, com IP 10.10.0.10.
- **WAN:** outro computador na rede de acesso. Ele usa o `IP_DA_WAN`, que aparece em `ifconfig ue0` na Pi.

**Comandos nos hosts:**

| Ação | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Ver IP | `ifconfig \| grep "inet 10.10"` | `ipconfig /all` | `ip -4 addr` |
| Ver gateway | `route -n get default \| grep gateway` | `ipconfig /all` | `ip route show default` |
| Ver DNS | `scutil --dns \| grep nameserver` | `ipconfig /all` | `resolvectl dns` |
| Renovar sem liberar o IP | Botão **Renovar Concessão DHCP** (seção 6.4) | `ipconfig /renew` | Reconectar a interface, que libera o IP: use o SSH pela WAN |
| Ping | `ping -c 3 DESTINO` | `ping DESTINO` | `ping -c 3 DESTINO` |
| Resolver nome | `nslookup www.freebsd.org` | `nslookup www.freebsd.org` | `nslookup www.freebsd.org` |
| Requisitar página | `curl -I http://www.freebsd.org` | `curl.exe -I http://www.freebsd.org` | `curl -I http://www.freebsd.org` |
| Servidor TCP na 8080 | `nc -lk 8080` | `ncat -l -k 8080` (vem com o Nmap) | `nc -lk 8080` |
| Cliente TCP | `nc DESTINO PORTA` | `telnet DESTINO PORTA` | `telnet DESTINO PORTA` ou `nc DESTINO PORTA` |

O macOS não inclui `telnet`; use `nc`. O firewall do host é um filtro à parte e pode barrar o servidor TCP: libere a porta 8080 ou desligue-o durante o teste.

### 7.1 Interfaces e repasse

**Objetivo:** confirmar as duas interfaces em sub-redes diferentes e o repasse ligado.

```sh
ifconfig
netstat -rn -f inet
sysctl net.inet.ip.forwarding
```

**Esperado:**

```text
ue0: ... inet 192.168.X.Y netmask 0xffffff00 ...
ue1: ... inet 10.10.0.1 netmask 0xffff0000 broadcast 10.10.255.255

default            192.168.X.1        UGS             ue0
10.10.0.0/16       link#4             U               ue1

net.inet.ip.forwarding: 1
```

O `ifconfig` sem argumentos mostra também `lo0` (loopback) e `pflog0` (registro do pf).

**Funcionamento:** o roteador tem um IP em cada enlace, e o `gateway_enable` liga o repasse entre eles. A tabela tem três linhas, e a escolha da saída segue o prefixo mais longo.

### 7.2 DHCP

**Objetivo:** consultar as concessões e o log, e confirmar que uma alteração na configuração chega ao cliente.

**Concessões e log:**

```sh
cat /var/db/dnsmasq.leases
tail -20 /var/log/dnsmasq.log
```

**Esperado:** a linha do host com 10.10.0.10 e, no log, `DHCPREQUEST(ue1)` e `DHCPACK(ue1) 10.10.0.10 18:4a:53:14:de:6d maquina-teste`, seguidos das opções enviadas:

```text
dnsmasq-dhcp: ... DHCPACK(ue1) 10.10.0.10 18:4a:53:14:de:6d maquina-teste
dnsmasq-dhcp: ... sent size:  4 option:  1 netmask  255.255.0.0
dnsmasq-dhcp: ... sent size:  8 option:  6 dns-server  164.41.101.4, 164.41.101.11
dnsmasq-dhcp: ... sent size:  4 option:  3 router  10.10.0.1
```

**Alterar o gateway entregue aos clientes.** Acesse a Pi pela **WAN**, para que a renovação no host não derrube a sessão SSH ([seção 6.4](#64-por-que-o-ssh-cai)).

1. **Roteador, sessão 1:** acompanhe o log.

   ```sh
   tail -f /var/log/dnsmasq.log
   ```

2. **Roteador, sessão 2:** troque o gateway. Com o editor, mude a linha `dhcp-option=option:router,10.10.0.1` para `10.10.0.254` e salve. Ou use o `sed`:

   ```sh
   sed -i '' 's/option:router,10.10.0.1$/option:router,10.10.0.254/' /usr/local/etc/dnsmasq.conf
   grep router /usr/local/etc/dnsmasq.conf
   ```

3. **Roteador, sessão 2:** valide e reinicie o serviço.

   ```sh
   dnsmasq --test && service dnsmasq restart
   ```

4. **LAN:** renove a concessão e veja o gateway.

5. **Esperado:** o host mostra o gateway 10.10.0.254, e o log da sessão 1 registra um novo DHCPACK com `option:  3 router  10.10.0.254`. O host continua alcançando 10.10.0.1, que está na mesma sub-rede, mas perde o acesso à Internet, porque o gateway 10.10.0.254 não existe.

6. **Desfazer:** volte a linha para 10.10.0.1, repita o passo 3 e renove no host.

   ```sh
   sed -i '' 's/option:router,10.10.0.254$/option:router,10.10.0.1/' /usr/local/etc/dnsmasq.conf
   dnsmasq --test && service dnsmasq restart
   ```

**Funcionamento:** o DHCP entrega IP, máscara, gateway e DNS. O servidor não envia alterações por conta própria: o cliente só recebe o gateway novo ao renovar a concessão, no DHCPACK. O gateway só é usado para destinos fora da sub-rede, por isso 10.10.0.1 continua alcançável.

### 7.3 NAT e interfaces

**Objetivo:** confirmar a regra de NAT, a conectividade da LAN e a tabela de tradução em uso.

1. **Roteador:**

   ```sh
   ifconfig ue0
   ifconfig ue1
   pfctl -s nat
   ```

   **Esperado:**

   ```text
   nat on ue0 inet from 10.10.0.0/16 to any -> (ue0) round-robin
   rdr on ue0 inet proto tcp from any to (ue0) port = http tag DNAT -> 10.10.0.10 port 8080
   ```

2. **LAN, conectividade:** ping em 10.10.0.1, `nslookup www.freebsd.org` e `curl -I http://www.freebsd.org`. O `curl` deve mostrar `HTTP/1.1 301 Moved Permanently`. Com o bloqueio de ping ativo, o ping para fora da LAN falha intencionalmente ([7.5](#75-bloqueio-de-ping)); a conectividade é comprovada pelo `nslookup` e pelo `curl`.

3. **Roteador, tradução:**

   ```sh
   pfctl -s state | grep 10.10.0.10
   ```

   **Esperado:** linhas como `all tcp IP_DA_WAN:PORTA (10.10.0.10:PORTA) -> DESTINO:80`. O endereço entre parênteses é o original: a conexão saiu da LAN como 10.10.0.10 e foi para a Internet com o IP da WAN.

4. **Isolamento (opcional):** na máquina da WAN, force uma rota para a LAN e tente alcançar o host diretamente:

   | Passo | macOS | Windows (como administrador) | Linux |
   | --- | --- | --- | --- |
   | Criar a rota | `sudo route -n add -net 10.10.0.0/16 IP_DA_WAN` | `route add 10.10.0.0 mask 255.255.0.0 IP_DA_WAN` | `sudo ip route add 10.10.0.0/16 via IP_DA_WAN` |
   | Tentar | `nc -vz 10.10.0.10 8080` | `telnet 10.10.0.10 8080` | `nc -vz 10.10.0.10 8080` |
   | Remover a rota | `sudo route -n delete -net 10.10.0.0/16` | `route delete 10.10.0.0` | `sudo ip route del 10.10.0.0/16` |

   **Esperado:** a conexão falha, e na Pi o contador `Packets` sobe em `pfctl -vs rules | grep -A1 "block drop in on ue0 all"`.

**Funcionamento:** para fora, a Pi aparece como um único IP e guarda IP e porta de cada conexão na tabela de estados, que funciona como tabela de tradução. O NAT não substitui o firewall: a tentativa direta é barrada pela regra `block in on ue0`.

### 7.4 DNAT da porta 80 para a 8080

**Objetivo:** estabelecer uma conexão TCP da máquina da WAN até o host da LAN, entrando pela porta 80 da Pi.

1. **LAN:** inicie o servidor TCP na 8080 (`nc -lk 8080`, ou `ncat -l -k 8080` no Windows).
2. **WAN:** conecte-se à porta 80 da Pi:

   ```sh
   telnet IP_DA_WAN 80
   ```

   No macOS, use `nc IP_DA_WAN 80`.

3. Digite uma linha de cada lado e pressione Enter. O texto aparece do outro lado.
4. **Roteador:**

   ```sh
   pfctl -s state | grep 8080
   ```

   **Esperado:** uma linha como `all tcp 10.10.0.10:8080 (192.168.68.108:80) <- 192.168.68.101:54269`. A máquina 192.168.68.101 conecta-se à porta 80 da Pi (endereço entre parênteses), e a conexão é atendida por 10.10.0.10:8080.

5. Encerre com `Ctrl+C`. No `telnet`, use `Ctrl+]` e depois `quit`.

Se a conexão falhar, verifique, nesta ordem: se o servidor está em execução, se o firewall do host permite a entrada, se o host tem o IP 10.10.0.10 e se o cliente usa o IP da `ue0`. Testar a partir da própria LAN não funciona: o `rdr` só vale para o que entra pela `ue0`.

**Funcionamento:** o DNAT é um mapeamento estático criado antes de o pacote chegar. O `rdr` troca só o destino e marca o pacote com `tag DNAT`, e a regra `pass ... tagged DNAT` libera apenas o que tem a marca. A resposta volta pela Pi porque o host usa 10.10.0.1 como gateway, e o estado desfaz a tradução.

### 7.5 Bloqueio de ping

**Objetivo:** confirmar que a regra barra o ping da LAN para fora sem afetar o restante do tráfego.

1. **Roteador:** exiba a regra carregada e o contador.

   ```sh
   pfctl -vs rules | grep -A1 icmp
   ```

   Deve aparecer `block drop in log quick on ue1 inet proto icmp ...`, seguida de uma linha com `Packets`.

2. **LAN:** encerre qualquer ping ainda em execução, pois ele continua passando pelo estado já criado. Em seguida:

   | Comando | Esperado |
   | --- | --- |
   | `ping 10.10.0.1` | Responde: o destino está dentro da LAN |
   | `ping 8.8.8.8` | Tempo esgotado ou `100% packet loss` |
   | `curl -I http://www.freebsd.org` | Funciona: só o ICMP foi barrado |

3. **Roteador:** repita o comando do passo 1. O contador `Packets` aumenta.

Opcionalmente, `tcpdump -n -e -ttt -i pflog0` mostra cada ping bloqueado em tempo real, graças ao `log` da regra.

**Desligar e religar a regra.** Comentar a linha com `#` a desativa:

```sh
sed -i '' 's/^block in quick log/# block in quick log/' /etc/pf.conf
pfctl -nf /etc/pf.conf && pfctl -f /etc/pf.conf
```

Para reativar, use a expressão `'s/^# block in quick log/block in quick log/'` no mesmo comando. O recarregamento não derruba o SSH.

**Funcionamento:** a regra casa ICMP do tipo pedido de eco, vindo da LAN, com destino fora da LAN. O `quick` encerra a avaliação na hora; sem ele, o `pass in on ue1 all` logo abaixo prevaleceria, porque no filtro vale a última regra que casa.

## 8. Solução de problemas

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` no SSH | O cartão foi regravado | `ssh-keygen -R IP_DA_PI` e reconectar |
| `Network is unreachable` ao acessar a Pi pela LAN | O host está sem IP: o DHCP não respondeu | Na Pi, `service dnsmasq status`; confira o cabo do TP-Link |
| O host tem IP, mas não abre sites | O DNS configurado não responde nesta rede (164.41.101.4 e .11 podem não responder fora da UnB) | Use a variação de DNS da [seção 4.2](#42-dnsmasqconf) e renove o IP no host |
| O host não recebe 10.10.0.10 | O MAC não está na reserva | Veja o MAC em `/var/db/dnsmasq.leases` e inclua-o no `dhcp-host` |
| `ue0` e `ue1` invertidas | Ordem de detecção USB | Troque os cabos de porta |
| O SSH não volta depois do reinício | IP da WAN mudou ou o pf bloqueou | No teclado da Pi, `ifconfig ue0`; se preciso, `pfctl -d` |
| Hora errada nos logs | O NTP não sincronizou no boot | `service ntpd restart` |
| A Pi não conclui o boot | Serviço travado, fonte insuficiente ou cartão corrompido | Ver procedimento abaixo |

**Recuperar uma Pi que não conclui o boot.** Na contagem do boot, pressione **Espaço**, digite `boot -s` no prompt `OK` e, no shell:

```sh
fsck -y /
mount -u /
sysrc pf_enable="NO" pflog_enable="NO" dnsmasq_enable="NO"
reboot
```

Se o sistema iniciar, reative um serviço por vez. Se nem o `boot -s` funcionar, ou se o teclado não responder, regrave o cartão e repita a seção 5. Cartões genéricos são mais suscetíveis a corrupção: use um de marca, uma fonte de 2,5 A e faça uma imagem de backup do cartão quando tudo funcionar.

## 9. Limitações conhecidas

- **Vazão.** As duas interfaces dividem o mesmo barramento USB 2.0, e a CPU copia cada pacote entre elas. O roteador fica muito abaixo de 1 Gbit/s.
- **Cartão SD.** Desligar sem `shutdown -p now` ou usar fonte insuficiente pode corromper o sistema.
- **Relógio.** Sem bateria, a hora depende do NTP.
- **Apenas IPv4.** NAT, DHCP e filtro não tratam IPv6.
- **Ping da LAN para fora bloqueado.** A regra está ativa; a conectividade é comprovada por DNS e HTTP.
- **DNAT para um único destino.** A porta 80 da WAN sempre vai para 10.10.0.10:8080 e não vale para quem acessa o IP da WAN de dentro da LAN.
- **Gateway obrigatório no servidor.** O `rdr` preserva a origem real, então 10.10.0.10 precisa usar a Pi como gateway.
- **Um host de testes por vez.** A reserva aceita vários MACs para 10.10.0.10, mas só um pode estar ligado de cada vez.
- **Roteador exposto à WAN.** SSH e ping continuam liberados para a própria Pi.
- **DNS externo.** O dnsmasq não responde consultas; os clientes dependem do servidor informado.
- **Nomes das interfaces.** `ue0` e `ue1` dependem da ordem de detecção USB.

## 10. Empacotar o projeto

Na Pi, como root, valide e registre as versões:

```sh
sh -n /etc/rc.conf && pfctl -nf /etc/pf.conf && dnsmasq --test
{ freebsd-version -ku; uname -m; dnsmasq --version | head -1; } > /tmp/versoes.txt
```

No computador, na pasta do projeto:

```sh
scp freebsd@IP_DA_PI:/tmp/versoes.txt .
```

```powershell
# Windows (PowerShell)
Compress-Archive -Force -Path README.md, rc.conf, dnsmasq.conf, pf.conf, versoes.txt, img -DestinationPath trabalho02.zip
```

```sh
# macOS e Linux
zip -r trabalho02.zip README.md rc.conf dnsmasq.conf pf.conf versoes.txt img
```

## 11. Fontes

- Kurose, J. F.; Ross, K. W. *Computer Networking: A Top-Down Approach*, 8ª ed., Pearson. Cap. 4 (camada de rede) e §6.7.
- [pf.conf(5), FreeBSD 15.1](https://man.freebsd.org/cgi/man.cgi?manpath=freebsd-release&query=pf.conf&sektion=5): ordem das seções, tradução, estados e `tag`.
- [dnsmasq(8)](https://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html): opções de DHCP e registro.
- [FreeBSD Handbook: Advanced Networking](https://docs.freebsd.org/en/books/handbook/advanced-networking/): gateways e rotas.
- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918): endereços privados.
- [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131): DHCP.
- [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022): NAT e mapeamento estático para sessões de entrada.
- [Anúncio do FreeBSD 15.1-RELEASE](https://www.freebsd.org/releases/15.1R/announce/): imagem, checksum e usuários padrão.
