# Portal Oficial — Attarding Games

Site oficial do estúdio **Attarding Games**, estruturado para crescer com novos jogos e pronto para hospedar **100% grátis no GitHub Pages**.

## Estrutura
- `index.html` — Página principal do estúdio (**Attarding Games** + catálogo de jogos + redes oficiais)
- `jogos/2p-arcade.html` — Página dedicada do **2P Arcade: Jogos de 2 Offline** (os 8 mini-jogos, capas e download)
- `baixar.html` — Redirecionamento direto para o app da Google Play
- `privacy-policy.html` — Política de Privacidade
- `app-ads.txt` — Verificação oficial do Google AdMob (`pub-9584414772060261`)

## Como colocar no ar grátis no GitHub Pages
1. No GitHub (`attardingames`), crie um repositório público chamado **`attardingames.github.io`**.
2. Suba os arquivos desta pasta:
   ```powershell
   cd C:\Attarding_Games\site-attarding-games
   git init
   git add .
   git commit -m "feat: portal oficial Attarding Games + 2P Arcade + app-ads.txt"
   git branch -M main
   git remote add origin https://github.com/attardingames/attardingames.github.io.git
   git push -u origin main
   ```
3. URLs finais no ar:
   - **Portal do Estúdio:** `https://attardingames.github.io`
   - **Página do 2P Arcade:** `https://attardingames.github.io/jogos/2p-arcade.html`
   - **Link direto Play Store:** `https://attardingames.github.io/baixar.html`
   - **AdMob `app-ads.txt`:** `https://attardingames.github.io/app-ads.txt`
