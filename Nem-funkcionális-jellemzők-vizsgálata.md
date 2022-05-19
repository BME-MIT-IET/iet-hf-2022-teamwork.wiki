## Teljesítmény
A teljesítményhez összevetettük a projektet más serializáló projektekkel. Bár ezek nem a szemantikus web formátumaiba szerializálnak, jó mércét adnak a hálózaton átvivendő adatok létrehozásának erőforrásigényeiről.

A projekt és más szerializáló projektek az alábbi erőforrás mutatókat produkálják:

### 20 minta esetén

| Projekt | CPU Sample | Memória (byte) | Time (ms) |
|---|---|---|---|
| Pinto | 15 sample | 159119880 | 722  |
| GSON | 1 sample  |  4194304 | 96  |
| Jackson (XML) | 1 sample | 28168032  | 446  |
| Java Serialization | 1 sample | 522240 | 23  |

### 250 minta esetén

| Projekt | CPU Sample | Memória (byte) | Time (ms) |
|---|---|---|---|
| Pinto | 2845 sample | 31926392728 | 17749 |
| GSON | 25 sample | 68965320 | 96 |
| Jackson (XML) | 21 sample | 198901632 | 32998 |
| Java Serialization | 1 sample | 1570816 | 76  |

### 500 minta esetén

| Projekt | CPU Sample | Memória (byte) | Time (ms) |
|---|---|---|---|
| Pinto | did not complete |
| GSON | 28 sample | 4194304 | 96 |
| Jackson (XML) | out of memory |
| Java Serialization | 1 sample | 2623488 | 92 |

### File size:
*  Gson - 17749 kB
*  Jackson - 32998 kB
*  JDK - 76 kB
*  Pinto - 1236 kB

## Konklúzió
A pintó sok erőforrást használ, cserébe jól tömörít. 
Stresszelhetőségét vizsgálva közepesen teljesített.

## Használhatóság
Az exploratory testing során kiderült hogy a projekt nehezen használható, önmagában nehezen működik, más szerializáló projektekhez képest macerás a használata.

## Biztonság
A Pinto biztonsági szempontból nem jól teljesít. A
 körkörös dependenciák nem kezelése és a komplexebb inputokon történő elszállás miatt.