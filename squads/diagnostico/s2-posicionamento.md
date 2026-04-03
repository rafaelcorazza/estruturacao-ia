# Squad: Canvas de Posicionamento

**Semana:** 2 | **Responsável:** Consultor IA | **Tempo estimado:** 2,5h

## Contexto

Este squad define o posicionamento estratégico do cliente no mercado: para quem, contra quem, por quê escolher, e qual é a Proposta Única de Valor (PUV). O posicionamento gerado aqui é o DNA de toda a produção da Semana 3 — brandbook, landing page, criativos e copy de anúncios.

## Ferramentas
- Claude/GPT — geração e refinamento estratégico

## Input necessário
- [ ] Pesquisa de mercado concluída (s2-pesquisa-mercado)
- [ ] ICP e Persona concluídos (s1-persona-icp)
- [ ] SWOT concluído (s1-swot)
- [ ] Briefing de marca preenchido

## Prompt base

```
Você é um brand strategist sênior especializado em posicionamento para PMEs. Defina o posicionamento estratégico completo para {NOME_CLIENTE}.

DADOS DISPONÍVEIS:
- Setor: {SEGMENTO}
- ICP: {RESUMO_ICP}
- Diferenciais reais identificados: {DIFERENCIAIS_REAIS}
- Concorrentes e seus posicionamentos: {POSICIONAMENTOS_CONCORRENTES}
- SWOT: {RESUMO_SWOT}

GERE:

## 1. DECLARAÇÃO DE POSICIONAMENTO
No formato clássico:
"Para [ICP], {NOME_CLIENTE} é o [categoria] que [benefício principal] porque [razão para acreditar]."

Crie 3 versões e recomende a mais forte com justificativa.

## 2. PROPOSTA ÚNICA DE VALOR (PUV)
Em 1 frase: o que torna {NOME_CLIENTE} a escolha óbvia para o ICP?
Critério: deve ser verdadeira, específica e diferente do que os concorrentes dizem.

## 3. CANVAS DE POSICIONAMENTO (4Ps estratégico)
### Produto
- O que entregamos de verdade (além das features):
- Qual transformação o cliente vive:
- O que NÃO entregamos (delimitação honesta):

### Preço
- Posicionamento de preço em relação ao mercado: [premium / mid / value]
- Justificativa do preço na comunicação:
- Estratégia de ancoragem (se aplicável):

### Praça (canais)
- Canal principal de aquisição recomendado para o ICP:
- Canal de suporte:
- Canais a evitar (e por quê):

### Promoção
- Tom e estilo de comunicação:
- Mensagem de entrada no funil (topo):
- Mensagem de conversão (fundo):

## 4. TERRITÓRIO DE MARCA
Em 3 palavras: qual é o território que {NOME_CLIENTE} quer ownar na mente do ICP?
O que os concorrentes já ownaram (e portanto não é território disponível)?

## 5. TAGLINE
3 opções de tagline. Critério: memorável, verdadeira, específica para o ICP.
Recomende a melhor com justificativa.
```

## Output esperado
- Declaração de posicionamento (3 versões + recomendação)
- PUV em 1 frase
- Canvas de Posicionamento (4Ps estratégico)
- Território de marca
- Tagline aprovada

## Quality Gate
- [ ] PUV é genuinamente diferente do que os concorrentes comunicam
- [ ] Posicionamento é baseado em diferencial real (não aspiracional)
- [ ] Território de marca está desocupado pelos concorrentes mapeados
- [ ] Tagline é específica (não "qualidade e compromisso")
- [ ] Validado com o cliente antes de passar para a Semana 3
