# V4 Estruturação IA — Repositório de Squads

Sistema operacional do produto Estruturação IA da V4 Company.
Cada squad é um agente especializado que executa uma etapa do processo com IA.

## Como usar

1. **Abra o Claude Code** (ou qualquer LLM com capacidade de agente) neste repositório
2. **Carregue o AGENTS.md** — ele configura o comportamento dos agentes
3. **Siga a sequência de semanas** — cada squad é numerado por semana
4. **Preencha as variáveis** — cada arquivo tem campos `{VARIAVEL}` que você substitui com dados reais do cliente
5. **Use o template de briefing** (`templates/briefing-cliente.md`) para coletar os dados antes de começar

## Fluxo do produto

```
SEMANA 1 — Diagnóstico Base
  → s1-maturidade-digital
  → s1-swot
  → s1-persona-icp
  → s1-auditoria-comunicacao

SEMANA 2 — Pesquisa e Posicionamento
  → s2-pesquisa-mercado
  → s2-posicionamento
  → s2-diagnostico-midia
  → s2-diagnostico-criativos
  → s2-diagnostico-cro

SEMANA 3 — Produção e Implementação
  → s3-identidade-visual
  → s3-brandbook
  → s3-landing-page
  → s3-criativos-anuncios
  → s3-copy-anuncios
  → s3-crm-setup
  → s3-forecast-midia
  → s3-google-meu-negocio

SEMANA 4-5 (Módulo Vendas — opcional)
  → s4-diagnostico-comercial
  → s4-cliente-oculto
  → s5-sdr-ia-config
  → s5-scripts-qualificacao
```

## Estrutura de cada squad

Cada arquivo de squad tem:
- **Contexto** — o que este squad faz e por que existe
- **Ferramentas** — stack recomendada
- **Input necessário** — o que você precisa ter antes de rodar
- **Prompt base** — copie, substitua as variáveis e cole no agente
- **Output esperado** — o que deve ser entregue
- **Quality Gate** — checklist de aprovação antes de entregar ao cliente

## Regras de operação

- Nunca pule um squad sem ter o output do anterior
- Sempre passe pelo Quality Gate antes de avançar
- Outputs são salvos em `entregas/{NOME_CLIENTE}/semana-X/`
- Em caso de dúvida sobre um output, consulte o coordenador PE&G antes de entregar ao cliente
