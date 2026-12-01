# Gestão de Atividades

## Rodar no computador
    npm install
    npm run dev          # http://localhost:3000

## Publicar na Vercel pelo GitHub
1. Envie esta pasta para um repositório no GitHub (mantenha o `package-lock.json`).
2. Em vercel.com: Add New > Project > importe o repositório.
3. Framework Preset: Other. Os comandos já vêm do `vercel.json`. Clique em Deploy.

## Publicar pela linha de comando
    npx vercel           # versão de teste
    npx vercel --prod    # produção

## Limitações nesta hospedagem
- Os dados ficam no `localStorage` de cada navegador. Não são compartilhados entre pessoas ou computadores.
- Não há login: qualquer pessoa com o endereço usa o app (com os próprios dados) e pode alternar entre gestor e funcionário.
- O assistente de IA não funciona; o "modelo padrão" de planejamento funciona.
- Anexos são apenas links.
- Não há envio automático de e-mail.
- Faça backups em Configurações > Exportar backup.

Para uso em equipe é preciso adicionar autenticação, banco de dados e uma API.

## Dependências
`xlsx@0.18.5` (última versão no registro npm) tem alertas de segurança conhecidos no `npm audit`,
ligados à leitura de planilhas. Este app só gera planilhas.
