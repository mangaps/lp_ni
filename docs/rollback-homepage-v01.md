# Rollback da homepage — v01

## Cenário 1 — antes de qualquer publicação (estado atual)

`main` **nunca foi alterado**. A nova home existe apenas no branch local `feat/narrativa-home-agencias-v01`.

Rollback = descartar o branch. Nada em produção muda.

```powershell
git switch main
git branch -D feat/narrativa-home-agencias-v01
```

## Cenário 2 — depois de publicar (merge em `main`)

O GitHub Pages publica a partir de `main`. Para reverter o que está no ar:

```powershell
git switch main
git revert --no-edit <sha-do-merge>      # cria um commit inverso, histórico preservado
git push origin main
```

O Pages republica em poucos minutos. **Não usar `reset --hard` + force push** — reescreve histórico e viola a política de preservação.

Alternativa de emergência (restauração byte a byte do estado anterior), usando o backup:

```powershell
git switch main
git restore --source=backup/homepage-20261130-1029 -- index.html assets/icons/whatsapp.svg
```

Se a home antiga precisar voltar inteira:

```powershell
git restore --source=backup/homepage-20261130-1029 -- .
```

## Cenário 3 — repositório local perdido/corrompido

```powershell
git clone "C:\Users\henri\OneDrive\Projetos\Landing Page\_backups\homepage-antes-20261130-1029\repo-antes.bundle" lp_ni-restaurado
```

## Validação pós-rollback

1. `https://narrativasocial.com/` retorna HTTP 200 e `<title>` = `Narrativa Social — Analytics e inteligência aplicados à comunicação` (título da home anterior).
2. `index.html#newsletter` volta a ser a seção de captura da home antiga.
3. Os 10 links PT/EN de artigos continuam retornando 200.
4. `robots.txt` e `sitemap.xml` inalterados.

## Referências

- Backup e prova de restauração: [backup-homepage-antes.md](./backup-homepage-antes.md)
- Tag de segurança: `backup/homepage-20261130-1029` (commit `ecf1328`)
