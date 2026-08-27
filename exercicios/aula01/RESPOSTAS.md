**Disciplina:** Redes e Cloud Computing (`F105414`) — UNIT 2026

# Exercício — Aula 01: Evolução das Redes e Comutação

´´´
## Ethernet (1973) 

**01. O problema que resolvia:** Era muito difícil e caro conectar diversos computadores na mesma rede. Cada fabricante tinha sua própria tecnologia, dificultando bastante a conexão entre dispositivos de diferentes marcas

**02. A solução:** Através da Ethernet, criou um padrão de conectar vários computadores usando cabos, permitindo que eles trocassem informações

**03. O que isso criou:** As redes locais, que são usadas para conectar computadores dentro de casas, escolas, empresas e etc

##

## Web (1991)

***01. O problema que resolvia:** A internet já existia, mas ainda assim não era algo tão simples de usar e encontrarem informações, era necessário conhecer comandos e ferramentas técnicas

**02. A solução:** Criação da Web, com páginas, links e navegadores para facilitar o acesso as informações

**03. O que isso criou:** Uma interface simples, como usamos a internet atualmente, tornando mais acessível, popular e transformando amaneira que usufruimos dela

##

## Banda larga e mobilidade (2000s)

**01. O problema que resolvia:** A internet era lenta e limitavam o uso de serviços, como mídia e qulquer ação em tempo real. A internet era pouco acessível e dependia de uma conexão fixa

**02. A solução:** Surgimento e expansão da banda larga (DSL,cabo,fibra óptica) e tecnologias móveis (3G/4G) permitindo conexões mais rápidas e acesso de qualquer lugar

**03. O que isso criou:** Internet mais rápida e acesso a internet pelo celular, permitindo redes sociais, vídeos, chamadas e etc.

##

## NAT (1994)

**01. O problema que resolvia:** O número de endereços IPv4 disponíveis eram limitados, não havia IP público suficiente para alcançar todos os dispositivos

**02. A solução:**  Assim, o NAT permitiu que vários dispositivos de uma unica rede usassem apenas um endereço IP público para utilizar a internet

**03. O que isso criou:** Uma forma de conectar diversos dispositivos a internet sem precisar de um IP público para cada um

##

## IPv6 (1998)

**01. O problema que resolvia:** Tinham poucos edereços IPv4 devido ao crescimento de dispositivos conectados a internet

**02. A solução:** Criação do IPv6, que tem uma quantidade muito maior de endereços disponíveis

**03. O que isso criou:** Espaço para conectar bilhões de dispositivos e assim, ajudando o aumento do crescimento da internet

##

## Nuvem comercial (2006)

**01. O problema que resolvia:** Empresas precisavam comprar e manter seus servidores e equipamentos, o que era caro e muito trabalhoso

**02. A solução:** Serviços de computação em nuvem passaram a oferecer servidores, armazenamento e outros recursos pela internet

**03. O que isso criou:** Uma forma mais fácil, rápida e flexível de usar recursos de tecnologia sem precisar ter toda a infraestrutura

##

PARTE B:

## B1

**Modelo escolhido:** Modelo de circuito, pois é um modelo mais seguro para o cenário.

**O que o cenário exige:** Exige muita eficiência, pois qualquer acontecimento no meio do caminho pode colocar o paciente em risco

**Por que o outro modelo é pior aqui:** A comutação de pacotes, ela pode causar atrasos e diversos tempos de chegada de informaçoes, e para uma cirurgia pode ser bastante perigoso

**O que se perde com a escolha:** Como há uma reserva de circuito, o circuito fica reservado apenas para aquele cenário mesmo quando não há dados sendo transmitido e isso faz com que a conexão seja mais cara

##

## B2

**Modelo escolhido:** Modelo por pacotes, pois o backup vai ter o tempo de 6h para ser concluido, podendo assim ser enviado conforme a rede disponivel

**O que o cenário exige:** Exige resiliencia, pois caso o pacote tiver problema no meio do caminho, ele pode ser reenviado

**Por que o outro modelo é pior aqui:** O modelo de circuito reservaria uma conexão exclusiva durante o backup, onde não seria necessário, só aumentaria o custo

**O que se perde com a escolha:** A instabilidade de envios, mas não seria um problema pois o backup teria 6h para ser realizado

##

## B3

**Modelo escolhido:** Modelo por pacotes, pois é a melhor opção para situação onde várias pessoas precisam usar a mesma rede e cada um vai enviando uma parte de informações

**O que o cenário exige:** Custo, pois não é necerrário ter uma rede exclusiva para cada vendedor e não precisa de uma conexão fixa

**Por que o outro modelo é pior aqui:** Seria pior pois precisaria de uma conexão exlusiva para cada vendedor e isso causaria desperdicio da rede, já que eles não usam a rede a todo momento

**O que se perde com a escolha:** Agilidade, por ser 40 pessoas utilizando a conexão, a mesma pode variar durante o percurso

##

## B4

**Modelo escolhido:** Modelo por pacotes, pois é o modelo que consegue fazer as 30 chamadas usando a mesma rede

**O que o cenário exige:** Eficiência, pois precisa ser realizada 30 chamadas simultânemente e a voz precisa chegar o mais rápido do outro lado

**Por que o outro modelo é pior aqui:** Pois gastaria muitos recursos nas redes reservando uma conexão para cada chamada

**O que se perde com a escolha:** Uma qualidade maior pois pode comprometer a chamada ocorrendo falhas no áudio

##

PARTE D:

## P1 

**Problema:** Link da matriz cai e os centros param

**Natureza:** Rede 

**Por quê:** Porque o problema está na conexão entre a matriz e os centros, logo, assim que o link cai a cominicação para

##

## P2

**Problema:** Rede sem fio falha no fundo do galpão

**Natureza:** Rede

**Por quê:** O problema está relacionado a velocidade do wifi, no fundo do galpão não tem sinal resultando em falhas de conexão

##

## P3

**Problema:** Ninguém sabe qual IP é de quê

**Natureza:** Rede + Processo

**Por quê:** O problema está relacionado à os endereçõs IP da rede e também existe uma falta de organização para poder identificar o IP

##

## P4

**Problema:** Vendedor não sincroniza no interior

**Natureza:** Rede

**Por quê:** O problema pode está reçacionado a conexão de internet que pode ser fraca ou está instável

##

## P5

**Problema:** Não há monitoração

**Natureza:** Processo

**Por quê:** Ocorre pois não existe monitoramento dos processos da rede, para conseguir ver as falhas

