# Squad: Google Meu Negócio

**Semana:** 3 | **Responsável:** Consultor IA | **Tempo estimado:** 1h

## Contexto
Otimização completa do perfil no Google Business Profile para maximizar visibilidade local e conversão orgânica.

## Ferramentas
- Google Business Profile — configuração direta
- Claude/GPT — geração de descrição otimizada e respostas a perguntas

## Input necessário
- [ ] Acesso ao Google Meu Negócio do cliente (ou criar conta)
- [ ] Endereço completo (se negócio físico)
- [ ] Horário de funcionamento
- [ ] Fotos da empresa/produto (mínimo 10)
- [ ] Categoria principal e categorias secundárias
- [ ] Número de WhatsApp e site

## Prompt base

```
Você é um especialista em SEO local e Google Business Profile.

CLIENTE: {NOME_CLIENTE}
SETOR: {SEGMENTO}
LOCALIZAÇÃO: {CIDADE_ESTADO}
PRINCIPAIS PRODUTOS/SERVIÇOS: {PRODUTOS_SERVICOS}
ICP: {RESUMO_ICP}
PALAVRAS-CHAVE PRINCIPAIS: {PALAVRAS_CHAVE}

Gere:

## 1. DESCRIÇÃO DO PERFIL (máx. 750 caracteres)
Otimizada para SEO local com as palavras-chave mais relevantes para {SEGMENTO} em {CIDADE_ESTADO}. Deve incluir: o que a empresa faz, para quem, diferenciais e CTA.

## 2. CATEGORIAS RECOMENDADAS
- Categoria principal:
- Categorias secundárias (máx. 9):

## 3. ATRIBUTOS A ATIVAR
Liste os atributos mais relevantes para o perfil.

## 4. LISTA DE SERVIÇOS
Para cada produto/serviço, sugira:
- Nome do serviço (como o cliente buscaria)
- Descrição (1-2 frases com palavras-chave)
- Preço (se aplicável)

## 5. POSTS PARA OS PRIMEIROS 30 DIAS (4 posts)
Cada post: título + texto (máx. 1.500 caracteres) + CTA + tipo (Novidade / Oferta / Evento)

## 6. RESPOSTAS PARA PERGUNTAS FREQUENTES (5 Q&As)
As perguntas que o ICP mais faz sobre este tipo de negócio, com respostas otimizadas.
```

## Output esperado
- Perfil 100% preenchido no Google Business Profile
- Descrição otimizada publicada
- 4 posts agendados
- Q&As configuradas

## Quality Gate
- [ ] Perfil com 100% de completude (verificar barra do Google)
- [ ] Fotos: mínimo 10 (capa, logo, interior/produto, equipe)
- [ ] Descrição usa palavras-chave sem parecer spam
- [ ] Horários atualizados e corretos
- [ ] Link do WhatsApp ou site configurado como CTA principal
