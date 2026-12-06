# Erro de Interpolação

Análise do erro cometido ao aproximar uma função por um polinômio interpolador, comparando o valor interpolado com o valor real. Para uma função suficientemente derivável, o erro teórico é

$$E(x) = f(x) - P_n(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} \prod_{i=0}^{n} (x - x_i), \quad \xi \in [x_0, x_n]$$

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| [Tarefa_Interpolacao_Erros (1).ipynb](Tarefa_Interpolacao_Erros%20%281%29.ipynb) | Notebook do Colab com a tarefa |
| [Erro Interpolação.py](Erro%20Interpola%C3%A7%C3%A3o.py) | Script Python com o código |
| [Imagens/](Imagens/) | Gráficos gerados pelo código |

## Como executar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/07-Erro-Interpolacao/Tarefa_Interpolacao_Erros%20%281%29.ipynb)

## Resultados

![Interpolação dos dados de temperatura](Imagens/Temperatura1.png)

<!-- FALTA ADICIONAR: as demais imagens da pasta Imagens, se houver (usar o nome exato do arquivo). -->
<!-- FALTA ADICIONAR: um GIF em Gifs/ mostrando como o erro varia com o número de pontos. -->
