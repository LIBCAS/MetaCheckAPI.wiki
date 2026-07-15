# MetacheckAPI

## Novinky

Posledni vydana stabilni verze:

* [MetacheckAPI 1.0.2](Release-1.0.2)

## MetacheckAPI

Strucny popis:

MetacheckAPI je serverova cast aplikace Metacheck. Poskytuje REST API pro pripravu, sledovani a editaci metadat digitalizacnich davek, pracuje s vystupem sluzby Metakat a umoznuje navazujici kontrolu a upravy metadat, ALTO souboru a obrazovych nahledu.

## Hlavni funkce

* evidence a sprava davek zpracovani,
* spousteni, zastaveni a restart zpracovani davky,
* nacitani objektu a metadat z `metakat.json`,
* editace metadat objektu,
* ziskani ALTO XML a obrazovych souboru pro objekt,
* vystaveni konfigurace pro klientskou aplikaci,
* Swagger dokumentace REST API.

## Rychla navigace

| Stranka | Obsah |
| --- | --- |
| [Instalace](Instalace) | Pozadavky, sestaveni WAR balicku a nasazeni do servlet kontejneru. |
| [Konfigurace](Konfigurace) | `METACHECK_HOME`, `metacheck.cfg`, datasource, Metakat, ProArc a cesty k souborum. |
| [REST API](REST-API) | Prehled endpointu a zakladni priklady volani. |
| [MetacheckAPI 1.0.2](Release-1.0.2) | Poznamky k aktualni stabilni verzi. |

## Technologie

| Oblast | Pouzito |
| --- | --- |
| Runtime | Java 21 |
| Build | Maven |
| Balicek | WAR `metacheck.war` |
| REST | Jakarta REST / Jersey |
| Databaze | PostgreSQL pres JNDI datasource `jdbc/proarc` |
| Logovani | Log4j 2 |
| Dokumentace API | Swagger UI |

## Zakladni URL

Pri standardnim nasazeni pod kontextem `/metacheck`:

```text
http://localhost:8080/metacheck/
http://localhost:8080/metacheck/swagger/
http://localhost:8080/metacheck/rest/v1/application
```

