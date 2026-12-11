# Umístění konfigurace

Stránka popisuje konfiguraci aktuální větve aplikace navazující na verzi `1.0.6`. Rozdíl oproti vydané verzi je uveden u nastavení `proarc.connected`.

Aplikace načítá konfiguraci z adresáře Metacheck. Adresář lze nastavit dvěma způsoby:

| Způsob | Příklad |
| --- | --- |
| Proměnná prostředí | `METACHECK_HOME=/opt/metacheck` |
| JVM parametr | `-Dmetacheck.home=/opt/metacheck` |

Výchozí název konfiguračního souboru je:

```text
metacheck.cfg
```

Pokud není konfigurační adresář nastaven explicitně, aplikace použije výchozí adresář `.metacheck` v domovském adresáři uživatele.

Pokud jsou nastaveny oba způsoby, přednost má JVM parametr `metacheck.home`. Účet, pod kterým běží aplikace, musí mít ke konfiguračnímu adresáři právo čtení i zápisu.

# Načítání konfigurace

Aplikace nejprve načte výchozí hodnoty ze šablony uvnitř WAR a následně je přepíše hodnotami ze souboru `metacheck.cfg`. Soubor se čte v kódování UTF-8. Stačí do něj uvést vlastnosti, které chcete změnit; prázdná hodnota však přepíše výchozí hodnotu a neznamená její použití.

Při startu aplikace vytváří nebo obnovuje soubor `metacheck.cfg.template` v konfiguračním adresáři. Vlastní nastavení zapisujte do `metacheck.cfg`, protože kopie šablony může být při dalším startu přepsána.

Hodnoty mohou odkazovat na jiné vlastnosti pomocí `${nazev.vlastnosti}` nebo na JVM vlastnost pomocí `${sys:nazev}`:

```properties
metacheck.client.configPath=${metacheck.home}/metacheckClient.json
metakat.apiKey=${sys:metakat.apiKey}
```

Druhý příklad vyžaduje nastavení JVM vlastnosti `-Dmetakat.apiKey=...`. Obecné proměnné prostředí se v těchto odkazech automaticky nedosazují.

# Uživatelská data

Do adresáře `METACHECK_HOME` je potřeba nalinkovat adresáře uživatelů, ve kterých jsou uložená uživatelská data.

Pokud je MetacheckAPI napojené na ProArc, nalinkujte do `METACHECK_HOME` celý adresář `users` z ProArc. Pokud MetacheckAPI na ProArc napojené není, nalinkujte jednotlivé složky, ve kterých budou uživatelská data uložena.

# Databázové schéma

Databázové schéma MetacheckAPI se při prvním spuštění inicializuje automaticky. Při nasazení novější verze aplikace se případný upgrade schématu na vyšší verzi provede také automaticky.

Od verze `1.0.6` používá aplikace schéma verze 4. Databázový účet musí mít oprávnění k vytvoření a úpravě aplikačních tabulek a sekvencí. Připojení se nastavuje v servlet kontejneru přes JNDI datasource `java:comp/env/jdbc/proarc`, viz [Instalace](Instalace); nepřidává se do `metacheck.cfg`.

# Základní konfigurace

```properties
metacheck.application.name=Metacheck
metacheck.application.status=running
```

| Vlastnost | Popis |
| --- | --- |
| `metacheck.application.name` | Název aplikace vracený v informačním endpointu. |
| `metacheck.application.status` | Stav aplikace, typicky `running`. |

# ProArc

```properties
proarc.connected=false
proarc.importFolder=proarc_import
```

| Vlastnost | Popis |
| --- | --- |
| `proarc.connected` | Výchozí hodnota je `false`. Při `true` se obrazová data hledají ve složce definované vlastností `proarc.importFolder`; při `false` přímo ve složce dávky. V aktuální větvi také ovlivňuje anonymní přístup popsaný níže. |
| `proarc.importFolder` | Relativní nebo absolutní cesta ke složce s importovanou dávkou. |

Pokud je `proarc.importFolder` relativní, vyhodnocuje se vzhledem ke složce konkrétní dávky.

V aktuální větvi `proarc.connected=true` navíc zpřístupňuje bez tokenu operace `GET`/`HEAD /rest/v1/batch/engines`. Při `false` vyžadují přihlášení přes Keycloak. Ostatní chráněné operace nad dávkami a metadaty nadále vyžadují token a realm roli.

# Keycloak

Od verze `1.0.6` aplikace ověřuje přístup k chráněným endpointům přes Keycloak. Klient provádí přihlášení, obnovu tokenu a sdílené SSO odhlášení přímo vůči Keycloaku pomocí Authorization Code + PKCE. API přijímá access token v hlavičce `Authorization: Bearer <access_token>`.

Příklad nastavení pro vlastní prostředí:

```properties
keycloak.issuer=https://sso.example.org/realms/proarc
keycloak.clientId=proarcClient
keycloak.trustedIssuers=https://sso.example.org/realms/proarc
keycloak.audience=proarcClient
keycloak.httpTimeoutMillis=5000
keycloak.requiredRole=proarc
```

| Vlastnost | Popis |
| --- | --- |
| `keycloak.issuer` | URL hlavního realmu používaná klientem pro přihlášení. Musí být také v `keycloak.trustedIssuers`. |
| `keycloak.clientId` | ID veřejného klienta. API kontroluje shodu s položkou `azp` access tokenu. |
| `keycloak.trustedIssuers` | Čárkami oddělený seznam přesných URL důvěryhodných vydavatelů tokenů. |
| `keycloak.audience` | Očekávaná hodnota v `aud` tokenu. Pokud vlastnost není uvedena, použije se `keycloak.clientId`. |
| `keycloak.httpTimeoutMillis` | Timeout připojení a čtení při volání Keycloaku v milisekundách. Výchozí hodnota `5000`, povolený rozsah `1–60000`. |
| `keycloak.requiredRole` | Povinná realm role v `realm_access.roles`; šablona používá `proarc`. |

URL vydavatele uvádějte bez koncového lomítka, query parametrů a fragmentu. Vyžaduje se HTTPS; pro `localhost` a `127.0.0.1` je povoleno i HTTP. Hodnoty ze šablony ve WAR nahraďte nastavením svého prostředí.

Access token musí mít podpis RS256, platnou dobu platnosti, typ `Bearer`, scope `openid` a odpovídající issuer, klienta a audience. Token se scope `offline_access` API odmítá. Uživateli přidělte požadovanou realm roli a nakonfigurujte audience v tokenu.

API musí dosáhnout na endpointy `<issuer>/protocol/openid-connect/certs` a `<issuer>/protocol/openid-connect/userinfo`. Aktivní relace se přes `userinfo` ověřuje při každém chráněném požadavku, takže sdílené odhlášení se projeví při následujícím volání API.

## Více důvěryhodných realmů

Pokud další realm používá jiné ID klienta nebo audience, přidejte pojmenovaný profil. Jeho issuer musí být současně v `keycloak.trustedIssuers`:

```properties
keycloak.trustedIssuers=https://sso.example.org/realms/proarc,https://sso.example.org/realms/library
keycloak.issuerProfiles=library
keycloak.issuerProfiles.library.issuer=https://sso.example.org/realms/library
keycloak.issuerProfiles.library.clientId=library-client
keycloak.issuerProfiles.library.audience=library-client
```

Názvy profilů oddělujte čárkami; mohou obsahovat písmena `A–Z`, `a–z`, číslice, podtržítko a pomlčku. Každý profil musí odkazovat na jiný důvěryhodný issuer. Bez profilu se použije hlavní klient a audience. Pokud profil mění pouze `clientId`, jeho výchozí audience odpovídá tomuto klientovi. Požadovaná realm role je společná pro všechny realmy.

## Ověření přihlášení

| Endpoint | Přístup |
| --- | --- |
| `GET /auth/config` | Veřejná konfigurace přihlášení: `mode`, `issuer` a `clientId`. |
| `GET`/`HEAD /rest/v1/application` | Veřejné základní informace o aplikaci. |
| `GET /isLogged` | Vyžaduje platný token a požadovanou realm roli. |
| `/rest/v1/application/clientConfig` a další chráněné REST endpointy | Vyžadují platný token a požadovanou realm roli; výjimky pro ProArc jsou popsány výše. |

```bash
curl http://localhost:8080/metacheck/auth/config
curl -H "Authorization: Bearer <access_token>" http://localhost:8080/metacheck/isLogged
```

Chybějící nebo neplatný token vrací HTTP `401` (`invalid_token`), chybějící role HTTP `403` (`missing_realm_role`). Při chybě komunikace s Keycloakem může API vrátit HTTP `503` (`identity_provider_unavailable`).

# Metakat

```properties
metakat.baseUrl=https://metakat.smart.lib.cas.cz
metakat.apiKey=
metakat.pollIntervalMs=10000
metakat.pollTimeoutMs=3600000
```

| Vlastnost | Popis |
| --- | --- |
| `metakat.baseUrl` | Základní URL služby Metakat. |
| `metakat.apiKey` | API klíč pro přístup ke službě Metakat. |
| `metakat.pollIntervalMs` | Interval dotazování na stav zpracování v milisekundách. |
| `metakat.pollTimeoutMs` | Maximální doba čekání na výsledek zpracování v milisekundách. |

Integrace byla upravena pro MetaKat API 1.5. Hodnota `metakat.apiKey` musí být neprázdná. Engine se volí pro konkrétní dávku parametrem `engine` při `POST /rest/v1/batch`; dostupné enginy vrací `/rest/v1/batch/engines`.

# Přípony souborů

```properties
file.imageExtension=.full.jpg
file.previewExtension=.preview.jpg
file.thumbnailExtension=.thumb.jpg
file.altoExtension=.xml
file.ocrExtension=.txt
```

Tyto hodnoty určují, jak aplikace překládá zdrojový obraz na ALTO XML, náhled a miniaturu.

| Typ | Výchozí přípona |
| --- | --- |
| Originální obraz | `.full.jpg` |
| Náhled | `.preview.jpg` |
| Miniatura | `.thumb.jpg` |
| ALTO XML | `.xml` |
| OCR text | `.txt` |

Od verze `1.0.6` musí mít každý odesílaný obraz odpovídající ALTO XML ve složce dávky. Například k `page_001.full.jpg` patří `page_001.xml`. Při napojení na ProArc se obrazy načítají z `proarc.importFolder`, ALTO ze složky dávky.

Výsledky zpracování se průběžně ukládají do pracovní podsložky `.metacheck-{batchId}` ve složce dávky. Aplikace proto potřebuje do dávkové složky zapisovat.

# Metadata a hodnocení stran

```properties
metacheck.elements.page=pageIndex, pageNumber, pageType, side
```

Od verze `1.0.6` se metadata čtou a ukládají jako MODS XML validované podle schématu MODS 3.8. Vlastnost `metacheck.elements.page` určuje pole pro vyhodnocení spolehlivosti a původu údajů objektů typu `page`. Neurčuje seznam editovatelných polí formuláře.

Podporovaná pole jsou `uuid`, `pageIndex`, `pageNumber`, `pageType`, `side` a `genre`. Seznam oddělujte čárkami. Šablona používá čtyři pole v příkladu výše; chcete-li do hodnocení zahrnout i `genre`, přidejte jej explicitně.

Pokud některá sledovaná hodnota chybí, výsledné hodnocení je `null`. Dostupná číselná spolehlivost se vyhodnocuje z původu hodnot v MODS; API poskytuje i počty podle původu v `provenanceCounts`.

Dřívější vlastnosti `metacheck.elements.article`, `metacheck.elements.chapter`, `metacheck.elements.issue`, `metacheck.elements.supplement`, `metacheck.elements.title` a `metacheck.elements.volume` se již nepoužívají a lze je z konfigurace odstranit.

# Klientská konfigurace

```properties
metacheck.client.configPath=./metacheckClient.json
```

Soubor je vystaven endpointem:

```text
GET /rest/v1/application/clientConfig
```

Relativní cesta se vyhodnocuje vůči konfiguračnímu adresáři Metacheck.

Soubor musí existovat a být čitelný pro aplikaci. Endpoint vyžaduje přihlášení přes Keycloak.

# Příklad minimální konfigurace

```properties
metacheck.application.name=Metacheck
metacheck.application.status=running

proarc.connected=false
proarc.importFolder=proarc_import

metakat.baseUrl=https://metakat.example.org
metakat.apiKey=CHANGE_ME
metakat.pollIntervalMs=10000
metakat.pollTimeoutMs=3600000

keycloak.issuer=https://sso.example.org/realms/proarc
keycloak.clientId=proarcClient
keycloak.trustedIssuers=https://sso.example.org/realms/proarc
keycloak.requiredRole=proarc

file.imageExtension=.full.jpg
file.previewExtension=.preview.jpg
file.thumbnailExtension=.thumb.jpg
file.altoExtension=.xml
file.ocrExtension=.txt

metacheck.client.configPath=./metacheckClient.json
```

# Příklad provozní konfigurace

```properties
# Aplikace
metacheck.application.name=Metacheck
metacheck.application.status=running

# Integrace ProArc
proarc.connected=true
proarc.importFolder=proarc_import

# Prihlaseni pres Keycloak
keycloak.issuer=https://sso.example.org/realms/proarc
keycloak.clientId=proarcClient
keycloak.trustedIssuers=https://sso.example.org/realms/proarc
keycloak.audience=proarcClient
keycloak.httpTimeoutMillis=5000
keycloak.requiredRole=proarc

# Integrace Metakat
metakat.baseUrl=https://metakat.example.org
metakat.apiKey=CHANGE_ME
metakat.pollIntervalMs=10000
metakat.pollTimeoutMs=3600000

# Soubory v dávce
file.imageExtension=.full.jpg
file.previewExtension=.preview.jpg
file.thumbnailExtension=.thumb.jpg
file.altoExtension=.xml
file.ocrExtension=.txt

# Pole pro hodnoceni stran
metacheck.elements.page=pageIndex, pageNumber, pageType, side

# Konfigurace klientské aplikace
metacheck.client.configPath=./metacheckClient.json
```

Provozní příklad zapíná integraci ProArcu včetně výše popsaného anonymního přístupu v aktuální větvi. URL služeb, API klíč, klienta a roli upravte podle svého prostředí.

Konfigurační soubor ukládejte mimo WAR balíček, typicky do `/opt/metacheck/metacheck.cfg`. Před změnou si uložte jeho kopii. Aplikace sleduje čas změny `metacheck.cfg` a při dalším požadavku na konfiguraci soubor znovu načte. Pro jednotné použití nového nastavení ve všech komponentách a běžících procesech po provozní změně restartujte aplikaci. Změna `METACHECK_HOME` nebo `-Dmetacheck.home` vyžaduje restart JVM.
