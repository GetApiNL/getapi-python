# Wijzigingen

Dit project volgt [Semantic Versioning](https://semver.org/lang/nl/).

## Nog niet uitgebracht

- **API-spec bijgewerkt naar de stand van 1 januari 2027** ([openapi.json](https://getapi.nl/openapi.json), 37 paden). Nieuw ten opzichte van de vorige spec: `/v1/isde/meldcodes`, `/v1/isde/meldcodes/{meldcode}`, `/v1/property/energy-label/postcode/{zipcode}`, `/v1/ping` en de parameter `live` op `/v1/property/energy-label`.
- `tests/openapi.json` is vernieuwd; de contracttest controleert alle 37 operaties.
- Nieuw: `isde.search` en `isde.get` voor ISDE-meldcodes en subsidiebedragen van RVO.
- Nieuw: `property.energy_labels_by_postcode` voor aantallen energielabels per postcodegebied of postcode.
- Nieuw: `property.energy_label(..., live=True)` vraagt het label rechtstreeks op bij EP-Online. Het antwoord bevat nu `_meta` met `cached` en `disruption`.
- Nieuw: `ping` controleert gratis of de API bereikbaar is en je key werkt.
- `property.energy_label` wacht standaard 35 seconden in plaats van 15, omdat de API zelf tot 30 seconden op EP-Online kan wachten. Een eigen `timeout` of `http_client` blijft gelden.
- `timeout=None` betekent nu "standaardwaarden" in plaats van "geen time-out". Wil je geen time-out, geef dan een eigen `http_client` mee.

## 1.0.0

- Eerste versie: KVK, adressen (BAG), pandgegevens (WOZ, energielabel), controles (BTW, IBAN, e-mail, DNSBL), opzoeken (IP, DNS), RDW, CBS SBI, DSO, NDW en e-mailadressen uit webpagina's (`scraping.email`).
- Synchrone en asynchrone client op basis van httpx, volledig getypeerd (`mypy --strict`). `await` op `AsyncGetApi` is ook voor typecheckers correct.
- `kvk.get(..., geo=True)` en `property.woz_value(bag_id=...)`.
- Invoer wordt gecontroleerd voordat er iets wordt verstuurd (postcode, huisnummer, KVK-nummer, BAG-id, kenteken, locatie, enzovoort); verkeerde typen geven `InvalidArgumentError`.
- Een 422 bij BTW-, IBAN-, e-mail- en KVK-controles is alleen een antwoord als de body een `valid`-veld heeft; een echte invoerfout blijft een `ValidationError`.
- `base_url` moet `https` zijn (behalve voor localhost), zodat de API-key niet onversleuteld verstuurd wordt.
- `Response.headers` is hoofdletterongevoelig.
- Vereist Python 3.10 of hoger.
