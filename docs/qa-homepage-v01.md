# QA da homepage v01 — matriz de testes

**Data:** 2026-11-30 · **Branch:** `feat/narrativa-home-agencias-v01` · **Commit base:** `ecf1328`
**Alvo:** `http://127.0.0.1:8787/` (servidor estático local na raiz do repositório)
**Ambiente:** Windows 11 · Node 22.20.0 · Chromium (Playwright) · Chrome 131 (Lighthouse) · Python 3.13
**Harness (fora do repo e do OneDrive):** `C:\Users\henri\AppData\Local\ns-home-qa`

```powershell
cd "C:\Users\henri\OneDrive\Projetos\Landing Page\lp_ni"; python -m http.server 8787
cd "C:\Users\henri\AppData\Local\ns-home-qa"; node verify.mjs ; node diff.mjs
npx lighthouse http://127.0.0.1:8787/ --preset=desktop --output=json --output-path=artifacts/lh-desktop-1.json --quiet --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe" --chrome-flags="--headless=new --no-sandbox"
```

## Resumo

| Frente | Resultado |
|---|---|
| Verificação funcional/a11y/links (`verify.mjs`) | **63/63 PASS** |
| Fidelidade visual (`diff.mjs`) | **28/28 PASS** · 0 px de desvio · **0,0000 %** de pixels diferentes |
| axe-core (WCAG 2.0/2.1/2.2 A+AA) | **0 violações** (1440 px e 390 px) |
| Lighthouse (3 execuções por modo) | Perf 97–100 · A11y **100** · Best Practices 96 · SEO **100** |
| Validação HTML (`html-validate`) | 0 erros de estrutura · 2 avisos de estilo no markup do protótipo (aceitos) |
| Publicação em produção | **não executada** — `main` intocado |

## A. Estrutura e build

| # | Teste | Resultado | Evidência |
|---|---|---|---|
| A1 | HTML do site é estático, sem build, sem dependência nova | PASS | [implementacao](../implementacao-homepage-v01.md) |
| A2 | `html-validate` — estrutura/nesting/ARIA | PASS | 2 avisos `no-inline-style` (linhas 95 e 130) que são **markup congelado do protótipo**; removê-los exigiria novo CSS (reestilização), proibido |
| A3 | Asset do ícone WhatsApp responde 200 | PASS | `assets/icons/whatsapp.svg` |
| A4 | Nenhum script de terceiros, nenhuma fonte externa | PASS | só um `<script>` inline de 10 linhas (menu mobile) |

## B. Conteúdo congelado

| # | Teste | Resultado |
|---|---|---|
| B1 | H1 literal "Analytics para agências de comunicação" | PASS |
| B2 | Subtítulo literal (19 px / 480 px) | PASS |
| B3 | CTA "Conversar sobre uma parceria" e "Conhecer a atuação" | PASS |
| B4 | 4 cards: Planejamento e método, Inteligência e análise, Mensuração, Parceria técnica | PASS |
| B5 | Fluxo "Dados › Critérios › Inteligência" em grid (não imagem) | PASS |
| B6 | Ausência de "PROTÓTIPO", "Não publicado", "Site atual" no texto renderizado | PASS |
| B7 | Nenhum claim proibido (redução de custos, resultados garantidos, 100% de precisão, "IA que monitora tudo") | PASS |

## C. Navegação e âncoras

| # | Teste | Resultado |
|---|---|---|
| C1 | `#inicio`, `#atuacao`, `#metodo`, `#sobre`, `#produto`, `#conversa` existem (1 cada) | PASS |
| C2 | Um único `<h1>`; hierarquia h1→h2→h3 sequencial | PASS |
| C3 | Menu desktop navega para `#atuacao` | PASS |
| C4 | Menu mobile abre por clique, navega para `#metodo` e **fecha** | PASS |
| C5 | Menu mobile abre com `Enter` e fecha com `Escape` (foco devolvido) | PASS |
| C6 | `index.html#newsletter` (destino de 10 links nos artigos) continua existindo | PASS |

## D. Responsivo

| # | Teste | Resultado |
|---|---|---|
| D1 | Sem rolagem horizontal em 360×800, 390×844, 390×970, 768×1024, 1024×768, 1440×970, 1920×1080 | PASS (7/7) |
| D2 | Reflow em 320 px (equivalente a 400 % de zoom em 1280) sem rolagem horizontal | PASS |
| D3 | WhatsApp visível e fixo em todos os viewports, inclusive após rolar até o fim | PASS |
| D4 | WhatsApp compacto (52×52) no mobile, com rótulo oculto | PASS |
| D5 | Sem erros de console ou requisições falhas em nenhum viewport | PASS |

## E. Fidelidade visual

Baseline = protótipo canônico renderizado no mesmo navegador, sem a faixa `.preview`, com footer e botão WhatsApp mascarados. Comparação em 1440×970 e 390×844.

| Bloco | Delta desktop (tol. 8 px) | Delta mobile (tol. 4 px) |
|---|---|---|
| `.nav`, `.hero`, `h1`, `.hero-subhead`, `.right-panel`, `.cap-grid`, `.mini-flow`, `.benefit-bar`, `.offer-grid`, `.method-layout`, `.founder-grid`, `.product-card`, `.contact-inner` | **0 px** (13/13) | **0 px** (13/13) |
| Diff de pixels (região comum) | **0,000 %** (0 px) | **0,000 %** (0 px) |

Evidências: [diff-1440.png](./evidencias/diff-1440.png), [diff-390.png](./evidencias/diff-390.png) (imagens sem nenhum pixel destacado), [visual-results.json](./evidencias/visual-results.json).
A altura total difere (+214 px desktop, +372 px mobile) **exclusivamente** pelo bloco utilitário do rodapé, documentado em [implementacao](../implementacao-homepage-v01.md#2-rodapé).

## F. WhatsApp

| # | Teste | Resultado |
|---|---|---|
| F1 | `href` exatamente `https://wa.me/5511985053446` | PASS |
| F2 | `target="_blank"` com `rel="noopener noreferrer"` | PASS |
| F3 | `aria-label` e `title` = "Tire suas dúvidas pelo WhatsApp" | PASS |
| F4 | Ícone decorativo (`alt=""`, `aria-hidden="true"`) | PASS |
| F5 | Link abre em navegador real; **nenhuma mensagem foi enviada** | PASS |

## G. Links

22 links únicos no inventário completo ([links.json](./evidencias/links.json)).

**Teste de regressão das rotas preservadas** (executado após todos os ajustes): todas as 15 rotas respondem **HTTP 200** — `index.html`, `index-en.html`, os 10 artigos PT/EN, `privacidade.html`, `robots.txt` e `sitemap.xml`.

**Regressão do âncora `#newsletter`**: partindo de `analise-cenario-digital.html`, o clique em "Receber newsletter" leva a `index.html#newsletter` e o bloco fica **visível na viewport** (y=770 em 1440×970). Nenhuma página preservada carrega mark-up da nova home (`.ns-utility`, `.ns-whatsapp`, `.right-panel`) — zero colisão de CSS.

| Grupo | Resultado |
|---|---|
| Âncoras internas | 9/9 resolvem no DOM |
| Páginas internas (5 artigos, `index-en.html`, `privacidade.html`) | **7/7 HTTP 200** |
| `mailto:henrique@narrativasocial.com` (com assunto) | protocolo correto; nenhum e-mail enviado |
| `https://uxtmk.share.hsforms.com/279so9LdfTaen-uZ3JtjSGA` (newsletter) | HTTP **200** em navegador real |
| `https://wa.me/5511985053446` | HTTP **200** em navegador real |
| `https://www.linkedin.com/in/henriquepaludetto/` | HTTP 999 para cliente automatizado (proteção anti-bot do LinkedIn); URL resolve e redireciona ao perfil. Não é tratado como erro, conforme a especificação |
| `https://www.tagarelo.com.br/` | **BLOCKED — HTTP 404 em navegador real** (ver abaixo) |

### Bloqueios externos

**1. Tagarelo (404 real, pré-existente).** Verificado em Chromium real, com User-Agent de navegador: `https://www.tagarelo.com.br/` devolve **404**. O domínio sem `www` (`tagarelo.com.br`) **não resolve** (DNS). O `http://` responde 301 para o `www` e cai no 404. A home anterior publicada já usava o mesmo destino, portanto a falha **não foi introduzida** por esta entrega.

Ação tomada: link **mantido exatamente como o protótipo especifica** — a especificação proíbe substituir por URL inventada. Requer do titular: informar o destino correto ou confirmar que o Tagarelo está fora do ar.

**2. LinkedIn.** Retorna 999 para clientes automatizados — comportamento conhecido da plataforma, não é link quebrado.

**3. Plataformas.** GA4, HubSpot e Search Console não foram verificados em plataforma: sem acesso às contas.

## H. Acessibilidade

| # | Teste | Resultado |
|---|---|---|
| H1 | axe-core WCAG 2.0/2.1/2.2 (A, AA) em 1440 e 390 | **0 violações** ([axe-1440.json](./evidencias/axe-1440.json), [axe-390.json](./evidencias/axe-390.json)) |
| H2 | Contraste de texto — números do método corrigidos de 4,38:1 para 4,95:1 | PASS (correção documentada) |
| H3 | Hierarquia de headings sem salto | PASS (correção documentada) |
| H4 | `lang="pt-BR"`, landmarks `header`/`nav`/`main`/`footer` | PASS |
| H5 | Foco visível (`:focus-visible` 3 px coral) em links, CTAs e `summary` | PASS |
| H6 | Navegação por teclado no menu mobile | PASS |
| H7 | `prefers-reduced-motion` neutraliza transição de botão/scroll | PASS (regra do protótipo preservada) |

**Limitações da auditoria automatizada:** axe cobre ~57 % dos critérios WCAG; não foi realizado teste com leitor de tela nem com usuários. Nenhuma certificação é alegada.

## I. Lighthouse (3 execuções por modo, build local)

| Modo | Execução | Performance | Acessibilidade | Boas práticas | SEO | LCP | CLS | TBT |
|---|---|---|---|---|---|---|---|---|
| Desktop | 1 | 100 | 100 | 96 | 100 | 206 ms | 0 | 0 ms |
| Desktop | 2 | 100 | 100 | 96 | 100 | 247 ms | 0 | 0 ms |
| Desktop | 3 | 100 | 100 | 96 | 100 | 244 ms | 0 | 0 ms |
| Mobile | 1 | 99 | 100 | 96 | 100 | 751 ms | 0 | 94 ms |
| Mobile | 2 | 100 | 100 | 96 | 100 | 751 ms | 0 | 91 ms |
| Mobile | 3 | 97 | 100 | 96 | 100 | 751 ms | 0 | 198 ms |

Metas internas da especificação (≥90 / ≥95 / ≥95 / ≥95): **atingidas**.

Único item aberto em Boas práticas: `errors-in-console` — `favicon.ico` 404. **Condição pré-existente**: a home anterior também não declarava favicon (`git show ecf1328:index.html` não tem `rel="icon"`), e não existe ativo de favicon aprovado da Narrativa Social no repositório. Criar um favicon seria inventar ativo visual sem aprovação — **não foi feito**. Impacto: −4 pontos em Boas práticas, sem efeito funcional.

**Core Web Vitals de campo (INP, p75):** `BLOCKED` — exige dados reais de usuários no CrUX/Search Console. Lighthouse não mede INP de campo. Nenhum valor foi estimado.

## J. SEO verificável

`title`, `description`, `canonical`, 3 `hreflang`, `robots`, `theme-color`, `og:*`, `twitter:*`, JSON-LD válido e `sitemap.xml` com `lastmod` atualizado — todos confirmados no HTML servido. Detalhes em [seo-analytics-hubspot-v01.md](./seo-analytics-hubspot-v01.md).

## K. Gate de produção

Nenhum `push`, `merge`, `rebase` ou deploy foi executado. `main` permanece em `ecf1328`, idêntico ao site público verificado no início do trabalho. Backup com restauração testada em [backup-homepage-antes.md](./backup-homepage-antes.md).

## Evidências

| Arquivo | Conteúdo |
|---|---|
| [final-1440x970-full.png](./evidencias/final-1440x970-full.png) | Página completa desktop |
| [final-390x844-full.png](./evidencias/final-390x844-full.png) | Página completa mobile |
| [dobra-1440x970.png](./evidencias/dobra-1440x970.png) | Primeira dobra desktop |
| [dobra-390x970.png](./evidencias/dobra-390x970.png) | Primeira dobra mobile |
| [final-360x800.png](./evidencias/final-360x800.png), [final-768x1024.png](./evidencias/final-768x1024.png), [final-1024x768.png](./evidencias/final-1024x768.png), [final-1920x1080.png](./evidencias/final-1920x1080.png) | Viewports adicionais |
| [diff-1440.png](./evidencias/diff-1440.png), [diff-390.png](./evidencias/diff-390.png) | Mapas de diferença (vazios) |
| [verify-results.json](./evidencias/verify-results.json) | 63 checks com status |
| [visual-results.json](./evidencias/visual-results.json) | 28 checks de fidelidade |
| [links.json](./evidencias/links.json) | Inventário de links com status |
