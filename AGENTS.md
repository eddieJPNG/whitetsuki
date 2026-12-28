# AGENTS.md — Guia de Agente para o Projeto `xiavampire` (TsukiWhite)

Regras operacionais, técnicas e de segurança para agentes de IA atuando neste repositório.

---

## 1. Contexto

- **O que é:** Portfólio Link-in-Bio de página única, **HTML/CSS puro** (sem `package.json`, sem build, sem JavaScript no cliente).
- **Deploy:** Vercel (estático) com headers de segurança em `vercel.json`.
- **Documentos de referência:** `SDD.md` (especificação), `SPRINTS.md` (plano), `SECURITY.md` (segurança — **fonte autoritativa de CSP/headers**), `ARCH.md` (arquitetura), `README.md` (comandos e QA).
- **Fonte dos links:** `URLS.txt` (prevalece sobre a ordem de links descrita em `SDD.md`/`ARCH.md` desde 2026-12-28).
- **Identidade na página:** título `TsukiWhite` (não `xiavampire`), avatar em `assets/img/avatar.webp`.

---

## 2. Comandos reais

```bash
python3 -m http.server 4173                                  # servidor local
npx --yes html-validate index.html                           # validação de HTML
# Lighthouse (sem Chrome global; binário do Playwright):
CHROME_PATH="$HOME/.cache/ms-playwright/chromium-1260/chrome-linux64/chrome" \
  npx --yes lighthouse http://localhost:4173/ --only-categories=performance,accessibility,best-practices,seo \
  --output=json --output-path=/tmp/lighthouse.json \
  --chrome-flags="--headless=new --no-sandbox --disable-gpu --user-data-dir=/tmp/lh-profile" --quiet
```

- **`--user-data-dir` é obrigatório:** sem ele, o Chrome/Lighthouse cria diretórios lixo com nome literal tipo `C:\Users\...` na raiz do repositório.

- Não há `npm run build/dev` — **não crie `package.json`** nem pipeline artificial.
- **Cuidado com a rede:** `storage.googleapis.com` está bloqueado (403); downloads de Chrome falham. Chromium está em `~/.cache/ms-playwright/` (instalar via `npx playwright install chromium` se necessário). `fonts.googleapis.com`/`fonts.gstatic.com` funcionam.
- Ordem de verificação antes de concluir: `html-validate` → Lighthouse → conferir links e `rel` no diff.

---

## 3. Mapa de arquivos (real)

```text
/
├── index.html              # Página única — SVGs inline, NENHUM <script> ou style inline
├── vercel.json             # Headers de segurança — NUNCA remover/enfraquecer
├── URLS.txt                # URLs reais dos perfis (edição de links começa aqui)
├── assets/
│   ├── css/global.css      # Único CSS: @font-face + design tokens + estilos
│   ├── fonts/*.woff2       # Fontes auto-hospedadas (Inter variável, Playfair Display)
│   └── img/avatar.webp · favicon.ico
└── SDD.md · SPRINTS.md · ARCH.md · SECURITY.md · README.md · AGENTS.md
```

---

## 4. Regras de UI/UX (fidelidade)

- Container centralizado (`min-height: 100dvh`), largura máxima dos botões `420px`, altura `56px`, raio `10px`, espaçamento `12px`.
- Avatar `112px` circular com borda `2px solid #C04CE0`; título `TsukiWhite` em serifada (Playfair Display).
- Divisores com losango central; traço decorativo no topo.
- Ordem dos links: **1. Fanvue (primário, gradiente `#E11DCE → #9B00E8`, badge `EXCLUSIVE`)** · 2. Patreon · 3. Ko-fi · 4. X · 5. Instagram.
- Botões secundários: superfície `rgba(255,255,255,.78)`, ícone à esquerda, texto central, seta `→` à direita.
- Fundo lilás/rosa radial (`#F3D1F4`/`#F8E3F8`/`#F1B8F3`), texto roxo escuro (`#4A1D5B`/`#2E0F3A`).
- Tokens de cor/dimensão ficam em `:root` do `global.css` — editar tokens, não valores soltos.
- Acessibilidade: contraste WCAG AA (título do botão primário é 19px bold — limiar 3:1, medido 3.99:1; não reduzir o tamanho sem reavaliar contraste), `:focus-visible`, `aria-label` em ícones e links, breakpoints `375/768/1440px`.

---

## 5. Guardrails de segurança (OBRIGATÓRIO)

### 5.1 Links externos
Todo link externo:
```html
<a href="https://..." target="_blank" rel="noopener noreferrer nofollow external" aria-label="...">
```
- **`aria-label` DEVE conter o texto visível do link** (ex.: `Fanvue Exclusive (abre em nova aba)`) — sem isso, o Lighthouse falha em `label-content-name-mismatch`.
- Proibido: omitir `noopener`/`noreferrer`, `javascript:` em `href`, URLs com tokens/credenciais/parâmetros de query.

### 5.2 CSP e headers (`vercel.json`)
- Basemline válida em `SECURITY.md` §6.2 — o exemplo do `SDD.md` é mais frouxo (`style-src 'unsafe-inline'`, Google Fonts); **siga o `SECURITY.md`**.
- Nunca adicionar `'unsafe-eval'`; `'unsafe-inline'` nunca em `script-src`.
- Consequência prática: **nenhum `<style>`/`style=` inline no HTML** e fontes sempre auto-hospedadas (`font-src 'self'`), senão a CSP quebra a página.
- Não remover: HSTS, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, `CORP`.

### 5.3 Segredos e supply chain
- Nunca commitar `.env`, tokens ou credenciais; não adicionar dependências sem necessidade (não há lockfile — não há npm no projeto).
- Proibido executar comandos destrutivos (`rm -rf`, force push em `main`, alteração de DNS) sem instrução explícita.

---

## 6. Fluxo de trabalho

1. **Ler antes de editar:** `SDD.md`, `SECURITY.md`, `README.md` e o arquivo afetado.
2. Alterações pequenas e rastreáveis; não reescrever arquivos inteiros sem necessidade.
3. Após mudanças de UI: `html-validate` + Lighthouse local + conferir `rel` seguro nos links do diff.
4. Atualizar `SDD.md`/`SPRINTS.md` apenas quando solicitado ou quando a mudança os tornar inconsistentes.
5. Deploy/push em produção **somente com confirmação do usuário**.

---

## 7. Definition of Done

- [ ] Layout fiel e responsivo (375 / 768 / 1440px).
- [ ] Todos os links externos com `rel="noopener noreferrer nofollow external"` e `aria-label` contendo o texto visível.
- [ ] `vercel.json` íntegro; página sem `<script>`, sem estilo inline, sem violações de CSP.
- [ ] `html-validate` sem erros; Lighthouse ≥ 95 nas 4 categorias (local).
- [ ] Sem erros básicos de acessibilidade (contraste, foco visível, `aria-label`).
- [ ] Nenhum segredo, tracker ou dependência supérflua adicionada.

---

## 8. Comportamentos proibidos

- Criar backend, login, formulários, analytics ou scripts de terceiros.
- Remover/afrouxar headers de segurança para "facilitar" o funcionamento.
- Alterar ordem, textos ou identidade visual dos links sem instrução explícita.
- Criar `package.json`/build desnecessário para este projeto estático.
