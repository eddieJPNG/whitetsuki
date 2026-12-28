# TsukiWhite — Link-in-Bio estático

Página única (Link-in-Bio) em HTML/CSS puro, sem backend, sem JavaScript e sem
dependências. Deploy na Vercel com headers de segurança estritos.

**Documentação:** `SDD.md` (especificação), `ARCH.md` (arquitetura),
`SECURITY.md` (segurança), `SPRINTS.md` (plano), `AGENTS.md` (regras para agentes).

## Estrutura

```text
/
├── index.html                  # Página única (SVGs inline, sem <script>)
├── vercel.json                 # Headers de segurança — NUNCA remover
├── assets/
│   ├── css/global.css          # Design tokens + estilos (único CSS)
│   ├── fonts/                  # Fontes auto-hospedadas (woff2, subset latin)
│   │   ├── inter-latin.woff2
│   │   └── playfair-display-latin.woff2
│   └── img/
│       ├── avatar.webp         # Avatar 256px, convertido de ICON.jpg (sem EXIF)
│       └── favicon.ico         # ICO multi-tamanho (16/32/48, PNG-encoded)
├── URLS.txt                    # URLs reais dos perfis (fonte dos links)
└── SDD.md / ARCH.md / SECURITY.md / SPRINTS.md / AGENTS.md
```

Não há `package.json` de propósito: o projeto é HTML/CSS puro (ver `AGENTS.md` §3).

## Comandos

```bash
# Servidor local (porta 4173)
python3 -m http.server 4173

# Validação de HTML
npx --yes html-validate index.html

# Lighthouse (requer Chrome/Chromium; usa CHROME_PATH se não houver Chrome global)
# --user-data-dir é obrigatório, senão o Chrome cria diretórios lixo no repositório
CHROME_PATH="$HOME/.cache/ms-playwright/chromium-1260/chrome-linux64/chrome" \
  npx --yes lighthouse http://localhost:4173/ \
  --only-categories=performance,accessibility,best-practices,seo \
  --output=json --output-path=/tmp/lighthouse.json \
  --chrome-flags="--headless=new --no-sandbox --disable-gpu --user-data-dir=/tmp/lh-profile" --quiet
```

> Observação: o servidor `python3` não aplica o `vercel.json`. Os headers de
> segurança só existem em produção (ou em qualquer servidor que leia o
> `vercel.json`). Para testá-los localmente, use `npx --yes serve -l 4173` com
> um proxy que aplique os headers, ou valide direto na Vercel.

## Links (fonte: `URLS.txt`)

Ordem da página — `Fanvue` é o botão primário com badge `EXCLUSIVE`:

| # | Rótulo | URL | Estilo |
|---|--------|-----|--------|
| 1 | Fanvue | https://www.fanvue.com/girlfromtsuki | primário (gradiente) |
| 2 | Patreon | https://www.patreon.com/cw/TsukiWhite | secundário |
| 3 | Ko-fi | https://ko-fi.com/tsukiwhite | secundário |
| 4 | X | https://x.com/girlfromtsuki | secundário |
| 5 | Instagram | https://www.instagram.com/girlfromtsuki/ | secundário |

Para alterar um link: edite `URLS.txt` **e** as duas ocorrências em `index.html`
(botão + ícone social). Não há edição em runtime.

> Os documentos `SDD.md`/`ARCH.md` descrevem o conjunto original de links
> (OnlyFans/Instagram/Twitch/Throne). O conjunto atual do `URLS.txt` prevalece
> desde a implementação do Sprint 1.

## Identidade

- Título: **TsukiWhite** (fonte Playfair Display 700).
- Avatar: `assets/img/avatar.webp` (origem `ICON.jpg`, recorte quadrado 412px → 256px, EXIF removido).
- Fontes auto-hospedadas: Inter (variável) e Playfair Display — nenhum
  request externo, atende o CSP `font-src 'self'`.

## Segurança implementada (Sprint 3)

- `vercel.json` com CSP (`default-src 'self'`, sem `unsafe-inline`/`unsafe-eval`),
  HSTS, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`,
  `Permissions-Policy`, `COOP` e `CORP` (baseline do `SECURITY.md` §6.2).
- Página sem `<script>`, sem estilos inline e sem URLs externas de assets —
  a CSP não precisa de nenhuma exceção.
- Todos os 10 links (`5 botões + 5 ícones sociais`) com
  `target="_blank" rel="noopener noreferrer nofollow external"` e `aria-label`.

## QA executado (2026-12-28)

| Verificação | Resultado |
|---|---|
| `html-validate` | 0 erros |
| Lighthouse (local) | Performance 100 · Acessibilidade 100 · Boas Práticas 100 · SEO 100 |
| Auditorias binárias do Lighthouse | nenhuma falha |
| Links externos (5) | todos HTTP 200 |
| Contraste WCAG AA | cards 15.6:1 · badge 6.5:1 · texto 9.4:1 · gradiente 3.99:1 (texto grande 19px bold, limiar 3:1) |
| CSP (análise estática) | sem `<script>`, sem `style=`, sem `javascript:` |
| Assets referenciados | todos existem |

## Deploy (pendente — requer sua conta)

1. Importe o repositório na Vercel (Framework Preset: *Other*; Build vazio;
   Output Directory: `.`).
2. Push em `main` → deploy de produção; PRs → Preview (protegido).
3. Pós-deploy obrigatório:
   - [ ] securityheaders.com → nota **A**
   - [ ] Mozilla Observatory → A/B+
   - [ ] Console do navegador sem violações de CSP
   - [ ] Lighthouse na URL pública ≥ 95 em todas as categorias
   - [ ] 5 links testados na página publicada
4. Domínio customizado + DNS conforme painel da Vercel (SSL/HSTS automático).

## Decisão de implementação vs. documentação

| Tema | Decisão | Fonte |
|---|---|---|
| Stack | HTML/CSS puro (sem `package.json`, sem build) | `AGENTS.md` §3 |
| CSP/headers | Baseline do `SECURITY.md` §6.2 (mais estrita que o exemplo do `SDD.md`) | `SECURITY.md` |
| Links | `URLS.txt` prevalece sobre a ordem do `SDD.md` | decisão do usuário (2026-12-28) |
| Identidade | `TsukiWhite` em vez de `xiavampire` | decisão do usuário (2026-12-28) |
