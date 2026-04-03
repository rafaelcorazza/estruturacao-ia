# Squad: Diagnóstico Comercial

**Semana:** 4 (Módulo Vendas) | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto
Análise técnica e comportamental do funil de vendas atual para identificar gargalos e oportunidades de melhoria antes de configurar o SDR IA.

## Ferramentas
- Claude/GPT — análise e geração do relatório
- Dados do CRM (se existir) — métricas do funil atual

## Input necessário
- [ ] Dados do funil atual: volume de leads/mês, taxa de conversão por etapa
- [ ] Script ou roteiro de vendas atual (se existir)
- [ ] Principais objeções que o time enfrenta
- [ ] Tempo médio do ciclo de venda
- [ ] Número de vendedores e perfil de cada um
- [ ] 3-5 conversas de venda recentes (pode ser resumo)

## Prompt base

```
Você é um consultor especializado em processos comerciais e funis de vendas para PMEs brasileiras.

CLIENTE: {NOME_CLIENTE}
PRODUTO/SERVIÇO: {PRODUTO_SERVICO}
TICKET MÉDIO: R${TICKET_MEDIO}
ICP: {RESUMO_ICP}

DADOS DO FUNIL ATUAL:
- Leads/mês: {LEADS_MES}
- Taxa de contato (lead → primeira conversa): {TAXA_CONTATO}%
- Taxa de qualificação (conversa → proposta): {TAXA_QUALIFICACAO}%
- Taxa de fechamento (proposta → venda): {TAXA_FECHAMENTO}%
- Ticket médio real: R${TICKET_MEDIO_REAL}
- Ciclo médio de venda: {CICLO_VENDA} dias

OBJEÇÕES MAIS COMUNS:
{LISTA_OBJECOES}

GERE:

## 1. DIAGNÓSTICO DO FUNIL
Para cada etapa, analise:
- Taxa atual vs. benchmark do setor
- Principal gargalo identificado
- Causa raiz mais provável

## 2. MAPA DE OBJEÇÕES
Para cada objeção listada:
- Tipo (preço / urgência / autoridade / confiança / necessidade)
- Momento em que aparece no funil
- Resposta recomendada (script curto)
- Como o SDR IA deve tratar preventivamente

## 3. PLANO DE AÇÃO COMERCIAL
5 ações priorizadas por impacto esperado, com:
- Ação específica
- Responsável (vendedor / SDR IA / gestor)
- Prazo de implementação
- Como medir resultado

## 4. CRITÉRIOS DE QUALIFICAÇÃO (para calibrar o SDR IA)
Defina o que é um lead 4-5★ para este negócio:
- 5★: [critérios específicos]
- 4★: [critérios]
- 3★: [critérios]
- 1-2★: [critérios — vai para nutrição]

## 5. SLA DE ATENDIMENTO RECOMENDADO
Tempo máximo de resposta por score:
- Lead 5★: X minutos
- Lead 4★: X horas
- Lead 3★: X horas (régua automática)
```

## Output esperado
- Relatório de Diagnóstico Comercial (PDF)
- Mapa de objeções com respostas
- Critérios de qualificação 1-5★ definidos
- Plano de ação com 5 prioridades

## Quality Gate
- [ ] Gargalo principal do funil identificado com dado (não suposição)
- [ ] Critérios de qualificação são específicos e mensuráveis
- [ ] SLA definido e acordado com o cliente
- [ ] Plano de ação tem responsável e prazo para cada item
