# Vydání aplikace na Google Play

Všechno potřebné je připravené. V Google Play Console stačí podle tohoto návodu vyplnit formuláře a nahrát soubor `prasatko-1.0.1.aab`.

## Co máte k dispozici

| Soubor | K čemu je |
|---|---|
| `prasatko-1.0.1.aab` | Aplikace pro nahrání do Google Play (podepsaná vaším klíčem) |
| `prasatko-1.0.1-na-vyzkouseni.apk` | Stejná aplikace k přímé instalaci do telefonu, na vyzkoušení |
| `upload-key.jks` + `keystore.properties` | **Podpisový klíč a jeho heslo.** Uložte si je na bezpečné místo (např. Google Disk nebo správce hesel). Bez nich nepůjde nahrát aktualizaci. Nikomu je neposílejte a nedávejte je na GitHub. |
| `obrazky/` | Ikona, hlavní obrázek a 6 snímků obrazovky do obchodu |
| `TEXTY.md` | Název, popisy a odpovědi do formulářů |

Údaje o aplikaci: balíček `com.couchigame.prasatko`, verze 1.0.1 (číslo verze 2), funguje na Androidu 7.0 a novějším.

## 0. Než začnete

- **Osobní vývojářský účet založený po 13. 11. 2023:** Google před zveřejněním vyžaduje **uzavřený test s alespoň 12 testery, kteří mají aplikaci nainstalovanou 14 dní v kuse**. Připravte si 12 e-mailů (účty Google) známých s telefonem s Androidem. Firemní účet (organizace) tuto povinnost nemá.
- Účet musí mít ověřenou totožnost a kontaktní údaje (Play Console to sama vyžádá).

## 1. Vyzkoušejte aplikaci v telefonu

Pošlete si `prasatko-1.0.1-na-vyzkouseni.apk` do telefonu a otevřete ho (telefon se zeptá, zda povolit instalaci z neznámého zdroje). Zkontrolujte mikrofon, hlas a všechny hry.
Před instalací verze z Google Play tuto zkušební verzi **odinstalujte** (je podepsaná jinak a přes ni se ta z obchodu nenainstaluje).

Hlas v aplikaci používá převod textu na řeč v telefonu. Pokud aplikace nemluví: Nastavení telefonu → Usnadnění / Systém → Převod textu na řeč → nainstalovat češtinu (hlasová data Google).

## 2. Založení aplikace

Play Console → **Vytvořit aplikaci**:
- Název: `Prasátko a kamarádi`
- Výchozí jazyk: **čeština – cs-CZ**
- Aplikace nebo hra: **Hra**
- Zdarma nebo placená: **Zdarma** (později už nejde změnit na placenou)
- Zaškrtněte prohlášení a potvrďte.

## 3. Nastavení aplikace (Panel → „Nastavte aplikaci“)

Odpovědi jsou v `TEXTY.md`, části „Formuláře“. Projděte postupně:

1. **Zásady ochrany soukromí:** `https://kucerapavelg-cell.github.io/prasatko/privacy.html`
2. **Přístup k aplikaci:** Všechny funkce jsou dostupné bez omezení.
3. **Reklamy:** Ne, aplikace neobsahuje reklamy.
4. **Hodnocení obsahu:** dotazník IARC (výsledek bude PEGI 3 / „pro všechny“).
5. **Cílová skupina a obsah:** věkové skupiny „5 let a méně“ a „6–8 let“.
6. **Bezpečnost údajů:** aplikace neshromažďuje ani nesdílí žádná data.
7. **Vládní aplikace:** Ne. **Finanční funkce:** žádné. **Zdravotní aplikace:** žádná zdravotní funkce (není to zdravotnický prostředek).
8. **Kategorie a kontakt:** kategorie hry **Vzdělávací**, kontaktní e-mail (bude veřejně vidět v obchodě).
9. **Hlavní záznam v obchodě:** texty z `TEXTY.md`, obrázky z `obrazky/`:
   - Ikona aplikace: `ikona-512.png`
   - Hlavní obrázek: `hlavni-obrazek-1024x500.png`
   - Snímky obrazovky telefonu: `01-menu.png` až `06-gol.png`

## 4. Uzavřený test (12 testerů, 14 dní)

1. Testování → **Uzavřené testování** → Vytvořit stopu (nebo použít „Alpha“).
2. Testeři → Vytvořit seznam e-mailů → vložit 12+ e-mailů.
3. **Vytvořit vydání** → při prvním nahrání potvrďte **Podepisování aplikací ve službě Google Play** (doporučené, Google pak hlídá hlavní klíč) → nahrajte `prasatko-1.0.1.aab`.
4. Poznámky k verzi: `První verze.`
5. Uložit → Zkontrolovat vydání → **Spustit uzavřené testování**.
6. Pošlete testerům odkaz pro přihlášení (je v sekci Testeři). Každý se musí přihlásit a aplikaci nainstalovat. Po dobu **14 dní** ji musí mít nainstalovanou.
7. Po 14 dnech: Panel → **Požádat o přístup do produkční verze** (pár otázek o tom, jak test proběhl).

Kontrola od Googlu trvá obvykle pár dní, u aplikací pro děti může být delší.

## 5. Produkční verze

Po schválení přístupu: Produkční verze → Vytvořit vydání → „Přidat z knihovny“ (stejný `prasatko-1.0.1.aab`) → Země: Česko a Slovensko (nebo všechny) → Spustit.

## Aktualizace aplikace později

Napište Claudovi v tomto chatu, co změnit. Pro každou novou verzi se zvýší číslo verze v `android/app/build.gradle` (`versionCode 3`, `versionName '1.1'`…) a sestaví se nový soubor `.aab`, podepsaný stejným klíčem `upload-key.jks`. Klíč proto bude potřeba nahrát zpět do chatu (nebo si aplikaci sestavit sami podle `android/`).
