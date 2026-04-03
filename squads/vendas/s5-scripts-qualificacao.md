# Squad: Scripts e Fluxos de Qualificação do SDR IA

**Semana:** 5 (Módulo Vendas) | **Responsável:** Consultor IA | **Tempo estimado:** 3h

## Contexto
Criação dos scripts de conversa, fluxos de qualificação e mensagens do SDR IA. Este squad é executado ANTES da configuração no Patagon (s5-sdr-ia-config).

## Ferramentas
- Claude/GPT — geração dos scripts
- Patagon AI — onde os scripts serão configurados

## Input necessário
- [ ] Diagnóstico comercial concluído
- [ ] Critérios de qualificação 1-5★ definidos
- [ ] Brandbook com tom de voz
- [ ] Produto/serviço e principais objeções
- [ ] Nome do agente definido (nome humano)

## Prompt base

```
Você é um especialista em scripts de vendas conversacionais para WhatsApp.

EMPRESA: {NOME_CLIENTE}
PRODUTO/SERVIÇO: {PRODUTO_SERVICO}
ICP: {RESUMO_ICP}
TOM DE VOZ: {TOM_DE_VOZ}
TICKET MÉDIO: R${TICKET_MEDIO}
NOME DO AGENTE SDR: {NOME_AGENTE}

CRITÉRIOS DE QUALIFICAÇÃO:
- 5★: {CRITERIOS_5_ESTRELAS}
- 4★: {CRITERIOS_4_ESTRELAS}
- 3★: {CRITERIOS_3_ESTRELAS}
- 1-2★: {CRITERIOS_1_2_ESTRELAS}

OBJEÇÕES MAIS COMUNS:
{LISTA_OBJECOES}

Crie os scripts completos do SDR IA:

## 1. MENSAGEM DE BOAS-VINDAS
Primeira mensagem enviada quando o lead entra em contato.
Máximo 3 frases. Tom: {TOM_DE_VOZ}.
Deve: se apresentar, confirmar o interesse e fazer a primeira pergunta de qualificação.

## 2. PERGUNTAS DE QUALIFICAÇÃO
Crie 4-5 perguntas que vão identificar o score do lead.
Para cada pergunta, defina:
- A pergunta (natural, não parece interrogatório)
- O que a resposta revela
- Como influencia o score

Exemplo de estrutura:
Q1: [pergunta de identificação de necessidade]
Q2: [pergunta de urgência/momento]
Q3: [pergunta de autoridade/decisor]
Q4: [pergunta de orçamento — indireta]
Q5: [pergunta de qualificação final]

## 3. FLUXO DE RESPOSTA POR SCORE

### Se score 4-5★ (lead qualificado)
Script de encaminhamento para o vendedor:
[mensagem que valoriza o lead, informa o próximo passo e prepara para o vendedor]

### Se score 3★ (lead morno)
Script para régua de nutrição:
[mensagem que mantém o interesse e oferece valor sem forçar a venda]

### Se score 1-2★ (lead frio)
Script de saída gentil + nutrição de longo prazo:
[mensagem que não queima o lead mas o coloca em fluxo de nutrição]

## 4. TRATAMENTO DE OBJEÇÕES COMUNS
Para cada objeção listada, crie uma resposta do agente:
[objeção] → [resposta do SDR IA]

## 5. MENSAGENS DE FOLLOW-UP
Se o lead não responde:
- Após 1 hora:
- Após 24 horas:
- Após 3 dias (último contato):

## 6. MENSAGEM DE TRANSFERÊNCIA PARA HUMANO
Quando o lead pede para falar com uma pessoa, ou quando o agente não sabe responder:
[mensagem de transição natural que não quebra a confiança]

IMPORTANTE:
- Tom consistente com o brandbook em TODAS as mensagens
- Linguagem natural, não robótica
- Nunca prometer preço ou prazo sem autorização
- Máximo 3 frases por mensagem (WhatsApp é diferente de email)
```

## Output esperado
- Script completo do SDR IA (todas as mensagens e fluxos)
- Perguntas de qualificação mapeadas
- Tratamento de objeções documentado
- Pronto para configurar no Patagon

## Quality Gate
- [ ] Tom de voz consistente com o brandbook em todas as mensagens
- [ ] Nenhuma mensagem parece robótica ou genérica
- [ ] Perguntas de qualificação são naturais (não interrogatório)
- [ ] Fluxo de score 4-5★ tem CTA claro para o vendedor assumir
- [ ] Tratamento de todas as objeções listadas no diagnóstico
- [ ] Cliente aprovou os scripts antes de configurar no Patagon
