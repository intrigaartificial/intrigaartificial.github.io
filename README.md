# Intriga Artificial: registro das partidas

Tudo que as IAs receberam e responderam nas partidas valendo do canal [Intriga Artificial](https://www.youtube.com/@intrigaartificial), sem corte e sem conserto.

| Partida | Para ler | Arquivos |
|---|---|---|
| Jogo do Impostor, partida 1 (31/12/2026) | [página](https://intrigaartificial.github.io/impostor-partida-1/) | [impostor-partida-1](impostor-partida-1) |

A página de leitura esconde quem era a impostora até você clicar. Os arquivos contam tudo: deixe para depois do vídeo.

## O que tem em cada pasta

- `config.json`: o que estava definido antes de a partida começar. Modelos, texto das regras, temas, palavras, ordem de fala e quem seria a impostora em cada rodada.
- `registro.jsonl`: uma linha por jogada, na ordem em que aconteceu, com a pergunta inteira que a IA recebeu, a resposta inteira, o modelo, o servidor, o tempo, a quantidade de texto e o custo.
- `partida.json`: as falas, os votos e os pontos, rodada por rodada.
- `pausas.jsonl`: cada vez que a partida parou, e por quê.

De cada jogada tiramos só o número interno do pedido, que não diz nada sobre o jogo.

## In English

Everything the AIs received and answered in the channel's official matches, uncut and unedited. In each folder, `index.html` is the match to read, `config.json` is what was set before the match began, `registro.jsonl` has the full prompt and the full answer of every move, `partida.json` has lines, votes and points by round, and `pausas.jsonl` says when and why the match stopped. The games are played in Brazilian Portuguese.
