# Squad: Diagnóstico de CRO (Conversion Rate Optimization)

**Semana:** 2 | **Responsável:** Consultor IA | **Tempo estimado:** 2,5h

## Contexto

Este squad analisa o site ou landing page do cliente sob a ótica de conversão: onde os visitantes estão saindo, o que está impedindo o clique no CTA, e quais mudanças têm maior impacto. O output inclui um wireframe de melhorias para a nova LP da Semana 3.

## Ferramentas
- Claude/GPT — análise de copy e estrutura
- PageSpeed Insights — velocidade e Core Web Vitals
- Hotjar ou Microsoft Clarity (se o cliente tiver) — dados de comportamento
- Claude Vision — análise visual da página

## Input necessário
- [ ] URL do site / landing page do cliente
- [ ] Print da página acima e abaixo da dobra (mobile e desktop)
- [ ] Taxa de conversão atual (se disponível)
- [ ] Dados do Google Analytics: bounce rate, tempo na página, páginas de saída
- [ ] ICP e Persona concluídos
- [ ] PUV e posicionamento concluídos

## Prompt base

```
Você é um especialista em CRO (Conversion Rate Optimization) com experiência em PMEs brasileiras. Analise a página de {NOME_CLIENTE} ({SEGMENTO}) e produza um diagnóstico completo.

URL: {URL_SITE}
TAXA DE CONVERSÃO ATUAL: {TAXA_CONVERSAO}%
BOUNCE RATE: {BOUNCE_RATE}%
TEMPO MÉDIO NA PÁGINA: {TEMPO_MEDIO}
ICP: {RESUMO_ICP}
PUV: {PUV}
OBJETIVO DA PÁGINA: {OBJETIVO_PAGINA}

[PRINTS DA PÁGINA ANEXADOS]

ANALISE E PRODUZA:

## 1. DIAGNÓSTICO TÉCNICO
- PageSpeed Score (mobile / desktop): ___/100
- LCP (Largest Contentful Paint): ___ seg
- CLS (Cumulative Layout Shift): ___
- Problemas críticos de velocidade:

## 2. AUDITORIA DE COPY
### Above the fold (hero)
- Proposta de valor está clara em menos de 5 segundos? [Sim/Não + justificativa]
- Headline responde "o que é + para quem + qual benefício"? [Sim/Não]
- CTA está visível sem rolar? [Sim/Não]
- O que um visitante do ICP pensa ao chegar na página?

### Estrutura da página
Percorra a página seção a seção:
| Seção | Existe? | Avaliação | Problema principal |
|---|---|---|---|
| Hero com PUV | | | |
| Problema/dor | | | |
| Solução | | | |
| Como funciona | | | |
| Prova social | | | |
| FAQ | | | |
| CTA final | | | |

## 3. ANÁLISE DE CONFIANÇA
- Há sinais de confiança (CNPJ, endereço, fotos reais, depoimentos com nome/foto)?
- Há SSL ativo?
- A página parece profissional para o ICP?

## 4. HIPÓTESES DE TESTE (priorizadas por impacto)
| Hipótese | Elemento a testar | Impacto esperado | Dificuldade | Prioridade |
|---|---|---|---|---|

## 5. WIREFRAME DE MELHORIAS
Descreva a estrutura ideal da nova LP (para o squad s3-landing-page):
- Seção 1: [nome + o que deve conter + copy sugerida]
- Seção 2: [...]
- ...

Foque nas mudanças de maior impacto, não em redesign cosmético.
```

## Output esperado
- Diagnóstico de CRO com score técnico e auditoria de copy
- Tabela de hipóteses priorizadas
- Wireframe da nova LP para o squad s3-landing-page

## Quality Gate
- [ ] PageSpeed testado e documentado
- [ ] Cada seção da página avaliada (não apenas o hero)
- [ ] Hipóteses são específicas e testáveis
- [ ] Wireframe tem conteúdo suficiente para o squad de LP executar
- [ ] Problemas de confiança mapeados
