[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments Artık Ayrı Bir Framer Bileşenine Sahip[/postlink]

{{#unless isPost}}
FastComments artık Framer Marketplace'te ücretsiz bir bileşen. Bir sayfaya veya bir CMS şablonuna sürükleyin, özellikler panelinde Tenant ID'nizi ayarlayın ve yayınlayın. Bileşen yorum dizisine göre boyutlanır ve yapıştırılacak bir kod yok.
{{/unless}}

{{#isPost}}

### Yenilikler

FastComments artık Framer sitesine yorum eklemek için yerel bir Framer kod bileşenine sahip. `FastComments` olarak adlandırılıyor ve <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>'te ücretsiz bir bileşen olarak listeleniyor. Bileşeni projenize ekleyin, bir sayfaya sürükleyin ve özellikler panelinden yapılandırın. Kod gerekmez.

Bundan önce, FastComments'ı bir Framer sitesine kurmak, bir HTML snippet'ini Embed bloğuna yapıştırmak anlamına geliyordu. Framer'ın Embed bloğu sabit bir yüksekliğe sahiptir ve otomatik yeniden boyutlandırma yapmaz; bu yüzden eski rehberimiz, sabit yüksekliğe sahip olduğu için Streaming Chat widget'ını öneriyordu. Bileşen ise yorum dizisine göre boyutlanır.

### Başlarken

1. <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments</a>ı Framer Marketplace'te açın ve projenize ekleyin. Ayrıca bileşenin URL'sini kopyalayıp kanvasa yapıştırabilirsiniz.
2. Bileşeni bir sayfaya veya bir CMS koleksiyon sayfa şablonuna sürükleyin; böylece her makale veya CMS öğesi otomatik olarak kendi dizisine sahip olur.
3. Özellikler panelinde **Tenant ID**'yi ayarlayın. Kendi Tenant ID'nizi <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">burada</a> bulabilirsiniz.
4. Site domaininizi hesabınıza <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">buradan</a> ekleyin.
5. Yayınlayın.

Framer editöründeki kanvas statik bir yer tutucu gösterir. Canlı widget Önizleme'de ve yayınlanmış sitede çalışır; bu yüzden çalışmanızı burada kontrol edin.

### Özellikler Paneli

Her şey özellikler panelinden ayarlanır:

- **Tenant ID**: FastComments tenant ID'niz.
- **Widget**: Yorumlar veya Streaming Chat.
- **Thread**: Sayfa Başına, sayfa yolunu kullanır; ya da Özel ID, **Thread ID** alanı ekler.
- **Region**: US veya EU. EU, verilerinizi AB içinde depolar.
- **Dark BG**: Koyu bölümler için widget'ı açık metne çevirir.
- **Locale**: örneğin `de_de`.

### Neler Alırsınız

Yorumlar sayfa yenilenmeden canlı olarak güncellenir. AI ilk aşama moderasyonu, spam ve kötüye kullanımı kısa bir inceleme kuyruğunda tutar. Reklam yoktur ve izleyici verilerini satmayız. Planlar $0.99/ay'dan başlar.

### Dokümantasyon

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer kurulum rehberi</a>
kurulumu kapsar. Bileşen kaynağı MIT lisansı altında <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>'da açıktır.

### Deneyin

Yayınlanmış bir Framer sitesinde <a href="https://sociable-yucca-405238.framer.app/" target="_blank">canlı bir örnek</a> var; bir şey kurmadan önce çalıştığını görmek isterseniz.

### Sonuç

Siteniz Framer ile inşa edilmişse, Marketplace'ten bileşeni ekleyin, Tenant ID'nizi ayarlayın ve yayınlayın. Her zaman olduğu gibi, bir sorunla karşılaşırsanız aşağıda bize bildirin.

İyi çalışmalar!

{{/isPost}}

---