# Método de Gauss-Seidel

Método **iterativo** para resolver sistemas lineares $Ax = b$. A partir de um chute inicial, cada componente da solução é recalculada usando os valores mais recentes já obtidos na mesma iteração, e o processo se repete até que o erro entre iterações consecutivas fique abaixo de uma tolerância.

A convergência é garantida, por exemplo, quando a matriz $A$ é estritamente diagonal dominante.

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| [Gauss_Seidel.ipynb](Gauss_Seidel.ipynb) | Notebook do Colab com a implementação do método |
| [Gauss-Seidel.py](Gauss-Seidel.py) | Script Python com o código |
| [Gauss-Seidel.pdf](Gauss-Seidel.pdf) | Documento em PDF sobre o método |

## Como executar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/05-Gauss-Seidel/Gauss_Seidel.ipynb)

<!-- FALTA ADICIONAR: um GIF em Gifs/ mostrando a convergência a cada iteração. -->
