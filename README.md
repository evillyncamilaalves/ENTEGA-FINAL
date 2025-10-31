# ENTEGA-FINAL
# Plataforma ONG Conecta — Entrega Final

**Desenvolvido por:** Camila Alves  
**Resumo:** Esta entrega consolida controle de versão profissional, conformidade com WCAG 2.1 (Nível AA), otimização para produção e deploy em ambiente de produção (GitHub Pages).

---

## Conteúdo do Repositório
- `src/` — código-fonte (HTML, CSS, JS, assets)
- `public/` — arquivos servidos em produção
- `build/` — artefatos gerados pelo processo de build
- `.github/` — templates e workflows (PR, Issues, CI/CD)
- `README.md` — este arquivo
- `LICENSE` — licença do projeto (recomendado MIT)

---

## Requisitos Implementados
1. **Controle de Versão (Git/GitHub)**
   - Estratégia: **GitFlow** (branches: `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`)
   - Commits semânticos: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `perf:`
   - Releases seguindo **Versionamento Semântico** `vMAJOR.MINOR.PATCH` (ex: `v1.0.0`)

2. **Acessibilidade (WCAG 2.1 AA)**
   - Navegação por teclado em todos os componentes
   - Estrutura semântica correta
   - Contraste mínimo 4.5:1 para texto normal
   - Suporte para leitores de tela (roles, aria-labels, aria-live)
   - Versão de alto contraste e Modo Escuro acessível

3. **Otimização para Produção**
   - Minificação de CSS, JS e HTML
   - Compressão e otimização de imagens (webp)
   - Build automatizado via GitHub Actions

---

## Como rodar localmente
Pré-requisitos: Node.js >=16, npm ou yarn

```bash
git clone https://github.com/SEU_USUARIO/plataforma-ong-conecta.git
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 5000",
    "lint": "eslint src --ext .js,.ts,.jsx,.tsx",
    "format": "prettier --write .",
    "test": "vitest",
    "analyze:accessibility": "npx axe-core ./public/index.html",
    "compress:images": "node scripts/imagem-compress.js"
  }
}
# Criar feature
git checkout develop
git pull origin develop
git checkout -b feature/nome-da-feature

# Commit semântico
git add .
git commit -m "feat(login): adicionar validação de campos"

# Abrir PR para develop
git push origin feature/nome-da-feature
---

## 2️⃣ `.github/workflows/ci.yml`  
```yaml
name: CI / Build & Deploy

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ develop ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install deps
        run: npm ci
      - name: Build
        run: npm run build
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install deps
        run: npm ci
      - name: Build
        run: npm run build
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
## Descrição
<!-- O que foi implementado? -->

## Checklist
- [ ] Código testado localmente
- [ ] Acessibilidade (tab, aria, labels) verificada
- [ ] Linter/Format aplicado
- [ ] Build livre de erros

## Como testar
1. Passo 1
2. Passo 2

## Screenshots / Demo
name: Bug report
about: Reportar um bug encontrado no projeto
title: "[BUG] "
labels: bug
assignees: ''

---

**Descrição**
Passos para reproduzir:
1.
2.
3.

**Comportamento esperado**

**Comportamento observado**

**Ambiente**
- Browser:
- Versão:
const openBtn = document.querySelector('#openModal');
const closeBtn = document.querySelector('#closeModal');
const modal = document.querySelector('#modal');

openBtn.addEventListener('click', () => {
  modal.style.display = 'block';
  modal.setAttribute('aria-hidden', 'false');
  modal.querySelector('button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])').focus();
});

closeBtn.addEventListener('click', () => {
  modal.style.display = 'none';
  modal.setAttribute('aria-hidden', 'true');
  openBtn.focus();
});

document.addEventListener('keydown', (e) => {
  if (e.key === 'Escape' && modal.getAttribute('aria-hidden') === 'false') {
    closeBtn.click();
  }
});
:root{
  --bg: #ffffff;
  --text: #222222;
  --primary: #0b63d6;
}

[data-theme="dark"]{
  --bg: #0b0b0b;
  --text: #f1f1f1;
  --primary: #4aa3ff;
}

[data-theme="high-contrast"]{
  --bg: #000000;
  --text: #ffffff;
  --primary: #ffff00;
  filter: contrast(1.4);
}

.theme-toggle { position: fixed; bottom: 1rem; right: 1rem; }
const imagemin = require('imagemin');
const mozjpeg = require('imagemin-mozjpeg');
const pngquant = require('imagemin-pngquant');
const webp = require('imagemin-webp');

(async () => {
  await imagemin(['src/assets/*.{jpg,png}'], {
    destination: 'public/assets',
    plugins: [
      mozjpeg({quality: 75}),
      pngquant({quality: [0.6, 0.8]})
    ]
  });

  await imagemin(['src/assets/*.{jpg,png}'], {
    destination: 'public/assets/webp',
    plugins: [
      webp({quality: 75})
    ]
  });
})();
cd plataforma-ong-conecta
npm install
npm run dev
