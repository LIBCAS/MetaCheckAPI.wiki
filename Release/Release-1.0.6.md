# MetacheckAPI 1.0.6

## Stav

Stabilní verze: `1.0.6`

Artefakt:

```text
target/metacheck.war
```

## Co se změnilo

### Metadata MODS

* Metadata objektů se nově načítají a ukládají jako MODS XML. Odpověď endpointu `/rest/v1/object/metadata` obsahuje `uuid`, `model`, `mods` a `evidence` místo dosavadního seznamu `elementsInfoResponse`.
* Při importu výsledku MetaKatu se soubory ze složky `mods` vkládají do odpovídajících objektů v `metakat.json`.
* Ukládaná metadata se validují proti schématu MODS 3.8.
* API poskytuje informace o původu metadat, jejich spolehlivosti a odkazech na zdrojové strany včetně souřadnic oblastí obrazu.
* Hromadná editace podporuje vedle parametru `updates` také opakovaný parametr `pid` se společnými parametry `field` a `value`. Jedním požadavkem tak lze změnit stejné pole více objektům.

### Stromová struktura dávky

* Nové endpointy `GET` a `PUT /rest/v1/batch/{batchId}/structure` umožňují načíst a upravit logickou strukturu dávky.
* Lze přesouvat objekty, přidávat svazky, čísla, přílohy, kapitoly a články a mazat povolené logické objekty. Nové objekty získají základní MODS metadata.
* API kontroluje vazby podle pravidel ProArcu, duplicity identifikátorů a cykly. Naskenované strany a kořenové objekty nelze smazat.
* Odpověď obsahuje `allowedChildren`, `canDelete` a `revision`. Při odeslání již neaktuální revize vrátí API HTTP `409`.
* Strukturu lze upravovat ve stavech `GENERATED` a `EDITING`; ve stavu `EDITED` ji lze pouze číst.

### Zpracování přes MetaKat

* Integrace byla upravena pro MetaKat API 1.5, včetně filtrování enginů a parametrů `final_log` a `final_log_user` při dokončení jobu.
* Před odesláním dávky se kontroluje přítomnost odpovídajícího ALTO XML pro každý obrazový soubor. Chybějící ALTO zpracování zastaví s chybou.
* U dávky se ukládá identifikátor jobu `metakatJobId` a krok zpracování `processingStep`; obě hodnoty jsou dostupné také v REST API.
* Restart může navázat na čekání na výsledek, stahování nebo import bez opakovaného nahrávání vstupů. Přerušené nahrávání zahájí nový job.
* Výsledek se stahuje do pracovní složky `.metacheck-{batchId}`. ZIP se před importem ověřuje a výsledný JSON se nahrazuje až po úspěšném zápisu.
* Stav jobu `error` již není považován za konečné selhání; aplikace dále čeká na výsledek. Konečnými chybovými stavy jsou `failed` a `cancelled`.

### Přihlášení přes Keycloak

* REST API nově vyžaduje access token v hlavičce `Authorization: Bearer <token>` a nakonfigurovanou realm roli.
* Ověřuje se podpis, vydavatel, klient, audience, platnost tokenu a aktivní relace přes Keycloak `userinfo`. Sdílené SSO odhlášení se projeví při následujícím chráněném požadavku.
* Veřejný endpoint `/auth/config` poskytuje klientovi režim přihlášení, issuer a client ID. Chráněný endpoint `/isLogged` ověřuje přihlášení.
* Základní informace na `GET` a `HEAD /rest/v1/application` zůstávají veřejné.
* Přihlášení, obnovu tokenu a odhlášení zajišťuje klient přímo vůči Keycloaku pomocí Authorization Code + PKCE.

## Kompatibilita

| Oblast | Hodnota |
| --- | --- |
| Java | 21 |
| Servlet API | Jakarta Servlet 6 |
| REST API | Jakarta REST 3.1 / Jersey 3.1 |
| Databáze | PostgreSQL, schéma Metacheck verze 4 |
| MetaKat | Integrace pro API 1.5 |
| Metadata | MODS 3.8 |
| Autentizace | Keycloak, Bearer access token a realm role |
| Balení | WAR |

## Upgrade z 1.0.5

1. Zálohujte WAR, konfiguraci, databázi a dávkové složky podle [Upgrade Guide](https://github.com/LIBCAS/MetaCheckAPI/wiki/Upgrade-Guide).
2. Doplňte nastavení Keycloaku do `metacheck.cfg`. Hodnoty musí odpovídat vašemu prostředí; issuer musí být uveden v `keycloak.trustedIssuers`.

   ```properties
   keycloak.issuer=https://sso.example.org/realms/proarc
   keycloak.clientId=proarcClient
   keycloak.trustedIssuers=https://sso.example.org/realms/proarc
   keycloak.audience=proarcClient
   keycloak.httpTimeoutMillis=5000
   keycloak.requiredRole=proarc
   ```

   Pokud `keycloak.audience` není zadáno, použije se `keycloak.clientId`. Uživateli přidělte požadovanou realm roli a zajistěte, aby access token obsahoval odpovídající audience. API musí mít přístup k endpointům Keycloaku pro podpisové klíče a `userinfo`.

3. Použijte klienta podporujícího Keycloak a nový formát metadat. Čtení metadat již nevrací `elementsInfoResponse`; pro uložení celých metadat se předává JSON objekt s položkou `mods` obsahující XML.
4. Ověřte kompatibilitu napojeného MetaKatu s API 1.5 a přítomnost ALTO XML pro všechny odesílané obrazy.
5. Zkontrolujte konfiguraci metadat. Nastavení `metacheck.elements.page` slouží pro vyhodnocení spolehlivosti a původu údajů stran; nastavení `metacheck.elements.article`, `chapter`, `issue`, `supplement`, `title` a `volume` se již nepoužívají.
6. Nasaďte nový WAR. Aplikace automaticky povýší databázové schéma z verze 3 na 4 a doplní sloupce `METAKAT_JOB_ID` a `PROCESSING_STEP` do tabulky `METACHECK_BATCH`.
7. Ověřte přihlášení, práci s metadaty a strukturou a zpracování testovací dávky.

## Build

```bash
mvn clean package
```

## Ověření po nasazení

Základní informace o aplikaci jsou dostupné bez přihlášení:

```bash
curl http://localhost:8080/metacheck/rest/v1/application
curl http://localhost:8080/metacheck/auth/config
```

Chráněné endpointy ověřte s platným access tokenem uživatele s požadovanou rolí:

```bash
curl -H "Authorization: Bearer <access_token>" http://localhost:8080/metacheck/isLogged
curl -H "Authorization: Bearer <access_token>" http://localhost:8080/metacheck/rest/v1/batch
```

Požadavek bez platného tokenu vrací HTTP `401`, bez požadované role HTTP `403` a při nedostupnosti poskytovatele identity HTTP `503`.

Na testovací dávce ověřte načtení a uložení MODS metadat, hromadnou změnu pole, úpravu stromu a restart přerušeného zpracování.

Swagger:

```text
http://localhost:8080/metacheck/swagger/
```
