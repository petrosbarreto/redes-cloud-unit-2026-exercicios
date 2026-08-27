Exercício — Aula 01: Evolução das Redes e Comutação
Parte A — Linha do tempo comentada
A1 — ARPANET (1969)

O problema que resolvia: era necessário conectar computadores de diferentes instituições e permitir a troca de informações por uma rede distribuída e mais resistente a falhas.

A solução: a ARPANET criou uma rede de computadores interligados, utilizando técnicas de comutação de pacotes e caminhos distribuídos para transportar informações.

O que isso criou: com o crescimento da rede, surgiu a necessidade de padronizar a comunicação entre diferentes redes e equipamentos, dando origem a novos protocolos e desafios de escalabilidade.

A2 — Ethernet (1973)

O problema que resolvia: era necessário conectar vários computadores em uma mesma rede local de forma prática, padronizada e com menor custo, sem precisar de uma conexão exclusiva entre cada par de máquinas.

A solução: a Ethernet definiu um padrão de comunicação para redes locais, permitindo que vários dispositivos compartilhassem o mesmo meio de transmissão e estabelecendo regras para o envio dos dados.

O que isso criou: o compartilhamento do meio trouxe novos problemas, como colisões e disputa pelo acesso à rede. Com o crescimento das redes, surgiu a necessidade de novas técnicas e equipamentos para melhorar o desempenho e organizar o tráfego.

A3 — DNS (1983)

O problema que resolvia: era necessário descobrir o endereço IP correspondente a cada nome de computador. O arquivo HOSTS.TXT, usado para manter essas informações, estava ficando grande e difícil de atualizar conforme a rede crescia.

A solução: foi criado o DNS, um sistema hierárquico e distribuído que permite resolver nomes em endereços IP sem que um único arquivo precise armazenar toda a informação da rede.

O que isso criou: a rede passou a depender do serviço de resolução de nomes. Assim, mesmo que a conectividade esteja funcionando, uma falha no DNS pode impedir o acesso aos serviços usando seus nomes.

A4 — NAT (1994)

O problema que resolvia: a quantidade de endereços IPv4 públicos disponíveis era limitada, enquanto o número de computadores e outros dispositivos conectados às redes crescia rapidamente.

A solução: o NAT permite que vários dispositivos utilizem endereços IP privados dentro da rede e compartilhem um ou poucos endereços IPv4 públicos para acessar a Internet.

O que isso criou: o NAT ajudou a reduzir o consumo de endereços IPv4 e prolongou sua utilização, mas também aumentou a complexidade da comunicação entre dispositivos, dificultando algumas conexões diretas e determinadas aplicações.

A5 — Nuvem comercial (2006)

O problema que resolvia: empresas precisavam comprar, instalar e manter servidores, armazenamento e outros recursos de infraestrutura, mesmo quando a necessidade de capacidade variava. Isso gerava custos elevados e dificultava aumentar ou reduzir os recursos rapidamente.

A solução: a computação em nuvem comercial permitiu utilizar infraestrutura e serviços de computação pela Internet, com recursos que podem ser disponibilizados conforme a necessidade e o modelo de contratação.

O que isso criou: as empresas passaram a depender também da conectividade e do provedor de nuvem. Isso trouxe novos desafios, como controle de custos, segurança, disponibilidade e dependência do fornecedor.

A6 — Contêiner e orquestração (2010s)

O problema que resolvia: aplicações dependiam de ambientes específicos e era comum ocorrerem diferenças entre o ambiente de desenvolvimento e o ambiente de execução. Com o crescimento das aplicações, também ficou difícil instalar, atualizar e administrar muitos serviços manualmente.

A solução: os contêineres permitiram empacotar uma aplicação junto com suas dependências em um ambiente mais padronizado e isolado. A orquestração passou a automatizar tarefas como criação, distribuição, escalabilidade e recuperação desses contêineres.

O que isso criou: administrar ambientes com muitos contêineres passou a exigir novas ferramentas, conhecimentos e processos. Também surgiram novos desafios de segurança, monitoramento, configuração e gerenciamento da infraestrutura.

Parte B — Circuitos × pacotes
B1 — Cirurgia assistida à distância

Modelo escolhido: comutação por circuitos.

O que o cenário exige: o cenário exige principalmente previsibilidade, estabilidade e atraso controlado, pois o instrumento precisa responder aos movimentos do cirurgião em tempo real.

Por que o outro modelo é pior aqui: a comutação por pacotes pode sofrer congestionamento, perda e variação de atraso. Essas variações são especialmente indesejáveis em uma aplicação que depende de resposta imediata.

O que se perde com a escolha: a reserva de recursos pode ficar ociosa em alguns momentos, reduzindo a eficiência e aumentando o custo em comparação com o compartilhamento de recursos da comutação por pacotes.

B2 — Backup noturno de 400 GB

Modelo escolhido: comutação por pacotes.

O que o cenário exige: o cenário exige principalmente eficiência, aproveitamento da capacidade da rede e custo adequado. O backup possui uma janela de seis horas para ser concluído e não precisa de resposta em tempo real.

Por que o outro modelo é pior aqui: a comutação por circuitos reservaria recursos de forma exclusiva durante a transferência. Isso pode gerar desperdício quando toda a capacidade reservada não estiver sendo utilizada.

O que se perde com a escolha: perde-se parte da previsibilidade do tempo de transferência, pois congestionamentos podem aumentar o atraso e fazer a duração do backup variar.

B3 — 40 vendedores sincronizando pedidos

Modelo escolhido: comutação por pacotes.

O que o cenário exige: o cenário exige principalmente eficiência, compartilhamento dos recursos da rede e custo adequado. Os vendedores enviam pequenas quantidades de dados ao longo do dia, sem necessidade de uma conexão exclusiva para cada um.

Por que o outro modelo é pior aqui: a comutação por circuitos exigiria a reserva de recursos para cada comunicação, o que seria pouco eficiente quando cada vendedor transmite poucos dados e durante períodos diferentes.

O que se perde com a escolha: pode haver variação no atraso e pequenas esperas quando a rede estiver congestionada, já que os vendedores compartilham os mesmos recursos.

B4 — Telefonia VoIP

Modelo escolhido: comutação por pacotes.

O que o cenário exige: o cenário exige eficiência, compartilhamento dos recursos da rede e capacidade de atender várias chamadas simultaneamente. A voz pode ser dividida em pacotes e transportada pela infraestrutura compartilhada.

Por que o outro modelo é pior aqui: a comutação por circuitos reservaria recursos exclusivos para cada chamada. Com 30 chamadas simultâneas e períodos em que diferentes chamadas podem ter necessidades diferentes, isso pode resultar em menor aproveitamento da capacidade da rede.

O que se perde com a escolha: perde-se parte da previsibilidade, pois congestionamento, atraso, variação de atraso e perda de pacotes podem afetar a qualidade da voz. Por isso, a rede precisa de mecanismos para reduzir esses efeitos.

B5 — Por que o VoIP passou a funcionar com comutação por pacotes?

A telefonia tradicional utilizava comutação por circuitos porque precisava reservar um caminho com capacidade previsível durante a chamada. Com a evolução das redes de pacotes, da banda larga e dos mecanismos de tratamento de atraso, congestionamento e perda, tornou-se possível transportar voz em pacotes com qualidade adequada. Assim, o VoIP passou a aproveitar a mesma infraestrutura de dados utilizada por outros serviços, sem precisar de um circuito exclusivo para cada chamada.

O que mudou: as redes ficaram mais rápidas, os protocolos e equipamentos evoluíram e passaram a existir técnicas para reduzir os efeitos de atraso, variação de atraso e perda de pacotes, tornando a comunicação de voz por pacotes viável.

Parte C — Laboratório: o caminho real
C1 — Onde você está
Saída do comando ipconfig /all
C:\Users\Edvania>ipconfig /all

Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : DESKTOP-U9VUDKI

   Sufixo DNS primário . . . . . . . . . . . . :

   Tipo de nó. . . . . . . . . . . . . . . . . : híbrido

   Roteamento de IP ativado. . . . . . . . . . : não

   Proxy WINS ativado. . . . . . . . . . . . . : não

Adaptador Ethernet Ethernet:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe FE Family Controller

   Endereço Físico. . . . . . . . . . . . . . : 74-E6-E2-D5-EE-BC

   DHCP Habilitado. . . . . . . . . . . . . . : Sim

   Configuração Automática Habilitada. . . . . : Sim

Adaptador desconhecido Conexão Local:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Kaspersky VPN

   Endereço Físico. . . . . . . . . . . . . . :

   DHCP Habilitado. . . . . . . . . . . . . . : Não

   Configuração Automática Habilitada. . . . . : Sim

Adaptador Ethernet Topaz Loopback:

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Microsoft KM-TEST Loopback Adapter

   Endereço Físico. . . . . . . . . . . . . . : 02-00-4C-4F-4F-50

   DHCP Habilitado. . . . . . . . . . . . . . : Não

   Configuração Automática Habilitada. . . . . : Sim

   Endereço IPv6 de link local. . . . . . . . : fe80::5225:26b1:acda:17ab%19(Preferencial)

   Endereço IPv4. . . . . . . .  . . . . . . . : 54.232.189.113(Preferencial)

   Máscara de Sub-rede. . . . . . . . . . . . : 255.255.255.255

   Gateway Padrão. . . . . . . . . . . . . . :

   IAID de DHCPv6. . . . . . . . . . . . . . . : 704774220

   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-32-12-5C-E5-02-00-4C-4F-4F-50

   Servidores DNS. . . . . . . . . . . . . . . : fec0:0:0:ffff::1%1
                                               fec0:0:0:ffff::2%1
                                               fec0:0:0:ffff::3%1

   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador de Rede sem Fio Conexão Local* 8:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter

   Endereço Físico. . . . . . . . . . . . . . : 1A-76-3F-CF-12-BF

   DHCP Habilitado. . . . . . . . . . . . . . : Sim

   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 10:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2

   Endereço Físico. . . . . . . . . . . . . . : 2A-76-3F-CF-12-BF

   DHCP Habilitado. . . . . . . . . . . . . . : Sim

   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Wi-Fi:

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Dell Wireless 1703 802.11b|g|n (2.4GHz)

   Endereço Físico. . . . . . . . . . . . . . : B8-76-3F-CF-12-BF

   DHCP Habilitado. . . . . . . . . . . . . . : Sim

   Configuração Automática Habilitada. . . . . : Sim

   Endereço IPv6. . . . . . . . . . . . . . . : 2804:14d:54b7:82a7:1bf0:f8d0:8cd5:85e7(Preferencial)

   Endereço IPv6 Temporário. . . . . . . . . . : 2804:14d:54b7:82a7:9541:229b:6a42:4d86(Preferencial)

   Endereço IPv6 de link local. . . . . . . . : fe80::1301:9948:c4fd:3aff%7(Preferencial)

   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.0.66(Preferencial)

   Máscara de Sub-rede. . . . . . . . . . . . : 255.255.255.0

   Concessão Obtida. . . . . . . . . . . . . . : quarta-feira, 26 de agosto de 2026 12:21:44

   Concessão Expira. . . . . . . . . . . . . . : quinta-feira, 27 de agosto de 2026 12:21:44

   Gateway Padrão. . . . . . . . . . . . . . . : fe80::1%7
                                               192.168.0.1

   Servidor DHCP. . . . . . . . . . . . . . . : 192.168.0.1

   IAID de DHCPv6. . . . . . . . . . . . . . . : 230192703

   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-32-12-5C-E5-02-00-4C-4F-4F-50

   Servidores DNS. . . . . . . . . . . . . . . : 2804:14d:1:0:181:213:132:2
                                               2804:14d:1:0:181:213:132:3
                                               181.213.132.2
                                               181.213.132.3

   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador Ethernet Conexão de Rede Bluetooth:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada

   Sufixo DNS específico de conexão. . . . . . :

   Descrição . . . . . . . . . . . . . . . . . : Bluetooth Device (Personal Area Network)

   Endereço Físico. . . . . . . . . . . . . . : B8-76-3F-CF-12-C0

   DHCP Habilitado. . . . . . . . . . . . . . : Sim

   Configuração Automática Habilitada. . . . . : Sim

C:\Users\Edvania>
Endereço IPv4: 192.168.0.66

Máscara de sub-rede: 255.255.255.0

Gateway padrão: 192.168.0.1

O endereço é privado ou público: o endereço IPv4 192.168.0.66 é privado.

Como sei: ele pertence à faixa 192.168.0.0/16, reservada para endereços privados.

Saída do comando route print
C:\Users\Edvania>route print

===========================================================================
Lista de interfaces
  5...74 e6 e2 d5 ee bc ......Realtek PCIe FE Family Controller
 18...........................Kaspersky VPN
 19...02 00 4c 4f 4f 50 ......Microsoft KM-TEST Loopback Adapter
 17...1a 76 3f cf 12 bf ......Microsoft Wi-Fi Direct Virtual Adapter
 10...2a 76 3f cf 12 bf ......Microsoft Wi-Fi Direct Virtual Adapter #2
  7...b8 76 3f cf 12 bf ......Dell Wireless 1703 802.11b|g|n (2.4GHz)
  9...b8 76 3f cf 12 c0 ......Bluetooth Device (Personal Area Network)
  1...........................Software Loopback Interface 1
===========================================================================

Tabela de rotas IPv4
===========================================================================

Rotas ativas:
Endereço de rede         Máscara     Ender. gateway       Interface   Custo
      0.0.0.0            0.0.0.0     192.168.0.1         192.168.0.66     55
 54.232.189.113  255.255.255.255     No vínculo          54.232.189.113   281
       127.0.0.0        255.0.0.0     No vínculo          127.0.0.1        331
       127.0.0.1  255.255.255.255    No vínculo          127.0.0.1        331
 127.255.255.255  255.255.255.255    No vínculo          127.0.0.1        331
     192.168.0.0    255.255.255.0     No vínculo          192.168.0.66     311
    192.168.0.66  255.255.255.255     No vínculo          192.168.0.66     311
   192.168.0.255  255.255.255.255     No vínculo          192.168.0.66     311
       224.0.0.0       240.0.0.0     No vínculo          127.0.0.1        331
       224.0.0.0       240.0.0.0     No vínculo          54.232.189.113    281
       224.0.0.0       240.0.0.0     No vínculo          192.168.0.66     311
255.255.255.255  255.255.255.255     No vínculo          127.0.0.1        331
255.255.255.255  255.255.255.255     No vínculo          54.232.189.113    281
255.255.255.255  255.255.255.255     No vínculo          192.168.0.66     311

===========================================================================

Rotas persistentes:
  Nenhuma

Tabela de rotas IPv6
===========================================================================

Rotas ativas:
 Se destino de rede de métrica     Gateway

  7    311 ::/0                       fe80::1
  1    331 ::1/128                     No vínculo
  7    311 2804:14d:54b7:82a7::/64    No vínculo
  7    311 2804:14d:54b7:82a7:1bf0:f8d0:8cd5:85e7/128
                                      No vínculo
  7    311 2804:14d:54b7:82a7:9541:229b:6a42:4d86/128
                                      No vínculo
 19    281 fe80::/64                   No vínculo
  7    311 fe80::/64                   No vínculo
  7    311 fe80::1301:9948:c4fd:3aff/128
                                      No vínculo
 19    281 fe80::5225:26b1:acda:17ab/128
                                      No vínculo
  1    331 ff00::/8                     No vínculo
 19    281 ff00::/8                     No vínculo
  7    311 ff00::/8                     No vínculo

===========================================================================

Rotas persistentes:
  Nenhuma
  Rota padrão IPv4: 0.0.0.0/0 pelo gateway 192.168.0.1, utilizando a interface 192.168.0.66.

Interpretação: quando o computador não possui uma rota mais específica para determinado destino, o tráfego é encaminhado para o gateway padrão 192.168.0.1, que funciona como a saída da rede local para outras redes.
C2 — Alcance e atraso

Os resultados precisam ser obtidos executando os três comandos reais no computador.

ping para 1.1.1.1
C:\Users\Edvania>ping -n 20 1.1.1.1

Disparando 1.1.1.1 com 32 bytes de dados:

Resposta de 1.1.1.1: bytes=32 tempo=74ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=76ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=70ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=69ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=72ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=74ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=69ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=76ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=78ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=79ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=78ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=69ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=119ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=104ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=71ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=72ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=156ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=68ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=138ms TTL=51
Resposta de 1.1.1.1: bytes=32 tempo=69ms TTL=51

Estatísticas do Ping para 1.1.1.1:

    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:

    Mínimo = 68ms, Máximo = 156ms, Média = 84ms
    ping para www.unit.br
    C:\Users\Edvania>ping -n 20 www.unit.br

Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:67fe] com 32 bytes de dados:

Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=67ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=71ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=72ms
Resposta de 2606:2c40::c73c:67fe: tempo=77ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=79ms
Resposta de 2606:2c40::c73c:67fe: tempo=73ms
Resposta de 2606:2c40::c73c:67fe: tempo=72ms
Resposta de 2606::c73c:67fe: tempo=71ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=74ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms

Estatísticas do Ping para 2606:2c40::c73c:67fe:

    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:

    Mínimo = 67ms, Máximo = 79ms, Média = 70ms
    ping para www.mit.edu
    C:\Users\Edvania>ping -n 20 www.mit.edu

Disparando e9566.dscb.akamaiedge.net [2600:1419:4600:185::255e] com 32 bytes de dados:

Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=59ms
Resposta de 2600:1419:4600:185::255e: tempo=64ms
Resposta de 2600:1419:4600:185::255e: tempo=61ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=62ms
Resposta de 2600:1419:4600:185::255e: tempo=62ms
Resposta de 2600:1419:4600:185::255e: tempo=59ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=62ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=61ms
Resposta de 2600:1419:4600:185::255e: tempo=68ms
Resposta de 2600:1419:4600:185::255e: tempo=60ms
Resposta de 2600:1419:4600:185::255e: tempo=59ms
Resposta de 2600:1419:4600:185::255e: tempo=63ms
Resposta de 2600:1419:4600:185::255e: tempo=58ms
Resposta de 2600:1419:4600:185::255e: tempo=59ms

Estatísticas do Ping para 2600:1419:4600:185::255e:

    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:

    Mínimo = 58ms, Máximo = 68ms, Média = 60ms
    | Destino                           | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
| --------------------------------- | -----: | ----: | -----: | ----: | -------------------: |
| 1.1.1.1                           |  68 ms | 84 ms | 156 ms |    0% |                88 ms |
| [www.unit.br](http://www.unit.br) |  67 ms | 70 ms |  79 ms |    0% |                12 ms |
| [www.mit.edu](http://www.mit.edu) |  58 ms | 60 ms |  68 ms |    0% |                10 ms |
Destino com maior variação: 1.1.1.1, com variação de 88 ms (156 ms − 68 ms).

Por que existe variação: mesmo que o caminho lógico permaneça semelhante, o atraso pode variar devido a congestionamento, filas nos roteadores, processamento dos equipamentos e condições momentâneas da rede. Os testes para www.unit.br e www.mit.edu também foram realizados por IPv6, enquanto 1.1.1.1 utilizou IPv4.

C3 — Quatro caminhos

As quatro saídas precisam ser obtidas com tracert.

Caminho até www.unit.br
C:\Users\Edvania>tracert www.unit.br

Rastreando a rota para group24.sites.hscoscdn20.net [2606:2c40::c73c:6702]

com no máximo 30 saltos:

  1     6 ms     4 ms     2 ms  2804:14d:54b7::13a8
  2    19 ms    10 ms    12 ms  2804:14d:54b7::1
  3     4 ms     7 ms    10 ms  2804:14d:5400:c::55
  4    16 ms     6 ms     4 ms  2804:a8:2:a0::1021
  5     *        *        *     Esgotado o tempo limite do pedido.
  6    82 ms    76 ms    76 ms  2804:a8:2:b0::2486
  7    74 ms    80 ms    77 ms  2400:cb00:952:3::
  8    68 ms    69 ms    69 ms  2606:2c40::c73c:6702

Rastreamento concluído.
Quantidade de saltos: 8.

Linha com * * *: o salto 5 não respondeu ao tracert dentro do tempo esperado. Isso não significa que a rota esteja quebrada, pois os saltos seguintes responderam e o destino foi alcançado.

Caminho até 1.1.1.1
C:\Users\Edvania>tracert 1.1.1.1

Rastreando a rota para one.one.one.one [1.1.1.1]

com no máximo 30 saltos:

  1    11 ms     3 ms    11 ms  192.168.0.1
  2    16 ms    14 ms    11 ms  bfbbb101.virtua.com.br [191.187.177.1]
  3     5 ms    12 ms    10 ms  b164b05d.virtua.com.br [177.100.176.93]
  4    11 ms    14 ms    13 ms  badf889a.virtua.com.br [186.223.136.154]
  5    20 ms     7 ms     4 ms  badf8314.virtua.com.br [186.223.131.20]
  6    19 ms     7 ms    11 ms  badf8312.virtua.com.br [186.223.131.18]
  7     7 ms     4 ms     9 ms  189.22.106.17
  8     *        *        *     Esgotado o tempo limite do pedido.
  9     *        *       61 ms  200.244.80.15
 10    82 ms    77 ms    75 ms  ebt-B1881-core01.rjoen.embratel.net.br [200.230.251.118]
 11    76 ms    72 ms   184 ms  ebt-B210-agg02.rjo.embratel.net.br [200.244.165.208]
 12    70 ms    75 ms    80 ms  peer-B61-agg03.rjo.embratel.net.br [200.255.177.54]
 13    71 ms    70 ms    73 ms  172.69.3.19
 14   147 ms    72 ms    75 ms  one.one.one.one [1.1.1.1]

Rastreamento concluído.
Quantidade de saltos: 14.

Linha com * * *: o salto 8 não respondeu ao tracert dentro do tempo esperado. Isso não significa que a rota esteja quebrada, pois os saltos seguintes responderam e o destino foi alcançado.

Nomes de operadoras/redes identificados: aparecem nomes como virtua.com.br e embratel.net.br, indicando redes/operadoras intermediárias no caminho.

Caminho até www.mit.edu
C:\Users\Edvania>tracert www.mit.edu

Rastreando a rota para e9566.dscb.akamaiedge.net [2600:1419:4600:185::255e]

com no máximo 30 saltos:

  1     4 ms     2 ms     5 ms  2804:14d:54b7::13a8
  2    55 ms    16 ms     9 ms  2804:14d:54b7::1
  3    10 ms     7 ms     4 ms  2804:14d:5400:c::55
  4     4 ms     9 ms    14 ms  2804:a8:2:a0::1025
  5     *        *        *     Esgotado o tempo limite do pedido.
  6   237 ms   228 ms   205 ms  2804:a8:2:b0::232e
  7    59 ms    63 ms    61 ms  vlan101.r01.spine.rio01.sdn.netarch.akamai.com [2600:1419:4a00:202::1]
  8    63 ms    74 ms    61 ms  vlan101.r06.tor.rio01.sdn.netarch.akamai.com [2600:1419:4a00:406::1]
  9    58 ms    59 ms    66 ms  g2600-1419-4600-0185-0000-0000-0000-0000-255e.deploy.static.akamaitechnologies.com [2600:1419:4600:185::255e]

Rastreamento concluído.
Quantidade de saltos: 9.

Linha com * * *: o salto 5 não respondeu ao tracert dentro do tempo esperado. Isso não significa que a rota esteja quebrada, porque os saltos seguintes responderam e o destino foi alcançado.

Maior aumento de atraso: ocorreu no salto 6, que apresentou tempos entre 205 ms e 237 ms, muito acima dos saltos anteriores.

Nome que revela localização/rede: os saltos 7 e 8 contêm rio01 e akamai.com, indicando uma rede da Akamai associada ao ponto identificado como Rio.

Caminho até uma empresa do Porto Digital
C:\Users\Edvania>tracert www.cesar.org.br

Rastreando a rota para www.cesar.org.br [108.139.119.46]

com no máximo 30 saltos:

  1     8 ms     3 ms     2 ms  192.168.0.1
  2    17 ms    10 ms    11 ms  bfbbb101.virtua.com.br [191.187.177.1]
  3     6 ms     7 ms    18 ms  b164b05d.virtua.com.br [177.100.176.93]
  4     8 ms    10 ms    15 ms  badf889a.virtua.com.br [186.223.136.154]
  5     5 ms    11 ms     4 ms  badf8314.virtua.com.br [186.223.131.20]
  6    12 ms     9 ms     8 ms  badf8312.virtua.com.br [186.223.131.18]
  7     *        7 ms     7 ms  201.30.175.33
  8    16 ms    17 ms    19 ms  200.244.80.179
  9    16 ms    29 ms    18 ms  200.244.80.152
 10     *        *        *     Esgotado o tempo limite do pedido.
 11     *        *        *     Esgotado o tempo limite do pedido.
 12     *        *        *     Esgotado o tempo limite do pedido.
 13    17 ms    21 ms    22 ms  server-108-139-119-46.for50.r.cloudfront.net [108.139.119.46]
 Quantidade de saltos: 13.

Linhas com * * *: os saltos 10, 11 e 12 não responderam dentro do tempo esperado. Isso não significa que o caminho esteja quebrado, pois o salto 13 respondeu e o destino foi alcançado.

Nomes de redes identificados: aparecem virtua.com.br nos primeiros saltos e cloudfront.net no destino, indicando redes intermediárias e a utilização do Amazon CloudFront.

Comparação dos quatro caminhos

1. Quantidade de saltos: www.unit.br teve 8 saltos, 1.1.1.1 teve 14 saltos, www.mit.edu teve 9 saltos e www.cesar.org.br teve 13 saltos.

2. Saltos em comum no início: os quatro caminhos não apresentam os mesmos saltos desde o início. Os caminhos para www.unit.br e www.mit.edu começam pelo mesmo conjunto de roteadores IPv6 nos saltos 1 a 3: 2804:14d:54b7::13a8, 2804:14d:54b7::1 e 2804:14d:5400:c::55. A partir daí, os caminhos divergem. Já os caminhos para 1.1.1.1 e www.cesar.org.br, que foram testados em IPv4, começam pelo gateway 192.168.0.1 e compartilham vários saltos seguintes. A divergência representa o momento em que a rede passa a utilizar caminhos diferentes para alcançar cada destino.

3. Maior salto de atraso: o maior aumento observado ocorreu no caminho para www.mit.edu, no salto 6, que apresentou tempos entre 205 ms e 237 ms, muito acima dos saltos anteriores. Esse aumento pode estar relacionado a um enlace de maior distância, congestionamento, filas ou um ponto de interconexão. Como o salto 5 não respondeu, não é possível afirmar que todo esse aumento ocorreu exatamente naquele enlace; o tracert mede também o tempo de resposta dos próprios roteadores.

4. Linhas com * * *: houve linhas com * * * nos caminhos analisados. No www.unit.br, o salto 5 não respondeu. No 1.1.1.1, o salto 8 não respondeu. No www.mit.edu, o salto 5 não respondeu. No www.cesar.org.br, os saltos 10, 11 e 12 não responderam. Essas linhas significam que o equipamento não respondeu ao tracert dentro do tempo esperado. Elas não significam necessariamente que a rota esteja quebrada, pois em todos esses casos os saltos seguintes continuaram respondendo e os destinos foram alcançados.

5. Nomes de roteadores revelando cidade ou operadora: no caminho para 1.1.1.1 aparecem nomes contendo virtua.com.br e embratel.net.br, indicando redes/operadoras intermediárias. Também aparecem rjoen e rjo nos nomes ebt-B1881-core01.rjoen.embratel.net.br e ebt-B210-agg02.rjo.embratel.net.br, que sugerem uma identificação relacionada ao Rio de Janeiro. No caminho para www.mit.edu, aparecem rio01 e akamai.com nos nomes dos roteadores, como vlan101.r01.spine.rio01.sdn.netarch.akamai.com.

6. Caminho até o MIT: o caminho para www.mit.edu passou por uma infraestrutura que apresenta o nome rio01 nos roteadores da Akamai, indicando um ponto identificado como Rio de Janeiro. O caminho observado não permite concluir que ele seja geograficamente o mais curto, porque o roteamento da Internet é definido pelos equipamentos e políticas das redes, e não simplesmente pela menor distância física.

C4 — Duas redes
Primeira rede
C:\Users\Edvania>ping -n 20 www.unit.br

Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:67fe] com 32 bytes de dados:

Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=72ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=76ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms
Resposta de 2606:2c40::c73c:67fe: tempo=165ms
Resposta de 2606:2c40::c73c:67fe: tempo=71ms
Resposta de 2606:2c40::c73c:67fe: tempo=67ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=75ms
Resposta de 2606:2c40::c73c:67fe: tempo=69ms
Resposta de 2606:2c40::c73c:67fe: tempo=67ms
Resposta de 2606:2c40::c73c:67fe: tempo=70ms
Resposta de 2606:2c40::c73c:67fe: tempo=73ms
Resposta de 2606:2c40::c73c:67fe: tempo=68ms

Estatísticas do Ping para 2606:2c40::c73c:67fe:

    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:

    Mínimo = 67ms, Máximo = 165ms, Média = 74ms
    Segunda rede
    C:\Users\Edvania>ping -n 20 www.unit.br

Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:67fe] com 32 bytes de dados:

Resposta de 2606:2c40::c73c:67fe: tempo=91ms
Resposta de 2606:2c40::c73c:67fe: tempo=76ms
Resposta de 2606:2c40::c73c:67fe: tempo=79ms
Resposta de 2606:2c40::c73c:67fe: tempo=76ms
PING: falha na transmissão. Falha geral.
PING: falha na transmissão. Falha geral.
PING: falha na transmissão. Falha geral.
PING: falha na transmissão. Falha geral.
PING: falha na transmissão. Falha geral.
Resposta de 2606:2c40::c73c:67fe: tempo=76ms
Resposta de 2606:2c40::c73c:67fe: tempo=72ms
Resposta de 2606:2c40::c73c:67fe: tempo=67ms
Resposta de 2606:2c40::c73c:67fe: tempo=49ms
Resposta de 2606:2c40::c73c:67fe: tempo=50ms
Resposta de 2606:2c40::c73c:67fe: tempo=58ms
Resposta de 2606:2c40::c73c:67fe: tempo=48ms
Resposta de 2606:2c40::c73c:67fe: tempo=53ms
Resposta de 2606:2c40::c73c:67fe: tempo=58ms
Resposta de 2606:2c40::c73c:67fe: tempo=50ms
Resposta de 2606:2c40::c73c:67fe: tempo=77ms

Estatísticas do Ping para 2606:2c40::c73c:67fe:

    Pacotes: Enviados = 20, Recebidos = 15, Perdidos = 5 (25% de perda),

Aproximar um número redondo de vezes em milissegundos:

    Mínimo = 48ms, Máximo = 91ms, Média = 65ms
    Comparação: na primeira rede, o atraso mínimo foi de 67 ms, a média foi de 74 ms, o máximo foi de 165 ms, não houve perda de pacotes e a variação foi de 98 ms. Na segunda rede, o atraso mínimo foi de 48 ms, a média foi de 65 ms, o máximo foi de 91 ms, houve 25% de perda de pacotes e a variação foi de 43 ms.

A segunda rede apresentou menor atraso médio e menor variação, mas teve 25% de perda de pacotes, mostrando uma conexão menos estável. As diferenças podem ocorrer devido às condições dos enlaces, congestionamento, caminhos utilizados e características diferentes de cada rede.

Parte D — Primeira leitura da Conecta Agreste
D1 — Classificação dos problemas
| #  | Problema                              | Natureza       | Por quê                                                                                                                                                                                                                                       |
| -- | ------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P1 | link da matriz cai e os centros param | rede, processo | O problema envolve a conexão entre a matriz e os três centros, pois quando o link cai os centros ficam sem acesso ao ERP. Também envolve processo, porque a operação de separação, emissão de nota fiscal e expedição fica paralisada.        |
| P2 | rede sem fio falha no fundo do galpão | rede, processo | O problema é de rede porque os coletores perdem conexão nas áreas do fundo do estoque. Também envolve processo, pois a falha faz com que a conferência tenha de ser refeita.                                                                  |
| P3 | ninguém sabe qual IP é de quê         | rede, processo | O problema é de rede porque há sobreposição de faixas de IP entre duas unidades, impedindo que elas se enxerguem. Também envolve processo, pois não existe documentação dos endereços e as faixas foram sendo criadas conforme a necessidade. |
| P4 | vendedor não sincroniza no interior   | rede, software | O problema envolve rede porque o sinal móvel oscila em boa parte do interior. Também envolve software, pois o aplicativo espera uma conexão estável e falha quando o sinal oscila.                                                            |
| P5 | não há monitoração                    | processo       | O problema é de processo porque a empresa não possui monitoração para identificar as falhas. Atualmente, só descobre que algo caiu quando alguém reclama, e o tempo até a descoberta é maior que o tempo de reparo.                           |
D2 — Problema mais caro e mais urgente

Problema mais caro: P1 — quando o link da matriz cai, os três centros param.

O P1 é o problema mais caro porque afeta toda a operação que depende do ERP localizado na matriz. A Conecta Agreste possui 240 colaboradores distribuídos entre a matriz e os três centros de distribuição. Quando o link da matriz cai, os centros ficam sem acesso ao ERP e a operação de separação, emissão de nota fiscal e expedição é interrompida. O problema já ocorreu quatro vezes no último ano, sendo que a ocorrência mais longa durou 6 horas. Isso representa um impacto operacional muito grande, principalmente porque a empresa estabeleceu que não pode ficar mais de 1 hora parada durante o horário comercial.

O problema mais caro é o mesmo que o mais urgente?

Não necessariamente. O P1 é o problema mais caro porque provoca uma paralisação ampla da operação e pode gerar grandes perdas quando permanece por várias horas. Porém, a urgência depende também da probabilidade de ocorrência e da necessidade de resposta imediata.

Neste momento, eu resolveria o P1 primeiro, porque ele combina alto impacto operacional, histórico de ocorrências e capacidade de interromper atividades essenciais da empresa. Além disso, a própria especificação informa que a operação não pode parar por mais de 1 hora em horário comercial.