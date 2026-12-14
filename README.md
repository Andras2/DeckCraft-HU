# DeckCraft HU – magyar kiadás

**Nyílt forráskódú bemutatókészítő, magyar kezelőfelülettel és magyar dokumentumbeállításokkal.**

[Letöltések és kiadások](https://github.com/Andras2/DeckCraft-HU/releases) · [Fordítási állapot](https://github.com/Andras2/DeckCraft-HU/actions) · [Hibajelentés](https://github.com/Andras2/DeckCraft-HU/issues) · [Eredeti projekt](https://github.com/storytold/deckcraft)

> A DeckCraft HU az eredeti [DeckCraft](https://github.com/storytold/deckcraft) nem hivatalos, önállóan karbantartott magyar kiadása. Nem az ArtCraft csapat hivatalos terjesztése. A magyar változat az eredeti nyílt forráskódra, annak funkcióira és licenceire épül. Elsősorban magyar nyelvű oktatási és intézményi Windows–Lubuntu környezethez készült.

**A kiadás alapja:** DeckCraft 0.20.0. A magyar változat kiadásait a `hu-v*` Git-címkék azonosítják. Az alkalmazásban látható eredeti verziószám ettől eltérhet. A ténylegesen letölthető csomagok és aktuális magyar verziók a Releases oldalon találhatók.

## Tartalom

- [A program bemutatása](#a-program-bemutatása)
- [A magyar kiadás újdonságai](#a-magyar-kiadás-újdonságai)
- [Funkciók és fájlformátumok](#funkciók-és-fájlformátumok)
- [Letöltés és telepítés](#letöltés-és-telepítés)
- [Frissítés és intézményi telepítés](#frissítés-és-intézményi-telepítés)
- [Fejlesztőknek és karbantartóknak](#fejlesztőknek-és-karbantartóknak)
- [Fejlesztési állapot és korlátok](#fejlesztési-állapot-és-korlátok)
- [A magyar irodai csomag](#a-magyar-irodai-csomag)
- [Licenc és közreműködők](#licenc-és-közreműködők)

## A program bemutatása

A DeckCraft az ArtCraft csapat Rust nyelven fejlesztett bemutatókészítője. A menüszalag, a dianézetek, a diaminták és az alakzatok formázása a megszokott prezentációs munkafolyamatokat támogatják. A natív fájlformátum a PPTX. A magyar kiadás iskolai előadások, tananyagok és irodai bemutatók készítéséhez készült.

Az eredeti alkalmazás natív Rust kódbázisra és egui felületre épül, az alapvető dokumentumkezelés helyben történik. Az eredeti projekt más operációs rendszereket és webes futtatást is támogat; a magyar kiadás itt jelenleg csak Windows x64 és Linux amd64 csomagokat biztosít.

![Bemutató szerkesztése az eredeti DeckCraft felületén](docs/images/editor.png)

*Bemutató szerkesztése az eredeti DeckCraft felületén.*

![Alakzat formázása](docs/images/shape-format.png)

*Alakzat formázása.*

További eredeti képernyőképek: [Diarendező és átmenetek](docs/images/slide-sorter.png) · [Színátmenetes kitöltés formázása](docs/images/format-pane.png).

*A fenti képek az eredeti forráskód dokumentációjából származnak. Nem a magyar felület tesztképei.*

## A magyar kiadás újdonságai

- A központi magyar nyelvi katalógus megtartása, a hiányzó fordítások és a kódban maradt feliratok kiegészítése.
- Magyar dokumentumnyelv (`hu-HU`), magyar dátummezők, centiméteres méretezés.
- Times New Roman alapértelmezett témabetűtípus az új bemutatókhoz, 12 pontos alapértelmezett méret az új szövegdobozokhoz. A címsorok és a diaminták saját méretezését ez nem írja felül.
- Magyar helyesírás-ellenőrzés megfelelő Hunspell-szótárral; gépelés közben alapértelmezetten kikapcsolva a teljesítmény és a válaszkészség érdekében. Kézi ellenőrzés használható.
- Magyar mentési és bezárási kérdések, új bemutatók magyar neve, valamint a helyesírás-ellenőrzéssel összefüggő javítások.

Az új dokumentumok alapértékei nem módosítják automatikusan a már meglévő PPTX-fájlok saját témáját, betűtípusait és beállításait.

## Funkciók és fájlformátumok

Az alábbiak az eredeti alkalmazás dokumentált képességei. A magyarítás nem jelent új motorimplementációt és nem garantálja valamennyi funkció teljes kompatibilitását.

| Terület | Funkciók |
|---|---|
| Diák | Diaminták, 11 elrendezés, helyőrzők, 8 eredeti téma, szakaszok, jegyzetek, megjegyzések, egyéni diaméret |
| Rajzolás | Több mint 150 alakzat, összekötők, szabadkézi rajz, görbék, alakzatok egyesítése és kivonása |
| Formázás | Színátmenetek, kép- és mintakitöltések, körvonal, árnyék, ragyogás, lágy szélek, tükröződés |
| Szöveg | Betű- és bekezdésformázás, felsorolások, számozás, hasábok, automatikus méretezés, függőleges szöveg, mezők, hivatkozások |
| Tartalom | Képek vágása és korrekciója, táblázatok, diagramok, alapszintű SmartArt, hang és videó |
| Bemutatás | Diaátmenetek (Morph is), megjelenési, kiemelési, eltűnési és mozgásvonal-animációk, előadói nézet, időzítéspróba, toll |
| Mentés | Automatikus helyreállítás; fájlok megnyitása, mentése, exportálása |

### Fájlformátumok

- **PPTX:** megnyitás és mentés.
- **PPT, POT, PPS (PowerPoint 97–2003):** megnyitás importálással; az eredeti régi formátumba nem ment vissza.
- **PDF:** diák, jegyzetoldalak és emlékeztetők exportálása, kijelölhető szöveggel.
- **PNG, JPEG, animált GIF:** képes exportálás; vázlatok exportálása is elérhető.

A hang- és videókezelés az eredeti alkalmazás támogatott formátumaira épül (többek között MP3, AAC, WAV, FLAC, H.264, HEVC, VP9, AV1). A médiafájlok és összetett animációk valós lejátszását a célgépen ellenőrizzük.

## Letöltés és telepítés

A magyar telepítőket kizárólag a [DeckCraft HU Releases](https://github.com/Andras2/DeckCraft-HU/releases) oldalról töltsük le. Privát tároló esetén GitHub-bejelentkezés és hozzáférési jogosultság szükséges. A `0.x` kiadások előzetes kiadások lehetnek; nem feltétlenül jelennek meg a GitHub „Latest” jelölésével. Mindig ellenőrizzük a megfelelő `hu-v*` címkét és a letölthető fájlokat.

| Rendszer | Formátum | Használat |
|---|---|---|
| Windows x64 | `.msi` | Rendszerre telepíthető csomag |
| Windows x64 | `.zip` | Kicsomagolható, hordozható változat |
| Linux amd64 (x86_64) | `.deb` | Natív Debian/Ubuntu/Lubuntu telepítés |
| Linux amd64 (x86_64) | `.tar.gz` | Kicsomagolható Linux-változat |

A csomagok csak a sikeres fordítás után jelennek meg. A fájlnév tartalmazhat HU címkét, eredeti verziót vagy forráscommit-azonosítót is. A Windows MSI nincs digitálisan aláírva; a Windows biztonsági figyelmeztetést jeleníthet meg. A telepítés előtt ellenőrizzük a forrást és az ellenőrzőösszeget.

### Windows

Töltsük le az MSI-t, majd indítsuk a Windows telepítőt. Korlátozott intézményi fiók helyett rendszergazda végezze a telepítést. A ZIP-változatnál csomagoljuk ki az összes fájlt egy külön könyvtárba, és onnan indítsuk az alkalmazást.

### Lubuntu, Ubuntu, Debian

Töltsük le a DEB-fájlt, majd a letöltés helyén rendszergazdai jogosultsággal telepítsük:

```bash
sudo apt install ./LETOLTOTT_CSOMAG.deb
```

A `LETOLTOTT_CSOMAG.deb` helyére a tényleges fájlnév kerül. A csomag a normál rendszeralkalmazások közé kerül, így a tanári profilból is elindítható. A tanári fióknak nem kell terminál- vagy telepítési jogosultság. A csomagok a kiadási workflow Ubuntu 22.04-es környezetében készülnek; a pontos disztribúció- és függőségi kompatibilitást a célgépen ellenőrizni kell.

### Magyar helyesírás és betűkészletek Lubuntun

```bash
sudo apt install hunspell-hu
```

A DeckCraft saját szótárkezelést használ; szükség esetén a magyar `hu_HU.aff` és `hu_HU.dic` szótárfájlokat a program által használt szótármappába kell helyezni. A telepített csomag önmagában nem igazolja, hogy a program megtalálta a szótárat. Windowson a felhasználói szótármappa `%APPDATA%\DeckCraft\Dictionaries`.

A Times New Roman betűkészletet a rendszernek jogszerűen kell biztosítania; a magyar kiadás nem terjeszt Microsoft-betűkészleteket.

### Ellenőrzőösszegek

A kiadáshoz tartozó platformonkénti `SHA256SUMS-*.txt` fájlok segítségével ellenőrizhetők a csomagok. Az összes hivatkozott fájlt ugyanabba a mappába töltsük le; Linuxon például:

```bash
sha256sum -c SHA256SUMS-linux.txt
```

Windowson a fájl SHA-256 értéke a PowerShell `Get-FileHash -Algorithm SHA256` parancsával ellenőrizhető. Az összeget az adott kiadás ellenőrzőlistájában szereplő értékkel hasonlítsuk össze. Az ellenőrzőösszeg nem helyettesíti a megbízható letöltési forrást vagy a digitális aláírást.

## Frissítés és intézményi telepítés

- A HU build az eredeti alkalmazás önfrissítőjét nem használja. Új verzióhoz erről a tárolóról töltsük le a megfelelő csomagot.
- A natív DEB és MSI az eredeti alkalmazás telepítési azonosítóit használja. Nem párhuzamos telepítésre készült; az eredeti csomag vagy az ArtCraft Launcher frissítése felülírhatja, illetve másik példányt indíthat.
- Az ArtCraft Launcher által korábban telepített Flatpak-változatok felhasználónként is települhetnek. Minden érintett profilban ellenőrizzük és távolítsuk el a régi változatot, különben a menüből akár az angol eredeti indulhat el.
- A telepítést és frissítést az IT-rendszergazda végezze. A felhasználók dokumentumait és beállításait meg kell őrizni; eltávolítás előtt a helyreállítási adatokról is készítsünk mentést.
- A már elmentett felhasználói nyelvi beállítás felülírhatja az alapértelmezést. Ha a program nem magyarul indul, ellenőrizzük a nyelvválasztót és a tényleges indított példányt.

Linuxos ellenőrzési példák rendszergazdáknak:

```bash
dpkg -l | grep -i deckcraft
flatpak list --system --app
sudo -H -u Tanar flatpak list --user --app
```

A `Tanar` a példában szereplő fióknév; a tényleges felhasználónév kis- és nagybetűre érzékeny. A Flatpak parancsok csak akkor alkalmazhatók, ha a Flatpak telepítve van. A natív csomag ellenőrzése és az esetleges régi Flatpak eltávolítása külön művelet.

## Fejlesztőknek és karbantartóknak

A kiadás rögzített `craft-i18n` és `craft-fonts` revíziókat használ. A pontos azonosítók a tároló revíziófájljaiban és a kiadási munkafolyamatban találhatók. A `DECKCRAFT_HU_DISTRIBUTION=1` fordítási változó jelöli a magyar kiadást.

Az eredeti projekt parancssori megjelenítője például az összes beépített mintadiát kirajzolhatja:

```bash
cargo run --release -p deckcraft-cli -- render --sample --all --scale 1 out/
```

Linuxos forrásfordításhoz az ALSA fejlesztői fejlécei is szükségesek (`libasound2-dev` Debian/Ubuntu alatt). A PDF-export a közös `craft-pdf` könyvtárra épül. A CLI, JSON vezérlőcsatorna és MCP a fejlesztői automatizálást szolgálja; a normál használathoz nem szükségesek.

Naplók: Linuxon `~/.config/deckcraft/logs/`, Windowson `%APPDATA%\DeckCraft\logs\`.

### Automatikus GitHub-kiadások

A `.github/workflows/hu-build.yml` munkafolyamat a `hu-v*` címkékhez készíti a magyar kiadásokat. A Windows és Linux fordítása külön fut, platformonként legfeljebb 240 percig. A sikeres csomagokhoz forráscommit-azonosító és SHA-256 ellenőrzőösszegek készülnek. A publikáló feladat a sikeres platform csomagjait tölti a Releases oldalra; az egyik platform hibája esetén előfordulhat részleges kiadás.

A Rust regressziós tesztek a kiadási workflow-ban szándékosan nem futnak; a csomagolás és a fájlok ellenőrzése továbbra is része a folyamatnak. A sikeres build nem azonos a teljes működési és kompatibilitási teszttel.

Új bináris kiadás esetén először a forrásmódosításokat commitoljuk és a `main` ágra feltöltjük, majd az ehhez a commithoz tartozó új `hu-v*` címkét töltjük fel. Kézi kiadási futtatásnál is a megfelelő címkét válasszuk. A kizárólag README-t érintő módosításokhoz nincs szükség új címkére vagy újrafordításra.

### További dokumentáció

- [Fejlesztési ütemterv](ROADMAP.md)
- [Ismert hiányosságok](docs/gaps.md)
- [Funkciók lefedettsége](docs/target-app-parity.md)
- [Funkciólista](docs/parity-checklist.md)
- [PDF-export és fejlesztői követelmények](crates/pdf/README.md)
- [MCP](docs/mcp.md)
- [Lokalizációs lefedettség](docs/localization-parity.md)
- [Az eredeti teljes angol README](https://github.com/storytold/deckcraft#readme)

## Fejlesztési állapot és korlátok

Az eredeti DeckCraft alfa állapotú. A funkciókatalógusban szereplő támogatás nem jelent teljes PowerPoint-kompatibilitást. Összetett SmartArt-elemek, diaminták, beágyazott médiák, animációk és régi fájlok esetén a megjelenést és mentést külön ellenőrizzük. A magyarítás nem változtatja meg a PPTX formátum szabványát.

Az intézményi használat előtt ajánlott a valós oktatási dokumentumokon, a használt betűkészletekkel, Windows és Lubuntu alatt is ellenőrizni a megnyitást, szerkesztést, mentést és nyomtatást. A fontos állományokról készítsünk biztonsági másolatot.

## A magyar irodai csomag

| Alkalmazás | Feladat | Tároló |
|---|---|---|
| WordCraft HU | Szövegszerkesztés | [WordCraft-HU](https://github.com/Andras2/WordCraft-HU) |
| GridCraft HU | Táblázatkezelés | [GridCraft-HU](https://github.com/Andras2/GridCraft-HU) |
| DeckCraft HU | Bemutatókészítés | [DeckCraft-HU](https://github.com/Andras2/DeckCraft-HU) |
| PdfCraft HU | PDF-kezelés és -szerkesztés | [PdfCraft-HU](https://github.com/Andras2/PdfCraft-HU) |

A négy alkalmazás külön telepíthető, nem igényli az ArtCraft Launchert. A magyar kiadások állapota és verziója tárolónként eltérhet.

## Licenc és közreműködők

Az eredeti DeckCraft kettős licenc alatt érhető el: [MIT](LICENSE-MIT) vagy [Apache-2.0](LICENSE-APACHE). Copyright (c) 2026 ArtCraft Team és a DeckCraft közreműködői. A kötelező szerzői és licenctájékoztatók a [NOTICE](NOTICE) fájlban találhatók; az egyes eszközök, képek és betűkészletek saját licencét a [jóváírások](ATTRIBUTION.md) ismertetik.

A magyar kezelőfelület kiindulópontja a [craft-i18n](https://github.com/storytold/craft-i18n) magyar katalógusa, köztük a [#737-es hozzájárulás](https://github.com/storytold/craft-i18n/pull/737) (RolcsialStudio), valamint a közös magyar katalógus. A további kiegészítések AI-segített módosítások. A katalógus eredeti jóváírásai és licencei a `crates/ui-egui/i18n-hu/` könyvtárban találhatók.

A magyar kiadás karbantartói tárolója: [Andras2/DeckCraft-HU](https://github.com/Andras2/DeckCraft-HU). Az eredeti fejlesztők és fordítók munkáját ez a kiadás nem sajátítja ki. Az ArtCraft márkanév és logók külön védjegyfeltételek alá tartoznak; a [márkalicenc](docs/brand/LICENSE-brand.txt) nem engedélyezi a módosított változatok számára az eredeti logók használatát. Ez a README ezért nem jelenít meg ArtCraft-márkalogót.

A magyar főoldal az eredeti forrásdokumentáció alapján készült, a felhasználói funkciókat magyarul összefoglalva. A részletes, eredeti fejlesztői dokumentáció és az egyéb platformok útmutatói továbbra is az [upstream projektben](https://github.com/storytold/deckcraft) olvashatók.
