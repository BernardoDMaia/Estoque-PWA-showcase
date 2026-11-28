# Estoque PWA

**Gestão de estoque, vendas e finanças para pequenas empresas.**

Aplicação full-stack desenvolvida para atender a uma necessidade real de negócio, com interface responsiva, instalação como PWA e persistência em PostgreSQL.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8) ![Codex](https://img.shields.io/badge/AI--assisted-Codex-333333)

**Status:** implantado e entregue ao cliente para uso inicial.

[Arquitetura](docs/arquitetura.md) · [Processo de desenvolvimento](docs/processo-de-desenvolvimento.md)

## O problema

Centralizar a gestão de mercadorias comercializadas por peso, desde a compra e o processamento até a venda, incluindo o controle de valores a receber e despesas. A solução precisava funcionar no computador e no celular sem exigir dois aplicativos independentes.

## Funcionalidades

| Módulo | Recursos |
| --- | --- |
| Dashboard | Indicadores, pendências e ações rápidas |
| Produtos | Catálogo e histórico de preços |
| Compras e estoque | Registro de compras, processamento, saldo e perdas |
| Vendas | Vendas pagas e a prazo |
| Financeiro | Dívidas, pagamentos, despesas, filtros por período e comparações |
| Administração | Funcionários, autenticação e permissões |

## Arquitetura

```mermaid
flowchart LR
    A[Computador ou celular] --> B[React / PWA]
    B -->|API REST| C[Django / DRF]
    C --> D[(PostgreSQL)]
```

**Frontend:** React, TypeScript e Vite. **Backend:** Python, Django e Django REST Framework. **Infraestrutura:** Render e GitHub.

A PWA permite instalação em dispositivos compatíveis. As operações de negócio exigem conexão com o servidor.

## Desenvolvimento com inteligência artificial

O projeto foi desenvolvido com apoio do **ChatGPT e do OpenAI Codex**, em um processo iterativo de definição de requisitos, implementação, revisão, testes e implantação.

A IA auxiliou na escrita e revisão de código, na elaboração de testes e na investigação de falhas. As decisões de escopo, a avaliação das soluções e a validação para entrega permaneceram sob responsabilidade humana.

Mais do que acelerar a implementação, o objetivo foi compreender as escolhas técnicas e avaliar o comportamento do sistema em condições reais.

## Desafios de engenharia

- **Integridade e concorrência:** transações para operações de estoque e finanças; detecção de conflitos na edição de despesas.
- **Confiabilidade:** tratamento de falhas de rede sem reenvio automático de escritas.
- **Segurança:** autorização no backend e revisão de riscos antes da entrega.
- **Operação:** testes automatizados, ensaio de restauração de backup e preparação controlada do catálogo inicial.

[Leia o estudo de caso com exemplos concretos e limitações](docs/processo-de-desenvolvimento.md).

## Demonstração

A interface inclui painel operacional, catálogo, formulários de compras e vendas, controle de estoque e visão financeira. As capturas de tela serão publicadas somente em versões revisadas para preservar a confidencialidade do cliente.

---

Este é um repositório de portfólio. O código-fonte de produção e os dados do cliente permanecem privados.
