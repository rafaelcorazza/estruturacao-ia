# Squad: Landing Page

**Semana:** 3 | **Responsável:** Designer IA | **Tempo estimado:** 6h

## Contexto

Este squad produz a landing page de conversão do cliente: copy completa, código funcional e deploy. A LP substitui ou complementa o site atual, com foco exclusivo em converter o ICP em lead ou venda.

## Ferramentas
- Claude/GPT — copy completa e estrutura
- v0.dev ou Lovable — geração de código React/Next.js
- Vercel — deploy gratuito
- Canva — imagens e elementos visuais

## Input necessário
- [ ] Brandbook aprovado (tom de voz, paleta, tipografia)
- [ ] ICP e persona concluídos
- [ ] PUV definido
- [ ] Produto/serviço e preço (se aplicável)
- [ ] Depoimentos de clientes (se existirem)
- [ ] Foto ou logo da empresa

## ETAPA 1 — Copy da LP (Claude/GPT)

```
Você é um copywriter especializado em landing pages de conversão para PMEs brasileiras.

CLIENTE: {NOME_CLIENTE}
PRODUTO/SERVIÇO: {PRODUTO_SERVICO}
ICP: {RESUMO_ICP}
PUV: {PUV}
TOM DE VOZ: {TOM_DE_VOZ}
OFERTA/CTA PRINCIPAL: {OFERTA_CTA}

Escreva a copy completa da landing page, seção por seção:

## HERO
- Headline (máx. 8 palavras, orientada a benefício/transformação):
- Subheadline (1-2 frases que expandem a headline):
- CTA primário (verbo de ação + benefício):
- CTA secundário (alternativa mais leve):

## PROBLEMA (3 dores do ICP em cards)
Cada dor: título curto + 1 frase de empatia

## SOLUÇÃO (como resolvemos)
Título da seção + 3-4 benefícios com ícone sugerido

## COMO FUNCIONA (3 passos simples)
Passo 1, 2, 3 com título + descrição de 1 frase

## ENTREGÁVEIS / O QUE VOCÊ RECEBE
Lista dos principais entregáveis com benefício de cada um

## PROVA SOCIAL
- 2-3 depoimentos (use os reais ou crie estrutura para preenchimento)
- Número de clientes / anos de mercado / resultado principal

## FAQ (5 perguntas e respostas)
As 5 objeções mais comuns do ICP com respostas

## CTA FINAL
- Headline de urgência/escassez (real, não fake):
- Subtítulo de reassurance:
- Botão CTA final:
```

## ETAPA 2 — Geração da LP (v0.dev ou Lovable)
Cole o prompt abaixo no v0.dev ou Lovable:

```
Crie uma landing page completa em React/Next.js com Tailwind CSS para {NOME_CLIENTE}.

Design: [descreva a identidade visual — cores, tipografia, estilo]
Copy: [cole a copy gerada na Etapa 1]

Seções obrigatórias:
1. Hero com headline bold + CTA
2. Seção de problema (3 cards)
3. Seção de solução (3-4 benefícios)
4. Como funciona (3 passos com numeração)
5. Entregáveis/o que você recebe
6. Prova social e números
7. FAQ accordion
8. CTA final com fundo diferenciado

Requisitos técnicos:
- Mobile-first, totalmente responsivo
- CTA com link para WhatsApp: https://wa.me/{WHATSAPP}
- SEO básico: title, meta description, og tags
- PageSpeed: sem imagens pesadas, fonte do Google Fonts
```

## ETAPA 3 — Deploy (Vercel)
1. Exporte o código do v0.dev/Lovable
2. Faça upload no GitHub
3. Conecte ao Vercel
4. Configure domínio (se o cliente tiver)

## Output esperado
- URL da LP publicada e funcional
- Código-fonte no GitHub do cliente
- Copy em Markdown para referência futura

## Quality Gate
- [ ] Hero tem headline específica (não genérica)
- [ ] FAQ responde as objeções reais do ICP
- [ ] CTA conecta ao WhatsApp ou formulário
- [ ] LP carrega em < 3s (verificar PageSpeed)
- [ ] Funciona corretamente no mobile
- [ ] Cliente aprovou o design antes do deploy
