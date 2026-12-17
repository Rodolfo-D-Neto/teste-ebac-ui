# Testes E2E – Loja EBAC 🧪

Testes automatizados de ponta a ponta (E2E) da **Loja EBAC**, um e-commerce de estudo, feitos com **Cypress** durante o curso de Engenharia de Qualidade de Software da EBAC.

## O que é testado

| Funcionalidade | Cenários |
|---|---|
| Login | Login com sucesso (direto, com massa de dados e com fixture), erro com usuário inválido e erro com senha inválida |
| Cadastro | Novo cadastro com e-mail gerado pelo Faker |
| Detalhes da conta | Edição dos dados do usuário logado |
| Produtos | Seleção na lista, busca, página do produto e adição ao carrinho com massa de dados |

## Boas práticas aplicadas

- **Page Objects** (`cypress/support/page-objects`) para reaproveitar ações da página de produtos
- **Comandos customizados** (`cypress/support/commands.js`), como `cy.login()`
- **Fixtures** para separar os dados de teste do código
- **Dados dinâmicos** com `@faker-js/faker`, evitando conflito de cadastros repetidos
- **Screenshots** automáticos após os testes de login

## Tecnologias

Cypress 13 · JavaScript · Faker · Node.js

## Como executar

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/Rodolfo-D-Neto/teste-ebac-ui.git
cd teste-ebac-ui
npm install

# Modo interativo
npx cypress open

# Modo headless (terminal)
npx cypress run
```

## Estrutura

```
cypress/
├── e2e/3-loja-ebac/      # Testes da loja (login, cadastro, conta, produtos)
├── fixtures/             # Dados de teste
└── support/
    ├── commands.js       # Comandos customizados
    └── page-objects/     # Page Objects
```

---

Feito por [Rodolfo](https://github.com/Rodolfo-D-Neto) · Curso de Engenharia de Qualidade de Software – EBAC
