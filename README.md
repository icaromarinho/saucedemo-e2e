# Saucedemo — Automação de Testes E2E com Cypress

![CI](https://github.com/icaromarinho/saucedemo-e2e/actions/workflows/ci.yml/badge.svg)

Este repositório contém uma coleção de testes automatizados desenvolvidos com **Cypress**, cobrindo fluxos críticos e cenários negativos da aplicação [SauceDemo](https://www.saucedemo.com/).

## ✅ Testes já implementados

- **Login**: valida autenticação com credenciais válidas e inválidas.
- **Fluxo de compras**: adiciona produtos ao carrinho, valida cálculos de subtotal, taxa, total final e conclui a compra.
- **Logout**: garante que o usuário retorna para a página de login após sair da aplicação.
- **Checkout sem dados obrigatórios**: valida mensagem de erro ao tentar prosseguir com o fluxo de compra sem preencher campos obrigatórios.

## 🧩 Boas práticas aplicadas

Durante o desenvolvimento dos testes, foram utilizadas técnicas e recursos que garantem organização, reutilização de código e qualidade na automação:

- **Uso de `beforeEach`**: para reaproveitar código comum entre os testes e reduzir duplicação.
- **Massa de testes externa**: importação de arquivos `.json` para simular diferentes cenários de forma organizada e flexível.
- **Validações completas**: checagem de mensagens de erro, URLs e elementos da interface para assegurar consistência nos fluxos.
- **Estrutura modular**: cada arquivo de teste cobre um fluxo ou cenário específico, facilitando manutenção e evolução.
- **Evidências automáticas**: geração de vídeos e screenshots durante a execução dos testes, permitindo análise detalhada e documentação dos resultados.
- **Integração contínua (CI/CD)**: pipeline configurado no GitHub Actions para rodar os testes automaticamente a cada push, garantindo feedback rápido sobre a qualidade do código.

## 🛠️ Tecnologias utilizadas

- [Cypress](https://www.cypress.io/)
- JavaScript
- GitHub Actions (CI/CD)

## 📂 Estrutura

Os testes estão organizados na pasta `cypress/e2e`, cada arquivo cobrindo um fluxo ou cenário específico.

O pipeline de CI/CD está configurado na pasta `.github/workflows`, com o arquivo `ci.yml` responsável por executar os testes automaticamente em cada push.

## ▶️ Como executar

**1**. Clone este repositório:

    git clone https://github.com/icaromarinho/saucedemo-e2e.git

**2**. Entre na pasta do projeto:

    cd saucedemo-e2e

**3**. Instale todas as dependências listadas no **package.json**:

    npm install

**4**. Configure a variável de ambiente `validPassword`, conforme explicado na seção [Configuração da variável de ambiente](#-configuração-da-variável-de-ambiente).

**5**. Execute os testes com a interface do Cypress:

    npx cypress open

**6**. (Opcional) Para executar todos os testes em modo headless (sem interface gráfica) e gerar vídeos com as evidências automaticamente:

    npx cypress run

## 🔐 Configuração da variável de ambiente

O projeto utiliza a variável de ambiente `validPassword` para armazenar a senha utilizada nos testes de login.

Para evitar a exposição de credenciais no código-fonte e no GitHub, essa informação não é armazenada diretamente nos arquivos de teste nem versionada no repositório.

Para configurar a variável no seu computador, siga os passos abaixo:

**1**. Na raiz do projeto, crie um arquivo chamado `cypress.env.json`.

**2**. Dentro desse arquivo, adicione a variável `validPassword`:

    {
      "validPassword": "secret_sauce"
    }

A senha `secret_sauce` é a credencial pública disponibilizada pelo SauceDemo para o usuário de demonstração `standard_user`.

**3**. Salve o arquivo. O Cypress utilizará essa configuração automaticamente durante a execução dos testes.

**Importante:** o arquivo `cypress.env.json` está incluído no `.gitignore` para impedir que seja enviado ao GitHub. Não remova essa proteção nem compartilhe esse arquivo com suas credenciais.

Em aplicações reais, nas quais a senha não é pública, utilize a credencial fornecida pelo responsável pelo ambiente de testes. O procedimento de configuração permanece o mesmo: armazene o valor localmente no arquivo `cypress.env.json`, sem incluí-lo no repositório.

## 🔄 Integração Contínua (CI/CD)

Este projeto utiliza GitHub Actions para executar os testes de forma automática em cada push.

O pipeline está configurado para:

- Fazer checkout do código.
- Instalar dependências com cache.
- Executar todos os testes Cypress.
- Armazenar **screenshots** como artefatos em caso de falhas.
- Armazenar **vídeos** das execuções como artefatos.

A senha utilizada no ambiente de integração contínua é disponibilizada por meio de um **GitHub Actions Secret**, mantendo as credenciais fora do código-fonte.

## 📢 Observação

Os vídeos gerados automaticamente em modo headless permitem revisar a execução completa dos testes, facilitando a análise e documentação dos resultados.