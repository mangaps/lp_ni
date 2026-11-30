# Backup da homepage anterior — Narrativa Social

**Data do backup:** 2026-11-30T10:29 (America/Sao_Paulo, UTC−03:00)
**Repositório:** `C:\Users\henri\OneDrive\Projetos\Landing Page\lp_ni` (origin `github.com/mangaps/lp_ni`)
**Commit de referência:** `ecf1328` — `feat: add Flávio Bolsonaro press coverage study (PT/EN)`
**Tag Git:** `backup/homepage-20261130-1029`
**Branch de implementação:** `feat/narrativa-home-agencias-v01` (criada a partir de `ecf1328`, sem alteração em `main`)
**Árvore de trabalho no momento do backup:** limpa (nenhuma alteração não commitada foi descartada, nenhum `stash`, nenhum `reset --hard`, nenhum `clean`).

## Onde está o backup

| Artefato | Caminho | Conteúdo |
|---|---|---|
| Bundle Git completo | `C:\Users\henri\OneDrive\Projetos\Landing Page\_backups\homepage-antes-20261130-1029\repo-antes.bundle` | Todos os branches e a tag (`git bundle create --all`) — restaura o repositório inteiro |
| Snapshot de arquivos | `...\_backups\homepage-antes-20261130-1029\site\` | 17 arquivos, 241.903 bytes: todos os `.html`, `robots.txt`, `sitemap.xml`, `CNAME`, `assets\css\style.css` |
| Tag local | `backup/homepage-20261130-1029` | Referência imutável ao estado de produção anterior |

A pasta `_backups` está **fora do repositório** (é irmã de `lp_ni`), portanto não é publicada pelo GitHub Pages e não entra em nenhum deploy.

## Estado de produção no momento do backup (verificado)

Requisição real a `https://narrativasocial.com/`:

- HTTP `200`
- `<title>` servido: `Narrativa Social — Analytics e inteligência aplicados à comunicação` — **idêntico** ao `index.html` do commit `ecf1328`

Conclusão: o `main` local correspondia exatamente ao site público no início do trabalho.

## Inventário de rotas existentes (a preservar)

| Rota | Situação original |
|---|---|
| `/` (`index.html`) | Homepage PT — **única página alterada** |
| `/index-en.html` | Homepage EN — intocada |
| `/analise-cenario-digital.html` / `-en.html` | Artigo PT/EN — intocado |
| `/o-que-a-ia-diz-sobre-sua-marca.html` / `-en.html` | Artigo PT/EN — intocado |
| `/estudo-cobertura-flavio-bolsonaro.html` / `-en.html` | Estudo PT/EN — intocado |
| `/terras-raras-municao-politica.html` / `-en.html` | Artigo PT/EN — intocado |
| `/quando-distribuicao-decide-eleicoes.html` / `-en.html` | Artigo PT/EN — intocado |
| `/privacidade.html` | Política de privacidade — intocada |
| `/robots.txt`, `/sitemap.xml`, `/CNAME`, `/assets/**` | Preservados; nenhum asset removido |

Âncoras e funcionalidades da home anterior que continuam existindo na nova home:

| Item anterior | Como foi preservado |
|---|---|
| `index.html#newsletter` (destino de 10 links nas páginas de artigo) | Bloco `#newsletter` no rodapé da nova home, com o mesmo destino `hsforms.com` |
| Links para os 5 artigos | Listados no rodapé (`<nav aria-label="Artigos publicados">`) |
| `privacidade.html`, versão EN, LinkedIn | No rodapé |
| `mailto:` do fundador, Tagarelo, LinkedIn | Mantidos no corpo da página |
| GA4 `G-H2D0FBN1YD` | A home anterior **não possuía** GA4 (auditado); a nova também não, por decisão do titular nesta fase |
| `google-site-verification`, canonical, hreflang, JSON-LD | Preservados/atualizados no `<head>` |

## Procedimento de restauração — TESTADO

A restauração foi exercitada em worktree isolado, sem tocar em produção nem em `main`:

```powershell
git worktree add "…\_backups\homepage-antes-20261130-1029\restore-test" "backup/homepage-20261130-1029"
```

Resultado: `index.html` restaurado com SHA-256 `9F2BBD06F3EA4A39055F937FA9C3AAE69065541D899DF9985C67A87D493FCAA5`, **idêntico** ao `index.html` de `main`. O worktree de teste foi removido em seguida.

Restauração a partir do bundle, se o repositório local for perdido:

```powershell
git clone "…\_backups\homepage-antes-20261130-1029\repo-antes.bundle" lp_ni-restaurado
```

## O que NÃO foi feito (e não deve ser feito sem autorização)

- Nenhum `push`, `merge`, `rebase` ou alteração de remotes.
- Nenhum deploy, nenhuma alteração de DNS, nenhum toque em `main`.
- Nenhum segredo, variável de ambiente, token ou dado pessoal foi copiado para o backup ou para o repositório.
