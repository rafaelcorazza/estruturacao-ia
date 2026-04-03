# Squad: Setup de CRM + Réguas de Automação

**Semana:** 3 | **Responsável:** Consultor IA | **Tempo estimado:** 4h

## Contexto

Este squad configura o CRM do cliente (Kommo, padrão V4) com pipeline personalizado, tags, campos customizados e duas réguas de automação essenciais: boas-vindas e nutrição. O objetivo é garantir que nenhum lead caia no limbo após entrar no funil.

## Ferramentas
- Kommo CRM (padrão V4) — configuração
- Make/Zapier — automações de integração
- Claude/GPT — criação dos templates de mensagem

## Input necessário
- [ ] ICP e persona concluídos
- [ ] Funil de vendas atual mapeado (etapas do processo comercial)
- [ ] Acesso ao Kommo da empresa (ou criar conta)
- [ ] WhatsApp Business do cliente conectado
- [ ] Email do cliente configurado

## Passo a passo de configuração

### 1. Pipeline de vendas
Criar pipeline com as etapas:
```
Lead → Qualificado → Proposta enviada → Em negociação → Fechado/Perdido
```
Personalizar nomes conforme o processo real do cliente.

### 2. Tags e propriedades
Configurar tags:
- Origem: Meta Ads | Google Ads | Indicação | Orgânico
- Score SDR IA: 1★ | 2★ | 3★ | 4★ | 5★
- Produto de interesse: [listar produtos do cliente]
- Temperatura: Frio | Morno | Quente

### 3. Régua 1 — Boas-vindas (automática no momento do lead)

```
Você é um assistente de copy. Escreva a régua de boas-vindas para {NOME_CLIENTE}.

CONTEXTO:
- Produto/serviço: {PRODUTO_SERVICO}
- Tom de voz: {TOM_DE_VOZ}
- CTA desejado: agendar uma conversa / solicitar orçamento / {OUTRO}

Crie 3 mensagens em sequência:

MENSAGEM 1 (imediata — enviada em segundos):
[Boas-vindas calorosas + confirmação de recebimento + o que acontece agora]

MENSAGEM 2 (24h depois — se não houve resposta):
[Follow-up leve + valor agregado + CTA]

MENSAGEM 3 (48h depois — se ainda sem resposta):
[Última tentativa + pergunta direta + abertura de saída gentil]

Tom: {TOM_DE_VOZ}. Máximo 3 frases por mensagem.
```

### 4. Régua 2 — Nutrição (leads 1-3★ que não avançaram)

```
Crie uma régua de nutrição de 30 dias para leads que não avançaram no funil de {NOME_CLIENTE}.

PERFIL DO LEAD FRIO: {PERFIL_LEAD_FRIO}
PRODUTO: {PRODUTO_SERVICO}
OBJEÇÃO MAIS COMUM: {OBJECAO_PRINCIPAL}

Crie 4 touchpoints ao longo de 30 dias:
- Semana 1: conteúdo de valor (educa sobre o problema)
- Semana 2: caso de sucesso ou prova social
- Semana 3: conteúdo sobre diferencial do produto
- Semana 4: oferta ou CTA direto

Formato: mensagem WhatsApp + email (quando possível)
```

## Output esperado
- Pipeline configurado no Kommo
- Tags e propriedades criadas
- 2 réguas de automação ativas e testadas
- Templates de mensagem documentados

## Quality Gate
- [ ] Pipeline reflete o processo real do cliente
- [ ] Régua 1 disparada automaticamente no momento do lead
- [ ] Régua 2 com segmentação correta (apenas leads não qualificados)
- [ ] Teste de fluxo completo feito com lead fictício
- [ ] Vendedor treinado no uso do CRM
