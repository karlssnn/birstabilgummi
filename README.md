# Birsta Bilgummi – hemsida

Det här är hela hemsidan. Alla filer ligger direkt i det här repot.

## Så publicerar du (tar 2 minuter)

1. Logga in på **github.com** med firmans konto.
2. Öppna repot **birstabilgummi**.
3. Tryck **Settings** (kugghjulet högst upp), sedan **Pages** i menyn till vänster.
4. Under *Build and deployment*:
   - **Source:** Deploy from a branch
   - **Branch:** `main` och mappen `/ (root)`
   - Tryck **Save**.
5. Vänta 1–2 minuter och ladda om sidan. Överst står adressen, *Your site is live at ...*

Sidan är nu publicerad. Under **Settings → Pages** finns även ett val för att ta ner sidan igen (*Unpublish site*).

> Repot måste vara **Public** för att gratis-Pages ska fungera. Här finns inga hemligheter, bara sidans egna filer.

## Ändra hemsidan: admin-sidan

Allt ändras på **admin.html** (t.ex. `https://karlssnn.github.io/birstabilgummi/admin.html`). Sidan ser ut som hemsidan, och man klickar på en text eller bild för att ändra den. Koden kollas av ett separat Google Apps Script, som också sparar ändringarna.

- **Texter och bilder:** klicka, ändra, tryck **Spara**. Syns efter några minuter.
- **Däckpriser:** knappen **Däckpriser** (eller `admin.html#dackpriser`). Där kan man ändra i listan, klistra in en prislista eller ta bild på en lista. Ändringarna visas innan de sparas.
- **Ångra / Återställ:** tar tillbaka tidigare versioner.

**Info-arket** (*Nyckel* och *Värde*) styr det som ändras direkt utan att sidan behöver byggas om. Det sköts också från admin-sidan:

| Nyckel | Vad det styr |
|---|---|
| `banner` | Rött meddelande under menyn på alla sidor. Tomt = inget meddelande |
| `oppettider_vardag`, `oppettider_lordag`, `oppettider_sondag` | Öppettiderna, bara klockslagen, t.ex. `07:30–16:00`. Tomt = "Stängt" |
| `pris_hjulinstallning`, `pris_dackbyte` | Priserna på hjulinställning och däckbyte |

Det som står i arket är synligt för alla. Skriv inget där som inte är offentligt, t.ex. inköpspriser.

## Bokningar, beställningar och förfrågningar

När en kund bokar hjulinställning, beställer däck eller skickar en förfrågan sparas det i arket **Birsta Bilgummi: Bokningar och förfrågningar**, och ett mejl skickas. Bokade tider spärras automatiskt för nästa kund.

Vill du avboka en tid skriver du **Avbokad** i kolumnen *Status* på raden i fliken *Bokningar*. Då blir tiden ledig igen.

## Ändra utseende eller kod

Texter, bilder och däckpriser ändras på admin-sidan. Större ändringar av utseende eller funktion görs i filerna här i repot.

## Filerna i repot

| Fil | Vad det är |
|---|---|
| `index.html` | Startsidan |
| `dack.html` | Däck: val av sommar/vinter, sök, prislista, beställning |
| `falgar.html` | Fälgar |
| `hjulinstallning.html` | Boka hjulinställning |
| `tjanster.html` | Övriga tjänster och förfrågan |
| `integritet.html` | Integritet och kakor |
| `404.html` | Sidan som visas om länken inte finns |
| `admin.html` | Admin-sidan där chefen ändrar hemsidan (visas inte på Google) |
| `config.js` | Adresserna till tjänsterna som kopplar sidan till kalkylarken och admin-sidan |
| `img/` | Bilderna på sidan, och `dela.jpg` som visas när någon delar en länk |
| `fonts.css`, `fonts/` | Typsnittet Outfit |
| `ocr/` | Språkfiler som admin-sidan använder för att läsa prislistor från bilder |
| `favicon.svg`, `favicon.png` | Ikonen i webbläsarfliken |
| `robots.txt` | Låter sökmotorer läsa sidan |

## Flytta tjänsten till firmans Google-konto

Kalkylarken och tjänsten (Google Apps Script) ligger just nu i det Google-konto där de skapades. För att firman ska äga dem:

1. Skapa Info-arket och bokningsarket i firmans Google-konto med samma kolumner.
2. Lägg tjänstens kod i ett nytt Apps Script-projekt i firmans konto, byt de två ark-ID:na och mejladressen längst upp i koden, kör `setup` och distribuera som webbapp med *Åtkomst: Alla*.
3. Byt adressen i filen `config.js` mot den nya webbappens adress.

## Flytta till birstabilgummi.se – gör detta sist

Den här sidan ska ersätta den gamla på birstabilgummi.se. Gör så här, i den här ordningen:

1. **GitHub:** gå till **Settings → Pages → Custom domain**, skriv `birstabilgummi.se` och spara. Kryssa i *Enforce HTTPS* när det går.
2. **DNS:** ändra inställningarna hos den som sköter domänen enligt de värden GitHub visar.
3. **Byt adressen i filerna** från `https://karlssnn.github.io/birstabilgummi/` till `https://birstabilgummi.se/`:
   - `og:image` på alla sidor (delningsbilden)
   - `image` och `logo` i företagsuppgifterna (`application/ld+json`) på startsidan
   - `SITE` i `admin.html`
4. **Lägg till huvudadress** på varje sida: `<link rel="canonical" href="https://birstabilgummi.se/dack.html">` osv.
5. **Skapa `sitemap.xml`** med alla sidor (inte admin.html och 404.html) och lägg till raden `Sitemap: https://birstabilgummi.se/sitemap.xml` i `robots.txt`.
6. **Gamla adresser:** kolla vilka sidor den gamla hemsidan hade (t.ex. `/kontakt`, `/dack`). Se till att de leder till rätt ny sida, annars tappar ni placeringar på Google.
7. **Google Search Console:** lägg till birstabilgummi.se, skicka in sitemapen och kolla att sidorna kommer med.
8. **Google-företagsprofilen:** kolla att länken till hemsidan, öppettiderna och telefonnumret stämmer.
9. Säg inte upp den gamla hemsidetjänsten förrän den nya sidan funkar på den riktiga adressen.

## Innan ni publicerar – kolla särskilt

- Att **öppettiderna** i Info-arket är rätta och skrivna som kunden ska läsa dem (bara klockslagen, t.ex. `07:30–16:00`).
- Att texten på `integritet.html` stämmer med hur ni arbetar. Den säger bland annat att bokningar och förfrågningar sparas högst 12 månader, och då måste ni rensa arket med jämna mellanrum.
- Att priserna, dimensionerna och märkena under **Däckpriser** på admin-sidan stämmer.
