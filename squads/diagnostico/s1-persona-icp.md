# Squad: Persona e ICP

**Semana:** 1 | **Responsável:** Consultor IA | **Tempo estimado:** 2h

## Contexto

Este squad define com precisão quem é o cliente ideal do negócio (ICP) e constrói a persona que vai orientar toda a comunicação, criativos e estratégia de mídia. É o documento mais referenciado em todos os squads seguintes — se o ICP estiver errado, tudo que vem depois estará errado.

## Ferramentas
- Claude/GPT — geração e refinamento
- V4 Marketing — dados de persona automatizados

## Input necessário
- [ ] Briefing de marca preenchido
- [ ] Histórico de clientes (se disponível)
- [ ] 3 exemplos de "melhor cliente" descritos pelo cliente
- [ ] Produto/serviço mais vendido

## Prompt base

```
Você é um especialista em Jobs-to-be-Done e pesquisa de cliente. Crie o perfil de ICP (Ideal Customer Profile) e Persona para {NOME_CLIENTE}.

SOBRE O NEGÓCIO:
- Produto/serviço: {PRODUTO_SERVICO}
- Ticket médio: R${TICKET_MEDIO}
- Setor: {SEGMENTO}
- Região de atuação: {REGIAO}

MELHORES CLIENTES (descritos pelo cliente):
{EXEMPLOS_MELHORES_CLIENTES}

GERE:

## 1. ICP — Perfil do Cliente Ideal
### Dados demográficos
- Faturamento anual da empresa (B2B) ou renda (B2C):
- Setor/nicho:
- Localização:
- Tamanho da empresa / perfil pessoal:

### Dados comportamentais
- Como toma decisão de compra:
- Onde pesquisa antes de comprar:
- Principais objeções:
- O que o faz sair de um fornecedor:

### Jobs-to-be-Done
- Job funcional (o que precisa fazer):
- Job emocional (como quer se sentir):
- Job social (como quer ser visto):

### Dores principais
[3-5 dores específicas, em ordem de intensidade]

### Ganhos desejados
[3-5 ganhos que este cliente quer alcançar]

## 2. PERSONA
Nome fictício, foto de perfil descrita, história de 1 parágrafo, frase que ela diria sobre o problema que {NOME_CLIENTE} resolve.

## 3. ONDE ENCONTRAR ESTE ICP
- Canais digitais frequentados:
- Palavras-chave que usa para buscar soluções:
- Influenciadores/referências que consome:
- Grupos/comunidades:

## 4. MENSAGEM CHAVE
Em 1 frase: como comunicar o valor de {NOME_CLIENTE} para este ICP de forma que ressoe imediatamente.
```

## Output esperado
- Ficha de ICP completa
- Persona detalhada com foto descrita
- Onde encontrar o ICP
- Mensagem chave validada

## Quality Gate
- [ ] Jobs-to-be-Done são específicos (não genéricos como "quer crescer")
- [ ] Dores são dolorosas de verdade (cliente se reconhece)
- [ ] Mensagem chave é diferente do que o cliente já usa
- [ ] Revisado com dados reais do cliente
