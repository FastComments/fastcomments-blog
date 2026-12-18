[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments sada ima posvećenu Framer komponentu[/postlink]

{{#unless isPost}}
FastComments je sada besplatna komponenta na Framer Marketplaceu. Povucite je na stranicu ili CMS predložak, postavite svoj Tenant ID u panelu svojstava i objavite. Komponenta se prilagođava veličini niza komentara i nema koda za lijepljenje.
{{/unless}}

{{#isPost}}

### What's New

FastComments sada ima izvorni Framer kod komponentu za dodavanje komentara na Framer stranicu. Zove se `FastComments`,
i naveden je kao besplatna komponenta na <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Dodate je
u svoj projekt, povučete je na stranicu i konfigurirate iz panela svojstava. Nije potreban kod.

Prije toga, instaliranje FastCommentsa na Framer stranicu značilo je lijepljenje HTML isječka u Embed blok. Framerov Embed
blok ima fiksnu visinu i ne mijenja veličinu automatski, što je razlog zašto je naš stari vodič preporučivao Streaming Chat widget,
budući da i on ima fiksnu visinu. Komponenta se umjesto toga prilagođava veličini niza komentara.

### Getting Started

1. Otvorite <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments na Framer Marketplaceu</a> i dodajte ga u svoj projekt. Također možete kopirati URL njegove komponente i zalijepiti ga na platno.
2. Povucite komponentu na stranicu, ili na predložak CMS kolekcijske stranice kako bi svaki članak ili CMS stavka automatski dobili svoj vlastiti niz.
3. Postavite **Tenant ID** u panelu svojstava. Svoj možete pronaći <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">ovdje</a>.
4. Dodajte domenu svoje web stranice u svoj račun <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">ovdje</a>.
5. Objavite.

Platno u Framer editoru prikazuje statički rezervni prostor. Živi widget radi u Previewu i na objavljenoj stranici,
tako da je to mjesto gdje provjeravate svoj rad.

### The Properties Panel

Sve se postavlja iz panela svojstava:

- **Tenant ID**: vaš FastComments tenant ID.
- **Widget**: Comments ili Streaming Chat.
- **Thread**: Per Page, što koristi putanju stranice, ili Custom ID, što dodaje polje **Thread ID**.
- **Region**: US ili EU. EU pohranjuje vaše podatke u EU.
- **Dark BG**: prebacuje widget na svijetli tekst, za tamne sekcije.
- **Locale**: na primjer `de_de`.

### What You Get

Komentari se ažuriraju u stvarnom vremenu, bez osvježavanja stranice. AI moderacija prve provjere zadržava spam i zloupotrebe u kratkom redu za pregled.
Nema oglasa, a mi ne prodajemo podatke o publici. Planovi počinju od $0.99/mjesečno.

### Documentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">The Framer installation guide</a>
pokriva postavljanje. Izvor komponente je otvoren pod MIT licencom na
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Try It

Postoji <a href="https://sociable-yucca-405238.framer.app/" target="_blank">live example</a> na objavljenoj Framer
stranici, ako želite vidjeti kako radi prije nego što instalirate bilo što.

### In Conclusion

Ako je vaša stranica izgrađena s Framerom, dodajte komponentu s Marketplacea, postavite svoj Tenant ID i objavite. Kao i uvijek,
obavijestite nas u nastavku ako naiđete na bilo što.

Živjeli!

{{/isPost}}

---