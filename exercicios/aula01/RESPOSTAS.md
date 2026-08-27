


# Exercício Aula 01:
# Uso de IA :

Foi utilizado IA dentro da construção dessa atividade. Os principais usos foram de auxiliar nas pesquisas, ajudar na identação do documento `RESPOSTAS.md`, tirar dúvidas e ajudar no entendimento dos assuntos trabalhados. As IAs utilizadas foram: `ChatGPT` e `Gemini/NotebookLM`.
## Parte A

### Comutação de pacotes (1960s):

**O problema que resolvia:** Os sistemas de telecomunicação dependiam da comutanção de circuitos (como na telefonia tradicional), onde um canal é dedicado e precisava ser mantido aberto do início ao fim da comunicação. Isso gerava um enorme desperdício de banda para os dados de computador e criava redes vulneráveis, afinal se um ponto central caísse toda chamada era interrompida.


**A solução:** Dividir os dados em pequenos blocos independentes (pacotes) contendo endereço de origem e destino. Cada pacote podia viajar por caminhos diferentes pela rede e ser remontado no destino.

**O que isso criou:** Atrasos variáveis, perda de pacotes no caminho, necessidade de reordenação na entrega e risco de congestionamento nas filas dos roteadores. 

### TCP/IP (1974):
**O problema que resolvia: **O surgimento de redes diferentes (ARPANET via cabo, PRNET via rádio, SATNET via satélite) criou a necessidade de cnexão entre elas, mas cada uma usava formatos de pacotes e regras de transmissão incopatíveis entre si. 

**A solução:** O conceito de internetworking proposto por Vint Cerft e Bob Kahn em um protocolo unificado capaz de envelopar os pacotes e roteá-los de forma transparente entre redes distintas. 

**O que isso criou:** O design inicial tratava fluxo e roteamento no mesmo bloco, ao dividirem posteriormente o protcolo em TCP (orientado a conexão) e IP (sem conexão), surgiu o desafio do roteamento sem garantia de segurança nativa ou atenticação na camada de rede. 

### DNS (1983):

**O problema que resolvia:** O mapeamento de endereços de rede para nomes legíveis era feito por um único arquivo de texto centralizado `HOSTS.TXT` mantido pelo SRI-NIC. Conforme a rede crescia, o arquivo ficou pesado demais para ser baixado por todas as máquinas e gerava constantes conflitos de nomes.

**A solução:** Criação de um sistema de banco de dados distribuído e hierárquico, permitindo a delegação de domínios (ex: `.com`, `.edu`) e resolução dinâmica de nomes para IP através de servidores DNS. 

**O que isso criou:** Vulnerabilidades críticas de segurança por falta de autenticação original, além de problemas de latência e dependência de resolução em cascata. 

### WEB (1991):
**O problema que resolvia:** A internet já permitia a troca de arquivos e e-mails, mas a navegação era extremamente fragmentada e técnica. Para acessar informações, era preciso usar comandos complexos em ferramentas isoladas, sem um sistema unificado para visualizar documentos formatados ou conectar páginas diretamente. 

**A solução:** Tim Berners-Lee criou a World Wide Web combinando HTML, HTTP e URLS, permitindo a navegação por links clicáveis através de um navegador. 

**O que isso criou:** Riscos massivos de segurança cibernética, rápida proliferação de desinformação, problemas de privacidade de dados e a centralização do tráfego em grades plataformas comerciais. 

### IPV6 (1998): 

**O problema que resolvia:** O protocolo IPv4 utiliza endereços de 32 bits, o que limita o número total de dispositivos conectados a aproximadamente 4,3 bilhões. Com a expansão global da internet e o surgimento dos dispositivos móveis, o estoque de endereços IP começou a se esgotar rapidamente. 

**A solução:** Criação de um novo protocolo de rede com endereçamento de 128 bits, expandindo a capacidade para cerca de 3,4 x $10^{38}$ endereços, além de simplificar o cabeçalho dos pacotes e eliminar a necessidade obrigatória de NAT. 

**O que isso criou:** Falta de compatibilidade direta com o IPv4, o que gerou uma adoção extremamente lenta por parte de provedores e empresas ao longo de décadas. 

### Nuvem comercial (2006): 

**O problema que resolvia:** Empresas e desenvolvedores precisavam comprar, configurar e manter servidores físicos caros em datacenters próprios para rodar aplicações. O processo era lento, exigia alto investimento inicial e dificultava lidar com picos repentinos de acesso. 

**A solução:** Lançamento comercial da Amazon Web Services (AWS), oferecendo infraestrutura de computação e aarmazenamento sob demanda, escalável e com pagamento por uso. 

**O que isso criou:** Dependência excessiva de poucos fornecedores gigantes, complexidade no controle e previsibilidade de custos recorrentes, e novos desafios de conformidade e soberania de dados. 

## Parte B: 

### B1: 

**Modelo escolhido:** Comutação de circuitos.  
**O que o cenário exige:** Previsibilidade e eficiência.  
**Por que o outro modelo é pior aqui:** Por conta dos atrasos váriaves, perda de pacotes e complexidade no destino.  
 **O que se perde com a escolha:** Perda de conexão por completo em caso de falha.

### B2: 

**Modelo escolhido:** Comutação de pacotes.  
**O que o cenário exige:** Previsibilidade, eficiência, resiliência.  
**Por que o outro modelo é pior aqui:** Por ser um backup de grande escala o outro modelo poderia demorar muito mais tempo, além de por possuir somente um rota poderia ocasionar em problemas caso essa rota caísse.  
 **O que se perde com a escolha:** Com a complexidade de operação no destino é necessário mais poder de processamento, logo mais custos.

### B3: 

**Modelo escolhido:** Comutação de pacotes.  
**O que o cenário exige:** Eficiência, resiliência e custo.  
**Por que o outro modelo é pior aqui:** A rede ficaria ocupado por muito tempo, mas com pouca utilização.  
 **O que se perde com a escolha:** Previsibilidade dos dados, como será necessário uma sincronização o ideal seria que todos os dados chegassem sem perda de dados.

### B4: 

**Modelo escolhido:** Comutação de pacotes.  
**O que o cenário exige:** Previsibilidade, eficiência e custo.  
**Por que o outro modelo é pior aqui:** A rede ficaria ocupada por muito tempo, porém sem muito utilização, além de que no pico seriam necessárias várias conexões dos 30 computadores.   
 **O que se perde com a escolha:** Alguns atrasados nas conexões e perda de dados o que dificulta a comunição.

## Parte C:

### C1:


#### ipconfig /all

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> ipconfig /all

Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : CarlosMonte
   Sufixo DNS primário . . . . . . . . . . . . :
   Tipo de nó. . . . . . . . . . . . . . . . . : híbrido
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não

Adaptador Ethernet Ethernet 2:

   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller #2
   Endereço Físico . . . . . . . . . . . . . . : 9C-6B-00-B9-47-7F
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 . . . . . . . . . . : 2804:d49:4d54:de00:4e60:a5b8:ab4a:4387(Preferencial)
   Endereço IPv6 de link local . . . . . . . . : fe80::29e:46b3:75d5:552c%4(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.1.7(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Concessão Obtida. . . . . . . . . . . . . . : quarta-feira, 26 de agosto de 2026 14:25:03
   Concessão Expira. . . . . . . . . . . . . . : quarta-feira, 26 de agosto de 2026 18:55:04
   Gateway Padrão. . . . . . . . . . . . . . . : fe80::1%4
                                                 192.168.1.254
   Servidor DHCP . . . . . . . . . . . . . . . : 192.168.1.254
   IAID de DHCPv6. . . . . . . . . . . . . . . : 278686464
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-2F-1B-79-8C-00-E0-4C-1D-B5-CB
   Servidores DNS. . . . . . . . . . . . . . . : fe80::1%4
                                                 192.168.1.254
                                                 2804:d47:5200::6
                                                 2804:d45:400::4
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador Ethernet vEthernet (WSL (Hyper-V firewall)):

   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter
   Endereço Físico . . . . . . . . . . . . . . : 00-15-5D-11-83-48
   DHCP Habilitado . . . . . . . . . . . . . . : Não
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::eadc:ed14:fb45:cad3%28(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 172.26.224.1(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.240.0
   Gateway Padrão. . . . . . . . . . . . . . . :
   IAID de DHCPv6. . . . . . . . . . . . . . . : 469767517
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-2F-1B-79-8C-00-E0-4C-1D-B5-CB
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado
```

#### route print

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> route print

===========================================================================
Lista de interfaces
  4...9c 6b 00 b9 47 7f ......Realtek PCIe GbE Family Controller #2
  1...........................Software Loopback Interface 1
 28...00 15 5d 11 83 48 ......Hyper-V Virtual Ethernet Adapter
===========================================================================

Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0    192.168.1.254      192.168.1.7     35
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
        127.0.0.1  255.255.255.255      No vínculo         127.0.0.1    331
  127.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
     172.26.224.0    255.255.240.0      No vínculo      172.26.224.1   5256
     172.26.224.1  255.255.255.255      No vínculo      172.26.224.1   5256
   172.26.239.255  255.255.255.255      No vínculo      172.26.224.1   5256
      192.168.1.0    255.255.255.0      No vínculo       192.168.1.7    291
      192.168.1.7  255.255.255.255      No vínculo       192.168.1.7    291
    192.168.1.255  255.255.255.255      No vínculo       192.168.1.7    291
        224.0.0.0        240.0.0.0      No vínculo         127.0.0.1    331
        224.0.0.0        240.0.0.0      No vínculo       192.168.1.7    291
        224.0.0.0        240.0.0.0      No vínculo      172.26.224.1   5256
  255.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
  255.255.255.255  255.255.255.255      No vínculo       192.168.1.7    291
  255.255.255.255  255.255.255.255      No vínculo      172.26.224.1   5256
===========================================================================
Rotas persistentes:
  Nenhuma

Tabela de rotas IPv6
===========================================================================
Rotas ativas:
 Se destino de rede de métrica      Gateway
  4    291 ::/0                     fe80::1
  1    331 ::1/128                  No vínculo
  4     51 2804:d49:4d54:de00::/56  fe80::1
  4    291 2804:d49:4d54:de00::/64  No vínculo
  4    291 2804:d49:4d54:de00:4e60:a5b8:ab4a:4387/128
                                    No vínculo
  4    291 fe80::/64                No vínculo
 28   5256 fe80::/64                No vínculo
  4    291 fe80::29e:46b3:75d5:552c/128
                                    No vínculo
 28   5256 fe80::eadc:ed14:fb45:cad3/128
                                    No vínculo
  1    331 ff00::/8                 No vínculo
  4    291 ff00::/8                 No vínculo
 28   5256 ff00::/8                 No vínculo
===========================================================================
Rotas persistentes:
  Nenhuma
```

**Endereço:** 192.168.1.7  
**Máscara:** 255.255.255.0  
**Gateway:** IPv6: fe80::1%4 IPv4: 192.168.1.254  
**Endereço privado:** Sim, o meu endereço é privado. É possível saber se é privado ou não pelo endereço IPv4 se ele pertecer a faixa de `192.168.0.0` até `192.168.255.255` ele é privado. Como o meu endereço esta dentro dessa faixa logo é privado.

### C2:



| Destino | Mínimo    | Médio | Máximo | Perda | Variação (máx-mín) |  
|-------| -----------| -------------| -------| -------| -----------|  
| 1.1.1.1| 35ms| 36ms| 40ms| 0| 5ms|  
| www.unit.br| 35ms| 42ms| 53ms| 0| 8ms|  
| www.mit.edu| 49ms| 50ms| 51ms| 0 | 2ms|    






**Qual destino tem a maior variação? Por que a variação existe se o caminho é o mesmo?**  
O destino que possui a maior variação é o 1.1.1.1. Acredito que essa variação exista mesmo quando o caminho é mesmo por conta do trafégo de dados, quando uma rota está mais ocupada ou não está disponível é necessário fazer viagens por outros caminhos o que ocasiona essa variação.

### `ping -n 20 1.1.1.1`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> ping -n 20 1.1.1.1

Disparando 1.1.1.1 com 32 bytes de dados:
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=35ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=37ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=37ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=35ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=38ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=37ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=35ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56
Resposta de 1.1.1.1: bytes=32 tempo=36ms TTL=56

Estatísticas do Ping para 1.1.1.1:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 35ms, Máximo = 40ms, Média = 36ms
```

### `ping -n 20 www.unit.br`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> ping -n 20 www.unit.br

Disparando group24.sites.hscoscdn20.net [2606:2c40::c73c:6702] com 32 bytes de dados:
Resposta de 2606:2c40::c73c:6702: tempo=51ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=51ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=52ms
Resposta de 2606:2c40::c73c:6702: tempo=52ms
Resposta de 2606:2c40::c73c:6702: tempo=35ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=39ms
Resposta de 2606:2c40::c73c:6702: tempo=51ms
Resposta de 2606:2c40::c73c:6702: tempo=53ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=50ms
Resposta de 2606:2c40::c73c:6702: tempo=51ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms
Resposta de 2606:2c40::c73c:6702: tempo=36ms

Estatísticas do Ping para 2606:2c40::c73c:6702:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 35ms, Máximo = 53ms, Média = 42ms
```

### `ping -n 20 www.mit.edu`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> ping -n 20 www.mit.edu

Disparando e9566.dscb.akamaiedge.net [2600:1419:4600:185::255e] com 32 bytes de dados:
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=49ms
Resposta de 2600:1419:4600:185::255e: tempo=51ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms
Resposta de 2600:1419:4600:185::255e: tempo=50ms

Estatísticas do Ping para 2600:1419:4600:185::255e:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de perda),

Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 49ms, Máximo = 51ms, Média = 50ms
```
### C3

#### `tracert www.unit.br`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> tracert www.unit.br

Rastreando a rota para group24.sites.hscoscdn20.net [2606:2c40::c73c:6702]
com no máximo 30 saltos:

  1     1 ms     1 ms     2 ms  2804:d49:4d54:de00::1
  2     2 ms     2 ms     2 ms  2804:d40:5:2000::4
  3     *        *        *     Esgotado o tempo limite do pedido.
  4    36 ms    39 ms    36 ms  2804:d40:80:801d::2
  5    43 ms    39 ms    38 ms  2400:cb00:216:3::
  6    36 ms    36 ms    51 ms  2606:2c40::c73c:6702

Rastreamento concluído.
```

#### `tracert 1.1.1.1`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> tracert 1.1.1.1

Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1     1 ms     1 ms    <1 ms  www.webgui.Nokiawifi.com [192.168.1.254]
  2     2 ms     2 ms     2 ms  152-239-82-1.ftto.vtal.net.br [152.239.82.1]
  3     3 ms     3 ms     2 ms  100.122.112.177
  4     3 ms     2 ms     2 ms  100.122.18.249
  5    35 ms    37 ms    35 ms  100.122.23.145
  6    50 ms    50 ms    50 ms  100.122.18.110
  7    36 ms    36 ms    36 ms  200-97-53-59.ieoi.telemar.net.br [200.97.53.59]
  8    37 ms    37 ms    38 ms  172.69.3.11
  9    35 ms    36 ms    36 ms  one.one.one.one [1.1.1.1]

Rastreamento concluído.
```

#### `tracert www.mit.edu`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> tracert www.mit.edu

Rastreando a rota para e9566.dscb.akamaiedge.net [2600:1419:4600:185::255e]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  2804:d49:4d54:de00::1
  2     2 ms     2 ms     3 ms  2804:d40:5:2000::4
  3     *        *        *     Esgotado o tempo limite do pedido.
  4    46 ms    47 ms    64 ms  2804:d40:80:8023::2
  5    50 ms    51 ms    50 ms  vlan101.r02.spine.rio01.sdn.netarch.akamai.com [2600:1419:4a00:203::1]
  6    35 ms    35 ms    35 ms  vlan102.r06.tor.rio01.sdn.netarch.akamai.com [2600:1419:4a00:506::1]
  7    50 ms    50 ms    50 ms  g2600-1419-4600-0185-0000-0000-0000-255e.deploy.static.akamaitechnologies.com [2600:1419:4600:185::255e]

Rastreamento concluído.
```

#### `tracert www.accenture.com`

```text
PS C:\Users\Carlos Monte\Desktop\Faculdade\3 periodo\Redes\redes-cloud-unit-2026-exercicios\exercicios\aula01> tracert www.accenture.com

Rastreando a rota para d13iavm24b37u0.cloudfront.net [2600:9000:213b:5a00:d:5159:5a00:93a1]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  2804:d49:4d54:de00::1
  2    10 ms     7 ms     2 ms  2804:d40:5:2000::4
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     *        *        *     Esgotado o tempo limite do pedido.
  5     *        *        *     Esgotado o tempo limite do pedido.
  6     *        *        *     Esgotado o tempo limite do pedido.
  7     *        *        *     Esgotado o tempo limite do pedido.
  8    65 ms    65 ms    65 ms  2600:9000:213b:5a00:d:5159:5a00:93a1

Rastreamento concluído.
```

---

### 1 - 
* **[www.unit.br](http://www.unit.br):** 6 saltos
* **1.1.1.1:** 9 saltos
* **[www.mit.edu](http://www.mit.edu):** 7 saltos
* **[www.accenture.com](http://www.accenture.com):** 8 saltos

#### 2 - 
Os testes para `www.unit.br`, `www.mit.edu` e `www.accenture.com` foram realizados utilizando **IPv6** e possuem os dois primeiros saltos em comum:

```text
1  2804:d49:4d54:de00::1
2  2804:d40:5:2000::4
```

Já o teste para `1.1.1.1` utilizou **IPv4**, começando por:

```text
1  www.webgui.Nokiawifi.com [192.168.1.254]
2  152-239-82-1.ftto.vtal.net.br [152.239.82.1]
```

Por isso, não é possível afirmar que os quatro possuem saltos com o mesmo endereço no início, pois um dos rastreamentos utiliza IPv4 enquanto os outros utilizam IPv6.

Entre os três caminhos IPv6, existem **2 saltos iniciais em comum**.


---

#### 3 - 

Um dos aumentos mais claros pode ser observado no caminho para `1.1.1.1`:

```text
4     3 ms     2 ms     2 ms  100.122.18.249
5    35 ms    37 ms    35 ms  100.122.23.145
```

O atraso passa de aproximadamente **2–3 ms para 35–37 ms entre os saltos 4 e 5**.

Nos caminhos IPv6 também é possível observar um aumento semelhante. No caminho para o MIT, por exemplo:

```text
2     2 ms     2 ms     3 ms  2804:d40:5:2000::4
3     *        *        *     Esgotado o tempo limite do pedido.
4    46 ms    47 ms    64 ms  2804:d40:80:8023::2
```


---

#### 4 - 

Sim.

No caminho para a UNIT:

```text
3     *        *        *     Esgotado o tempo limite do pedido.
```

No caminho para o MIT:

```text
3     *        *        *     Esgotado o tempo limite do pedido.
```

No caminho para a Accenture aparecem vários saltos sem resposta:

```text
3     *        *        *     Esgotado o tempo limite do pedido.
4     *        *        *     Esgotado o tempo limite do pedido.
5     *        *        *     Esgotado o tempo limite do pedido.
6     *        *        *     Esgotado o tempo limite do pedido.
7     *        *        *     Esgotado o tempo limite do pedido.
```

Os `* * *` significam que o `tracert` **não recebeu uma resposta daquele salto dentro do tempo esperado**.

#### 5 - 

Sim.

No caminho para `1.1.1.1`, aparece um equipamento relacionado à **V.tal**:

```text
2     2 ms     2 ms     2 ms  152-239-82-1.ftto.vtal.net.br [152.239.82.1]
```

Também aparece um equipamento com domínio relacionado à **Telemar**:

```text
7    36 ms    36 ms    36 ms  200-97-53-59.ieoi.telemar.net.br [200.97.53.59]
```

No caminho para o MIT também aparecem nomes bastante descritivos:

```text
5    50 ms    51 ms    50 ms  vlan101.r02.spine.rio01.sdn.netarch.akamai.com [2600:1419:4a00:203::1]
```

e:

```text
6    35 ms    35 ms    35 ms  vlan102.r06.tor.rio01.sdn.netarch.akamai.com [2600:1419:4a00:506::1]
```


---

#### 6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?
Parece que o caminho até o MIT passou pelo Rio Janeiro, sim.s


O caminho lógico percorrido pelos pacotes não precisa ser o caminho geograficamente mais curto.

### C4
Só possuo no momento computador com rede cabeada sem acesso ao wifi para realizar o teste.
#P Parte D
##
### D1

#
| # | Problema | Natureza | Por quê                                        |
|---|---|---|---|
| P1 | Link da matriz cai e os centros param | Rede e processo| É uma questão de rede pois se os centros distante tivesse também a opção de operação desentralizada da matriz poderiam operar mesmo com problemas.|
| P2 | Rede sem fio falha no fundo do galpão | Rede | É um problema de distribuição de rede e posicionamento dos roteadores no galpão da empresa. Com um melhor estudo e entendimento das necessidade seria descoberto os melhores locais para melhor funcionamento da rede sem fio. |
| P3 | Ninguém sabe qual IP é de quê | Rede e processo| A falta de documentação dentro da empresa revela um problema de processo e a sobreposição de IPs nos revela um problema de rede, uma rede mal configurada e mal documentada acaba gerando problemas desse tipo.   |
| P4 | Vendedor não sincroniza no interior |Software | Já se é esperado que no interior em alguns locais a rede não funcione com tanta disponibilidade, por conta disso o software que é utilizado deveria ser pensado para solucionar essa questão através de alguma solução de envio de pacotes mesmo com o sinal mais fraco e não aguardar a estabilidade da rede para sincronização. |
| P5 | Não há monitoração | Processo, software | A falta de acompanhamento da rede da empresa é um erro grave de processo, se não há acompanhamento não é possível registrar problemas, sem a identificação do problema anteriormente só será revelado problemas quando estes atigirem a produção causando prejuízos. Um software que acompanha a saúde da rede é necessário para verificação diária, semanal e mensal. |

O problema mais caro seria o P1 afinal sem a matriz todos os centros param e ficam totalmente sem operação, sem operação não é possível gerar renda nem seguir com pedidos, notas ficais e etc... Esse problema afeta diretamente os 240 funcionários da empresa, além dos incontáveis clientes.  
Não, apesar do problema P1 ser mais caro ele acontece de forma esporádica, já os problemas P3 e P4 acontece diariamente nos turnos de diversos funcionários e esses problemas levam a retrabalho e problemas tanto no momento na venda quanto no pós-venda. Os problemas P3 e P4 facilitariam a vida de diversos funcionários podendo assim melhorar a produtividade da empresa.