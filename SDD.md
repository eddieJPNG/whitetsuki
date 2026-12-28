# SDD — Portfólio Minimalista Estilo Linktree (`xiavampire`)

**Versão:** 1.0  
**Tipo de Documento:** Software Design Document (SDD)  
**Plataforma de Deploy:** Vercel  
**Abordagem:** Site estático de página única (SPA/SSG) com foco em baixo custo, alta performance e superfície mínima de ataque.

---

## 1. Visão Geral e Escopo

### 1.1 Objetivo
Desenvolver uma página web de página única (One-Page Portfolio / Link-in-Bio) minimalista baseada no layout visual em anexo, centralizando links para redes sociais e conteúdo exclusivo do criador (`xiavampire`).

### 1.2 Escopo
- **Incluído:** Interface responsiva fiel à referência visual, links externos seguros, configuração de headers HTTP de segurança e pipeline de deploy na Vercel.
- **Não incluído:** Backend dinâmico, banco de dados, autenticação de usuários, painel administrativo ou processamento de pagamentos (o botão "OnlyFans" atua apenas como link de redirecionamento externo).

---

## 2. Requisitos

### 2.1 Requisitos Funcionais (RF)
| ID | Descrição |
|---|---|
| RF-01 | Exibir avatar circular com borda estilizada e nome de usuário `xiavampire`. |
| RF-02 | Exibir barra superior de ícones sociais resumidos (Instagram, X, Twitch, Throne). |
| RF-03 | Exibir lista vertical de botões-link com ícone à esquerda, rótulo central e indicador à direita. |
| RF-04 | Destacar o primeiro botão (`OnlyFans`) com estilo primário em gradiente magenta/roxo e selo `EXCLUSIVE`. |
| RF-05 | Abrir todos os links externos em nova aba com proteção contra *tabnabbing*. |
| RF-06 | Ser totalmente responsivo (mobile-first, adaptando-se a desktop com container centralizado). |

### 2.2 Requisitos Não-Funcionais (RNF)
| ID | Categoria | Descrição |
|---|---|---|
| RNF-01 | Performance | Carregamento < 1s; pontuação Lighthouse ≥ 95 em Performance, Acessibilidade, Boas Práticas e SEO. |
| RNF-02 | Disponibilidade | Hospedagem em CDN global da Vercel com HTTPS automático. |
| RNF-03 | Privacidade | Zero cookies de rastreamento por padrão; sem dependências pesadas de terceiros. |
| RNF-04 | Acessibilidade | Contraste adequado (WCAG AA), navegação por teclado e atributos `aria-label`. |
| RNF-05 | Segurança | Headers HTTP restritivos, CSP estrita e ausência de segredos no código cliente. |

---

## 3. Arquitetura e Stack Tecnológica

### 3.1 Stack Recomendada (Simples e Profissional)
- **Frontend:** HTML5 semântico + CSS3 moderno (CSS Variables, Flexbox/Grid) ou **Astro / Vite** para build estático.
- **Ícones:** SVG inline (evita requisições externas e facilita CSP restritiva).
- **Fontes:** Fonte Serifada para o título (`Playfair Display` ou similar) + Sans-serif (`Inter` ou `Plus Jakarta Sans`) para botões. Auto-hospedadas via `@fontsource` ou Google Fonts com `preconnect`.
- **Hospedagem:** Vercel (Static Build / Edge Network).

### 3.2 Estrutura de Diretórios
```text
/
├── public/
│   ├── avatar.webp
│   └── favicon.ico
├── src/
│   ├── styles/
│   │   └── global.css
│   ├── components/
│   │   ├── ProfileHeader.astro (ou .html)
│   │   └── LinkCard.astro
│   └── pages/
│       └── index.astro (ou index.html)
├── vercel.json
└── package.json
```

---

## 4. Especificação de UI/UX (Baseada na Imagem)

### 4.1 Paleta de Cores
- **Fundo:** Gradiente radial/suave em tons de lilás e rosa claro (`#F3D1F4` → `#F8E3F8` → `#F1B8F3`).
- **Texto Principal / Ícones:** Roxo escuro (`#4A1D5B` / `#2E0F3A`).
- **Botão Primário (OnlyFans):** Gradiente linear `#E11DCE` → `#9B00E8` com sombra projetada (`box-shadow: 0 8px 20px rgba(180, 0, 220, 0.35)`).
- **Botões Secundários:** Branco translúcido (`rgba(255, 255, 255, 0.78)`) com borda suave (`rgba(255, 255, 255, 0.9)`) e hover levemente mais claro.
- **Badge `EXCLUSIVE`:** Fundo `rgba(0, 0, 0, 0.25)` com texto branco em caixa alta.
- **Detalhes/Divisores:** `#C04CE0`.

### 4.2 Layout e Dimensões
- Container centralizado verticalmente (`min-height: 100dvh`), largura máxima dos botões: `420px`.
- Avatar: `112px × 112px`, `border-radius: 50%`, borda `2px solid #C04CE0`.
- Espaçamento entre botões: `12px`.
- Altura dos botões: `56px`, `border-radius: 10px`.
- Ordem dos elementos:
  1. Traço decorativo superior.
  2. Avatar + Título `xiavampire` + ícones sociais + divisor com losango.
  3. Botão `OnlyFans [EXCLUSIVE]`.
  4. Botões `Instagram`, `Twitter / X`, `Twitch`, `Throne` (cada um com ícone à esquerda e seta `→` à direita).
  5. Divisor inferior com losango.

---

## 5. Segurança (Foco Principal)

Como o site é estático e não possui formulários ou banco de dados, a segurança concentra-se em **proteção do navegador do visitante**, **integridade do deploy** e **políticas de headers HTTP**.

### 5.1 Headers de Segurança Web (`vercel.json`)
A Vercel permite definir headers globais diretamente no `vercel.json`:

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; script-src 'self'; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'none'; upgrade-insecure-requests"
        },
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=63072000; includeSubDomains; preload"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        },
        {
          "key": "Permissions-Policy",
          "value": "camera=(), microphone=(), geolocation=(), payment=(), usb=(), interest-cohort=()"
        },
        {
          "key": "Cross-Origin-Opener-Policy",
          "value": "same-origin"
        },
        {
          "key": "Cross-Origin-Resource-Policy",
          "value": "same-origin"
        }
      ]
    }
  ]
}
```

> **Nota sobre CSP:** Se usar CSS/JS inline no HTML final, substitua `'self'` em `script-src`/`style-src` por hashes (`'sha256-...'`) ou nonces no build. Evite `'unsafe-inline'` para scripts.

### 5.2 Segurança em Links Externos
Todos os botões externos devem obrigatoriamente usar:
```html
<a href="https://..." target="_blank" rel="noopener noreferrer nofollow external" aria-label="Acessar OnlyFans">
```
- `noopener`: impede que a página de destino acesse `window.opener` (previne *tabnabbing*).
- `noreferrer`: evita vazamento de URL de origem/referrer.
- `nofollow`: evita associação indevida de SEO caso desejado.

### 5.3 Segurança da Cadeia de Suprimentos e Deploy
- **Sem dependências desnecessárias:** Preferir HTML/CSS puro ou apenas 1 framework de build; reduz risco de pacotes npm comprometidos.
- **Lockfile commitado:** `package-lock.json` ou `pnpm-lock.yaml` sempre versionado.
- **Vercel Security:**
  - Ativar **Vercel Authentication / Deployment Protection** apenas para Preview Deployments (produção pública).
  - Ativar **Dependabot / `npm audit`** no repositório GitHub.
  - Restringir permissões do repositório e ativar 2FA na conta Vercel/GitHub.
  - Nunca commitar `.env`, tokens ou credenciais (não são necessários para este projeto).
- **Proteção de Ativos:** A imagem de avatar e links são públicos por natureza; não embutir dados sensíveis ou URLs privadas com tokens em parâmetros.

### 5.4 Checklist de Validação Pós-Deploy
- [ ] Nota **A** em [securityheaders.com](https://securityheaders.com)
- [ ] SSL/TLS válido e HSTS ativo
- [ ] `X-Frame-Options: DENY` impedindo clickjacking em iframe
- [ ] Teste de conexão sem `unsafe-eval` no console do navegador

---

## 6. Deploy na Vercel

### 6.1 Fluxo de CI/CD
1. Repositório no GitHub (`main` protegido).
2. Importar projeto na Vercel (Framework Preset: *Other* / *Astro* / *Vite*).
3. Build Command: `npm run build` (ou vazio se HTML estático puro); Output Directory: `dist` ou `.`.
4. Todo *push* na branch `main` gera deploy automático em produção; *pull requests* geram Preview URLs isoladas.

### 6.2 Domínio e DNS
- Adicionar domínio customizado no painel Vercel.
- Configurar registros `A`/`CNAME` conforme instruído; SSL gerenciado automaticamente via Let's Encrypt.

---

## 7. Plano de Testes e Manutenção

| Tipo | Ferramenta / Ação |
|---|---|
| Performance & SEO | Lighthouse / PageSpeed Insights |
| Headers & SSL | SecurityHeaders.com / Mozilla Observatory |
| Responsividade | Chrome DevTools (375px, 768px, 1440px) |
| Acessibilidade | WAVE / Axe DevTools |
| Links quebrados | Verificação periódica dos URLs externos |
| Atualizações | Revisão trimestral de dependências e ícones |