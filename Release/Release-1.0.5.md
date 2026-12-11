# MetacheckAPI 1.0.5

## Stav

Stabilní verze: `1.0.5`

Artefakt:

```text
target/metacheck.war
```

## Co se změnilo

### Hromadná editace metadat

* Nový endpoint `POST /rest/v1/object/metadata/bulk` umožňuje uložit metadata více objektů jedním požadavkem.
* Požadavek přijímá formulářové parametry `batchId` a `updates`. Parametr `updates` obsahuje neprázdné JSON pole objektů s položkami `pid` a `metadata`; metadata používají formát `elementsInfoResponse`.
* API kontroluje formát požadavku, jedinečnost PID a existenci všech upravovaných objektů. Soubor s metadaty se zapíše až po úspěšném zpracování všech změn.
* Endpoint vrací seznam aktualizovaných metadat. Při první editaci přechází dávka ze stavu `GENERATED` do `EDITING`; editovat lze dávky ve stavech `GENERATED` a `EDITING`.

### Vyprázdnění hodnoty a reprezentativní strana

* Metadata obsahují příznak `edited`, který rozlišuje neupravenou hodnotu od ručně upravené hodnoty, včetně jejího vyprázdnění.
* Pro ruční vyprázdnění pole se posílá `edited: true` a `editedValue: null`. Prázdný řetězec v upravované hodnotě API odmítá.
* U opakovaných metadat se při úpravě zachovávají také původní hodnoty ostatních položek.
* Pole `genre` umožňuje označit stranu jako běžnou (`page`) nebo reprezentativní (`reprePage`). Povolené hodnoty jsou dostupné také v aplikačním číselníku.

### Hodnocení objektů a engine dávky

* Pole `percentage` v přehledu objektů nově rozlišuje chybějící hodnotu (`null`), generovanou hodnotu bez číselné spolehlivosti (`1.5`) a ručně upravenou hodnotu (`2.0`). Číselná spolehlivost z MetaKatu se nadále používá, pokud je dostupná.
* Výsledné hodnocení objektu vychází z nejnižší hodnoty sledovaných polí; chybějící sledované pole vede na `null`. Klient tak může odlišit stavy při barevném zobrazení objektů.
* Odpověď dávky byla rozšířena o položku `engine`, která zpřístupňuje uložený engine MetaKatu.
* Swagger/OpenAPI specifikace byla doplněna o hromadnou editaci a nové položky odpovědí.

## Kompatibilita

| Oblast | Hodnota |
| --- | --- |
| Java | 21 |
| Servlet API | Jakarta Servlet 6 |
| REST API | Jakarta REST 3.1 / Jersey 3.1 |
| Databáze | PostgreSQL, schéma Metacheck verze 3 |
| Metadata | JSON s `elementsInfoResponse` |
| Balení | WAR |

## Upgrade z 1.0.4

1. Zálohujte WAR, konfiguraci a dávkové složky podle [Upgrade Guide](https://github.com/LIBCAS/MetaCheckAPI/wiki/Upgrade-Guide) a nasaďte nový `metacheck.war`. Verze 1.0.5 ponechává databázové schéma na verzi 3.
2. Ověřte, že klient zpracuje příznak `edited`, hodnotu `null` v `editedValue` a nový význam `percentage`. Hodnoty `1.5` a `2.0` jsou stavové značky a nemají se zobrazovat jako běžná procenta spolehlivosti.
3. Pokud používáte vlastní seznam `metacheck.elements.page` a chcete zahrnout `genre` do hodnocení strany, doplňte jej do konfigurace. Výchozí seznam byl rozšířen na `pageIndex, pageNumber, pageType, side, genre`.
4. Na testovací dávce ověřte hromadnou editaci, vyprázdnění hodnoty a označení reprezentativní strany.

## Build

```bash
mvn clean package
```

## Ověření po nasazení

```bash
curl http://localhost:8080/metacheck/rest/v1/application
```

Příklad obsahu parametru `updates` pro hromadnou editaci (PID nahraďte identifikátory objektů testovací dávky):

```json
[
  {
    "pid": "<pid-1>",
    "metadata": {
      "elementsInfoResponse": [
        { "field": "title", "edited": true, "editedValue": "Nový název" }
      ]
    }
  },
  {
    "pid": "<pid-2>",
    "metadata": {
      "elementsInfoResponse": [
        { "field": "title", "edited": true, "editedValue": null }
      ]
    }
  }
]
```

Odešlete jej jako formulářový parametr společně s `batchId` na `/rest/v1/object/metadata/bulk`. Po opětovném načtení ověřte nový název prvního objektu a vyprázdněný název druhého objektu.

Swagger:

```text
http://localhost:8080/metacheck/swagger/
```
