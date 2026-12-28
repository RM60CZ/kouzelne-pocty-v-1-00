# Kouzelné počty

Matematická koulovačka pro děti: sčítání, odčítání, násobení a dělení zpaměti.
Šašek se koulí se šesti bručouny; každý správný výsledek je zásah.

Hra je jeden soubor `index.html`, stačí ho otevřít v prohlížeči.

## Počet příkladů

- V sadě je 3, 5, 10 nebo 15 příkladů. Každý počet má vlastní výsledky, hvězdičky i pořadí.
- Hvězdičky: 15 příkladů zlatá, 10 stříbrná, 5 a 3 jen obrys. V Tréninku jsou rekordy seřazené v tomto pořadí.
- Šašek má tolik životů, kolik je příkladů; každé NEVÍM mu jeden ubere. Celou sadu jde vzdát tlačítkem VZDÁVÁM HRU.
- Z nedohrané sady (vzdané nebo ukončené) se ukládají jen chyby pro Trénink, ne rekord, hvězdičky ani čas. Nepočítá se sada ukončená při prvním příkladu, pokud v něm ještě nebyl napsaný chybný výsledek.

## Více dětí a rodičovský přístup

- Bez přihlášení se nehraje. Při úplně prvním otevření na zařízení se zadá sdělený kód (aspoň 8 znaků: písmena, číslice
  i jiné znaky) a pak se dvakrát zadá vlastní rodičovský kód (aspoň 6 znaků, také písmena, číslice i jiné znaky).
  Potom rodič založí aspoň jednoho uživatele. Rodičovský kód nastavený dřív (6 číslic) platí dál.
- Po otevření hry je vždy obrazovka „Zadejte PIN“: přesně 4 číslice přihlásí dítě (hra ho pozná podle PINu).
  Rodič zaškrtne RK (při každém otevření vypnuté, jen ručně): objeví se textové pole pro rodičovský nebo centrální kód (písmena, číslice i znaky, aspoň 6). Tlačítko Přihlásit není: PIN i kód se zkoušejí samy, jakmile jsou celé (kód i Enterem). Dvojklik na bručouna nic neotevírá. Po 5 špatných pokusech je minutová pauza. Tlačítko Ukončit hru opustí.
- Rodičovský režim: Přidat uživatele + PIN, Změna RK (změna rodičovského kódu) a Ukončit. Sám se při nečinnosti nezavírá.
  Otevře se jen přes RK na obrazovce „Zadejte PIN“.
- Přidat uživatele („Zadejte, změňte data uživatele“): nejdřív svítí jen Přidat dalšího a Zavřít (dokud není žádný uživatel, místo Zavřít je Zpět do rodičovského režimu). Na konci každého řádku uživatele je zaškrtávátko Změna, které otevře úpravu (funguje i dvojklik). Přidat dalšího ukáže pole
  Jméno a PIN, po napsání se objeví Potvrdit (uloží a hned ukáže v seznamu; když něco chybí, řekne co). Zavřít odejde
  bez ukládání, rozepsané údaje nejdřív nabídne zahodit. Jméno a PIN ze 4 číslic zadává rodič. Dvě osoby nesmí mít
  stejné jméno ani PIN a PIN se nesmí shodovat s prvními 4 číslicemi rodičovského kódu. Dole je seznam uživatelů;
  PIN právě přidaných je vidět číselně do stisku Zavřít, pak jen hvězdičky.
- Dvojklik na uživatele v seznamu otevře úpravu: změna jména, vynulování výsledků, odebrání. PIN je vidět číselně,
  ale změnit nejde (je na něm vše vázáno). Kvůli tomu se PIN ukládá v prohlížeči i čitelně, ne jen jako otisk.
- Každé dítě má své výsledky i nastavení (počet příkladů, číslice, zápis, bručoun). Rozehraný příklad se nepamatuje.
  Po 5 minutách nečinnosti se dítě odhlásí.
- Přihlášené dítě má tlačítko Souboj: přepne do hry Souboj, jméno se předá samo a dítě může založit novou hru,
  nebo se připojit kódem. Kdo otevře Souboj přímo, může se jen připojit.
- Pevný rodičovský kód autora je přímo v `index.html` (jen jako otisk, FIXP) a platí jako sdělený kód při prvním spuštění.
  Nový otisk vytvoří stránka `sdeleny-kod.html`.
- Centrální kódy jsou dva (nové aspoň 8 znaků, i písmena a jiné znaky), oba otevřou rodičovský režim na každém zařízení a na velikosti písmen nezáleží.
  Jeden z nich je zároveň mazací (viz níže). V repozitáři jsou jen jejich otisky v souboru `centralni-kod.json`; nový soubor vytvoří stránka `centralni-kod.html` (mazací kód zachová). Otisk nového mazacího kódu vytvoří stránka `mazaci-kod.html`.

## Vymazání všeho

- Dvojklik na šaška vlevo a mazací kód: bez ptaní vymaže na tomto zařízení všechno (výsledky, Trénink, hvězdičky,
  nastavení, děti s PINy i rodičovský kód) a hra začne jako úplně poprvé. Nejde to vrátit.

## Zkoušení dětí (zkratka)

- Dvojklik na šaška vlevo a slovo `zkratka` (okno se samo zavře). Místo NEVÍM je pak tlačítko VÝSLEDEK: ukáže výsledek,
  dalším stiskem (DALŠÍ) přijde nový příklad. I tyto příklady se počítají, po nastaveném počtu (5, 10, 15) sada skončí. Hra jinak běží normálně, ale nikam se nic nezapisuje.
  Při přepnutí bručouna, nastavení nebo NOVÉ HŘE se neptá na ukončení a vrátí se na úvodní „Dáme koulovačku?“.
- Vypne se stejně: dvojklik na šaška a slovo `zkratka`. Také odhlášením nebo znovunačtením stránky.
