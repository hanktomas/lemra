# 🕶️ Lemra Browser

**Rychlý, úsporný a moderní webový prohlížeč pro Windows 10/11 (x64)** ve stylu **Samsung One UI 9 („Lemra OS“)** postavený na **.NET 8 (WPF)** a **Microsoft WebView2**.

Spojuje nízkou spotřebu RAM, silné blokování reklam (včetně YouTube), soukromí bez kompromisů a vestavěné OS nástroje (Časovač, Stopky, Focus, Připomínky, Kalendář, Úkoly, Přehrávač médií, Nerušit) přímo uvnitř prohlížeče.

---

## ⬇️ Stažení a instalace

👉 **[Stáhnout nejnovější verzi (GitHub Releases)](https://github.com/hanktomas/lemra/releases/latest)**

1. Stáhni a spusť **`Lemra_Setup_v7.5.0.exe`**.
2. Prohlížeč si vše potřebné nainstaluje sám (včetně volitelné registrace jako výchozího prohlížeče Windows).
3. Další aktualizace řeší vestavěný **Auto-Updater** s povinným HTTPS a kryptografickým ověřením **SHA-256**.

---

## ✨ One UI 9 „Lemra OS“ — Prohlížeč s operačním systémem uvnitř

### 💊 Živý Multi-Activity Now Bar (v horní liště napříč kartami)
- **🎵 One UI Media Přehrávač:** Živá pilulka právě hrající skladby a zaoblená karta s obalem alba (`MediaSession`), interpretem, přepínáním více hrajících zdrojů (`1/2`), interaktivním **seek posuvníkem** (klik i tažení), Play/Pause, Předchozí/Další a Ztlumit. Funguje na YouTube, YouTube Music, SoundCloud i na **Spotify v zavřeném bočním panelu**. V klidu má **0 % zátěž CPU**.
- **⏱️ Časovač, Stopky & Pomodoro Focus:** Třírežimová One UI 9 karta s předvolbami (`1–30 min`, `+1m`), stopkami s **mezičasy (Laps)** a Pomodoro režimem (`25 / 50 min` + pauza `5 min`) s volitelným **blokátorem rozptylujících webů**. Při běhu ukazuje živý odpočet v Now Baru.
- **📥 Živé stahování v Now Baru:** Zobrazuje průběh aktivního stahování v procentech a po kliknutí nabídne One UI kartu s rychlým otevřením souboru či složky.
- **🌙 Režim „Nerušit“ (Do Not Disturb):** Po zapnutí zobrazí fialovou Now Bar pilulku — ztlumí zvuky časovače/Focus/připomínek, potlačí plovoucí Pill Toasty a automaticky zamítne žádosti webů o oznámení.

### 🔔 Připomínky & Budíky + 📅 Mini Kalendář
- **🔔 Připomínky & Budíky:** Zadávání přesného času (`21:30`) nebo rychlého posunu (`+10m`, `+15m`, `+30m`, `+1h`), trvalé uložení pro každý profil, zvukový signál a plovoucí One UI 9 karta s tlačítky **`✓ Hotovo`** a **`💤 Odložit +5m`**.
- **📅 One UI 9 Mini Kalendář:** Měsíční mřížka **Po–Ne** se zvýrazněným dneškem, modrými víkendy, oranžovými tečkami u dnů s naplánovanou připomínkou, přehledem dnešní agendy (počet aktivních úkolů a připomínek) a přímým skokem do Připomínek či Úkolů.

### ⚡ Rychlý panel (`⋯`), 📐 Edge Panel & 🌿 Péče o prohlížeč
- **⚡ One UI 9 Rychlý panel (`⋯`):**
  - Živá systémová telemetrie v horní liště: **stav baterie notebooku**, **stav sítě (Online/Offline)** a **celková RAM**.
  - **6 velkých přepínačů:** AdBlock, YT Štít, Dark Web, Eco RAM, Čtečka v2 a Inkognito.
  - Zakulacený **One UI posuvník Zoomu** (`50–200 %`, kliknutím na procenta návrat na `100 %`).
  - **15 rychlých akcí** v přehledné mřížce (Časovač, Připomínky, Kalendář, Nerušit, Péče RAM, Edge Panel, Hledat, PiP, Snímek, PDF, Cookies, Doplňky, Novinky, Nastavení, Více).
- **📐 One UI Edge Panel (výsuvná lišta na pravém okraji):**
  - **🎨 Kapátko barvy:** Nabere barvu z libovolného místa na webu a rovnou zkopíruje `HEX` kód do schránky.
  - **🧮 Okamžitá kalkulačka & převodník jednotek:** Výpočet výrazů za běhu + 1-klik převody (`°C→°F`, `°F→°C`, `km→mi`, `kg→lb`, `MB→GB`, `px→rem`).
  - **3×3 mřížka rychlých zkratek** na nejpoužívanější nástroje.
- **🌿 Péče o prohlížeč (Device Care — klik na RAM vlevo dole):** Kruhový ukazatel kondice `0–100`, detailní rozpis paměti (WPF + WebView2 + počty otevřených/uspaných karet), přepínač Eco Mode, volba RAM Limiteru a velké tlačítko **✨ Optimalizovat nyní**.
- **🏠 Domovská stránka (`lemra://domu`):**
  - Jemný **Now Brief** s pozdravem podle denní doby a 1-klik návratem na poslední web.
  - Interaktivní One UI karty: **Počasí** (pocitová teplota, vlhkost, vítr + 5denní předpověď), **Hodiny** (světový čas Praha / Londýn / New York / Tokio + rychlý časovač) a **Optimalizace**.
  - Vlastní **tapeta** (z PC nebo URL s posuvníky rozmazání a ztmavení), volba **akcentní barvy** a přetahovatelné dlaždice Rychlého přístupu.
- **🪟 Sjednocený One UI 9 skleněný design:** Plovoucí **Pill Toast** notifikace nad webem a skleněné One UI 9 karty pro Zabezpečení webu, NordVPN, Profily, Rozšíření, Složky záložek, Omnibox, `Ctrl+F`, boční šuplíky, dialogy i všechna pravokliková menu.

---

## 🌿 Ultra-Low RAM & Eco Engine

Lemra je navržená tak, aby brala co nejméně paměti i při desítkách otevřených karet:
- **Skutečná 0 MB hibernace (Auto-Sleep):** Neaktivní karty na pozadí po nastavené době zcela uvolní svůj WebView2 renderer (0 MB) a plynule se obnoví po kliknutí. Karty, které hrají zvuk, se automaticky neuspávají.
- **Dynamické šetření paměti (`MemoryUsageTargetLevel.Low`):** Automaticky aktivováno pro karty na pozadí, zavřené boční aplikace, zavřený Split-Screen i minimalizované okno.
- **RAM Limiter & Eco Mode:** Nastavitelný strop RAM (`Vyp` / `800 MB` / `1,2 GB` / `1,5 GB`) s automatickým uspáváním karet při překročení + úsporné parametry Chromia (omezení počtu procesů a zákaz skrytého přednačítání).
- **Optimalizovaný AdBlock & rychlý start:** Síťové filtrování vynechává těžké video/font kontexty, automaticky deduplikuje redundantní subdomény v paměti a načítá cache filtrů na pozadí mimo UI vlákno.
- **📊 Správce úloh (`Shift + Esc`):** Přehled RAM všech karet a bočních aplikací s tlačítky **Přejít / Uspat / Zavřít**.

---

## 🛡️ Soukromí, bezpečnost & blokování reklam

- **🛡️ AdBlock 3.0 + Blokátor cookie lišt:** Vestavěná sada reklamních a sledovacích domén + automatické stahování a lokální cache filtrů **EasyList CZ/SK** a **EasyPrivacy**, 1-klik výjimka (whitelist) pro aktuální web a vestavěný blokátor EU/ČR cookie lišt.
- **🎬 YouTube AdShield v4:**
  - **Pre-playback JSON pruning:** Odstraňuje reklamní bloky (`adPlacements`, `playerAds`, `adSlots`) ještě dřív, než přehrávač reklamu stáhne.
  - **Stealth síťová vrstva**, automatické přeskakování sponzorovaných **YouTube Shorts** a ochrana proti YouTube anti-adblock oknu.
- **🔑 Windows DPAPI Trezor hesel:**
  - Hesla jsou šifrována nativně přes **Windows DPAPI (`ProtectedData`)** vázaná na tvůj Windows účet.
  - Nabídka uložení hesla při přihlášení a bezpečný **klikací HTTPS autofill** výhradně na přesné shodě domény.
  - **🎲 Generátor silných 18znakových hesel** a ochrana schránky s automatickým vymazáním zkopírovaného hesla po 30 sekundách (a nezaznamenáváním do historie schránky).
- **🕶️ Plnohodnotné Inkognito (`Ctrl + Shift + N`):** Samostatné okno s fialovým odlišením, izolovaným dočasným profilem, vypnutými rozšířeními, nulovým ukládáním historie/hesel a automatickou skartací dat po zavření.
- **🏦 Bankovní trezor:** Jednoklikové izolované InPrivate okno bez rozšíření pro bezpečné internetové bankovnictví.
- **🛡️ Integrace NordVPN:** Levý klik na tlačítko `VPN` připojuje/odpojuje, pravý klik otevře One UI 9 kartu s výběrem země.
- **🍪 Správce cookies & 🔐 Oprávnění webů:** Mazání cookies po jednotlivých doménách, ukládání oprávnění webů (kamera, mikrofon, poloha, oznámení) a **lokální cache favicon** (žádné odesílání navštěvovaných domén cizím serverům).
- **🔄 Bezpečný Auto-Updater:** Stahuje výhradně přes HTTPS a před spuštěním vždy ověřuje **SHA-256** otisk instalátoru.

---

## 🧩 Rozšíření 2.0 (Chrome Web Store & Edge Add-ons)

- **1-klik instalace přímo na stránce obchodu:** Když otevřeš libovolný doplněk v **Chrome Web Storu** nebo **Edge Add-ons**, v horní liště se automaticky objeví zelené tlačítko **„🧩 Přidat do Lemry“**.
- **Vlastní instalace:** Podpora vložení odkazu, balíčků `.crx` / `.zip` i rozbalené složky (`manifest.json`).
- **Pohodlná správa:** Reálné ikony doplňků, **připínání (`📌`) přímo na horní lištu**, samostatné otevírání Popup i Možností doplňku, **1-klik aktualizace všech Store doplňků** a vestavěný katalog doporučených rozšíření (SponsorBlock, Dark Reader, uBlock Origin Lite, Return YouTube Dislike, LanguageTool, Bitwarden, Tipli aj.).

---

## ⚡ Produktivita, organizace & chytré nástroje

- **🗂️ Pracovní prostory (Workspaces):** Oddělené sady karet (např. *Osobní*, *Studium*, *Práce*) s vlastními názvy a barvami.
- **🏷️ Skupiny karet (Tab Groups) & Vertikální karty (`Ctrl + Shift + V`):** Barevné sbalitelné skupiny karet + přepínání na boční seznam karet s vyhledáváním.
- **🪟 Split-Screen, PiP & Více oken:** Dvě stránky (nebo náhled staženého souboru) vedle sebe, plovoucí video **Obraz v obrazu (PiP)**, více nezávislých oken (`Ctrl + N`) i přesun karty pravým klikem do nového okna.
- **🎧 Živý boční panel:** Vestavěné boční aplikace (**Messenger, WhatsApp, Instagram, Spotify** s kompaktním režimem bez ořezávání) + tlačítko **`+`** pro přidání vlastních webových aplikací (Discord, Telegram, YouTube Music, KOS…). Aplikace běží dál na pozadí i po zavření šuplíku.
- **🤖 AI Copilot:** Rychlý boční šuplík s okamžitým přepínáním mezi **Gemini, ChatGPT a Claude**.
- **📝 Poznámky + ✅ Správce úkolů (To-Do) + Web Clipper:** Přepínač Poznámky / Úkoly přímo v šuplíku + ukládání označeného textu z webu pravým klikem (*„Uložit výběr do Poznámek Lemry“*).
- **📋 Schránka & 📥 Správce stahování:** Historie zkopírovaných textů s připínáním (`📌`) a správce stahování s rychlostí, zrušením, trvalou historií a tlačítkem *Split náhled*.
- **📖 Nedestruktivní Čtečka v2:** Přehledné čtení článků s volbou velikosti písma, fontu, šířky sloupce, 3 motivů (**Tmavé / Sépie / Světlé**) a odhadem doby čtení — zavření přes `Esc` bez znovunačtení stránky.
- **🌙 Vynucený Dark Web (`Alt + D`):** Tmavý režim pro libovolný světlý web s automatickým zapamatováním domény.
- **🔍 Chytrý Omnibox & Vyhledávací zkratky (Bangs):**
  - Okamžitá kalkulačka přímo v adresním řádku (např. `125*18`).
  - Rychlé Bangs zkratky: `yt dotaz` (YouTube), `w dotaz` (Wikipedie), `m místo` (Mapy.cz), `a produkt` (Alza.cz), `g dotaz` (Google) + možnost přidat vlastní v Nastavení.
- **🖱️ Myší gesta (styl Opera):** Podrž pravé tlačítko myši a táhni — **doleva** (Zpět), **doprava** (Vpřed), **nahoru** (Nová karta), **dolů a doprava** (Zavřít kartu).
- **👤 Oddělené profily, 📁 Složky záložek & 💾 Záloha dat:**
  - Nezávislé uživatelské profily ve vlastním okně se samostatnými cookies a přihlášením.
  - Rozbalovací složky v liště záložek + standardní **HTML Export / Import záložek** (plná kompatibilita s Chrome, Edge, Firefoxem i Operou).
  - **Neomezená SQLite historie** s rychlým fulltext hledáním a **kompletní záloha celé Lemry do `.json`**.
  - **Single-Instance IPC:** Odkazy kliknuté z Windows, Discordu či e-mailu se otevírají přímo jako nová karta v běžícím okně.
  - **📷 Snímek obrazovky** a **📄 přímý tisk / export stránky do PDF**.

---

## ⌨️ Klávesové zkratky

| Zkratka | Akce |
| --- | --- |
| `Ctrl + L` / `F6` | Fokus na adresní řádek (Omnibox) |
| `Ctrl + K` | **Command Palette** (rychlé spouštění funkcí) |
| `Ctrl + F` | Nativní hledání na stránce s počítadlem shod |
| `Ctrl + 1–9` / `Ctrl + Tab` | Rychlé přepínání karet |
| `Ctrl + Shift + V` | Přepnutí na **Vertikální karty** |
| `Ctrl + Shift + B` | Přepínání režimů lišty záložek |
| `Ctrl + Shift + M` | **Mute All** — okamžité ztlumení všech karet i bočních aplikací |
| `Alt + D` | Zapnutí / vypnutí vynuceného **Dark Webu** pro aktuální doménu |
| `Ctrl + N` / `Ctrl + Shift + N` | Nové okno / **Anonymní (Inkognito) okno** |
| `Ctrl + H` / `Ctrl + J` | Historie (SQLite) / Správce stahování |
| `Shift + Esc` | **Správce úloh Lemry** (RAM, uspání a zavírání karet) |
| `Ctrl + P` | Tisk / Uložit stránku jako PDF |
| `Ctrl + R` / `F5` / `Alt + ← →` | Obnovit stránku / Zpět a Vpřed |
| `Ctrl + +` / `-` / `0` | Přiblížení / Oddálení / Výchozí Zoom `100 %` |
| `F11` | Režim celé obrazovky |

### Interní stránky Lemry
- `lemra://domu` — Domovská stránka (Rychlý přístup, Now Brief, Počasí, Hodiny, Optimalizace)
- `lemra://nastaveni` — Kompletní nastavení prohlížeče, vzhledu, soukromí, rozšíření a záloh
- `lemra://novinky` — Časová osa všech aktualizací a novinek
- `lemra://napoveda` — Vyhledávatelný tahák návodů, gest a klávesových zkratek

---

## 💻 Systémové požadavky

- **Operační systém:** Windows 10 nebo Windows 11 (64-bit)
- **WebView2 Runtime:** Microsoft Edge WebView2 Runtime (standardní součást Windows 10/11)
