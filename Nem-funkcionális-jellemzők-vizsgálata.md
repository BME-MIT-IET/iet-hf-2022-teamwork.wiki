## Teljesítmény
A teljesítményhez összevetettük a projektet más serializáló projektekkel. Bár ezek nem a szemantikus web formátumaiba szerializálnak, jó mércét adnak a hálózaton átvivendő adatok létrehozásának erőforrásigényeiről.

A projekt és más szerializáló projektek az alábbi erőforrás mutatókat produkálják:

### 20 minta esetén

| Projekt | CPU Sample | Memória (byte) |
|---|---|---||---|---|---|
| Pinto |  15 sample | 159119880 byte  | 722 ms
| GSON | 1 sample  |  4194304 byte | 96 ms
| Jackson (XML) | 1 sample | 28168032 byte  | 446 ms
| Java Serialization | 1 sample | 522240 | 23 ms

### 250 minta esetén

| Projekt | CPU Sample | Memória (byte) |
|---|---|---||---|---|---|
| Pinto | 2845 sample | 31926392728 byte | 17749 ms
| GSON | 25 sample | 68965320 byte | 96 ms
| Jackson (XML) | 21 sample | 198901632 byte | 32998 ms
| Java Serialization | 1 sample | 1570816 | 76 ms

### 500 minta esetén

| Projekt | CPU Sample | Memória (byte) |
|---|---|---||---|---|---|
| Pinto | did not complete
| GSON | 28 sample | 4194304 byte | 96 ms
| Jackson (XML) | out of memory
| Java Serialization | 1 sample | 2623488 | 92 ms

###File size:
*  Gson - 17749 kB
*  Jackson - 32998 kB
*  JDK - 76 kB
*  Pinto - 1236 kB

## Konklúzió
A pintó sok erőforrást használ, cserébe jól tömörít 
Stresszezhetőségét vizsgálva közepesen teljesített.

## Használhatóság
Az exploratory testing során kiderült hogy a projekt nehezen használható, önmagában nehezen működik, más szerializáló projektekhez képest macerás a használata.