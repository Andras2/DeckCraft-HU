# DeckCraft HU – nem hivatalos magyar kiadás

Az eredeti [DeckCraft](https://github.com/storytold/deckcraft) magyar nyelvű változata. Magyar kezelőfelület, magyar dokumentumnyelv, centiméteres beállítás, Times New Roman alapértelmezés. A Times New Roman betűkészletet a rendszer biztosítja. A gépelés közbeni helyesírás-ellenőrzés alapból ki van kapcsolva a teljesítmény miatt.

## Telepítés

A Releases oldalon a `hu-v*` címkékhez tartozó MSI/ZIP (Windows x64) és DEB/TAR.GZ (Linux amd64, glibc >= 2.35) csomagok találhatók, ha az adott build sikerült. Windows alatt az MSI aláíratlan. Lubuntu alatt: `sudo apt install ./<letöltött-fájl>.deb`. A magyar szótárhoz `sudo apt install hunspell-hu`, a Times New Romanhoz megfelelően licencelt betűkészlet szükséges.

Az eredeti alkalmazás telepítési azonosítóit jelenleg megőrizzük; ne telepítse párhuzamosan a hivatalos DeckCrafttal. Az ArtCraft Launcher frissítéseitől külön kezelendő. A HU build saját programon belüli eredeti önfrissítője tiltott. A magyar kiadás verziója a Git-címke, a beépített upstream verzió egyelőre 0.20.0.

## Kiadás

A `hu-v*` Git-címke feltöltése indítja a Windows és Linux fordítást, majd az ellenőrzőösszeg és commitazonosító ellenőrzése után a Releases publikálását. A kézi workflow-indításnál is címkét kell választani. Rust-regressziós tesztek nem futnak, de az eredeti csomagolási ellenőrzések megmaradtak. A 0.x kiadások előzetes kiadások. Az eredeti munkafolyamatokat és Dependabot konfigurációt a `.github/upstream-workflows` könyvtár őrzi inaktívan.

## Forrás és licenc

Eredeti DeckCraft: ArtCraft Team és közreműködők, MIT vagy Apache-2.0. Magyar katalógus: storytold/craft-i18n, PR #737 (RolcsialStudio) és közös magyar katalógus; további AI-segített módosítások. Az eredeti licencek, szerzői információk és a NOTICE megmaradnak. A betűkészletek külön licenc alatt állnak. Lásd `crates/ui-egui/i18n-hu/` és `NOTICE`.
