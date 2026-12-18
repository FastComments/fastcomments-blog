[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments sada ima posvećenu Framer komponentu[/postlink]

{{#unless isPost}}
FastComments je sada besplatna komponenta na Framer Marketplace-u. Prevucite je na stranicu ili CMS šablon, postavite svoj Tenant ID u panelu svojstava i objavite. Komponenta se prilagođava veličini niza komentara, i ne treba da kopirate nikakav kod.
{{/unless}}

{{#isPost}}

### Šta je novo

FastComments sada ima nativnu Framer kod komponentu za dodavanje komentara na Framer sajt. Zove se `FastComments`, i navedena je kao besplatna komponenta na <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Dodate je u svoj projekat, prevučete je na stranicu i konfigurišete iz panela svojstava. Nije potreban kod.

Pre ovoga, instaliranje FastComments-a na Framer sajt značilo je lepljenje HTML isječka u Embed blok. Framer-ov Embed blok ima fiksnu visinu i ne menja veličinu automatski, zbog čega je naš stari vodič preporučivao Streaming Chat widget, jer i on ima fiksnu visinu. Komponenta se umesto toga prilagođava veličini niza komentara.

### Kako početi

1. Otvorite <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments na Framer Marketplace-u</a> i dodajte ga u svoj projekat. Takođe možete kopirati URL njegove komponente i nalepiti ga na platno.
2. Prevucite komponentu na stranicu, ili na šablon CMS kolekcije stranice tako da svaki članak ili CMS stavka automatski dobije svoj niz.
3. Postavite **Tenant ID** u panelu svojstava. Vaš možete pronaći <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">ovde</a>.
4. Dodajte domen vašeg sajta na vaš nalog <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">ovde</a>.
5. Objavite.

Platno u Framer editoru prikazuje statički rezervni prostor. Živi widget radi u Preview i na objavljenom sajtu, pa je to mesto gde treba da proverite svoj rad.

### Panel svojstava

Sve se podešava iz panela svojstava:

- **Tenant ID**: vaš FastComments tenant ID.
- **Widget**: Comments ili Streaming Chat.
- **Thread**: Per Page, što koristi putanju stranice, ili Custom ID, što dodaje polje **Thread ID**.
- **Region**: US ili EU. EU čuva vaše podatke u EU.
- **Dark BG**: prebacuje widget na svetli tekst, za tamne sekcije.
- **Locale**: na primer `de_de`.

### Šta dobijate

Komentari se ažuriraju u realnom vremenu, bez osvežavanja stranice. AI moderacija u prvom prolazu zadržava spam i zloupotrebe u kratkom redu za pregled. Nema oglasa, i ne prodajemo podatke o publici. Planovi počinju od $0.99/mesec.

### Dokumentacija

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Vodič za instalaciju na Framer-u</a> pokriva postavke. Izvor komponente je otvoren pod MIT licencom na <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Probajte

Postoji <a href="https://sociable-yucca-405238.framer.app/" target="_blank">živi primer</a> na objavljenom Framer sajtu, ako želite da ga vidite u radu pre nego što instalirate bilo šta.

### Zaključak

Ako je vaš sajt izgrađen uz Framer, dodajte komponentu sa Marketplace-a, postavite svoj Tenant ID i objavite. Kao i uvek, javite nam u nastavku ako naiđete na bilo šta.

Živeli!

{{/isPost}}

---