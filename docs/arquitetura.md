# Arquitetura

[Voltar ao README](../README.md)

## Visão geral

```mermaid
flowchart LR
    U[Computador ou celular] -->|HTTPS| F[React / PWA]
    F -->|API REST| B[Django / DRF]
    B --> D[(PostgreSQL)]
```

| Camada | Responsabilidade |
| --- | --- |
| React + TypeScript | Interface responsiva e formulários |
| Django REST Framework | API, validação e autorização |
| Django ORM | Persistência e transações |
| PostgreSQL | Dados operacionais e financeiros |
| Render | Hospedagem |

## Decisões técnicas

- **Integridade:** operações relacionadas ao estoque e às finanças utilizam transações para evitar alterações parciais.
- **Concorrência:** controle de alterações simultâneas, incluindo revisão de rascunhos de despesas.
- **Segurança:** autenticação e permissões por funcionário, com validação no backend.
- **Conectividade:** tratamento de falhas de rede sem reenvio automático de escritas.
- **PWA:** instalação em dispositivos compatíveis; operações de negócio exigem conexão.

## Qualidade e operação

O desenvolvimento incluiu testes automatizados, revisão de segurança e ensaios de backup e restauração em ambiente de teste. A aplicação foi entregue para uso inicial.

Este documento apresenta uma visão de alto nível, sem detalhes privados da infraestrutura ou dados do cliente.
