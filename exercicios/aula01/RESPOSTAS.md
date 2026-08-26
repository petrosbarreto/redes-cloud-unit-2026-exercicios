# Aula 01 — Evolução das Redes e Comutação

> **Uso de IA:** apoio na estruturação, revisão e organização do texto das Partes A, B e D. As saídas de comando das Partes C1 a C3 são execuções reais na minha máquina, coladas sem alteração.

## Parte A — Linha do tempo comentada

### Comutação de pacotes (1960s)

**O problema que resolvia:** a comutação de circuitos reservava um caminho dedicado fim-a-fim por chamada; para tráfego de dados em rajadas (não contínuo como voz), isso desperdiçava capacidade — o circuito ficava ocioso na maior parte do tempo, mas continuava reservado.

**A solução:** dividir a informação em pacotes independentes, endereçados individualmente, multiplexados estatisticamente entre vários usuários no mesmo enlace.

**O que isso criou:** dependência do roteamento pacote a pacote — sem reserva de banda, não há garantia de latência constante; picos de uso concorrente geram fila e atraso variável, motivo, décadas depois, da discussão sobre QoS e VoIP.

### ARPANET (1969)

**O problema que resolvia:** centros de pesquisa operavam isolados, sem trocar dados nem ter redundância entre si.

**A solução:** rede experimental de comutação de pacotes ligando múltiplos nós via IMPs, projetada para sobreviver a falhas de nós individuais.

**O que isso criou:** a necessidade de um protocolo comum entre máquinas heterogêneas — a ARPANET rodava NCP, que não escalava para uma rede de redes, abrindo caminho para o TCP/IP.

### TCP/IP na ARPANET (1983)

**O problema que resolvia:** o NCP era um protocolo de rede única; ligar a ARPANET a outras redes (rádio, satélite) exigia um protocolo que não assumisse uma única infraestrutura por baixo.

**A solução:** adoção obrigatória do TCP/IP no "flag day" de 1º de janeiro de 1983, separando transporte confiável (TCP) de endereçamento e roteamento entre redes (IP).

**O que isso criou:** a internet como "rede de redes" ficou viável, mas o espaço de endereços IPv4, de 32 bits, era finito — decisão que gera, décadas depois, a escassez que motiva CIDR e NAT.

### NAT (1994)

**O problema que resolvia:** o IPv4 se esgotava mais rápido do que o previsto; cada dispositivo parecia precisar de um endereço público próprio.

**A solução:** tradução de endereços — uma rede inteira compartilha um ou poucos endereços públicos, e um dispositivo de borda mapeia as conexões por porta.

**O que isso criou:** perda do modelo fim-a-fim original da internet — hosts atrás de NAT não são diretamente alcançáveis de fora, o que complica protocolos com conexão iniciada por terceiros, como P2P e VoIP, e gera a necessidade posterior de técnicas como STUN e TURN.

### Nuvem comercial (2006)

**O problema que resolvia:** montar infraestrutura própria exigia investimento alto e antecipado, com capacidade ociosa na maior parte do tempo.

**A solução:** provedores passam a oferecer computação, armazenamento e rede sob demanda, cobrados pelo uso e elásticos.

**O que isso criou:** dependência de terceiros para infraestrutura crítica — disponibilidade, custo variável, vendor lock-in — e um novo problema de rede: conectar com segurança e desempenho previsível a recursos que não estão mais fisicamente na empresa.

### Contêiner e orquestração (2010s)

**O problema que resolvia:** aplicações rodavam de forma inconsistente entre ambientes, e VMs completas eram pesadas para empacotar e escalar rápido.

**A solução:** contêineres empacotam aplicação e dependências numa unidade leve e portátil; orquestradores como Kubernetes automatizam implantação, escala e recuperação.

**O que isso criou:** redes internas dinâmicas — contêineres nascem, morrem e mudam de endereço o tempo todo, exigindo descoberta de serviço automatizada e redes overlay que não existiam quando o endereçamento era estático.

---

## Parte B — Circuitos × pacotes

### B1 — Cirurgia assistida à distância

**Modelo escolhido:** circuito dedicado, ou rede com garantia de QoS equivalente.

**O que o cenário exige:** previsibilidade acima de tudo — latência baixíssima e constante, porque o movimento da mão do cirurgião precisa refletir em tempo real no instrumento.

**Por que o outro modelo é pior aqui:** comutação de pacotes por melhor esforço não garante caminho nem banda constante; em congestionamento, pacotes enfileiram e a latência varia, o que é inaceitável quando o feedback tátil precisa ser instantâneo e consistente.

**O que se perde com a escolha:** eficiência. O circuito reserva capacidade mesmo ociosa e não a compartilha com outros usuários — é caro e não escala.

### B2 — Backup noturno de 400 GB

**Modelo escolhido:** comutação de pacotes, melhor esforço.

**O que o cenário exige:** eficiência e custo — o volume é grande, mas não há restrição de tempo real, só precisa caber na janela de seis horas.

**Por que o outro modelo é pior aqui:** reservar um circuito dedicado por seis horas desperdiçaria capacidade sempre que a transferência não estivesse saturando o link, o que é a maior parte do tempo.

**O que se perde com a escolha:** garantia de tempo de entrega constante. Em congestionamento a taxa pode cair, mas isso é tolerável dada a folga da janela.

### B3 — 40 vendedores sincronizando pedidos

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** eficiência de compartilhamento — tráfego pequeno e esporádico de muitos usuários; reservar recurso dedicado por vendedor seria desperdício, já que a maior parte do tempo ninguém está transmitindo.

**Por que o outro modelo é pior aqui:** circuitos dedicados por vendedor multiplicariam o custo por quarenta sem necessidade — a multiplexação estatística é pensada exatamente para rajadas curtas como essa.

**O que se perde com a escolha:** garantia individual de banda e latência em picos simultâneos, o que é tolerável aqui porque não é tráfego de tempo real crítico.

### B4 — VoIP entre quatro unidades, 30 chamadas simultâneas

**Modelo escolhido:** comutação de pacotes com QoS, priorizando o tráfego de voz.

**O que o cenário exige:** um meio-termo — baixa latência e jitter controlado, com tolerância maior que a cirurgia remota, mas compartilhando a mesma infraestrutura de dados da empresa.

**Por que o outro modelo é pior aqui:** um circuito dedicado por chamada exigiria infraestrutura paralela só para voz, cara e inflexível; pacotes sem QoS nenhum arriscariam colocar voz na mesma fila que backup e navegação, gerando cortes.

**O que se perde com a escolha:** mesmo com QoS, resta risco residual de degradação em picos extremos, porque QoS prioriza, não garante cem por cento.

**B5.** O que mudou foi o aumento de banda disponível, reduzindo o congestionamento médio, o surgimento de técnicas de QoS e priorização, protocolos de tempo real que toleram perda mas não atraso, como RTP e RTCP, e compressão de voz mais eficiente. Isso tornou viável entregar uma experiência próxima de circuito rodando sobre uma rede de pacotes.

---

## Parte C — Laboratório: o caminho real

### C1 — Onde você está

```
C:\Users\Aghata>ipconfig /all

Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : DESKTOP-FSBPHP8
   Sufixo DNS primário . . . . . . . . . . . . :
   Tipo de nó. . . . . . . . . . . . . . . . . : híbrido
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não

Adaptador Ethernet Ethernet:

   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 . . . . . . . . . . : 2804:351c:2ded:b6dd:fdc4:4da:8400:36a3(Preferencial)
   Endereço IPv6 Temporário. . . . . . . . : 2804:351c:2ded:b6dd:9112:905:ac2f:1ce6(Preterido)
   Endereço IPv6 de link local . . . . . . . . : fe80::542a:be4d:7675:dcba%14(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.1.109(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Gateway Padrão. . . . . . . . . . . . . . . : fe80::1%14
                                                 192.168.1.1
   Servidor DHCP . . . . . . . . . . . . . . . : 192.168.1.1
   Servidores DNS. . . . . . . . . . . . . . . : fe80::1%14
                                                 192.168.1.1

C:\Users\Aghata>route print
===========================================================================
Lista de interfaces
 14...a8 a1 59 4b dd e0 ......Realtek PCIe GbE Family Controller
  1...........................Software Loopback Interface 1
===========================================================================

Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0      192.168.1.1    192.168.1.109     35
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
      192.168.1.0    255.255.255.0      No vínculo     192.168.1.109    291
    192.168.1.109  255.255.255.255      No vínculo     192.168.1.109    291
    192.168.1.255  255.255.255.255      No vínculo     192.168.1.109    291
===========================================================================
Rotas persistentes:
  Nenhuma
```

Meu endereço é 192.168.1.109, com máscara 255.255.255.0 (/24), e o gateway é 192.168.1.1.

É um endereço privado. Ele está dentro do bloco 192.168.0.0/16, uma das três faixas reservadas pela IANA para redes locais junto com 10.0.0.0/8 e 172.16.0.0/12. Endereços nessas faixas não são roteados na internet pública, e é por isso que existe NAT no roteador, traduzindo esse IP privado para o IP público da operadora antes do tráfego sair para a internet.

### C2 — Alcance e atraso

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---|---|---|---|---|
| 1.1.1.1 | 13ms | 13ms | 13ms | 0% | 0ms |
| www.unit.br | 61ms | 61ms | 62ms | 0% | 1ms |
| www.mit.edu | 21ms | 21ms | 22ms | 0% | 1ms |

O maior destino em variação empata entre unit.br e mit.edu, com 1ms cada, os dois acima do 1.1.1.1, que teve variação zero.

A variação existe mesmo com o caminho fixo porque cada roteador no trajeto processa pacotes de vários usuários ao mesmo tempo — o pacote entra numa fila e o tempo de espera nessa fila muda conforme o tráfego concorrente no instante da medição. É o jitter: o caminho físico continua o mesmo, mas o tempo de atravessá-lo varia, já que comutação de pacotes não reserva capacidade fixa como um circuito dedicado reservaria.

### C3 — Quatro caminhos

```
C:\Users\Aghata>tracert www.unit.br

Rastreando a rota para group24.sites.hscoscdn20.net [2606:2c40::c73c:6702]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  2804:351c:2ded:b6dd:5e62:8bff:fe07:1160
  2     7 ms     3 ms     2 ms  2804:351c:2ded::b
  3     3 ms     3 ms     3 ms  fc00::beba:cafe:0:0:1
  4     2 ms     2 ms     3 ms  2804:351c:124:126::9
  5     2 ms     2 ms     2 ms  2804:314:3000::7d9
  6    61 ms    61 ms    60 ms  as61568.saopaulo.sp.ix.br [2001:12f8::218:133]
  7     *       66 ms     *     as13335.saopaulo.sp.ix.br [2001:12f8::219:111]
  8    64 ms    64 ms    62 ms  2400:cb00:1002:3::
  9    62 ms    63 ms    62 ms  2606:2c40::c73c:6702

Rastreamento concluído.

C:\Users\Aghata>tracert 1.1.1.1

Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  192.168.1.1
  2     4 ms     2 ms     2 ms  100.70.0.1
  3     2 ms     2 ms     2 ms  172.29.200.21
  4     2 ms     1 ms     1 ms  10.90.80.2
  5     2 ms     2 ms     3 ms  10.110.57.1
  6     *        *        *     Esgotado o tempo limite do pedido.
  7     *        *       13 ms  as61568.fortaleza.ce.ix.br [45.68.75.238]
  8    16 ms    15 ms    19 ms  as13335.fortaleza.ce.ix.br [45.68.72.137]
  9    13 ms    12 ms    13 ms  one.one.one.one [1.1.1.1]

Rastreamento concluído.

C:\Users\Aghata>tracert www.mit.edu

Rastreando a rota para e9566.dscb.akamaiedge.net [2600:1419:8600:180::255e]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  2804:351c:2ded:b6dd:5e62:8bff:fe07:1160
  2     2 ms     2 ms     1 ms  2804:351c:2ded::b
  3     3 ms     2 ms     2 ms  fc00::beba:cafe:0:0:1
  4     2 ms     1 ms     2 ms  2804:351c:124:126::9
  5     *        *        *     Esgotado o tempo limite do pedido.
  6     *        *        *     Esgotado o tempo limite do pedido.
  7    25 ms    26 ms    24 ms  2804:8:c000:105f::1
  8    23 ms    21 ms    21 ms  vlan101.r01.spine.rec01.sdn.netarch.akamai.com [2600:1419:8200:202::1]
  9    22 ms    22 ms    22 ms  vlan101.r02.tor.rec01.sdn.netarch.akamai.com [2600:1419:8200:402::1]
 10    21 ms    22 ms    22 ms  g2600-1419-8600-0180-0000-0000-0000-255e.deploy.static.akamaitechnologies.com [2600:1419:8600:180::255e]

Rastreamento concluído.

C:\Users\Aghata>tracert www.portodigital.org

Rastreando a rota para www.portodigital.org [2606:4700:20::ac43:4b6b]
com no máximo 30 saltos:

  1    <1 ms    <1 ms    <1 ms  2804:351c:2ded:b6dd:5e62:8bff:fe07:1160
  2     2 ms     2 ms     2 ms  2804:351c:2ded::b
  3     2 ms     3 ms     3 ms  fc00::beba:cafe:0:0:1
  4     2 ms     2 ms     2 ms  2804:351c:124:126::9
  5     2 ms     2 ms     2 ms  2804:314:3000::7d9
  6    61 ms    61 ms    61 ms  as61568.saopaulo.sp.ix.br [2001:12f8::218:133]
  7     *        *       62 ms  as13335.saopaulo.sp.ix.br [2001:12f8::219:111]
  8    64 ms    63 ms    62 ms  2400:cb00:1002:3::
  9    62 ms    62 ms    62 ms  2606:4700:20::ac43:4b6b

Rastreamento concluído.
```

**Quantos saltos até cada destino?** www.unit.br leva 9 saltos, 1.1.1.1 leva 9 saltos, www.mit.edu leva 10 saltos e www.portodigital.org leva 9 saltos.

**Quantos saltos os quatro caminhos têm em comum no início, e o que o ponto de divergência representa?** Três dos quatro caminhos — unit.br, mit.edu e portodigital.org — compartilham exatamente os quatro primeiros saltos, com os mesmos endereços IPv6 aparecendo idênticos nos três. Isso é a infraestrutura local da minha operadora aqui em Recife: do meu roteador até a borda da rede do provedor, o caminho é sempre o mesmo, independente do destino, porque toda saída passa pelos mesmos concentradores locais antes de decidir a rota externa. O caminho para 1.1.1.1 não compartilha nenhum salto com os outros três porque ele resolveu para IPv4 em vez de IPv6, então a rota inteira passa por uma pilha de rede diferente dentro da própria operadora. A divergência entre os três caminhos IPv6 acontece no salto 5, que é onde a operadora decide para qual ponto de troca de tráfego encaminhar: unit.br e portodigital.org seguem para o IX.br de São Paulo, enquanto mit.edu diverge para a rede da Akamai.

**Em qual salto o atraso dá o maior pulo, e o que costuma haver ali?** Em unit.br e portodigital.org, o salto de maior pulo é do 5 para o 6, saindo de cerca de 2ms para cerca de 61ms — é exatamente onde o tráfego sai da rede local da operadora e chega ao IX.br de São Paulo, atravessando pela primeira vez uma distância física real entre Recife e São Paulo. Em mit.edu o pulo grande é do salto 4 para o salto 7, já que os saltos 5 e 6 não respondem, chegando numa rede da Akamai. Em 1.1.1.1 o pulo é do salto 5 para o salto 7-8, quando o tráfego sai da rede interna da operadora e entra no IX.br de Fortaleza. O padrão se repete nos três: o salto de maior atraso é sempre onde o pacote sai da rede local ou regional da operadora e entra num ponto de troca de tráfego ou na rede de um provedor de conteúdo.

**Há linhas com `* * *`? O que elas significam, e o que não significam?** Sim, aparecem no tracert para 1.1.1.1, no salto 6, e no tracert para www.mit.edu, nos saltos 5 e 6. Isso significa que aquele roteador específico não respondeu ao pacote de sondagem dentro do prazo, geralmente porque está configurado para não responder a ICMP por política de segurança, ou porque despriorizou essas respostas em favor do tráfego real. Não significa que o pacote parou ali ou que há um problema de conectividade — os saltos seguintes respondem normalmente e o destino final é alcançado, então o roteador segue encaminhando o tráfego, só optou por não se revelar na sondagem.

**Algum nome de roteador intermediário revela cidade ou operadora?** Sim. A linha `as61568.saopaulo.sp.ix.br` e `as13335.saopaulo.sp.ix.br` revelam São Paulo e os números de AS de cada rede — a minha operadora e a Cloudflare, conectadas no IX.br de São Paulo. A linha `as61568.fortaleza.ce.ix.br` revela Fortaleza, no caminho até 1.1.1.1, um IX diferente do usado para unit.br e portodigital.org. E a linha `vlan101.r01.spine.rec01.sdn.netarch.akamai.com` traz o trecho "rec01", que é o código interno que a Akamai usa para seus nós, sugerindo fortemente Recife.

**O caminho até o MIT passa por onde, e ele é geograficamente o mais curto?** O caminho não vai até Massachusetts. Ele sai da minha operadora em Recife, atravessa poucos saltos — sem passar pelo IX.br de São Paulo, diferente de unit.br — e entra direto numa rede da Akamai cujo nome de roteador indica um ponto de presença em Recife ou muito próximo. O tempo total, de 21 a 22ms, confirma isso: é baixo demais para uma ida e volta até os Estados Unidos, que normalmente fica entre 130 e 180ms. É curto, mas não porque o MIT está perto — é porque o www.mit.edu é servido por uma CDN, a Akamai, que replica o conteúdo em servidores espalhados pelo mundo, incluindo, aparentemente, um nó bem próximo de Recife. O caminho até o servidor de origem do MIT em Cambridge nunca chega a ser percorrido nessa requisição.

### C4 — Duas redes

Meu PC não tem placa Wi-Fi e por isso não consigo usar o hotspot do celular por rádio; tentei o tethering por USB como alternativa, mas não tinha plano de dados disponível no momento, como eu uso iphone, ele apenas permite trasferir os dados moveis por tethering.

Sem o segundo dado medido, o esperado, seria uma latência maior e mais variável na rede móvel em comparação com a rede cabeada/Wi-Fi de casa: o sinal de celular depende da distância até a torre, do número de usuários compartilhando a mesma célula naquele instante e de handoffs entre torres, fatores que não existem (ou pesam muito menos) numa conexão fixa. A perda de pacotes também tende a ser maior em rede móvel, porque o meio de transmissão é mais suscetível a interferência e variação de sinal do que um cabo ou um Wi-Fi doméstico estável.

---

## Parte D — Primeira leitura da Conecta Agreste

### D1

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | Link da matriz cai e os centros param | rede, processo | A causa imediata é de rede — um único link sem redundância efetiva. Mas o motivo de a queda derrubar os três centros é uma decisão de arquitetura: o ERP roda só na matriz e nenhum centro tem qualquer forma de continuar operando localmente enquanto o link está fora. Isso é uma escolha de processo, não uma limitação técnica inevitável. |
| P2 | Rede sem fio falha no fundo do galpão | rede | É um problema de cobertura de sinal — posicionamento e alcance dos pontos de acesso num ambiente com obstáculos físicos (prateleiras, metal, distância). Não envolve aplicação nem falta de processo, é dimensionamento e projeto de rede sem fio. |
| P3 | Ninguém sabe qual IP é de quê | rede, processo | A sobreposição de faixas entre unidades é um problema de rede — endereçamento mal planejado. Mas a ausência de documentação, que é a razão de a sobreposição ter acontecido e não ter sido percebida antes, é falha de processo: não existe prática de registro nem de revisão do que já foi alocado. |
| P4 | Vendedor não sincroniza no interior | software, rede | Existe uma componente de rede real — sinal móvel instável no interior é esperado e não totalmente controlável pela empresa. Mas a maior parte do problema é de software: o aplicativo foi construído esperando conexão estável e simplesmente falha quando o sinal oscila, em vez de lidar com o cenário mais comum de quem vende em campo, que é sinal intermitente. |
| P5 | Não há monitoração | processo, software | Não existe prática de acompanhar a saúde da rede, o que é falha de processo, e não existe ferramenta que faria isso automaticamente, o que é ausência de software de monitoração. Os dois se somam: falta a decisão de monitorar e falta a ferramenta para monitorar. |

### D2

O problema mais caro para a empresa é o P1. Ele já aconteceu quatro vezes no último ano, com a interrupção mais longa durando seis horas, e quando acontece não afeta só a matriz: para os três centros de distribuição inteiros, porque o ERP de que eles dependem está centralizado lá. Sem ERP não há separação, não há emissão de nota fiscal e não há expedição — a operação inteira trava, não uma parte dela.

O problema mais caro não é necessariamente o mais urgente. O P4, vendedor não sincronizando no interior, é bem menos dramático em cada ocorrência individual, mas acontece com muito mais frequência — é o dia a dia de 40 vendedores em boa parte do interior, não um evento raro de algumas horas por ano. Cada sincronização que falha é um pedido que demora a entrar no sistema ou se perde, e isso é receita direta sendo afetada de forma constante e silenciosa, sem gerar um chamado de emergência como o P1 gera.

Eu resolveria o P1 primeiro. Mesmo sendo mais raro, o tamanho do dano por incidente é desproporcional — parar a empresa inteira por até seis horas, quatro vezes ao ano, tem um custo concentrado que provavelmente supera o custo distribuído do P4 ao longo do mesmo período, e resolver o P1 normalmente também exige uma decisão estrutural (contingência para o ERP) que muda o comportamento dos outros problemas relacionados a rede, ao passo que o P4 pode ser endereçado depois, de forma mais isolada, no aplicativo.