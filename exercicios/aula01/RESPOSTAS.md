# Exercício — Aula 01: Evolução das Redes e Comutação

## PARTE A

### Comutação de pacotes (1960s)

**O problema que resolvia:** a comutação por circuitos, herdada da telefonia, reserva um caminho dedicado do início ao fim da comunicação — e mantém essa reserva mesmo nos silêncios. Para tráfego de dados, que é em rajadas (períodos de atividade intercalados com pausas), isso desperdiça a maior parte da capacidade contratada. Um circuito dedicado também é um ponto único de falha: se um enlace do caminho cai, a comunicação inteira cai junto.

**A solução:** Baran (nos EUA, pensando em resiliência a ataques) e Davies (no Reino Unido, pensando em eficiência) chegaram, de forma independente, à mesma ideia — quebrar a mensagem em pacotes pequenos, endereçar cada um, e deixar a rede decidir o caminho de cada pacote dinamicamente, salto a salto. Nenhum circuito fica reservado; o enlace é compartilhado por muitas conversas ao mesmo tempo.

**O que isso criou:** a necessidade de a rede lidar com pacotes que chegam fora de ordem, se perdem ou se duplicam — algo que a comutação de circuitos nunca precisou resolver, porque o caminho era único e contínuo. Esse problema empurrou a criação de protocolos mais acima na pilha (como o TCP, mais tarde) para recompor a ordem e garantir a entrega.

### Ethernet (1973)

**O problema que resolvia:** ligar computadores dentro de um mesmo prédio ou campus por cabeamento ponto a ponto (cada máquina com um cabo dedicado para cada outra máquina) cresce de forma combinatória — o número de cabos explode conforme se adicionam equipamentos, tornando a instalação e a manutenção inviáveis.

**A solução:** Metcalfe propôs um meio compartilhado — um único cabo (ou segmento) ao qual todas as máquinas se conectam — com uma regra de acesso para decidir quem transmite e quando, evitando colisões destrutivas de sinal ou lidando com elas quando ocorrem.

**O que isso criou:** a necessidade de resolver disputas pelo meio compartilhado (colisões) e, com o crescimento da rede local, o problema de segmentá-la em domínios menores para não saturar o meio comum — o que mais tarde levou a switches e VLANs para conter esse compartilhamento dentro de limites gerenciáveis.

### TCP/IP é proposto (1974)

**O problema que resolvia:** a ARPANET era uma rede única, com sua própria tecnologia interna. Conforme outras redes foram surgindo (rádio, satélite, redes locais), cada uma com suas próprias regras, elas não tinham como conversar entre si — cada rede era uma ilha.

**A solução:** Cerf e Kahn propuseram um protocolo que não assume nada sobre a tecnologia da rede por baixo — ele interliga *redes*, não computadores diretamente. Cada rede pode ter sua própria implementação interna; o TCP/IP cuida de encaminhar e entregar dados entre elas.

**O que isso criou:** a necessidade de um endereçamento global e único que fizesse sentido através de todas essas redes diferentes — o endereço IP — e, com isso, décadas depois, o problema de esse espaço de endereços ser finito e insuficiente para o tamanho que a internet acabou tomando.

### Web (1991)

**O problema que resolvia:** a internet já conectava redes e computadores havia quase duas décadas, e havia informação disponível nela, mas não existia uma forma padronizada de localizar, referenciar e navegar entre esses documentos — cada sistema tinha sua própria maneira de organizar e acessar conteúdo.

**A solução:** Berners-Lee criou três peças que se encaixam: a URL para localizar de forma única qualquer recurso, o HTML para estruturar o conteúdo com links entre documentos, e o HTTP como protocolo para buscar esses recursos. Juntas, elas tornam a informação navegável.

**O que isso criou:** a explosão do tráfego voltado a usuários comuns (não só pesquisadores e militares), o que pressionou a infraestrutura da época e acelerou a comercialização da internet — e, com ela, o crescimento explosivo de dispositivos conectados que agravou a escassez de endereços IPv4.

### IPv6 (1998)

**O problema que resolvia:** o espaço de endereços do IPv4 (cerca de 4,3 bilhões) foi dimensionado para uma internet de pesquisa e não previu a comercialização em massa da rede. Com a Web acelerando a adoção, ficou claro que os endereços iriam se esgotar.

**A solução:** um novo protocolo com endereços de 128 bits em vez de 32 — um espaço tão maior que, na prática, resolve a escassez de forma definitiva, sem depender de paliativos.

**O que isso criou:** o problema da coexistência — o IPv6 não é compatível com o IPv4 no nível de pacote, então a transição exige que as duas pilhas rodem em paralelo por décadas (o processo ainda está em andamento), com custo de operar duas redes ao mesmo tempo.

### Contêiner e orquestração (2010s)

**O problema que resolvia:** a máquina virtual isola aplicações replicando um sistema operacional inteiro por instância — o que é pesado em disco, memória e, principalmente, tempo de inicialização. Isso não combina com aplicações modernas que precisam escalar (subir e derrubar instâncias) em minutos ou segundos.

**A solução:** o contêiner move o isolamento do nível de máquina para o nível de processo — todas as instâncias compartilham o mesmo kernel do sistema operacional, e cada contêiner carrega só a aplicação e suas dependências. Isso o torna leve o bastante para subir em segundos, e a orquestração (como o Kubernetes) automatiza quando e onde cada contêiner deve rodar.

**O que isso criou:** uma nova camada inteira de complexidade operacional — agora é preciso orquestrar centenas ou milhares de contêineres, gerenciar rede entre eles, descoberta de serviço e persistência de dados, que num modelo de poucas VMs grandes simplesmente não existia.

## PARTE B

### B1 — Cirurgia assistida à distância

**Modelo escolhido:** comutação de circuitos (caminho dedicado/reservado)

**O que o cenário exige:** previsibilidade acima de tudo. O movimento da mão do cirurgião precisa chegar ao instrumento com atraso constante — não pode variar. Uma oscilação de meio segundo no meio de um corte é um problema de segurança do paciente, não um incômodo.

**Por que o outro modelo é pior aqui:** em comutação de pacotes o atraso varia (jitter) porque o caminho não é reservado — cada pacote disputa espaço com outros fluxos. Um pico de atraso no momento errado pode causar um movimento descontrolado do instrumento.

**O que se perde com a escolha:** eficiência. O caminho fica reservado o tempo todo da cirurgia, mesmo nos instantes em que a mão do cirurgião está parada — e isso tem custo alto.

### B2 — Backup noturno de 400GB

**Modelo escolhido:** comutação de pacotes

**O que o cenário exige:** eficiência e custo baixo. Ninguém está esperando na frente da tela — o backup roda sozinho, à noite, com uma janela de 6 horas. Não importa se um pacote chega um pouco antes ou depois do outro.

**Por que o outro modelo é pior aqui:** reservar um circuito dedicado por 6 horas para transportar 400 GB seria desperdício — o tráfego não é constante o tempo todo (há picos e vales), e o circuito cobra pelo tempo ocupado, não pelo volume transferido.

**O que se perde com a escolha:** previsibilidade do tempo exato de conclusão. Numa rede compartilhada, o backup pode terminar um pouco mais cedo ou mais tarde dependendo do que mais estiver passando pelo mesmo caminho — mas como há folga na janela (23h–05h), isso não é um problema real.

### B3 — 40 vendedores sincronizando pedidos

**Modelo escolhido:** comutação de pacotes

**O que o cenário exige:** compartilhamento eficiente entre muitos usuários pequenos e esporádicos. Cada vendedor manda poucos kilobytes, de vez em quando, ao longo do dia inteiro — é o oposto de um fluxo contínuo e pesado.

**Por que o outro modelo é pior aqui:** reservar um circuito dedicado para cada um dos 40 vendedores, o dia inteiro, para transportar "poucos KB por vez" seria gigantescamente desperdiçado — o caminho ficaria ocioso quase o tempo todo.

**O que se perde com a escolha:** previsibilidade individual. Cada sincronização pode sofrer atraso ou variação, principalmente combinada com sinal de rede móvel instável no interior — que é exatamente o P4 do dossiê da Conecta Agreste.

### B4 — Telefonia VoIP, 30 chamadas simultâneas

**Modelo escolhido:** comutação de pacotes

**O que o cenário exige:** atraso baixo e pouca variação (para a voz não cortar ou atrasar de forma perceptível), mas — diferente da cirurgia — a voz tolera uma pequena perda ou variação sem quebrar a comunicação. Também importa custo: nem sempre há 30 chamadas ativas ao mesmo tempo.

**Por que o outro modelo é pior aqui:** reservar 30 circuitos dedicados o tempo todo, mesmo nos momentos de pouco uso, é caro e inflexível — é o modelo da telefonia tradicional, que hoje perde para o compartilhamento da mesma infraestrutura de dados que a empresa já usa para tudo o mais.

**O que se perde com a escolha:** a garantia absoluta de atraso constante que só um circuito dedicado oferece. Em picos de tráfego pode haver uma variação perceptível na chamada — por isso, na prática, usa-se priorização de tráfego (QoS) para reduzir esse efeito, sem eliminar o compromisso.

### B5 — Opcional

O que mudou foi um conjunto de fatores: a banda disponível aumentou muito (banda larga), surgiram mecanismos de priorização de tráfego (QoS) que dão preferência a pacotes de voz sobre outros tipos de dado, os codecs de voz ficaram capazes de tolerar pequenas perdas sem que se perceba, e passou a se usar um "buffer de variação" (jitter buffer) que absorve pequenas oscilações no tempo de chegada antes de tocar o áudio. Nenhuma dessas coisas devolve a reserva de circuito — elas só tornam a ausência da reserva administrável, assim como a internet em geral.

## PARTE C

### C1 — Onde você está

**Saída de `ipconfig /all`:**

```
Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : DESKTOP-PVCJ191
   Sufixo DNS primário . . . . . . . . . . . . :
   Tipo de nó. . . . . . . . . . . . . . . . . : híbrido
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não

Adaptador Ethernet Ethernet:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . . . . . . . . . . : 64-1C-67-B8-AD-FB
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador Ethernet Ethernet 2:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller #2
   Endereço Físico . . . . . . . . . . . . . . : 64-1C-67-B8-AD-FA
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 1:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Endereço Físico . . . . . . . . . . . . . . : 28-7F-CF-67-E3-1F
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 2:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2
   Endereço Físico . . . . . . . . . . . . . . : 2A-7F-CF-67-E3-1E
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Wi-Fi:

   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Intel(R) Wireless-AC 9260 160MHz
   Endereço Físico . . . . . . . . . . . . . . : 28-7F-CF-67-E3-1E
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::2f18:b9d4:d717:96a3%14(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 172.15.0.65(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Concessão Obtida. . . . . . . . . . . . . . : quinta-feira, 27 de agosto de 2026 11:29:36
   Concessão Expira. . . . . . . . . . . . . . : quinta-feira, 27 de agosto de 2026 23:29:35
   Gateway Padrão. . . . . . . . . . . . . . . : 172.15.0.1
   Servidor DHCP . . . . . . . . . . . . . . . : 172.15.0.1
   IAID de DHCPv6. . . . . . . . . . . . . . . : 153649103
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-32-04-DC-56-64-1C-67-B8-AD-FB
   Servidores DNS. . . . . . . . . . . . . . . : 172.15.0.1
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado
```

**Saída de `route print`:**

```
Lista de interfaces
  4...64 1c 67 b8 ad fb ......Realtek PCIe GbE Family Controller
  9...64 1c 67 b8 ad fa ......Realtek PCIe GbE Family Controller #2
 19...28 7f cf 67 e3 1f ......Microsoft Wi-Fi Direct Virtual Adapter
  8...2a 7f cf 67 e3 1e ......Microsoft Wi-Fi Direct Virtual Adapter #2
 14...28 7f cf 67 e3 1e ......Intel(R) Wireless-AC 9260 160MHz
  1...........................Software Loopback Interface 1
===========================================================================
Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0       172.15.0.1      172.15.0.65     45
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
        127.0.0.1  255.255.255.255      No vínculo         127.0.0.1    331
  127.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
       172.15.0.0    255.255.255.0      No vínculo       172.15.0.65    301
      172.15.0.65  255.255.255.255      No vínculo       172.15.0.65    301
     172.15.0.255  255.255.255.255      No vínculo       172.15.0.65    301
        224.0.0.0        240.0.0.0      No vínculo         127.0.0.1    331
        224.0.0.0        240.0.0.0      No vínculo       172.15.0.65    301
  255.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
  255.255.255.255  255.255.255.255      No vínculo       172.15.0.65    301
===========================================================================
Rotas persistentes:
  Nenhuma
Tabela de rotas IPv6
===========================================================================
Rotas ativas:
 Se destino de rede de métrica      Gateway
  1    331 ::1/128                  No vínculo
 14    301 fe80::/64                No vínculo
 14    301 fe80::2f18:b9d4:d717:96a3/128
                                    No vínculo
  1    331 ff00::/8                 No vínculo
 14    301 ff00::/8                 No vínculo
===========================================================================
Rotas persistentes:
  Nenhuma
```

**Endereço:** 172.15.0.65
**Máscara:** 255.255.255.0 (/24)
**Gateway:** 172.15.0.1

**Privado ou público?** O endereço 172.15.0.65 é público, pois se encontra fora da faixa reservada para endereços privados de classe B: 172.16.0.0 a 172.31.255.255.

### C2 — Alcance e atraso

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---|---|---|---|---|
| 1.1.1.1 | 62ms | 64ms | 70ms | 0% | 8ms |
| www.unit.br | 60ms | 62ms | 67ms | 0% | 7ms |
| www.mit.edu | 63ms | 64ms | 68ms | 0% | 5ms |

**Qual destino tem a maior variação?** 1.1.1.1.

**Por que a variação existe, se o caminho é o mesmo?** Mesmo que o caminho físico não mude entre um pacote e outro, a comutação de pacotes não reserva banda — cada pacote disputa espaço nos roteadores com o tráfego de outras pessoas passando pelo mesmo caminho naquele instante. Se um roteador está mais ocupado numa hora, o pacote espera um pouco mais na fila; no instante seguinte, pode não haver fila nenhuma. É essa ausência de reserva que gera a variação, mesmo com o caminho sendo estruturalmente o mesmo.

### C3 — Quatro caminhos

**Saída completa — `www.unit.br`**

```
Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.2]
com no máximo 30 saltos:

  1     2 ms     1 ms     1 ms  172-15-0-1.lightspeed.stlsmo.sbcglobal.net [172.15.0.1]
  2     *        *        *     Esgotado o tempo limite do pedido.
  3     2 ms     2 ms     3 ms  201-1-230-0.dsl.telesp.net.br [201.1.230.0]
  4     4 ms     5 ms     3 ms  152-255-195-240.user.vivozap.com.br [152.255.195.240]
  5    15 ms    14 ms    13 ms  152-255-195-193.user.vivozap.com.br [152.255.195.193]
  6     *        *        *     Esgotado o tempo limite do pedido.
  7    24 ms    13 ms    15 ms  89.184.125.189.static.impsat.net.br [189.125.184.89]
  8    56 ms    65 ms    57 ms  ae3.3601.ebr2.sap1.ciriontechnologies.net [200.189.213.22]
  9    77 ms   240 ms    59 ms  8.243.34.126
 10   128 ms    59 ms    59 ms  172.68.16.28
 11    76 ms    61 ms    61 ms  172.68.16.133
 12    59 ms    61 ms    61 ms  199.60.103.2
```

**Saída completa — `1.1.1.1`**

```
Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  172-15-0-1.lightspeed.stlsmo.sbcglobal.net [172.15.0.1]
  2     *        *        *     Esgotado o tempo limite do pedido.
  3    34 ms    46 ms     2 ms  201-1-230-0.dsl.telesp.net.br [201.1.230.0]
  4     6 ms     2 ms     3 ms  152-255-199-126.user.vivozap.com.br [152.255.199.126]
  5    17 ms    16 ms    18 ms  179-88-4-34.user.vivozap.com.br [179.88.4.34]
  6     *        *        *     Esgotado o tempo limite do pedido.
  7    66 ms    64 ms    65 ms  179-88-3-64.user.vivozap.com.br [179.88.3.64]
  8    65 ms    79 ms    67 ms  187-100-54-6.dsl.telesp.net.br [187.100.54.6]
  9     *        *        *     Esgotado o tempo limite do pedido.
 10     *        *        *     Esgotado o tempo limite do pedido.
 11    62 ms    63 ms    63 ms  one.one.one.one [1.1.1.1]
```

**Saída completa — `www.mit.edu`**

```
Rastreando a rota para e9566.dscb.akamaiedge.net [23.38.116.114]
com no máximo 30 saltos:

  1     2 ms     1 ms     1 ms  172-15-0-1.lightspeed.stlsmo.sbcglobal.net [172.15.0.1]
  2     *        *        *     Esgotado o tempo limite do pedido.
  3     2 ms     3 ms     2 ms  201-1-230-0.dsl.telesp.net.br [201.1.230.0]
  4     5 ms     3 ms     5 ms  152-255-199-128.user.vivozap.com.br [152.255.199.128]
  5    15 ms    12 ms    14 ms  152-255-197-31.user.vivozap.com.br [152.255.197.31]
  6    59 ms    56 ms    65 ms  152-255-149-222.user.vivozap.com.br [152.255.149.222]
  7    65 ms    63 ms    63 ms  179-88-3-58.user.vivozap.com.br [179.88.3.58]
  8    63 ms    65 ms    63 ms  187-100-57-120.dsl.telesp.net.br [187.100.57.120]
  9     *        *        *     Esgotado o tempo limite do pedido.
 10    67 ms    63 ms    64 ms  84.16.7.116
 11   217 ms    66 ms   229 ms  5.53.0.85
 12     *        *        *     Esgotado o tempo limite do pedido.
 13     *        *        *     Esgotado o tempo limite do pedido.
 14     *        *        *     Esgotado o tempo limite do pedido.
 15    65 ms    64 ms    64 ms  a23-38-116-114.deploy.static.akamaitechnologies.com [23.38.116.114]
```

**Saída completa — `www.tempest.com.br`**

```
Rastreando a rota para www.tempest.com.br [104.18.10.55]
com no máximo 30 saltos:

  1     1 ms     3 ms     1 ms  172-15-0-1.lightspeed.stlsmo.sbcglobal.net [172.15.0.1]
  2     *        *        *     Esgotado o tempo limite do pedido.
  3     2 ms     3 ms     3 ms  201-1-230-2.dsl.telesp.net.br [201.1.230.2]
  4     5 ms     3 ms     7 ms  152-255-195-243.user.vivozap.com.br [152.255.195.243]
  5    16 ms    14 ms    14 ms  179-88-4-42.user.vivozap.com.br [179.88.4.42]
  6     *        *        *     Esgotado o tempo limite do pedido.
  7    15 ms    15 ms    16 ms  89.184.125.189.static.impsat.net.br [189.125.184.89]
  8    24 ms    18 ms    20 ms  18.249.125.189.static.impsat.net.br [189.125.249.18]
  9    17 ms    16 ms    15 ms  104.18.10.55
```

**1. Quantos saltos até cada destino?**

| Destino | Saltos |
|---|---|
| `www.unit.br` (via hscoscdn20.net) | 12 |
| `1.1.1.1` (Cloudflare) | 11 |
| `www.mit.edu` (via Akamai) | 15 |
| `www.tempest.com.br` (Porto Digital) | 9 |

**2. Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa?**

Os quatro caminhos são idênticos no salto 1 — todos passam pelo mesmo gateway local (`172.15.0.1`, meu roteador). O salto 2 também é igual nos quatro, mas como resultado de timeout (`* * *`), não é possível confirmar por qual roteador o pacote passou ali.

A partir do salto 3, os quatro seguem pela mesma dupla de operadoras — primeiro `telesp.net.br` (DSL da Telefônica/Vivo em São Paulo), depois `vivozap.com.br` (backbone da Vivo) — embora os IPs específicos variem discretamente entre um traceroute e outro (ex.: `152.255.195.240` vs `152.255.199.126`). Essa pequena variação não é divergência de rota — é balanceamento de carga dentro da própria operadora, cada execução do traceroute pode cair num caminho ligeiramente diferente dentro da mesma rede.

A divergência real — quando cada caminho passa a usar redes diferentes — acontece por volta do salto 6-7, quando cada traceroute sai da rede da Vivo para uma rede de trânsito ou destino diferente (`impsat`, `ciriontechnologies`, IPs sem nome reverso, ou direto no Cloudflare/Akamai). Esse ponto representa a borda da minha rede de acesso — o exato lugar onde a operadora contratada entrega o tráfego para outra rede (outro AS), decidido por acordo comercial de peering, não por proximidade geográfica.

**3. Em qual salto o atraso dá o maior pulo? O que costuma haver ali?**

O salto mais dramático está no traceroute do MIT: do salto 10 (67ms) para o salto 11 (217ms) — um aumento de +150ms num único salto, indo do IP `84.16.7.116` para `5.53.0.85`. Essas duas faixas de IP são registradas pelo RIPE (o registro regional de endereços da Europa), o que sugere que o caminho para alcançar o conteúdo do MIT (hospedado na Akamai) passou por um trecho na Europa antes de chegar ao servidor de borda final — mesmo o MIT sendo nos Estados Unidos. (Vale confirmar isso com um `whois` desses dois IPs, se eu quiser ter certeza.)

Esse tipo de salto grande costuma acontecer exatamente em travessias internacionais — o trecho que atravessa oceano por cabo submarino, ou onde o tráfego passa de uma rede de acesso nacional para uma rede de trânsito de longa distância. É o único tipo de atraso que nenhuma contratação de banda reduz, porque é limite físico de distância.

**4. Há linhas com `* * *`? O que elas significam — e o que elas não significam?**

Sim, aparecem várias: o salto 2 em todos os quatro traceroutes, o salto 6 em três deles, e ainda os saltos 9, 10 (no traceroute do `1.1.1.1`) e 9, 12, 13, 14 (no traceroute do MIT).

`* * *` significa que aquele roteador específico não respondeu à mensagem que o traceroute usa para medir o salto — geralmente porque ele foi configurado para não responder a esse tipo de pacote (prática comum de segurança/gestão de tráfego em muitos roteadores de operadora).

O que isso não significa é que o pacote parou ali ou que há um problema de rede naquele ponto. O pacote passa normalmente por aquele roteador rumo ao destino — a prova disso é que, em todos os quatro casos, o traceroute continua e chega ao destino final nos saltos seguintes, mesmo depois de vários `* * *` consecutivos (como os três seguidos nos saltos 12-14 do traceroute do MIT).

**5. Algum nome de roteador intermediário revela cidade ou operadora?**

Sim, vários:

- `172-15-0-1.lightspeed.stlsmo.sbcglobal.net` — o nome traz `stlsmo`, abreviação comum para St. Louis, Missouri (EUA), dentro do domínio `sbcglobal.net` (marca histórica da AT&T). É completamente comum se a minha conexão ou os servidores que eu acesso passam pela infraestrutura da AT&T.
- `201-1-230-0.dsl.telesp.net.br` — `telesp` identifica a Telefônica de São Paulo (Vivo), e o `.br` confirma que é uma rede registrada no Brasil.
- `152-255-195-240.user.vivozap.com.br` — `vivozap` é o nome usado pela Vivo para sua rede de banda larga.
- `ae3.3601.ebr2.sap1.ciriontechnologies.net` — o trecho `sap1` sugere São Paulo, e `ciriontechnologies` identifica a operadora (Cirion Technologies, antiga divisão latino-americana da Lumen/CenturyLink), um provedor de backbone internacional.
- `89.184.125.189.static.impsat.net.br` — `impsat` é outro provedor de trânsito internacional com presença no Brasil (`.net.br`).

**6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?**

O caminho sai do meu gateway local, passa pela rede da Telefônica/Vivo em São Paulo (`telesp` → `vivozap`, saltos 3 a 8), e depois entra em uma rede sem nome reverso identificável (saltos 10-11, IPs `84.16.7.116` e `5.53.0.85`) que, pelo bloco de endereços, aparenta pertencer a alocações europeias (RIPE) — antes de finalmente alcançar o servidor de borda da Akamai (`23.38.116.114`) que entrega o conteúdo do MIT.

Não, esse caminho não é geograficamente o mais curto. Se fosse uma linha reta no mapa, o tráfego do Brasil para o MIT (Massachusetts, EUA) deveria seguir direto rumo à América do Norte. Em vez disso, os dados sugerem uma passagem pela Europa antes de retornar ao ponto onde a Akamai tem seu servidor de borda mais próximo do meu provedor. Isso confirma que o caminho não é o mais curto no mapa — o trajeto real é definido por acordos comerciais de peering entre operadoras (BGP, aula 20) e pela localização dos pontos de troca de tráfego, não pela distância física entre origem e destino. Além disso, o MIT usa uma CDN (Akamai) — então tecnicamente eu nem estou me conectando a um servidor físico do MIT, e sim ao servidor de borda mais próximo (em termos de rede, não necessariamente de distância) que tem o conteúdo em cache.

### C4 — Duas redes

**Saída completa — Wi-Fi**

```
Disparando group24.sites.hscoscdn20.net [199.60.103.2] com 32 bytes de dados:
Resposta de 199.60.103.2: bytes=32 tempo=61ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=62ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=62ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Esgotado o tempo limite do pedido.
Esgotado o tempo limite do pedido.
Resposta de 199.60.103.2: bytes=32 tempo=62ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=62ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=61ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=65ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=63ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=68ms TTL=50
Resposta de 199.60.103.2: bytes=32 tempo=64ms TTL=50

Estatísticas do Ping para 199.60.103.2:
    Pacotes: Enviados = 20, Recebidos = 18, Perdidos = 2 (10% de perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 61ms, Máximo = 68ms, Média = 63ms
```

**Saída completa — Dados móveis**

```
Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:6702] com 32 bytes de dados:
Resposta de 2606:2c40::c73c:6702: tempo=87ms
Resposta de 2606:2c40::c73c:6702: tempo=197ms
Resposta de 2606:2c40::c73c:6702: tempo=201ms
Resposta de 2606:2c40::c73c:6702: tempo=91ms
Resposta de 2606:2c40::c73c:6702: tempo=96ms
Resposta de 2606:2c40::c73c:6702: tempo=110ms
Resposta de 2606:2c40::c73c:6702: tempo=100ms
Resposta de 2606:2c40::c73c:6702: tempo=103ms
Resposta de 2606:2c40::c73c:6702: tempo=136ms
Resposta de 2606:2c40::c73c:6702: tempo=96ms
Resposta de 2606:2c40::c73c:6702: tempo=98ms
Resposta de 2606:2c40::c73c:6702: tempo=253ms
Resposta de 2606:2c40::c73c:6702: tempo=104ms
Resposta de 2606:2c40::c73c:6702: tempo=83ms
Resposta de 2606:2c40::c73c:6702: tempo=123ms
Resposta de 2606:2c40::c73c:6702: tempo=85ms
Resposta de 2606:2c40::c73c:6702: tempo=76ms
Resposta de 2606:2c40::c73c:6702: tempo=87ms
Resposta de 2606:2c40::c73c:6702: tempo=81ms
Resposta de 2606:2c40::c73c:6702: tempo=133ms

Estatísticas do Ping para 2606:2c40::c73c:6702:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 76ms, Máximo = 253ms, Média = 117ms
```

**Tabela comparativa**

| Rede | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---|---|---|---|---|
| Wi-Fi (IPv4) | 61ms | 63ms | 68ms | 10% (2 de 20) | 7ms |
| Dados móveis (IPv6) | 76ms | 117ms | 253ms | 0% | 177ms |

**Análise**

As duas redes deram para o mesmo destino (`www.unit.br`) resultados bem diferentes, e a diferença aparece já na primeira linha da saída: no Wi-Fi, o nome resolveu para um endereço IPv4 (`199.60.103.2`); nos dados móveis, resolveu para um endereço IPv6 (`2606:2c40::c73c:6702`). Isso já é, por si só, uma diferença de rede — nem toda rede de acesso trata IPv6 do mesmo jeito; a operadora móvel, nesse caso, entregou (ou preferiu) conectividade IPv6, algo que o slide 12 descreve como parte da coexistência entre IPv4 e IPv6 hoje: as duas pilhas rodam em paralelo, e cada rede pode escolher qual oferecer primeiro ao dispositivo.

Além da diferença de protocolo, os números contam uma história clara sobre o tipo de acesso:

O Wi-Fi teve perda (10%), mas foi muito mais estável — a variação entre o mínimo e o máximo foi de apenas 7ms. Isso é típico de uma conexão com um meio físico mais estável (cabo até o roteador, sinal de rádio interno controlado), mas sujeita a descartar pacotes ocasionalmente por congestionamento ou interferência pontual.

Os dados móveis não perderam nenhum pacote, mas variaram muito mais — de 76ms a 253ms, uma diferença de 177ms entre o melhor e o pior caso. Isso é esperado numa rede celular: o sinal de rádio entre o aparelho e a torre está sujeito a variações de distância, obstáculos e disputa de espectro com outros usuários da mesma célula — o que gera exatamente o tipo de atraso variável (jitter) que a comutação de pacotes permite existir, já que nenhum caminho é reservado.

**O que isso confirma do que a aula apresentou:** os dois resultados vêm da mesma característica central da comutação de pacotes — o atraso não é constante porque nenhum caminho é reservado, e cada rede de acesso impõe seu próprio padrão de variação dependendo da tecnologia usada por baixo (cabo fixo vs. rádio celular). "Rápido" não é o mesmo que "previsível" (erro frequente citado no slide 15): a rede móvel, apesar de não ter perdido nenhum pacote, foi a menos previsível das duas.

## PARTE D — Primeira leitura da Conecta Agreste

### D1

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | Quando o link da matriz cai, os três centros param | **rede** (60%) + **processo** (40%) | A causa imediata é de rede — o link caiu. Mas o efeito é catastrófico (a empresa inteira para) porque o ERP está centralizado na matriz sem um plano de contingência efetivo: já existe "1 link dedicado + 1 de backup", mas mesmo assim o problema se repetiu 4 vezes no ano — sinal de que o backup provavelmente compartilha algum ponto de falha com o link principal (o erro comum descrito no material: dois links não são dois caminhos se vierem da mesma operadora ou da mesma rota física). Isso é decisão de arquitetura/continuidade de negócio, não só falha técnica pontual. |
| P2 | A rede sem fio dos galpões falha no fundo do estoque | **rede** (100%) | É um problema de cobertura de sinal sem fio — zona morta física dentro do galpão. Não envolve aplicativo, processo ou decisão de nuvem; é puramente uma questão de alcance e obstáculos do meio sem fio. |
| P3 | Ninguém sabe qual endereço IP é de quê | **rede** (50%) + **processo** (50%) | Metade é desenho de rede malfeito — faixas de endereço sobrepostas entre unidades, que por isso não se enxergam, é um erro de planejamento de endereçamento (exatamente o que o M1, "plano de endereçamento com VLSM", existe para corrigir). A outra metade é processo — a ausência de documentação é uma falha de disciplina operacional, não uma falha técnica: a rede pode estar tecnicamente correta e ainda assim ninguém saber o que é o quê, se nunca foi registrado. |
| P4 | O vendedor em campo não sincroniza em boa parte do interior | **software** (70%) + **rede** (30%) | Este é o problema com a "pegadinha" mais explícita do enunciado: o aplicativo espera rede estável e falha quando o sinal apenas oscila — isso é uma decisão de como o software foi construído (ele deveria gravar o pedido localmente e sincronizar quando possível, não depender de conexão contínua). A parte de rede (30%) existe porque o sinal instável no interior é uma restrição física real que não desaparece — mas ela é administrável por software, não corrigida comprando mais banda. Tratar isso como problema de link (comprar banda) não resolve nada, porque a causa raiz está no aplicativo. |
| P5 | Não há monitoração | **processo** (80%) + **rede** (20%) | É fundamentalmente a ausência de uma prática operacional — ninguém observa a saúde da rede continuamente, então a empresa só descobre que algo caiu quando um cliente liga reclamando. Tem uma fração de rede (20%) porque o que falta monitorar é, em grande parte, a saúde de enlaces e equipamentos de rede — mas o problema em si não é uma falha técnica de rede, é a falta do processo de acompanhá-la. |

### D2

**O problema mais caro:** P1 (queda do link da matriz).

Três elementos da especificação sustentam essa escolha:

- **Quantas pessoas afeta:** quando o link da matriz cai, os três centros de distribuição inteiros param — Caruaru (52), Petrolina (38) e Garanhuns (22), totalizando 112 colaboradores diretamente parados, além das funções da própria matriz que dependem do ERP (faturamento, por exemplo). Nenhum outro problema da lista para uma fração tão grande da operação de uma vez.
- **Quanto tempo já custou:** o problema já aconteceu 4 vezes no último ano, sendo a pior ocorrência de 6 horas seguidas. Isso é uma métrica concreta e recorrente — não um risco hipotético, é um padrão já registrado.
- **O que ele impede de acontecer:** com o ERP fora do ar, não há separação, nota fiscal nem expedição — ou seja, a empresa fica fisicamente incapaz de processar e despachar pedidos durante a queda. Sendo uma distribuidora de medicamentos, esse tipo de parada tem risco direto de atraso na entrega a farmácias clientes, com possível impacto contratual e, dependendo do item, até risco de desabastecimento.

Nenhum outro problema da lista combina esses três fatores ao mesmo tempo: P2 e P3 afetam operações localizadas ou geram retrabalho, mas não param a empresa inteira; P4 tem impacto crônico e disperso ao longo do tempo, mas cada evento isolado é pequeno; P5 não gera parada por si só — ele piora o efeito dos outros, mas não tem custo próprio mensurável do mesmo jeito.

**O problema mais caro é o mesmo que o mais urgente?** Não necessariamente.

P1 é o mais caro, mas resolvê-lo de verdade — com redundância que não compartilhe ponto de falha, dentro da restrição de uma equipe de TI de 3 pessoas sem especialista dedicado a redes — é um trabalho de arquitetura mais complexo, que se encaixa nos marcos mais adiante do projeto (M3 — topologia e roteamento, M6 — contingência).

Eu resolveria P5 (monitoração) primeiro, mesmo sem ser o problema mais caro, por um motivo prático: hoje a empresa só sabe que algo caiu quando um cliente liga reclamando — ou seja, o tempo entre a falha começar e alguém perceber é desconhecido e provavelmente grande. Implementar monitoração é comparativamente rápido e barato (não exige redesenhar a rede, só observá-la), e o efeito colateral é que ele reduz o custo de *todos* os outros problemas — inclusive do P1 — porque a equipe passa a saber imediatamente quando o link cai, em vez de descobrir horas depois. É a decisão de maior alavancagem por menor esforço: não evita a próxima queda do link, mas encurta drasticamente o tempo de reação a ela enquanto a correção definitiva (mais cara e mais lenta) é planejada.

Essa é exatamente a diferença entre "mais caro" e "mais urgente": o mais caro mede o tamanho do problema; o mais urgente mede o que dá o maior ganho pelo menor custo de implementação agora — e nem sempre são a mesma resposta.
