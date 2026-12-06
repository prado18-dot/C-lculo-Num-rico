# Atividade III – Zeros de funções

Implementação e comparação de três métodos para encontrar raízes de funções:

- **Bisseção:** divide o intervalo ao meio a cada iteração, mantendo o subintervalo em que a função muda de sinal.
- **Newton:** usa a derivada da função para refinar a aproximação da raiz a cada passo.
- **Secante:** parecido com Newton, mas aproxima a derivada usando as duas últimas iterações, sem precisar derivar a função.

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| [Atividade III.ipynb](Atividade%20III.ipynb) | Notebook do Colab com a implementação dos métodos |
| [Atividade III.mathcha](Atividade%20III.mathcha) | Documento do Mathcha (editor de equações) com a parte matemática |
| [Atividade III.zip](Atividade%20III.zip) | Pacote compactado com o material da atividade |
| [Gifs/](Gifs/) | Animações da convergência de cada método |

## Como executar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prado18-dot/C-lculo-Num-rico/blob/main/03-Atividade-III/Atividade%20III.ipynb)

## Animações

Cada GIF mostra as iterações de um método aproximando-se da raiz de uma das funções testadas.

### Bisseção (f1)
![Método da bisseção aplicado a f1](Gifs/bissecao_f1.gif)

### Newton (f3)
![Método de Newton aplicado a f3](Gifs/newton_f3.gif)

### Secante (f2)
![Método da secante aplicado a f2](Gifs/secante_f2.gif)
