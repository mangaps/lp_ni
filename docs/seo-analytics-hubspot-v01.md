# Estado real de SEO, Analytics, HubSpot e privacidade — v01

**Data da auditoria:** 2026-11-30 · **Escopo:** homepage PT (`index.html`) e repositório inteiro (leitura)
**Método:** inspeção de código (`git grep`), requisição real a produção e execução em Chromium local.

## 1. Google Analytics 4 / Google Tag Manager — estado ANTES

| Fato verificado | Evidência |
|---|---|
| GA4 `G-H2D0FBN1YD` instalado **diretamente** via `gtag.js` em **11 arquivos** | `index-en.html` + os 10 artigos PT/EN (`gtag('config', 'G-H2D0FBN1YD')`) |
| **A homepage PT (`index.html`) NÃO tinha GA4** | nenhuma ocorrência de `gtag`/`googletagmanager` em `index.html` |
| Nenhum contêiner GTM | 0 ocorrências de `GTM-` no repositório |
| Nenhum banner/gestor de consentimento | 0 ocorrências; nenhum CMP instalado |
| Enhanced Measurement / Consent Mode | não configurados no código |

Consequência direta: hoje a página mais visitada do site não é medida, enquanto os artigos são. Isso é uma inconsistência **pré-existente**, não introduzida por esta implementação.

## 2. Google Analytics — estado DEPOIS (decisão do titular)

**Decisão registrada em 2026-11-30:** nenhuma tag de analytics entra nesta fase; a avaliação fica para a etapa conjunta, posterior à homologação visual.

Estado entregue: **idêntico ao anterior** — a nova home também não carrega GA4. Nenhum ID inventado, nenhuma tag duplicada, nenhum evento disparado.

Especificação pronta para ativar depois (não implementada, por falta de autorização):

| Evento | Onde | Parâmetros (sem PII) |
|---|---|---|
| `contact_click` | clique no WhatsApp flutuante | `contact_channel=whatsapp`, `placement=floating`, `page_type=home` |
| `contact_click` | clique no `mailto:` da seção de contato | `contact_channel=email`, `placement=contact_section`, `page_type=home` |
| `cta_click` (opcional) | CTA da hero | `cta_id=hero_conversar` / `hero_atuacao`, `destination_type=anchor`, `page_type=home` |

Os elementos já carregam `data-contact-channel` e `data-contact-placement`, para que a ativação futura não exija mudança de markup. `generate_lead` **não** deve ser usado para cliques — não há geração de lead comprovada.

**Pendência jurídica registrada:** a política de privacidade ([privacidade.html](../privacidade.html)) afirma uso de cookies e de ferramentas como "Google Analytics, Meta Pixel", mas o site não possui banner de consentimento nem Meta Pixel instalado. Antes de ativar qualquer coleta nova, a base legal, o aviso e o mecanismo de consentimento precisam ser decididos. Nada disso foi alterado nesta entrega.

## 3. HubSpot — estado ANTES

| Fato verificado | Evidência |
|---|---|
| **Nenhum** código de rastreamento HubSpot (`js.hs-scripts.com`, `hs-script-loader`) | 0 ocorrências em todo o repositório |
| Integração existente é apenas por **link** para formulários hospedados no HubSpot | `uxtmk.share.hsforms.com/279so9LdfTaen-uZ3JtjSGA` (newsletter PT/EN) e `.../2n3GmQdydTiiz-lZ3UwtOzQ` (estudo) |
| Nenhum formulário embutido, pop-up, chat ou widget | 0 ocorrências |

## 4. HubSpot — estado DEPOIS

- **Nenhum** script HubSpot adicionado (não há Hub ID real disponível; a especificação proíbe inventar).
- Nenhum formulário novo criado.
- Nenhum contato criado, nenhuma lista, workflow ou campanha.
- O CTA de newsletter no rodapé continua apontando para o **mesmo formulário hospedado já existente** — nenhuma coleta nova é introduzida na home.

Verificação em plataforma (HubSpot/GA4) **não executada**: depende de acesso à conta — `BLOCKED por dependência externa`.

## 5. Search Console / indexabilidade

| Item | Estado |
|---|---|
| `meta google-site-verification` (`Ljy4x_4I9Hjo2PzQvGXBYuD5k9q6QhCgZnaADiQw7Ko`) | **preservada** no `<head>` da nova home |
| `robots.txt` | inalterado — permite todos os bots, inclusive `OAI-SearchBot` e `PerplexityBot`, e aponta o sitemap |
| `sitemap.xml` | única alteração: `lastmod` da home PT de `2026-08-11` para `2026-11-30`. Nenhuma URL adicionada/removida |
| `canonical` | `https://narrativasocial.com/` (sem `www`, com barra final) — coerente com `CNAME` e com o site em produção |
| `hreflang` | `pt-BR` → `/`, `en` → `/index-en.html`, `x-default` → `/` — recíprocos com `index-en.html` (não alterado) |
| Páginas de artigo | todas com HTTP 200 no preview local; nenhuma removida ou redirecionada |
| Staging | não existe ambiente de staging neste repositório |
| Search Console | **não acessado** (sem credenciais) — `BLOCKED`; nenhuma métrica de cliques/consultas foi inventada |

## 6. Dados estruturados (JSON-LD)

`@graph` preservado do site anterior, com 2 ajustes de coerência:

| Nó | Mudança |
|---|---|
| `Organization` | `description` alinhada ao novo posicionamento; `email` adicionado (agora exibido na página) |
| `Person` (Henrique Paludetto) | inalterado (`image`, `jobTitle`, `sameAs` LinkedIn) |
| `WebSite` | inalterado |
| `WebApplication` (Tagarelo) | inalterado |

Não foram criados `LocalBusiness`, `FAQPage`, `HowTo`, `Review`, endereço, data de fundação, tamanho de equipe, prêmios ou preços. Validação estrutural: JSON parseado sem erro em todas as execuções de QA. Validação no *Rich Results Test* depende de acesso web externo — não executada.

## 7. AEO / GEO

Tratado como clareza informacional e SEO técnico, não como plugin:

- Conteúdo integralmente em HTML servido (sem SPA, sem renderização client-side para texto).
- Um único H1, hierarquia h1 → h2 → h3 sequencial verificada (corrigida no painel do hero).
- Âncoras `#inicio`, `#atuacao`, `#metodo`, `#sobre`, `#produto`, `#conversa` funcionais.
- `lang="pt-BR"`, `robots.txt` permissivo, sitemap íntegro, `Organization` verdadeira.
- **Não** foram criados: `llms.txt`, `ai.txt`, FAQ artificial, citação inventada, página oculta, schema sem sustentação factual ou promessa de citação em motores de IA.

## 8. Pendências que exigem decisão humana

1. **GA4 na home** — ativar `G-H2D0FBN1YD` + eventos `contact_click` (depende de decisão sobre consentimento).
2. **HubSpot** — instalar o tracking code real (precisa do Hub ID e da decisão de privacidade).
3. **Meta Pixel** citado na política de privacidade — decidir se é instalado ou se o texto é corrigido.
4. **Search Console** — acesso para baseline e envio de sitemap após publicação.
5. **Link do Tagarelo** — ver [qa-homepage-v01.md](./qa-homepage-v01.md#bloqueios-externos): `https://www.tagarelo.com.br/` responde **404** em navegador real.
6. **Versão EN** — `index-en.html` mantém posicionamento antigo (a especificação proíbe criar tradução).
