# Návrh GitHub wiki

Tato složka obsahuje připravený Markdown obsah pro GitHub wiki projektu MetacheckAPI.

## Soubory

| Soubor | Cílová wiki stránka |
| --- | --- |
| `Home.md` | Home |
| `Instalace.md` | Instalace |
| `Konfigurace.md` | Konfigurace |
| `REST-API.md` | REST API |
| `Release-1.0.2.md` | MetacheckAPI 1.0.2 |
| `_Sidebar.md` | Boční navigace GitHub wiki |

## Publikace do GitHub wiki

GitHub wiki je samostatný git repozitář se suffixem `.wiki.git`. Obvyklý postup:

```bash
git clone git@github.com:<owner>/<repository>.wiki.git
cp github-wiki/*.md <repository>.wiki/
cd <repository>.wiki
git add .
git commit -m "Add initial MetacheckAPI wiki"
git push
```

Pokud wiki repozitář ještě neexistuje, nejdříve založte první stránku v GitHub UI v záložce Wiki. Tím GitHub vytvoří wiki repozitář.

Náhled a drobné úpravy je vhodné udělat přímo ve Wiki rozhraní GitHubu po pushi.
