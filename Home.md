# Novinky

Poslední vydaná stabilní verze:

* [MetacheckAPI 1.0.6](https://github.com/LIBCAS/MetaCheckAPI/releases/tag/v1.0.6)

# MetacheckAPI

Stručný popis:

MetacheckAPI je serverová část aplikace Metacheck. Poskytuje REST API pro přípravu, sledování a editaci metadat digitalizačních dávek, pracuje s výstupem služby Metakat a umožňuje navazující kontrolu a úpravy metadat, ALTO souborů a obrazových náhledů.

# Hlavní funkce

* evidence a správa dávek zpracování,
* spouštění, zastavení a restart zpracování dávky,
* načítání objektů a metadat z `metakat.json`,
* editace metadat objektu,
* získání ALTO XML a obrazových souborů pro objekt,
* vystavení konfigurace pro klientskou aplikaci,
* Swagger dokumentace REST API.

# Rychlá navigace

| Stránka | Obsah |
| --- | --- |
| [Quick Start](Quick-Start) | Instalace od nuly v nejkratším možném postupu. |
| [Instalace](Instalace) | Požadavky, sestavení WAR balíčku a nasazení do servlet kontejneru. |
| [Konfigurace](Konfigurace) | `METACHECK_HOME`, `metacheck.cfg`, datasource, Metakat, ProArc a cesty k souborům. |
| [Architektura](Architektura) | Přehled komponent, vazeb a toku zpracování dávky. |
| [REST API](REST-API) | Přehled endpointů a základní příklady volání. |
| [Troubleshooting](Troubleshooting) | Řešení nejčastějších problémů při instalaci a provozu. |
| [Upgrade Guide](Upgrade-Guide) | Doporučený postup aktualizace, ověření a rollbacku. |
| [Provozní příručka](Provozni-prirucka) | Logy, zálohy, monitoring a provozní checklist. |

# Technologie

| Oblast | Použito |
| --- | --- |
| Runtime | Java 21 |
| Build | Maven |
| Balíček | WAR `metacheck.war` |
| REST | Jakarta REST / Jersey |
| Databáze | PostgreSQL přes JNDI datasource `jdbc/proarc` |
| Logování | Log4j 2 |
| Dokumentace API | Swagger UI |

# Základní URL

Při standardním nasazení pod kontextem `/metacheck`:

```text
http://localhost:8080/metacheck/
http://localhost:8080/metacheck/swagger/
http://localhost:8080/metacheck/rest/v1/application
```
