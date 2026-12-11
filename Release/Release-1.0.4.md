# MetacheckAPI 1.0.4

## Stav

Stabilní verze: `1.0.4`

Artefakt:

```text
target/metacheck.war
```

## Co se změnilo

* Engine zadaný při vytvoření dávky přes formulářový parametr `engine` se nově ukládá k dávce a předává při zakládání jobu v MetaKatu.
* Zvolený engine se načítá z databáze také při dalším zpracování dávky.
* Databázová vrstva podporuje filtrování dávek podle enginu.
* Databázové schéma bylo povýšeno z verze 2 na 3. Tabulka `METACHECK_BATCH` byla rozšířena o sloupec `ENGINE`.
* Verze aplikace v Maven konfiguraci byla navýšena na `1.0.4`.

## Kompatibilita

| Oblast | Hodnota |
| --- | --- |
| Java | 21 |
| Servlet API | Jakarta Servlet 6 |
| REST API | Jakarta REST 3.1 / Jersey 3.1 |
| Databáze | PostgreSQL, schéma Metacheck verze 3 |
| Balení | WAR |

## Upgrade z 1.0.3

1. Zálohujte WAR, konfiguraci a databázi podle [Upgrade Guide](https://github.com/LIBCAS/MetaCheckAPI/wiki/Upgrade-Guide).
2. Nasaďte nový `metacheck.war`. Aplikace automaticky doplní sloupec `ENGINE` a povýší databázové schéma na verzi 3; databázový účet musí mít oprávnění k úpravě schématu.
3. Ověřte seznam dostupných enginů přes `/rest/v1/batch/engines`.
4. Vytvořte testovací dávku s parametrem `engine` a ověřte, že MetaKat job používá vybraný engine.

## Build

```bash
mvn clean package
```

## Ověření po nasazení

```bash
curl http://localhost:8080/metacheck/rest/v1/application
curl http://localhost:8080/metacheck/rest/v1/batch/engines
```

Při založení testovací dávky použijte `POST /rest/v1/batch` s formulářovými parametry `folder` a `engine`. Hodnotu `engine` převezměte ze seznamu enginů vašeho MetaKatu.

Swagger:

```text
http://localhost:8080/metacheck/swagger/
```
