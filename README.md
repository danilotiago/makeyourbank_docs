# makeyourbank

Um banco de varejo fictício, documentado como se fosse real. O sistema simula contas, movimentação de dinheiro, liquidação e prevenção a fraude; este repositório guarda o registro de engenharia do projeto.

**O documento é a entrega. O código é a evidência.**

📖 **Site:** https://danilotiago.github.io/makeyourbank_docs/ (PT) · [`/en/`](https://danilotiago.github.io/makeyourbank_docs/en/) (EN)

## Os repositórios

| Repositório | O que é |
|---|---|
| **makeyourbank_docs** (este) | Casos, ADRs, arquitetura, requisitos |
| [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) | O sistema: ledger, contas, transferências |
| [makeyourbank_frontend](https://github.com/danilotiago/makeyourbank_frontend) | Interface |

## Estrutura

```
docs/
  index.md              home em portugues (idioma padrao)
  index.en.md           mesma pagina em ingles
  cases/                formato longo: um problema de engenharia por caso
  decisions/            ADRs, uma pagina por decisao
  architecture/         diagramas C4 e requisitos nao funcionais
mkdocs.yml              config, menu e configuracao de idiomas
.github/workflows/      builda e publica o site a cada push na main
```

## Como funciona o bilíngue

Sufixo no nome do arquivo, com o **português como padrão**:

| Arquivo | Vira |
|---|---|
| `docs/cases/001-foo.md` | `/cases/001-foo/` (português) |
| `docs/cases/001-foo.en.md` | `/en/cases/001-foo/` (inglês) |

Página sem tradução cai automaticamente no idioma padrão, com a navegação já traduzida. Nada quebra se um `.en.md` faltar.

Os rótulos do menu são traduzidos em `mkdocs.yml`, no bloco `nav_translations` da língua `en`. Ao adicionar uma página nova ao `nav`, adicione também a tradução do rótulo lá.

## Rodando local

Sempre a partir da **raiz** do projeto (não de dentro de `docs/`):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Abre em http://127.0.0.1:8000 (português) e http://127.0.0.1:8000/en/ (inglês).

## Publicando

Push na `main`. O workflow builda e publica no GitHub Pages.

Configuração única no GitHub: **Settings → Pages → Source: GitHub Actions**.

## Adicionando um caso

1. Copie `docs/cases/case-template.md` para `docs/cases/NNN-titulo-curto.md` (PT)
2. Copie `docs/cases/case-template.en.md` para `docs/cases/NNN-titulo-curto.en.md` (EN)
3. Adicione ao `nav:` do `mkdocs.yml` e ao `nav_translations` da língua `en`
4. Adicione a linha nas tabelas de `docs/index.md` e `docs/cases/index.md` (e nos `.en.md` equivalentes)
5. Escreva o ADR em `docs/decisions/` se o caso gerou uma decisão
6. Não publique sem a seção "Como eu provei" preenchida

---

*Banco fictício. Nenhuma organização real é descrita neste projeto, e nenhum dado é de pessoa real.*
