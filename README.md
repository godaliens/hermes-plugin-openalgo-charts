# openalgo-charts — plugin do Hermes Desktop

Gráfico de candles nativo no Hermes Desktop, construído sobre **OpenAlgo Charts 2.7.0**
(Apache-2.0, zero dependências), com dados públicos da **Binance USDⓈ-M futures** e
alertas de preço do próprio engine.

- Página: `/openalgo-charts` (linha **OpenAlgo** na sidebar + comando ⌘K)
- **Chip `OpenAlgo` na barra de informações** (`STATUSBAR_AREAS.right`): abre a UI web da
  plataforma no navegador padrão via `ctx.os.openExternal`. O ponto à esquerda é sonda de
  disponibilidade (fetch `no-cors` a cada 30 s: verde responde, vermelho não). A URL padrão
  é `http://127.0.0.1:5000` (loopback) ou sem URL até o usuário configurar — a escolha fica em
  `ctx.storage` (`webUrl`). O ping só começa quando uma URL for configurada.
- Fonte: `src/plugin.js` (importa a engine de `vendor/`) → **build** gera o `plugin.js`
  autocontido com a engine embutida. Motivo: o loader do desktop aceita **apenas**
  `@hermes/plugin-sdk`, `react` e `react/jsx-runtime`; import relativo (`./vendor/...`) é
  recusado em runtime com `unsupported imports`. `npm run build` faz esbuild + copia para
  `desktop/plugin.js`.
- Verificadores: `harness/verify.sh` (engine + 5 feeds + alerta em Chromium) e
  `harness/smoke.html` (carrega o **bundle buildado** via import map com stub do SDK e prova
  que ele avalia, registra as 6 contribuições e renderiza a página).
