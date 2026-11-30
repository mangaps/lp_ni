# Implementação da homepage v01 — Narrativa Social

**Branch:** `feat/narrativa-home-agencias-v01` · **Base:** `ecf1328` (`main`) · **Data:** 2026-11-30
**Fonte canônica:** `references/homepage-redesign-2027/07_NarrativaSocial_Homepage_Prototipo_v0.1.html`
**SHA-256 da fonte:** `570ebb9452ea1390b02789e5cf3eef45f9e6f16be2096b1088982759f7a2670d` — **confere** com o hash declarado na especificação. O arquivo foi entregue com outro nome; o hash prova que é a mesma versão.

## Stack

O site é HTML estático puro servido pelo GitHub Pages (`CNAME` → `narrativasocial.com`), sem build, sem framework, sem `package.json`. A homepage anterior também usava CSS embutido em `index.html` com `<style>` inline — portanto a nova home segue exatamente esse padrão. **Nenhuma dependência foi adicionada ao site.** Nenhuma migração de plataforma, nenhum Tailwind/React/Bootstrap, nenhuma fonte externa (o protótipo usa Arial; o Google Fonts que existia na home anterior deixou de ser carregado).

## Arquivos

| Arquivo | Ação |
|---|---|
| `index.html` | Reescrito a partir do protótipo (conteúdo, DOM e CSS preservados) |
| `assets/icons/whatsapp.svg` | Novo — ícone oficial do Bootstrap Icons (licença MIT), alterado apenas `fill` para `#ffffff` e `width/height` para 24 para ficar visível sobre o verde `#16483f` |
| `sitemap.xml` | `lastmod` da home PT atualizado para `2026-11-30` (única URL com conteúdo alterado) |
| `.gitignore` | Novo — impede que `references/` (protótipo "não publicado") e tooling local sejam publicados pelo Pages |
| `docs/*` | Novo — documentação de backup, QA, SEO/analytics, rollback e esta nota |

**Não modificados:** `index-en.html`, os 10 artigos PT/EN, `privacidade.html`, `robots.txt`, `CNAME`, `assets/css/style.css`, `assets/logos/*`.

## Mudanças em relação ao protótipo — uma a uma

### 1. Faixa de protótipo removida
Removido `<div class="preview">PROTÓTIPO PARA APROVAÇÃO · HOMEPAGE V0.1 · NÃO PUBLICADO</div>` e a regra CSS `.preview`. Autorizado explicitamente pela especificação (mudanças visuais permitidas).

### 2. Rodapé
- Removida a expressão "Protótipo de homepage · Não publicado".
- Removido o link autorreferencial "Site atual ↗".
- Mantidos "© 2026 Narrativa Social" e o link do LinkedIn.
- **Adicionado** um bloco utilitário discreto (`<div class="ns-utility">`), em tipografia de rodapé (12px, tokens existentes, sem cards nem sombras), com três partes:
  1. `#newsletter` — mantém o destino existente `uxtmk.share.hsforms.com/279so9LdfTaen-uZ3JtjSGA`;
  2. `<nav aria-label="Artigos publicados">` — os 5 artigos PT;
  3. `<nav aria-label="Páginas do site">` — versão EN (`hreflang="en"`) e Política de privacidade.

**Por que foi necessário:** `index.html#newsletter` é destino de **10 links** dentro das páginas de artigo (botão de navegação e CTA no corpo, em PT). Sem o `id="newsletter"`, esses links quebrariam — regressão concreta. Além disso, os 5 artigos deixariam de ter caminho a partir da home. A especificação autoriza expressamente "adaptação mínima no rodapé" nesse caso, e proíbe acrescentar itens ao cabeçalho. **Desvio visual documentado:** a home fica ~215px (desktop) / ~370px (mobile) mais alta apenas no rodapé; todo o conteúdo acima do rodapé é pixel-idêntico ao protótipo.

### 3. WhatsApp flutuante (única adição visual no corpo)
```html
<a class="ns-whatsapp" href="https://wa.me/5511985053446" target="_blank" rel="noopener noreferrer"
   aria-label="Tire suas dúvidas pelo WhatsApp" title="Tire suas dúvidas pelo WhatsApp"
   data-contact-channel="whatsapp" data-contact-placement="floating">
  <img src="assets/icons/whatsapp.svg" alt="" width="24" height="24" aria-hidden="true">
  <span class="ns-whatsapp__label">Tire suas dúvidas</span>
</a>
```
CSS idêntico ao especificado (pílula 50px em desktop, 52×52 em mobile, `env(safe-area-inset-*)`, foco `#ee8c66`). Caminho ajustado de `/assets/icons/` para `assets/icons/` (relativo, compatível com Pages e com preview local). Contraste texto/fundo: branco sobre `#16483f` ≈ 9,9:1. No mobile, `footer{padding-bottom:84px}` evita que o botão cubra o conteúdo do rodapé.

### 4. `<head>` — SEO técnico preservado e atualizado
- Preservados do site anterior: `meta robots`, `google-site-verification`, `canonical`, os 3 `hreflang`, `og:type/url/site_name`, `twitter:card`.
- Adicionado `og:locale` (`pt_BR`).
- `title`, `description`, `og:title`, `og:description`, `twitter:*` passam a usar os textos do protótipo, conforme a especificação (§8).
- **Não** foi adicionado `og:image` — não existe asset aprovado para isso; a especificação proíbe inventar.

### 5. JSON-LD
Preservado o `@graph` do site anterior (`Organization`, `Person` Henrique Paludetto, `WebSite`, `WebApplication` Tagarelo). Duas atualizações, ambas por coerência com o conteúdo visível:
- `Organization.description` alinhada à nova meta description;
- `Organization.email` = `henrique@narrativasocial.com` (e-mail agora exibido na página).

Nenhum `LocalBusiness`, endereço, `FAQPage`, `HowTo`, review, preço ou dado não confirmado foi criado.

### 6. Acessibilidade — correções mínimas e documentadas

| Ajuste | Motivo técnico | Efeito visual |
|---|---|---|
| `.step .snum` de `#36806f` para `#327765` | 4,38:1 era insuficiente para texto 12px (WCAG AA exige 4,5:1); agora 4,95:1 | Imperceptível (mesma família de verde) |
| `<span>COMO ATUAMOS</span>` → `<h2>COMO ATUAMOS</h2>` + CSS `.panel-kicker span:first-child` → `.panel-kicker > :first-child{margin:0}` | Ordem de headings era h1 → h3 (salto). Agora h1 → h2 → h3 | Nenhum — diff de pixels 0,000% |
| Removido `aria-label` do `<div class="right-panel">` | `aria-label` em `div` sem role é ARIA inválido; rótulo passou a ser redundante com o `h2` "COMO ATUAMOS" | Nenhum |
| `<!doctype html>` → `<!DOCTYPE html>` | Consistência com as demais páginas do site | Nenhum |
| `Analytics & Intelligence Manager` → `Analytics &amp; Intelligence Manager` | Ampersand não escapado (validação HTML) | Nenhum (renderiza igual) |

### 7. JavaScript
10 linhas, com dois propósitos demonstráveis exigidos pela especificação: fechar o menu `<details>` após navegar por um link e fechar com `Escape` devolvendo o foco ao `summary`. Sem bibliotecas, sem listeners de analytics.

### 8. O que **não** foi feito
- Nenhum evento GA4, nenhuma tag GTM, nenhum script HubSpot, nenhum banner de consentimento. Ver [seo-analytics-hubspot-v01.md](./seo-analytics-hubspot-v01.md).
- Nenhuma animação, imagem de banco, depoimento, logo de cliente, número de desempenho, gráfico fictício ou nova seção.
- Nenhuma alteração em `main`, nenhum `push`.

## Como visualizar

```powershell
cd "C:\Users\henri\OneDrive\Projetos\Landing Page\lp_ni"
python -m http.server 8787
# abrir http://127.0.0.1:8787/
```
