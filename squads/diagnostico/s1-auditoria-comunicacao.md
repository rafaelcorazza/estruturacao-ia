# Squad: Auditoria de Comunicação

**Semana:** 1 | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto

Este squad audita todos os pontos de contato digitais do cliente — redes sociais, site, anúncios ativos, WhatsApp Business, Google Meu Negócio — e mapeia os gaps de comunicação que estão prejudicando a conversão. O output é uma matriz de gaps com priorização de ação.

## Ferramentas
- Claude/GPT — análise e síntese
- Claude Vision — análise de criativos e prints de comunicação
- PageSpeed Insights — análise do site
- Meta Ads Library — verificar anúncios ativos do cliente e concorrentes

## Input necessário
- [ ] URL do site/landing page do cliente
- [ ] Perfil do Instagram (handle)
- [ ] Perfil do Facebook (se ativo)
- [ ] Prints dos últimos 5-10 posts do Instagram
- [ ] Prints dos anúncios ativos (se houver)
- [ ] WhatsApp Business: fluxo de atendimento descrito pelo cliente
- [ ] Google Meu Negócio: URL do perfil
- [ ] ICP e Persona concluídos (s1-persona-icp)

## Prompt base

```
Você é um auditor de comunicação digital especializado em PMEs brasileiras. Faça uma auditoria completa dos pontos de contato de {NOME_CLIENTE} ({SEGMENTO}).

ICP DO CLIENTE: {RESUMO_ICP}
TOM DE VOZ DESEJADO: {TOM_DE_VOZ}

PONTOS DE CONTATO A AUDITAR:

## 1. SITE / LANDING PAGE
URL: {URL_SITE}
Analise:
- Clareza da proposta de valor (está na primeira dobra?)
- Presença de prova social
- Qualidade e clareza do CTA principal
- Coerência visual com o posicionamento
- Velocidade e experiência mobile
- SEO básico (title, meta description, H1)

## 2. INSTAGRAM
Handle: {HANDLE_INSTAGRAM}
Analise com base nos prints fornecidos:
- Bio: é clara sobre o que o negócio faz e para quem?
- Consistência visual do feed
- Frequência de posts
- Qualidade das legendas (engajam com o ICP?)
- Uso de CTA nos posts
- Stories e Highlights organizados

## 3. ANÚNCIOS ATIVOS (se houver)
Analise os criativos fornecidos:
- Hook visual: para o scroll?
- Copy: fala com o ICP ou é genérico?
- CTA: claro e orientado a ação?
- Coerência com a identidade visual

## 4. GOOGLE MEU NEGÓCIO
URL: {URL_GMB}
Analise:
- Perfil completo? (descrição, fotos, horários, categoria)
- Avaliações: volume e qualidade de resposta
- Posts ativos?

## 5. WHATSAPP BUSINESS
Com base no fluxo descrito:
- Tem saudação automática configurada?
- Tem catálogo de produtos?
- Há padronização no atendimento?

FORMATO DE SAÍDA:

## MATRIZ DE GAPS DE COMUNICAÇÃO
Para cada gap encontrado:
| Canal | Gap identificado | Impacto (Alto/Médio/Baixo) | Ação recomendada |
|---|---|---|---|

## SÍNTESE EXECUTIVA
Top 3 problemas de comunicação que mais estão custando conversão agora.

## QUICK WINS
3 ações que podem ser implementadas em menos de 1 semana sem custo adicional.
```

## Output esperado
- Matriz de Gaps de Comunicação (tabela)
- Síntese executiva com top 3 problemas
- Quick wins identificados
- Formato Markdown → incluir na apresentação da Semana 1

## Quality Gate
- [ ] Todos os pontos de contato foram auditados (não apenas os fáceis)
- [ ] Gaps são específicos com exemplo concreto (não genéricos)
- [ ] Priorização por impacto está justificada
- [ ] Quick wins são realmente rápidos e factíveis
- [ ] Revisado pelo consultor antes de apresentar ao cliente
