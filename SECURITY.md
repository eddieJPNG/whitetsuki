```markdown
# SECURITY.md — Arquitetura de Segurança do Projeto `xiavampire`

**Versão:** 1.0  
**Projeto:** Portfólio Minimalista Estilo Linktree (`xiavampire`)  
**Plataforma:** Vercel (site estático)  
**Classificação:** Documento público de segurança

---

## 1. Objetivo

Este documento descreve a arquitetura de segurança adotada no projeto, incluindo modelo de ameaças, controles técnicos, processos de desenvolvimento seguro, configuração de deploy e resposta a incidentes.

O projeto é uma página estática de página única, sem backend, banco de dados, autenticação ou coleta de dados. A superfície de ataque é deliberadamente mínima.

---

## 2. Escopo e Princípios

### 2.1 Em escopo
- Página HTML/CSS/JS estática servida pela Vercel.
- Assets públicos: avatar, favicon, ícones SVG e fontes.
- Links externos para redes sociais e plataformas de conteúdo.
- Configuração de headers HTTP e pipeline de deploy.
- Repositório Git e configurações de acesso.

### 2.2 Fora de escopo
- Segurança interna das plataformas de destino dos links externos.
- Segurança do dispositivo/navegador do visitante.
- Infraestrutura física da Vercel.
- Contas pessoais de redes sociais do criador.

### 2.3 Princípios
- **Superfície mínima:** sem backend, sem cookies, sem analytics de terceiros.
- **Zero segredos no cliente:** nenhum token, chave ou credencial no repositório.
- **Defesa em profundidade:** CSP, headers HTTP, links seguros e controles de deploy.
- **Menor privilégio:** acessos restritos ao repositório e à Vercel.
- **Privacidade por padrão:** nenhuma coleta de dados pessoais.

---

## 3. Arquitetura e Limites de Confiança

```text
┌────────────────────┐
│ Visitante          │
│ Navegador          │
└─────────┬──────────┘
          │ HTTPS/TLS
          ▼
┌────────────────────┐
│ Vercel Edge/CDN    │
│ Headers + Assets   │
└─────────┬──────────┘
          │ HTML/CSS/SVG
          ▼
┌────────────────────┐
│ Página estática    │
│ Sem backend        │
└─────────┬──────────┘
          │ Links externos
          ▼
┌────────────────────┐
│ Plataformas        │
│ externas           │
└────────────────────┘
```

### Limites de confiança
| Limite | Descrição | Controle principal |
|---|---|---|
| Navegador ↔ Vercel | Tráfego público | HTTPS, HSTS, headers de segurança |
| Página ↔ Links externos | Redirecionamento para terceiros | `rel="noopener noreferrer nofollow external"` |
| GitHub ↔ Vercel | Pipeline de deploy | Branch protegida, 2FA, preview protection |
| Build ↔ Dependências | Cadeia de suprimentos | Mínimas dependências, lockfile, auditoria |

---

## 4. Ativos e Classificação

| Ativo | Classificação | Observação |
|---|---|---|
| Código-fonte | Público | Repositório pode ser público |
| Avatar e favicon | Público | Sem metadados sensíveis |
| Links externos | Público | Allowlist fixa no código |
| `vercel.json` | Público | Headers de segurança |
| Credenciais GitHub/Vercel | Confidencial | Nunca versionadas |
| Domínio/DNS | Crítico | Acesso restrito e 2FA |

---

## 5. Modelo de Ameaças e Mitigações

| Ameaça | Vetor | Mitigação |
|---|---|---|
| Clickjacking | Iframe da página em site malicioso | `X-Frame-Options: DENY` + CSP `frame-ancestors 'none'` |
| XSS | Script injetado ou dependência comprometida | CSP restritiva, sem scripts inline, sem JS de terceiros |
| Tabnabbing | Links externos acessando `window.opener` | `rel="noopener noreferrer"` |
| Open redirect | Alteração de URL de destino | Allowlist fixa de links no código |
| Supply chain | Pacote npm comprometido | Dependências mínimas, lockfile, `npm audit`, Dependabot |
| Vazamento de segredos | Commit acidental | Sem `.env`, secret scanning, revisão de PR |
| Defacement | Alteração não autorizada | Branch `main` protegida, 2FA, revisão obrigatória |
| DDoS | Tráfego malicioso | Mitigação CDN da Vercel |
| DNS/domínio | Sequestro de domínio | 2FA no registrar, DNS restrito, DNSSEC quando disponível |
| Rastreamento indevido | Analytics/pixels | Proibido adicionar trackers sem aprovação |
| SVG malicioso | Ícone externo comprometido | SVG inline próprio e sanitizado; não carregar SVG remoto |
| Vazamento de referrer | URL de origem enviada | `Referrer-Policy: strict-origin-when-cross-origin` |

---

## 6. Controles Técnicos

### 6.1 Transporte
- HTTPS obrigatório em produção.
- HSTS com `max-age=63072000; includeSubDomains; preload`.
- `upgrade-insecure-requests` na CSP.

### 6.2 Headers HTTP (`vercel.json`)

Configuração baseline recomendada:

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; img-src 'self' data:; style-src 'self'; font-src 'self'; script-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'; frame-ancestors 'none'; upgrade-insecure-requests"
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

### 6.3 Regras de CSP
- Proibido `'unsafe-eval'`.
- Proibido `'unsafe-inline'` em `script-src`.
- Se o framework gerar estilos inline, usar hashes CSP ou nonces no build.
- Fontes devem ser auto-hospedadas. Caso use fonte externa, restringir `font-src` e `style-src` ao domínio específico.
- Não adicionar domínios genéricos (`*`, `https:`) na CSP.

### 6.4 Links externos
Todo link externo deve usar:

```html
<a
  href="https://destino.example"
  target="_blank"
  rel="noopener noreferrer nofollow external"
  aria-label="Descrição do destino"
>
  Rótulo
</a>
```

Proibições:
- `href="javascript:..."`.
- URLs com tokens, credenciais ou parâmetros sensíveis.
- Links dinâmicos vindos de query string.
- Redirecionamentos abertos.

### 6.5 Dados e privacidade
- Sem cookies.
- Sem `localStorage`/`sessionStorage`.
- Sem formulários.
- Sem analytics, pixels ou fingerprinting.
- Sem coleta de IP além do log padrão da Vercel.

### 6.6 Assets
- Avatar em WebP/AVIF, sem metadados EXIF desnecessários.
- Ícones SVG inline, próprios e sanitizados.
- Não carregar scripts, iframes ou imagens de terceiros.
- Favicon próprio.

### 6.7 Cadeia de suprimentos
- Preferir HTML/CSS puro ou build estático leve.
- Manter `package-lock.json`/`pnpm-lock.yaml` versionado.
- Ativar Dependabot e `npm audit` no repositório.
- Revisar dependências antes de adicionar.
- Não instalar pacotes sem necessidade real.

---

## 7. Segurança de Deploy e Acesso

### 7.1 GitHub
- Branch `main` protegida.
- Pull request e revisão obrigatórios para alterações em produção.
- 2FA obrigatório para mantenedores.
- Secret scanning ativado.
- Proibido commit de `.env`, tokens ou chaves.

### 7.2 Vercel
- 2FA na conta.
- Preview Deployments protegidos por Vercel Authentication quando aplicável.
- Produção pública apenas para o domínio oficial.
- Acesso restrito ao time do projeto.
- Variáveis de ambiente não utilizadas; caso surjam, usar apenas no painel da Vercel e nunca no cliente.
- Rollback disponível via painel de deployments.

### 7.3 Domínio e DNS
- Registrar com 2FA.
- Acesso DNS restrito.
- DNSSEC habilitado quando suportado.
- Monitorar alterações de registros.

---

## 8. Desenvolvimento Seguro

- Revisar `SDD.md`, `SPRINTS.md` e `AGENTS.md` antes de alterações.
- Não remover ou enfraquecer headers de segurança sem justificativa aprovada.
- Não adicionar backend, formulários ou trackers.
- Validar CSP no console do navegador após mudanças.
- Validar links externos com `rel` seguro.
- Executar build de produção antes do merge.
- Revisar diffs de `vercel.json` com atenção.

### Definition of Done de segurança
- [ ] `vercel.json` íntegro e sem `unsafe-eval`.
- [ ] Links externos com `noopener noreferrer nofollow external`.
- [ ] Sem segredos no repositório.
- [ ] Sem scripts ou trackers de terceiros.
- [ ] Sem erros de CSP no console.
- [ ] Build de produção sem erros.

---

## 9. Testes e Verificação

| Verificação | Ferramenta | Meta |
|---|---|---|
| Headers HTTP | securityheaders.com | Nota A |
| SSL/TLS | Mozilla Observatory | Nota A/B+ |
| CSP | Console do navegador | Zero violações |
| Performance/SEO | Lighthouse | ≥ 95 |
| Acessibilidade | WAVE/Axe | Sem erros críticos |
| Dependências | `npm audit` | Sem vulnerabilidades altas/críticas |
| Links externos | Revisão manual/automatizada | Todos com `rel` seguro e destino válido |

Frequência:
- A cada deploy de produção.
- Revisão trimestral de links e dependências.
- Revisão semestral de headers e CSP.

---

## 10. Monitoramento e Logs

- Logs de deploy e acesso disponíveis no painel da Vercel.
- Sem analytics no cliente.
- Monitorar:
  - Falhas de build/deploy.
  - Alterações não planejadas em `vercel.json`.
  - Domínio e certificado SSL.
  - Links quebrados ou redirecionamentos inesperados.
- Alertas de segurança do GitHub/Dependabot devem ser tratados em até 7 dias para vulnerabilidades altas/críticas.

---

## 11. Resposta a Incidentes

### 11.1 Classificação
| Severidade | Exemplo |
|---|---|
| Crítica | Defacement, domínio comprometido, segredo exposto |
| Alta | Header de segurança removido, link malicioso publicado |
| Média | Dependência vulnerável sem exploração conhecida |
| Baixa | Link quebrado, erro de configuração sem impacto |

### 11.2 Procedimento
1. **Conter:** pausar deploy ou reverter para deployment anterior na Vercel.
2. **Revogar:** rotacionar tokens, senhas e acessos envolvidos.
3. **Corrigir:** aplicar patch, restaurar headers e revisar links.
4. **Validar:** rodar SecurityHeaders, Lighthouse e auditoria de dependências.
5. **Comunicar:** notificar mantenedores e, se necessário, usuários.
6. **Registrar:** documentar causa raiz, impacto e ações corretivas.

### 11.3 Rollback
- Usar rollback imediato de deployment na Vercel.
- Reverter commit no GitHub quando aplicável.
- Confirmar integridade de `vercel.json` após rollback.

---

## 12. Divulgação Responsável

Vulnerabilidades devem ser reportadas de forma privada ao mantenedor do projeto, preferencialmente por issue privada no GitHub ou canal de contato definido no repositório.

Ao reportar, incluir:
- Descrição da vulnerabilidade.
- Passos de reprodução.
- Impacto estimado.
- Evidências mínimas, sem dados sensíveis.

Não publicar detalhes exploráveis antes da correção.

---

## 13. Riscos Residuais e Aceitos

| Risco | Status | Justificativa |
|---|---|---|
| Conteúdo de plataformas externas | Aceito | Fora do controle do projeto |
| Disponibilidade da Vercel | Aceito | Dependente do provedor |
| Links externos alterados por terceiros | Mitigado parcialmente | Revisão periódica |
| Comprometimento de conta social | Aceito | Fora do escopo técnico |
| Ausência de WAF dedicado | Aceito | CDN da Vercel + site estático |

---

## 14. Checklist de Segurança para Novos Deploys

- [ ] `vercel.json` sem alterações não autorizadas.
- [ ] CSP sem `unsafe-eval` e sem scripts inline não hashados.
- [ ] Todos os links externos com `noopener noreferrer nofollow external`.
- [ ] Nenhum segredo, token ou `.env` commitado.
- [ ] Nenhum tracker/analytics adicionado.
- [ ] Dependências auditadas.
- [ ] SecurityHeaders.com ≥ A.
- [ ] Console sem violações de CSP.
- [ ] Preview Deployments protegidos.
- [ ] Rollback disponível.

---

## 15. Contato de Segurança

Canal oficial: definir issue privada no repositório ou e-mail de segurança do mantenedor.  
Este documento deve ser revisado a cada mudança relevante de arquitetura, deploy ou política de segurança.
```