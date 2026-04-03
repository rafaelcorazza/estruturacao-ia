# Squad: Diagnóstico de Mídia Paga

**Semana:** 2 | **Responsável:** Consultor IA | **Tempo estimado:** 3h

## Contexto

Este squad analisa a conta de mídia paga do cliente (Meta Ads e/ou Google Ads), identifica onde o dinheiro está sendo perdido, e gera um plano de ação prioritário. Se o cliente não investe em mídia ainda, o squad produz o plano de lançamento de mídia alinhado ao ICP e ao posicionamento.

## Ferramentas
- Meta Ads Manager — exportação de dados
- Google Ads — exportação de dados
- Claude/GPT — análise dos dados e recomendações

## Input necessário
- [ ] Acesso ao Meta Ads Manager (ou exportação dos últimos 90 dias)
- [ ] Acesso ao Google Ads (ou exportação dos últimos 90 dias) — se aplicável
- [ ] ICP e Persona concluídos
- [ ] Posicionamento concluído (s2-posicionamento)
- [ ] Budget atual mensal em mídia

## Prompt base

```
Você é um especialista em mídia paga com foco em performance para PMEs. Analise os dados de mídia paga de {NOME_CLIENTE} ({SEGMENTO}) e produza um diagnóstico completo.

DADOS DE MÍDIA PAGA (últimos 90 dias):
{DADOS_META_ADS}
{DADOS_GOOGLE_ADS}

ICP: {RESUMO_ICP}
BUDGET ATUAL: R${BUDGET_MENSAL}/mês
OBJETIVO: {OBJETIVO_MIDIA} (leads / vendas / tráfego)

ANALISE E PRODUZA:

## 1. MÉTRICAS ATUAIS vs. BENCHMARKS
Para cada métrica, compare com benchmark do setor {SEGMENTO}:
- CPL (Custo por Lead): atual R$___ vs. benchmark R$___
- CTR (Taxa de Clique): atual ___% vs. benchmark ___%
- Taxa de conversão LP: atual ___% vs. benchmark ___%
- ROAS (se e-commerce): atual ___ vs. benchmark ___
- CPC médio: atual R$___ vs. benchmark R$___

## 2. DIAGNÓSTICO POR DIMENSÃO
### Estrutura de conta
- Organização de campanhas e conjuntos: adequada ou fragmentada?
- Estratégia de segmentação: está atingindo o ICP?
- Budget allocation entre campanhas: está bem distribuído?

### Criativos
- Quais estão performando e quais estão drenando budget?
- Há teste A/B ativo?
- Frequência média: está causando fadiga?

### Páginas de destino
- Landing pages usadas são coerentes com os anúncios?
- Taxa de rejeição estimada está alta?

### Público
- Audiences usadas: broad, interest, lookalike ou retargeting?
- Há sobreposição de públicos entre campanhas?

## 3. TOP 3 PROBLEMAS CRÍTICOS
Os 3 problemas que mais estão desperdiçando budget agora, em ordem de impacto.

## 4. PLANO DE AÇÃO (30 dias)
Para cada problema identificado:
| Ação | Prioridade | Impacto esperado | Responsável |
|---|---|---|---|

## 5. META REALISTA (próximos 90 dias)
Com as ações implementadas, qual seria o CPL/ROAS esperado?
Justifique com base nos dados e benchmark.
```

## Output esperado
- Diagnóstico de mídia (Markdown → PDF)
- Tabela de métricas atuais vs. benchmarks
- Top 3 problemas com plano de ação
- Meta realista para 90 dias

## Quality Gate
- [ ] Benchmarks são do setor correto (não genéricos)
- [ ] Problemas são específicos com dado que os comprova
- [ ] Plano de ação tem prioridade clara e responsável definido
- [ ] Meta de 90 dias é realista (não otimista demais)
- [ ] Revisado pelo consultor antes de apresentar
