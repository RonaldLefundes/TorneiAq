# TorneiAq

Programa para realização de torneios.


O primeiro modelo é a **Copa DM**: um painel interativo para campeonatos entre amigos: pontos corridos, semifinais e final, num único arquivo HTML.

## O que ele faz

- **Nome editável:** toque no título para renomear a copa.
- **Times configuráveis:** de 4 a 10 times. Os jogos se geram sozinhos, divididos em rodadas, e cada time enfrenta todos os outros uma vez.
- **Classificação ao vivo:** vitória vale 3 pontos e empate vale 1. Desempate por vitórias, saldo de gols, gols pró e confronto direto.
- **Percurso dos times:** gráfico de pontos por rodada, resultado de cada jogo por time e quadro de confrontos.
- **Mata-mata automático:** 1º contra 4º e 2º contra 3º nas semifinais, depois a final. Se der empate, aparecem campos para os pênaltis.
- **Desfazer, apagar placares e começar um campeonato novo.**
- Os dados ficam salvos no navegador (localStorage) do aparelho onde foram digitados.

## Como usar

Abra o `index.html` em qualquer navegador. Não precisa instalar nada nem ter servidor.

Para publicar no GitHub Pages: no repositório, abra **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
