# Squad: Brandbook e Manual de Copy

**Semana:** 3 | **Responsável:** Consultor IA | **Tempo estimado:** 4h

## Contexto

Este squad produz o Brandbook completo: propósito, posicionamento, identidade verbal, narrativa da marca, banco de copy e vocabulário. É o manual que qualquer pessoa — consultor, vendedor, criativo — usa para comunicar a marca de forma consistente.

## Ferramentas
- Claude/GPT — geração completa
- Canva — formatação e PDF

## Input necessário
- [ ] Persona e ICP concluídos
- [ ] Posicionamento estratégico concluído (s2-posicionamento)
- [ ] Manual de Identidade Visual aprovado

## Prompt base

```
Você é um brand strategist e copywriter sênior. Crie o Brandbook completo para {NOME_CLIENTE}.

DADOS DO CLIENTE:
- Segmento: {SEGMENTO}
- PUV (Proposta Única de Valor): {PUV}
- ICP: {RESUMO_ICP}
- Diferenciais reais: {DIFERENCIAIS}
- Tom de voz desejado: {TOM_DE_VOZ}
- Concorrentes: {CONCORRENTES}

GERE:

## 1. PROPÓSITO E POSICIONAMENTO
- Por que existimos (beyond profit):
- Para quem somos (e para quem NÃO somos):
- Como nos posicionamos no mercado:
- Nossa promessa para o cliente:

## 2. IDENTIDADE VERBAL
### Tom de Voz
Descreva em 4 adjetivos + o oposto de cada um:
Ex: "Direto (não rude) | Especialista (não arrogante)"

### Como escrevemos
- Comprimento de frases: [curtas/médias/longas e por quê]
- Uso de emojis: [sim/não/quando]
- Uso de humor: [sim/não/como]
- Linguagem técnica: [sim/não/nível]
- Forma de tratamento: [você/tu/senhor]

### Como NÃO escrevemos (3-5 exemplos de do's e don'ts)

## 3. NARRATIVA DA MARCA
### A história em 3 atos
- O mundo antes de {NOME_CLIENTE} existir (o problema):
- O que {NOME_CLIENTE} faz de diferente:
- O mundo com {NOME_CLIENTE} (a transformação):

### Estrutura narrativa padrão
Template de como contar a história do cliente em diferentes formatos (post, anúncio, apresentação)

## 4. BANCO DE COPY
### Headlines (10 opções por formato)
- Para anúncio de topo de funil:
- Para post de autoridade:
- Para página de vendas:

### CTAs (5 opções)
- Para solicitar orçamento:
- Para seguir nas redes:
- Para baixar material:

### Frases-chave da marca (5-7 frases que sintetizam o posicionamento)

## 5. VOCABULÁRIO DA MARCA
- Palavras que usamos sempre:
- Palavras que evitamos:
- Como chamamos nossos clientes:
- Como chamamos nosso produto/serviço:
```

## Output esperado
- Brandbook em Markdown → PDF (10-20 páginas)
- Banco de copy pronto para uso
- Guia de tom de voz com exemplos

## Quality Gate
- [ ] Tom de voz é específico (não "profissional e próximo" genérico)
- [ ] Headlines são específicas para o ICP do cliente
- [ ] Narrativa dos 3 atos usa dados reais
- [ ] Do's e don'ts têm exemplos concretos
