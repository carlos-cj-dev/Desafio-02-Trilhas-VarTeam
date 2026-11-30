# Desafio 02 — Análise Exploratória da Loja de Roupas

## Equipe
- Arthur Sousa Furtado
- Carlos Antônio Dos Santos Mello Junior
- Suene Michelle Miranda dos Santos

---

## 1. A base escolhida

Utilizamos a base `loja_roupas.csv`, que contém 509 registros de vendas de uma loja de roupas no período de 1º de março a 20 de junho de 2025. A base foi escolhida porque traz informações sobre categoria, produto, valor, forma de pagamento, data e horário da venda, cadastro do cliente e estado, permitindo analisar diferentes aspectos do negócio.

---

## 2. Perguntas investigadas

| Pergunta | Por que isso importa? |
|----------|----------------------|
| 1. Quais categorias e produtos geram maior faturamento? | Saber quais itens não podem faltar no estoque e quais merecem mais destaque. |
| 2. Como o faturamento e a quantidade de vendas evoluem ao longo dos meses? | Saber se as vendas estão crescendo ou caindo, para planejar promoções. |
| 3. Vendas de clientes cadastrados têm ticket médio diferente das vendas de clientes não cadastrados? (teste de hipótese) | Saber se vale a pena investir em um programa de cadastro de clientes. |

---

## 3. Preparação dos dados

- **Verificação:** a base possui 509 linhas e 11 colunas, sem valores nulos e sem linhas duplicadas.
- **Padronização:** as colunas de texto (categoria, produto, gênero do produto, forma de pagamento e cliente cadastrado) foram convertidas para letras maiúsculas.
- **Transformação:** da coluna `data` criamos as colunas dia, mês, ano e horário, para facilitar as análises por período.
- **Arquivo tratado:** os dados tratados foram salvos em `dados/loja_roupas_tratado_limpo.csv`. A base original continua sem alterações em `dados/loja_roupas.csv`.

---

## 4. Respostas

### Pergunta 1 — Categorias e produtos
A categoria Vestidos é a que mais fatura (R$ 31.464,90, cerca de 41% do total), seguida de Calças (R$ 23.153,82, cerca de 30%). Camisas fica em terceiro (20%) e Acessórios em último (9%). Os três produtos que mais faturam são vestidos: Vestido Estampado, Vestido Casual e Vestido Longo.

### Pergunta 2 — Evolução mensal

| Mês | Faturamento | Vendas |
|-----|-------------|--------|
| Março | R$ 22.617,76 | 148 |
| Abril | R$ 20.740,90 | 136 |
| Maio | R$ 20.331,23 | 125 |
| Junho (até o dia 20) | R$ 13.659,57 | 100 |

As vendas caíram de março a maio. Junho está incompleto na base, então não dá para comparar direto com os outros meses.

### Pergunta 3 — Teste de hipótese: clientes cadastrados têm ticket médio diferente?

- **Hipótese nula (H0):** o ticket médio é igual para clientes cadastrados e não cadastrados.
- **Hipótese alternativa (H1):** o ticket médio é diferente entre os dois grupos.
- **Nível de significância:** 5% (0,05).
- **Teste usado:** teste t para duas amostras independentes.

| Grupo | Vendas | Ticket médio |
|-------|--------|--------------|
| Cadastrados | 164 | R$ 165,76 |
| Não cadastrados | 345 | R$ 145,41 |

**Resultado:** o valor-p foi de 0,0714, maior que 0,05, então não rejeitamos a hipótese nula. Os clientes cadastrados gastaram em média R$ 20,35 a mais por venda, mas essa diferença não é estatisticamente significativa, ou seja, pode ter acontecido por acaso.

---

## Principais conclusões

1. Vestidos e Calças representam juntas cerca de 71% do faturamento da loja.
2. As vendas caíram de março (148 vendas) para maio (125 vendas).
3. O faturamento total foi de R$ 77.349,46, com ticket médio de R$ 151,96 e mediana de R$ 129,06.
4. Com esses dados, não dá para afirmar que clientes cadastrados gastam mais (valor-p = 0,0714).

---

## Reflexão

**O que ficou mais fácil em Python do que em planilhas?**
- Conferir se a base tinha valores nulos e duplicados com uma linha de código.
- Criar as colunas de dia, mês, ano e horário a partir da coluna de data.
- Agrupar os dados por categoria, produto e mês com o `groupby`.
- Fazer o teste de hipótese com um comando, o que seria bem difícil de fazer na planilha.
- Rodar tudo de novo do início ao fim sem precisar refazer nada na mão.

**Como a equipe dividiu o trabalho?**
- **Arthur Sousa** — responsável pelo carregamento e pela preparação dos dados.
- **Suene Michelle** — responsável pelas análises das Perguntas 1 e 2.
- **Carlos Junior** — responsável pelo teste de hipótese e pelas conclusões.

---

## Arquivos do projeto

- `dados/loja_roupas.csv` — base original, sem alterações
- `dados/loja_roupas_tratado_limpo.csv` — base tratada
- `desafio_loja_roupas.ipynb` — notebook com a análise completa
- `requirements.txt` — bibliotecas necessárias para rodar o notebook

## Como rodar

1. Instale as bibliotecas: `pip install -r requirements.txt`
2. Abra o notebook `desafio_loja_roupas.ipynb` e use a opção "Reiniciar e executar tudo".

O notebook precisa estar na mesma pasta que a pasta `dados/`.
