# Seis apertos de mão

Uma página para testar a teoria dos seis graus de separação na prática: você adiciona
pessoas, liga quem se conhece, marca uma figura histórica — e vê quantos apertos de mão
separam cada um dela.

**→ [Abrir a página](https://jpbarbosa44.github.io/handshake-graph/)**

## Como funciona

A figura histórica fica no centro da prancha. As outras pessoas são distribuídas em anéis
concêntricos `I`–`VI` pela distância até ela, calculada por busca em largura (BFS) no
grafo. O anel em que alguém cai **é** o grau de separação — o layout não é decorativo.

O anel `VI` é tracejado em latão: é o limite da teoria. Quem ainda não tem nenhum caminho
até o centro espera na faixa pontilhada de fora.

- **Explorar** — clique numa pessoa para ver a cadeia dela até a figura; arraste para reorganizar.
- **Ligar** — clique em duas pessoas para dar o aperto de mão entre elas. Clicar no mesmo par desfaz.
- O resumo no topo conta quantos estão dentro dos seis, o grau médio e quem está mais longe.

## Rodando

Um arquivo, sem dependências e sem build:

```
xdg-open index.html
```

## Detalhes

- **Sem persistência, por decisão de projeto.** O estado vive só em memória; recarregar a
  página devolve a rede de exemplo.
- Só uma figura histórica ocupa o centro por vez. Várias pessoas podem ser marcadas como
  históricas e você troca qual está no centro, mas um BFS com várias origens embaralharia a
  contagem de graus, que é justamente o que a página existe para mostrar.
- A rede de exemplo é uma cadeia geracional de 5 apertos até Santos Dumont. As pessoas do
  meio são fictícias — é material de demonstração, não registro histórico.
