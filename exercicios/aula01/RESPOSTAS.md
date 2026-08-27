# Exercício — Aula 01: Evolução das Redes e Comutação

## Parte A — Linha do tempo comentada

### Comutação de pacotes (1960s)

**O problema que resolvia:** A rede precisava transmitir dados de maneira mais eficiente e aproveitar melhor os recursos dos enlaces de comunicação.

**A solução:** Dividir os dados em pequenos pacotes e permitir que os enlaces da rede fossem compartilhados por diferentes comunicações.

**O que isso criou:** Surgiu a necessidade de mecanismos para identificar e encaminhar os pacotes e, no destino, reorganizá-los para reconstruir os dados. Também passou a ser necessário lidar com pacotes atrasados, perdidos ou que chegassem fora de ordem.


### ARPANET (1969)

**O problema que resolvia:** Conectar computadores de diferentes locais para que instituições de pesquisa pudessem trocar informações e compartilhar recursos.

**A solução:** Criar uma rede de longa distância baseada em comutação de pacotes, conectando diferentes instituições de pesquisa.

**O que isso criou:** O crescimento da rede aumentou a necessidade de interligar redes diferentes de forma padronizada. O NCP utilizado pela ARPANET não era suficiente para a futura interconexão de várias redes, contribuindo para a necessidade de uma arquitetura mais geral, que posteriormente seria atendida pelo TCP/IP.


### TCP/IP na ARPANET (1983)

**O problema que resolvia:** A ARPANET precisava interligar diferentes redes e tecnologias de comunicação de forma padronizada. À medida que outras redes surgiam, era necessário um conjunto de protocolos capaz de permitir que elas se comunicassem.

**A solução:** Em 1983, a ARPANET adotou oficialmente o TCP/IP. O IP permitia endereçar e encaminhar pacotes entre redes diferentes, enquanto o TCP fornecia mecanismos para controlar a transmissão e lidar com perdas e desordenação dos dados.

**O que isso criou:** A padronização facilitou o crescimento da Internet, mas também criou novos desafios de escala, como administrar uma quantidade cada vez maior de endereços, rotas e dispositivos. Além disso, os protocolos originais não foram projetados com os mecanismos de segurança modernos que hoje são necessários.


### CIDR (1993)

**O problema que resolvia:** O sistema de classes IPv4 distribuía blocos grandes demais para muitas organizações, desperdiçando endereços. Ao mesmo tempo, a tentativa de usar vários blocos menores aumentava o número de rotas que os roteadores precisavam armazenar.

**A solução:** CIDR permitiu abandonar a divisão rígida em classes e trabalhar com prefixos de tamanho variável, como `/20`, `/24`, `/26` etc. Isso permitia distribuir blocos de endereços de maneira mais adequada à necessidade e também fazer **agregação de rotas**.

**O que isso criou:** O CIDR prolongou a vida útil do IPv4 e reduziu o crescimento das tabelas de roteamento, mas **não criou novos endereços IPv4**. O espaço de endereços continuava limitado. Portanto, o problema do esgotamento não desapareceu — apenas foi adiado. Isso ajudou a levar posteriormente a soluções como **NAT e IPv6**.


### Nuvem comercial (2006)

**O problema que resolvia:** Empresas precisavam comprar e manter servidores próprios para atender suas necessidades de processamento e armazenamento. Isso gerava custos elevados e podia resultar em desperdício de capacidade quando a demanda era baixa.

**A solução:** A computação em nuvem permitiu utilizar infraestrutura de terceiros sob demanda. Recursos computacionais podem ser aumentados ou reduzidos de acordo com a necessidade, e o modelo de pagamento pelo uso transforma parte dos custos fixos de infraestrutura em custos variáveis.

**O que isso criou:** A empresa passou a depender da infraestrutura e dos serviços de um provedor de nuvem. Isso criou riscos como indisponibilidade do provedor, dependência de terceiros e **lock-in**, quando o uso de tecnologias específicas dificulta a migração para outro provedor ou para uma infraestrutura própria.


### Contêiner e orquestração (2010s)

**O problema que resolvia:** Aplicações podiam funcionar em um ambiente de desenvolvimento e apresentar problemas em outro devido a diferenças de versões, bibliotecas e configurações. Além disso, administrar manualmente uma grande quantidade de contêineres se tornava complexo.

**A solução:** Os contêineres permitiram empacotar a aplicação junto com suas dependências, tornando o ambiente de execução mais consistente. A orquestração, com ferramentas como Kubernetes, automatizou tarefas como implantação, escalabilidade, distribuição de carga e recuperação de contêineres que falham.

**O que isso criou:** A infraestrutura passou a ter uma complexidade maior. Administrar clusters e milhares de contêineres exige conhecimentos específicos, configurações, políticas de segurança e ferramentas de observabilidade. Também surgiu uma maior dependência das plataformas e ferramentas de orquestração.


## Parte B — Circuitos × pacotes

## B1 — Cirurgia assistida à distância

**Modelo escolhido:** Comutação de circuitos.

**O que o cenário exige:** Baixa latência, pouca variação no atraso, previsibilidade e alta confiabilidade, pois o instrumento precisa responder aos movimentos do cirurgião em tempo real.

**Por que o outro modelo é pior aqui:** A comutação de pacotes pode apresentar congestionamento, perda de pacotes e variação no atraso. Em uma cirurgia remota, uma resposta atrasada ou irregular do instrumento poderia comprometer a segurança do procedimento.

**O que se perde com a escolha:** A eficiência no uso da rede e parte da flexibilidade. O caminho e os recursos ficam reservados para a comunicação, podendo permanecer ociosos em alguns momentos.

## B2 — Backup noturno de 400 GB

**Modelo escolhido:** Comutação de pacotes.

**O que o cenário exige:** Eficiência no uso da rede, capacidade de transferir uma grande quantidade de dados e tolerância a algum atraso, já que existe uma janela de seis horas para realizar o backup.

**Por que o outro modelo é pior aqui:** A comutação de circuitos reservaria recursos exclusivos para o backup durante a comunicação. Como o backup pode tolerar atrasos e existe uma janela de seis horas, essa reserva poderia desperdiçar recursos que poderiam ser compartilhados com outras comunicações.

**O que se perde com a escolha:** Perde-se parte da previsibilidade do tempo de transmissão, pois os pacotes podem sofrer congestionamento, atrasos ou variações no caminho.

## B3 — Sincronização dos vendedores

**Modelo escolhido:** Comutação de pacotes.

**O que o cenário exige:** Compartilhamento eficiente da rede entre vários usuários, pois os 40 vendedores enviam pequenas quantidades de dados ao longo do dia. Também é importante manter um custo adequado.

**Por que o outro modelo é pior aqui:** A comutação de circuitos reservaria recursos exclusivos para cada comunicação. Como cada vendedor transmite poucos kilobytes por vez e os pedidos são enviados ao longo do dia, grande parte desses recursos poderia ficar ociosa, gerando desperdício.

**O que se perde com a escolha:** Perde-se parte da previsibilidade do atraso, pois os pacotes podem enfrentar congestionamento, atrasos ou variações na rede.

## B4 — Telefonia VoIP

**Modelo escolhido:** Comutação de pacotes.

**O que o cenário exige:** Eficiência no compartilhamento da rede, baixa latência e pouca variação no atraso, para que as 30 chamadas simultâneas tenham qualidade adequada.

**Por que o outro modelo é pior aqui:** A comutação de circuitos reservaria recursos exclusivos para cada chamada. Isso pode garantir previsibilidade, mas reduz a eficiência, pois os recursos reservados podem ficar ociosos durante os momentos de silêncio das conversas.

**O que se perde com a escolha:** Perde-se parte da previsibilidade do atraso. Os pacotes podem sofrer congestionamento, perda ou variação no tempo de entrega, o que pode prejudicar a qualidade da chamada.

### B5 — Por que o VoIP passou a funcionar com comutação de pacotes?

**O que mudou:** As redes ficaram muito mais rápidas e passaram a ter maior capacidade, além do desenvolvimento de roteadores, protocolos, mecanismos de controle de congestionamento e codecs capazes de comprimir a voz. Isso tornou possível transmitir voz em tempo real usando pacotes.

A voz é transformada em dados e dividida em pacotes que compartilham a infraestrutura com outros tipos de tráfego. Dessa forma, não é necessário reservar um circuito exclusivo para cada chamada.

A principal vantagem é o melhor aproveitamento da rede, mas ainda existe a necessidade de controlar atraso, perda de pacotes e variação do atraso (jitter), pois esses problemas podem prejudicar a qualidade da chamada.


## Parte C — Laboratório: o caminho real

## C1 — Onde você está

No macOS, os comandos `ip addr` e `ip route` não estão disponíveis. Por isso, utilizei os comandos equivalentes `ifconfig en0` e `route -n get default`.

### Saída do comando `ifconfig en0`

```text
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	options=6460<TSO4,TSO6,CHANNEL_IO,PARTIAL_CSUM,ZEROINVERT_CSUM>
	ether b0:be:83:20:15:26
	inet6 fe80::1829:64d7:c251:95d7%en0 prefixlen 64 secured scopeid 0xc
	inet6 2804:14d:54a5:812e:c41:87cd:412f:4a6b prefixlen 64 autoconf secured
	inet6 2804:14d:54a5:812e:b529:3e39:4e0f:7f3a prefixlen 64 autoconf temporary
	inet 192.168.0.50 netmask 0xffffff00 broadcast 192.168.0.255
	nd6 options=201<PERFORMNUD,DAD>
	media: autoselect
	status: active
```

### Saída do comando `route -n get default`

```text
route to: default
destination: default
mask: default
gateway: 192.168.0.1
interface: en0
flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
```

**Meu endereço IPv4:** 192.168.0.50

**Minha máscara:** 255.255.255.0

**Meu gateway:** 192.168.0.1

**Tipo de endereço:** privado.

**Como sei:** O endereço 192.168.0.50 pertence à faixa 192.168.0.0/16, que é reservada para endereços IP privados. Portanto, esse endereço é utilizado na rede local e não é um endereço público diretamente roteável na Internet.


## C2 — Alcance e atraso

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---:|---:|---:|---:|---:|
| 1.1.1.1 | 68,993 ms | 74,679 ms | 78,452 ms | 0% | 9,459 ms |
| www.unit.br | 70,081 ms | 75,156 ms | 78,387 ms | 0% | 8,306 ms |
| www.mit.edu | 60,509 ms | 65,704 ms | 69,612 ms | 0% | 9,103 ms |

**Destino com maior variação:** 1.1.1.1, com 9,459 ms.

**Análise:** A variação existe porque o atraso da rede não é totalmente constante. Mesmo quando os pacotes seguem caminhos semelhantes, eles podem encontrar diferentes níveis de congestionamento, filas nos roteadores e variações no processamento dos equipamentos. Por isso, o tempo de resposta pode variar entre as diferentes tentativas.

## C3 — Quatro caminhos

### Saídas dos traceroutes

#### 1. www.unit.br

traceroute: Warning: www.unit.br has multiple addresses; using 199.60.103.254
traceroute to www.unit.br (199.60.103.254), 64 hops max, 40 byte packets
 1  192.168.0.1 (192.168.0.1)  3.568 ms  3.000 ms  2.878 ms
 2  b5d94101.virtua.com.br (181.217.65.1)  24.574 ms  11.242 ms  15.860 ms
 3  b164b015.virtua.com.br (177.100.176.21)  10.214 ms  5.547 ms  4.892 ms
 4  badf888e.virtua.com.br (186.223.136.142)  7.128 ms  8.035 ms  7.419 ms
 5  badf8314.virtua.com.br (186.223.131.20)  4.689 ms  5.402 ms  5.837 ms
 6  badf8312.virtua.com.br (186.223.131.18)  7.876 ms  8.222 ms  6.993 ms
 7  * * *
 8  * * *
 9  ebt-b1881-core01.rjoen.embratel.net.br (200.230.251.118)  77.381 ms * *
10  ebt-b210-agg02.rjo.embratel.net.br (200.244.165.208)  79.363 ms  69.700 ms  69.639 ms
11  peer-b61-agg03.rjo.embratel.net.br (200.255.177.54)  69.690 ms
    ebt-b210-agg02.rjo.embratel.net.br (200.244.165.208)  70.226 ms  192.911 ms
12  172.69.3.7 (172.69.3.7)  69.492 ms
    172.69.3.19 (172.69.3.19)  69.652 ms *
13  172.69.3.7 (172.69.3.7)  76.601 ms
    172.69.3.23 (172.69.3.23)  70.630 ms  70.376 ms
14  * * *
15  * * *
16  * * *
17  * * *
18  * * *
19  * * *
20  * * *
21  * * *
22  * * *
23  * * *
24  * * *
25  * * *
26  * * *
27  * * *
28  * * *
29  * * *
30  * * *
31  * * *
32  * * *
33  * * *
34  * * *
35  * * *
36  * * *
37  * * *
38  * * *
39  * * *
40  * * *
41  * * *
42  * * *
43  * * *
44  * * *
45  * * *
46  * * *
47  * * *
48  * * *
49  * * *
50  * * *
51  * * *
52  * * *
53  * * *
54  * * *
55  * * *
56  * * *
57  * * *
58  * * *
59  * * *
60  * * *
61  * * *
62  * * *
63  * * *
64  * * *

#### 2. 1.1.1.1

traceroute to 1.1.1.1 (1.1.1.1), 64 hops max, 40 byte packets
 1  192.168.0.1 (192.168.0.1)  4.350 ms  3.502 ms  3.655 ms
 2  b5d94101.virtua.com.br (181.217.65.1)  14.477 ms  10.628 ms  9.311 ms
 3  b164b015.virtua.com.br (177.100.176.21)  5.364 ms  5.612 ms  5.354 ms
 4  badf888e.virtua.com.br (186.223.136.142)  7.602 ms  8.696 ms  7.721 ms
 5  badf8314.virtua.com.br (186.223.131.20)  5.568 ms  5.269 ms  5.257 ms
 6  badf8312.virtua.com.br (186.223.131.18)  7.740 ms  8.436 ms  8.343 ms
 7  189.22.106.17 (189.22.106.17)  5.010 ms
    201.30.175.33 (201.30.175.33)  5.383 ms  5.910 ms
 8  200.244.80.177 (200.244.80.177)  17.021 ms * *
 9  ebt-b1881-core01.rjoen.embratel.net.br (200.230.251.118)  78.098 ms * *
10  ebt-b210-agg02.rjo.embratel.net.br (200.244.165.208)  69.730 ms  69.488 ms  69.653 ms
11  peer-b61-agg03.rjo.embratel.net.br (200.255.177.54)  99.302 ms
    ebt-b210-agg02.rjo.embratel.net.br (200.244.165.208)  69.847 ms  69.870 ms
12  172.69.3.19 (172.69.3.19)  69.420 ms
    172.69.3.15 (172.69.3.15)  69.560 ms
    peer-b61-agg03.rjo.embratel.net.br (200.255.177.54)  70.540 ms
13  172.69.3.19 (172.69.3.19)  71.010 ms
    172.69.3.23 (172.69.3.23)  70.031 ms
    172.69.3.19 (172.69.3.19)  70.375 ms
14  * * *
15  * * *
16  * * *
17  * * *
18  * * *
19  * * *
20  * * *
21  * * *
22  * * *
23  * * *
24  * * *
25  * * *
26  * * *
27  * * *
28  * * *
29  * * *
30  * * *
31  * * *
32  * * *
33  * * *
34  * * *
35  * * *
36  * * *
37  * * *
38  * * *
39  * * *
40  * * *
41  * * *
42  * * *
43  * * *
44  * * *
45  * * *
46  * * *
47  * * *
48  * * *
49  * * *
50  * * *
51  * * *
52  * * *
53  * * *
54  * * *
55  * * *
56  * * *
57  * * *
58  * * *
59  * * *
60  * * *
61  * * *
62  * * *
63  * * *
64  * * *

#### 3. www.mit.edu

traceroute to e9566.dscb.akamaiedge.net (104.104.150.157), 64 hops max, 40 byte packets
 1  192.168.0.1 (192.168.0.1)  5.082 ms  3.643 ms  3.476 ms
 2  b5d94101.virtua.com.br (181.217.65.1)  14.078 ms  9.595 ms  9.162 ms
 3  b164b015.virtua.com.br (177.100.176.21)  6.399 ms  5.304 ms  5.394 ms
 4  badf888e.virtua.com.br (186.223.136.142)  7.939 ms  6.677 ms  7.947 ms
 5  badf8314.virtua.com.br (186.223.131.20)  5.336 ms  5.130 ms  5.300 ms
 6  badf8312.virtua.com.br (186.223.131.18)  8.205 ms  7.802 ms  8.372 ms
 7  * 189.22.106.17 (189.22.106.17)  13.765 ms  6.068 ms
 8  * * 200.244.80.177 (200.244.80.177)  17.359 ms
 9  ebt-b8501-core01.rjo.embratel.net.br (200.244.211.235)  61.393 ms
    200.244.80.14 (200.244.80.14)  16.788 ms *
10  ebt-b211-agg03.rjo.embratel.net.br (200.244.18.8)  69.333 ms  74.365 ms  62.259 ms
11  * ebt-b211-agg03.rjo.embratel.net.br (200.244.18.8)  60.919 ms  60.668 ms
12  * * *
13  * * *
14  * * *
15  * * *
16  * * *
17  * * *
18  * * *
19  * * *
20  * * *
21  * * *
22  * * *
23  * * *
24  * * *
25  * * *
26  * * *
27  * * *
28  * * *
29  * * *
30  * * *
31  * * *
32  * * *
33  * * *
34  * * *
35  * * *
36  * * *
37  * * *
38  * * *
39  * * *
40  * * *
41  * * *
42  * * *
43  * * *
44  * * *
45  * * *
46  * * *
47  * * *
48  * * *
49  * * *
50  * * *
51  * * *
52  * * *
53  * * *
54  * * *
55  * * *
56  * * *
57  * * *
58  * * *
59  * * *
60  * * *
61  * * *
62  * * *
63  * * *
64  * * *

#### 4. www.cesar.org.br

traceroute: Warning: www.cesar.org.br has multiple addresses; using 108.139.119.43
traceroute to www.cesar.org.br (108.139.119.43), 64 hops max, 40 byte packets
 1  192.168.0.1 (192.168.0.1)  5.684 ms  3.536 ms  3.449 ms
 2  b5d94101.virtua.com.br (181.217.65.1)  16.747 ms  11.002 ms  13.254 ms
 3  b164b015.virtua.com.br (177.100.176.21)  5.408 ms  5.369 ms  5.297 ms
 4  badf888e.virtua.com.br (186.223.136.142)  7.756 ms  8.332 ms  7.370 ms
 5  badf8314.virtua.com.br (186.223.131.20)  5.300 ms  5.336 ms  6.140 ms
 6  badf8312.virtua.com.br (186.223.131.18)  8.037 ms  8.451 ms  8.550 ms
 7  201.30.175.33 (201.30.175.33)  5.684 ms
    189.22.106.17 (189.22.106.17)  6.651 ms  5.546 ms
 8  * * *
 9  * 200.244.80.152 (200.244.80.152)  17.151 ms *
10  * * *
11  * * *
12  * * *
13  * * *
14  * * *
15  * * *
16  * * *
17  * * *
18  * * *
19  * * *
20  * * *
21  * * *
22  * * *
23  * * *
24  * * *
25  * * *
26  * * *
27  * * *
28  * * *
29  * * *
30  * * *
31  * * *
32  * * *
33  * * *
34  * * *
35  * * *
36  * * *
37  * * *
38  * * *
39  * * *
40  * * *
41  * * *
42  * * *
43  * * *
44  * * *
45  * * *
46  * * *
47  * * *
48  * * *
49  * * *
50  * * *
51  * * *
52  * * *
53  * * *
54  * * *
55  * * *
56  * * *
57  * * *
58  * * *
59  * * *
60  * * *
61  * * *
62  * * *
63  * * *
64  * * *

### Análise

**1. Quantos saltos até cada destino?**

No traceroute para `www.unit.br`, foram identificados 13 saltos que responderam, mas o destino final não foi identificado.

No traceroute para `1.1.1.1`, foram identificados 13 saltos que responderam, mas o destino final não foi identificado.

No traceroute para `www.mit.edu`, foram identificados 11 saltos que responderam, mas o destino final não foi identificado.

No traceroute para `www.cesar.org.br`, foram identificados 9 saltos que responderam, mas o destino final não foi identificado.

Portanto, não é correto afirmar que esses são os números totais de saltos até os destinos, pois os traceroutes deixaram de receber respostas antes do destino final.

**2. Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa?**

Os quatro caminhos apresentam os seis primeiros saltos em comum:

`192.168.0.1`, `b5d94101.virtua.com.br`, `b164b015.virtua.com.br`, `badf888e.virtua.com.br`, `badf8314.virtua.com.br` e `badf8312.virtua.com.br`.

A partir do salto 7 começam a aparecer diferenças. Esse ponto de divergência representa a saída do caminho comum e o encaminhamento dos pacotes por rotas diferentes em direção aos destinos.

**3. Em qual salto o atraso dá o maior pulo? O que costuma haver ali?**

Um dos maiores aumentos observáveis ocorre entre os saltos 8 e 9. No caminho para `1.1.1.1`, por exemplo, o salto 8 apresenta aproximadamente 17 ms e o salto 9 aproximadamente 78 ms. Esse aumento pode estar relacionado à passagem para uma rede de longa distância, mudança de região ou enlace com maior distância. No resultado aparecem equipamentos da Embratel identificados como `rjo`.

**4. Há linhas com `* * *`? O que elas significam e o que elas não significam?**

Sim. As linhas `* * *` indicam que o traceroute não recebeu resposta daquela sondagem dentro do tempo esperado. Isso pode ocorrer porque o equipamento não responde ao tipo de pacote utilizado, possui filtros ou limitações de resposta, ou porque houve perda da resposta.

Os `* * *` não significam necessariamente que a conexão está quebrada ou que o roteador não está encaminhando os pacotes.

**5. Algum nome de roteador intermediário revela cidade ou operadora?**

Sim. Um exemplo é:

`ebt-b1881-core01.rjoen.embratel.net.br`

O domínio `embratel.net.br` identifica a rede/operadora Embratel e o trecho `rjo` é uma indicação associada ao Rio de Janeiro.

Também aparecem nomes contendo `virtua.com.br`, associados à infraestrutura Virtua.

**6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?**

O caminho observado para `www.mit.edu` passa inicialmente pela rede Virtua e depois por equipamentos da Embratel identificados com `rjo`, indicando passagem pela infraestrutura associada ao Rio de Janeiro.

Não é possível afirmar que esse seja o caminho geograficamente mais curto. A escolha das rotas da Internet depende de políticas de roteamento, características dos enlaces e decisões dos sistemas autônomos, e não simplesmente da menor distância geográfica.

Além disso, no teste realizado, `www.mit.edu` resolveu para `104.104.150.157`, com nome `e9566.dscb.akamaiedge.net`, indicando que o domínio estava sendo atendido por uma infraestrutura da Akamai. Portanto, o caminho observado não deve ser interpretado simplesmente como uma rota direta até um servidor físico dentro do MIT.

## C4 — Duas redes

Para comparar o comportamento da conexão em duas redes diferentes, foi realizado o mesmo teste de `ping` para `www.unit.br`.

### 1ª rede — Primeira conexão

**Comando executado:**

```bash
ping -c 20 www.unit.br
```

**Saída:**

```text
PING group24.sites.hscoscdn20.net (199.60.103.2): 56 data bytes

64 bytes from 199.60.103.2: icmp_seq=0 ttl=51 time=70.154 ms
64 bytes from 199.60.103.2: icmp_seq=1 ttl=51 time=70.081 ms
64 bytes from 199.60.103.2: icmp_seq=2 ttl=51 time=78.045 ms
64 bytes from 199.60.103.2: icmp_seq=3 ttl=51 time=75.869 ms
64 bytes from 199.60.103.2: icmp_seq=4 ttl=51 time=71.503 ms
64 bytes from 199.60.103.2: icmp_seq=5 ttl=51 time=78.096 ms
64 bytes from 199.60.103.2: icmp_seq=6 ttl=51 time=76.105 ms
64 bytes from 199.60.103.2: icmp_seq=7 ttl=51 time=78.219 ms
64 bytes from 199.60.103.2: icmp_seq=8 ttl=51 time=72.724 ms
64 bytes from 199.60.103.2: icmp_seq=9 ttl=51 time=75.917 ms
64 bytes from 199.60.103.2: icmp_seq=10 ttl=51 time=76.212 ms
64 bytes from 199.60.103.2: icmp_seq=11 ttl=51 time=70.298 ms
64 bytes from 199.60.103.2: icmp_seq=12 ttl=51 time=78.092 ms
64 bytes from 199.60.103.2: icmp_seq=13 ttl=51 time=76.138 ms
64 bytes from 199.60.103.2: icmp_seq=14 ttl=51 time=77.763 ms
64 bytes from 199.60.103.2: icmp_seq=15 ttl=51 time=78.387 ms
64 bytes from 199.60.103.2: icmp_seq=16 ttl=51 time=70.144 ms
64 bytes from 199.60.103.2: icmp_seq=17 ttl=51 time=77.463 ms
64 bytes from 199.60.103.2: icmp_seq=18 ttl=51 time=78.190 ms
64 bytes from 199.60.103.2: icmp_seq=19 ttl=51 time=73.714 ms

--- group24.sites.hscoscdn20.net ping statistics ---
20 packets transmitted, 20 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 70.081/75.156/78.387/3.096 ms
```

### 2ª rede — Segunda conexão

**Endereço obtido na segunda conexão:**

```bash
ipconfig getifaddr en0
```

```text
172.20.10.6
```

**Comando executado:**

```bash
ping -c 20 www.unit.br
```

**Saída:**

```text
PING group24.sites.hscoscdn20.net (199.60.103.254): 56 data bytes

64 bytes from 199.60.103.254: icmp_seq=0 ttl=58 time=111.799 ms
64 bytes from 199.60.103.254: icmp_seq=1 ttl=58 time=70.817 ms
64 bytes from 199.60.103.254: icmp_seq=2 ttl=58 time=78.014 ms
64 bytes from 199.60.103.254: icmp_seq=3 ttl=58 time=114.123 ms
64 bytes from 199.60.103.254: icmp_seq=4 ttl=58 time=85.211 ms
64 bytes from 199.60.103.254: icmp_seq=5 ttl=58 time=65.907 ms
64 bytes from 199.60.103.254: icmp_seq=6 ttl=58 time=93.706 ms
64 bytes from 199.60.103.254: icmp_seq=7 ttl=58 time=68.555 ms
64 bytes from 199.60.103.254: icmp_seq=8 ttl=58 time=111.882 ms
64 bytes from 199.60.103.254: icmp_seq=9 ttl=58 time=78.252 ms
64 bytes from 199.60.103.254: icmp_seq=10 ttl=58 time=110.384 ms
64 bytes from 199.60.103.254: icmp_seq=11 ttl=58 time=95.537 ms
64 bytes from 199.60.103.254: icmp_seq=12 ttl=58 time=134.843 ms
64 bytes from 199.60.103.254: icmp_seq=13 ttl=58 time=91.003 ms
64 bytes from 199.60.103.254: icmp_seq=14 ttl=58 time=125.790 ms
64 bytes from 199.60.103.254: icmp_seq=15 ttl=58 time=126.603 ms
64 bytes from 199.60.103.254: icmp_seq=16 ttl=58 time=121.083 ms
64 bytes from 199.60.103.254: icmp_seq=17 ttl=58 time=68.040 ms
64 bytes from 199.60.103.254: icmp_seq=18 ttl=58 time=80.127 ms
64 bytes from 199.60.103.254: icmp_seq=19 ttl=58 time=80.669 ms

--- group24.sites.hscoscdn20.net ping statistics ---
20 packets transmitted, 20 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 65.907/95.617/134.843/21.614 ms
```

### Comparação dos resultados

| Rede | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---:|---:|---:|---:|---:|
| Primeira conexão | 70,081 ms | 75,156 ms | 78,387 ms | 0% | 8,306 ms |
| Segunda conexão | 65,907 ms | 95,617 ms | 134,843 ms | 0% | 68,936 ms |

### Análise

Os dois testes foram realizados para o mesmo destino, `www.unit.br`, porém apresentaram comportamentos diferentes.

Na primeira rede, o atraso foi relativamente estável. O tempo médio foi de **75,156 ms**, com mínimo de **70,081 ms** e máximo de **78,387 ms**. A variação foi de apenas **8,306 ms** e não houve perda de pacotes.

Na segunda rede, o menor tempo foi um pouco menor, **65,907 ms**, mas o atraso médio aumentou para **95,617 ms** e o máximo chegou a **134,843 ms**. A variação também foi muito maior, chegando a **68,936 ms**. Assim como na primeira rede, não houve perda de pacotes.

A diferença mostra que o desempenho de uma rede não depende apenas de conseguir entregar os pacotes. A **latência e a variação do atraso** também podem mudar de acordo com a rede utilizada, os caminhos percorridos, os equipamentos e o nível de utilização da infraestrutura.

Esse resultado está relacionado à **comutação de pacotes**, pois os recursos da rede são compartilhados por diferentes usuários e fluxos de dados. Por isso, mesmo sem ocorrer perda de pacotes, pode existir variação no tempo necessário para que cada pacote percorra o caminho e a resposta retorne.

Portanto, a primeira rede apresentou **maior estabilidade**, enquanto a segunda apresentou **maior variação e maior atraso médio**. Isso demonstra que duas redes diferentes podem oferecer experiências diferentes para acessar o mesmo destino.



## Parte D — Primeira leitura da Conecta Agreste

## D1 — Classificação dos cinco problemas

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | Link da matriz cai, os três centros param | **Rede** (~70%) + **Processo** (~30%) | A causa imediata é de rede: o enlace cai. Mas o motivo de *toda a operação parar* não é a queda em si — é o ERP estar centralizado na matriz sem nenhum plano de contingência local. Isso é uma decisão de arquitetura/processo, não uma falha de rede. Prova disso: mesmo com o link voltando, o problema se repete (4x no ano), o que indica ausência de failover, não só instabilidade de enlace. |
| P2 | Wi-Fi falha no fundo do galpão | **Rede** (100%) | Isso é o retrato clássico de RF: cobertura insuficiente, obstrução física (estoque, prateleiras metálicas), possível saturação de canal. Não há componente de software ou processo envolvido — o app dos coletores não muda o comportamento do link. É rede pura. |
| P3 | Ninguém sabe qual IP é de quê / sobreposição de faixas | **Processo** (~60%) + **Rede** (~40%) | A causa raiz declarada é processual: "não há documentação", "faixas foram sendo criadas conforme a necessidade". Isso é falta de IPAM/governança, não falha técnica. Mas o *sintoma* — duas unidades não se enxergarem por sobreposição de faixa — é um problema de endereçamento IP, que é técnico/rede. Por isso as duas naturezas coexistem: o processo criou a falha de rede. |
| P4 | Vendedor não sincroniza no interior | **Software** (~70%) + **Rede** (~30%) | O enunciado avisa exatamente isso: "a causa está em como o aplicativo lida com sinal instável". O sinal ruim no interior é uma condição de rede que a empresa não controla (é rural, é operadora móvel). O que é corrigível é o aplicativo não ter sido projetado para lidar com conectividade intermitente (fila local, sincronização assíncrona, retry). Por isso é majoritariamente software — é aí que a correção mora. |
| P5 | Não há monitoração | **Processo** (~80%) + **Software** (~20%) | "A empresa descobre que caiu quando alguém liga reclamando" é a descrição de uma prática inexistente — não existe rotina, responsável, nem critério de alerta. Isso é processo. A parcela de software entra porque, na prática, montar monitoração exige uma ferramenta — mas a ausência dela hoje é organizacional, não técnica. |

**Observação sobre o risco de classificar errado:** se alguém tratar o P4 como "problema de link" e comprar mais banda para o interior, nada muda — a causa está no app, não no sinal. A classificação errada gasta orçamento no lugar errado.

---

## D2 — O problema mais caro

**P1** é o mais caro. Isso pode ser sustentado com números do próprio dossiê, não com opinião:

- **Quantas pessoas afeta:** os três centros de distribuição inteiros — 52 + 38 + 22 = **112 pessoas** ficam sem conseguir trabalhar, porque separação, nota fiscal e expedição dependem do ERP na matriz.
- **Quanto tempo já custou:** aconteceu **4 vezes no último ano**, sendo o pior evento de **6 horas**. Isso já é, por si só, uma violação da restrição que o cliente declarou — "a operação não pode parar mais de 1h em horário comercial" — o que eleva P1 de "incômodo" para "descumprimento de requisito contratual".
- **O que impede de acontecer:** a cadeia inteira — separar, faturar (gerar nota fiscal, ou seja, **receita parada**) e expedir (entrega às farmácias clientes). Não é degradação parcial, é parada total nos três centros ao mesmo tempo.

Nenhum outro problema tem esse tipo de evidência quantificada no texto: P2 e P3 não têm tempo/frequência associados, P4 é descrito como persistente mas sem número, e P5 não tem custo direto — o custo dele é *multiplicador* dos outros (ele faz o P1 durar mais, porque ninguém percebe rápido).

### Mais caro é o mesmo que mais urgente?

Não necessariamente — e aqui cabem dois argumentos válidos:

1. **P1 também é o mais urgente**, porque, além de caro, ele viola diretamente uma restrição dura do cliente (o limite de 1h de parada). Um problema que já descumpriu essa restrição quatro vezes não pode esperar.

2. **P5 é o mais urgente de resolver primeiro**, mesmo sem ser o mais caro isoladamente, porque ele é o problema que amplia todos os outros: sem monitoração, o P1 leva mais tempo para ser percebido (e por isso dura 6h em vez de, digamos, 20 minutos). É também o mais barato e rápido de mitigar — não depende de redesenho de rede ou arquitetura de nuvem, só de instrumentação. Resolver P5 primeiro reduz o impacto de P1, P2 e P4 automaticamente, mesmo antes de qualquer um deles ser corrigido de fato.

**Resposta adotada:** resolver P5 primeiro (argumento 2), porque é o que gera alavancagem — um investimento pequeno que reduz o custo dos outros quatro problemas enquanto eles ainda não foram resolvidos. O enunciado admite as duas linhas de raciocínio como corretas, desde que bem argumentadas; esta é a que considero mais forte porque ataca a causa que faz todo o resto custar mais.