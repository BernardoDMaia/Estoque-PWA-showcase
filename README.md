# Estoque PWA

**Gestão de estoque, vendas e finanças para pequenas empresas.**

Aplicação full-stack instalável no computador e no celular, desenvolvida para um cliente real e entregue para uso inicial.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8) ![Codex](https://img.shields.io/badge/AI--assisted-Codex-333333)

[English](README.en.md) · [Arquitetura](docs/arquitetura.md) · [Processo de desenvolvimento](docs/processo-de-desenvolvimento.md)

![Dashboard da aplicação com informações ocultadas](screenshots/dashboard.png)

## Contexto

O desafio era centralizar a gestão de mercadorias vendidas por peso, desde a compra e o processamento até a venda e o acompanhamento financeiro. A escolha de uma PWA permitiu oferecer uma interface única para desktop e dispositivos móveis.

## Funcionalidades

| Módulo | Recursos |
| --- | --- |
| Produtos | Catálogo e histórico de preços |
| Compras e estoque | Compras, processamento, entradas, saldo e perdas |
| Vendas | Vendas pagas e a prazo |
| Financeiro | Contas a receber, pagamentos, despesas e comparações por período |
| Administração | Dashboard, funcionários e permissões |

## Demonstração

As capturas ilustram a interface; informações comerciais e de identificação foram ocultadas para o portfólio.

| Catálogo | Estoque |
| --- | --- |
| ![Catálogo](screenshots/produtos.png) | ![Estoque](screenshots/estoque.png) |
| **Nova compra** | **Nova venda** |
| ![Compra](screenshots/nova-compra.png) | ![Venda](screenshots/nova-venda.png) |

**Visão financeira**

![Painel financeiro](screenshots/financas.png)

## Arquitetura

```mermaid
flowchart LR
    A[Computador ou celular] -->|HTTPS| B[React / PWA]
    B -->|API REST| C[Django / DRF]
    C --> D[(PostgreSQL)]
```

React, TypeScript e Vite no frontend; Python, Django e Django REST Framework no backend; PostgreSQL para persistência e Render para hospedagem. Operações de negócio exigem conexão.

[Detalhes da arquitetura](docs/arquitetura.md)

## Engenharia e desenvolvimento com IA

Desenvolvido com apoio do **ChatGPT e OpenAI Codex**. Conduzi a definição de requisitos, decisões técnicas, validação dos fluxos e implantação, utilizando IA para apoiar implementação, revisão e testes.

| Desafio | Solução |
| --- | --- |
| Concorrência no estoque | Transações e controle de concorrência |
| Atualizações parciais de despesas | Operação atômica e controle de revisão |
| Falhas de rede | Tratamento de resultado incerto sem reenvio automático de escritas |
| Preparação do banco | Prévia, confirmação de destino e importação transacional |

## Validação

Durante a preparação para entrega, a suíte de backend em SQLite reportou 318 testes, dos quais 26 foram ignorados por exigirem PostgreSQL. Em uma execução separada, 40 testes do módulo de produtos passaram no PostgreSQL temporário, incluindo rollback e preservação da conta administrativa. Também foram realizados ensaios de restauração em ambiente de teste.

Esses resultados são registros históricos do desenvolvimento, não uma certificação independente ou execução de CI deste showcase.

[Estudo de caso: processo, decisões e aprendizados](docs/processo-de-desenvolvimento.md)

---

**Autor:** [Bernardo Maia](https://github.com/BernardoDMaia)

Este repositório é uma apresentação de portfólio. O código de produção e os dados do cliente permanecem privados.
