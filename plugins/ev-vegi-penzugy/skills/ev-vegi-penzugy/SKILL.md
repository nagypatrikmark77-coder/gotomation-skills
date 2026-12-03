---
name: ev-vegi-penzugy
description: Év végi pénzügyi áttekintés egyéni vállalkozóknak és kisvállalkozásoknak a saját kimenő számláikból (Billingo, Számlázz.hu, NAV Online Számla export, Excel vagy CSV). Használd, ha a felhasználó év végi összesítőt kér, vagy azt kérdezi, mennyi volt a bevétele, kik nem fizettek, ki a legnagyobb ügyfele, hogy áll az alanyi adómentességi kerettel, vagy pénzügyi évértékelést szeretne.
---

# Év végi pénzügyi áttekintő

Cél: a felhasználó 15 perc alatt lássa, milyen éve volt számokban, ki tartozik neki, és mire figyeljen 2027-ben. Ez nem könyvelés és nem adótanácsadás.

## 1. Adatforrás

Kérdezd meg, honnan dolgozzunk, és ajánld fel ezeket:

- **Bekötött Billingo**: ha a Billingo MCP-eszközök elérhetők, kérd le a tárgyév kimenő bizonylatait (számlák, sztornók, javítók; díjbekérő nélkül). Csak olvasó eszközt használj.
- **NAV Online Számla export**: az onlineszamla.nav.gov.hu felületén a kimenő számlák listája Excelbe (xlsx) menthető. Ez bármilyen számlázóval működik.
- **A számlázó saját exportja**: Billingo, Számlázz.hu vagy más program számlalistája Excelben vagy CSV-ben.
- Opcionálisan: banki kivonat exportja, ha a fizetéseket is párosítani kell.

Ha a felhasználó fájlt ad, előbb nézd meg az oszlopokat, és mondd meg, melyiket mire használod (dátum, partner, nettó, áfa, bruttó, pénznem, fizetési határidő, fizetve). Ha valami nem egyértelmű, kérdezz.

## 2. Tisztítás

- A teljesítés dátuma szerint számolj; ha az nincs, a kiállítás dátuma szerint, és ezt írd le.
- Sztornó és javító számla: a hozzá tartozó számlát csökkentse, ne duplázza.
- Díjbekérő, előlegbekérő, proforma: nem bevétel, hagyd ki.
- Devizás számla: ha van forintos érték a fájlban, azt használd; ha nincs, jelezd, és ne válts át becsült árfolyamon.
- Ha ugyanaz a partner többféle írásmóddal szerepel, vond össze, és mutasd meg, mit vontál össze.

## 3. Amit elkészítesz

1. **Összefoglaló 5 sorban**: éves nettó bevétel, számlák száma, átlagos számlaérték, legerősebb és leggyengébb hónap, nyitott kintlévőség.
2. **Havi bontás**: hónap, számlák száma, nettó, bruttó.
3. **Top 10 ügyfél**: nettó összeg, részarány. Ha egy ügyfél a bevétel 30 százalékánál többet ad, jelezd kockázatként.
4. **Kintlévőség**: lejárt és ki nem fizetett számlák partnerenként, a lejárat óta eltelt napokkal. Ha nincs fizetési adat a forrásban, mondd ki, hogy ezt nem lehet megállapítani belőle.
5. **Fizetési fegyelem**: partnerenként az átlagos késés, ha van fizetési dátum.
6. **Alanyi adómentesség** (csak ha a felhasználó alanyi adómentes): a 2026-os értékhatár 20 millió Ft, 2027-ben 22 millió Ft, 2028-ban 24 millió Ft. Mutasd meg, a számlák alapján mennyi van még hátra, de írd hozzá: az értékhatárba számító forgalmat a könyvelővel kell egyeztetni, a számlalista ehhez nem mindig elég.
7. **3 tanulság és 3 javaslat 2027-re**, kizárólag a számokból (például: „a novemberi számlák fele 30 napon túl fizetődött, érdemes 8 napos fizetési határidőre és emlékeztetőre váltani").

## 4. Forma

- Elöl a rövid összefoglaló, utána a táblázatok.
- Forintot magyarul írd: 1 250 000 Ft.
- Ha mappában dolgozol, mentsd el `penzugyi-attekintes-ÉÉÉÉ.md` néven, a táblázatokat pedig CSV-ben is, ha a felhasználó kéri.
- Ha kintlévőség van, ajánld fel, hogy megírod a fizetési emlékeztetőket, de ne küldj el semmit.

## Szabályok

- Számot ne találj ki. Minden összeg mellett legyen ott, miből számoltad.
- Ha a forrás hiányos (például nincs benne a december), írd ki az elejére.
- Ez tájékoztató összesítő, nem adótanács és nem könyvelés. Adózási döntést a könyvelővel kell meghozni.
- A számlázóban semmit ne hozz létre, ne módosíts és ne küldj el.
