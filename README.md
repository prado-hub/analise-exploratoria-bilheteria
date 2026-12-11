# Análise Exploratória de Bilheteria: Top 500 Filmes

Análise exploratória de dados (EDA) em Python sobre os 500 filmes com maior orçamento de produção. O objetivo é entender **o que se relaciona com a receita de um filme** e **como a bilheteria se distribui entre títulos, gêneros e anos**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado-hub/analise-exploratoria-bilheteria/blob/main/analise_exploratoria_bilheteria.ipynb)

> 📓 Notebook: [`analise_exploratoria_bilheteria.ipynb`](analise_exploratoria_bilheteria.ipynb)

## Ferramentas

- **Python** com **pandas** e **NumPy** para limpeza, agregação e cálculo de indicadores
- **Matplotlib** e **Seaborn** para visualização (mapas de calor, barras, pizza/rosca, série temporal)
- **Google Colab** como ambiente de execução

## Base de dados

Arquivo `top-500-movies.csv`, com uma linha por filme e estas colunas:

| Coluna | Descrição |
|---|---|
| `rank` | Posição no ranking de custo de produção |
| `title`, `release_date`, `year` | Título, data e ano de lançamento |
| `production_cost` | Custo de produção (USD) |
| `domestic_gross` | Bilheteria doméstica, EUA (USD) |
| `worldwide_gross` | Bilheteria mundial (USD) |
| `opening_weekend` | Bilheteria do fim de semana de estreia (USD) |
| `theaters` | Número de salas |
| `runtime` | Duração (min) |
| `genre`, `mpaa` | Gênero e classificação indicativa |

**Fonte:** [Top 500 Movies by Production Budget](https://www.kaggle.com/datasets/mitchellharrison/top-500-movies-budget) (Kaggle, mitchellharrison), com dados coletados do site [The Numbers](https://www.the-numbers.com/movie/budgets/all). Licença CC0 (domínio público). Os valores não são corrigidos pela inflação.

**Limpeza:** registros com valores nulos foram removidos (`dropna`) antes da análise, restando **474 filmes**.

## Perguntas respondidas

1. Como as variáveis numéricas (custo, bilheterias, estreia, salas, duração, ano) se correlacionam? (Pearson + mapa de calor)
2. Quais são os 20 filmes com maior custo de produção e os 20 com maior bilheteria mundial?
3. A quais gêneros pertencem esses filmes?
4. Qual a média de arrecadação dos 20 filmes de maior bilheteria mundial?
5. Como a arrecadação se distribui entre esses 20 filmes?
6. Qual o percentual de participação de cada um deles, entre si e no total da base?
7. Como evoluiu a arrecadação mundial total nos últimos 25 anos? (série temporal)
8. Qual a média de arrecadação dos 20 filmes de **ação** de maior bilheteria?
9. Qual o custo médio de produção dos 20 filmes de **aventura** de maior bilheteria?
10. Qual o percentual de participação de cada gênero na bilheteria mundial?

## Principais resultados

- **A estreia indica o resultado:** a bilheteria do fim de semana de estreia tem forte correlação com a bilheteria doméstica (**r = 0,89**) e com a mundial (**r = 0,82**).
- **O mercado doméstico acompanha o mundial:** a correlação entre as duas bilheterias é de **r = 0,93**.
- **O orçamento pesa, mas não decide sozinho:** o custo de produção tem correlação moderada com a bilheteria mundial (**r = 0,56**).
- **Concentração por gênero:** **Ação (44,4%)** e **Aventura (43,9%)** somam cerca de **88%** da bilheteria mundial da base. Em seguida vêm Drama (3,9%) e Thriller/Suspense (3,7%).
- **Os 20 maiores sucessos:** média de **US$ 1,68 bilhão** de arrecadação mundial por filme, liderados por *Avatar* (US$ 2,91 bi) e *Avengers: Endgame* (US$ 2,80 bi).
- Os 20 filmes de ação de maior bilheteria arrecadaram em média **US$ 1,51 bilhão**. Os 20 de aventura de maior bilheteria custaram em média **US$ 202,4 milhões** para produzir.

## Como executar

```bash
git clone https://github.com/prado-hub/analise-exploratoria-bilheteria.git
cd analise-exploratoria-bilheteria
pip install -r requirements.txt
jupyter notebook analise_exploratoria_bilheteria.ipynb
```

O arquivo `top-500-movies.csv` já está no repositório. Pelo botão **Open in Colab**, o notebook baixa a base automaticamente do GitHub, sem nenhuma configuração.

