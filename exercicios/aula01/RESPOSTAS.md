# Exercício — Aula 01: Evolução das Redes e Comutação

**Disciplina:** Redes e Cloud Computing (`F105414`) — UNIT 2026

**Aluno:** João Victor da Rocha Nicolau

---

# Parte A — Linha do tempo comentada

### Ethernet (1973)

**O problema que resolvia:** Não existia um padrão único para conectar computadores em uma mesma rede. Isso dificultava a comunicação entre diferentes dispositivos.

**A solução:** A Ethernet criou um padrão para conectar dispositivos e transmitir dados em redes locais. Isso facilitou a comunicação entre computadores, impressoras e outros equipamentos.

**O que isso criou:** Com o crescimento das redes, surgiram problemas como congestionamento e colisões de dados. Também existem limitações relacionadas à distância dos cabos.

---

### TCP/IP (1974)

**O problema que resolvia:** Computadores e redes diferentes precisavam de uma maneira comum para trocar informações. Sem padrões, a comunicação entre redes seria muito mais difícil.

**A solução:** O TCP/IP criou um conjunto de regras para que diferentes dispositivos e redes pudessem se comunicar. Ele se tornou a principal base de funcionamento da internet.

**O que isso criou:** Com a expansão da internet, aumentaram os desafios relacionados à segurança, congestionamento e gerenciamento das redes. Também surgiu a necessidade de criar novas soluções para acompanhar esse crescimento.

---

### CIDR (1993)

**O problema que resolvia:** O antigo sistema de classes de IP podia desperdiçar muitos endereços e dificultava o crescimento das redes. Era necessário utilizar os endereços de maneira mais eficiente.

**A solução:** O CIDR permite dividir os endereços IP de forma mais flexível, utilizando prefixos como `/24` ou `/16`. Isso melhora a organização e reduz o desperdício de endereços.

**O que isso criou:** A organização das redes ficou mais eficiente, mas também exigiu maior conhecimento técnico. Administradores precisam planejar corretamente os prefixos e a divisão das redes.

---

### NAT (1994)

**O problema que resolvia:** O número de endereços IPv4 disponíveis era limitado. Milhões de dispositivos precisavam acessar a internet sem que cada um tivesse um IP público.

**A solução:** O NAT permite que vários dispositivos utilizem um único endereço IP público para acessar a internet. Ele faz a tradução entre os endereços internos e o endereço público.

**O que isso criou:** O NAT dificulta algumas conexões diretas entre dispositivos na internet. Isso pode causar problemas para servidores, jogos e alguns tipos de aplicações.

---

### IPv6 (1998)

**O problema que resolvia:** O IPv4 possui uma quantidade limitada de endereços IP, que começou a ficar insuficiente com o crescimento da internet.

**A solução:** O IPv6 utiliza endereços de 128 bits, permitindo uma quantidade enorme de endereços. Assim, consegue atender muito mais dispositivos conectados à internet.

**O que isso criou:** A adoção do IPv6 exige mudanças em equipamentos, sistemas e redes que ainda utilizam IPv4. Por isso, a transição entre os dois pode ser complexa.

---

### Nuvem Comercial (2006)

**O problema que resolvia:** Empresas precisavam comprar, instalar e manter seus próprios servidores e equipamentos. Isso exigia investimento, espaço físico e profissionais especializados.

**A solução:** A computação em nuvem permite alugar recursos de empresas especializadas pela internet. Assim, a empresa paga pelo que utiliza sem precisar manter toda a infraestrutura.

**O que isso criou:** As empresas passaram a depender mais da internet e dos provedores de nuvem. Também surgiram preocupações maiores com segurança, privacidade e disponibilidade dos serviços.

---

# Parte B — Circuitos x pacotes

## B1 — Cirurgia assistida à distância

**Modelo escolhido:** Comutação de circuitos

**O que o cenário exige:** Precisa de conexão estável, contínua e com baixa latência, pois qualquer atraso ou interrupção pode colocar a cirurgia em risco.

**Por que o outro modelo é pior aqui:** A comutação de pacotes pode sofrer variações de atraso, congestionamento e perda de pacotes, prejudicando a comunicação em tempo real.

**O que se perde com a escolha:** Perde eficiência no uso da rede, pois o caminho fica reservado mesmo quando não há transmissão de dados.

---

## B2 — Backup noturno de 400 GB

**Modelo escolhido:** Comutação de pacotes

**O que o cenário exige:** Precisa transferir uma grande quantidade de dados de forma eficiente, mas não exige uma conexão exclusiva ou resposta imediata.

**Por que o outro modelo é pior aqui:** A comutação de circuitos reservaria um caminho exclusivo durante toda a transferência, desperdiçando recursos da rede.

**O que se perde com a escolha:** Pode haver variação na velocidade e no tempo necessário para concluir o backup, principalmente se a rede estiver congestionada.

---

## B3 — 40 vendedores sincronizando pequenos pedidos

**Modelo escolhido:** Comutação de pacotes

**O que o cenário exige:** Precisa permitir que vários vendedores compartilhem a rede para enviar pequenas quantidades de dados de forma eficiente.

**Por que o outro modelo é pior aqui:** Na comutação de circuitos, seria necessário reservar conexões individuais, ocupando recursos mesmo quando os vendedores não estão transmitindo.

**O que se perde com a escolha:** Não há garantia de velocidade constante, pois os dados podem enfrentar atrasos quando houver congestionamento.

---

## B4 — Telefonia VoIP com 30 chamadas simultâneas

**Modelo escolhido:** Comutação de pacotes

**O que o cenário exige:** Precisa transportar voz em tempo real para várias chamadas, utilizando a rede de forma eficiente e com baixa latência.

**Por que o outro modelo é pior aqui:** A comutação de circuitos reservaria um caminho exclusivo para cada chamada, consumindo recursos mesmo durante momentos de silêncio.

**O que se perde com a escolha:** Pode ocorrer atraso, perda de pacotes ou pequenas falhas na voz se a rede estiver congestionada.

---

# Parte C — Laboratório: o caminho real

## C1 — Onde você está

### Comando executado

```cmd
ipconfig
```

### Saída relevante

```text
Adaptador de Rede sem Fio Wi-Fi:

   Endereço IPv6 . . . . . . . . . : 2804:18:705f:a546:6ad6:3360:519f:aac9
   Endereço IPv6 Temporário. . . . : 2804:18:705f:a546:10ed:3972:307d:759d
   Endereço IPv6 de link local . . : fe80::4a24:7e67:6313:c1ad%10
   Endereço IPv4. . . . . . . . . : 10.63.11.29
   Máscara de Sub-rede . . . . . . : 255.255.255.0
   Gateway Padrão. . . . . . . . . : fe80::205b:deff:fec5:b60%10
                                     10.63.11.205
```

**Endereço:** `10.63.11.29`

**Máscara:** `255.255.255.0`

**Gateway:** `10.63.11.205`

**Tipo do endereço:** privado.

O endereço `10.63.11.29` é privado porque pertence à faixa `10.0.0.0/8`, reservada para redes privadas.

---

## C2 — Alcance e atraso

Os testes disponíveis foram realizados com 4 pacotes, embora o enunciado solicite 20.

### `www.unit.br`

```text
C:\Users\JOAO>ping www.unit.br

Disparando group24.sites.hscoscdn20.net [199.60.103.2] com 32 bytes de dados:
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=55
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=55
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=55
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=55

Estatísticas do Ping para 199.60.103.2:
    Pacotes: Enviados = 4, Recebidos = 4, Perdidos = 0 (0% de perda),
    Mínimo = 39ms, Máximo = 40ms, Média = 39ms
```

| Destino       | Mínimo | Médio | Máximo | Perda | Variação |
| ------------- | -----: | ----: | -----: | ----: | -------: |
| `www.unit.br` |  39 ms | 39 ms |  40 ms |    0% |     1 ms |

Os outros dois testes solicitados na C2 (`1.1.1.1` e um endereço fora do Brasil, como `www.mit.edu`) não foram realizados. Portanto, não é possível determinar qual dos três teria a maior variação.

A variação ocorre porque o atraso pode mudar conforme o tráfego da rede, o congestionamento e o processamento dos equipamentos intermediários.

---

## C3 — Quatro caminhos

### `www.unit.br`

```text
C:\Users\JOAO>tracert www.unit.br

Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.2]
com no máximo 30 saltos:

  1     2 ms     6 ms     4 ms  192.168.1.1
  2    19 ms     7 ms    10 ms  100.64.0.1
  3     8 ms     4 ms     2 ms  10.199.199.1
  4     5 ms     7 ms     8 ms  10.200.200.1
  5     8 ms     3 ms     3 ms  10.4.60.133
  6    17 ms     4 ms     4 ms  8.242.29.61
  7    60 ms    43 ms    43 ms  ae3.3601.ebr2.sap1.ciriontechnologies.net [200.189.213.22]
  8    57 ms    38 ms     *     8.243.34.126
  9    39 ms    39 ms    38 ms  172.68.16.99
 10    44 ms    43 ms    41 ms  199.60.103.2

Rastreamento concluído.
```

### `1.1.1.1`

```text
C:\Users\JOAO>tracert 1.1.1.1

Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1     1 ms     1 ms     3 ms  192.168.1.1
  2    25 ms     3 ms     3 ms  100.64.0.1
  3     3 ms     6 ms     2 ms  10.199.199.1
  4     5 ms     5 ms     5 ms  10.200.200.1
  5     4 ms     4 ms     4 ms  10.4.60.133
  6     4 ms     5 ms     4 ms  corporativo.gvt.net.br [189.115.160.157]
  7     *        *        *     Esgotado o tempo limite do pedido.
  8    65 ms     *       66 ms  152-255-35-25.user.vivozap.com.br [152.255.35.25]
  9    69 ms    64 ms    64 ms  one.one.one.one [1.1.1.1]

Rastreamento concluído.
```

### `www.nasa.gov`

```text
C:\Users\JOAO>tracert www.nasa.gov

Rastreando a rota para nasa-gov.go-vip.net [192.0.66.108]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  192.168.1.1
  2     6 ms     4 ms     3 ms  100.64.0.1
  3     2 ms     7 ms     2 ms  10.199.199.1
  4     4 ms     7 ms     4 ms  10.200.200.1
  5     6 ms     3 ms     9 ms  10.4.60.133
  6     4 ms     4 ms     6 ms  8.242.29.61
  7    56 ms    42 ms    42 ms  ae24.3604.ebr2.sap1.ciriontechnologies.net [200.189.213.62]
  8    38 ms    39 ms    39 ms  118.154.125.189.static.impsat.net.br [189.125.154.118]
  9    44 ms    38 ms    38 ms  192.0.66.108

Rastreamento concluído.
```

### `www.cesar.org.br`

```text
C:\Users\JOAO>tracert www.cesar.org.br

Rastreando a rota para www.cesar.org.br [108.138.14.25]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  192.168.1.1
  2     5 ms     5 ms     6 ms  100.64.0.1
  3     3 ms     6 ms    32 ms  10.199.199.1
  4     4 ms     3 ms     3 ms  10.200.200.1
  5     9 ms     3 ms     3 ms  10.4.60.133
  6     4 ms     4 ms     4 ms  corporativo.gvt.net.br [189.115.160.157]
  7     *        *        *     Esgotado o tempo limite do pedido.
  8     *        *        *     Esgotado o tempo limite do pedido.
  9     *        *        *     Esgotado o tempo limite do pedido.
 10     *        *        *     Esgotado o tempo limite do pedido.
 11     *        *        *     Esgotado o tempo limite do pedido.
 12    54 ms    54 ms    53 ms  server-108-138-14-25.gru1.r.cloudfront.net [108.138.14.25]

Rastreamento concluído.
```

### 1. Quantos saltos até cada destino?

| Destino            | Saltos |
| ------------------ | -----: |
| `www.unit.br`      |     10 |
| `1.1.1.1`          |      9 |
| `www.nasa.gov`     |      9 |
| `www.cesar.org.br` |     12 |

### 2. Quantos saltos os quatro caminhos têm em comum?

Os quatro caminhos possuem os **cinco primeiros saltos em comum**:

```text
192.168.1.1
100.64.0.1
10.199.199.1
10.200.200.1
10.4.60.133
```

A partir daí, os caminhos começam a divergir. Isso representa a escolha de diferentes rotas e redes intermediárias para chegar a cada destino.

### 3. Em qual salto o atraso dá o maior pulo?

O maior aumento mais evidente aparece no **salto 7** das rotas para a UNIT e para a NASA, onde o atraso passa de poucos milissegundos para aproximadamente 42–60 ms. Isso pode ocorrer em um enlace ou ponto de interconexão entre redes.

### 4. Há linhas com `* * *`?

Sim. Por exemplo:

```text
7     *        *        *     Esgotado o tempo limite do pedido.
```

Isso significa que o equipamento daquele salto não respondeu ao `tracert` dentro do tempo esperado. **Não significa necessariamente que o equipamento ou o caminho esteja com problema**, pois o destino pode continuar sendo alcançado.

### 5. Algum nome revela cidade ou operadora?

Sim. Aparecem nomes de redes/operadoras, como:

```text
ae3.3601.ebr2.sap1.ciriontechnologies.net
```

```text
corporativo.gvt.net.br
```

```text
152-255-35-25.user.vivozap.com.br
```

### 6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?

O `tracert` para o MIT não foi realizado. Portanto, não é possível determinar por onde o caminho passou ou se foi o mais curto geograficamente.

---

## C4 — Duas redes

### Rede Wi-Fi

```text
Mínimo = 39ms, Máximo = 40ms, Média = 39ms
Perda = 0%
```

Variação:

```text
40 − 39 = 1 ms
```

### Rede móvel

```text
Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:6702] com 32 bytes de dados:
Resposta de 2606:2c40::c73c:6702: tempo=148ms
Resposta de 2606:2c40::c73c:6702: tempo=81ms
Resposta de 2606:2c40::c73c:6702: tempo=110ms
Resposta de 2606:2c40::c73c:6702: tempo=115ms

Pacotes: Enviados = 4, Recebidos = 4, Perdidos = 0 (0% de perda)
Mínimo = 81ms, Máximo = 148ms, Média = 113ms
```

Variação:

```text
148 − 81 = 67 ms
```

### Comparação

| Rede       | Mínimo |  Médio | Máximo | Perda | Variação |
| ---------- | -----: | -----: | -----: | ----: | -------: |
| Wi-Fi      |  39 ms |  39 ms |  40 ms |    0% |     1 ms |
| Rede móvel |  81 ms | 113 ms | 148 ms |    0% |    67 ms |

A rede Wi-Fi apresentou menor atraso e maior estabilidade. A rede móvel apresentou atraso médio e variação maiores. Isso pode ocorrer pelas características da rede móvel, como condições do sinal, congestionamento e diferenças no caminho utilizado até o destino.


# Parte D — Primeira leitura da Conecta Agreste

## D1 — Classificação dos problemas

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | Link da matriz cai e os centros param | rede + processo | A queda do link impede o acesso ao ERP e para os três centros. Também mostra falta de contingência. |
| P2 | Rede sem fio falha no fundo do galpão | rede | Os coletores perdem conexão em algumas áreas do estoque, prejudicando a conferência. |
| P3 | Ninguém sabe qual IP é de quê | rede + processo | Há problema no endereçamento e falta de documentação e organização das faixas de IP. |
| P4 | Vendedor não sincroniza no interior | software + rede | O sinal instável influencia, mas o aplicativo também falha ao lidar com essa instabilidade. |
| P5 | Não há monitoração | processo + rede | A empresa só percebe as falhas quando alguém reclama, mostrando falta de monitoração. |

## D2 — Problema mais caro

O problema mais caro é o **P1**.

Ele aconteceu **4 vezes no último ano**, sendo que a maior ocorrência durou **6 horas**. Quando acontece, os três centros param, afetando **112 pessoas** e impedindo separação, nota fiscal e expedição.

O P1 também é o mais urgente. Eu resolveria ele primeiro porque pode parar uma parte importante da operação e a empresa não pode ficar parada por mais de **1 hora** em horário comercial.

---

# Observação

As partes acima foram organizadas usando o conteúdo que já estava no arquivo. As saídas completas dos comandos do laboratório não estavam todas presentes no material original, então não foram inventadas.
