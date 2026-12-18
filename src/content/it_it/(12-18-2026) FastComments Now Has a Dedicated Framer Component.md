[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments ora ha un componente Framer dedicato[/postlink]

{{#unless isPost}}
FastComments è ora un componente gratuito sul Framer Marketplace. Trascinalo su una pagina o su un modello CMS, imposta il tuo Tenant ID nel pannello delle proprietà e pubblica. Il componente si adatta al thread dei commenti e non c'è alcun codice da incollare.
{{/unless}}

{{#isPost}}

### Novità

FastComments ora dispone di un componente nativo di codice Framer per aggiungere commenti a un sito Framer. Si chiama `FastComments` e è elencato come componente gratuito sul <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Lo aggiungi al tuo progetto, lo trascini su una pagina e lo configuri dal pannello delle proprietà. Nessun codice necessario.

Prima di questo, installare FastComments su un sito Framer significava incollare uno snippet HTML in un blocco Embed. Il blocco Embed di Framer ha un'altezza fissa e non si ridimensiona automaticamente, motivo per cui la nostra vecchia guida consigliava il widget Streaming Chat, poiché anche questo ha un'altezza fissa. Il componente si adatta invece al thread dei commenti.

### Come iniziare

1. Apri <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments on the Framer Marketplace</a> e aggiungilo al tuo progetto. Puoi anche copiare l'URL del componente e incollarlo sulla canvas.
2. Trascina il componente su una pagina, o su un modello di pagina di una collezione CMS in modo che ogni articolo o elemento CMS ottenga automaticamente il proprio thread.
3. Imposta **Tenant ID** nel pannello delle proprietà. Puoi trovare il tuo <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">qui</a>.
4. Aggiungi il dominio del tuo sito al tuo account <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">qui</a>.
5. Pubblica.

La canvas nell'editor di Framer mostra un segnaposto statico. Il widget live viene eseguito in Anteprima e sul sito pubblicato, quindi è lì che devi verificare il tuo lavoro.

### Il pannello delle proprietà

Tutto è configurato dal pannello delle proprietà:

- **Tenant ID**: il tuo tenant ID di FastComments.
- **Widget**: Comments o Streaming Chat.
- **Thread**: Per Page, che utilizza il percorso della pagina, o Custom ID, che aggiunge un campo **Thread ID**.
- **Region**: US o EU. EU conserva i tuoi dati nell'UE.
- **Dark BG**: passa il widget a testo chiaro, per sezioni scure.
- **Locale**: per esempio `de_de`.

### Cosa ottieni

I commenti si aggiornano in tempo reale, senza ricaricare la pagina. La moderazione AI di prima passata trattiene spam e abusi in una breve coda di revisione. Non ci sono pubblicità e non vendiamo dati del pubblico. I piani partono da $0,99 al mese.

### Documentazione

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">La guida di installazione di Framer</a>
copre la configurazione. Il codice sorgente del componente è open sotto licenza MIT su
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Provalo

C'è un <a href="https://sociable-yucca-405238.framer.app/" target="_blank">esempio live</a> su un sito Framer pubblicato, se vuoi vederlo in funzione prima di installare qualsiasi cosa.

### In conclusione

Se il tuo sito è costruito con Framer, aggiungi il componente dal Marketplace, imposta il tuo Tenant ID e pubblica. Come sempre, facci sapere qui sotto se incontri qualche problema.

Saluti!

{{/isPost}}