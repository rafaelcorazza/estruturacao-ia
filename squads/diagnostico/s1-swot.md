# Squad: Matriz SWOT

**Semana:** 1 | **Responsável:** Consultor IA | **Tempo estimado:** 1,5h

## Contexto

Este squad gera a Matriz SWOT completa e acionável do cliente, cruzando os dados do diagnóstico de maturidade digital com o contexto de negócio e concorrência mapeada. O objetivo não é uma SWOT genérica — é uma análise que direciona a estratégia das próximas semanas.

## Ferramentas
- Claude/GPT — geração e análise
- V4 Marketing — dados do diagnóstico automático

## Input necessário
- [ ] Relatório de maturidade digital (s1-maturidade-digital concluído)
- [ ] Briefing de marca preenchido (`templates/briefing-cliente.md`)
- [ ] Lista de 3-5 concorrentes principais

## Prompt base

```
Você é um estrategista de negócios sênior. Com base nos dados abaixo, crie uma Matriz SWOT completa e acionável para {NOME_CLIENTE}.

CONTEXTO DA EMPRESA:
- Setor: {SEGMENTO}
- Faturamento aproximado: {FATURAMENTO}
- Tempo de mercado: {TEMPO_DE_MERCADO}
- Principais produtos/serviços: {PRODUTOS_SERVICOS}
- Diferenciais declarados pelo cliente: {DIFERENCIAIS_DECLARADOS}

DADOS DO DIAGNÓSTICO DIGITAL:
{DADOS_MATURIDADE_DIGITAL}

CONCORRENTES MAPEADOS:
{LISTA_CONCORRENTES}

INSTRUÇÃO:
Para cada quadrante, liste 4-6 itens específicos (não genéricos). Cada item deve:
- Ser específico para este cliente (sem genéricos como "boa equipe" ou "mercado competitivo")
- Ter uma implicação estratégica clara
- Ser baseado em dado ou observação concreta

Formato de saída:

## FORÇAS
[lista com implicação]

## FRAQUEZAS
[lista com implicação]

## OPORTUNIDADES
[lista com implicação]

## AMEAÇAS
[lista com implicação]

## SÍNTESE ESTRATÉGICA
Em 2 parágrafos: qual é a jogada mais inteligente que este negócio pode fazer agora, considerando o SWOT?
```

## Output esperado
- Matriz SWOT com 4-6 itens por quadrante
- Síntese estratégica de 2 parágrafos
- Formato Markdown → incluir na apresentação da Semana 1

## Quality Gate
- [ ] Nenhum item é genérico — todos são específicos para o cliente
- [ ] Cada item tem implicação estratégica
- [ ] Síntese conecta SWOT com próximas ações
- [ ] Revisado pelo consultor
