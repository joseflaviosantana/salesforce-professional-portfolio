# P01 — Commercial CRM Studio

**Status:** planejado — não implementado
**Cenário:** Atlas Distribution, empresa fictícia de distribuição

## Problema empresarial

A equipe comercial da Atlas Distribution acompanha clientes e oportunidades por meios dispersos. Isso dificulta manter informações consistentes, entender em que etapa cada negociação está e priorizar acompanhamentos. A proposta é especificar um fluxo comercial centralizado no Salesforce, com visibilidade adequada para a equipe e sua liderança.

## Objetivo

Definir uma base de CRM comercial que permita registrar e acompanhar clientes e oportunidades com etapas claras, responsabilidades identificáveis e informações úteis para a tomada de decisão.

## Requisitos

### Funcionais

- Registrar e consultar contas e contatos relacionados.
- Criar oportunidades associadas a uma conta, com responsável, valor, data prevista de fechamento e etapa.
- Permitir acompanhar a progressão de uma oportunidade por etapas comerciais definidas.
- Registrar atividades de acompanhamento relacionadas a contas, contatos ou oportunidades.
- Disponibilizar à liderança uma visão consolidada das oportunidades por etapa, responsável e período previsto de fechamento.

### Não funcionais

- Restringir a visibilidade e a edição de dados conforme a função do usuário.
- Manter os registros compreensíveis e consistentes, com campos e etapas documentados.
- Usar exclusivamente dados fictícios ou devidamente autorizados em demonstrações e evidências.

## Escopo inicial

**Incluído na proposta:** estruturação do processo de oportunidades; relacionamento entre contas, contatos e oportunidades; acompanhamento de atividades; visão gerencial do pipeline; documentação e validação do comportamento definido.

**Fora do escopo inicial:** integrações com sistemas externos, migração de dados reais, automações complexas, previsão avançada, configuração de produção e qualquer deploy. Esses itens exigem avaliação e autorização próprias.

Esta especificação não significa que objetos, automações, relatórios ou aplicativos Salesforce já tenham sido criados.

## Critérios de aceitação

1. Uma oportunidade pode ser associada a uma conta e apresentar responsável, valor, etapa e data prevista de fechamento.
2. Ao abrir uma oportunidade de demonstração previamente identificada, um usuário autorizado visualiza sua etapa atual e as atividades relacionadas, incluindo assunto, situação e data prevista quando aplicáveis. Antes do teste, são registrados a oportunidade e os resultados esperados para esses campos.
3. Considerando uma data de referência explicitamente registrada antes do teste, um gestor autorizado consulta as oportunidades com fechamento previsto para o mês correspondente e as distingue por etapa e responsável. O teste usa dados fictícios conhecidos e compara a quantidade e os valores exibidos com os registros de origem.
4. O teste define dois usuários de demonstração — um vendedor e um gestor — e pelo menos duas oportunidades pertencentes a vendedores distintos. A matriz mínima de acesso esperada é:

   | Ator | Registro | Acesso esperado |
   |---|---|---|
   | Vendedor de demonstração | Sua oportunidade autorizada | Consultar e editar |
   | Vendedor de demonstração | Oportunidade restrita de outro vendedor | Não consultar nem editar |
   | Gestor de demonstração | Oportunidades da equipe | Consultar |

   Permissões administrativas necessárias ao ambiente devem ser documentadas separadamente e não podem ser confundidas com o comportamento dos usuários comuns. A implementação deverá confirmar a viabilidade dessa matriz no ambiente Salesforce. Se não for possível garantir os cenários com segurança, o impedimento e um ajuste proposto serão registrados antes da implementação, sem alegar aprovação.
5. A documentação descreve o processo, os campos relevantes, as permissões e as limitações da solução.
6. As evidências de validação correspondem a testes ou demonstrações realmente executados e não contêm dados pessoais ou empresariais não autorizados.

## Direção de implementação

A implementação deverá confirmar os requisitos e o modelo de acesso antes de selecionar componentes Salesforce. Se Salesforce DX for adotado, a estrutura de metadados seguirá as convenções da plataforma; nenhum projeto DX ou recurso Salesforce faz parte desta especificação inicial.
