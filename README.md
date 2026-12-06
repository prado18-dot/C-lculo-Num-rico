# Cálculo Numérico

Repositório da disciplina de **Cálculo Numérico**: atividades, notebooks do Google Colab, scripts em Python e visualizações (gráficos e GIFs) de cada tópico estudado.

Cada tópico tem uma pasta própria com um `README.md` que descreve o conteúdo, explica os arquivos e traz o botão para abrir o notebook direto no Colab.

## Tópicos

<!-- REVISAR: confirmar as descrições das Atividades I, II e de Planos e Sistemas -->

| # | Tópico | Resumo | Colab |
|---|--------|--------|-------|
| 01 | [Atividade I](01-Atividade-I/) | Análise de erros (absoluto e percentual) aplicada a dados de vazão | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/01-Atividade-I/Atividade%20I.ipynb) |
| 02 | [Atividade II](02-Atividade-II/) | Perfil de velocidade e velocidade máxima | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/02-Atividade-II/Atividade%20II.ipynb) |
| 03 | [Atividade III](03-Atividade-III/) | Zeros de funções: bisseção, Newton e secante | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/03-Atividade-III/Atividade%20III.ipynb) |
| 04 | [Planos e Sistemas](04-Planos-e-Sistemas/) | Sistemas lineares e sua interpretação geométrica como planos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/04-Planos-e-Sistemas/Planos_e_sistemas.ipynb) |
| 05 | [Gauss-Seidel](05-Gauss-Seidel/) | Método iterativo para resolução de sistemas lineares | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/05-Gauss-Seidel/Gauss_Seidel.ipynb) |
| 06 | [Polinômio de Lagrange](06-Polinomio-de-Lagrange/) | Interpolação polinomial pela forma de Lagrange | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/06-Polinomio-de-Lagrange/Atividade_Explanatoria_Interpolacao_Polinomial%20%281%29.ipynb) |
| 07 | [Erro de Interpolação](07-Erro-Interpolacao/) | Análise do erro da interpolação polinomial | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/07-Erro-Interpolacao/Tarefa_Interpolacao_Erros%20%281%29.ipynb) |

## Prévia: zeros de funções (Atividade III)

<p align="center">
  <img src="03-Atividade-III/Gifs/bissecao_f1.gif" width="30%" alt="Método da bisseção">
  <img src="03-Atividade-III/Gifs/newton_f3.gif" width="30%" alt="Método de Newton">
  <img src="03-Atividade-III/Gifs/secante_f2.gif" width="30%" alt="Método da secante">
</p>

## Estrutura do repositório

```
.
├── 01-Atividade-I/
├── 02-Atividade-II/
├── 03-Atividade-III/
├── 04-Planos-e-Sistemas/
├── 05-Gauss-Seidel/
├── 06-Polinomio-de-Lagrange/
└── 07-Erro-Interpolacao/
```

Dentro de cada pasta há o notebook (`.ipynb`), o script Python (`.py`) e, quando existem, as pastas com imagens e GIFs gerados pelo código.

## Como executar

- **No Colab (recomendado):** clique no botão "Open In Colab" do tópico desejado e execute as células em ordem.
- **No computador:** clone o repositório e abra o `.ipynb` com Jupyter, ou rode o `.py` com `python nome_do_arquivo.py`.
