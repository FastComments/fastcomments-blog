[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments hat jetzt eine dedizierte Framer-Komponente[/postlink]

{{#unless isPost}}
FastComments ist jetzt eine kostenlose Komponente im Framer Marketplace. Ziehen Sie sie auf eine Seite oder ein CMS‑Template, geben Sie Ihre Tenant ID im Eigenschaften‑Panel ein und veröffentlichen Sie. Die Komponente passt ihre Größe dem Kommentar‑Thread an und es muss kein Code eingefügt werden.
{{/unless}}

{{#isPost}}

### Was ist neu

FastComments bietet jetzt eine native Framer‑Code‑Komponente zum Hinzufügen von Kommentaren zu einer Framer‑Seite. Sie heißt `FastComments` und ist als kostenlose Komponente im <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a> gelistet. Sie fügen sie Ihrem Projekt hinzu, ziehen sie auf eine Seite und konfigurieren sie im Eigenschaften‑Panel. Kein Code nötig.

Davor bedeutete die Installation von FastComments auf einer Framer‑Seite das Einfügen eines HTML‑Snippets in einen Embed‑Block. Der Embed‑Block von Framer hat eine feste Höhe und passt sich nicht automatisch an, weshalb unser alter Leitfaden das Streaming‑Chat‑Widget empfahl, da dieses ebenfalls eine feste Höhe hat. Die Komponente passt ihre Größe stattdessen dem Kommentar‑Thread an.

### Erste Schritte

1. Öffnen Sie <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments im Framer Marketplace</a> und fügen Sie sie Ihrem Projekt hinzu. Sie können auch die Komponenten‑URL kopieren und auf die Leinwand einfügen.  
2. Ziehen Sie die Komponente auf eine Seite oder auf ein CMS‑Collection‑Page‑Template, sodass jeder Artikel oder CMS‑Eintrag automatisch seinen eigenen Thread erhält.  
3. Setzen Sie **Tenant ID** im Eigenschaften‑Panel. Ihre finden Sie <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">hier</a>.  
4. Fügen Sie die Domain Ihrer Seite Ihrem Konto <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">hier</a> hinzu.  
5. Veröffentlichen.

Die Leinwand im Framer‑Editor zeigt einen statischen Platzhalter. Das Live‑Widget läuft in der Vorschau und auf der veröffentlichten Seite, dort sollten Sie Ihre Arbeit prüfen.

### Das Eigenschaften‑Panel

Alles wird über das Eigenschaften‑Panel eingestellt:

- **Tenant ID**: Ihre FastComments‑Tenant‑ID.  
- **Widget**: Comments oder Streaming Chat.  
- **Thread**: Per Page (verwendet den Seitenpfad) oder Custom ID (fügt ein Feld **Thread ID** hinzu).  
- **Region**: US oder EU. EU speichert Ihre Daten in der EU.  
- **Dark BG**: schaltet das Widget auf helle Schrift für dunkle Bereiche.  
- **Locale**: zum Beispiel `de_de`.

### Was Sie erhalten

Kommentare werden live aktualisiert, ohne die Seite neu zu laden. KI‑gestützte Erst‑Moderation hält Spam und Missbrauch in einer kurzen Prüfungswarteschlange zurück. Es gibt keine Werbung und wir verkaufen keine Nutzerdaten. Die Preise beginnen bei 0,99 $/Monat.

### Dokumentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Der Framer‑Installationsleitfaden</a> deckt die Einrichtung ab. Der Quellcode der Komponente ist unter der MIT‑Lizenz auf <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a> verfügbar.

### Probieren Sie es aus

Es gibt ein <a href="https://sociable-yucca-405238.framer.app/" target="_blank">Live‑Beispiel</a> auf einer veröffentlichten Framer‑Seite, falls Sie es vor der Installation sehen möchten.

### Fazit

Wenn Ihre Seite mit Framer gebaut ist, fügen Sie die Komponente aus dem Marketplace hinzu, setzen Sie Ihre Tenant ID und veröffentlichen Sie. Wie immer lassen Sie uns unten wissen, falls Sie auf Probleme stoßen.

Viele Grüße!

{{/isPost}}