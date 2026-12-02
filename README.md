# API Node.js

Projeto de estudos de desenvolvimento backend com Node.js, Express e PostgreSQL.

## Stack

- Node.js (versão 16 indicada no package.json; ambiente legado)
- Express
- PostgreSQL (pg e postgres)
- dotenv e CORS
- Docker e configuração de deploy Vercel

## Executar localmente

```bash
npm ci
npm start
```

Revise as configurações de banco e variáveis de ambiente em `index.js` antes de iniciar. Use um banco de desenvolvimento e nunca publique credenciais.

## Estrutura

- `index.js`: ponto de entrada da aplicação.
- `package.json`: dependências e scripts.
- `Dockerfile`: configuração de container.
- `vercel.json`: configuração de deploy.

## Status

Projeto de estudos. A versão de Node.js indicada está fora de suporte; uma atualização de runtime e dependências é recomendada. Não há suíte de testes configurada no package.json.
