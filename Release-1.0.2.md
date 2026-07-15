# MetacheckAPI 1.0.2

## Stav

Stabilní verze: `1.0.2`

Artefakt:

```text
target/metacheck.war
```

## Kompatibilita

| Oblast | Hodnota |
| --- | --- |
| Java | 21 |
| Servlet API | Jakarta Servlet 6 |
| REST API | Jakarta REST 3.1 / Jersey 3.1 |
| Databáze | PostgreSQL |
| Balení | WAR |

## Hlavní obsah verze

* REST API pod `/rest/v1`.
* Swagger UI pod `/swagger/`.
* Správa dávek přes endpointy `/batch`.
* Editace metadat objektu přes `/object/metadata`.
* Získání ALTO XML a obrazových souborů objektu.
* Konfigurace přes `metacheck.cfg`.
* Napojení na Metakat API.
* Napojení na ProArc importní složku a datasource `jdbc/proarc`.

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
