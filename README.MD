# Mensageiro Local — MVC

## Sobre o projeto

Este projeto é uma refatoração do Mensageiro Local da Sprint 06, utilizando a arquitetura MVC (Model, View e Controller).

O objetivo foi organizar melhor o código, separando as responsabilidades de cada parte do sistema, sem adicionar novas funcionalidades ou alterar as regras de funcionamento.

## Tecnologias utilizadas

- Node.js
- Express
- JavaScript
- JSON

## Como executar o projeto

1. Abra a pasta do projeto no VS Code.
2. Abra o terminal.
3. Instale as dependências:

```bash
npm install
```

4. Inicie o servidor:

```bash
npm start
```

5. Acesse no navegador:

http://localhost:3000

## Organização das pastas

- **controllers/**: recebe as requisições, valida os dados e envia as respostas.
- **models/**: responsável pela leitura, gravação, criação, busca e contagem das mensagens.
- **routes/**: organiza os caminhos e métodos HTTP do sistema.
- **views/**: contém os arquivos da interface, como HTML, CSS e JavaScript.
- **data/**: armazena as mensagens no arquivo JSON.
- **server.js**: configura o servidor e conecta as partes do projeto.

## Refatorações realizadas

- O código de armazenamento das mensagens foi transferido para o Model.
- A pasta `public` foi reorganizada como `views`.
- As funções de resposta foram separadas em Controllers.
- As rotas foram organizadas utilizando o `Router()` do Express.
- O arquivo `server.js` foi ajustado para conectar todas as camadas do MVC.

## Observação

O projeto utiliza um arquivo JSON para armazenar as mensagens localmente. Não possui autenticação, portanto, não devem ser utilizados dados pessoais reais nem exposto o servidor publicamente.