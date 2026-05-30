# miniguia-infraestrutura-ti
Um mini guia de estudos sobre conceitos da computação e Infraestrutura de TI feito no notebookLM para o desafio DIO.

Repositório desenvolvido como parte de um desafio prático da [DIO](https://www.dio.me/), com o objetivo de consolidar e documentar conceitos fundamentais de infraestrutura tecnológica utilizando IA de forma estratégica.

## 1. Contexto e Objetivos
O objetivo deste projeto foi utilizar o **NotebookLM** como uma ferramenta de apoio ao aprendizado para absorver, de maneira didática e leve, conceitos essenciais da computação e infraestrutura de TI. O foco foi entender a base física e lógica que sustenta os sistemas modernos, compreendendo desde a evolução do hardware até os conceitos fundamentais de redes, armazenamento e computação em nuvem.

## 2. Curadoria de Fontes
Para alimentar o NotebookLM e garantir a precisão técnica das respostas, foi utilizada uma curadoria baseada em referências clássicas e conteúdos didáticos de alta qualidade:
|
### Fontes de Texto (Livros e Materiais)
|* **Computer Networks** – *Andrew S. Tanenbaum* (Conceitos estruturais de redes e arquitetura de protocolos).
|* **Linux Bible** – *Christopher Negus* (Fundamentos, segurança e robustez do ecossistema open-source).
|* **Windows Server Administration** (Práticas de gerenciamento de identidades e infraestrutura corporativa).
|* **Cybersecurity Essentials** – *Cisco* (Pilares de proteção e defesa em camadas).
|
### Fontes de Vídeo
|* **Redes de computadores | Informática para concursos** – *Prof. Danilo Vilanova* (Análise prática de hardwares, conectores e funcionamento físico de redes locais).
|
### Fontes alternativas
|* Pdfs de apoio da minha graduação.

## 3. Engenharia de Prompts e "Cicatrizes"
* **Prompt de Sucesso:** `"Comporte-se como um instrutor e me ensine de uma forma didática e leve os conceitos da computação e infraestrutura de TI (redes, hardwares, sistemas operacionais, armazenamento e servidores). Utilize fontes confiáveis alem das fornecidas por mim, e leve em consideração a evolução histórica da técnologia."`
* **Aprendizados ("Cicatrizes"):** Descobri que o NotebookLM necessita de fontes bem amarradas para não generalizar os conceitos. Ao cruzar livros teóricos com a didática de um vídeo focado em resoluções práticas (como as analogias de switch/roteador), a IA conseguiu simplificar termos técnicos sem perder o rigor científico.

## 4. Miniguia de Estudo (Entrega Final)

### Pilares da Infraestrutura de TI
|
#### A. Hardware e a Evolução Histórica
|Toda a infraestrutura lógica precisa de um corpo físico. Passamos da era dos grandes *Mainframes* centralizados para os microprocessadores que permitiram o surgimento dos |computadores pessoais (PCs).
|* **CPU e RAM:** O processador executa cálculos lógicos enquanto a memória RAM retém dados voláteis de curto prazo para execução imediata.
|* **Endereço MAC:** Gravado diretamente na Placa de Rede (NIC), funciona como um "CPF" físico, único e inalterável de qualquer dispositivo conectado.
|
#### B. Sistemas Operacionais (SO)
|O elo entre o software e o hardware.
|* **Linux:** Baseado no Unix, destaca-se por ser open-source, estável e seguro, sendo a espinha dorsal dos servidores da internet e serviços em nuvem modernos.
|* **Windows Server:** Otimizado para redes corporativas, permitindo gerenciamento centralizado de usuários, permissões e políticas de segurança em larga escala (ex: Active |Directory).
|
#### C. Redes de Computadores
|Conjunto de nós (dispositivos) interligados compartilhando recursos e serviços.
|* **Modelos:** Predomínio da arquitetura **Cliente-Servidor** na internet atual, onde clientes solicitam dados a um servidor centralizado robusto.
|* **Meios de Transmissão:** Evolução do cabo coaxial para o **Cabo de Par Trançado (UTP)** com conectores **RJ45** em redes locais (padrão Ethernet). Em conexões |intercontinentais, a **Fibra Ótica** reina devido ao uso de pulsos de luz, alta velocidade (escala de Terabits) e imunidade a interferências eletromagnéticas.
|* **Switches vs. Roteadores:** O *Switch* atua localmente como um porteiro inteligente, direcionando dados apenas ao endereço MAC de destino correto. O *Roteador* age como |um carteiro, conectando redes totalmente diferentes e calculando a melhor rota para os dados na internet.
|
#### D. Armazenamento de Dados
|A evolução saiu dos discos rígidos mecânicos (HDDs) para os chips semicondutores ultra velozes (SSDs). Em ambientes corporativos, o armazenamento é organizado em |arquiteturas dedicadas:
|* **NAS (Network Attached Storage):** Servidor de arquivos dedicado conectado diretamente à rede local.
|* **SAN (Storage Area Network):** Rede de altíssima performance exclusiva para conectar servidores a grandes bancos de discos, garantindo alta disponibilidade.
|
#### E. Servidores e Computação em Nuvem
|Servidores são hardwares projetados para alta tolerância a falhas operando 24/7. Com a chegada da **Virtualização**, um único servidor físico pôde ser dividido em várias |Máquinas Virtuais (VMs) independentes, pavimentando o caminho para a **Computação em Nuvem (Cloud Computing)**, onde os recursos computacionais são elásticos e gerenciados |de forma lógica.

### O Olhar da Segurança (Cybersecurity)
A proteção dessa infraestrutura ocorre em camadas:
1.  **Física:** Controle de acesso a Data Centers e racks.
2.  **Rede:** Uso de firewalls e monitoramento de ativos contra invasões.
3.  **Sistema Operacional:** Políticas de privilégio mínimo e atualizações constantes de patches.

*Guia criado através de pesquisas e com apoio e revisão de IA para garantir a máxima acurácia técnica.*
