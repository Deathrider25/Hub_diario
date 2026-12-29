# Hub Diário — v3.0 (Base Jardim Urbano)

Aplicativo PWA offline-first com módulos isolados via **IndexedDB**, pronto para hospedagem no **GitHub Pages**.

## Estrutura
- `index.html` — Hub principal (`hub_diario_db`)
- `mod_jardim_urbano/index.html` — Módulo Jardim Urbano (`jardim_urbano_db`, prefixos `URB, PRG, ADB, REC, LOC`)
- `manifest.json` / `sw.js` — Configuração PWA e cache offline
- `tests.html` — Smoke tests rápidos
- `icons/generate.html` — Gerador offline de `icon-192.png` e `icon-512.png`
- `.github/workflows/pages.yml` — Deploy automático no GitHub Pages
- `.nojekyll` — Desativa processamento Jekyll no GitHub Pages

## Publicar no GitHub Pages
1. Envie estes arquivos para a branch `main` do seu repositório.
2. Em **Settings → Pages**, selecione **GitHub Actions** como fonte (Source).
3. O workflow `pages.yml` publicará automaticamente o site.
