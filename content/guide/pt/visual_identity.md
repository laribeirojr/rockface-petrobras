# Identidade visual

## Para que serve

Esta edição mostra os programas na identidade visual da instituição: a sua logo no alto de cada programa, as suas cores
nas abas, nos ícones, nos botões e nas seleções, o nome da edição na barra de status e na página inicial, e as logos do
RockFace, dos cinco programas, da Mio e da janela de scripts nas cores da edição.

## Antes de começar

* A identidade vem com os instaladores desta edição e é a única que eles mostram.

## Passo a passo

1. Abra qualquer programa: o cabeçalho com a logo e a faixa fica no alto da janela.
2. **Exibir → Tema escuro** escurece a janela; o cabeçalho com a logo fica branco, o fundo para o qual a logo foi
   desenhada.

## Opções

| Onde | O que muda |
|---|---|
| **Exibir → Tema escuro** | A paleta clara ou escura da edição. |
| O instalador da edição | A identidade dos programas. |

## Como funciona

O instalador da edição traz a logo da instituição e as logos da própria edição. A identidade define a paleta da
interface (janela branca, as cores da instituição nas ações, na aba ativa e na seleção, com o texto sempre com contraste
de 4,5:1 ou mais) e coloca um cabeçalho acima da faixa de botões ou das barras de ferramentas: a logo à esquerda, o
programa e o projeto aberto à direita, e uma faixa fina nas cores da instituição. Os ícones das janelas e da barra de
tarefas, a logo da página inicial, os botões que abrem os programas e os atalhos do instalador usam as logos da edição.

## Por script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.logo("atlas", 256)             # o arquivo da logo do Atlas nesta edição (PNG de 256 px)
```

## Limites e problemas comuns

* As figuras e relatórios exportados mantêm os seus próprios estilos; a identidade muda só as janelas.

## Cobertura

O12 (a identidade visual de uma edição).
