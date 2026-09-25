## Parte A

### 1. Comutação de Pacotes

**O problema que resolvia:** antes da comutação de pacotes, era utilizado a comutação em circuítos, nela a rede estabelece um caminho dedicado entre elas durante toda a comunicação. O caminho dedicado desperdiçava capacidade quando não tinha dados sendo transmitidos.

**A solução:** dividir a informações em pacotes e enviar eles através das redes, onde cada pacote pode percorrer caminhos diferentes até o ponto de chegada.

**O que isso criou:** uma nova forma de construir redes de computadores compartilhadas e distribuídas. Também criou a necessidade de mecanismos para endereçar, encaminhar, ordenar e remontar pacotes no destino.

### 2. Container e Orquestração

**O problema que resolvia:** aplicações passaram a ser distribuídas em vários serviços e servidores. Surgiam problemas de dependências, diferenças entre ambientes, implantação manual, escalabilidade e recuperação de serviços que falhavam. Rodar uma aplicação em um servidor não garantia que ela funcionaria da mesma forma em outro.

**A solução:** contêineres empacotam a aplicação junto com suas dependências em uma unidade isolada e reproduzível. Depois, ferramentas de orquestração passaram a automatizar a execução de muitos contêineres: distribuir serviços, escalar réplicas, reiniciar contêineres com falha e fazer atualizações.

**O que isso criou:** uma forma padronizada de executar e operar aplicações distribuídas em larga escala, impulsionando arquiteturas de microserviços e o modelo moderno de cloud computing. Também criou uma nova camada de infraestrutura: além de desenvolver a aplicação, tornou-se necessário gerenciar imagens, contêineres, clusters, serviços, redes e armazenamento.

### 3. ARPANET

**O problema que resolvia:** computadores de diferentes instituições trabalhavam de forma isolada, e não havia uma rede que permitisse compartilhar recursos e trocar dados entre computadores de redes diferentes. Além disso, havia interesse em uma comunicação que continuasse funcionando mesmo diante de falhas em partes da rede.

**A solução:** criar uma rede de computadores baseada em comutação de pacotes, conectando diferentes instituições através de nós intermediários chamados IMPs (Interface Message Processors). Os dados eram divididos em pacotes e encaminhados pela rede, em vez de depender de um circuito dedicado.

**O que isso criou:** a ARPANET, uma das primeiras redes de computadores de longa distância baseada em comutação de pacotes. Ela estabeleceu uma base prática para a interconexão de redes, que posteriormente evoluiu para a Internet.

### 4. Nuvem comercial

**O problema que resolvia:** empresas precisavam comprar e manter seus próprios servidores para executar aplicações, mas isso exigia alto investimento inicial, infraestrutura física, manutenção e planejamento de capacidade. Se a demanda aumentasse, era necessário comprar mais hardware — muitas vezes antes mesmo de saber se ele seria necessário.

**A solução:** oferecer infraestrutura de computação como serviço sob demanda pela Internet. Em 2006, a Amazon lançou o AWS, com serviços como o Amazon EC2, permitindo alugar capacidade computacional em vez de comprar servidores. A capacidade podia ser aumentada ou reduzida conforme a demanda.

**O que isso criou:** o modelo moderno de cloud computing comercial, transformando infraestrutura de servidores em serviços que podem ser provisionados sob demanda e pagos conforme o uso. Isso abriu caminho para a rápida expansão de SaaS, PaaS, microserviços e aplicações globalmente escaláveis.

### 5. Web

**O problema que resolvia:** a Internet já permitia que computadores e redes trocassem informações, mas não existia uma forma simples e padronizada de navegar e acessar documentos interligados. Os recursos estavam espalhados em diferentes sistemas, exigindo conhecimentos técnicos para encontrá-los e utilizá-los.

**A solução:** Tim Berners-Lee criou a World Wide Web, baseada em três componentes principais: HTML para estruturar documentos, HTTP para transferi-los e URLs para identificá-los. O navegador permitia acessar documentos e seguir links entre eles.

**O que isso criou:** uma camada de informação e navegação sobre a Internet, tornando possível acessar documentos interligados através de páginas e links. Isso criou a base da Web que evoluiu para sites, aplicações web, plataformas e serviços online que usamos atualmente.

### 6. Banda larga e mobilidade

**O problema que resolvia:** o acesso à Internet ainda era limitado por conexões discadas lentas e pouco disponíveis, enquanto o uso de computadores e celulares crescia. A Internet precisava suportar mais dados, como imagens, áudio, vídeo e serviços online, e deixar de depender de uma conexão fixa.

**A solução:** a expansão da banda larga, com tecnologias como ADSL, cable modem e fibra, aumentou significativamente a velocidade e a disponibilidade das conexões. Ao mesmo tempo, a evolução das redes móveis, especialmente 3G, permitiu acessar a Internet através de celulares fora de uma conexão fixa.

**O que isso criou:** uma Internet mais rápida, contínua e acessível, capaz de suportar serviços ricos em conteúdo e aplicações online. A combinação de banda larga e mobilidade também preparou o terreno para a explosão dos smartphones, redes sociais, streaming, aplicativos móveis e computação em nuvem na década seguinte.

## Parte B

### Cenário B1:
Creio que neste caso o modelo de comutação ideal seja o modelo em circuito, pois é uma situação que precisão, baixa latência e estabilidade de conexão é essencial para a realização da cirurgia. o que se perde com essa escolha é a eficiência e flexibilidade. Um circuito dedicado pode ficar subutilizado quando não há transmissão, além de consumir recursos exclusivamente para aquela conexão.

### Cenário B2:
Neste caso seria a comutação de pacotes, pois a resiliência que ele oferece é o ideal para fazer backups. caso um enlace caia, os pacotes simplesmente irão procurar outro caminho. o que se perde é a previsibilidade do tempo de conclusão. Se houver congestionamento ou falhas, o backup pode demorar mais ou precisar retransmitir dados. Em troca, a infraestrutura pode ser compartilhada com outras aplicações.

### Cenário B3:
Neste caso seria a comutação de pacotes, pois são pequenas quantidades de dados sendo transmitidas durante o dia. Utilizar a comutação em circuito seria um desperdício, pois na maior parte do tempo a conexão estaria ociosa e consumindo recursos à toa.

### Cenário B4:
Neste caso seria a comutação de pacotes, pois o cenário exige suportar várias chamadas simultâneas

## Parte C
### C1
Resultado da saída: ipconfig /all
```bash
Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : User-PC
   Sufixo DNS primário . . . . . . . . . . . . : 
   Tipo de nó. . . . . . . . . . . . . . . . . : híbrido
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não

Adaptador Ethernet Ethernet:

   Sufixo DNS específico de conexão. . . . . . : 
   Descrição . . . . . . . . . . . . . . . . . : Realtek Gaming 2.5GbE Family Controller
   Endereço Físico . . . . . . . . . . . . . . : 74-56-3C-F2-6A-7F
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::6fc8:e5f4:35ff:65b9%4(Preferencial) 
   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.4.2(Preferencial) 
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Concessão Obtida. . . . . . . . . . . . . . : quarta-feira, 16 de setembro de 2026 01:36:35
   Concessão Expira. . . . . . . . . . . . . . : sábado, 19 de setembro de 2026 08:52:50
   Gateway Padrão. . . . . . . . . . . . . . . : 192.168.4.1
   Servidor DHCP . . . . . . . . . . . . . . . : 192.168.4.1
   IAID de DHCPv6. . . . . . . . . . . . . . . : 125064764
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-2F-F8-44-1F-74-56-3C-F2-6A-7F
   Servidores DNS. . . . . . . . . . . . . . . : 192.168.4.1
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado
```

Resultado da saída: route print
```bash
===========================================================================
Lista de interfaces
  4...74 56 3c f2 6a 7f ......Realtek Gaming 2.5GbE Family Controller
  1...........................Software Loopback Interface 1
===========================================================================

Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0      192.168.4.1      192.168.4.2     25
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
        127.0.0.1  255.255.255.255      No vínculo         127.0.0.1    331
  127.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
      192.168.4.0    255.255.255.0      No vínculo       192.168.4.2    281
      192.168.4.2  255.255.255.255      No vínculo       192.168.4.2    281
    192.168.4.255  255.255.255.255      No vínculo       192.168.4.2    281
        224.0.0.0        240.0.0.0      No vínculo         127.0.0.1    331
        224.0.0.0        240.0.0.0      No vínculo       192.168.4.2    281
  255.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
  255.255.255.255  255.255.255.255      No vínculo       192.168.4.2    281
===========================================================================
Rotas persistentes:
  Nenhuma

Tabela de rotas IPv6
===========================================================================
Rotas ativas:
 Se destino de rede de métrica      Gateway
  1    331 ::1/128                  No vínculo
  4    281 fe80::/64                No vínculo
  4    281 fe80::6fc8:e5f4:35ff:65b9/128
                                    No vínculo
  1    331 ff00::/8                 No vínculo
  4    281 ff00::/8                 No vínculo
===========================================================================
Rotas persistentes:
  Nenhuma
```

Meu endereço: 192.168.4.2(Preferencial)
Máscara: 255.255.255.0
Gateway: 192.168.4.1
Creio que o meu endereço é privado, pois é o endereço da minha rede interna.

### C2
| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---:|---:|---:|---:|---:|
| 1.1.1.1 | 2 ms | 2 ms | 3 ms | 0% | **1 ms** |
| www.unit.br | 2 ms | 2 ms | 9 ms | 0% | **7 ms** |
| www.mit.edu | 14 ms | 15 ms | 27 ms | 0% | **13 ms** |

O destino com a maior variação foi o www.mit.edu. A variação existe porque, mesmo que os pacotes sigam aproximadamente o mesmo caminho, a rede é dinâmica. Cada pacote pode encontrar diferentes níveis de congestionamento, filas nos roteadores, processamento e condições momentâneas dos enlaces. Por isso, o tempo de ida e volta pode mudar entre os pacotes.

### C3
Saída traceroute www.unit.br
```bash
Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.2]
com no máximo 30 saltos:

  1     3 ms    <1 ms    <1 ms  192.168.4.1 
  2     1 ms    <1 ms     1 ms  192.168.3.1 
  3     2 ms     2 ms     3 ms  172.16.255.75 
  4     *        *        2 ms  172.16.131.70 
  5     3 ms     2 ms     2 ms  172.16.132.213 
  6     3 ms     2 ms     2 ms  172.16.128.102 
  7     4 ms     2 ms     2 ms  172.16.122.17 
  8     8 ms     5 ms     3 ms  ip-191.6.51.245.dtel.com.br [191.6.51.245] 
  9     2 ms     3 ms     2 ms  199.60.103.2 

Rastreamento concluído.
```

Saída traceroute 1.1.1.1
```bash
Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.4.1 
  2    <1 ms    <1 ms    <1 ms  192.168.3.1 
  3     3 ms     2 ms     2 ms  172.16.255.75 
  4     *        *        *     Esgotado o tempo limite do pedido.
  5     2 ms    11 ms     2 ms  172.16.132.213 
  6    13 ms    23 ms     2 ms  172.16.128.102 
  7    20 ms     3 ms     4 ms  172.16.122.17 
  8     3 ms     3 ms     3 ms  ip-191.6.51.245.dtel.com.br [191.6.51.245] 
  9     3 ms     2 ms     2 ms  one.one.one.one [1.1.1.1] 

Rastreamento concluído.
```

Saída traceroute www.mit.edu
```bash
Rastreando a rota para e9566.dscb.akamaiedge.net [104.79.247.139]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.4.1 
  2     1 ms     1 ms    <1 ms  192.168.3.1 
  3     2 ms     2 ms     2 ms  172.16.255.75 
  4     3 ms     2 ms     2 ms  172.16.131.70 
  5     3 ms     2 ms     2 ms  172.16.132.213 
  6     3 ms     3 ms     3 ms  172.16.128.102 
  7     3 ms     3 ms     3 ms  172.16.128.101 
  8     *        *        *     Esgotado o tempo limite do pedido.
  9    15 ms    15 ms    15 ms  172.16.126.58 
 10    15 ms    15 ms    14 ms  172.16.133.53 
 11    14 ms    14 ms    14 ms  ip-191.6.55.65.dtel.com.br [191.6.55.65] 
 12    15 ms    14 ms    14 ms  lo1.r02.stem01.for01.fab.netarch.akamai.com [2.16.186.19] 
 13    15 ms    14 ms    15 ms  lo1.r01.spine02.for01.fab.netarch.akamai.com [2.16.186.6] 
 14    15 ms    15 ms    14 ms  lo1.r02.leaf01.for01.fab.netarch.akamai.com [2.16.186.23] 
 15    15 ms    15 ms    14 ms  vlan100.r05.tor01.for01.fab.netarch.akamai.com [2.16.187.33] 
 16    17 ms    14 ms    14 ms  a104-79-247-139.deploy.static.akamaitechnologies.com [104.79.247.139] 

Rastreamento concluído.
```

Saída traceroute www.avanade.com
```bash
Rastreando a rota para mr-z01.tm-azurefd.net [150.171.110.40]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.4.1 
  2     1 ms    <1 ms    <1 ms  192.168.3.1 
  3     3 ms     3 ms     2 ms  172.16.255.75 
  4     *        *        *     Esgotado o tempo limite do pedido.
  5     3 ms     3 ms     3 ms  172.16.132.213 
  6     3 ms     8 ms     4 ms  172.16.128.102 
  7     3 ms     2 ms     2 ms  172.16.128.101 
  8     *        *        *     Esgotado o tempo limite do pedido.
  9    36 ms    41 ms    36 ms  172.16.123.38 
 10    35 ms    35 ms    35 ms  172.16.130.254 
 11    36 ms     *        *     as8075.saopaulo.sp.ix.br [187.16.218.139] 
 12   107 ms    36 ms     *     ae25-0.ear03.sao30.ntwk.msn.net [104.44.52.44] 
 13    38 ms    38 ms    37 ms  be22.ibr02.sao30.ntwk.msn.net [104.44.34.22] 
 14    40 ms    38 ms    40 ms  be3.owr02.cpq02.ntwk.msn.net [51.10.37.61] 
 15    39 ms    39 ms    39 ms  be1011.rwa01.cpq02.ntwk.msn.net [51.10.8.114] 
 16     *        *        *     Esgotado o tempo limite do pedido.
 17     *        *        *     Esgotado o tempo limite do pedido.
 18     *        *        *     Esgotado o tempo limite do pedido.
 19     *        *        *     Esgotado o tempo limite do pedido.
 20    37 ms    38 ms    38 ms  150.171.110.40 

Rastreamento concluído.
```

### 1. Quantos saltos até cada destino? <br>
`www.unit.br` ->	9 <br>
`1.1.1.1` ->	9 <br>
`www.mit.edu` ->	16 <br>
`www.avanade.com` ->	20 <br>

### 2. Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa? <br>
```text
Os quatro caminhos são iguais até o salto 3. Creio que represente que como o destino dos pacotes são diferentes eles são encaminhados para redes diferentes.
```
### 3. Em qual salto o atraso dá o maior pulo? O que costuma haver ali?
```text
O maior salto acontece de são paulo para microsoft.Creio que o motivo disso seja a distância física ou congestionamento de rede.
```

### 4. Há linhas com * * *? O que elas significam — e o que elas não significam?
```text
Há sim. pelo o que pesquisei significa que não houver resposta dentro do tempo esperado.
```

### 5. Algum nome de roteador intermediário revela cidade ou operadora? Cole a linha.
```text
Sim.
11    36 ms     *        *     as8075.saopaulo.sp.ix.br [187.16.218.139]
```

### 6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?
```text
O caminho para www.mit.edu passa pela rede da operadora e depois pela infraestrutura da Akamai. Se é o mais curto eu não sei dizer, pois os pacotes podem ter pegado um caminho mais longo devido a problemas de rede no caminho.
```

## Parte D