# MetacheckAPI 1.0.2

## Stav

Stabilni verze: `1.0.2`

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
| Databaze | PostgreSQL |
| Baleni | WAR |

## Hlavni obsah verze

* REST API pod `/rest/v1`.
* Swagger UI pod `/swagger/`.
* Sprava davek pres endpointy `/batch`.
* Editace metadat objektu pres `/object/metadata`.
* Ziskani ALTO XML a obrazovych souboru objektu.
* Konfigurace pres `metacheck.cfg`.
* Napojeni na Metakat API.
* Napojeni na ProArc importni slozku a datasource `jdbc/proarc`.

## Build

```bash
mvn clean package
```

## Overeni po nasazeni

```bash
curl http://localhost:8080/metacheck/rest/v1/application
```

Swagger:

```text
http://localhost:8080/metacheck/swagger/
```

