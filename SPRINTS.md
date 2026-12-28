# SPRINTS.md — Plano de Implementação

**Projeto:** Portfólio Minimalista Estilo Linktree (`xiavampire`)  
**Metodologia:** Sprints incrementais (1 Sprint = bloco de entrega testável)  
**Duração Total Estimada:** **9 dias úteis**  
**Stack:** Site estático (HTML5/CSS3 ou Astro/Vite) + Deploy Vercel

---

## Resumo Executivo

| Sprint | Foco | Duração Estimada |
|---|---|---:|
| Sprint 1 | Setup, Fundação e Assets | 2 dias |
| Sprint 2 | Desenvolvimento da Interface (UI/UX) | 3 dias |
| Sprint 3 | Segurança, Headers e Hardening | 2 dias |
| Sprint 4 | QA, Testes e Deploy em Produção | 2 dias |
| **Total** | **Entrega completa em produção** | **9 dias úteis** |

---

## Sprint 1 — Setup, Fundação e Assets
**Duração do Sprint:** 2 dias  
**Objetivo:** Preparar repositório, estrutura base do projeto e todos os ativos visuais otimizados.

- [x] **1.1 Inicialização do repositório e estrutura de pastas** — `(0,5 dia)`
  - Criar repositório Git (branch `main` protegida), `.gitignore` e estrutura `/public`, `/src`.
  - Inicializar projeto estático (HTML puro ou Astro/Vite) e versionar lockfile (`package-lock.json`).
- [x] **1.2 Preparação e otimização de assets** — `(0,5 dia)`
  - Converter avatar para WebP otimizado, gerar favicon e preparar ícones SVG inline (Instagram, X, Twitch, Throne, OnlyFans, setas e divisores).
- [x] **1.3 Configuração de fontes e design tokens (CSS Variables)** — `(1 dia)`
  - Configurar fonte serifada do título e sans-serif dos botões (preferencialmente auto-hospedadas ou com `preconnect`).
  - Definir paleta de cores (gradiente de fundo lilás/rosa, roxo escuro de texto, gradiente magenta/roxo do botão primário, superfícies translúcidas dos botões secundários).

**Entregável do Sprint:** Projeto rodando localmente com assets e tokens visuais prontos.

---

## Sprint 2 — Desenvolvimento da Interface (UI/UX)
**Duração do Sprint:** 3 dias  
**Objetivo:** Implementar fielmente o layout da imagem de referência com responsividade e acessibilidade.

- [x] **2.1 Estrutura semântica HTML e layout do perfil** — `(1 dia)`
  - Implementar container centralizado (`min-height: 100dvh`), traço decorativo superior, avatar circular com borda, título `xiavampire`, barra de ícones sociais e divisor com losango.
- [x] **2.2 Implementação dos botões-link** — `(1 dia)`
  - Criar lista vertical de botões (largura máxima ~420px, espaçamento 12px).
  - Destacar botão primário `OnlyFans` com gradiente, sombra e badge `EXCLUSIVE`.
  - Implementar botões secundários `Instagram`, `Twitter / X`, `Twitch` e `Throne` com ícone à esquerda, rótulo central e seta `→` à direita.
  - Adicionar divisor inferior com losango.
- [x] **2.3 Refinamento visual, responsividade e acessibilidade** — `(1 dia)`
  - Ajustar estados de `hover`, `focus-visible` e `active`.
  - Validar breakpoints (mobile 375px, tablet 768px, desktop 1440px).
  - Aplicar atributos `aria-label`, contraste WCAG AA e navegação por teclado.

**Entregável do Sprint:** Página completa visualmente fiel à referência, responsiva e acessível.

---

## Sprint 3 — Segurança, Headers e Hardening
**Duração do Sprint:** 2 dias  
**Objetivo:** Aplicar todas as camadas de segurança web e proteção de links externos.

- [x] **3.1 Configuração do `vercel.json` com headers de segurança** — `(1 dia)`
  - Implementar `Content-Security-Policy` restritiva (`default-src 'self'`, `frame-ancestors 'none'`, `form-action 'none'`, `upgrade-insecure-requests`).
  - Adicionar `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy` e `Cross-Origin-Resource-Policy`.
- [x] **3.2 Hardening de links externos e revisão de cadeia de suprimentos** — `(0,5 dia)`
  - Garantir `target="_blank"` com `rel="noopener noreferrer nofollow external"` em todos os links externos.
  - Revisar dependências (mínimas possíveis), lockfile e ausência de segredos/credenciais no código.
- [x] **3.3 Ajuste fino de CSP e validação de build seguro** — `(0,5 dia)`
  - Eliminar `unsafe-inline`/`unsafe-eval` em scripts (usar hashes ou build sem inline) e validar carregamento sem erros no console.

**Entregável do Sprint:** Build estático com política de segurança completa e sem violações de CSP.

---

## Sprint 4 — QA, Testes e Deploy em Produção
**Duração do Sprint:** 2 dias  
**Objetivo:** Validar qualidade técnica e publicar na Vercel com monitoramento básico.

- [x] **4.1 Testes de qualidade (QA)** — `(1 dia)`
  - Executar Lighthouse/PageSpeed (meta ≥ 95 em Performance, Acessibilidade, Boas Práticas e SEO).
  - Validar acessibilidade com WAVE/Axe e teste de responsividade em dispositivos reais/DevTools.
  - Verificar funcionamento e abertura segura de todos os links externos.

  > **Concluído (2026-12-28):** `html-validate` sem erros; Lighthouse local **100/100/100/100** com zero auditorias falhando (inclui axe de acessibilidade); screenshots validados em 375/768/1440px; os 5 links externos retornaram HTTP 200. Detalhes em `README.md`.

- [ ] **4.2 Deploy na Vercel (Preview + Produção) e domínio** — `(0,5 dia)` **(PENDENTE: requer conta Vercel do usuário)**
  - Importar repositório na Vercel, configurar build/output e proteção de Preview Deployments.
  - Configurar domínio customizado/DNS e validar SSL/HSTS.
- [ ] **4.3 Validação pós-deploy e documentação** — `(0,5 dia)` **(PENDENTE: requer URL pública)**

  > A documentação (README, checklist de segurança e rotina de manutenção) já está pronta; faltam apenas as verificações que dependem do site publicado (SecurityHeaders.com, Observatory, console na URL de produção).
  - Rodar SecurityHeaders.com e Mozilla Observatory (meta: nota A).
  - Confirmar ausência de erros no console e documentar rotina de manutenção (revisão trimestral de links/dependências).

**Entregável do Sprint:** Site publicado em produção na Vercel, validado em segurança, performance e acessibilidade.

---

## Cronograma Preditivo (Dias Úteis)

| Dia | Sprint | Atividade Principal |
|---|---|---|
| D1 | Sprint 1 | Setup do repositório e estrutura base |
| D2 | Sprint 1 | Assets otimizados, fontes e design tokens |
| D3 | Sprint 2 | Estrutura HTML e bloco de perfil |
| D4 | Sprint 2 | Botões-link e destaque OnlyFans |
| D5 | Sprint 2 | Responsividade, hover/focus e acessibilidade |
| D6 | Sprint 3 | `vercel.json` e headers de segurança |
| D7 | Sprint 3 | Hardening de links e validação de CSP |
| D8 | Sprint 4 | QA: Lighthouse, acessibilidade e links |
| D9 | Sprint 4 | Deploy Vercel, pós-deploy e documentação |