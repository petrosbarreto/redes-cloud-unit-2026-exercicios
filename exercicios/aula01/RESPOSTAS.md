## Parte A — Linha do tempo comentada (25 pontos)

---


### COMUTAÇÂO DE PACOTES (1960s)
O problema que resolvia: As redes de telecomunicação da época utilizavam comutação de circuitos, alocando um canal dedicado e contínuo por chamada. Isso era extremamente ineficiente e desperdiçador para o tráfego de computadores, que enviava dados em rajadas intermitentes, além de ser altamente vulnerável a falhas físicas.
A solução: Fragmentar a mensagem em blocos menores chamados "pacotes", contendo endereços de origem e destino, permitindo que diferentes pacotes compartilhem os mesmos canais físicos e sigam rotas dinâmicas independentes.
O que isso criou: O problema do atraso variável, da desordem na entrega e da perda de pacotes causada por congestionamentos nos roteadores intermediários.

### TCP/IP proposto (1974)
O problema que resolvia: O isolamento tecnológico entre diferentes redes de computadores que utilizavam protocolos proprietários e incompatíveis, impossibilitando a comunicação universal entre sistemas distintos.
A solução: Uma arquitetura em camadas universal baseada no IP e no TCP.
O que isso criou: A necessidade de padronização global e rigorosa de hardware e software, gerando inicialmente uma curva de adoção complexa e burocrática para as antigas infraestruturas de telecomunicações.

### DNS (1983)
O problema que resolvia: A correspondência entre nomes de hosts e endereços IP era feita por um arquivo único, o HOSTS.TXT, distribuído manualmente por cópias. Com o crescimento acelerado da rede, o arquivo tornou-se gigantesco, inviável de ser atualizado e propenso a falhas de sincronização.
A solução: Uma arquitetura de nomes hierárquica e delegada — cada domínio responde pelo que está abaixo dele, eliminando a necessidade de qualquer máquina conhecer a lista inteira da internet.
O que isso criou: Uma dependência crítica de um serviço central de resolução. Quando o DNS falha, a infraestrutura física de rede continua funcionando, mas nada opera para o usuário final, pois os nomes deixam de ser convertidos em endereços IP.

### CIDR (1993)
O problema que resolvia: O esgotamento rápido do espaço de endereçamento IPv4 provocado pela rigidez das classes tradicionais, que desperdiçava milhares de IPs em empresas médias e inflando excessivamente as tabelas de roteamento globais.
A solução: O endereçamento sem classes, que introduziu as máscaras de sub-rede flexíveis, permitindo alocar blocos de IPs sob medida para cada organização e sumarizar rotas.
O que isso criou: Tabelas de roteamento globais cada vez mais complexas e a necessidade de algoritmos de roteamento e processamento de borda mais potentes para evitar que os roteadores centrais da espinha dorsal da internet ficassem sem memória.

### NUVEM COMERCIAL (2006)
O problema que resolvia: O custo altíssimo, a burocracia e a lentidão extrema para empresas e desenvolvedores comprarem, instalarem e manterem servidores físicos e data centers próprios para rodar aplicações.
A solução: A infraestrutura como serviço sob demanda, permitindo provisionar servidores virtuais, armazenamento e redes em minutos através de APIs, pagando estritamente pelo tempo de uso.
O que isso criou: Uma forte dependência de grandes provedores centralizados e o desperdício invisível de recursos por parte de sistemas mal dimensionados rodando desnecessariamente 24/7.

#### CONTEINER E ORQUESTRAÇÂO (2010s)
O problema que resolvia: O clássico gargalo do "na minha máquina funciona", onde as aplicações rodavam perfeitamente no ambiente de desenvolvimento do programador, mas falhavam ao ser migradas para o servidor de produção devido a diferenças de dependências do sistema operacional.
A solução: A virtualização leve baseada no kernel combinada com ferramentas de orquestração automatizada, empacotando a aplicação e todas as suas dependências em um formato isolado e altamente portátil.
O que isso criou: Uma complexidade operacional massiva, exigindo equipes altamente especializadas para gerenciar clusters, redes virtuais avançadas e políticas rígidas de segurança.




## Parte B — Circuitos × pacotes (25 pontos)

---

### B1 — Cirurgia assistida à distância
Modelo escolhido: Comutação de Circuitos.

O que o cenário exige: Previsibilidade absoluta de banda, largura de banda constante e latência ultrabaixa e estável em tempo real, já que o instrumento responde imediatamente ao movimento do cirurgião.

Por que o outro modelo é pior aqui: A comutação de pacotes pura sofre com o jitter e com possíveis perdas de pacotes em momentos de congestionamento na rede, o que poderia causar um atraso fatal no movimento do bisturi remoto.

O que se perde com la escolha: Perde-se a eficiência no uso do canal físico. Como o circuito precisa ficar permanentemente aberto e dedicado durante o procedimento, a largura de banda fica reservada e é desperdiçada nos micro-instantes em que o cirurgião não está movimentando o instrumento.

---

### B2 — Backup noturno de 400 GB entre matriz e centro de distribuição
Modelo escolhido: Comutação de Circuitos.

O que o cenário exige: Alta capacidade de vazão contínua, garantia de banda de ponta a ponta e previsibilidade para que o grande volume de dados seja transferido integralmente dentro da janela de horário restrita.

Por que o outro modelo é pior aqui: A comutação de pacotes compartilhada com o tráfego normal da internet está sujeita a flutuações de tráfego de terceiros, o que poderia fazer a taxa de transferência cair e estourar a janela de 6 horas estipulada para o backup.

O que se perde com a escolha: O custo financeiro elevado de manter ou alugar um link de alta capacidade dedicado que fica ocioso ou subutilizado durante as outras 18 horas do dia.

---

### B3 — 40 vendedores sincronizando poucos kilobytes ao longo do dia
Modelo escolhido: Comutação de Pacotes.

O que o cenário exige: Extrema eficiência no uso dos recursos para lidar com tráfego intermitente em rajadas curtas (bursty), onde cada vendedor transmite dados esporadicamente ao longo do dia.

Por que o outro modelo é pior aqui: A comutação de circuitos seria totalmente inviável e caríssima, pois exigiria manter 40 canais dedicados abertos o dia todo para 40 usuários que passam 95% do tempo sem enviar nada.

O que se perde com a escolha: Perde-se a garantia de exclusividade de banda. Se a rede pública/compartilhada sofrer congestionamento geral, a sincronização dos vendedores pode apresentar lentidão momentânea.

---

### B4 — Telefonia VoIP entre quatro unidades com 30 chamadas simultâneas
Modelo escolhido: Comutação de Pacotes.

O que o cenário exige: Alta eficiência de compartilhamento de link e flexibilidade para multiplexar dezenas de fluxos de áudio simultâneos na mesma infraestrutura de dados da empresa.

Por que o outro modelo é pior aqui: Exigir circuitos telefônicos tradicionais independentes para cada chamada encareceria desnecessariamente a operação e duplicaria a infraestrutura, já que a empresa hoje unifica dados e voz na mesma rede IP.

O que se perde com a escolha: Perde-se a imunidade a flutuações de rede. Se houver pico de uso de dados na empresa, pacotes de voz podem sofrer atraso ou perda, gerando chuviscos ou falhas no áudio se não houver um bom gerenciamento de QoS.

---

## Parte C — Laboratório: o caminho real (30 pontos)

---

**C1 (6 pts) — Onde você está.**


Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : SULLBIS05ACD08N
   Sufixo DNS primário . . . . . . . . . . . . : acd.grupotiradentes.com
   Tipo de nó . . . . . . . . . . . . . . . .  : ponto a ponto
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não
   Lista de pesquisa de sufixo DNS . . . . . . : acd.grupotiradentes.com

Adaptador Ethernet Ethernet:

   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : VirtualBox Host-Only Ethernet Adapter
   Endereço Físico . . . . . . . . . . . . . . : 0A-00-27-00-00-0F
   DHCP Habilitado . . . . . . . . . . . . . . : Não
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::de94:1c8c:5e50:2e73%15(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.56.1(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Gateway Padrão. . . . . . . . . . . . . . . :
   IAID de DHCPv6. . . . . . . . . . . . . . . : 571080743
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-30-1E-66-01-74-86-E2-F7-59-19
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador Ethernet Ethernet 2:

   Sufixo DNS específico de conexão. . . . . . : acd.grupotiradentes.com
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . . . . . . . . . . : 74-86-E2-F7-59-19
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::e01b:93f8:ef6a:5a32%12(Preferencial)
   Endereço IPv4. . . . . . . .  . . . . . . . : 10.63.6.36(Preferencial)
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.254.0
   Concessão Obtida. . . . . . . . . . . . . . : quinta-feira, 27 de agosto de 2026 08:38:23
   Concessão Expira. . . . . . . . . . . . . . : sexta-feira, 28 de agosto de 2026 00:38:34
   Gateway Padrão. . . . . . . . . . . . . . . : 10.63.7.254
   Servidor DHCP . . . . . . . . . . . . . . . : 10.255.221.22
   IAID de DHCPv6. . . . . . . . . . . . . . . : 259294946
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-30-1E-66-01-74-86-E2-F7-59-19
   Servidores DNS. . . . . . . . . . . . . . . : 172.24.45.6
                                                 172.24.46.6
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador de Rede sem Fio Wi-Fi:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . : acd.grupotiradentes.com
   Descrição . . . . . . . . . . . . . . . . . : Intel(R) Wi-Fi 6E AX210 160MHz
   Endereço Físico . . . . . . . . . . . . . . : A4-F9-33-A8-0F-BB
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 9:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Endereço Físico . . . . . . . . . . . . . . : A4-F9-33-A8-0F-BC
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 10:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . :
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2
   Endereço Físico . . . . . . . . . . . . . . : A6-F9-33-A8-0F-BB
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
===========================================================================
Lista de interfaces
 15...0a 00 27 00 00 0f ......VirtualBox Host-Only Ethernet Adapter
 12...74 86 e2 f7 59 19 ......Realtek PCIe GbE Family Controller
 11...a4 f9 33 a8 0f bb ......Intel(R) Wi-Fi 6E AX210 160MHz
 18...a4 f9 33 a8 0f bc ......Microsoft Wi-Fi Direct Virtual Adapter
 16...a6 f9 33 a8 0f bb ......Microsoft Wi-Fi Direct Virtual Adapter #2
  1...........................Software Loopback Interface 1
===========================================================================

Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0      10.63.7.254       10.63.6.36     25
        10.63.6.0    255.255.254.0      No vínculo        10.63.6.36    281
       10.63.6.36  255.255.255.255      No vínculo        10.63.6.36    281
      10.63.7.255  255.255.255.255      No vínculo        10.63.6.36    281
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
        127.0.0.1  255.255.255.255      No vínculo         127.0.0.1    331
  127.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
     192.168.56.0    255.255.255.0      No vínculo      192.168.56.1    281
     192.168.56.1  255.255.255.255      No vínculo      192.168.56.1    281
   192.168.56.255  255.255.255.255      No vínculo      192.168.56.1    281
        224.0.0.0        240.0.0.0      No vínculo         127.0.0.1    331
        224.0.0.0        240.0.0.0      No vínculo      192.168.56.1    281
        224.0.0.0        240.0.0.0      No vínculo        10.63.6.36    281
  255.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
  255.255.255.255  255.255.255.255      No vínculo      192.168.56.1    281
  255.255.255.255  255.255.255.255      No vínculo        10.63.6.36    281
===========================================================================
Rotas persistentes:
  Nenhuma

Tabela de rotas IPv6
===========================================================================
Rotas ativas:
 Se destino de rede de métrica      Gateway
  1    331 ::1/128                  No vínculo
 15    281 fe80::/64                No vínculo
 12    281 fe80::/64                No vínculo
 15    281 fe80::de94:1c8c:5e50:2e73/128
                                    No vínculo
 12    281 fe80::e01b:93f8:ef6a:5a32/128
                                    No vínculo
  1    331 ff00::/8                 No vínculo
 15    281 ff00::/8                 No vínculo
 12    281 ff00::/8                 No vínculo
===========================================================================
Rotas persistentes:
  Nenhuma
PS C:\Users\71176372424>

### Análise solicitada:

---

Qual o seu endereço IP (principal da rede corporativa/Ethernet 2): 10.63.6.36

Qual a máscara de sub-rede: 255.255.254.0

Qual o gateway padrão: 10.63.7.254

O endereço é público ou privado? É um endereço privado.

Como você sabe? Sabemos disso porque o endereço IP 10.63.6.36 pertence estritamente à faixa de IPs privados, a faixa de classe A privada compreende de 10.0.0.0 a 10.255.255.255, sendo roteado apenas internamente e necessitando de NAT para acessar a internet pública.



**C2 (8 pts) — Alcance e atraso.**

---

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1.1** (Cloudflare) | 57 ms | 59 ms | 61 ms | 0% | 4 ms |
| **www.unit.br** (Grupo Tiradentes) | 57 ms | 58 ms | 59 ms | 0% | 2 ms |
| **www.baixaki.com.br** (Azion) | 181 ms | 182 ms | 185 ms | 0% | 4 ms |



Qual destino tem a maior variação?
O destino 1.1.1.1 apresentou a maior variação absoluta em termos de milissegundos proporcionais (com uma oscilação de 4 ms, variando entre 57 ms e 61 ms).

Por que a variação existe, se o caminho é o mesmo?
Mesmo que o caminho lógico permaneça estaticamente o mesmo, a variação ocorre devido ao compartilhamento dinâmico da red. À medida que os pacotes atravessam os roteadores intermediários, eles enfrentam filas de processamento variáveis dependendo do tráfego momentâneo de outros usuários na rede, micro-congestionamentos nas portas dos roteadores, e flutuações no processamento interno dos nós da internet.

---

### C3 — O caminho real (traceroute)

---

**Saídas dos comandos (copiadas do terminal):**

```cmd
PS C:\Users\71176372424> tracert 1.1.1.1

Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  10.63.7.254
  2    <1 ms    <1 ms    <1 ms  10.255.221.22
  3     *        *        *     Esgotado o tempo limite do pedido.
  4    18 ms    11 ms     8 ms  100.110.251.82
  5    38 ms    43 ms    35 ms  100.126.6.86
  6    58 ms    58 ms    58 ms  100.127.10.134
  7    58 ms    58 ms    58 ms  100.127.6.14
  8    57 ms    58 ms    59 ms  100.126.6.29
  9    60 ms    60 ms    60 ms  100.127.11.238
 10    60 ms    60 ms    60 ms  ae1673.0.edge8.gru1.as7195.net [200.25.56.12]
 11    61 ms    61 ms    60 ms  ae0.0.edge7.gru1.as7195.net [200.25.51.246]
 12     *        *        *     Esgotado o tempo limite do pedido.
 13    59 ms    57 ms    59 ms  172.68.16.33
 14    59 ms    59 ms    58 ms  one.one.one.one [1.1.1.1]

Rastreamento concluído.

PS C:\Users\71176372424> tracert www.unit.br

Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.254]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  10.63.7.254
  2    <1 ms    <1 ms    <1 ms  10.255.221.22
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     4 ms     4 ms     5 ms  100.110.251.82
  5    40 ms    38 ms    38 ms  100.126.6.86
  6    59 ms    60 ms    60 ms  100.127.10.134
  7    60 ms    60 ms    59 ms  100.127.6.14
  8    61 ms    60 ms    59 ms  100.126.6.29
  9    61 ms    60 ms    58 ms  100.127.11.238
 10    60 ms    60 ms    59 ms  ae1673.0.edge8.gru1.as7195.net [200.25.56.12]
 11    61 ms    61 ms    60 ms  ae0.0.edge7.gru1.as7195.net [200.25.51.246]
 12     *        *        *     Esgotado o tempo limite do pedido.
 13    62 ms    60 ms    62 ms  172.68.16.103
 14    50 ms    50 ms    48 ms  199.60.103.254

Rastreamento concluído.

```

Quantos saltos foram necessários? Ambos os caminhos precisaram exatamente de 14 saltos para alcançar os destinos finais.

Observação sobre os roteadores: É possível notar que os pacotes para ambos os destinos compartilham exatamente a mesma rota inicial através dos nós internos da rede e dos saltos de operadora, divergindo apenas nos saltos finais de entrega dos respectivos serviços. Os asteriscos (*) em alguns saltos indicam que determinados roteadores intermediários optaram por não responder a pacotes ICMP por questões de política de segurança/configuração, o que é um comportamento normal na internet.

---


## Parte D — Primeira leitura da Conecta Agreste

--- 

### D1 — Classificação dos problemas

| # | Problema | Natureza | Por quê |
| :--- | :--- | :--- | :--- |
| **P1** | Quando o link da matriz cai, os três centros param | **Rede (70%) / Nuvem/Infraestrutura (30%)** | Centralização crítica do ERP na matriz sem mecanismos de alta disponibilidade ou redundância de enlaces locais para manter a operação descentralizada dos centros de distribuição. |
| **P2** | A rede sem fio dos centros de distribuição falha em áreas do galpão | **Rede (100%)** | Limitação puramente física de cobertura de rádio, posicionamento inadequado de pontos de acesso ou dimensionamento incorreto de canais nas áreas de fundo de estoque. |
| **P3** | Ninguém sabe qual endereço IP é de quê | **Processo (70%) / Rede (30%)** | Falha grave de governança e documentação de ativos de TI, refletindo a ausência de um plano estruturado de endereçamento IP, gerando inclusive sobreposição entre unidades. |
| **P4** | O vendedor em campo não consegue sincronizar em boa parte do interior | **Software (60%) / Rede (40%)** | A arquitetura atual do aplicativo de campo é frágil e exige rede estável o tempo todo, combinada com a flutuação natural do sinal de operadoras móveis. |
| **P5** | Não há monitoração | **Processo (50%) / Software (50%)** | Ausência de diretrizes e rotinas operacionais de supervisão somada à falta de ferramentas de observabilidade e alertas automatizados. |

---

### D2 — O problema mais caro e a priorização

* **Qual é o problema mais caro para a empresa?**
  O **P1** O custo reside na **paralisação total e abrupta da operação logística e comercial** de toda a distribuidora, afetando diretamente a operação que funciona das 06h às 22h. Como a empresa tem 240 colaboradores no total e depende do ERP na matriz para emitir notas fiscais e expedir produtos, cada queda gera horas de inatividade que se traduzem em prejuízos financeiros diretos e pesadas multas/atrasos contratuais, visto que o próprio cliente declara que a operação não pode parar mais de 1h em horário comercial.

* **O problema mais caro é o mesmo que o mais urgente? Qual resolver primeiro?**
  Não necessariamente. O **mais caro** é o que acumula o maior risco sistêmico e prejuízo financeiro massivo a médio/longo prazo, enquanto o **mais urgente** pode ser aquele que sufoca o dia a dia operacional imediato e gera atrito constante com a equipe.
  
  **Qual resolver primeiro?** Em consultoria de infraestrutura, a priorização deve se concentrar em **estancar os pontos críticos de colapso imediato**. Logo, deve-se priorizar a correção estrutural do **P1 e do P3** em conjunto, pois a sobreposição de IPs (P3) impede a estabilização da rede e a criação de qualquer topologia segura de contingência para o ERP (P1), garantindo assim a continuidade do negócio dentro da restrição de tolerabilidade de parada de 1 hora.