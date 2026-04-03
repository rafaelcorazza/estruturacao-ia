# Squad: Pesquisa de Mercado

**Semana:** 2 | **Responsável:** Consultor IA | **Tempo estimado:** 3h

## Contexto

Este squad produz a pesquisa de mercado que embasa o posicionamento estratégico do cliente. Inclui sizing de mercado (TAM/SAM/SOM), análise de concorrentes, tendências do setor e identificação de diferenciais competitivos reais. É a base factual que valida (ou invalida) o posicionamento que será definido no próximo squad.

## Ferramentas
- Claude/GPT com Deep Research (Perplexity ou GPT-4 com busca)
- Claude para síntese e formatação

## Input necessário
- [ ] ICP e Persona concluídos (s1-persona-icp)
- [ ] Lista de 3-5 concorrentes principais
- [ ] Produto/serviço e região de atuação

## Prompt base

```
Você é um analista de mercado especializado em pequenas e médias empresas brasileiras. Faça uma pesquisa de mercado completa para {NOME_CLIENTE} no setor de {SEGMENTO}.

ESCOPO DA PESQUISA:

## 1. SIZING DE MERCADO (TAM/SAM/SOM)
- TAM: mercado total disponível no Brasil para {SEGMENTO}
- SAM: mercado endereçável considerando {REGIAO} e perfil de cliente
- SOM: mercado obtenível realista para {NOME_CLIENTE} nos próximos 12 meses
Inclua fontes e metodologia de estimativa.

## 2. ANÁLISE DE CONCORRENTES
Para cada concorrente abaixo, analise:
{LISTA_CONCORRENTES}

Para cada um:
- Posicionamento e PUV
- Canais de aquisição usados
- Pontos fortes observados
- Pontos fracos observados
- Estimativa de preço/ticket médio
- Presença digital (score estimado)

## 3. TENDÊNCIAS DO SETOR
- 3 tendências que estão crescendo em {SEGMENTO}
- 2 ameaças que podem impactar o mercado nos próximos 12 meses
- 1 oportunidade não explorada pelos concorrentes

## 4. JOBS-TO-BE-DONE DO MERCADO
Como o mercado resolve hoje o problema que {NOME_CLIENTE} resolve?
Quais são as alternativas (diretas e indiretas) que o cliente considera?

## 5. DIFERENCIAIS COMPETITIVOS REAIS
Com base na análise acima, quais diferenciais reais {NOME_CLIENTE} tem ou poderia ter?
Seja honesto — se não tem diferencial claro, sinalize isso.

Use dados reais quando possível. Sinalize estimativas como estimativas.
```

## Output esperado
- Relatório de pesquisa de mercado (Markdown → PDF)
- TAM/SAM/SOM com fontes
- Análise de 3-5 concorrentes
- 3 tendências + 1 oportunidade
- Diferenciais competitivos validados

## Quality Gate
- [ ] TAM/SAM/SOM tem fonte ou metodologia explicada
- [ ] Análise de concorrentes é baseada em observação real (não suposição)
- [ ] Tendências são específicas do setor (não genéricas)
- [ ] Diferenciais são honestos (não inventados)
