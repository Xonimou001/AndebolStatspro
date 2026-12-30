# Andebol Stats PRO 3.0

Aplicação de estatísticas de andebol ao vivo para treinadores. Funciona no browser, em português (Portugal), guarda os dados localmente e pode ser instalada como PWA.

## Versão online

**https://xonimou001.github.io/AndebolStatspro/**

## Os 8 pilares do treinador

1. **Registo 1 toque** — Modo Banco sem scroll, para fechar o lance em 1 ou 2 toques.
2. **Minutos jogados e substituições** — controlo do 7 em campo e tempo de jogo por atleta.
3. **Mapa de remates, guarda-redes e dossiê de adversários** — zonas da baliza, tendências de GR e scouting acumulado.
4. **Exclusões de 2 min, cartões e descontos de tempo** — relação numérica, limites de timeout e alertas de jogo.
5. **Vídeo sincronizado** — YouTube ou ficheiro local, com salto para cada lance.
6. **Relatórios de treinador** — Intervalo 30s, pós-jogo, Anexo IV e leitura de formação.
7. **PWA offline, proteção de dados e fusão** — `sw.js`, `manifest.webmanifest`, backup e junção de JSON de outro dispositivo.
8. **Exportação profissional** — PDF A4 com mapas e Excel `.xlsx`.

## Utilização offline

Abre o site no pavilhão e, se o browser o permitir, instala a aplicação. Também podes descarregar `index.html` e abri-lo diretamente: o ficheiro é autónomo e os dados ficam no armazenamento local do browser.

Os ficheiros PWA (`manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) permitem instalação e cache offline quando a app é servida por HTTP/HTTPS.
