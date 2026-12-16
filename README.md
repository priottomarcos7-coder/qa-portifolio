# Portfólio de Engenharia de Qualidade de Software

Repositório criado para reunir e apresentar meus principais projetos práticos em **Qualidade de Software (QA)**, desenvolvidos durante minha formação em Engenharia de Qualidade de Software pela EBAC.

O portfólio reúne experiências em **testes manuais, automação de UI, testes de API REST, BDD, testes mobile, testes unitários, performance, DevOps, Docker e Inteligência Artificial aplicada a QA**.

🌐 **[Leia esta versão em inglês](README-en.md)**

> **Objetivo profissional:** atuar como **Analista de QA / Engenheiro de Qualidade de Software**, contribuindo para a qualidade das aplicações por meio de análise, testes, automação e melhoria contínua.

---

## Sobre minha formação

Concluí o curso de **Engenharia de Qualidade de Software pela EBAC**, desenvolvendo uma visão prática do processo de qualidade, desde a análise de requisitos e planejamento dos testes até automação, integração contínua e análise dos resultados.

Também sou formado em **Administração**, formação que contribui para minha organização, visão de processos, análise de problemas e acompanhamento de resultados.

---

# Destaques do portfólio

## ⭐ Projeto principal — Automação de Testes de API REST

### Hub de Leitura — Testes de API

Projeto de automação de testes de uma **API REST**, desenvolvido com Cypress e JavaScript.

Foram trabalhados cenários positivos e negativos, validação de códigos de status HTTP, respostas da API e regras de negócio, utilizando operações **GET, POST, PUT e DELETE**.

**Tecnologias:**
- Cypress
- JavaScript
- API REST
- Git e GitHub

**Principais competências demonstradas:**
- Automação de testes de API
- Validação de respostas
- Testes positivos e negativos
- Validação de regras de negócio
- Organização e manutenção de testes

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/hub-de-leitura-api-teste)

---

## Projeto E2E — Swag Labs com Cypress

Projeto prático de automação end-to-end de uma loja virtual de demonstração, com cenários positivos e negativos para login, carrinho e checkout.

**Tecnologias:** Cypress, JavaScript, Node.js, npm e GitHub Actions.

**O que o projeto demonstra:**
- 9 cenários automatizados de login, carrinho e checkout
- Organização dos testes com o padrão Page Objects
- Relatório HTML com o resultado de cada cenário
- Screenshots automáticas quando um teste falha em execução headless
- Execução contínua pelo GitHub Actions, com artefatos para consultar os resultados

👉 [Acessar o repositório do projeto e as instruções de execução](https://github.com/priottomarcos7-coder/cypress-swag-labs)

## Projeto E2E — Playwright + GitHub Actions

Projeto de automação end-to-end para a aplicação de demonstração Automation Exercise, desenvolvido com Playwright e JavaScript. A suíte reúne **24 cenários de teste** que cobrem navegação, pesquisa de produtos, autenticação, cadastro, carrinho, avaliações e outros fluxos da aplicação.

**Tecnologias:** Playwright, JavaScript, Node.js, Page Object Model (POM), GitHub Actions e HTML Report.

**O que o projeto demonstra:**
- 24 cenários automatizados, incluindo fluxos positivos e negativos
- Organização da automação com Page Object Model
- Execução contínua pelo GitHub Actions em push e pull requests
- Execução automatizada no Chromium
- Geração e armazenamento do relatório HTML como artefato por 30 dias

👉 [Acessar o projeto Playwright e consultar os testes](https://github.com/priottomarcos7-coder/playwright-automation-tests)

## Projeto BDD — Cypress + Cucumber

Projeto de automação end-to-end com seis cenários escritos em Gherkin, cobrindo acesso direto à documentação do Cucumber, navegação após atualização e verificações responsivas em resoluções mobile e desktop.

**Tecnologias:** Cypress 14, JavaScript, Cucumber, Gherkin, BDD e GitHub Actions.

**O que o projeto demonstra:**
- Organização de cenários com tags `@smoke` e `@regression`
- Validação de rotas e títulos das páginas
- Verificação de ausência de rolagem horizontal em diferentes resoluções
- Execução separada da suíte completa, Smoke e Regression no GitHub Actions
- Geração de relatório Cucumber e armazenamento de evidências de execução

👉 [Acessar o projeto e consultar os testes](https://github.com/priottomarcos7-coder/cucumber-cypress-exemplo)

---

# Projetos por área de conhecimento

## 1. Agilidade, análise e relatórios de qualidade

### Análise e planejamento de testes

Durante a formação, desenvolvi atividades de análise de histórias de usuário, identificação de ambiguidades, levantamento de dúvidas para o produto e elaboração de cenários de teste.

Foram aplicadas técnicas como:

- Cenários positivos e negativos
- Valores-limite
- Classes de equivalência
- Análise de riscos
- Estratégia de testes
- Plano de testes
- Priorização baseada em risco
- Apoio de Inteligência Artificial na elaboração e revisão dos testes

Esse conjunto de atividades demonstra a capacidade de **entender o problema antes de definir como testar**, além de documentar e comunicar os riscos encontrados.

---

## 2. Automação de UI com Cypress

### Hub de Leitura — Testes de UI

Projeto de automação end-to-end de uma aplicação web, com foco na validação de fluxos funcionais e comportamentos esperados.

**Tecnologias:**
- Cypress
- JavaScript

**Competências:**
- Automação web
- Testes funcionais
- Testes end-to-end
- Validação de fluxos críticos

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/hub-de-leitura-teste-ui-task)

### Automação E2E com Playwright

Projeto de automação web com 24 cenários, JavaScript e Playwright, estruturado com Page Object Model e integrado ao GitHub Actions para execução contínua.

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/playwright-automation-tests)

---

## 3. Testes avançados de UI e BDD

### Cypress + Cucumber

Projeto de automação end-to-end utilizando **BDD**, com seis cenários escritos em Cucumber/Gherkin para validar o acesso à documentação pública do Cucumber.

**Cobertura dos testes:**
- Acesso direto à introdução, referência da API e perguntas frequentes
- Navegação após atualização da página
- Verificação responsiva em viewport mobile (390 × 844) e desktop (1366 × 768)
- Validação de que o documento não ultrapassa horizontalmente a largura da janela

**Tecnologias:** Cypress 14, JavaScript, Cucumber, Gherkin, BDD e GitHub Actions.

A pipeline executa separadamente a suíte completa, Smoke e Regression, além de disponibilizar relatórios e evidências da execução.

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/cucumber-cypress-exemplo)

---

## 4. Testes de API REST

### Automação de API — Hub de Leitura

Além do projeto principal, este trabalho representa a aplicação prática dos conhecimentos desenvolvidos nos módulos de **Testes de API**.

Foram trabalhadas validações de endpoints, códigos HTTP, respostas, regras de negócio e diferentes métodos de requisição.

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/hub-de-leitura-api-teste)

### API de Catálogo de Produtos

Projeto de uma API REST para cadastro e gerenciamento de produtos, desenvolvido para praticar testes automatizados de API. Inclui operações CRUD, validações de dados, documentação interativa com Swagger e testes automatizados com Cypress integrados ao GitHub Actions.

**Tecnologias:** Node.js, Express, Cypress, Swagger/OpenAPI, GitHub Actions.

**Competências demonstradas:**
- Testes automatizados de API REST
- Validação de respostas HTTP e regras de negócio
- Testes dos fluxos de criação, consulta, atualização e exclusão de produtos
- Documentação de endpoints com Swagger
- Integração contínua dos testes com GitHub Actions

👉 [Acessar o projeto API de Catálogo de Produtos](https://github.com/priottomarcos7-coder/api-catalogo-produtos)

---

## 5. DevOps e qualidade contínua

### CI/CD — Jenkins e GitHub Actions

Projeto voltado à integração da automação de testes com práticas de **CI/CD**, demonstrando como os testes podem fazer parte do fluxo contínuo de desenvolvimento e entrega.

**Tecnologias:**
- Jenkins
- GitHub Actions
- Git
- GitHub
- Automação de testes

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/ci-cd-teste-exemplo)

---

## 6. Docker aplicado à qualidade

### Docker + Cypress

Projeto utilizando containers para facilitar a configuração e execução dos componentes da aplicação e do ambiente de testes.

**Tecnologias:**
- Docker
- Docker Compose
- Cypress
- Node.js

**Competências:**
- Containerização
- Configuração de ambientes
- Integração entre aplicação e testes automatizados

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/docker-gms)

---

## 7. Testes Mobile

### Automação Mobile — Android

Projeto de automação de testes para aplicação Android utilizando Appium e WebdriverIO.

**Tecnologias:**
- Appium
- WebdriverIO
- Android
- Mocha
- JavaScript

**Competências:**
- Automação mobile
- Testes em Android
- Localização de elementos
- Estruturação de testes automatizados

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/Exerc-cio-M26-EBAC-Wdio)

---

## 8. Testes Unitários

### JavaScript + Jest

Projeto de testes unitários aplicado a funções e regras isoladas, buscando aumentar a confiabilidade e facilitar a manutenção do código.

**Tecnologias:**
- JavaScript
- Jest
- Testes unitários
- Coverage

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/Exerc-cio-M28-teste-jest)

---

## 9. Testes de Performance

### K6 e JMeter

Projetos desenvolvidos para compreender e aplicar testes de desempenho, trabalhando com carga, usuários virtuais, tempo de execução e análise de resultados.

**Tecnologias:**
- K6
- JMeter
- Testes de carga
- Métricas de performance

👉 [Acessar o projeto K6](https://github.com/priottomarcos7-coder/Exerc-cio-M22-EBAC-K6)

---

## 10. Inteligência Artificial aplicada a QA

### Testes com IA

Projeto demonstrando a utilização de Inteligência Artificial como apoio ao processo de Qualidade de Software.

Foram exploradas atividades como:

- Engenharia de Prompt
- Análise de requisitos
- Identificação de riscos
- Criação de cenários de teste
- Refinamento de prompts
- Revisão crítica dos resultados gerados pela IA

A proposta foi utilizar a IA como **ferramenta de apoio**, mantendo a análise e validação humana sobre os resultados.

👉 [Acessar o projeto](https://github.com/priottomarcos7-coder/testes-IA)

---

# Competências desenvolvidas

### Testes e qualidade
- Testes funcionais
- Testes de regressão
- Testes de integração
- Testes de API REST
- Testes end-to-end
- Testes unitários
- Testes mobile
- Testes de performance
- Análise de riscos
- Planejamento de testes
- BDD

### Automação
- Cypress
- Playwright
- JavaScript
- Jest
- Cucumber/Gherkin
- Appium
- WebdriverIO

### DevOps e ferramentas
- Jenkins
- GitHub Actions
- Docker
- Docker Compose
- Git
- GitHub

### Dados e análise
- SQL
- MongoDB
- DevTools
- Lighthouse
- WAVE
- Postman

### Performance
- K6
- JMeter

### Inteligência Artificial
- Engenharia de Prompt
- IA aplicada a testes
- Análise crítica de resultados gerados por IA

---

# O que este portfólio demonstra

Mais do que apresentar ferramentas, os projetos deste repositório demonstram minha evolução em diferentes etapas do processo de qualidade:

**Analisar → Planejar → Testar → Automatizar → Integrar → Avaliar resultados → Melhorar**

Busquei desenvolver não apenas conhecimento técnico, mas também capacidade de **análise, organização, resolução de problemas, adaptação a diferentes ferramentas e compreensão dos impactos da qualidade no produto**.

---

# Formação

🎓 **Engenharia de Qualidade de Software — EBAC**  
**Curso concluído**

🎓 **Administração — Ensino Superior**  
**Formação concluída**

---

# Tecnologias principais

**JavaScript • Cypress • Playwright • Jest • Cucumber/Gherkin • Appium • WebdriverIO • Postman • SQL • MongoDB • Docker • Jenkins • GitHub Actions • K6 • JMeter • Git • GitHub • DevTools • Lighthouse • WAVE • IA**

---

## Contato

**GitHub:** [priottomarcos7-coder](https://github.com/priottomarcos7-coder)
**LinkedIn:** [priottomarcos7-coder](https://www.linkedin.com/in/marcos-vinicius-priotto-qa/)

Este portfólio está em evolução e será atualizado conforme novos projetos, estudos e experiências profissionais forem desenvolvidos.

---
