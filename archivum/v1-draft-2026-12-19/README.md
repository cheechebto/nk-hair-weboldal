# v1 – első draft (2026. 12. 19.)

Az oldal állapota az ügyfélnek szánt első draft bemutatása előtt, mielőtt az átalakítás elkezdődött. Ez a mappa önállóan megnyitható másolat: a belső linkek és a képek (`kepek/`) ide mutatnak.

## Mi van benne
| Oldal | Fájl | Megjegyzés |
|---|---|---|
| Menüoldal | `index.html` | az oldalak listája |
| Kezdőlap | `kezdolap/index.html` | bársony háttér (sötét mód), 6 koncentrikus kör, fotósáv, Head Spa és Fodrászat kártyák |
| Fodrászat | `fodraszat/index.html` | hajszál-fátyol és háttérvideó (`hatter-loop.mp4`) a Munkáink mögött, árlista (kategóriák zárva) |
| Head Spa | `headspa/index.html` | 3D Oway üveg, saját Head Spa árlista |
| Szalon | `szalon/index.html` | a nyitvatartás helyén „ÜGYFÉL TÖLTI KI” |
| Ajándékutalvány | `ajandekutalvany/index.html` | a vásárlás a régi WordPress-oldalra mutat |
| Időpontfoglalás | `idopontfoglalas/index.html` | kezelésválasztó, tovább a Salonicba |

Minden fejlécben az eredeti NK-logó van (`kepek/logo/`).

## Ismert nyitott pontok ebben a változatban
- Vendégtájékoztató és Head Spa házirend: a szöveg még nincs beillesztve.
- Szalon: nyitvatartás az ügyfélre vár.
- A Fodrászat kategóriái a Salonic főoldalára mutatnak (kategóriánkénti specId nincs).
- A háttérvideó 480p-s teszt.
- Egyes oldalak `noindex` jelölést kapnak (élesítés előtt át kell állítani).

## Visszaállítás
Git-ág: `mentes/v1-draft-2026-12-19` (rögzített, nem fejlesztjük tovább). Egy fájl visszahozása: `git checkout mentes/v1-draft-2026-12-19 -- kezdolap/index.html`. Teljes állapot megtekintése: `git checkout mentes/v1-draft-2026-12-19`. GitHubon: Code → ág-választó → `mentes/v1-draft-2026-12-19`.
