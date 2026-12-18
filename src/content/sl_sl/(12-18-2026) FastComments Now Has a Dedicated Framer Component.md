[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments zdaj ima namensko komponento za Framer[/postlink]

{{#unless isPost}}
FastComments je zdaj brezplačna komponenta na Tržnici Framer. Povlecite jo na stran ali predlogo CMS, nastavite svoj Tenant ID v plošči lastnosti in objavite. Komponenta se prilagodi dolžini niza komentarjev, in ni potrebno prilepiti kode.
{{/unless}}

{{#isPost}}

### Kaj je novega

FastComments zdaj ima izvorno komponento kode Framer za dodajanje komentarjev na Framer spletno stran. Imenuje se `FastComments` in je navedena kot brezplačna komponenta na <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Dodate jo v svoj projekt, jo povlečete na stran in konfigurirate v plošči lastnosti. Koda ni potrebna.

Pred tem je bilo nameščanje FastComments na Framer stran pomenilo lepljenje HTML odlomka v vdelani blok. Vdelani blok Framer ima fiksno višino in se ne prilagaja samodejno, zato je naš stari vodnik priporočal pripomoček Streaming Chat, ker ima tudi fiksno višino. Komponenta se namesto tega prilagodi dolžini niza komentarjev.

### Začnite

1. Odprite <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments na Tržnici Framer</a> in jo dodajte v svoj projekt. Lahko tudi kopirate URL komponente in ga prilepite na platno.
2. Povlecite komponento na stran ali na predlogo strani zbirke CMS, da vsak članek ali CMS element samodejno dobi svoj nit.
3. Nastavite **Tenant ID** v plošči lastnosti. Vašega najdete <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">tukaj</a>.
4. Dodajte domeno svojega spletnega mesta v svoj račun <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">tukaj</a>.
5. Objavite.

Platno v urejevalniku Framer prikazuje statični nadomestni element. Živi pripomoček deluje v predogledu in na objavljeni strani, zato tam preverite svoje delo.

### Plošča lastnosti

Vse se nastavi iz plošče lastnosti:

- **Tenant ID**: vaš FastComments tenant ID.
- **Widget**: Comments ali Streaming Chat.
- **Thread**: Per Page, ki uporablja pot strani, ali Custom ID, ki doda polje **Thread ID**.
- **Region**: US ali EU. EU shranjuje vaše podatke v EU.
- **Dark BG**: preklopi pripomoček na svetlo besedilo za temne odseke.
- **Locale**: na primer `de_de`.

### Kaj dobite

Komentarji se posodabljajo v živo, brez osvežitve strani. AI moderacija prvega prehoda zadrži spam in zlorabe v kratki čakalni vrsti. Ni oglasov in ne prodajamo podatkov občinstva. Načrti se začnejo pri $0.99/mesec.

### Dokumentacija

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Vodič za namestitev Framer</a> pokriva nastavitev. Izvorna koda komponente je odprta pod licenco MIT na <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Poskusite

Na objavljeni Framer strani je <a href="https://sociable-yucca-405238.framer.app/" target="_blank">živi primer</a>, če ga želite videti v delovanju, preden kaj namestite.

### Zaključek

Če je vaše spletno mesto zgrajeno s Framerjem, dodajte komponento iz Tržnice, nastavite svoj Tenant ID in objavite. Kot vedno, spodaj nas obvestite, če naletite na kakršnekoli težave.

Živjo!

{{/isPost}}