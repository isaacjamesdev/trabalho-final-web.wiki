## 1. Introdução

Esse documento tem como finalidade apresentar as políticas do projeto para controle de gerência de configuração e mudanças.

## 2. Plano de Gestão de Configuração

### 2.1 Ferramentas

O projeto utilizou as seguintes ferramentas - que compõe o ambiente de desenvolvimento - e suas versões:

|Ferramenta|Versão|Descrição|
|----------|------|---------|
|Javascript    |ES6   | Linguagem de programação utilizada no projeto |
|Node.js    |8   | Interpretador de código JS para back-end |
|Git       |2.17.1 | Sistema de controle de versão |
|Express    |4 | Framework para o desenvolvimento de aplicações WEB e APIs |
|MongoDB    |4.0.8 | Sistema de banco de dados NoSQL |
|GitHub    | - | Sistema de controle de mudanças |

## 3. Política de gestão de configuração

### 3.1. Níveis de controle de configuração
O projeto irá utilizar três níveis de controle de configuração, sendo eles:

|Nível|Descrição|
|----------|------|
|Monitorada|A mudança somente será feita a partir de uma política estabelecida para a configuração|
|Comunicada|A alteração pode ser feita por qualquer membro do grupo mediante a comunicação para os outros integrantes|

### 3.1.1. Definição de nível para as configurações
|Configuração|Nível|
|----------|------|
|Ambiente de desenvolvimento, Escopo do Projeto E Cronograma|Monitorada|
|Código|Comunicada|

## 4. Itens de configuração
Basicamente todos os arquivos de código-fonte, documentação, imagens, menos o que está inserido no .gitignore.
## 5. Estrutura do Repositório

```bash
|-- Gerência
    |-- .gitignore
    |-- Procfile
    |-- README.md
    |-- index.js
    |-- package-lock.json
    |-- package.json
    |-- app
    |   |-- api
    |   |   |-- auth.js
    |   |   |-- cart.js
    |   |   |-- checkout.js
    |   |   |-- product.js
    |   |   |-- user.js
    |   |   |-- view.js
    |   |-- models
    |   |   |-- cart.js
    |   |   |-- product.js
    |   |   |-- user.js
    |   |-- routes
    |       |-- auth.js
    |       |-- checkout.js
    |       |-- product.js
    |       |-- user.js
    |-- config
    |   |-- custom-express.js
    |   |-- database.js
    |-- public
        |-- cart.ejs
        |-- checkout.ejs
        |-- home.ejs
        |-- payment.ejs
        |-- product-details.ejs
        |-- profile.ejs
        |-- register-product.ejs
        |-- sign-in.ejs
        |-- sign-up.ejs
        |-- css
        |   |-- cadastro.css
        |   |-- carousel.css
        |   |-- estilo1.css
        |   |-- header.css
        |   |-- home.css
        |   |-- login.css
        |   |-- nav.css
        |   |-- produto.css
        |   |-- register.css
        |   |-- rodape.css
        |   |-- sing-up.css
        |-- img
        |   |-- yccc3f4vcwsxyj6eydy2.jpg
        |-- js
        |   |-- checkout.js
        |   |-- jquery.js
        |   |-- paginainicial.js
        |-- partials
            |-- carousel.ejs
            |-- footer.ejsgit 
            |-- head.ejs
            |-- header.ejs
            |-- nav.ejs

```

## 6. Controle de mudanças
O controle de mudanças se dará à partir de issues criadas e assinaladas para os respectivos profissionais que trabalharão naquela tarefa. Será criada uma branch para a tarefa. Após a finalização, o profissional deverá realizar um merge request para a branch master, que deverá ser revisada por pelo menos dois outros desenvolvedores e aprovada/reprovada pelo responsável pelo projeto. Todos na equipe possuem permissão de leitura e escrita dos itens de configuração.

## 7. Ferramentas CASE
Controle de mudanças: GitHub.
Controle de versão: Git

## 8. Treinamento e Recursos
Serão realizados treinamentos e incentivos a pesquisa, visando maior produtividade no desenvolvimento do produto.
