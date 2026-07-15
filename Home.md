# MetacheckAPI

## Novinky

Poslední vydaná stabilní verze:

* [MetacheckAPI 1.0.2](Release-1.0.2)

## MetacheckAPI

Stručný popis:

MetacheckAPI je serverová část aplikace Metacheck. Poskytuje REST API pro přípravu, sledování a editaci metadat digitalizačních dávek, pracuje s výstupem služby Metakat a umožňuje navazující kontrolu a úpravy metadat, ALTO souborů a obrazových náhledů.

## Hlavní funkce

* evidence a správa dávek zpracování,
* spouštění, zastavení a restart zpracování dávky,
* načítání objektů a metadat z `metakat.json`,
* editace metadat objektu,
* získání ALTO XML a obrazových souborů pro objekt,
* vystavení konfigurace pro klientskou aplikaci,
* Swagger dokumentace REST API.

## Rychlá navigace

| Stránka | Obsah |
| --- | --- |
| [Instalace](Instalace) | Požadavky, sestavení WAR balíčku a nasazení do servlet kontejneru. |
| [Konfigurace](Konfigurace) | `METACHECK_HOME`, `metacheck.cfg`, datasource, Metakat, ProArc a cesty k souborům. |
| [REST API](REST-API) | Přehled endpointů a základní příklady volání. |
| [MetacheckAPI 1.0.2](Release-1.0.2) | Poznámky k aktuální stabilní verzi. |

## Technologie

| Oblast | Použito |
| --- | --- |
| Runtime | Java 21 |
| Build | Maven |
| Balíček | WAR `metacheck.war` |
| REST | Jakarta REST / Jersey |
| Databáze | PostgreSQL přes JNDI datasource `jdbc/proarc` |
| Logování | Log4j 2 |
| Dokumentace API | Swagger UI |

## Základní URL

Při standardním nasazení pod kontextem `/metacheck`:

```text
http://localhost:8080/metacheck/
http://localhost:8080/metacheck/swagger/
http://localhost:8080/metacheck/rest/v1/application
```
