# Squad: Configuração do SDR IA (Patagon)

**Semana:** 5 (Módulo Vendas) | **Responsável:** Consultor IA | **Tempo estimado:** 4h

## Contexto
Configuração completa do agente de qualificação de leads no WhatsApp via Patagon AI. O SDR IA deve refletir o tom de voz da marca e aplicar os critérios de qualificação definidos no diagnóstico comercial.

## Ferramentas
- Patagon AI (app.patagon.ai) — configuração do agente
- Kommo CRM — integração para receber leads qualificados
- Claude/GPT — geração dos scripts e fluxos

## Input necessário
- [ ] Diagnóstico comercial e cliente oculto concluídos
- [ ] Critérios de qualificação 1-5★ definidos
- [ ] WhatsApp Business do cliente conectado ao Patagon
- [ ] Kommo CRM configurado com pipeline (s3-crm-setup)
- [ ] Brandbook com tom de voz aprovado
- [ ] SLA de atendimento definido

## Passo a passo

### Etapa 1 — Gerar o script do agente (Claude/GPT)

Use o squad `s5-scripts-qualificacao.md` para gerar os scripts antes de configurar.

### Etapa 2 — Configuração no Patagon

1. Acesse app.patagon.ai → criar novo agente
2. Nome do agente: [nome humano alinhado à marca, ex: "Ana da {EMPRESA}"]
3. Cole o script gerado no s5-scripts-qualificacao
4. Configure as regras de scoring:

```
SCORE 5★: [critérios definidos no diagnóstico]
SCORE 4★: [critérios]
SCORE 3★: [critérios]
SCORE 2★: [critérios]
SCORE 1★: [critérios]
```

5. Configure ações por score:
   - 4-5★ → alerta imediato para vendedor + criar contato no Kommo em "Qualificados"
   - 1-3★ → adicionar tag "Nutrição" no Kommo + iniciar régua automática

### Etapa 3 — Integração Kommo

1. No Patagon: Settings → Integrations → Kommo
2. Inserir API key do Kommo
3. Mapear campos:
   - Nome → Nome no Kommo
   - Telefone → Telefone no Kommo
   - Score → Tag personalizada
   - UTM Source → Campo personalizado "Origem"
   - Histórico da conversa → Nota automática no contato

### Etapa 4 — Configuração de alertas

Para leads 4-5★:
- Notificação WhatsApp para o vendedor com: nome, score, resumo do interesse, link para o contato no Kommo

Template do alerta:
```
🔥 Lead qualificado: {NOME_LEAD}
Score: {SCORE}★
Interesse: {PRODUTO_INTERESSE}
Resumo: {RESUMO_CONVERSA}
Ver no Kommo: {LINK}
SLA: responder em {SLA_MINUTOS} minutos
```

### Etapa 5 — Testes antes do go-live

- [ ] Testar fluxo completo com 5 leads simulados (diferentes scores)
- [ ] Verificar se leads chegam corretamente no Kommo
- [ ] Verificar se alertas chegam no WhatsApp do vendedor
- [ ] Testar UTM tracking (subir um anúncio de teste com UTM)
- [ ] Verificar tempo de resposta do agente (meta: < 5s)

## Output esperado
- SDR IA configurado e testado no WhatsApp
- Integração Kommo ativa (leads entrando automaticamente)
- Alertas funcionando para leads 4-5★
- Relatório de teste com evidências

## Quality Gate
- [ ] Agente responde em < 5 segundos
- [ ] Score aplicado corretamente nos 5 leads de teste
- [ ] Leads chegam no Kommo com todos os campos preenchidos
- [ ] Alerta chega no vendedor com todas as informações
- [ ] Vendedor foi treinado no novo fluxo
- [ ] Go-live aprovado pelo cliente
