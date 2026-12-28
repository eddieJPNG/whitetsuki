```markdown
# ARCH.md — Arquitetura Geral do Projeto `xiavampire`

**Versão:** 1.0  
**Projeto:** Portfólio Minimalista Estilo Linktree (`xiavampire`)  
**Tipo:** Site estático de página única (Link-in-Bio)  
**Plataforma de Deploy:** Vercel  
**Documentos relacionados:** `SDD.md`, `SPRINTS.md`, `AGENTS.md`, `SECURITY.md`

---

## 1. Visão Geral

O projeto é uma página web estática de página única que centraliza o perfil e os links externos do criador `xiavampire`. A arquitetura foi projetada para ser:

- **Simples:** sem backend, sem banco de dados, sem autenticação.
- **Estática:** HTML/CSS/SVG gerados em build e servidos via CDN.
- **Segura:** superfície de ataque mínima, headers restritivos e links externos protegidos.
- **Rápida:** poucos assets, sem JavaScript de terceiros e sem rastreamento.
- **Barata:** hospedagem estática gratuita/baixo custo na Vercel.

---

## 2. Princípios Arquiteturais

| Princípio | Aplicação |
|---|---|
| Static-first | Todo o conteúdo é pré-gerado; nenhuma computação em runtime. |
| Zero backend | Sem APIs, funções serverless, banco ou sessões. |
| Privacidade por padrão | Sem cookies, analytics, formulários ou coleta de dados. |
| Superfície mínima | Poucas dependências, SVG inline, fontes controladas. |
| Defesa em profundidade | CSP, headers HTTP, links seguros e controles de deploy. |
| Simplicidade operacional | Um repositório, um build, um deploy. |
| Fidelidade visual | Layout reproduz a referência com CSS puro e tokens. |

---

## 3. Arquitetura de Alto Nível

```text
┌─────────────────────────────────────────────────────────┐
│                     Desenvolvedor                       │
│  Edita código local → commit → push (GitHub)            │
└──────────────────────────┬──────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                      GitHub                             │
│  Branch main protegida • PR review • Secret scanning    │
└──────────────────────────┬──────────────────────────────┘
                           │ Webhook
                           ▼
┌─────────────────────────────────────────────────────────┐
│                      Vercel                             │
│  Build (estático) → Deploy → Edge Network (CDN)         │
│  Headers de segurança via vercel.json                   │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS + HSTS
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    Visitante                            │
│  Navegador renderiza HTML/CSS/SVG                       │
│  Clica em links externos com rel seguro                 │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Stack Tecnológica

| Camada | Escolha | Justificativa |
|---|---|---|
| Markup | HTML5 semântico | Acessibilidade e SEO nativos. |
| Estilo | CSS3 moderno (Variables, Flexbox, Grid) | Sem framework CSS; baixo peso. |
| Build (opcional) | Astro ou Vite (modo estático) | Geração estática e organização de componentes. |
| Ícones | SVG inline | Zero requisições externas; CSP restritiva. |
| Fontes | Auto-hospedadas (`@fontsource`) ou Google Fonts com `preconnect` | Controle de privacidade e performance. |
| Imagens | WebP/AVIF otimizados | Peso reduzido. |
| JavaScript | Ausente ou mínimo (apenas acessibilidade) | Reduz superfície de ataque. |
| Hospedagem | Vercel Edge Network | CDN global, HTTPS automático, headers customizados. |
| CI/CD | GitHub → Vercel | Deploy automático por push. |

> Se o projeto for implementado em HTML/CSS puro, o passo de build pode ser omitido e a Vercel servirá os arquivos diretamente.

---

## 5. Estrutura de Diretórios

```text
/
├── public/
│   ├── avatar.webp
│   └── favicon.ico
├── src/
│   ├── styles/
│   │   └── global.css
│   ├── components/
│   │   ├── ProfileHeader.*
│   │   ├── LinkCard.*
│   │   └── Divider.*
│   └── pages/
│       └── index.*
├── vercel.json
├── package.json
├── SDD.md
├── SPRINTS.md
├── AGENTS.md
├── SECURITY.md
├── ARCH.md
└── README.md
```

> Em implementação HTML puro, `/src/pages/index.*` torna-se `/index.html` e os componentes são seções no próprio HTML.

---

## 6. Componentes da Página

### 6.1 Diagrama de composição

```text
Page (index)
├── Background (gradiente lilás/rosa)
├── Container central
│   ├── TopRule
│   ├── ProfileHeader
│   │   ├── Avatar
│   │   ├── Username ("xiavampire")
│   │   └── SocialBar (ícones reduzidos)
│   ├── Divider (losango)
│   ├── LinkList
│   │   ├── LinkCard (OnlyFans — primário, badge EXCLUSIVE)
│   │   ├── LinkCard (Instagram)
│   │   ├── LinkCard (Twitter / X)
│   │   ├── LinkCard (Twitch)
│   │   └── LinkCard (Throne)
│   └── Divider (losango)
```

### 6.2 Responsabilidades

| Componente | Responsabilidade |
|---|---|
| `Background` | Gradiente visual em tela cheia. |
| `TopRule` | Traço decorativo superior. |
| `ProfileHeader` | Avatar, nome e ícones sociais. |
| `SocialBar` | Ícones clicáveis com `aria-label`. |
| `Divider` | Separador com losango central. |
| `LinkList` | Lista vertical de links. |
| `LinkCard` | Botão-link com ícone, rótulo e seta; variante primária e secundária. |

---

## 7. Modelo de Conteúdo

O conteúdo é definido estaticamente no código (sem CMS ou banco).

```json
{
  "profile": {
    "username": "xiavampire",
    "avatar": "/avatar.webp",
    "socials": [
      { "network": "instagram", "url": "https://instagram.com/..." },
      { "network": "x",         "url": "https://x.com/..." },
      { "network": "twitch",    "url": "https://twitch.tv/..." },
      { "network": "throne",    "url": "https://throne.com/..." }
    ]
  },
  "links": [
    { "id": "onlyfans",  "label": "OnlyFans",   "badge": "EXCLUSIVE", "primary": true,  "url": "https://onlyfans.com/..." },
    { "id": "instagram", "label": "Instagram",  "url": "https://instagram.com/..." },
    { "id": "x",         "label": "Twitter / X","url": "https://x.com/..." },
    { "id": "twitch",    "label": "Twitch",     "url": "https://twitch.tv/..." },
    { "id": "throne",    "label": "Throne",     "url": "https://throne.com/..." }
  ]
}
```

> Alterações de links são feitas via código e deploy. Não há edição em runtime.

---

## 8. Fluxo de Dados

```text
Código-fonte (HTML/CSS/JSON)
        │
        ▼
Build estático (opcional)
        │
        ▼
Artefatos (HTML, CSS, imagens, SVG)
        │
        ▼
Vercel Edge Network
        │
        ▼
Navegador do visitante
        │
        ├── Renderiza página
        └── Clique em link → navegação externa (nova aba, rel seguro)
```

Não há chamadas de API, estado persistente ou comunicação com servidores próprios.

---

## 9. Arquitetura de Deploy

### 9.1 Pipeline

```text
Push em branch
      │
      ▼
Vercel Build
      │
      ├── main → Production Deployment
      └── outras branches/PRs → Preview Deployment (protegido)
```

### 9.2 Ambientes

| Ambiente | Origem | Acesso | Observação |
|---|---|---|---|
| Desenvolvimento | Local | Desenvolvedor | `npm run dev` ou arquivo estático |
| Preview | PR/branch | Restrito (Vercel Authentication) | Validação antes do merge |
| Produção | `main` | Público | Domínio oficial com HTTPS/HSTS |

### 9.3 Headers e roteamento
- Headers definidos em `vercel.json` (ver `SECURITY.md`).
- Sem rewrites ou redirects dinâmicos.
- Sem funções serverless.

---

## 10. Performance

| Estratégia | Efeito |
|---|---|
| Página única estática | TTFB baixo via CDN. |
| SVG inline | Elimina requisições extras. |
| Imagem WebP/AVIF | Reduz payload. |
| Fontes controladas | Evita FOIT/FOUT severo. |
| Sem JS de terceiros | Reduz bloqueio de renderização. |
| Cache CDN | Assets imutáveis com hash quando houver build. |

Metas: Lighthouse ≥ 95 em Performance, Acessibilidade, Boas Práticas e SEO.

---

## 11. Acessibilidade

- HTML semântico (`header`, `main`, `nav`, `ul/li`, `a`).
- `aria-label` em ícones e links ambíguos.
- Contraste WCAG AA.
- Foco visível (`:focus-visible`).
- Navegação completa por teclado.
- Ordem de tabulação lógica.

---

## 12. Segurança (resumo)

Detalhamento completo em `SECURITY.md`. Pontos arquiteturais:

- CSP restritiva com `default-src 'self'`.
- HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`.
- Links externos com `target="_blank"` e `rel="noopener noreferrer nofollow external"`.
- Sem backend, cookies, analytics ou coleta de dados.
- Deploy protegido, branch `main` protegida, 2FA.

---

## 13. Observabilidade e Manutenção

| Item | Estratégia |
|---|---|
| Logs de deploy | Painel Vercel. |
| Erros de build | Notificação da Vercel/GitHub. |
| Links quebrados | Revisão periódica (trimestral). |
| Dependências | Dependabot + `npm audit`. |
| Headers | Revalidação a cada deploy. |
| Rollback | Um clique no painel Vercel. |

---

## 14. Decisões Arquiteturais (ADRs resumidos)

| ID | Decisão | Motivo |
|---|---|---|
| ADR-01 | Site estático sem backend | Simplicidade, custo zero, segurança. |
| ADR-02 | SVG inline em vez de biblioteca de ícones | Performance e CSP restritiva. |
| ADR-03 | Sem analytics/trackers | Privacidade e conformidade. |
| ADR-04 | Vercel como hospedagem | CDN, HTTPS e headers customizados nativos. |
| ADR-05 | Conteúdo versionado em código | Sem CMS; mudanças rastreáveis via Git. |
| ADR-06 | CSS puro com design tokens | Baixo peso e fidelidade visual. |
| ADR-07 | Sem JavaScript no cliente (ou mínimo) | Reduz superfície de ataque. |

---

## 15. Limitações Conhecidas

- Atualização de links exige novo commit e deploy.
- Sem personalização dinâmica por usuário.
- Sem internacionalização.
- Sem formulário de contato.
- Dependência da disponibilidade da Vercel e das plataformas externas.

---

## 16. Evolução Futura (não escopo atual)

Possíveis extensões, mantendo os princípios:

- Tema claro/escuro opcional (preferência local, sem coleta).
- Página 404 estática personalizada.
- SEO avançado (Open Graph, JSON-LD).
- Múltiplos perfis/idiomas por rota estática.
- Testes automatizados de links e headers em CI.

Qualquer evolução deve respeitar `SECURITY.md` e `AGENTS.md`.
```