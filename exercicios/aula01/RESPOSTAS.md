# Exercício — Aula 01: Evolução das Redes e Comutação

**Aluno:** Jefferson Tadeu dos Santos  
**Disciplina:** Redes e Cloud Computing (`F105414`)

> [!NOTE]
> **Bônus ATUALIZADO:** as três medições foram realizadas em 26/08/2026 às **08:50:12**, **17:41:11** e **22:30:35**. No primeiro PR ele estava incompleto, mas nesse, que já consegui bater o horário, consegui finalizar.
> ➜ [Ir para a seção do bônus](#bonus-pendente)

## Parte A; Linha do tempo comentada
>OBS: professor, as fontes eu utilizei o Deepseek para padronizar em ABNT

### ARPANET (1969)
**O problema que resolvia:** os computadores utilizados por universidades e centros de pesquisa funcionavam, em grande parte, de forma isolada. Era necessário permitir que instituições geograficamente separadas pudessem interligar seus computadores e compartilhar recursos computacionais por uma rede comum.

**A solução:** ARPANET implementa uma rede de comutação de pacotes interligando diferentes centros de pesquisa. Os computadores antes eram conectados em uma rede por equipamentos intermediários chamados IMPs (Interface Message Processors), responsáveis pelo encaminhamento dos dados. O primeiro IMP foi instalado na UCLA em setembro de 1969 e depois vieram outros.

**O que isso criou:** conectar computadores por uma mesma infraestrutura não eliminava as diferenças entre seus sistemas e protocolos. Mas no decorrer que surgiam as novas tecnologias surgiu uma nova demanda: como fazer não somente computadores de uma rede, mas REDES DIFERENTES, com tecnologias pr[oprias, comunicarem-se entre si. Esse problema de interoperabilidade ajudaria a conduzir ao desenvolvimento da arquitetura TCP/IP.

fonte:
LEINER, Barry M. et al. A brief history of the Internet. Internet Society, 1997. Disponível em: https://www.internetsociety.org/internet/history-internet/brief-history-internet/. Acesso em: 25 ago. 2026., de 17:02


### Ethernet (1973)

**O problema que resolvia:** enquanto redes como a ARPANET tratavam da comunicação entre computadores mais distantes, também existia a necessidade de interligar computadores próximos, dentro de escritórios, laboratórios e edifícios, permitindo o compartilhamento de recursos sem que cada par de máquinas precisasse de um enlace dedicado.

**A solução:** em 1973 Robert Metcalfe propôs na Xerox PARC a Ethernet. A ideia evoluiu para uma rede local em que diversas estações compartilhavam um mesmo meio de transmissão. Na Ethernet original não tinha um controlador central decidindo qual computador poderia transmitir, então as próprias estações coordenavam o acesso ao meio compartilhado.

**O que isso criou:** compartilhar o mesmo canal significava que duas estações poderiam tentar transmitir quase simultaneamente e causar uma batida (ou "colisão"). Quando isso acontecia as transmissões precisavam ser interrompidas e repetidas após intervalos calculados. E no decorrer que aumentavam o tráfego e a quantidade de máquinas disputando o mesmo meio, aumentava também o problema da contenção. A evolução posterior para bridges, switches e enlaces full-duplex, etc, reduziu e nas Ethernet comutadas modernas, eliminou as colisões como parte normal do funcionamento dos enlaces.

fonte:
COMPUTER HISTORY MUSEUM. *Xerox researcher proposes “Ethernet”*. This Day in History, 22 maio 1973. Disponível em: https://www.computerhistory.org/tdih/may/22/. Acesso em: 25 ago. 2026.

METCALFE, Robert M.; BOGGS, David R. Ethernet: distributed packet switching for local computer networks. *Communications of the ACM*, v. 19, n. 7, p. 395–404, jul. 1976. DOI: 10.1145/360248.360253. Disponível em: https://www.cs.cornell.edu/courses/cs414/2002sp/papers/ethernet/ethernet.htm. Acesso em: 25 ago. 2026., 22:52


### TCP/IP na ARPANET (1983)

**O problema que resolvia:** a ARPANET utilizava originalmente o NCP (Network Control Program). Esse modelo atendia à comunicação entre seus próprios hosts, mas a pesquisa em redes já havia produzido outras redes baseadas em tecnologias diferentes. Então era necessário criar uma arquitetura na qual redes distintas pudessem ser interligadas sem precisar utilizar a mesma tecnologia física.

**A solução:** foi realizada a migração da ARPANET do NCP para IP TCP. O plano formal determinava uma transição completa até 1 de janeiro de 1983. Com o IP foi finalmente possível transportar datagramas através de um conjunto de redes interligadas. Protocolos superiores (por exemplo, o TCP) forneciam funções adicionais necessárias às aplicações.

**O que isso criou:** a interligação de redes heterogêneas ampliou enormemente o alcance da comunicação, mas distribuiu responsabilidades entre diferentes camadas. O próprio IP não fornece confiabilidade fim a fim, controle de fluxo ou garantia de sequenciamento; essas funções precisam ser implementadas por protocolos superiores quando necessárias. E à medida que a “rede de redes” cresce, surgem problemas de escala relacionados a endereçamento, roteamento e administração.

fontes:
POSTEL, Jon. *NCP/TCP transition plan*. RFC 801. [S. l.]: RFC Editor, nov. 1981. DOI: 10.17487/RFC0801. Disponível em: https://www.rfc-editor.org/info/rfc801. Acesso em: 25 ago. 2026., 23:29

POSTEL, Jon. *Internet Protocol*. RFC 791. [S. l.]: RFC Editor, set. 1981. DOI: 10.17487/RFC0791. Disponível em: https://www.rfc-editor.org/info/rfc791. Acesso em: 25 ago. 2026., 23:34


### DNS (1983)

**O problema que resolvia:** os nomes dos computadores da ARPA Internet eram registrados em uma tabela global mantida pelo Network Information Center e distribuída como o arquivo 'HOSTS.TXT'. No decorrer que a internet ia crescendo, tanto o tamanho dessa tabela quanto a frequência de suas atualizações estavam chegando ao limite do que podia ser administrado de forma centralizada.

**A solução:** o DNS introduziu um espaço de nomes hierárquico e uma base de dados distribuída. Em vez de uma única instituição manter uma cópia completa e centralizada de todos os nomes, diferentes partes da árvore de domínios poderiam ficar sob responsabilidade de diferentes servidores. O sistema também passou a utilizar mecanismos como delegação, servidores autoritativos, resolvers e cache.

**O que isso criou:** a resolução de nomes tornou-se uma nova dependência da infraestrutura. Um servidor pode estar funcionando e seu endereço IP pode continuar alcançável, mas o serviço pode parecer indisponível ao usuário caso o nome não possa ser resolvido. O caráter distribuído e o uso de cache também criam problemas próprios: dados podem permanecer temporariamente desatualizados, servidores precisam ser corretamente configurados e a confiança nas respostas recebidas passa a fazer parte da segurança da comunicação.

fontes:
MOCKAPETRIS, Paul. *Domain names: concepts and facilities*. RFC 882. [S. l.]: RFC Editor, nov. 1983. DOI: 10.17487/RFC0882. Disponível em: https://www.rfc-editor.org/info/rfc882. Acesso em: 25 ago. 2026., 23:59


### IPv6 (1998)

**O problema que resolvia:** o IPv4 utiliza endereços de 32 bits. Com a rápida expansão da Internet logo se tornaevidente que esse espaço de endereçamento não seria suficiente indefinidamente. Já na década de 1990, o IETF estudava quanto tempo restaria antes do esgotamento do espaço IPv4 e procurava uma nova geração do protocolo capaz de sustentar o crescimento futuro da Internet.

**A solução:** o IPv6 adotou endereços de 128 bits, aumentando enormemente o espaço disponível. Além do novo endereçamento, a nova versão modificou aspectos do cabeçalho IP e foi projetada para permitir extensões por meio de cabeçalhos adicionais. A especificação consolidada na RFC 2460 foi publicada em dezembro de 1998.

**O que isso criou:** o IPv6 não poderia substituir o IPv4 instantaneamente, porque bilhões de sistemas, equipamentos e aplicações já dependiam da versão anterior. Surgiu, portanto, um problema de transição e coexistência. Passaram a ser necessários mecanismos como operação simultânea dos dois protocolos (dual stack), encapsulamento/e túneis e formas de tradução. Desse modo um protocolo criado para resolver um problema de escala introduziu um processo de migração que se estende por décadas e aumenta a complexidade operacional das redes.

fontes:
BRADNER, Scott; MANKIN, Allison. *The recommendation for the IP Next Generation Protocol*. RFC 1752. [S. l.]: RFC Editor, jan. 1995. DOI: 10.17487/RFC1752. Disponível em: https://www.rfc-editor.org/info/rfc1752. Acesso em: 25 ago. 2026. 00:20

DEERING, Stephen E.; HINDEN, Robert M. *Internet Protocol, Version 6 (IPv6) Specification*. RFC 2460. [S. l.]: RFC Editor, dez. 1998. DOI: 10.17487/RFC2460. Disponível em: https://www.rfc-editor.org/info/rfc2460. Acesso em: 25 ago. 2026. 00:35


### Contêineres e orquestração (2010s)

**O problema que resolvia:** aplicações dependem de bibliotecas, versões, arquivos de configuração e características específicas do ambiente em que executam. Isso fazia com que um software que funcionava no ambiente de desenvolvimento pudesse apresentar problemas quando transferido para outro servidor. Ao mesmo tempo, operar manualmente grandes quantidades de aplicações distribuídas por muitos servidores tornava-se cada vez mais difícil.

**A solução:** tecnologias de contêineres passaram a fornecer uma forma padronizada de empacotar e executar aplicações com suas dependências em ambientes isolados e reproduzíveis. O Docker, apresentado publicamente em 2013, tornou os contêineres Linux muito mais acessíveis. Mas a popularização dos contêineres criou outra necessidade: administrar muitos deles em escala. Ferramentas de orquestração passaram então a automatizar atividades como implantação, operação, recuperação e escalabilidade. O Kubernetes teve seu primeiro commit público em 2014 e chegou à versão 1.0 em 2015.

**O que isso criou:** a automação não elimina a complexidade de uma infraestrutura distribuída, claro; parte dela é transferida para a própria plataforma de orquestração. Mas passam a existir componentes adicionais responsáveis por descoberta de serviços, redes virtuais, armazenamento, configuração, escalonamento, observabilidade e estado do cluster. Uma falha ou configuração incorreta no plano de controle pode afetar várias aplicações simultaneamente. Portanto, contêineres facilitaram a portabilidade das aplicações e a orquestração facilitou sua operação em escala, mas criaram uma nova camada de infraestrutura que também precisa ser compreendida, protegida e monitorada.

Fontes:
JOHNSTON, Scott. *Docker: nine years young*. Docker, 15 mar. 2022. Disponível em: https://www.docker.com/blog/docker-nine-years-young/. Acesso em: 25 ago. 2026., 00:44

DOCKER. *What is a container?* Docker Docs. [S. l.], [s. d.]. Disponível em: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/. Acesso em: 25 ago. 2026., 00:50

KILLEN, Bob et al. *10 years of Kubernetes*. Kubernetes, 6 jun. 2024. Disponível em: https://kubernetes.io/blog/2024/06/06/10-years-of-kubernetes/. Acesso em: 25 ago. 2026., 00:50



## Parte B — Circuitos × pacotes

### B1 — Cirurgia assistida à distância

**Modelo escolhido:** comutação de circuitos

**O que o cenário exige:** antes de tudo a previsibilidade e total (ou somente alta) disponibilidade -, sim tem a baixa latência, etc. O movimento realizado pelo cirurgião em Recife precisa produzir uma resposta no instrumento em Petrolina de maneira rápida e evidentemente consistente. Em uma aplicação dessa criticidade seprecisa de algo além de uma boa média de atraso se eventualmente surgirem picos muito maiores. Estudos de telessurgia mostram que a latência afeta diretamente a precisão da operação e que a segurança da comunicação é uma das principais limitações desse tipo de procedimento.

**Por que o outro modelo é pior aqui:** na comutação de pacotes convencional os diferentes fluxos compartilham os mesmos enlaces. Quando existe disputa por recursos os pacotes podem permanecer em filas e apresentar atraso variável, além de poderem ser perdidos ou chegar fora de ordem. Isso é aceitável em diversas aplicações, mas é especialmente indesejável quando o pacote corresponde a um movimento de um instrumento cirúrgico. Um circuito com recursos previamente reservados representa melhor o requisito deste cenário, j[a que] reduz a influência do tráfego concorrente e oferece comportamento mais previsível.

**O que se perde com a escolha:** perde-se eficiência no compartilhamento da infraestrutura. A capacidade reservada para o circuito fica comprometida com aquela comunicação mesmo quando, em determinado instante, não está sendo totalmente utilizada. Também se perde parte da flexibilidade típica das redes de pacotes para compartilhar capacidade e contornar caminhos indisponíveis. Para uma aplicação crítica, ainda seria necessário prever redundância, pois reservar um caminho não torna esse caminho imune a falhas.

> pergunta ao professor, posso fazer em aula caso eu lembre: hoje telessurgia (a contemporânea) não pode também pode funcionar sobre redes IP? achei alguns sites e comentários no reddit sobre, fiquei curioso.


### B2 — Backup noturno de 400 GB

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** principalmente **eficiência e throughput**. O objetivo é transferir uma grande quantidade de dados dentro da janela entre 23h e 05h; cada pacote individual não precisa chegar em poucos milissegundos. Se um pacote atrasar ou precisar ser retransmitido, isso normalmente é tolerável desde que o arquivo completo chegue corretamente dentro da janela disponível. Protocolos de transporte confiáveis, como o TCP, podem detectar perdas e realizar retransmissões.

**Por que o outro modelo é pior aqui:** reservar um circuito exclusivo para o backup garantiria capacidade mais previsível, mas manteria recursos dedicados durante toda a transferência e impediria que essa capacidade fosse aproveitada por outros fluxos. Como backup é uma transferência volumosa, porém tolerante a variações momentâneas de atraso, a eficiência obtida pelo compartilhamento dos enlaces é mais importante do que uma latência fixa por pacote. O próprio IETF trata armazenamento em rede, transferência de arquivos e backup como exemplos de tráfego de alta vazão.

**O que se perde com a escolha:** perde-se **previsibilidade absoluta da taxa de transferência e do horário de conclusão**. Se houver congestionamento, perdas ou concorrência por banda, o throughput pode diminuir e retransmissões podem prolongar o backup. Por isso, escolher pacotes não elimina a necessidade de dimensionar o enlace: é preciso haver capacidade suficiente para que os 400 GB terminem dentro das seis horas mesmo considerando os demais usos da rede e alguma sobrecarga.

---

### B3 — Sincronização dos 40 vendedores

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** principalmente eficiência, escalabilidade e capacidade de compartilhar a rede. São 40 vendedores enviando pequenas quantidades de informação em momentos diferentes ao longo do dia. O tráfego portanto é intermitente: um vendedor pode transmitir alguns kilobytes e depois permanecer vários minutos sem enviar nada.

**Por que o outro modelo é pior aqui:** manter um circuito reservado para cada vendedor desperdiçaria capacidade durante quase todo o tempo pq a maior parte desses circuitos ficaria ociosa entre uma sincronização e outra. Com pacotes, a mesma infraestrutura móvel pode atender muitos usuários e disponibilizar a capacidade para quem estiver transmitindo naquele momento. Esse é justamente um caso em que o compartilhamento estatístico dos recursos é vantajoso.

**O que se perde com a escolha:** não existe garantia de entrega instantânea nem de disponibilidade contínua. O vendedor pode estar em uma região com sinal ruim, a rede pode estar congestionada ou uma transmissão pode ser interrompida. Então a aplicação precisa conviver com atrasos e falhas temporárias e ser capaz de tentar a sincronização novamente. Digo isso porque no contexto desse proijeto (o Agreste) a própria especificação informa que o aplicativo atual espera uma conexão estável e falha quando o sinal oscila (no P4, só acentuando mesmo).


### B4 — Telefonia VoIP entre as quatro unidades

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** uma combinação de eficiência com baixa latência, baixo jitter e baixa perda. As 30 chamadas simultâneas são tráfego em tempo real, logo, pequenas variações são toleráveis, mas filas longas, grandes oscilações de atraso ou perda excessiva tornam a conversa desagradáve. Ao mesmo tempo faz sentido que a empresa utilize a mesma infraestrutura IP que já transporta outros serviços, em vez de manter uma rede de telefonia completamente separada.

**Por que o outro modelo é pior aqui:** circuitos dedicados dariam previsibilidade e foram, historicamente, a solução tradicional para telefonia. Mas obrigariam a reservar capacidade para cada chamada e reduziriam o benefício de utilizar uma infraestrutura convergente de dados e voz. Em uma rede IP adequadamente dimensionada, os pacotes de voz podem receber tratamento diferenciado: classificação, filas prioritárias, reserva ou garantia de recursos e controle da quantidade de chamadas admitidas, etc, etc. Assim é possível manter as vantagens econômicas da comutação de pacotes sem tratar voz exatamente como um download comum.

**O que se perde com a escolha:** perde-se a garantia IMPLICITA de um canal permanentemente reservado. O RTP (que é oprotocolo utilizado para transportar mídia em tempo real) fornece informações como sequência e temporização, mas não garante por si só entrega no prazo nem qualidade de serviço. Se a rede estiver saturada ou se a priorização estiver mal configurada, a voz poderá sofrer com jitter, atraso e perda. Portanto, VoIP sobre pacotes exige dimensionamento, QoS, monitoração e controle de congestionamento adequados.


### B5 — Por que a telefonia pôde migrar de circuitos para pacotes?

A telefonia tradicional utilizava comutação de circuitos porque uma chamada precisava de um fluxo contínuo e previsível: na ligação (durante ela)recursos permaneciam reservados para aquele usuário. As redes IP, por outro lado, nasceram com uma "filosofia" de compartilhamento e melhor esforço onde o congestionamento pode produzir filas, atraso variável e perda. Isso inicialmente tornava os pacotes menos adequados para voz interativa. A mudança não aconteceu porque esses problemas desapareceram, mas porque passamos a ter mecanismos suficientes para controlá-los.

Primeiro, a capacidade disponível nas redes aumentou muito. Enlaces de maior velocidade e redes corretamente dimensionadas reduzem a frequência e o tamanho das filas, tornando o atraso de uma rede de pacotes muito mais estável quando ela não trabalha constantemente no limite.

Segundo, surgiram protocolos destinados especificamente à mídia em tempo real. O RTP transporta áudio e vídeo com informações de sequência e temporização, permitindo que o receptor detecte perda, identifique a ordem dos pacotes e reconstrua o ritmo de reprodução. O RTCP acrescenta informações para acompanhar a qualidade da sess   ão. Isso não cria QoS sozinho, mas fornece às aplicações mecanismos próprios para lidar com características das redes de pacotes. Mas só pra lembrar, a fonte RFC 3550 diz o seguinte:
> “RTP does not address resource reservation and does not guarantee quality-of-service for real-time services.”

ou seja, o RTP ajuda a aplicação a lidar com mídia em tempo real mas não transforma uma rede IP, por si só, em um caminho com recursos reservados.

Terceiro, as redes passaram a oferecer mecanismos de Qualidade de Serviço (QoS). A arquitetura DiffServ permite classificar diferentes tipos de tráfego, e o comportamento Expedited Forwarding foi especificado justamente como um mecanismo para construir serviços com baixa perda, baixo atraso e baixo jitter. A RFC 4594 recomenda esse tratamento para telefonia IP e ainda prevê filas prioritárias, capacidade previamente dimensionada e controle de admissão de novas chamadas.

Quarto, os próprios terminais passaram a lidar melhor com a variabilidade. Informações de temporização, buffers de reprodução, codecs e técnicas de tratamento de perda conseguem absorver pequenas irregularidades sem que cada variação da rede seja imediatamente percebida pelo usuário.

OU seja, telefonia IP não transformou uma rede de pacotes em uma rede de circuitos. Ela passou a engenheirar uma rede compartilhada para que o tráfego de voz receba um comportamento próximo ao que a aplicação necessita, preservando ao mesmo tempo as vantagens de compartilhar a infraestrutura com outros serviços. O ganho é eficiência e convergência e o preço é que a qualidade da chamada passa a depender de capacidade, QoS e boa operação da rede.

### Fontes da Parte B
>obs: formatação das referencias usei o Deepseek para organizar

BARBA, Patrick et al. *Remote telesurgery in humans: a systematic review*. Surgical Endoscopy, v. 36, n. 5, p. 2771–2777, 2022. DOI: 10.1007/s00464-022-09074-4. Disponível em: [PubMed — Remote telesurgery in humans](https://pubmed.ncbi.nlm.nih.gov/35246740). Acesso em: 26 ago. 2026.

BABiarz, J.; CHAN, K.; BAKER, F. *Configuration Guidelines for DiffServ Service Classes*. RFC 4594. RFC Editor, ago. 2006. DOI: 10.17487/RFC4594. Disponível em: [RFC Editor — RFC 4594](https://www.rfc-editor.org/info/rfc4594). Acesso em: 26 ago. 2026.

DAVIE, B. et al. *An Expedited Forwarding PHB (Per-Hop Behavior)*. RFC 3246. RFC Editor, mar. 2002. DOI: 10.17487/RFC3246. Disponível em: [RFC Editor — RFC 3246](https://www.rfc-editor.org/info/rfc3246). Acesso em: 26 ago. 2026.

SCHULZRINNE, H.; CASNER, S.; FREDERICK, R.; JACOBSON, V. *RTP: A Transport Protocol for Real-Time Applications*. RFC 3550. RFC Editor, jul. 2003. DOI: 10.17487/RFC3550. Disponível em: [RFC Editor — RFC 3550](https://www.rfc-editor.org/info/rfc3550). Acesso em: 26 ago. 2026.

EDDY, Wesley (ed.). *Transmission Control Protocol (TCP)*. RFC 9293. RFC Editor, ago. 2022. DOI: 10.17487/RFC9293. Disponível em: [RFC Editor — RFC 9293](https://www.rfc-editor.org/info/rfc3550). Acesso em: 26 ago. 2026.


## Parte C — Laboratório: o caminho real

### C1 — Onde você está (esse é o nome que tá na parte C, deixei assim mesmo, não sei see devo mudar)

> 📷 [Ver print C1](#evidencia-c1)

>Distro que utilizo: CachyOS

<a id="saida-c1"></a>

Comando que executei:
```bash
ip addr ; ip route
```

Saída:
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever

2: enp63s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 04:58:5d:20:37:60 brd ff:ff:ff:ff:ff:ff
    altname enx04585d203760

3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 24:b2:b9:0c:91:87 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.112/24 brd 192.168.1.255 scope global dynamic noprefixroute wlan0
       valid_lft 3826sec preferred_lft 3826sec
    inet6 fe80::d059:5612:d9f1:207e/64 scope link noprefixroute
       valid_lft forever preferred_lft forever

4: br-544471b7272b: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 0
    link/ether 02:76:73:67:53:3d brd ff:ff:ff:ff:ff:ff
    inet 172.19.0.1/16 brd 172.19.255.255 scope global br-544471b7272b
       valid_lft forever preferred_lft forever

5: br-612630dd0fdb: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 0
    link/ether f2:13:5b:a9:40:eb brd ff:ff:ff:ff:ff:ff
    inet 172.22.0.1/16 brd 172.22.255.255 scope global br-612630dd0fdb
       valid_lft forever preferred_lft forever
    inet6 fe80::f013:5bff:fea9:40eb/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

6: br-8e7ab0429ad0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 0
    link/ether 86:aa:d0:43:4e:d3 brd ff:ff:ff:ff:ff:ff
    inet 172.21.0.1/16 brd 172.21.255.255 scope global br-8e7ab0429ad0
       valid_lft forever preferred_lft forever
    inet6 fe80::84aa:d0ff:fe43:4ed3/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

7: br-bc3cd46a6d9d: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 0
    link/ether 8a:83:13:44:a7:de brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.1/16 brd 172.20.255.255 scope global br-bc3cd46a6d9d
       valid_lft forever preferred_lft forever

8: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 0
    link/ether 02:9c:57:41:2e:9e brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::9c:57ff:fe41:2e9e/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

9: br-e82bbbeeb9e6: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 0
    link/ether 7e:39:cf:ae:54:47 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-e82bbbeeb9e6
       valid_lft forever preferred_lft forever

10: vethee34d2d@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-8e7ab0429ad0 state UP group default qlen 0
    link/ether ce:fd:c6:d5:8e:9d brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::ccfd:c6ff:fed5:8e9d/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

11: vethdd2b526@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-612630dd0fdb state UP group default qlen 0
    link/ether e2:06:66:b8:53:12 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::c8fb:3ff:fe79:3c2a/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

12: veth9d9d83d@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-612630dd0fdb state UP group default qlen 0
    link/ether 46:60:9c:f0:b1:d2 brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::84:71ff:fee7:dfc3/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

15: vethbeae1cb@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-612630dd0fdb state UP group default qlen 0
    link/ether 9e:2a:87:0b:45:9f brd ff:ff:ff:ff:ff:ff link-netnsid 5
    inet6 fe80::9c2a:87ff:fe0b:459f/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

22: veth363f872@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-612630dd0fdb state UP group default qlen 0
    link/ether 52:82:c4:2e:18:ee brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::5082:c4ff:fe2e:18ee/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

23: veth373c0ef@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-612630dd0fdb state UP group default qlen 0
    link/ether 42:dc:5b:ef:f7:b1 brd ff:ff:ff:ff:ff:ff link-netnsid 4
    inet6 fe80::40dc:5bff:feef:f7b1/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

default via 192.168.1.1 dev wlan0 proto dhcp src 192.168.1.112 metric 600
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
172.18.0.0/16 dev br-e82bbbeeb9e6 proto kernel scope link src 172.18.0.1 linkdown
172.19.0.0/16 dev br-544471b7272b proto kernel scope link src 172.19.0.1 linkdown
172.20.0.0/16 dev br-bc3cd46a6d9d proto kernel scope link src 172.20.0.1 linkdown
172.21.0.0/16 dev br-8e7ab0429ad0 proto kernel scope link src 172.21.0.1
172.22.0.0/16 dev br-612630dd0fdb proto kernel scope link src 172.22.0.1
192.168.1.0/24 dev wlan0 proto kernel scope link src 192.168.1.112 metric 600
```

**Endereço IPv4:** `192.168.1.112`

**Máscara:** `/24`, equivalente a `255.255.255.0`.

**Gateway padrão:** `192.168.1.1`.

**Interface utilizada:** `wlan0`.

**Classificação do endereço:** privado.

O endereço `192.168.1.112` pertence ao bloco privado `192.168.0.0/16`, utilizado em redes internas. A rota padrão confirma que o tráfego destinado a outras redes é enviado pela interface `wlan0` para o gateway `192.168.1.1`.

Também aparecem várias interfaces com endereços `172.x.x.x`. Elas pertencem às redes virtuais criadas pelo Docker e não representam a conexão principal da máquina com a Internet. A interface Ethernet `enp63s0` também está presente, mas aparece como `NO-CARRIER` e `DOWN`, portanto não estava conectada no momento da medição.

O endereço público utilizado pela conexão com a Internet não pode ser determinado apenas pelo `ip addr`. O endereço identificado em `wlan0` é o endereço privado atribuído à máquina dentro da rede local.


### C2 — Alcance e atraso

> 📷 [Ver print da C2](#evidencia-c2)

<a id="saida-c2"></a>

Total 20 pings para cada um:
#### 1.1.1.1

```text
PING 1.1.1.1 (1.1.1.1) 56(84) bytes de dados.
64 bytes de 1.1.1.1: icmp_seq=1 ttl=252 tempo=19.9 ms
64 bytes de 1.1.1.1: icmp_seq=2 ttl=252 tempo=21.4 ms
64 bytes de 1.1.1.1: icmp_seq=3 ttl=252 tempo=15.2 ms
64 bytes de 1.1.1.1: icmp_seq=4 ttl=252 tempo=9.90 ms
64 bytes de 1.1.1.1: icmp_seq=5 ttl=252 tempo=20.1 ms
64 bytes de 1.1.1.1: icmp_seq=6 ttl=252 tempo=19.6 ms
64 bytes de 1.1.1.1: icmp_seq=7 ttl=252 tempo=4.94 ms
64 bytes de 1.1.1.1: icmp_seq=8 ttl=252 tempo=18.9 ms
64 bytes de 1.1.1.1: icmp_seq=9 ttl=252 tempo=21.9 ms
64 bytes de 1.1.1.1: icmp_seq=10 ttl=252 tempo=21.6 ms
64 bytes de 1.1.1.1: icmp_seq=11 ttl=252 tempo=19.8 ms
64 bytes de 1.1.1.1: icmp_seq=12 ttl=252 tempo=2.39 ms
64 bytes de 1.1.1.1: icmp_seq=13 ttl=252 tempo=5.41 ms
64 bytes de 1.1.1.1: icmp_seq=14 ttl=252 tempo=20.1 ms
64 bytes de 1.1.1.1: icmp_seq=15 ttl=252 tempo=20.2 ms
64 bytes de 1.1.1.1: icmp_seq=16 ttl=252 tempo=5.29 ms
64 bytes de 1.1.1.1: icmp_seq=17 ttl=252 tempo=21.9 ms
64 bytes de 1.1.1.1: icmp_seq=18 ttl=252 tempo=19.9 ms
64 bytes de 1.1.1.1: icmp_seq=19 ttl=252 tempo=17.0 ms
64 bytes de 1.1.1.1: icmp_seq=20 ttl=252 tempo=20.0 ms

--- 1.1.1.1 estatísticas de ping ---
20 pacotes transmitidos, 20 recebidos, 0% packet loss, time 19022ms
rtt min/avg/max/mdev = 2.392/16.268/21.934/6.458 ms
```

#### [www.unit.br](http://www.unit.br)

```text
PING group24.sites.hscoscdn20.net (199.60.103.2) 56(84) bytes de dados.
64 bytes de 199.60.103.2: icmp_seq=1 ttl=53 tempo=43.7 ms
64 bytes de 199.60.103.2: icmp_seq=2 ttl=53 tempo=61.2 ms
64 bytes de 199.60.103.2: icmp_seq=3 ttl=53 tempo=43.8 ms
64 bytes de 199.60.103.2: icmp_seq=4 ttl=53 tempo=61.2 ms
64 bytes de 199.60.103.2: icmp_seq=5 ttl=53 tempo=43.9 ms
64 bytes de 199.60.103.2: icmp_seq=6 ttl=53 tempo=46.9 ms
64 bytes de 199.60.103.2: icmp_seq=7 ttl=53 tempo=62.1 ms
64 bytes de 199.60.103.2: icmp_seq=8 ttl=53 tempo=63.4 ms
64 bytes de 199.60.103.2: icmp_seq=9 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=10 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=11 ttl=53 tempo=43.4 ms
64 bytes de 199.60.103.2: icmp_seq=12 ttl=53 tempo=55.8 ms
64 bytes de 199.60.103.2: icmp_seq=13 ttl=53 tempo=51.0 ms
64 bytes de 199.60.103.2: icmp_seq=14 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=15 ttl=53 tempo=61.0 ms
64 bytes de 199.60.103.2: icmp_seq=16 ttl=53 tempo=43.5 ms
64 bytes de 199.60.103.2: icmp_seq=17 ttl=53 tempo=59.4 ms
64 bytes de 199.60.103.2: icmp_seq=18 ttl=53 tempo=60.9 ms
64 bytes de 199.60.103.2: icmp_seq=19 ttl=53 tempo=46.7 ms
64 bytes de 199.60.103.2: icmp_seq=20 ttl=53 tempo=61.0 ms

--- group24.sites.hscoscdn20.net estatísticas de ping ---
20 pacotes transmitidos, 20 recebidos, 0% packet loss, time 19021ms
rtt min/avg/max/mdev = 43.449/54.681/63.362/7.876 ms
```

#### [www.mit.edu](http://www.mit.edu)

```text
PING e9566.dscb.akamaiedge.net (104.79.247.139) 56(84) bytes de dados.
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=1 ttl=52 tempo=14.4 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=2 ttl=52 tempo=31.7 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=3 ttl=52 tempo=32.0 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=4 ttl=52 tempo=30.4 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=5 ttl=52 tempo=31.9 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=6 ttl=52 tempo=14.5 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=7 ttl=52 tempo=29.0 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=8 ttl=52 tempo=28.3 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=9 ttl=52 tempo=30.2 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=10 ttl=52 tempo=32.1 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=11 ttl=52 tempo=16.2 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=12 ttl=52 tempo=31.8 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=13 ttl=52 tempo=14.6 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=14 ttl=52 tempo=32.2 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=15 ttl=52 tempo=32.2 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=16 ttl=52 tempo=14.6 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=17 ttl=52 tempo=27.8 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=18 ttl=52 tempo=30.1 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=19 ttl=52 tempo=31.6 ms
64 bytes de a104-79-247-139.deploy.static.akamaitechnologies.com (104.79.247.139): icmp_seq=20 ttl=52 tempo=17.3 ms

--- e9566.dscb.akamaiedge.net estatísticas de ping ---
20 pacotes transmitidos, 20 recebidos, 0% packet loss, time 19020ms
rtt min/avg/max/mdev = 14.358/26.150/32.172/7.250 ms
```

#### Comparando:

| Destino                           | Mínimo    | Médio     | Máximo    | Perda | Variação (máx − mín) |
| --------------------------------- | --------- | --------- | --------- | ----- | -------------------- |
| 1.1.1.1                           | 2.392 ms  | 16.268 ms | 21.934 ms | 0%    | 19.542 ms            |
| [www.unit.br](http://www.unit.br) | 43.449 ms | 54.681 ms | 63.362 ms | 0%    | 19.913 ms            |
| [www.mit.edu](http://www.mit.edu) | 14.358 ms | 26.150 ms | 32.172 ms | 0%    | 17.814 ms            |

O destino que apresentou a maior variação foi esse `www.unit.br` com `19.913 ms` entre o menor e o maior tempo medido. A diferença foi pequena em relação ao `1.1.1.1`, que apresentou variação de `19.542 ms`. Notei que mesmo que a dns/cdn pode direcionar o usuário para uma infraestrutura geograficamente mais próxima.

Mesmo quando os pacotes percorrem o mesmo caminho lógico, o tempo de ida e volta não precisa ser constante. Cada pacote pode encontrar condições diferentes ao longo do percurso. Filas nos roteadores podem estar maiores ou menores naquele instante; outros usuários podem disputar o mesmo enlace; a própria rede Wi-Fi pode introduzir espera e retransmissões; e os equipamentos intermediários também têm tempos variáveis de processamento. COm isso a comutação de pacotes oferece compartilhamento eficiente da infraestrutura, mas não garante um atraso idêntico para todos os pacotes. Essa diferença entre os tempos observados é uma manifestação do jitter da comunicação.


### C3 — Quatro caminhos

> 📷 [Ver print da C3](#evidencia-c3)

<a id="saida-c3"></a>

Foram executados os seguintes comandos:

```bash
traceroute www.unit.br
traceroute 1.1.1.1
traceroute www.mit.edu
traceroute www.cesar.org.br
```
#### Saída — `www.unit.br`

```text
traceroute to www.unit.br (199.60.103.254), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  4.237 ms  4.201 ms  4.191 ms
 2  100.64.0.1 (100.64.0.1)  4.342 ms  4.330 ms  5.656 ms
 3  172.16.11.2 (172.16.11.2)  5.641 ms  5.628 ms  5.613 ms
 4  172.16.201.6 (172.16.201.6)  7.111 ms  3.790 ms  3.775 ms
 5  172.16.201.1 (172.16.201.1)  6.133 ms  6.119 ms  6.107 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  3.998 ms  3.062 ms  3.033 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  39.483 ms  39.468 ms  39.457 ms
 9  * * *
10  172.68.16.33 (172.68.16.33)  46.965 ms 172.68.16.107 (172.68.16.107)  46.951 ms 172.68.16.115 (172.68.16.115)  44.790 ms
11  199.60.103.254 (199.60.103.254)  45.695 ms  45.394 ms  45.381 ms
```

#### Saída — `1.1.1.1`

```text
traceroute to 1.1.1.1 (1.1.1.1), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  3.824 ms  3.775 ms  3.760 ms
 2  100.64.0.1 (100.64.0.1)  3.747 ms  3.734 ms  3.723 ms
 3  one.one.one.one (1.1.1.1)  7.166 ms  7.155 ms  7.242 ms
```

#### Saída — `www.mit.edu`

```text
traceroute to www.mit.edu (104.79.247.139), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  4.414 ms  4.377 ms  4.348 ms
 2  100.64.0.1 (100.64.0.1)  23.558 ms  23.536 ms  23.535 ms
 3  172.16.11.2 (172.16.11.2)  23.516 ms  23.496 ms  23.632 ms
 4  172.16.201.6 (172.16.201.6)  3.911 ms  3.892 ms  3.874 ms
 5  172.16.201.1 (172.16.201.1)  23.558 ms  23.563 ms  23.519 ms
 6  * * *
 7  10.123.8.105 (10.123.8.105)  15.863 ms  18.321 ms  18.285 ms
 8  10.123.0.38 (10.123.0.38)  20.685 ms  20.663 ms  20.637 ms
 9  10.123.8.34 (10.123.8.34)  15.780 ms  15.744 ms  15.730 ms
10  as20940.fortaleza.ce.ix.br (45.68.73.166)  15.584 ms  15.575 ms  15.542 ms
11  lo1.r03.stem01.for01.fab.netarch.akamai.com (2.16.186.20)  15.660 ms  15.653 ms  15.643 ms
12  lo1.r04.spine03.for01.fab.netarch.akamai.com (2.16.186.13)  15.814 ms lo1.r03.spine02.for01.fab.netarch.akamai.com (2.16.186.8)  15.781 ms lo1.r03.spine01.for01.fab.netarch.akamai.com (2.16.186.4)  14.415 ms
13  lo1.r01.leaf01.for01.fab.netarch.akamai.com (2.16.186.22)  14.226 ms lo1.r02.leaf01.for01.fab.netarch.akamai.com (2.16.186.23)  15.041 ms lo1.r01.leaf01.for01.fab.netarch.akamai.com (2.16.186.22)  15.015 ms
14  vlan100.r05.tor01.for01.fab.netarch.akamai.com (2.16.187.33)  15.007 ms  15.104 ms  15.091 ms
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
```

#### Saída — `www.cesar.org.br`

```text
traceroute to www.cesar.org.br (108.139.119.46), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  4.133 ms  4.085 ms  4.064 ms
 2  100.64.0.1 (100.64.0.1)  4.206 ms  4.151 ms  5.283 ms
 3  172.16.11.2 (172.16.11.2)  6.573 ms  6.561 ms  6.549 ms
 4  172.16.201.6 (172.16.201.6)  4.443 ms  4.433 ms  4.421 ms
 5  172.16.201.1 (172.16.201.1)  6.522 ms  6.510 ms  6.498 ms
 6  * * *
 7  10.123.8.105 (10.123.8.105)  17.711 ms  15.667 ms  16.143 ms
 8  10.123.0.38 (10.123.0.38)  14.331 ms  14.322 ms  14.314 ms
 9  10.123.8.34 (10.123.8.34)  24.286 ms  24.275 ms  24.267 ms
10  * * *
11  * * *
12  15.230.197.7 (15.230.197.7)  14.260 ms * *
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
```

#### Análise dos caminhos

**1. Quantos saltos até cada destino?**

| Destino            | Resultado                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------- |
| `www.unit.br`      | 11 saltos                                                                                      |
| `1.1.1.1`          | 3 saltos                                                                                       |
| `www.mit.edu`      | não foi possível determinar; o destino não respondeu ao `traceroute` até o limite de 30 saltos |
| `www.cesar.org.br` | não foi possível determinar; o destino não respondeu ao `traceroute` até o limite de 30 saltos |

No caso do MIT, o último salto que respondeu foi o 14. No cesar o último salto com alguma resposta foi o 12. Em nenhum dos dois casos o IP final apareceu respondendo ao `traceroute`, k.

**2. Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa?**

Os quatro caminhos possuem **dois saltos iniciais em comum**:

1. `_gateway (192.168.1.1)`;
2. `100.64.0.1`.

O primeiro é o gateway da minha rede local. O segundo endereço pertence ao bloco `100.64.0.0/10` que é especifico para dar espaço compartilhado utilizado por provedores e associado a implementações de Carrier-Grade NAT (CGNAT), pelo que pude pesquiser pra relembrar. Depois do segundo salto os caminhos começam a divergir, tipo, isso mostra decisões de encaminhamento realizadas pela rede do provedor: de acordo com o endereço de destino e as rotas disponíveis, os pacotes podem ser enviados por caminhos e interconexões diferentes. O caso de `1.1.1.1` chaou minha atenção porque o destino já é alcançado no terceiro salto, enquanto os outros três caminhos continuam atravessando diversos equipamentos.

**3. Em qual salto o atraso dá o maior pulo? O que costuma haver ali?**

O maior aumento claramente observável ocorreu no caminho para `www.unit.br`, entre os saltos 7 e 8. No salto 7, os tempos estavam próximos de `3 ms`, enquanto no salto 8 passaram para aproximadamente `39 ms`.

O salto 8 foi:

`ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)`

O nome identifica a *Cirion Technologies*. Um aumento desse tipo pode aparecer quando o tráfego entra em um backbone (informação que confimei com o Gemini), cruza uma interconexão entre redes ou passa a percorrer uma distância maior. Observo também que o `traceroute` mede o tempo de ida e volta entre minha máquina e cada equipamento que responde. Então subtrair diretamente o RTT de uma linha pelo RTT da anterior não fornece a latência exata de um único enlace. O resultado apenas mostra então que daquele ponto houve uma mudança significativa no tempo observado.

**4. Há linhas com `* * *`? O que elas significam — e o que elas não significam?**

Os asteriscos indicam que as sondas enviadas pelo `traceroute` não receberam resposta dentro do tempo esperado. Isso pode ocorrer porque determinado roteador não responde a esse tipo de mensagem, porque existe filtragem por firewall, limitação de respostas ICMP ou porque alguma resposta foi perdida. O caminha pra `www.unit.br` por exemplo: o salto 6 apresentou `* * *`, mas os saltos 7, 8, 10 e 11 responderam normalmente. OU seja, o tráfego continuou sendo encaminhado mesmo sem uma resposta do equipamento correspondente ao salto 6.

Nos caminhos para MIT e CESAR, vários `* * *` aparecem no final. Nesses casos, como o endereço final também não respondeu, não sei como determinarquantos saltos realmente existem até o destino.

**5. Algum nome de roteador intermediário revela cidade ou operadora?**

Sim, o `www.mit.edu`:

`as20940.fortaleza.ce.ix.br (45.68.73.166)`

De Fortaleza, Ceará, e o domínio `ix.br` identifica infraestrutura relacionada ao IX.br, o sistema brasileiro de Pontos de Troca de Tráfego.

Logo depois aparecem equipamentos da Akamai:

`lo1.r03.stem01.for01.fab.netarch.akamai.com`

O domínio `akamai.com` identifica a Akamai, enquanto o código `for01` é identificado como Fortaleza também.

No caminho para `www.unit.br` também apareceu:

`ae3.3601.ebr2.sap1.ciriontechnologies.net`

Esse hostname identifica a Cirion Technologies, não conheço.

**6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?**

O resultado foi diferente do que o nome `www.mit.edu` poderia sugerir. Na execução o nome resolveu para o endereço `104.79.247.139`, e o caminho observado chegou no salto 10 a:

`as20940.fortaleza.ce.ix.br`

Depois disso os saltos 11 a 14 mostram equipamentos pertencentes à infraestrutura da Akamai, com hostnames contendo `akamai.com` e `for01`. Então diria que nessa medição não há evidência de que o tráfego tenha ido até o campus do MIT, em Massachusetts. O `www.mit.edu` estava sendo atendido através de infraestrutura de CDN da Akamai, e o caminho observado chegou a infraestrutura identificada em Fortaleza antes de entrar na rede da CDN. Pelo que pude pesquisar uma CDN pode manter cópias ou pontos de atendimento distribuídos geograficamente e direcionar usuários para uma infraestrutura mais próxima.

Não digo que a internet sempre escolhe o caminho geograficamente mais curto. O roteamento depende das rotas anunciadas, das interconexões existentes entre sistemas autônomos, etc, tem até questões pol[iticas envolvidas]. Neste caso, a utilização de uma CDN fez com que o serviço associado ao MIT fosse alcançado através de infraestrutura muito mais próxima do usuário do que o próprio campus do MIT.


### C4 — Duas redes

> 📷 [Ver print da C4](#evidencia-c4)

Para comparar o comportamento de duas redes diferentes, executei o `ping` para `www.unit.br` primeiro na minha rede Wi-Fi residencial e depois em uma conexão de rede móvel compartilhada com o notebook.

#### Rede 1 — Wi-Fi residencial

Comando executado:

```bash
ping -c 20 www.unit.br
```

Saída obtida:

```text
PING group24.sites.hscoscdn20.net (199.60.103.2) 56(84) bytes de dados.
64 bytes de 199.60.103.2: icmp_seq=1 ttl=53 tempo=43.7 ms
64 bytes de 199.60.103.2: icmp_seq=2 ttl=53 tempo=61.2 ms
64 bytes de 199.60.103.2: icmp_seq=3 ttl=53 tempo=43.8 ms
64 bytes de 199.60.103.2: icmp_seq=4 ttl=53 tempo=61.2 ms
64 bytes de 199.60.103.2: icmp_seq=5 ttl=53 tempo=43.9 ms
64 bytes de 199.60.103.2: icmp_seq=6 ttl=53 tempo=46.9 ms
64 bytes de 199.60.103.2: icmp_seq=7 ttl=53 tempo=62.1 ms
64 bytes de 199.60.103.2: icmp_seq=8 ttl=53 tempo=63.4 ms
64 bytes de 199.60.103.2: icmp_seq=9 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=10 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=11 ttl=53 tempo=43.4 ms
64 bytes de 199.60.103.2: icmp_seq=12 ttl=53 tempo=55.8 ms
64 bytes de 199.60.103.2: icmp_seq=13 ttl=53 tempo=51.0 ms
64 bytes de 199.60.103.2: icmp_seq=14 ttl=53 tempo=61.6 ms
64 bytes de 199.60.103.2: icmp_seq=15 ttl=53 tempo=61.0 ms
64 bytes de 199.60.103.2: icmp_seq=16 ttl=53 tempo=43.5 ms
64 bytes de 199.60.103.2: icmp_seq=17 ttl=53 tempo=59.4 ms
64 bytes de 199.60.103.2: icmp_seq=18 ttl=53 tempo=60.9 ms
64 bytes de 199.60.103.2: icmp_seq=19 ttl=53 tempo=46.7 ms
64 bytes de 199.60.103.2: icmp_seq=20 ttl=53 tempo=61.0 ms

--- group24.sites.hscoscdn20.net estatísticas de ping ---
20 pacotes transmitidos, 20 recebidos, 0% packet loss, time 19021ms
rtt min/avg/max/mdev = 43.449/54.681/63.362/7.876 ms
```

<a id="saida-c4"></a>

#### Rede 2 — Rede móvel

Antes da segunda medição, executei `ip route` para viés se confirmacaoe.

Executei:

```bash
ip route
```

Saída:

```text
default via 10.65.44.232 dev wlan0 proto dhcp src 10.65.44.179 metric 20600
10.65.44.0/24 dev wlan0 proto kernel scope link src 10.65.44.179 metric 600
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
172.18.0.0/16 dev br-e82bbbeeb9e6 proto kernel scope link src 172.18.0.1 linkdown
172.19.0.0/16 dev br-544471b7272b proto kernel scope link src 172.19.0.1 linkdown
172.20.0.0/16 dev br-bc3cd46a6d9d proto kernel scope link src 172.20.0.1 linkdown
172.21.0.0/16 dev br-8e7ab0429ad0 proto kernel scope link src 172.21.0.1
172.22.0.0/16 dev br-612630dd0fdb proto kernel scope link src 172.22.0.1
```

Em seguida executei:

```bash
ping -c 20 www.unit.br
```

Saída:

```text
PING group24.sites.hscoscdn20.net (199.60.103.254) 56(84) bytes de dados.
64 bytes de 199.60.103.254: icmp_seq=1 ttl=55 tempo=10465 ms
64 bytes de 199.60.103.254: icmp_seq=2 ttl=55 tempo=9553 ms
64 bytes de 199.60.103.254: icmp_seq=3 ttl=55 tempo=8546 ms
64 bytes de 199.60.103.254: icmp_seq=4 ttl=55 tempo=8946 ms
64 bytes de 199.60.103.254: icmp_seq=5 ttl=55 tempo=7942 ms
64 bytes de 199.60.103.254: icmp_seq=6 ttl=55 tempo=7217 ms
64 bytes de 199.60.103.254: icmp_seq=7 ttl=55 tempo=6751 ms
64 bytes de 199.60.103.254: icmp_seq=8 ttl=55 tempo=6491 ms
64 bytes de 199.60.103.254: icmp_seq=9 ttl=55 tempo=6427 ms
64 bytes de 199.60.103.254: icmp_seq=10 ttl=55 tempo=6305 ms
64 bytes de 199.60.103.254: icmp_seq=11 ttl=55 tempo=7918 ms
64 bytes de 199.60.103.254: icmp_seq=12 ttl=55 tempo=15342 ms
64 bytes de 199.60.103.254: icmp_seq=13 ttl=55 tempo=14664 ms
64 bytes de 199.60.103.254: icmp_seq=14 ttl=55 tempo=14120 ms
64 bytes de 199.60.103.254: icmp_seq=15 ttl=55 tempo=13603 ms
64 bytes de 199.60.103.254: icmp_seq=16 ttl=55 tempo=12915 ms
64 bytes de 199.60.103.254: icmp_seq=17 ttl=55 tempo=12087 ms
64 bytes de 199.60.103.254: icmp_seq=19 ttl=55 tempo=12941 ms
64 bytes de 199.60.103.254: icmp_seq=20 ttl=55 tempo=16095 ms

--- group24.sites.hscoscdn20.net estatísticas de ping ---
20 pacotes transmitidos, 19 recebidos, 5% packet loss, time 26545ms
rtt min/avg/max/mdev = 6304.981/10438.286/16094.583/3280.577 ms, pipe 11
```

#### Comparação das duas redes

| Rede              | Mínimo      | Médio        | Máximo       | Perda | Variação (máx − mín) |
| ----------------- | ----------- | ------------ | ------------ | ----- | -------------------- |
| Wi-Fi residencial | 43.449 ms   | 54.681 ms    | 63.362 ms    | 0%    | 19.913 ms            |
| Rede móvel        | 6304.981 ms | 10438.286 ms | 16094.583 ms | 5%    | 9789.602 ms          |

A diferença entre as duas redes foi muito grande. Na conexão Wi-Fi residencial, o atraso médio foi de `54.681 ms`, não houve perda de pacotes e a diferença entre o menor e o maior RTT foi de apenas `19.913 ms`.

Na rede de damos móveis o atraso médio subiu para `10438.286 ms`, provavelmente por causa que eu useu o bônus -, estou sem crédido, esperei o dia seguinte e fui rápido com o bônus, que deu coisa de aproximadamente`10,4 segundos`. O menor RTT que consegui observar foide `6304.981 ms`, enquanto o maior chegou a `16094.583 ms`. A variação foi de `9789.602 ms` e houve perda de `5%`, correspondente a um dos vinte pacotes enviados. O resultado mostra que duas redes diferentes podem apresentar características muito distintas mesmo quando o usuário acessa o mesmo serviço. Uma rede móvel utiliza um meio compartilhado e está sujeita a fatores como qualidade do sinal de rádio, quantidade de usuários utilizando os recursos da operadora, filas, congestionamento e políticas de gerenciamento da rede. Esses fatores podem produzir atraso variável e perda de pacotes.


As medições também exemplificam a característica da comutação de pacotes apresentada na aula: a rede compartilha seus recursos e não reserva necessariamente um caminho exclusivo com atraso constante para cada comunicação. Quando existem filas ou condições desfavoráveis, pacotes enviados para o mesmo serviço podem experimentar tempos de entrega bastante diferentes.

E vejo ainda que `www.unit.br` resolveu para endereços diferentes nas duas medições: `199.60.103.2` na primeira rede e `199.60.103.254` na segunda. ou seja, embora o hostname consultado tenha sido exatamente o mesmo, a infraestrutura de distribuição do serviço direcionou cada execução para um endereço diferente. A comparação continua válida para o objetivo do exercício como foi pedido pelo senhor (comparar o acesso a `www.unit.br` a partir de duas redes distintas), inclusive essa diferença também pode influenciar o caminho percorrido pelos pacotes.


## Parte D — Primeira leitura da Conecta Agreste

### D1 — Classificação dos problemas

As porcentagens abaixo acho conveniente lembrar que representam uma *ponderação da natureza predominante de cada problema*, e não uma medição fornecida pela empresa, óbvio.

| #  | Problema                              | Natureza                            | Por quê                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -- | ------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P1 | link da matriz cai e os centros param | `rede` (60%) + `nuvem` (40%)        | A falha que dispara *o problema é de rede* pq a queda do link da matriz interrompe a comunicação dos três centros com o ERP. Porém, o impacto é ampliado pela arquitetura atual: o ERP está concentrado em um servidor físico na matriz, fazendo com que os centros dependam desse ponto para operar. Por isso, além da conectividade, existe uma questão de arquitetura e disponibilidade que posteriormente será tratada no marco de nuvem. |
| P2 | rede sem fio falha no fundo do galpão | `rede` (100%)                       | O problema descrito é diretamente de conectividade sem fio. Os coletores perdem a conexão em determinadas áreas (tipo um galpão, no caso), especialmente no fundo do estoque, e a conferência precisa ser refeita. O sintoma está relacionado à cobertura e ao funcionamento da rede Wi-Fi dos centros.                                                                                                                                                            |
| P3 | ninguém sabe qual IP é de quê         | `processo` (60%) + `rede` (40%)     | A ausência de documentação e o fato de as faixas terem sido criadas conforme a necessidade revelam principalmente um problema de **processo e gestão da infraestrutura**. Essa falta de organização produziu também uma consequência técnica de rede: existem faixas sobrepostas entre duas unidades, impedindo que elas se comuniquem corretamente.                                                                                               |
| P4 | vendedor não sincroniza no interior   | `software` (80%) + `rede` (20%)     | Existe uma condição de rede envolvida, pois o sinal móvel no interior oscila. Entretanto, a própria especificação informa que o aplicativo **espera uma conexão estável e falha quando o sinal oscila**. Portanto, a causa predominante está no comportamento do software diante de uma rede naturalmente instável. Tratar o caso apenas como falta de banda não resolveria o problema descrito.                                                   |
| P5 | não há monitoração                    | `processo` (80%) + `software` (20%) | O problema principal é de processo: a empresa não possui uma forma organizada de detectar e acompanhar falhas e só descobre que um serviço caiu quando alguém telefona reclamando. Uma ferramenta de monitoração será necessária, por isso existe também uma parcela de software, mas a deficiência principal é não haver métricas, alertas e um procedimento definido de acompanhamento.                                                          |

A classificação foi feita pela **causa predominante**, al[em do sintoma pelo usuário. O P4 é o caso que creio que seja mais forte: embora a comunicação móvel seja instável, a especificação indica explicitamente que o aplicativo não sabe lidar adequadamente com essa condição. Por isso, classificá-lo somente como problema de rede levaria ao diagnóstico errado.

### D2 — Problema mais caro e problema mais urgente

Diria o: **P1 — queda do link da matriz e paralisação dos três centros — o problema mais caro para a Conecta Agreste**.

Os três centros de distribuição possuem:

- Caruaru: 52 colaboradores;
- Petrolina: 38 colaboradores;
- Garanhuns: 22 colaboradores.

Ou seja, uma queda que interrompa simultaneamente os três centros afeta diretamente: `52 + 38 + 22 = 112 colaboradores`

Esses 112 colaboradores representam os funcionários localizados nos centros de distribuição. A especificação não informa que todos os 240 colaboradores da empresa ficam necessariamente impossibilitados de trabalhar durante a ocorrência, portanto professor vou considerar como impacto direto somente as pessoas dos três centros cuja paralisação é explicitamente informada. Então impacto não se limita ao número de pessoas. O ERP de pedidos, estoque e faturamento está hospedado em um servidor físico na matriz e é utilizado pela matriz e pelos três centros. Quando o acesso ao ERP é perdido, a própria especificação afirma que **não há separação, não há nota fiscal e não há expedição** (evidentemente estou falando da P1, ou melhor, citando da documentação). Portanto, a falha interrompe etapas diretamente ligadas à atividade principal da distribuidora.

E parece ser um problema prático e recorrente, pois ocorreu **quatro vezes no último ano**, e a ocorrência mais longa durou *6 horas*!!!. Não é possível calcular o total exato de horas de paralisação no ano, pois a duração das outras três ocorrências não foi fornecida. O que se pode afirmar com segurança é que uma única ocorrência já custou até seis horas de interrupção. Esse valor parece mostrar que uma das restrições declaradas pelo cliente estabelece que a operação **não pode parar por mais de 1 hora em horário comercial**. Mas ainda assim a ocorrência de seis horas foi seis vezes maior do que o limite de indisponibilidade declarado pela empresa.

#### O problema mais caro é também o mais urgente?

Nesse caso (sem generalizar) reitero que **sim: o P1 é tanto o problema mais caro quanto o mais urgente**.

Os dois conceitos não significam exatamente a mesma coisa, claro. O problema **mais caro** é aquele que produz maior impacto econômico e de operação (operacional). O **mais urgente** é aquele cujo risco ou consequência exige prioridade de tratamento. No caso da Conecta Agreste, porém, os dois critérios parecem se bater no P1. Ele já aconteceu quatro vezes em um ano, já produziu uma interrupção de seis horas, paralisa simultaneamente os três centros e impede atividades essenciais como separação, emissão de nota fiscal e expedição. Além disso, a duração registrada viola diretamente o requisito do cliente de não permanecer mais de uma hora parado em horário comercial.

Poranto, sim, entre os cinco problemas apresentados, eu priorizaria o **P1**.

O **P5 — ausência de monitoração — também possui alta urgência operacional**, porque a empresa afirma que atualmente descobre uma queda somente quando alguém reclama e que o tempo até a descoberta é maior do que o próprio tempo de reparo. Entretanto, monitorar mais rapidamente uma queda não elimina a dependência que faz os três centros pararem quando o acesso ao ERP é perdido. Por esse motivo, P5 é uma prioridade importante, mas não supera o impacto direto e recorrente do P1.

### Base que utilizei

Usei somente as especificações da **Conecta Agreste** que tive disponível em `projeto/README.md`. Não foram acrescentei números de custos, duração de incidentes ou quantidade de usuários que não estejam informados no caso ou diretamente calculáveis a partir dele. Não sei se essa é a melhor prática, mas das atividades que fiz geralmente quando trato para al[em do] enunciado isso parece me penalizar, então fiquei bem restrito, mas claro, é bem mais fácil analisar.


<a id="bonus-pendente"></a>

## 🎁 Bônus — Comparação do caminho em três momentos do dia

> 📷 [Ver print das três medições](#evidencia-bonus)

Escolhi como destino `www.unit.br` e executei o `traceroute` em três momentos diferentes do mesmo dia: pela manhã, à tarde e à noite. O objetivo foi comparar se o caminho percorrido, a quantidade de saltos e os atrasos observados apresentariam alguma mudança ao longo do dia.

As três medições foram realizadas em **26 de agosto de 2026**, nos seguintes horários:

| Período | Horário | Endereço resolvido | Destino alcançado em |
|---|---:|---|---:|
| Manhã | 08:50:12 | `199.60.103.2` | 11 saltos |
| Tarde | 17:41:11 | `199.60.103.254` | 11 saltos |
| Noite | 22:30:35 | `199.60.103.254` | 11 saltos |

<a id="saida-bonus"></a>

### Medição 1 — Manhã

Comandos executados:

```bash
date
traceroute www.unit.br
```

Saída:

```text
qua 26 ago 2026 08:50:12 -03
traceroute to www.unit.br (199.60.103.2), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  3.815 ms  4.033 ms  4.020 ms
 2  100.64.0.1 (100.64.0.1)  4.038 ms  4.026 ms  4.218 ms
 3  172.16.11.2 (172.16.11.2)  6.303 ms  6.293 ms  6.417 ms
 4  172.16.201.6 (172.16.201.6)  4.354 ms  4.344 ms  4.520 ms
 5  172.16.201.1 (172.16.201.1)  6.374 ms  6.363 ms  6.353 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  10.815 ms  10.801 ms  10.788 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  40.328 ms  40.316 ms  40.301 ms
 9  * * 8.243.34.126 (8.243.34.126)  46.303 ms
10  172.68.16.93 (172.68.16.93)  45.529 ms 172.68.16.115 (172.68.16.115)  46.660 ms 172.68.16.33 (172.68.16.33)  50.391 ms
11  199.60.103.2 (199.60.103.2)  47.129 ms  47.707 ms  43.745 ms
```

### Medição 2 — Tarde

Comandos executados:

```bash
date
traceroute www.unit.br
```

Saída:

```text
qua 26 ago 2026 17:41:11 -03
traceroute to www.unit.br (199.60.103.254), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  4.269 ms  4.200 ms  4.431 ms
 2  100.64.0.1 (100.64.0.1)  8.233 ms  8.219 ms  8.408 ms
 3  172.16.11.2 (172.16.11.2)  8.429 ms  8.565 ms  8.615 ms
 4  172.16.201.6 (172.16.201.6)  4.511 ms  4.497 ms  4.485 ms
 5  172.16.201.1 (172.16.201.1)  8.687 ms  8.886 ms  8.838 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  3.484 ms  3.502 ms  3.374 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  39.047 ms  39.024 ms  39.004 ms
 9  8.243.34.126 (8.243.34.126)  56.578 ms *  52.766 ms
10  172.68.16.129 (172.68.16.129)  55.767 ms 172.68.16.115 (172.68.16.115)  63.040 ms 172.68.16.131 (172.68.16.131)  54.127 ms
11  199.60.103.254 (199.60.103.254)  53.903 ms  53.883 ms  52.319 ms
```

### Medição 3 — Noite

Comandos executados:

```bash
date
traceroute www.unit.br
```

Saída:

```text
qua 26 ago 2026 22:30:35 -03
traceroute to www.unit.br (199.60.103.254), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  4.078 ms  4.186 ms  4.173 ms
 2  100.64.0.1 (100.64.0.1)  4.135 ms  4.299 ms  5.364 ms
 3  172.16.11.2 (172.16.11.2)  5.352 ms  5.321 ms  5.308 ms
 4  172.16.201.6 (172.16.201.6)  4.425 ms  4.413 ms  4.513 ms
 5  172.16.201.1 (172.16.201.1)  5.213 ms  5.181 ms  5.957 ms
 6  * * *
 7  8.243.49.181 (8.243.49.181)  3.641 ms  3.626 ms  3.611 ms
 8  ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)  39.124 ms  39.108 ms  47.190 ms
 9  8.243.34.126 (8.243.34.126)  45.273 ms  45.258 ms  45.304 ms
10  172.68.16.107 (172.68.16.107)  45.686 ms 172.68.16.99 (172.68.16.99)  52.777 ms 172.68.16.103 (172.68.16.103)  45.659 ms
11  199.60.103.254 (199.60.103.254)  46.513 ms  46.578 ms  44.528 ms
```

### Comparação das três medições

Nas três medições o destino foi alcançado em **11 saltos**, então a quantidade total de saltos não mudou.

A parte principal do caminho também permaneceu bastante estável. Do primeiro ao oitavo salto aparecem essencialmente os mesmos equipamentos:

1. `_gateway (192.168.1.1)`;
2. `100.64.0.1`;
3. `172.16.11.2`;
4. `172.16.201.6`;
5. `172.16.201.1`;
6. `* * *`;
7. `8.243.49.181`;
8. `ae3.3601.ebr2.sap1.ciriontechnologies.net (200.189.213.22)`.

Portanto não ocorreu uma mudança completa da rota entre manhã, tarde e noite. Porém, também não diria que as três execuções foram absolutamente idênticas.

Um primeiro detalhe foi a própria resolução de `www.unit.br`. Pela manhã o hostname foi resolvido para:

`199.60.103.2`

Já à tarde e à noite foi resolvido para:

`199.60.103.254`

Ou seja, executei o mesmo nome de destino nas três medições, mas o serviço de resolução direcionou a primeira execução para um endereço e as outras duas para outro endereço.

Também ocorreram diferenças mais próximas do destino, principalmente no salto 10:

**Manhã:**

`172.68.16.93`, `172.68.16.115` e `172.68.16.33`

**Tarde:**

`172.68.16.129`, `172.68.16.115` e `172.68.16.131`

**Noite:**

`172.68.16.107`, `172.68.16.99` e `172.68.16.103`

Então a rota principal até a infraestrutura mais próxima do destino permaneceu bastante parecida, mas houve variação entre os equipamentos apresentados na parte final.

### Comparação dos atrasos

Considerando as três respostas apresentadas pelo último salto de cada execução:

| Período | RTT mínimo no destino | RTT médio aproximado | RTT máximo no destino |
|---|---:|---:|---:|
| Manhã | 43.745 ms | 46.194 ms | 47.707 ms |
| Tarde | 52.319 ms | 53.368 ms | 53.903 ms |
| Noite | 44.528 ms | 45.873 ms | 46.578 ms |

A medição da **tarde apresentou o maior atraso no destino**, com aproximadamente `53.368 ms` de média entre as três respostas do último salto.

Pela manhã a média aproximada ficou em `46.194 ms`, enquanto à noite ficou em `45.873 ms`.

Então, apesar de o número de saltos e a maior parte do caminho terem permanecido iguais, o atraso não permaneceu constante. Isso mostra que utilizar o mesmo caminho aparente não significa que cada pacote encontrará exatamente as mesmas condições. Filas, carga dos equipamentos, tráfego concorrente e outras condições da rede podem variar ao longo do dia.

### O caminho mudou?

Diria que **não houve uma mudança significativa na rota principal**, porque os primeiros oito saltos foram praticamente os mesmos e o destino continuou sendo alcançado no salto 11.

Por outro lado, houve **variações na parte final do caminho**, além da mudança do endereço IP retornado para `www.unit.br` entre a manhã e as outras duas medições.

Portanto, a resposta que considero mais precisa é que o caminho permaneceu majoritariamente estável, mas não foi absolutamente idêntico nas três execuções.

### Se o caminho mudou sem eu configurar nada, quem decide o caminho?

As pequenas diferenças observadas mostram que eu não determino manualmente todo o caminho entre minha máquina e o destino. Meu computador conhece inicialmente seu gateway e envia o tráfego para ele; a partir daí, os equipamentos e redes envolvidos no percurso tomam decisões de encaminhamento de acordo com suas tabelas de roteamento, políticas e infraestrutura disponível.

Além disso, nesse teste o próprio hostname `www.unit.br` resolveu para endereços diferentes ao longo do dia, mostrando que também existem mecanismos na infraestrutura do serviço que podem direcionar o usuário para destinos diferentes sem que eu altere o comando executado.

### O fato de grande parte do caminho não ter mudado contradiz a comutação de pacotes?

Não. A comutação de pacotes não significa que os pacotes obrigatoriamente precisam utilizar caminhos diferentes a cada execução.

Uma rede de pacotes pode manter a mesma rota durante bastante tempo enquanto aquela continuar sendo a rota selecionada pelos mecanismos de roteamento. O fato de os mesmos saltos aparecerem nas três medições significa somente que, durante os horários observados, a rota principal permaneceu estável.

Portanto, uma rota que não muda não transforma a comunicação em comutação de circuitos. Na comutação de pacotes os recursos continuam sendo compartilhados e os pacotes continuam sendo encaminhados pela infraestrutura da rede sem que exista necessariamente um circuito exclusivo reservado de ponta a ponta para aquela comunicação.

## Evidências visuais — prints do terminal

As saídas completas do terminal deixei todas aqui, em ordem e organziadas.

<table>
<tr>
<td align="center" width="33%">
<a id="evidencia-c1"></a>
<a href="./evidencias/c1-ip-addr-parte-1.png"><img src="./evidencias/c1-ip-addr-parte-1.png" width="220"></a><br>
<strong>C1 — parte 1</strong><br>
<sub>Saída de <code>ip addr ; ip route</code>, parte inicial.</sub><br>
<a href="#saida-c1">Voltar para C1</a>
</td>
<td align="center" width="33%">
<a href="./evidencias/c1-ip-addr-parte-2.png"><img src="./evidencias/c1-ip-addr-parte-2.png" width="220"></a><br>
<strong>C1 — parte 2</strong><br>
<sub>Continuação da saída e tabela de rotas.</sub><br>
<a href="#saida-c1">Voltar para C1</a>
</td>
<td align="center" width="33%">
<a id="evidencia-c2"></a>
<a href="./evidencias/c2-pings-parte-1.png"><img src="./evidencias/c2-pings-parte-1.png" width="220"></a><br>
<strong>C2 — parte 1</strong><br>
<sub>Primeira captura dos testes de <code>ping</code>.</sub><br>
<a href="#saida-c2">Voltar para C2</a>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="./evidencias/c2-pings-parte-2.png"><img src="./evidencias/c2-pings-parte-2.png" width="220"></a><br>
<strong>C2 — parte 2</strong><br>
<sub>Continuação dos testes de <code>ping</code>.</sub><br>
<a href="#saida-c2">Voltar para C2</a>
</td>
<td align="center" width="33%">
<a id="evidencia-c3"></a>
<a href="./evidencias/c3-traceroutes.png"><img src="./evidencias/c3-traceroutes.png" width="220"></a><br>
<strong>C3 — traceroutes</strong><br>
<sub>Execução dos quatro <code>traceroute</code> da atividade.</sub><br>
<a href="#saida-c3">Voltar para C3</a>
</td>
<td align="center" width="33%">
<a id="evidencia-c4"></a>
<a href="./evidencias/c4-rede-movel.png"><img src="./evidencias/c4-rede-movel.png" width="220"></a><br>
<strong>C4 — segunda rede</strong><br>
<sub><code>ip route</code> e <code>ping</code> pela rede móvel.</sub><br>
<a href="#saida-c4">Voltar para C4</a>
</td>
</tr>
<tr>
<td></td>
<td align="center" width="33%">
<a id="evidencia-bonus"></a>
<a href="./evidencias/bonus-tres-medicoes.png"><img src="./evidencias/bonus-tres-medicoes.png" width="220"></a><br>
<strong>Bônus — três medições</strong><br>
<sub><code>traceroute www.unit.br</code> pela manhã, tarde e noite.</sub><br>
<a href="#saida-bonus">Voltar para o bônus</a>
</td>
<td></td>
</tr>
</table>