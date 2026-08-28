# Tecnologia de Redes — ANA LETÍCIA MESSIAS DE SÁ

## Sumário

- [Parte A — Marcos da evolução da Internet](#parte-a--marcos-da-evolução-da-internet)
- [Parte B — Comutação de circuitos vs. comutação de pacotes](#parte-b--comutação-de-circuitos-vs-comutação-de-pacotes)
- [Parte C — Diagnóstico da rede local e caminhos](#parte-c--diagnóstico-da-rede-local-e-caminhos)
- [Parte D — Classificação dos problemas](#parte-d--classificação-dos-problemas)

---

# Parte A — Marcos da evolução da Internet

## TCP/IP proposto (1974)

**O problema que resolvia:** redes diferentes não conseguiam se comunicar facilmente entre si.

**A solução:** um conjunto de protocolos que permitia conectar redes diferentes e fazer os dados circularem entre elas.

**O que isso criou:** uma arquitetura comum para a Internet. Quando os protocolos de comunicação falham, redes diferentes deixam de conseguir conversar.

## DNS (1983)

**O problema que resolvia:** a correspondência entre nome e endereço era um arquivo único, o `HOSTS.TXT`, distribuído por cópia. Com o crescimento da rede, o arquivo parou de caber e parou de ficar atualizado.

**A solução:** hierarquia delegada — cada nível responde pelo que está abaixo dele, e ninguém precisa conhecer a lista inteira.

**O que isso criou:** dependência de um serviço de resolução. Quando o DNS falha, a rede está funcionando e nada funciona — porque o nome não vira endereço.

## NAT (1994)

**O problema que resolvia:** a quantidade de endereços IPv4 públicos não era suficiente para o crescimento da Internet.

**A solução:** vários dispositivos passaram a compartilhar um mesmo endereço IPv4 público por meio da tradução feita pelo roteador.

**O que isso criou:** economia de endereços, mas também dificultou conexões diretas entre dispositivos.

## IPv6 (1998)

**O problema que resolvia:** o espaço de endereços do IPv4 estava ficando pequeno para o crescimento da Internet.

**A solução:** um novo protocolo com endereços de 128 bits, oferecendo uma quantidade muito maior de endereços.

**O que isso criou:** a necessidade de convivência e transição entre IPv4 e IPv6, aumentando a complexidade da rede.

## Banda larga e mobilidade (anos 2000)

**O problema que resolvia:** a Internet era lenta e dependia principalmente de conexões fixas.

**A solução:** conexões de banda larga, Wi-Fi e redes celulares permitiram acesso mais rápido e em movimento.

**O que isso criou:** uma Internet permanentemente disponível, aumentando o número de dispositivos e o volume de dados.

## Nuvem comercial (2006)

**O problema que resolvia:** manter servidores próprios era caro e dificultava aumentar ou diminuir a capacidade.

**A solução:** empresas passaram a alugar computação, armazenamento e rede sob demanda.

**O que isso criou:** facilidade para escalar serviços, mas também dependência de provedores de nuvem.

---

# Parte B — Comutação de circuitos vs. comutação de pacotes

## B1

**Modelo escolhido:** comutação de circuitos.

**O que o cenário exige:** alta previsibilidade, baixa latência e resposta em tempo real.

**Por que o outro modelo é pior aqui:** a comutação de pacotes pode sofrer variação de atraso, filas e perda de pacotes, prejudicando os movimentos do instrumento.

**O que se perde com a escolha:** eficiência de uso da rede, pois o circuito fica reservado mesmo quando não há transmissão.

## B2

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** eficiência e aproveitamento da capacidade da rede, pois o backup tem uma janela de 6 horas e pode tolerar variações de atraso.

**Por que o outro modelo é pior aqui:** a comutação de circuitos reservaria capacidade durante todo o período, mesmo que a transferência não use o circuito continuamente.

**O que se perde com a escolha:** previsibilidade absoluta do tempo de transferência, pois o tráfego pode enfrentar congestionamentos.

## B3

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** eficiência e baixo custo, pois são muitos usuários transmitindo pequenas quantidades de dados ao longo do dia.

**Por que o outro modelo é pior aqui:** a comutação de circuitos reservaria recursos para cada vendedor, desperdiçando capacidade durante os períodos em que não há dados sendo enviados.

**O que se perde com a escolha:** previsibilidade do atraso, que pode variar conforme o congestionamento.

## B4

**Modelo escolhido:** comutação de pacotes, com mecanismos de priorização de tráfego.

**O que o cenário exige:** baixa latência, baixa variação de atraso e resiliência, além de eficiência para suportar as 30 chamadas simultâneas.

**Por que o outro modelo é pior aqui:** a comutação de circuitos oferece previsibilidade, mas reserva recursos exclusivamente para as chamadas, sendo menos eficiente para uma rede que também transporta outros dados.

**O que se perde com a escolha:** parte da previsibilidade da comutação de circuitos, pois pacotes podem sofrer atraso, perda ou variação de tempo de chegada.

---

# Parte C — Diagnóstico da rede local e caminhos

## C1 — Onde você está

```console
➜  ~ ip addr ; ip route
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 24:b2:b9:23:e3:33 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.106/24 brd 192.168.1.255 scope global dynamic noprefixroute wlp2s0
       valid_lft 3683sec preferred_lft 3683sec
    inet6 fe80::5744:1c54:d2b6:418f/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
default via 192.168.1.1 dev wlp2s0 proto dhcp src 192.168.1.106 metric 600
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.106 metric 600
```

| Item | Valor |
| --- | --- |
| Endereço IP | `192.168.1.106` |
| Máscara de rede | `/24` (`255.255.255.0`) |
| Gateway (roteador) | `192.168.1.1` |
| Interface | `wlp2s0` (Wi-Fi) |
| Tipo de endereço | Privado |

**Como sei que meu endereço é privado?** O meu endereço começa com `192.168`. Existe uma regra universal na Internet (a RFC 1918) que reserva alguns blocos específicos de números exclusivamente para redes locais, residenciais ou empresariais. Todo endereço que começa com `192.168` — assim como os que começam com `10.` ou os da faixa `172.16` a `172.31` — é classificado automaticamente como privado. Eles não podem ser acessados diretamente de fora e não existem na Internet pública.

## C2 — Alcance e atraso

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1.1.1` | 4,66 ms | 5,64 ms | 9,07 ms | 0% | 4,41 ms |
| `199.60.103.2` (UNIT) | 50,4 ms | 118,76 ms | 325 ms | 0% | 274,6 ms |
| `104.79.247.139` (MIT) | 59,2 ms | 153,56 ms | 371 ms | 0% | 311,8 ms |

## C3 — Quatro caminhos

### Traceroute — `www.unit.br`

```console
➜  ~ traceroute www.unit.br
traceroute to www.unit.br (199.60.103.2), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  6.787 ms  6.750 ms  6.724 ms
 2  100.64.0.1 (100.64.0.1)  6.699 ms  6.673 ms  6.885 ms
 3  172.16.11.2 (172.16.11.2)  6.867 ms  6.839 ms  6.813 ms
 4  172.16.201.6 (172.16.201.6)  6.530 ms  6.503 ms  6.478 ms
 5  172.16.201.1 (172.16.201.1)  10.542 ms  10.514 ms  10.490 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  5.967 ms  5.942 ms  5.916 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  94.473 ms  94.446 ms  94.419 ms
 9  8.243.34.126 (8.243.34.126)  159.601 ms  159.579 ms  159.552 ms
10  * 172.68.16.1 (172.68.16.1)  159.526 ms *
11  172.68.16.127 (172.68.16.127)  159.501 ms 172.68.16.101 (172.68.16.101)  101.297 ms 172.68.16.109 (172.68.16.109)  101.644 ms
12  199.60.103.2 (199.60.103.2)  101.213 ms  101.182 ms  101.137 ms
```

### Traceroute — `1.1.1.1`

```console
➜  ~ traceroute 1.1.1.1
traceroute to 1.1.1.1 (1.1.1.1), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  5.299 ms  5.267 ms  4.007 ms
 2  100.64.0.1 (100.64.0.1)  7.925 ms  7.914 ms  7.885 ms
 3  one.one.one.one (1.1.1.1)  8.110 ms  8.099 ms  8.087 ms
```

### Traceroute — `www.mit.edu`

```console
➜  ~ traceroute www.mit.edu
traceroute to www.mit.edu (104.79.247.139), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  3.113 ms  3.078 ms  3.039 ms
 2  100.64.0.1 (100.64.0.1)  7.100 ms  10.462 ms  10.440 ms
 3  172.16.11.2 (172.16.11.2)  10.417 ms  10.395 ms  10.373 ms
 4  172.16.201.6 (172.16.201.6)  6.931 ms  6.919 ms  6.907 ms
 5  172.16.201.1 (172.16.201.1)  10.311 ms  10.299 ms  10.287 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  7.561 ms  7.192 ms  7.162 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  39.217 ms  39.132 ms  50.858 ms
 9  8.243.58.230 (8.243.58.230)  42.340 ms  47.100 ms  47.091 ms
10  ae1.r02.gru01.icn.netarch.akamai.com (23.203.159.38)  47.080 ms ae1.r01.gru01.icn.netarch.akamai.com (23.203.159.34)  47.070 ms ae1.r02.gru01.icn.netarch.akamai.com (23.203.159.38)  47.058 ms
11  ae3.r01.for01.icn.netarch.akamai.com (104.119.40.147)  50.997 ms  60.265 ms ae3.r02.for01.icn.netarch.akamai.com (104.119.40.149)  60.225 ms
12  ae2.r02.for01.ien.netarch.akamai.com (104.119.41.41)  264.624 ms  264.612 ms ae1.r02.for01.ien.netarch.akamai.com (104.119.41.37)  264.209 ms
13  ae2.r02.border01.for01.fab.netarch.akamai.com (104.119.41.25)  59.773 ms  59.764 ms  59.747 ms
14  lo1.r04.stem01.for01.fab.netarch.akamai.com (2.16.186.21)  57.905 ms lo1.r03.stem01.for01.fab.netarch.akamai.com (2.16.186.20)  53.087 ms  53.299 ms
15  lo1.r04.spine03.for01.fab.netarch.akamai.com (2.16.186.13)  53.032 ms lo1.r04.spine04.for01.fab.netarch.akamai.com (2.16.186.17)  53.255 ms lo1.r02.spine04.for01.fab.netarch.akamai.com (2.16.186.15)  52.998 ms
16  lo1.r01.leaf01.for01.fab.netarch.akamai.com (2.16.186.22)  165.284 ms lo1.r04.leaf01.for01.fab.netarch.akamai.com (2.16.186.25)  120.800 ms  120.727 ms
17  vlan100.r05.tor01.for01.fab.netarch.akamai.com (2.16.187.33)  120.120 ms  120.094 ms  120.051 ms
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
```

### Traceroute — `www.avanade.com`

```console
➜  ~ traceroute www.avanade.com
traceroute to www.avanade.com (150.171.110.38), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  2.858 ms  2.810 ms  2.785 ms
 2  100.64.0.1 (100.64.0.1)  6.687 ms  6.662 ms  6.639 ms
 3  172.16.11.2 (172.16.11.2)  6.615 ms  6.594 ms  6.977 ms
 4  172.16.201.6 (172.16.201.6)  6.545 ms  6.531 ms  6.521 ms
 5  172.16.201.1 (172.16.201.1)  6.915 ms  6.902 ms  6.889 ms
 6  * * *
 7  10.123.8.101 (10.123.8.101)  305.812 ms  204.639 ms  204.563 ms
 8  10.123.10.42 (10.123.10.42)  204.522 ms  204.491 ms  204.464 ms
 9  10.123.1.122 (10.123.1.122)  7.512 ms  7.490 ms  7.474 ms
10  10.123.0.197 (10.123.0.197)  7.461 ms  7.447 ms  7.433 ms
11  10.123.8.17 (10.123.8.17)  7.418 ms  7.367 ms  6.774 ms
12  10.123.8.222 (10.123.8.222)  196.699 ms  196.677 ms  196.633 ms
13  as8075.saopaulo.sp.ix.br (187.16.218.139)  196.698 ms  196.677 ms  196.656 ms
14  ae31-0.ear03.gru30.ntwk.msn.net (104.44.50.236)  196.634 ms ae24-0.ear03.gru30.ntwk.msn.net (104.44.55.46)  189.883 ms ae31-0.ear03.gru30.ntwk.msn.net (104.44.50.236)  100.659 ms
15  be22.ibr01.gru30.ntwk.msn.net (104.44.34.10)  100.595 ms be23.ibr02.gru30.ntwk.msn.net (104.44.34.18)  100.567 ms  100.540 ms
16  be5.ibr02.rio30.ntwk.msn.net (104.44.28.27)  100.515 ms be5.ibr01.rio30.ntwk.msn.net (104.44.28.25)  100.489 ms  100.911 ms
17  be1.ibr01.rio20.ntwk.msn.net (104.44.18.227)  100.440 ms  100.862 ms ae120-0.icr01.rio30.ntwk.msn.net (104.44.32.86)  100.390 ms
18  * ae102-0.icr02.rio20.ntwk.msn.net (104.44.32.60)  100.788 ms ae120-0.icr01.rio20.ntwk.msn.net (104.44.32.66)  100.765 ms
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
```

### Quantos saltos até cada destino?

| Destino | Saltos |
| :--- | :---: |
| UNIT | 12 |
| `1.1.1.1` | 3 |
| MIT | 17 respondidos |
| Avanade | 18 respondidos |

### Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa?

Os quatro caminhos começam exatamente com os saltos 1 e 2:

1. `192.168.1.1` — o gateway/roteador local;
2. `100.64.0.1` — endereço de CGNAT (faixa `100.64.0.0/10`).

A partir do salto 3, os caminhos começam a divergir:

- `1.1.1.1` já aparece no salto 3;
- UNIT segue para `172.16.11.2`;
- MIT também segue para `172.16.11.2`;
- Avanade segue para `172.16.11.2`.

Na realidade, para os destinos UNIT, MIT e Avanade há ainda um trecho comum:

```
1 → 2 → 3 → 4 → 5 → 6 → 7
```

com o salto 6 sem resposta, mas o caminho aparente segue pelo mesmo conjunto de equipamentos até o salto 7.

Esse ponto de divergência representa uma decisão de roteamento: a partir de determinado roteador, o tráfego é encaminhado para redes/rotas diferentes de acordo com o destino. Isso pode ocorrer por causa de tabelas de roteamento, políticas de peering/trânsito, BGP, balanceamento de carga etc.

### Em qual salto o atraso dá o maior pulo? O que costuma haver ali?

Há alguns saltos particularmente interessantes.

**UNIT:**

| Salto | Atraso |
| :---: | :--- |
| 7 | ~6 ms |
| 8 | ~94 ms |
| 9 | ~160 ms |
| 10–11 | ~100–160 ms |
| 12 | ~101 ms |

O primeiro grande aumento ocorre no salto 8, de ~6 ms para ~94 ms, e depois há outro aumento no salto 9, chegando a ~160 ms.

**MIT:**

| Salto | Atraso |
| :---: | :--- |
| 8 | ~39–51 ms |
| 9 | ~42–47 ms |
| 10–11 | ~47–60 ms |
| 12 | ~264 ms |
| 13 em diante | volta para ~60 ms |

Esse salto para 264 ms no hop 12 é especialmente suspeito: como o hop seguinte volta para ~60 ms, provavelmente o roteador do hop 12 está respondendo ao traceroute com baixa prioridade ou aplicando *rate limiting*, e não necessariamente encaminhando o tráfego real com 264 ms de atraso.

Em geral, quando há um aumento de latência realmente persistente, costuma existir ali uma mudança de rede/operadora, enlace de longa distância, congestionamento ou salto internacional.

### Há linhas com `* * *`? O que elas significam — e o que elas não significam?

Sim. Por exemplo, no caminho do UNIT:

```
 6  * * *
```

e, no caso do MIT:

```
18  * * *
19  * * *
...
```

Os `*` significam que nenhuma resposta ao probe do `traceroute` foi recebida dentro do tempo esperado.

Isso **não** significa necessariamente que o pacote não passou por aquele roteador. Um roteador pode:

- bloquear respostas ICMP/UDP;
- aplicar *rate limiting*;
- simplesmente não responder a esse tipo de probe;
- encaminhar normalmente os pacotes, mas não revelar sua identidade.

O fato de os saltos seguintes responderem é uma boa evidência disso. Por exemplo, no UNIT:

```
 5  172.16.201.1
 6  * * *
 7  8.243.49.181
```

Portanto, o tráfego claramente conseguiu continuar depois do hop 6.

### Algum nome de roteador intermediário revela cidade ou operadora?

No caminho para o **UNIT** aparece:

```
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)
```

`sap1` provavelmente identifica São Paulo, e `ciriontechnologies.net` revela a operadora/rede Cirion Technologies.

No caminho para o **MIT** aparecem vários nomes da Akamai:

```
10  ae1.r02.gru01.icn.netarch.akamai.com (23.203.159.38)
```

Aqui:

- `gru` → Guarulhos/São Paulo, identificação comum para o aeroporto/localidade;
- `akamai.com` → Akamai.

Depois:

```
11  ae3.r01.for01.icn.netarch.akamai.com (104.119.40.147)
```

O `for` sugere Fortaleza. E os saltos seguintes continuam com `for01`, indicando infraestrutura da Akamai nessa localidade.

No caminho da **Avanade** também há uma indicação explícita:

```
13  as8075.saopaulo.sp.ix.br (187.16.218.139)
```

Aqui aparece diretamente São Paulo, além de `ix.br`, associado ao ecossistema de pontos de troca de tráfego do Brasil. Depois:

```
14  ae31-0.ear03.gru30.ntwk.msn.net
16  be5.ibr02.rio30.ntwk.msn.net
```

`gru` indica São Paulo/Guarulhos e `rio` indica Rio de Janeiro; `msn.net` revela a rede da Microsoft.

### O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?

O caminho é bastante interessante:

```
minha rede → rede da operadora → São Paulo/GRU → Fortaleza → infraestrutura da Akamai
```

Os nomes mostram isso claramente:

```
10  ae1.r02.gru01.icn.netarch.akamai.com
11  ae3.r01.for01.icn.netarch.akamai.com
12  ae2.r02.for01.ien.netarch.akamai.com
13  ae2.r02.border01.for01.fab.netarch.akamai.com
14  lo1.r04.stem01.for01.fab.netarch.akamai.com
15  lo1.r04.spine03.for01.fab.netarch.akamai.com
16  lo1.r01.leaf01.for01.fab.netarch.akamai.com
17  vlan100.r05.tor01.for01.fab.netarch.akamai.com
```

O ponto curioso é que o destino resolvido para `www.mit.edu` é `104.79.247.139`, e o caminho termina em infraestrutura da Akamai, não em um roteador com nome `mit.edu`. Isso é normal: o MIT pode estar sendo atendido por uma infraestrutura/CDN distribuída, e o DNS pode ter direcionado a conexão para uma instância geograficamente próxima.

**Ele é geograficamente o mais curto?** Não necessariamente — e o traceroute mostra justamente por que não devemos confundir "menos quilômetros" com "menos hops".

O caminho até o MIT aparentemente vai da minha rede para São Paulo e depois Fortaleza, mesmo que Fortaleza possa não ser o caminho geográfico mais direto para o servidor original do MIT.

Além disso, o `www.mit.edu` pode estar sendo servido por CDN/edge da Akamai. Nesse caso, não estou necessariamente traçando uma rota até um servidor físico localizado no campus do MIT em Cambridge, Massachusetts — estou traçando a rota até o endpoint que o DNS/CDN escolheu para mim.

Isso também explica por que o caminho termina em infraestrutura Akamai e por que não dá para concluir, apenas pelo traceroute, que os pacotes foram até Massachusetts.

---

# Parte D — Classificação dos problemas

| # | Problema | Natureza | Por quê |
| :---: | :--- | :--- | :--- |
| P1 | Link da matriz cai e os centros param | Rede + nuvem | **Rede:** a falha do link interrompe a comunicação com a matriz. **Nuvem:** o ERP está centralizado na matriz, criando dependência de um único local; o próprio projeto trata P1 também no marco de arquitetura em nuvem e resiliência. |
| P2 | Rede sem fio falha no fundo do galpão | Rede | O problema está diretamente na cobertura/conectividade sem fio dos centros. Os coletores perdem conexão em determinadas áreas do galpão. |
| P3 | Ninguém sabe qual IP é de quê | Rede + processo | **Rede:** há endereçamento inadequado e sobreposição de faixas. **Processo:** não existe documentação/IPAM e os endereços foram criados conforme a necessidade, sem controle. |
| P4 | Vendedor não sincroniza no interior | Rede + software | **Rede:** o vendedor depende de sinal de rede móvel, que pode oscilar. **Software:** o aplicativo não lida adequadamente com a instabilidade e espera uma conexão estável. |
| P5 | Não há monitoração | Processo + rede | **Processo:** não existe acompanhamento nem mecanismo para detectar incidentes rapidamente. **Rede:** as falhas que precisam ser detectadas são principalmente de conectividade e infraestrutura. |
