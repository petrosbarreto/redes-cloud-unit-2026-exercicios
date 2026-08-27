# Lista 01 — Aula 01

**Nome:** Eduardo Farias Lima Albuquerque

## Parte A — Linha do tempo comentada

### 1. Comutação de pacotes(1960s)

**O problema que resolvia:** A ineficiência da comutação de circuitos, pela largura da banda continuar reservada durante todo o tempo da conexão, mesmo quando não tem nenhum dado ou voz sendo passado.

**A solução criada:** A comutação de pacotes resolveu isso dividindo as mensagens em partes menores, de modo que o canal só seja ocupado quando a algo sendo transmitido.

**O que ele criou:** A comutação de pacotes quando muita gente usa a rede ao mesmo tempo, os pacotes podem ter perdas de pacotes ou atraso.

### 2.ARPANET (1969)

**O problema que resolvia:** A falta de comunicação entre computadores de centros de pesquisa diferentes.

**A solução criada:** ARPANET estabeleceu um link de comunicação entre vários computadores e permitiu que eles compartilhassem informações entre si, dividindo mensagens em pequeno pacotes de dados, que eram transmitidas pela rede até o destino pretendido.

**O que ele que criou:** Trouxe o problema de garantir a segurança dos dados, já que os computadores estavam interligadas e vulneráveis a acessos remotos.

### 3.Ethernet (1973)

**O problema que resolvia:** O problema era conectar computadores e trocar dados mais rápidos com baixo custo, também para compartilhar recursos(como impressoras) dentro de uma mesma sala, formando uma rede local.

**A solução criada:** Um padrão de rede local usando cabos coaxiais e depois de pares trançados, permitindo que os computadores trocassem dados diretamente no mesmo ambiente físico.

**O que ele criou:** A base para as redes locais que é usada hoje em dia em escritórios e em casas , seja por cabo de rede ou por Wi-Fi.

### 4.TCP/IP proposto (1974)

**O problema que resolvia:** Diferentes redes  não conseguiam se conectar entre eles mesmo porque usavam linguagens e regras totalmente diferentes.

**A solução criada:** Permitir que diferentes computadores, redes de marcas e sistemas operacionais variados conseguissem se conectar entre eles de forma padronizada, confiável e eficiente.

**O que ele criou:** Falta de segurança nativa, entrega pacotes da melhor forma possível, mas não prioriza tráfego sensível 

### 5.DNS (1983)

**O problema que resolvia:** Os nomes e endereços era mantido por meio do arquvio HOST.TXT. Com o aumento da rede, manter e distribuir esse arquivo atualizado para todos os computadores ficou inviável.

**A solução criada:** Criou uma hierarquia através de nomes. Os nomes são organizados em níveis e vários servidores podem ser responsáveis por diferentes parte dessa hierarquia. Além de que não é necessário que cada computador tivesse todos os nomes existentes na internet.

**O que ele criou:** Dependência de serviço de resolução de nomes. Surgiram problemas de cache, falhas temporárias e segurança.

### 6.WEB(1991)

**O problema que resolvia:** A internet era um ambiente puramente textual, complexo e difícil de navegar, as pessoas precisavam digitar linhas de códigos complicadas. A rede era para acadêmicos, militares e cientistas.

**A solução criada:** Criação de um sistema de páginas públicas interligadas por links clicáveis que podiam exibir textos, imagens e sons de forma visual. era so usar o navegador para clicar e ir de uma informação para outra.

**O que ele criou:** Uma explosão de dados na internet, gerando atraso nas redes da época, vírus em paginas, roubo de dados e fraudes.


## Parte B — Circuitos × pacotes

### B1 — Cirurgia assistida à distância

**Modelo escolhido:** Comutação de circuitos, porque o cenário exige um tempo de resposta baixo e previsível para que o instrumento responda aos movimentos do cirurgião em tempo real.

**Por que o outro modelo é pior aqui:** A comutação de pacotes pode apresentar alta latência e imprevisibilidade no tempo de entrega, o que seria inadequado para uma cirurgia em tempo real.

**O que se perde com a escolha:** A comutação de circuitos pode ter um custo maior e desperdiçar capacidade quando o circuito não está sendo utilizado.

### B2 — Backup noturno de 400 GB

**Modelo escolhido:** Comutação de pacotes. O backup pode tolerar uma latência maior, porque existe uma janela de 23h às 05h para realizar a transferência. Não é preciso reservar um circuito exclusivo.

**Por que o outro modelo é pior aqui:** A comutação de circuitos oferece baixa latência e reserva um circuito exclusivo, mas não seria preciso para um backup que pode ser realizado durante uma janela de várias horas, além de utilizar a capacidade da rede de forma menos eficiente.

**O que se perde com a escolha:** Perde-se a previsibilidade do tempo de transferência, porque a comutação de pacotes pode sofrer variações de atraso e congestionamento.

### B3 — Sincronização dos vendedores
**Modelo escolhido:** Comutação de pacotes. Eficiência no uso da rede, pois são pequenas quantidades de dados enviadas ao longo do dia e não é necessária uma comunicação fixa em tempo real.

**Por que o outro modelo é pior aqui:** A comutação de circuitos exigiria vários circuitos reservados, consumindo capacidade da rede e reduzindo sua eficiência.

**O que se perde com a escolha:** Perde-se a garantia de um tempo de entrega previsível, pois a comutação de pacotes pode sofrer atrasos ou perdas de pacotes.

### B4 — Telefonia VoIP

**Modelo escolhido:** Comutação de pacotes. Precisa de qualidade e eficiência para várias chamadas compartilharem a mesma rede ao mesmo tempo.

**Por que o outro modelo é pior aqui:** Comutação de circuitos exigiria reservar capacidade exclusiva para cada uma das 30 chamadas, o que seria menos eficiente quando comparado ao compartilhamento da rede por pacotes.

**O que se perde com a escolha:** A comutação de pacotes é mais eficiente nessa situação, mas não é tão previsível quanto a comutação de circuitos, podendo ocorrer variações no atraso.

### B5 — Comentário opcional

O VoIP se tornou viável porque as redes ficaram mais rápidas, passaram a ter maior capacidade e conseguimos lidar melhor com os atrasos e variações da rede.

## Parte C — Laboratório: o caminho real

### C1 — Onde estou

**Endereço IPv4:** 192.168.0.103

**Máscara:** 255.255.255.0

**Gateway:** 192.168.0.1

**Tipo de endereço:** Privado.

**Justificativa:** Meu endereço é privado porque o IPv4 começa com 192.168, que pertence à faixa de endereços reservados para redes privadas.

**Análise da tabela de rotas:** A rota padrão mostra que o gateway 192.168.0.1 é utilizado para encaminhar o tráfego destinado a outras redes.

### C2 — Alcance e atraso

| Destino       | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
| ------------- | -----: | ----: | -----: | ----: | -------------------: |
| `1.1.1.1`     |   2 ms |  7 ms |  74 ms |    0% |            **72 ms** |
| `www.unit.br` |   2 ms |  2 ms |   2 ms |    0% |             **0 ms** |
| `www.mit.edu` |  39 ms | 39 ms |  41 ms |    0% |             **2 ms** |

### C3 — Quatro caminhos

Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.2]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.0.1 
  2     5 ms     2 ms     2 ms  100.65.0.1 
  3     2 ms     1 ms     1 ms  172.28.100.9 
  4     4 ms     9 ms     3 ms  172.28.100.1 
  5     *        *        *     Esgotado o tempo limite do pedido.
  6     2 ms     3 ms     2 ms  201.16.40.53 
  7     2 ms     2 ms     2 ms  199.60.103.2 


Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.0.1 
  2     4 ms     3 ms     3 ms  100.65.0.1 
  3     1 ms     1 ms     2 ms  172.28.100.9 
  4    12 ms     5 ms     4 ms  172.28.100.1 
  5     *        *        *     Esgotado o tempo limite do pedido.
  6     2 ms     2 ms     2 ms  201.16.40.53 
  7     2 ms     2 ms     1 ms  one.one.one.one [1.1.1.1] 

Rastreando a rota para e9566.dscb.akamaiedge.net [104.104.150.157]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.0.1 
  2     6 ms     3 ms     2 ms  100.65.0.1 
  3     2 ms     1 ms     1 ms  172.28.100.9 
  4     4 ms     9 ms     9 ms  172.28.100.1 
  5     *        *        *     Esgotado o tempo limite do pedido.
  6    39 ms    39 ms    50 ms  ae7-0.core01.rjo1.commcorp.net.br [201.16.2.73] 
  7    39 ms    39 ms    38 ms  201.16.40.99 
  8    42 ms    39 ms    42 ms  ae7.r02.border.rio01.sdn.netarch.akamai.com [23.207.224.19] 
  9    38 ms    38 ms    38 ms  192.168.224.133 
 10    38 ms    38 ms    38 ms  192.168.225.27 
 11    39 ms    39 ms    39 ms  a104-104-150-157.deploy.static.akamaitechnologies.com [104.104.150.157] 

Rastreando a rota para www.cesar.org.br [108.139.119.46]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.0.1 
  2     3 ms     3 ms     3 ms  100.65.0.1 
  3     1 ms     1 ms     1 ms  172.28.100.9 
  4     4 ms     4 ms     3 ms  172.28.100.1 
  5     *        *        *     Esgotado o tempo limite do pedido.
  6    12 ms    12 ms    12 ms  201.16.2.7 
  7     *        *        *     Esgotado o tempo limite do pedido.
  8     *        *        *     Esgotado o tempo limite do pedido.
  9    12 ms    12 ms    12 ms  15.230.197.6 
 10    12 ms    12 ms    12 ms  server-108-139-119-46.for50.r.cloudfront.net [108.139.119.46] 

1. Quantos saltos até cada destino? 

UNIT → 7
Cloudflare (1.1.1.1) → 7
MIT → 11
CESAR → 10

2. Quantos saltos os quatro caminhos têm **em comum** no início? O que esse ponto de divergência representa?

   O ponto de divergência representa o momento em que os caminhos começam a seguir rotas diferentes para chegar aos seus respectivos destinos.

3. Em qual salto o atraso **dá o maior pulo**? O que costuma haver ali?

O maior pulo foi no salto 6, provavelmente porque o tráfego chegou a um roteador associado ao Rio de Janeiro, aumentando a distância do caminho e, resultando, o atraso.

4. Há linhas com `* * *`? O que elas significam — e o que elas **não** significam?

Significa que o tempo limite foi esgotado, não significa que a rede caiu naquele ponto.

5. Algum nome de roteador intermediário revela cidade ou operadora? Cole a linha.

6    39 ms    39 ms    50 ms  ae7-0.core01.rjo1.commcorp.net.br [201.16.2.73] 

6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?

No salto 6 passa fisicamente pelo Rio de Janeiro e depois pela rede da operadora.

### C4 — Duas redes

## Parte D — Primeira leitura da Conecta Agreste

### D1 — Classificação dos problemas

P1 → Rede
P2 → Rede
P3 → Processo
P4 → Rede + Software
P5 → Processo

### D2 — Problema mais caro e mais urgente

O P1 é o problema mais caro e também o mais urgente, porque quando o link da matriz cai, os três centros param. Isso impede atividades importantes como separação, emissão de notas fiscais e expedição.  eu resolveria o P1 primeiro.