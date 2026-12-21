<p align="right">
<a href="README.md"><img src="assets/dark/links/lang-pt.svg" height="40" alt="Ler em português" /></a>
<a href="README.en.md"><img src="assets/dark/links/lang-en-active.svg" height="40" alt="English" /></a>
</p>

<p align="center">
<img src="assets/dark/hero-en.svg" width="960" alt="Pink Lab: hallo, I'm Deborah. I'm just a girl who secures infrastructure as code." />
</p>

# Deborah Santos Lizardo

**Computer Science at PUCPR (Brazil) · PIBITI/CNPq undergraduate researcher in cybersecurity**

I study security hands-on: I use Infrastructure as Code to build reproducible labs, compare architectures and make security automated, repeatable and verifiable, with a focus on Zero Trust.

I also love data, AI and good documentation.

### Why pink?

Because I like things organized, pretty and in their place. And to me, that is exactly what security is: every access verified, every configuration versioned, nothing left lying around. Pink is my way of showing that cybersecurity can look girly too.

Whenever I get to choose the topic, I choose women in tech: telling their stories, working alongside them and making room for the next ones. [Les Pionnières Tech](https://github.com/Deborah-Lizardo/Les-Pionnieres-Tech) is one example.

<p>
<a href="#research"><img src="assets/dark/links/nav-research-en.svg" height="40" alt="Research" /></a>
<a href="#projects"><img src="assets/dark/links/nav-projects-en.svg" height="40" alt="Projects" /></a>
<a href="#tech-stack"><img src="assets/dark/links/nav-stack-en.svg" height="40" alt="Tech stack" /></a>
<a href="#contact"><img src="assets/dark/links/nav-contact-en.svg" height="40" alt="Contact" /></a>
</p>

<img src="assets/dark/divider.svg" width="960" alt="" />

## Research

<img src="assets/dark/projects/research-en.svg" width="960" alt="Zero Trust in IaC: from perimeter security to Zero Trust, with Ansible and Terraform." />

Undergraduate technology research (PIBITI/CNPq) at PUCPR, in the project "Cybersecurity in Emerging Information (IT) and Operational (OT) Technologies", advised by Prof. Altair Olivo Santin.

### IAC-SEG · Zero Trust with Ansible

*Sep 2025 to Aug 2026*

A reproducible Infrastructure as Code lab to compare perimeter security with Zero Trust Architecture (NIST SP 800-207).

- **Scenarios:** three perimeter scenarios of increasing complexity, with Terraform and Docker, and a Zero Trust scenario with Twingate and identity-based access.
- **Automation:** every scenario configured with Ansible, with secrets management in OpenBao.
- **Validation:** Checkov, terraform validate and Nmap.
- **Dissemination:** paper accepted and presented in English at the LADC 2026 Student Forum (Latin-American Symposium on Dependable and Secure Computing) in Salvador, Brazil, and presented at the 16th SEMITI at PUCPR.

**Paper:** *The Shift from Perimeter Security to the Zero Trust Model in Infrastructure Managed by IaC*

### Zero Trust in IaC for Operational Technology

*2026 · in progress*

I was invited to this second research project because of my work on the first one. The goal is to implement industrial components (SCADA, HMI, PLCs and IEDs) as code, with configuration management through Ansible and Zero Trust security built into the Infrastructure as Code.

- **In progress:** mapping OT assets and the Modbus, DNP3 and IEC 61850 protocols; Terraform modules with the Docker provider for the OT subnet and the SCADA server (ScadaBR); Ansible hardening playbooks; Zero Trust access with OpenZiti and NetBird.
- **Grounded in:** NIST SP 800-82 and IEC 62443.

**Status:** the research code is being updated and will come back to GitHub with the full architecture.

<img src="assets/dark/divider.svg" width="960" alt="" />

## Projects

### 01 / Semente Cajuru

<img src="assets/dark/projects/cajuru-en.svg" width="960" alt="Semente Cajuru: volunteer check-in with QR Code and RFID." />

A volunteer management system for Hospital Universitário Cajuru, built in a pair with Ana Júlia Caetano Bento for the Creative Experience course. An ESP32 with RFID and QR Code records volunteer attendance in real time over MQTT.

- **My part:** QR Code check-in (with a token that expires after 5 minutes), a large part of the Flask backend and front-end improvements across the pages.
- **Stack:** Python, Flask, Node.js, MySQL, MQTT and ESP32.
- **Recognition:** 1st place at the 2025/2 Computer Science Project Gallery. The project was invited to continue, with a possible real deployment at the hospital.

**Status:** code being organized, public demo coming soon.

### 02 / Prontidão IA

<img src="assets/dark/projects/prontidao-en.svg" width="960" alt="Prontidão IA: tracking team readiness for generative AI." />

A web system that tracks, in weekly cycles, how ready teams are to use generative AI. It combines AI literacy activities with check-ins on confidence and fear of replacement, computes indicators per team and raises alerts for managers, who only see aggregated data.

- **My part:** project manager of the 5-person team, modeling (use cases and BPMN), the first four sections of the paper and review of every deliverable.
- **Method:** Design Science Research, in the Applied Research course.
- **Recognition:** 2nd place at the 2026/2 Computer Science Project Gallery.

<p>
<a href="https://github.com/Deborah-Lizardo/ia-readiness-dsr"><img src="assets/dark/links/paper-en.svg" height="40" alt="Paper and slides" /></a>
<a href="https://youtu.be/yRCxRRN1wSk"><img src="assets/dark/links/video-en.svg" height="40" alt="Watch video" /></a>
</p>

### 03 / Aureum

<img src="assets/dark/projects/aureum-en.svg" width="960" alt="Aureum: personal finance with an AI assistant." />

A personal finance web app with an AI assistant, built as a group project at PUCPR.

- **My part:** requirements and UX (user stories and personas), backend routes in Node.js and Express, repository structure, front-end integration and publishing the demo.
- **Stack:** React (Vite), Node.js, Express, MySQL and the Groq API, with the demo deployed automatically to GitHub Pages through GitHub Actions.

<p>
<a href="https://deborah-lizardo.github.io/aureum/"><img src="assets/dark/links/demo-en.svg" height="40" alt="Live demo" /></a>
<a href="https://github.com/Deborah-Lizardo/aureum"><img src="assets/dark/links/code-en.svg" height="40" alt="View code" /></a>
</p>

### 04 / Distributed Systems

<img src="assets/dark/projects/distributed-en.svg" width="960" alt="Distributed Systems: CORBA, etcd and RabbitMQ in practice." />

Coursework for Distributed Programming: a remote logger with CORBA, leader election with etcd and the Echo (Wave) algorithm on RabbitMQ.

- **Stack:** Python, C++, CORBA, etcd and RabbitMQ.

<p>
<a href="https://github.com/Deborah-Lizardo/distributed-systems-pucpr"><img src="assets/dark/links/code-en.svg" height="40" alt="View code" /></a>
</p>

### More projects

- **[Artificial Intelligence · PUCPR](https://github.com/Deborah-Lizardo/ia-pucpr):** team coursework (3 people) from the AI course (2026/2): AI ethics in the Boston school bus routing case, a Connect Four agent with minimax and alpha-beta pruning, and graph coloring comparing Hill Climbing, Simulated Annealing and a genetic algorithm.
- **[Les Pionnières Tech](https://github.com/Deborah-Lizardo/Les-Pionnieres-Tech):** a website about women pioneers in technology and assistive technology, with a Lighthouse accessibility score of 100 and WCAG AAA contrast.
- **[Hortaí](https://github.com/Deborah-Lizardo/hortai-assistencia-tecnica):** knowledge base and FAQ for an urban gardening assistant, built with Scrum and Kanban, where I was the Product Owner.

<img src="assets/dark/divider.svg" width="960" alt="" />

## Tech stack

### Security and infrastructure

<p>
<img src="https://img.shields.io/badge/Terraform-2B1830?style=for-the-badge&logo=terraform&logoColor=FF8DBB" alt="Terraform" />
<img src="https://img.shields.io/badge/Ansible-2B1830?style=for-the-badge&logo=ansible&logoColor=FF8DBB" alt="Ansible" />
<img src="https://img.shields.io/badge/Docker-2B1830?style=for-the-badge&logo=docker&logoColor=FF8DBB" alt="Docker" />
<img src="https://img.shields.io/badge/Linux-2B1830?style=for-the-badge&logo=linux&logoColor=FF8DBB" alt="Linux" />
</p>

**Checkov · Nmap · OpenBao · Twingate · OpenZiti · NetBird · NIST SP 800-207 · NIST SP 800-82 · IEC 62443**

I use these tools in both research projects: to provision the scenarios, configure and harden the machines and validate the security of each architecture.

### Languages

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

Python is the language I use the most, in research, data and backend work. C, C++, Java and Haskell come from my data structures, distributed systems and functional programming courses.

### Web and backend

<p>
<img src="https://img.shields.io/badge/Flask-2B1830?style=for-the-badge&logo=flask&logoColor=FF8DBB" alt="Flask" />
<img src="https://img.shields.io/badge/Node.js-2B1830?style=for-the-badge&logo=nodedotjs&logoColor=FF8DBB" alt="Node.js" />
<img src="https://img.shields.io/badge/Express-2B1830?style=for-the-badge&logo=express&logoColor=FF8DBB" alt="Express" />
<img src="https://img.shields.io/badge/React-2B1830?style=for-the-badge&logo=react&logoColor=FF8DBB" alt="React" />
<img src="https://img.shields.io/badge/Vite-2B1830?style=for-the-badge&logo=vite&logoColor=FF8DBB" alt="Vite" />
<img src="https://img.shields.io/badge/MySQL-2B1830?style=for-the-badge&logo=mysql&logoColor=FF8DBB" alt="MySQL" />
</p>

Flask in Semente Cajuru, Node.js and Express in Aureum, React with Vite for the Aureum front end and MySQL in both.

### Distributed systems and IoT

<p>
<img src="https://img.shields.io/badge/RabbitMQ-2B1830?style=for-the-badge&logo=rabbitmq&logoColor=FF8DBB" alt="RabbitMQ" />
<img src="https://img.shields.io/badge/etcd-2B1830?style=for-the-badge&logo=etcd&logoColor=FF8DBB" alt="etcd" />
<img src="https://img.shields.io/badge/MQTT-2B1830?style=for-the-badge&logo=mqtt&logoColor=FF8DBB" alt="MQTT" />
<img src="https://img.shields.io/badge/ESP32-2B1830?style=for-the-badge&logo=espressif&logoColor=FF8DBB" alt="ESP32" />
</p>

**CORBA · leader election · Echo (Wave) algorithm**

### Data and AI

<p>
<img src="https://img.shields.io/badge/Jupyter-2B1830?style=for-the-badge&logo=jupyter&logoColor=FF8DBB" alt="Jupyter" />
</p>

**Machine Learning · adversarial search · LLMs and prompt engineering · Groq API**

Machine Learning and adversarial search in my Machine Learning and Artificial Intelligence courses, and LLMs in the Aureum finance assistant and in my day-to-day study and development.

### Tools and management

<p>
<img src="https://img.shields.io/badge/Git-2B1830?style=for-the-badge&logo=git&logoColor=FF8DBB" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-2B1830?style=for-the-badge&logo=github&logoColor=FF8DBB" alt="GitHub" />
<img src="https://img.shields.io/badge/GitHub_Actions-2B1830?style=for-the-badge&logo=githubactions&logoColor=FF8DBB" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Trello-2B1830?style=for-the-badge&logo=trello&logoColor=FF8DBB" alt="Trello" />
<img src="https://img.shields.io/badge/LaTeX-2B1830?style=for-the-badge&logo=latex&logoColor=FF8DBB" alt="LaTeX" />
</p>

**Scrum · Kanban · Product Owner · project management · Design Science Research · BPMN · UML**

### Languages I speak

**Portuguese (native) · English (C1) · Spanish (B2) · German (A2, learning)**

<img src="assets/dark/divider.svg" width="960" alt="" />

## What I'm building now

- The public demo of Semente Cajuru, with the QR Code check-in flow.
- My second research project, on Zero Trust for Operational Technology.
- A new version of Prontidão IA, with my professor's recommendations.

## Activity

My [public repositories](https://github.com/Deborah-Lizardo?tab=repositories) and contribution history show the code, documentation and progress of each project.

## Contact

Happy to talk about cybersecurity, Zero Trust, Infrastructure as Code or internships:

<p>
<a href="https://www.linkedin.com/in/deborah-lizardo/"><img src="https://img.shields.io/badge/LinkedIn-2B1830?style=for-the-badge&logo=linkedin&logoColor=FF8DBB" alt="LinkedIn" /></a>
<a href="https://busca-cv-lattes.cnpq.br/curriculo/6444256986299248"><img src="https://img.shields.io/badge/Lattes_CV-2B1830?style=for-the-badge" alt="Lattes CV" /></a>
<a href="https://github.com/Deborah-Lizardo"><img src="https://img.shields.io/badge/GitHub-2B1830?style=for-the-badge&logo=github&logoColor=FF8DBB" alt="GitHub" /></a>
</p>

<p align="center">
<img src="assets/dark/footer-en.svg" width="960" alt="Thanks for stopping by. Bis bald!" />
</p>
