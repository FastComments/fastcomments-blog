[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments ma teraz dedykowany komponent Framer[/postlink]

{{#unless isPost}}
FastComments jest teraz darmowym komponentem w Framer Marketplace. Umieść go na stronie lub szablonie CMS, ustaw swój Tenant ID w panelu właściwości i opublikuj. Komponent dopasowuje się do wątku komentarzy i nie wymaga wklejania żadnego kodu.
{{/unless}}

{{#isPost}}

### What's New

FastComments ma teraz natywny komponent kodu Framer do dodawania komentarzy na stronie Framer. Nazywa się `FastComments` i jest wymieniony jako darmowy komponent w <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Dodajesz go do swojego projektu, umieszczasz na stronie i konfigurujesz w panelu właściwości. Nie potrzebny jest żaden kod.

Wcześniej instalacja FastComments na stronie Framer wymagała wklejenia fragmentu HTML do bloku Embed. Blok Embed Framera ma stałą wysokość i nie zmienia rozmiaru automatycznie, dlatego nasz poprzedni przewodnik zalecał widget Streaming Chat, który również ma stałą wysokość. Ten komponent dopasowuje się do wątku komentarzy.

### Getting Started

1. Otwórz <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments w Framer Marketplace</a> i dodaj go do swojego projektu. Możesz także skopiować URL komponentu i wkleić go na płótnie.
2. Umieść komponent na stronie lub w szablonie strony kolekcji CMS, aby każdy artykuł lub element CMS automatycznie otrzymał własny wątek.
3. Ustaw **Tenant ID** w panelu właściwości. Możesz znaleźć swój tutaj <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">here</a>.
4. Dodaj domenę swojej witryny do konta <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">here</a>.
5. Opublikuj.

Płótno w edytorze Framer wyświetla statyczny placeholder. Żywy widget działa w podglądzie i na opublikowanej stronie, więc tam należy sprawdzić swoją pracę.

### The Properties Panel

Wszystko jest konfigurowane w panelu właściwości:

- **Tenant ID**: Twój identyfikator najemcy FastComments.
- **Widget**: Comments lub Streaming Chat.
- **Thread**: Per Page, które używa ścieżki strony, lub Custom ID, które dodaje pole **Thread ID**.
- **Region**: US lub EU. EU przechowuje Twoje dane w UE.
- **Dark BG**: przełącza widget na jasny tekst, dla ciemnych sekcji.
- **Locale**: na przykład `de_de`.

### What You Get

Komentarze aktualizują się na żywo, bez odświeżania strony. Moderacja AI w pierwszym etapie zatrzymuje spam i nadużycia w krótkiej kolejce przeglądu. Nie ma reklam i nie sprzedajemy danych odbiorców. Plany zaczynają się od $0.99/miesiąc.

### Documentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">The Framer installation guide</a> opisuje konfigurację. Źródło komponentu jest otwarte na licencji MIT na <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Try It

Istnieje działający przykład na opublikowanej stronie Framer <a href="https://sociable-yucca-405238.framer.app/" target="_blank">live example</a>, jeśli chcesz zobaczyć go w działaniu przed instalacją czegokolwiek.

### In Conclusion

Jeśli Twoja strona jest zbudowana w Framer, dodaj komponent z Marketplace, ustaw swój Tenant ID i opublikuj. Jak zawsze, daj nam znać poniżej, jeśli napotkasz jakiekolwiek problemy.

Pozdrawiam!

{{/isPost}}

---