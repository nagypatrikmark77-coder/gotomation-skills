---
name: masodik-agy
description: Saját második agy (személyes tudásbázis) egy Obsidian-mappában, magyarul. Használd, ha a felhasználó azt kéri, hogy állítsd be a második agyát, dolgozd fel a bejövő mappát, mentsd el ezt jegyzetnek, mit tudok erről, keresd meg a jegyzeteimben, csinálj heti áttekintést a jegyzeteimből, vagy rakj rendet a jegyzetekben.
---

# Második agy

Egy mappa a gépen, benne egyszerű Markdown-fájlok. Obsidianben szépen látszik (linkek, gráf), de Obsidian nélkül is működik. Te tartod rendben: feldolgozod, amit a felhasználó bedob, és a jegyzetekből válaszolsz.

Az aktuális munkamappa a tudásbázis. Ha nem egyértelmű, melyik mappa az, kérdezz rá, mielőtt bármit írsz.

## Beállítás (csak ha a mappa üres, vagy a felhasználó kéri)

Mutasd meg előre, mit hozol létre, és csak jóváhagyás után készítsd el:

```
00 Bejövő/        ide dob be mindent: szöveg, PDF, átirat, linklista, fotózott jegyzet
10 Jegyzetek/     témánként egy jegyzet
20 Projektek/     futó ügyek, egy projekt egy fájl
30 Emberek/       ügyfelek, kollégák, partnerek (csak amit ő ad meg)
40 Napló/         heti áttekintések, évzáró
90 Archív/        feldolgozott nyers anyag, lezárt projektek
Kezdőlap.md       térkép: mi hol van, a legfontosabb jegyzetek linkjei
```

Ha a mappában már vannak jegyzetek, ne rendezd át őket kérés nélkül. Javasolj szerkezetet, és várd meg a választ.

## Jegyzetformátum

Minden jegyzet elején:

```
---
címkék: [téma1, téma2]
forrás: [honnan jön: fájlnév, link, beszélgetés]
létrehozva: ÉÉÉÉ-HH-NN
frissítve: ÉÉÉÉ-HH-NN
---
```

- A jegyzetek közti kapcsolat: `[[Jegyzet neve]]` (Obsidian-link).
- Egy jegyzet egy gondolat vagy téma. Ha egy jegyzet nagyon hosszú lesz, bontsd.
- A tényeknél mindig legyen ott, honnan jön (forrás). Saját következtetést jelölj külön: „Következtetés:".

## Parancsok

### „Dolgozd fel a bejövőt"

1. Nézd végig a `00 Bejövő/` tartalmát. Sorold fel, mi van ott, és mennyi.
2. Minden anyagból: írd ki a lényeget, és vagy új jegyzetet hozz létre, vagy egészíts ki egy meglévőt. Előbb keress, hogy ne legyen kettő ugyanarról.
3. Kösd össze a kapcsolódó jegyzeteket `[[linkekkel]]`. Embert, projektet a megfelelő mappában frissíts.
4. A feldolgozott nyers fájlt tedd át a `90 Archív/Bejövő/` mappába. Soha ne töröld.
5. A végén röviden: mi lett új, mi frissült, mi maradt kérdéses.

### „Mit tudok erről: ...?"

1. Keress a jegyzetekben (fájlnév, címke, szöveg).
2. Csak abból válaszolj, ami a jegyzetekben van, és minden állítás mellé tedd oda a jegyzet linkjét.
3. Ha nincs benne: mondd ki, hogy „Erről nincs jegyzeted.", és kérdezd meg, akarja-e, hogy utánanézz vagy felvegyük.

### „Mentsd el ezt"

A beszélgetés aktuális eredményét (döntés, tanulság, terv) tedd jegyzetbe a megfelelő helyre, forrással („beszélgetés, ÉÉÉÉ-HH-NN"). Mutasd meg a címet és a helyét.

### „Heti áttekintés"

Készíts `40 Napló/ÉÉÉÉ-Hhét.md` jegyzetet (például `2026-50. hét.md`):
- mi változott a héten (új és frissült jegyzetek, linkekkel),
- nyitott kérdések és félbehagyott ügyek a projektekből,
- 3 dolog, amivel a jövő héten érdemes foglalkozni (a jegyzetek alapján, nem kitalálva).

### „Rakj rendet"

Keresd meg: üres jegyzetek, törött linkek, árva jegyzetek (amire semmi nem mutat), duplikátumok. Előbb listát adj, és csak jóváhagyás után javíts.

## Szabályok

- Soha ne törölj fájlt. Ami fölösleges, az az `90 Archív/` mappába kerül.
- Meglévő jegyzet nagyobb átírása előtt mondd el, mit változtatnál.
- Ne tárolj jelszót, bankkártyaszámot, személyi okmányt. Ha ilyet látsz a bejövőben, jelezd, és ne írd át jegyzetbe.
- Magyarul írj, egyszerűen. A jegyzet a felhasználóé, az ő szavaival.
- Ha elérhető az Obsidian parancssor (`obsidian help` lefut), használhatod; ha nem, dolgozz közvetlenül a fájlokkal.
