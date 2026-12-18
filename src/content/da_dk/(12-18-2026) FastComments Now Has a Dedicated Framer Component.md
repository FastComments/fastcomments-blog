[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments har nu en dedikeret Framer-komponent[/postlink]

{{#unless isPost}}
FastComments er nu en gratis komponent på Framer Marketplace. Slip den på en side eller en CMS-skabelon, indstil dit Tenant ID i egenskabspanelet, og udgiv. Komponenten tilpasser sig kommentartråden, og der er ingen kode at indsætte.
{{/unless}}

{{#isPost}}

### Hvad er nyt

FastComments har nu en indbygget Framer‑kodekomponent til at tilføje kommentarer til et Framer‑site. Den hedder `FastComments`,
og den er opført som en gratis komponent på <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Du tilføjer den til dit projekt, slipper den på en side, og konfigurerer den fra egenskabspanelet. Ingen kode nødvendig.

Før dette betød installation af FastComments på et Framer‑site at indsætte et HTML‑snippet i en Embed‑blok. Framer's Embed‑blok har en fast højde og tilpasser sig ikke automatisk, hvilket er grunden til at vores gamle guide anbefalede Streaming Chat‑widgeten, da den også har en fast højde. Komponenten tilpasser sig i stedet kommentartråden.

### Kom i gang

1. Åbn <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments på Framer Marketplace</a> og tilføj den til dit projekt. Du kan også kopiere komponentens URL og indsætte den på lærredet.
2. Slip komponenten på en side, eller på en CMS‑samling side‑skabelon, så hver artikel eller CMS‑element får sin egen tråd automatisk.
3. Indstil **Tenant ID** i egenskabspanelet. Du kan finde din <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">her</a>.
4. Tilføj dit sites domæne til din konto <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">her</a>.
5. Udgiv.

Lærredet i Framer‑editoren viser en statisk pladsholder. Den live widget kører i Preview og på det udgivne site,
så det er der, du skal tjekke dit arbejde.

### Egenskabspanelet

Alt indstilles fra egenskabspanelet:

- **Tenant ID**: dit FastComments tenant ID.
- **Widget**: Comments eller Streaming Chat.
- **Thread**: Per Page, som bruger side‑stien, eller Custom ID, som tilføjer et **Thread ID**‑felt.
- **Region**: US eller EU. EU gemmer dine data i EU.
- **Dark BG**: skifter widgeten til lys tekst, for mørke sektioner.
- **Locale**: for eksempel `de_de`.

### Hvad du får

Kommentarer opdateres live, uden at siden skal genindlæses. AI‑første‑pass moderation holder spam og misbrug i en kort gennemgangskø.
Der er ingen annoncer, og vi sælger ikke publikumdata. Planerne starter ved $0.99/month.

### Dokumentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer installationsguiden</a>
dækker opsætningen. Komponentkilden er åben under MIT‑licensen på
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Prøv det

Der er et <a href="https://sociable-yucca-405238.framer.app/" target="_blank">live eksempel</a> på et udgivet Framer
site, hvis du vil se det i funktion, før du installerer noget.

### Afslutningsvis

Hvis dit site er bygget med Framer, tilføj komponenten fra Marketplace, indstil dit Tenant ID, og udgiv. Som altid,
lad os vide nedenfor, hvis du støder på noget.

Skål!

{{/isPost}}