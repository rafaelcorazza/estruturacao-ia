# Squad: Cliente Oculto IA

**Semana:** 4 (Módulo Vendas) | **Responsável:** Consultor IA | **Tempo estimado:** 1,5h

## Contexto
Simulação automatizada de um prospect entrando em contato com a empresa para avaliar a experiência real de compra: velocidade de resposta, qualidade do atendimento, script utilizado e pontos de atrito.

## Ferramentas
- Claude/GPT — simulação da persona compradora e análise
- WhatsApp / canal de contato do cliente — execução da simulação

## Input necessário
- [ ] Diagnóstico comercial concluído (s4-diagnostico-comercial)
- [ ] Persona/ICP do cliente definido
- [ ] Canal de contato principal (WhatsApp, formulário, email)
- [ ] Produto/serviço a ser simulado

## Passo a passo

### Etapa 1 — Preparação da simulação (Claude/GPT)

```
Você vai me ajudar a simular um cliente oculto para {NOME_CLIENTE}.

ICP DO CLIENTE: {RESUMO_ICP}
PRODUTO/SERVIÇO: {PRODUTO_SERVICO}
CANAL DE CONTATO: {CANAL}
OBJEÇÕES MAIS COMUNS: {OBJECOES}

Crie um roteiro de cliente oculto:

## PERFIL DO COMPRADOR SIMULADO
- Nome fictício:
- Situação: [descreva o contexto que justifica o interesse]
- Urgência: [alta/média/baixa e por quê]
- Budget: [declarado ou implícito]
- Objeção principal que vai surgir:

## SCRIPT DA SIMULAÇÃO
Mensagem de abertura (como o ICP real enviaria):

Mensagens de acompanhamento (se não houver resposta):
- Após 30 minutos sem resposta:
- Após 2 horas sem resposta:

Perguntas a fazer ao longo da conversa:
1. [pergunta para testar conhecimento do produto]
2. [pergunta para testar como lidam com objeção de preço]
3. [pergunta para testar urgência e follow-up]

Critérios de avaliação:
- [ ] Tempo de primeira resposta
- [ ] Qualidade da abordagem inicial
- [ ] Conhecimento do produto demonstrado
- [ ] Como lidou com a objeção de preço
- [ ] CTA final (tentou fechar / agendar / encaminhou proposta)
- [ ] Follow-up após conversa
```

### Etapa 2 — Execução
Execute a simulação no canal de contato do cliente usando o roteiro gerado.
Documente todo o histórico da conversa.

### Etapa 3 — Análise (Claude/GPT)

```
Analise esta conversa de cliente oculto com {NOME_CLIENTE} e gere um relatório.

CONVERSA COMPLETA:
{COLE_AQUI_O_HISTORICO_DA_CONVERSA}

CRITÉRIOS DE AVALIAÇÃO:
1. Tempo de primeira resposta: meta < 5 minutos
2. Qualidade da abertura: foi personalizada ou genérica?
3. Identificação de necessidade: fizeram perguntas ou só apresentaram o produto?
4. Tratamento de objeção: como reagiram quando questionei o preço?
5. CTA: tentaram avançar o funil ou ficaram passivos?
6. Follow-up: houve acompanhamento após a conversa?

Gere:
- Nota geral de 0-10 com justificativa
- Pontos fortes observados
- Pontos críticos de melhoria (em ordem de impacto)
- Como o SDR IA vai melhorar cada ponto crítico identificado
```

## Output esperado
- Relatório de Cliente Oculto com nota e análise
- Lista de pontos críticos priorizados
- Recomendações de melhoria para o SDR IA

## Quality Gate
- [ ] Simulação foi executada de forma realista (não óbvia)
- [ ] Todos os critérios de avaliação foram cobertos
- [ ] Relatório usa trechos reais da conversa como evidência
- [ ] Pontos críticos têm recomendação específica de melhoria
