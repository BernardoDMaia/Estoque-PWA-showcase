# Estoque PWA

Sistema de gestão de estoque, vendas e finanças desenvolvido para uma pequena empresa, com acesso pelo computador e pelo celular.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

**Status:** entregue ao cliente para utilização inicial.

## O projeto

A aplicação centraliza operações comerciais e financeiras em uma única interface, reduzindo a necessidade de controles separados. Foi desenvolvida como Progressive Web App (PWA), permitindo instalação em dispositivos compatíveis sem distribuição por lojas de aplicativos.

## Funcionalidades

| Módulo | Recursos |
| --- | --- |
| Produtos | Cadastro e histórico de preços |
| Estoque | Entradas, compras, perdas e controle de saldo |
| Vendas | Vendas à vista e a prazo |
| Financeiro | Dívidas, pagamentos, despesas e indicadores |
| Administração | Funcionários e permissões de acesso |

## Tecnologias

- **Frontend:** React, TypeScript e Vite.
- **Backend:** Python, Django e Django REST Framework.
- **Banco de dados:** PostgreSQL.
- **Infraestrutura:** Render e GitHub.

## Arquitetura

```mermaid
flowchart LR
    A[Computador / Celular] --> B[React / PWA]
    B -->|API REST| C[Django / DRF]
    C --> D[(PostgreSQL)]
```

[Conheça as decisões de arquitetura e implementação](docs/arquitetura.md).

## Desafios técnicos

- Consistência de estoque e operações financeiras por meio de transações.
- Tratamento de concorrência e conflitos de atualização.
- Autenticação, autorização e validação de regras no backend.
- Tratamento de falhas de rede sem duplicar operações de escrita por reenvio automático.
- Testes automatizados e procedimentos de backup e restauração.

## Demonstração

Capturas de tela com dados fictícios serão adicionadas em uma próxima atualização.

---

Este repositório apresenta o projeto para fins de portfólio. O código-fonte de produção e os dados do cliente permanecem privados.
