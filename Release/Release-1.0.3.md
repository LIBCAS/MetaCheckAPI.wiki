# MetacheckAPI 1.0.3

## Stav

Stabilní verze: `1.0.3`

Artefakt:

```text
target/metacheck.war
```

## Co se změnilo

* Při zpracování dávky se nově vyhledá a odešle soubor `packageInfo.json` do MetaKatu.
* Soubor `packageInfo.json` se hledá nejprve ve složce s obrazovými daty a poté ve složce dávky.
* Pokud je `packageInfo.json` nalezen, MetaKat job se zakládá s příznakem pro metadata JSON.
* Log dávky při chybě nově zachová předchozí průběh zpracování a chybovou zprávu připojí na konec.
* Swagger/OpenAPI specifikace byla aktualizována: filtr dávky používá query parametr `folder` místo dřívějšího `path`.
* Verze aplikace v Maven konfiguraci byla navýšena na `1.0.3`.

## Kompatibilita

| Oblast | Hodnota |
| --- | --- |
| Java | 21 |
| Servlet API | Jakarta Servlet 6 |
| REST API | Jakarta REST 3.1 / Jersey 3.1 |
| Databáze | PostgreSQL |
| Balení | WAR |

## Build

```bash
mvn clean package
```

## Ověření po nasazení

```bash
curl http://localhost:8080/metacheck/rest/v1/application
```

Swagger:

```text
http://localhost:8080/metacheck/swagger/
```
