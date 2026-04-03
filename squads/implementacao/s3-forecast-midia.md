# Squad: Forecast de Mídia

**Semana:** 3 | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto

Este squad produz o planejamento de mídia para os próximos 3 meses: budget recomendado, distribuição por plataforma, metas de resultado e cronograma de otimização. O forecast é baseado em benchmarks do setor e nos dados coletados no diagnóstico de mídia (Semana 2).

## Ferramentas
- Claude/GPT — análise e modelagem
- Google Sheets — planilha de forecast
- Dados do diagnóstico de mídia (s2-diagnostico-midia)

## Input necessário
- [ ] Diagnóstico de mídia concluído (s2-diagnostico-midia)
- [ ] Budget disponível mensal para mídia paga
- [ ] Objetivo de negócio (número de leads / vendas / faturamento)
- [ ] Ticket médio do produto/serviço
- [ ] Taxa de conversão atual (lead → venda)
- [ ] ICP e posicionamento concluídos

## Prompt base

```
Você é um especialista em planejamento de mídia paga para PMEs. Crie o forecast de mídia para {NOME_CLIENTE} ({SEGMENTO}).

DADOS BASE:
- Budget mensal disponível: R${BUDGET_MENSAL}
- Objetivo: gerar {META_LEADS} leads/mês OU {META_VENDAS} vendas/mês
- Ticket médio: R${TICKET_MEDIO}
- Taxa de conversão lead → venda atual: {TAXA_CONVERSAO}%
- CPL atual (se tiver histórico): R${CPL_ATUAL}
- Benchmarks do setor: {BENCHMARKS_SETOR}

PRODUZA:

## 1. MODELAGEM FINANCEIRA
Com base nos dados acima, calcule:

| Métrica | Mês 1 (ramp-up) | Mês 2 | Mês 3 |
|---|---|---|---|
| Budget investido | R$ | R$ | R$ |
| CPL estimado | R$ | R$ | R$ |
| Leads gerados | | | |
| Taxa de conversão | % | % | % |
| Vendas fechadas | | | |
| Faturamento gerado | R$ | R$ | R$ |
| ROAS | | | |

Premissas utilizadas: [liste todas as premissas]

## 2. DISTRIBUIÇÃO DE BUDGET POR PLATAFORMA
Justifique cada alocação com base no ICP e no setor:

| Plataforma | % do budget | R$/mês | Objetivo |
|---|---|---|---|
| Meta Ads (awareness + conversão) | % | R$ | |
| Google Ads (search) | % | R$ | |
| Google Display/YouTube | % | R$ | |
| Reserva para testes A/B | % | R$ | |

## 3. DISTRIBUIÇÃO POR FASE DO FUNIL
| Fase | % do budget | Objetivo |
|---|---|---|
| Topo (consciência) | % | |
| Meio (consideração) | % | |
| Fundo (conversão) | % | |
| Remarketing | % | |

## 4. CRONOGRAMA DE 90 DIAS
### Mês 1 — Ramp-up
- Semana 1-2: [ações de configuração e primeiros anúncios]
- Semana 3-4: [primeiras otimizações com base em dados]
- Meta do mês: CPL < R$___ | ___ leads

### Mês 2 — Otimização
- Foco: [o que otimizar com base nos dados do Mês 1]
- Meta do mês: CPL < R$___ | ___ leads

### Mês 3 — Escala
- Foco: [dobrar nos melhores anúncios, eliminar os piores]
- Meta do mês: CPL < R$___ | ___ leads

## 5. ALERTAS E CRITÉRIOS DE PAUSA
Defina os limites que acionam revisão imediata:
- Pausar campanha se CPL > R$___
- Pausar criativo se CTR < ___%
- Escalar budget se ROAS > ___

## 6. DISCLAIMER
Liste as variáveis que podem impactar o forecast (sazonalidade, qualidade dos criativos, aprovação dos anúncios, velocidade de implementação das otimizações).
```

## Output esperado
- Planilha de forecast (Google Sheets) com modelagem financeira
- PDF com planejamento e cronograma de 90 dias
- Critérios de alerta e pausa documentados

## Quality Gate
- [ ] Modelagem usa premissas explícitas (não números mágicos)
- [ ] Distribuição de budget é justificada pelo ICP
- [ ] Cronograma tem marcos claros por semana
- [ ] Disclaimer honesto sobre variáveis de risco
- [ ] Validado com o gestor de mídia antes de apresentar ao cliente
