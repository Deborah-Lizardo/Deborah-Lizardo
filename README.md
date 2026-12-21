<p align="right">
<a href="README.md"><img src="assets/dark/links/lang-pt-active.svg" height="40" alt="Português" /></a>
<a href="README.en.md"><img src="assets/dark/links/lang-en.svg" height="40" alt="Read in English" /></a>
</p>

<p align="center">
<img src="assets/dark/hero-pt.svg" width="960" alt="Pink Lab: hallo, eu sou a Deborah. I'm just a girl who secures infrastructure as code." />
</p>

# Deborah Santos Lizardo

**Ciência da Computação na PUCPR · Pesquisadora PIBITI/CNPq em cibersegurança**

Estudo segurança com um pé na prática: uso Infraestrutura como Código para montar laboratórios reprodutíveis, comparar arquiteturas e deixar a segurança automática, repetível e verificável, com foco em Zero Trust.

Também gosto de dados, de IA e de documentação bem feita.

### Por que rosa?

Porque eu gosto de tudo organizado, bonito e no lugar certo. E segurança, para mim, é exatamente isso: cada acesso verificado, cada configuração versionada, nada largado por aí. O rosa é o meu jeito de mostrar que cibersegurança também pode ter cara de menina.

Sempre que posso escolher o tema de um trabalho, escolho mulheres na tecnologia: contar a história delas, trabalhar ao lado delas e abrir espaço para as próximas. O [Les Pionnières Tech](https://github.com/Deborah-Lizardo/Les-Pionnieres-Tech) é um exemplo disso.

<p>
<a href="#pesquisa"><img src="assets/dark/links/nav-research-pt.svg" height="40" alt="Pesquisa" /></a>
<a href="#projetos"><img src="assets/dark/links/nav-projects-pt.svg" height="40" alt="Projetos" /></a>
<a href="#tecnologias"><img src="assets/dark/links/nav-stack-pt.svg" height="40" alt="Tecnologias" /></a>
<a href="#contato"><img src="assets/dark/links/nav-contact-pt.svg" height="40" alt="Contato" /></a>
</p>

<img src="assets/dark/divider.svg" width="960" alt="" />

## Pesquisa

<img src="assets/dark/projects/research-pt.svg" width="960" alt="Zero Trust em IaC: do perímetro ao Zero Trust, com Ansible e Terraform." />

Pesquisa de iniciação tecnológica (PIBITI/CNPq) na PUCPR, no projeto "Cibersegurança nas Tecnologias Emergentes de Informação (TI) e Operacional (TO)", sob orientação do Prof. Altair Olivo Santin.

### IAC-SEG · Zero Trust com Ansible

*set. 2025 a ago. 2026*

Laboratório reprodutível em Infraestrutura como Código para comparar a segurança perimetral com a Arquitetura Zero Trust (NIST SP 800-207).

- **Cenários:** três cenários perimetrais de complexidade crescente, com Terraform e Docker, e um cenário Zero Trust com Twingate e acesso baseado em identidade.
- **Automação:** configuração de todos os cenários com Ansible e gestão de segredos com OpenBao.
- **Validação:** Checkov, terraform validate e Nmap.
- **Divulgação:** artigo aceito e apresentado em inglês no Student Forum do LADC 2026 (Latin-American Symposium on Dependable and Secure Computing), em Salvador, e apresentação no 16º SEMITI, na PUCPR.

**Artigo:** *The Shift from Perimeter Security to the Zero Trust Model in Infrastructure Managed by IaC*

### Zero Trust em IaC para Tecnologia Operacional

*2026 · em andamento*

Fui convidada para esta segunda pesquisa pelo desempenho na primeira. O objetivo é implementar como código componentes de ambientes industriais (SCADA, HMI, PLCs e IEDs), com gerência de configuração via Ansible e segurança Zero Trust integrada à Infraestrutura como Código.

- **Em andamento:** mapeamento dos ativos de Tecnologia Operacional e dos protocolos Modbus, DNP3 e IEC 61850; módulos Terraform com o provedor Docker para a sub-rede OT e o servidor SCADA (ScadaBR); playbooks Ansible de hardening; acesso Zero Trust com OpenZiti e NetBird.
- **Base:** NIST SP 800-82 e IEC 62443.

**Estado:** o código da pesquisa está sendo atualizado e volta ao GitHub com a arquitetura completa.

<img src="assets/dark/divider.svg" width="960" alt="" />

## Projetos

### 01 / Semente Cajuru

<img src="assets/dark/projects/cajuru-pt.svg" width="960" alt="Semente Cajuru: presença do voluntariado com QR Code e RFID." />

Sistema para a gestão do voluntariado do Hospital Universitário Cajuru, feito em dupla com Ana Júlia Caetano Bento na disciplina Experiência Criativa. Um ESP32 com RFID e QR Code registra a presença dos voluntários em tempo real, via MQTT.

- **Minha parte:** registro de ponto por QR Code (com um token que expira em 5 minutos), boa parte do backend em Flask e ajustes no front-end das páginas.
- **Stack:** Python, Flask, Node.js, MySQL, MQTT e ESP32.
- **Reconhecimento:** 1º lugar na Galeria de Projetos 2025/2 de Ciência da Computação. O projeto foi convidado para continuar, com possível aplicação real no hospital.

**Estado:** código em organização, com demo pública em breve.

### 02 / Prontidão IA

<img src="assets/dark/projects/prontidao-pt.svg" width="960" alt="Prontidão IA: prontidão de equipes para usar IA generativa." />

Sistema web que acompanha, em ciclos semanais, a prontidão de equipes para usar IA generativa. Ele cruza atividades de letramento em IA com check-ins de confiança e receio de substituição, calcula indicadores por time e gera alertas para a gestão, que só vê dados agregados.

- **Minha parte:** gerente de projeto da equipe de 5 pessoas, modelagem (casos de uso e BPMN), as quatro seções iniciais do artigo e revisão das entregas.
- **Método:** Design Science Research, na disciplina Pesquisa Aplicada.
- **Reconhecimento:** 2º lugar na Galeria de Projetos 2026/2 de Ciência da Computação.

<p>
<a href="https://github.com/Deborah-Lizardo/ia-readiness-dsr"><img src="assets/dark/links/paper-pt.svg" height="40" alt="Artigo e slides" /></a>
<a href="https://youtu.be/yRCxRRN1wSk"><img src="assets/dark/links/video-pt.svg" height="40" alt="Ver vídeo" /></a>
</p>

### 03 / Aureum

<img src="assets/dark/projects/aureum-pt.svg" width="960" alt="Aureum: finanças pessoais com assistente de IA." />

Aplicação web de finanças pessoais com assistente de IA, feita em grupo na PUCPR.

- **Minha parte:** requisitos e UX (histórias de usuário e personas), rotas do backend em Node.js e Express, organização do repositório, integração do front-end e publicação da demo.
- **Stack:** React (Vite), Node.js, Express, MySQL e API da Groq, com deploy automático da demo no GitHub Pages via GitHub Actions.

<p>
<a href="https://deborah-lizardo.github.io/aureum/"><img src="assets/dark/links/demo-pt.svg" height="40" alt="Ver demo" /></a>
<a href="https://github.com/Deborah-Lizardo/aureum"><img src="assets/dark/links/code-pt.svg" height="40" alt="Ver código" /></a>
</p>

### 04 / Distributed Systems

<img src="assets/dark/projects/distributed-pt.svg" width="960" alt="Distributed Systems: CORBA, etcd e RabbitMQ na prática." />

Trabalhos da disciplina Programação Distribuída: log remoto com CORBA, eleição de líder com etcd e o algoritmo Echo (Wave) com RabbitMQ.

- **Stack:** Python, C++, CORBA, etcd e RabbitMQ.

<p>
<a href="https://github.com/Deborah-Lizardo/distributed-systems-pucpr"><img src="assets/dark/links/code-pt.svg" height="40" alt="Ver código" /></a>
</p>

### Mais projetos

- **[Inteligência Artificial · PUCPR](https://github.com/Deborah-Lizardo/ia-pucpr):** trabalhos em trio da disciplina de IA (2026/2): ética em IA no caso das rotas de ônibus escolares de Boston, um agente de Ligue 4 com minimax e poda alfa-beta, e coloração de grafo comparando Hill Climbing, Simulated Annealing e algoritmo genético.
- **[Les Pionnières Tech](https://github.com/Deborah-Lizardo/Les-Pionnieres-Tech):** site sobre mulheres pioneiras na tecnologia e na tecnologia assistiva, com nota 100 em acessibilidade no Lighthouse e contraste WCAG AAA.
- **[Hortaí](https://github.com/Deborah-Lizardo/hortai-assistencia-tecnica):** base de conhecimento e FAQ de um assistente de horta urbana, feita com Scrum e Kanban, em que fui Product Owner.

<img src="assets/dark/divider.svg" width="960" alt="" />

## Tecnologias

### Segurança e infraestrutura

<p>
<img src="https://img.shields.io/badge/Terraform-2B1830?style=for-the-badge&logo=terraform&logoColor=FF8DBB" alt="Terraform" />
<img src="https://img.shields.io/badge/Ansible-2B1830?style=for-the-badge&logo=ansible&logoColor=FF8DBB" alt="Ansible" />
<img src="https://img.shields.io/badge/Docker-2B1830?style=for-the-badge&logo=docker&logoColor=FF8DBB" alt="Docker" />
<img src="https://img.shields.io/badge/Linux-2B1830?style=for-the-badge&logo=linux&logoColor=FF8DBB" alt="Linux" />
</p>

**Checkov · Nmap · OpenBao · Twingate · OpenZiti · NetBird · NIST SP 800-207 · NIST SP 800-82 · IEC 62443**

Uso essas ferramentas nas duas pesquisas: para provisionar os cenários, configurar e endurecer as máquinas e validar a segurança de cada arquitetura.

### Linguagens

<p>
<img src="https://img.shields.io/badge/Python-2B1830?style=for-the-badge&logo=python&logoColor=FF8DBB" alt="Python" />
<img src="https://img.shields.io/badge/C-2B1830?style=for-the-badge&logo=c&logoColor=FF8DBB" alt="C" />
<img src="https://img.shields.io/badge/C%2B%2B-2B1830?style=for-the-badge&logo=cplusplus&logoColor=FF8DBB" alt="C++" />
<img src="https://img.shields.io/badge/Java-2B1830?style=for-the-badge&logo=openjdk&logoColor=FF8DBB" alt="Java" />
<img src="https://img.shields.io/badge/JavaScript-2B1830?style=for-the-badge&logo=javascript&logoColor=FF8DBB" alt="JavaScript" />
<img src="https://img.shields.io/badge/Haskell-2B1830?style=for-the-badge&logo=haskell&logoColor=FF8DBB" alt="Haskell" />
<img src="https://img.shields.io/badge/HTML5-2B1830?style=for-the-badge&logo=html5&logoColor=FF8DBB" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS-2B1830?style=for-the-badge&logo=css&logoColor=FF8DBB" alt="CSS" />
</p>

Python é a linguagem que mais uso, na pesquisa, em dados e no backend. C, C++, Java e Haskell vêm das disciplinas de estruturas de dados, sistemas distribuídos e programação funcional.

### Web e backend

<p>
<img src="https://img.shields.io/badge/Flask-2B1830?style=for-the-badge&logo=flask&logoColor=FF8DBB" alt="Flask" />
<img src="https://img.shields.io/badge/Node.js-2B1830?style=for-the-badge&logo=nodedotjs&logoColor=FF8DBB" alt="Node.js" />
<img src="https://img.shields.io/badge/Express-2B1830?style=for-the-badge&logo=express&logoColor=FF8DBB" alt="Express" />
<img src="https://img.shields.io/badge/React-2B1830?style=for-the-badge&logo=react&logoColor=FF8DBB" alt="React" />
<img src="https://img.shields.io/badge/Vite-2B1830?style=for-the-badge&logo=vite&logoColor=FF8DBB" alt="Vite" />
<img src="https://img.shields.io/badge/MySQL-2B1830?style=for-the-badge&logo=mysql&logoColor=FF8DBB" alt="MySQL" />
</p>

Flask no Semente Cajuru, Node.js e Express no Aureum, React com Vite no front-end do Aureum e MySQL nos dois.

### Sistemas distribuídos e IoT

<p>
<img src="https://img.shields.io/badge/RabbitMQ-2B1830?style=for-the-badge&logo=rabbitmq&logoColor=FF8DBB" alt="RabbitMQ" />
<img src="https://img.shields.io/badge/etcd-2B1830?style=for-the-badge&logo=etcd&logoColor=FF8DBB" alt="etcd" />
<img src="https://img.shields.io/badge/MQTT-2B1830?style=for-the-badge&logo=mqtt&logoColor=FF8DBB" alt="MQTT" />
<img src="https://img.shields.io/badge/ESP32-2B1830?style=for-the-badge&logo=espressif&logoColor=FF8DBB" alt="ESP32" />
</p>

**CORBA · eleição de líder · algoritmo Echo (Wave)**

### Dados e IA

<p>
<img src="https://img.shields.io/badge/Jupyter-2B1830?style=for-the-badge&logo=jupyter&logoColor=FF8DBB" alt="Jupyter" />
</p>

**Machine Learning · busca competitiva · LLMs e engenharia de prompts · API da Groq**

Machine Learning e busca competitiva nas disciplinas de Machine Learning e de Inteligência Artificial, e LLMs no assistente financeiro do Aureum e no meu dia a dia de estudo e desenvolvimento.

### Ferramentas e gestão

<p>
<img src="https://img.shields.io/badge/Git-2B1830?style=for-the-badge&logo=git&logoColor=FF8DBB" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-2B1830?style=for-the-badge&logo=github&logoColor=FF8DBB" alt="GitHub" />
<img src="https://img.shields.io/badge/GitHub_Actions-2B1830?style=for-the-badge&logo=githubactions&logoColor=FF8DBB" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Trello-2B1830?style=for-the-badge&logo=trello&logoColor=FF8DBB" alt="Trello" />
<img src="https://img.shields.io/badge/LaTeX-2B1830?style=for-the-badge&logo=latex&logoColor=FF8DBB" alt="LaTeX" />
</p>

**Scrum · Kanban · Product Owner · gestão de projetos · Design Science Research · BPMN · UML**

### Idiomas

**Português (nativo) · Inglês (C1) · Espanhol (B2) · Alemão (A2, estudando)**

<img src="assets/dark/divider.svg" width="960" alt="" />

## O que estou construindo agora

- A demo pública do Semente Cajuru, com o fluxo de ponto por QR Code.
- A segunda pesquisa, em Zero Trust para Tecnologia Operacional.
- Uma nova versão do Prontidão IA, com as recomendações do professor.

## Atividade

Os [repositórios públicos](https://github.com/Deborah-Lizardo?tab=repositories) e o histórico de contribuições mostram o código, a documentação e a evolução dos projetos.

## Contato

Para conversar sobre cibersegurança, Zero Trust, infraestrutura como código ou estágio:

<p>
<a href="https://www.linkedin.com/in/deborah-lizardo/"><img src="https://img.shields.io/badge/LinkedIn-2B1830?style=for-the-badge&logo=linkedin&logoColor=FF8DBB" alt="LinkedIn" /></a>
<a href="https://busca-cv-lattes.cnpq.br/curriculo/6444256986299248"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Lattes-2B1830?style=for-the-badge" alt="Currículo Lattes" /></a>
<a href="https://github.com/Deborah-Lizardo"><img src="https://img.shields.io/badge/GitHub-2B1830?style=for-the-badge&logo=github&logoColor=FF8DBB" alt="GitHub" /></a>
</p>

<p align="center">
<img src="assets/dark/footer-pt.svg" width="960" alt="Obrigada pela visita. Bis bald!" />
</p>
