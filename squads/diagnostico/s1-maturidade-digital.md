# Squad: Análise de Maturidade Digital

**Semana:** 1 | **Responsável:** Consultor IA | **Tempo estimado:** 1h (setup) + automático (V4 Marketing)

## Contexto

Este squad aciona a plataforma V4 Marketing para gerar o score de maturidade digital do cliente. A análise é automática após o cadastro do cliente na plataforma.

## Ferramentas
- V4 Marketing (v4.marketing) — diagnóstico automatizado
- Claude/GPT — curadoria e interpretação dos resultados

## Input necessário

Antes de rodar este squad, você precisa ter:
- [ ] Acesso ao Meta Business Manager do cliente
- [ ] Acesso ao Google Ads do cliente
- [ ] Acesso ao Google Analytics do cliente
- [ ] Acesso ao site/LP do cliente
- [ ] URL do Instagram e/ou Facebook
- [ ] URL do Google Meu Negócio (se existir)

## Passo a passo

1. Cadastre o cliente na plataforma V4 Marketing
2. Conecte os acessos (Meta, Google, Analytics)
3. Aguarde o diagnóstico automático (10-30 minutos)
4. Exporte o relatório gerado pela plataforma
5. Use o prompt abaixo para curar e interpretar os resultados

## Prompt de curadoria

```
Você é um estrategista sênior de marketing digital. Analise o relatório de maturidade digital abaixo do cliente {NOME_CLIENTE} ({SEGMENTO}) e produza:

1. RESUMO EXECUTIVO (máx. 3 parágrafos)
   - Score geral e o que ele significa na prática
   - Os 2 maiores gaps que estão custando resultado agora
   - Os 2 pontos fortes que precisam ser aproveitados

2. PRIORIDADES DE AÇÃO
   Liste as 5 ações mais impactantes em ordem de prioridade, com justificativa baseada nos dados.

3. BENCHMARK DO SETOR
   Compare o score do cliente com a média do setor {SEGMENTO}. O cliente está acima ou abaixo? Em quais pilares?

DADOS DO RELATÓRIO:
{COLE_AQUI_OS_DADOS_DO_RELATORIO_V4_MARKETING}

TOM: direto, sem eufemismo. Se o score é ruim, diga que é ruim e por quê.
```

## Output esperado
- Relatório de Maturidade Digital curado (Markdown → PDF)
- Score por pilar (mídia, criativos, CRO, CRM, SEO)
- 5 prioridades de ação ranqueadas

## Quality Gate
- [ ] Score calculado em todos os pilares
- [ ] Resumo executivo usa dados reais do cliente (não genérico)
- [ ] Prioridades são específicas e acionáveis
- [ ] Benchmark do setor incluído
- [ ] Revisado pelo consultor antes de enviar ao cliente
