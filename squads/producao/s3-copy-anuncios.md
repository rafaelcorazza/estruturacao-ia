# Squad: Copy de Anúncios

**Semana:** 3 | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto

Este squad produz a planilha completa de copy para os anúncios: todas as variações de texto por formato, plataforma e estágio do funil. O output é diretamente utilizável no Meta Ads Manager e Google Ads — copy pronta para subir, sem edição adicional.

## Ferramentas
- Claude/GPT — geração de copy
- Google Sheets / Excel — organização das variações

## Input necessário
- [ ] Brandbook aprovado (tom de voz, vocabulário da marca)
- [ ] ICP e Persona concluídos
- [ ] PUV e posicionamento definidos
- [ ] Pack de criativos concluído (s3-criativos-anuncios) — para alinhar copy com visual
- [ ] Plataformas de mídia que serão usadas (Meta / Google / ambos)
- [ ] Objetivo de campanha por fase do funil

## Prompt base

```
Você é um copywriter especializado em mídia paga para PMEs brasileiras.

CLIENTE: {NOME_CLIENTE}
ICP: {RESUMO_ICP}
PUV: {PUV}
TOM DE VOZ: {TOM_DE_VOZ}
PRODUTO/SERVIÇO: {PRODUTO_SERVICO}
OFERTA/CTA: {OFERTA_CTA}

Crie a planilha completa de copy de anúncios para 3 fases do funil:

## TOPO DE FUNIL (consciência do problema)
Objetivo: fazer o ICP reconhecer que tem o problema
Tom: educativo, empático, sem vender

### META ADS
Texto principal (máx. 125 caracteres): [3 variações]
Título (máx. 40 caracteres): [3 variações]
Descrição (máx. 30 caracteres): [2 variações]

### GOOGLE ADS (Responsivo)
Títulos (máx. 30 caracteres cada): [5 opções]
Descrições (máx. 90 caracteres cada): [3 opções]

## MEIO DE FUNIL (consideração)
Objetivo: mostrar que {NOME_CLIENTE} resolve melhor que as alternativas
Tom: educativo + prova social

### META ADS
Texto principal: [3 variações]
Título: [3 variações]

### GOOGLE ADS
Títulos: [5 opções]
Descrições: [3 opções]

## FUNDO DE FUNIL (conversão)
Objetivo: converter em lead ou venda
Tom: direto, urgência real, benefício claro

### META ADS
Texto principal: [3 variações com diferentes hooks]
Título: [3 variações]
Descrição: [2 variações]

### GOOGLE ADS
Títulos com intenção de compra: [5 opções]
Descrições com CTA direto: [3 opções]

## REMARKETING
Para quem visitou a LP mas não converteu:
Texto principal: [2 variações — diferente do que viram antes]
Título: [2 variações]

## REGRAS DE COPY APLICADAS
Liste as 5 principais regras de copy aplicadas neste conjunto (para o consultor entender a lógica e replicar).
```

## Output esperado
- Planilha de copy organizada por funil + plataforma (Google Sheets)
- Mínimo de 30 variações de texto no total
- Guia de regras de copy do cliente

## Quality Gate
- [ ] Copy do topo de funil não menciona produto — fala do problema
- [ ] Fundo de funil tem CTA claro e específico
- [ ] Remarketing é diferente da copy fria (não repetição)
- [ ] Limites de caracteres respeitados em todas as variações
- [ ] Tom de voz consistente com o Brandbook
- [ ] Revisado pelo consultor antes de subir na plataforma
