# TorneiAq

Programa para realização de torneios.


O primeiro modelo é a **Copa DM**: um painel interativo para campeonatos entre amigos: pontos corridos, semifinais e final, num único arquivo HTML.

## O que ele faz

- **Nome editável:** toque no título para renomear a copa.
- **Tela inicial "Qual é o seu time?":** cada pessoa escolhe o seu time, que fica destacado na tabela, nos jogos e no chaveamento, com um resumo no topo (posição, pontos, situação e próximo jogo).
- **Formato ajustável:** de 4 a 32 times, número de grupos, classificados por grupo e jogos só de ida ou de ida e volta. Os jogos se geram sozinhos em rodadas.
- **Fase de grupos:** tabela de cada grupo ao vivo (vitória 3, empate 1; desempate por vitórias, saldo, gols pró e confronto direto).
- **Chaveamento completo:** resumo dos grupos e mata-mata espelhado (16 avos, oitavas, quartas, semis) até a Grande Final no centro. Se os classificados não fecham a chave, os melhores avançam direto. Empate no mata-mata vai para os pênaltis.
- **Desfazer, apagar placares e começar um campeonato novo.**
- Os dados ficam salvos no navegador (localStorage) do aparelho onde foram digitados.

## Como usar

Abra o `index.html` em qualquer navegador. Não precisa instalar nada nem ter servidor.

Para publicar no GitHub Pages: no repositório, abra **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
