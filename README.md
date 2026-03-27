# API Tests com Postman + Newman

Projeto de portfólio para demonstrar testes de API com Postman, execução em linha de comando com Newman e validações básicas de contrato.

## Objetivo
Demonstrar:
- Validação de status code
- Estrutura do payload
- Teste de listagem
- Teste de consulta unitária
- Teste de criação de recurso

## Stack
- Postman
- Newman
- JSONPlaceholder API

## Estrutura
```bash
collection.json
environment.json
package.json
```

## Como executar
```bash
npm install
npm test
```

## API utilizada
- `https://jsonplaceholder.typicode.com`

## Diferenciais para portfólio
- Coleção pronta para CI/CD
- Assertions reutilizáveis
- Exemplo de execução automatizada
- Fácil expansão para autenticação, CRUD completo e schema validation

## Próximos passos sugeridos
- Adicionar JSON Schema validation
- Gerar relatório HTML com Newman
- Integrar com GitHub Actions
- Criar environment para homologação e produção
