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

### 2.2 Itens de configuração

Os itens de configuração serão todos os arquivos de código-fonte, documentação, imagens, excluindo-se os arquivos de bibliotecas, variáveis de ambiente e possíveis logs.

### 2.3 Estrutura do diretório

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

### 2.4 Fluxo do controle de mudanças

O controle de mudanças se dará à partir das seguintes atividades:
1. Criação de issues quanto ao que deve ser implementado ou corrigido no sistema.
2. Atribuir as issues para os respectivos profissionais que trabalharão em determinada tarefa.
3. Será criada uma branch para a tarefa.
4. Após a finalização, o profissional deverá realizar um merge request para a branch `dev`, que deverá ser revisada por pelo menos dois outros desenvolvedores e aprovada/reprovada pelo responsável pelo projeto.
5. Ao final de cada sprint, o produto funcional da branch `dev` é integrado à branch `master` e enviado para o cliente.  

**Todos na equipe possuem permissão de leitura e escrita dos itens de configuração.**  

O fluxo de trabalho pode ser melhor entendido com o exemplo abaixo:
![fluxo de trabalho do git](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time05-SalasFGA/img/politicadebranches.png)

### 2.5 Versões construídas e identificações

Para este projeto, foi construída até o momento uma versão funcional, como parte da entrega do trabalho.

|Versão|Data|Descrição|
|------|------|---------|
| 1.0 | 16/12/2018 | Entrega da versão final do projeto |

As versões construídas serão identificadas seguindo o padrão X.Y, onde:
* X: Adição de feature
* Y: Correção de bug/adição de melhorias.

### 2.6 Itens da versão de entrega

As versões de entrega conterão os arquivos do projeto (_source-code_), excluindo-se os arquivos referentes às bibliotecas, arquivos de configurações da IDE utilizada, arquivos .venv, logs etc.

### 2.7 Ferramentas CASE
Controle de mudanças: GitHub.
Controle de versão: Git.

## 3. Políticas de gestão de configuração

### 3.1. Níveis de controle de configuração
O projeto irá utilizar três níveis de controle de configuração, sendo eles:

|Nível|Descrição|
|----------|------|
|Monitorada|A mudança somente será feita a partir de uma política estabelecida para a configuração|
|Comunicada|A alteração pode ser feita por qualquer membro do grupo mediante a comunicação para os outros integrantes|

### 3.1.1. Definição de nível para as configurações
|Configuração|Nível|
|----------|------|
|Ambiente de desenvolvimento, Escopo do Projeto e Cronograma |Monitorada |
|Código|Comunicada|

## 4. Treinamento e Recursos
Serão realizados treinamentos e incentivos a pesquisa, visando maior produtividade no desenvolvimento do produto.
