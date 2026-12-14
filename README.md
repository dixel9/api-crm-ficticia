# API CRM Fictícia

API estática, só de leitura, com dados de CRM de um **banco fictício**. Foi criada para estudar extração, carga e modelagem de dados.

**Endereço:** https://dixel9.github.io/api-crm-ficticia/

> Todos os dados são fictícios. Os e-mails usam `example.com`, os telefones não existem e não há CPF, conta nem cartão. As taxas de abertura, clique e conversão são suposições, não dados de mercado.

## Como usar

1. Leia o catálogo em `v1/index.json` para saber quantas páginas cada recurso tem.
2. Busque as páginas em `v1/{recurso}/{pagina}.json`.

| Recurso | Conteúdo |
|---|---|
| `clientes` | Cadastro, renda, segmento e opt-in por canal |
| `produtos` | Crédito, investimento e seguro |
| `campanhas` | Campanhas por e-mail, push e WhatsApp |
| `envios` | Entrega, bounce, abertura, clique, unsubscribe e spam |
| `contratacoes` | Propostas geradas a partir dos cliques |

Formato de cada página:

```json
{
  "recurso": "envios",
  "pagina": 1,
  "total_paginas": 15,
  "total_registros": 364572,
  "dados": []
}
```

## Erros propositais

Para praticar o tratamento de dados, a origem tem cadastros duplicados, campos vazios, UF e telefone sem padrão, o mesmo canal escrito de formas diferentes e propostas repetidas.

## Limites

São arquivos servidos pelo GitHub Pages: não há autenticação, filtros nem gravação.
