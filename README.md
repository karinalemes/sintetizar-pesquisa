# Skill de síntese de pesquisa

Skill para Claude que sintetiza entrevistas de UX Research, identificando achados recorrentes e relacionando cada um às evidências que o sustentam.

## O que ela faz

Dado um conjunto de entrevistas, a skill lê todo o material antes de começar, agrupa relatos com experiências semelhantes, lista os achados que aparecem em mais de uma entrevista e amarra cada achado às falas que o sustentam, com identificação de quem disse e o trecho original.

Ela é acionada quando o pedido envolve análise ou síntese de entrevistas.

## O processo

1. Leitura de todas as entrevistas antes de qualquer síntese.
2. Agrupamento de relatos com experiências semelhantes, sem apagar diferenças de contexto.
3. Listagem dos achados que aparecem em mais de uma entrevista.
4. Citação das evidências de cada achado, com o código do participante e o trecho original.
5. Descrição breve do que cada achado revela sobre a experiência das pessoas.

A ordem importa. Ler tudo antes de sintetizar evita que as primeiras entrevistas definam as categorias nas quais as seguintes serão encaixadas.

## Identificação das evidências

As citações usam o código do participante conforme o material, como P1 ou P2, e nunca nomes reais. Cada evidência precisa dizer quem disse e trazer o trecho original, sem paráfrase no lugar da fala.

## Regras

- Não inventar informações ou falas.
- Não apresentar interpretações como fatos.
- Não generalizar experiências individuais.
- Não confundir frequência com relevância.
- Preservar diferenças e contradições entre os relatos.

Achado que aparece em uma entrevista só não é recorrente. Ele é registrado em separado, como observação individual, quando for relevante.

A regra sobre frequência é a que mais muda o resultado na prática. Um relato que aparece uma vez pode ser mais importante que outro repetido por todos, e a síntese não deve ordenar os achados pela contagem de ocorrências.

## Validação obrigatória

A skill só entrega depois de conferir quatro pontos:

1. Todo achado recorrente aparece em mais de uma entrevista.
2. Todo achado aponta para uma evidência.
3. Toda evidência identifica quem disse e traz o trecho original.
4. As evidências realmente sustentam o achado que acompanham.

Achado sem evidência suficiente é corrigido ou removido, e a conferência é refeita antes da entrega.

## Estrutura

```
sintetizar-pesquisa/
└── SKILL.md
```

Arquivo único, com o processo, as regras e a validação obrigatória.

## Limites

A skill identifica padrões em relatos, não causas. Ela não propõe solução, não prioriza problema e não substitui as decisões de produto que vêm depois da síntese.

Síntese de entrevistas descreve o que as pessoas relataram sobre a própria experiência, o que não é a mesma coisa que o comportamento observado delas.
