# Navrh GitHub wiki

Tato slozka obsahuje pripraveny Markdown obsah pro GitHub wiki projektu MetacheckAPI.

## Soubory

| Soubor | Cilova wiki stranka |
| --- | --- |
| `Home.md` | Home |
| `Instalace.md` | Instalace |
| `Konfigurace.md` | Konfigurace |
| `REST-API.md` | REST API |
| `Release-1.0.2.md` | MetacheckAPI 1.0.2 |
| `_Sidebar.md` | Bocni navigace GitHub wiki |

## Publikace do GitHub wiki

GitHub wiki je samostatny git repozitar se suffixem `.wiki.git`. Obvykly postup:

```bash
git clone git@github.com:<owner>/<repository>.wiki.git
cp github-wiki/*.md <repository>.wiki/
cd <repository>.wiki
git add .
git commit -m "Add initial MetacheckAPI wiki"
git push
```

Pokud wiki repozitar jeste neexistuje, nejdrive zalozte prvni stranku v GitHub UI v zalozce Wiki. Tim GitHub vytvori wiki repozitar.

Nahled a drobne upravy je vhodne udelat primo ve Wiki rozhrani GitHubu po pushi.

