# Squad: Diagnóstico de Criativos

**Semana:** 2 | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto

Este squad analisa os criativos atuais do cliente — anúncios pagos, posts orgânicos, stories, banners — e identifica por que eles não estão parando o scroll do ICP. O output é uma matriz de avaliação de criativos e um briefing de melhoria para o squad de produção (Semana 3).

## Ferramentas
- Claude Vision (GPT-4V ou Claude 3.5) — análise visual dos criativos
- Meta Ads Library — análise de criativos de concorrentes

## Input necessário
- [ ] Prints ou links dos últimos 10-15 criativos usados (anúncios + orgânico)
- [ ] Dados de performance dos criativos (CTR, CPL por criativo, se disponível)
- [ ] ICP e Persona concluídos
- [ ] Identidade visual atual do cliente (logo, cores, fontes)

## Prompt base

```
Você é um diretor criativo especializado em performance marketing para PMEs brasileiras. Analise os criativos de {NOME_CLIENTE} ({SEGMENTO}) e produza um diagnóstico detalhado.

ICP: {RESUMO_ICP}
TOM DE VOZ DESEJADO: {TOM_DE_VOZ}
OBJETIVO DOS CRIATIVOS: {OBJETIVO} (gerar lead / venda / engajamento)

CRIATIVOS PARA ANÁLISE: [imagens anexadas]

PARA CADA CRIATIVO, AVALIE:

## MATRIZ DE AVALIAÇÃO DE CRIATIVOS
| # | Tipo | Hook (1-5) | Clareza da mensagem (1-5) | Coerência com ICP (1-5) | CTA claro (1-5) | Qualidade visual (1-5) | Score total | Veredicto |
|---|---|---|---|---|---|---|---|---|

Legenda de veredicto: Manter / Otimizar / Eliminar

## PADRÕES IDENTIFICADOS
Problemas que se repetem na maioria dos criativos:
1. [problema + exemplo concreto]
2. [problema + exemplo concreto]
3. [problema + exemplo concreto]

## O QUE ESTÁ FUNCIONANDO
Elementos que devem ser preservados ou replicados na Semana 3:
- [elemento + motivo]

## ANÁLISE DE CONCORRENTES (Meta Ads Library)
Anúncios que os concorrentes estão rodando há mais de 30 dias (indicador de que estão funcionando):
- Concorrente: {CONCORRENTE_1} — padrão criativo observado: ___
- Concorrente: {CONCORRENTE_2} — padrão criativo observado: ___

## BRIEFING PARA PRODUÇÃO (Semana 3)
Com base no diagnóstico, o que os novos criativos precisam ter obrigatoriamente:
- Hook: [direção recomendada]
- Formato prioritário: [stories / feed / carrossel / vídeo]
- Elementos visuais a incluir: [pessoas / produto / resultado / dados]
- Elementos a evitar: [o que não funciona para este ICP]
- Copy: [comprimento, tom, estrutura recomendada]
```

## Output esperado
- Matriz de avaliação de criativos com veredicto por peça
- Padrões de problema identificados
- Briefing de produção para Semana 3

## Quality Gate
- [ ] Todos os criativos enviados foram avaliados
- [ ] Avaliações são específicas (não "está bom" ou "precisa melhorar")
- [ ] Padrões identificados são baseados em múltiplos criativos
- [ ] Briefing de produção é acionável (criativo consegue executar)
- [ ] Análise de concorrentes incluída
