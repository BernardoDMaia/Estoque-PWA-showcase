# Processo de desenvolvimento

[Voltar ao README](../README.md)

## Contexto e objetivo

O projeto nasceu de uma necessidade real de uma pequena empresa do setor de alimentos: organizar produtos vendidos por peso, compras, processamento de mercadorias, estoque, vendas a prazo e despesas em uma única aplicação.

A escolha de uma PWA permitiu oferecer a mesma aplicação no computador e no celular, sem manter clientes nativos separados.

## Desenvolvimento assistido por IA

O desenvolvimento foi realizado com apoio do ChatGPT e do OpenAI Codex. A proposta não foi apenas gerar código, mas conduzir a implementação de forma incremental e compreender as decisões de engenharia.

| Etapa | Participação humana | Apoio da IA |
| --- | --- | --- |
| Requisitos | Definição dos fluxos e prioridades do negócio | Organização do escopo e discussão de alternativas |
| Arquitetura | Escolha e acompanhamento das tecnologias | Propostas de estrutura, APIs e modelagem |
| Implementação | Orientação das tarefas e revisão dos resultados | Geração e alteração de código, testes e documentação |
| Validação | Conferência dos fluxos e decisões sobre correções | Identificação de inconsistências e apoio a testes de regressão |
| Implantação | Configuração do ambiente, validação e entrega | Orientação operacional e preparação de ferramentas de manutenção |

## Exemplos concretos de revisão

### Concorrência em operações de estoque

A revisão identificou situações em que operações simultâneas poderiam comprometer a consistência do estoque. A solução envolveu transações e controle de concorrência no PostgreSQL, acompanhados de testes.

### Edição de despesas

Uma sequência de chamadas para atualizar linhas de uma despesa poderia deixar alterações parciais. O fluxo de edição de rascunhos foi consolidado em uma operação atômica, com controle de revisão para identificar conflitos entre atualizações.

### Falhas de conexão

Reenviar automaticamente uma operação de escrita após uma falha de rede pode duplicar uma venda ou outra movimentação. A interface passou a orientar o usuário sobre falhas de comunicação e resultados incertos, sem repetir automaticamente a escrita.

### Preparação para entrega

Foi criado um procedimento de inicialização do catálogo com prévia de alterações, confirmação explícita do destino e transação única para limpeza e importação. O procedimento foi validado localmente antes da execução autorizada no ambiente hospedado.

## Validação e limites

O projeto passou por testes automatizados, verificações de regressão, ensaio de restauração em banco de teste e revisão de segurança. O aplicativo foi instalado e experimentado em dispositivos compatíveis antes da entrega inicial.

A revisão de segurança não equivale a uma auditoria independente. Operações de negócio exigem conexão; a instalação como PWA não implica funcionamento offline completo. O acompanhamento operacional e os backups continuam importantes após a entrega.

## Aprendizados

- Traduzir necessidades de negócio em modelos, APIs e fluxos de interface.
- Diferenciar uma interface funcional de uma operação consistente no banco.
- Validar código gerado por IA com testes e análise de comportamento.
- Tratar implantação e recuperação de dados como partes do desenvolvimento, não apenas como tarefas finais.

O código de produção, os dados do cliente e os detalhes operacionais privados não fazem parte deste portfólio.
