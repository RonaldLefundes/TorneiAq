# TorneiAq

Programa para realização de torneios.


Painel interativo para campeonatos entre amigos: pontos corridos, semifinais e final, num único arquivo HTML.

## O que ele faz

- **Configuração em passos (estilo FIFA 15):** Modo, Participantes, Times e Regras.
- **Participantes:** primeiro só os nomes das pessoas. Na classificação o jogador aparece em destaque e o time embaixo.
- **Times:** escolha entre *Times aleatórios* (seleciona os times do sorteio e o app distribui) ou *Escolha individual* (o app mostra “Time de Fulano”, depois “Time de Ciclano”, até todos terem time).
- **Menu e Sair:** botão Menu em todas as telas para voltar ao início e botão Sair na tela inicial.
- **Opções de formato:** nome, formato (grupos + mata-mata, pontos corridos ou só mata-mata), número de times (4 a 64), grupos, rodadas (só ida ou ida e volta) e a fase em que o mata-mata começa (final, semi, quartas, oitavas, 16 avos).
- **Banco de times no estilo FIFA:** 118 clubes filtrados por liga (Premier League, LaLiga, Bundesliga, Serie A, Ligue 1, Liga Portugal, Eredivisie, Brasileirão, outras da Europa, resto do mundo) e as 62 seleções das Copas de 2014, 2018, 2022 e 2026, filtradas por confederação e por Copa. Dá para sortear times ou usar uma lista inteira (por exemplo, as 32 da Copa 2022).
- **Escudos:** clubes com escudo nas cores do time e sigla; seleções com a bandeira.
- **Fase de grupos:** tabela ao vivo de cada grupo (vitória 3, empate 1; desempate por vitórias, saldo, gols pró e confronto direto). Se a vaga não fecha por grupo, entram os melhores colocados seguintes.
- **Chaveamento completo:** resumo dos grupos e mata-mata espelhado até a Grande Final no centro, com pênaltis em caso de empate e folgas quando o número de times não fecha a chave.
- **Meus campeonatos:** vários campeonatos salvos, nova edição com as mesmas pessoas (times em branco para sortear), galeria de campeões e ranking geral por jogador (títulos, vices, jogos, vitórias, gols e aproveitamento), além de backup em texto para guardar ou levar para outro aparelho.
- **Visual no estilo FIFA 15** na configuração e no campeonato: placares no estilo de transmissão, tabela e chaveamento escuros com destaque verde-limão.
- **Desfazer, apagar placares e começar do zero.** Os dados ficam salvos no navegador do aparelho.

## Instalar como app (iPhone e Android)

1. Abra **https://ronaldlefundes.github.io/TorneiAq/** no Safari (iPhone) ou no Chrome (Android).
2. Toque em **Compartilhar → Adicionar à Tela de Início**.
3. O TorneiAq aparece com ícone próprio, abre em tela cheia e funciona sem internet depois da primeira vez.

Cada aparelho guarda os próprios campeonatos. Para passar um campeonato para outra pessoa, use **🏆 Campeonatos → Backup**.

## Como usar

Abra o `index.html` em qualquer navegador. Não precisa instalar nada nem ter servidor.

Para publicar no GitHub Pages: no repositório, abra **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
