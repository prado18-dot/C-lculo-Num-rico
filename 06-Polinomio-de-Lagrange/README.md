# Polinômio de Lagrange

Interpolação polinomial pela **forma de Lagrange**: dados $n+1$ pontos $(x_i, y_i)$, constrói-se o polinômio de grau no máximo $n$ que passa por todos eles:

$$P(x) = \sum_{i=0}^{n} y_i \, L_i(x), \qquad L_i(x) = \prod_{\substack{j=0 \\ j \neq i}}^{n} \frac{x - x_j}{x_i - x_j}$$

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| [Atividade_Explanatoria_Interpolacao_Polinomial (1).ipynb](Atividade_Explanatoria_Interpolacao_Polinomial%20%281%29.ipynb) | Notebook do Colab com a explicação e a implementação |
| [Interpolação.py](Interpola%C3%A7%C3%A3o.py) | Script Python com o código |

## Como executar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/06-Polinomio-de-Lagrange/Atividade_Explanatoria_Interpolacao_Polinomial%20%281%29.ipynb)

<!-- FALTA ADICIONAR: um GIF em Gifs/ mostrando o polinômio se ajustando conforme os pontos são adicionados. -->
