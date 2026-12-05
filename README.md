# ABT
Nonsense.
YouTube Playables üzerinde çalışan tek oyunculu Angry Birds için geliştirilmiş; **analitik yörünge çözücü**, **22 özgün karakter**, **canlı fizik/harita araçları**, **Adil Rekabet / Pro AI** kontrolü ve **Akıllı Tahta (dokunmatik + tam ekran)** desteği sunan tarayıcı içi mod menüsüdür.

> **Önemli Bağlam Notu:** Oyun `*.playables.usercontent.goog` alan adındaki ayrı bir `<iframe>` içinde çalışır. Tarayıcı güvenlik politikası (Same-Origin Policy) nedeniyle `top` (`youtube.com`) bağlamından oyunun içine erişilemez. Konsol ve Snippet yöntemlerinde bağlam olarak **`index.html (...playables.usercontent...)`** seçili olmalıdır.

---

### Yöntem 1: Geliştirici Konsolu (Tek Satır)

1. Oyun açıkken **`F12`** (veya `Ctrl + Shift + I`) ile Geliştirici Araçları'nı açın ve **Console** sekmesine geçin.
2. Konsolun sol üstündeki açılır menüden **`top`** yerine **`index.html (...playables.usercontent...)`** iframe'ini seçin.
3. Aşağıdaki komutu kopyalayıp konsola yapıştırın ve **`Enter`** tuşuna basın:

**jsDelivr CDN Yükleyicisi:**
```javascript
Object.assign(document.body.appendChild(document.createElement("script")), { src: "https://cdn.jsdelivr.net/gh/s0rp/ABT@main/main.js?t=" + Date.now() });
```

**Raw GitHub Yükleyicisi (güncellemeleri anlık çekmek için):**
```javascript
fetch("https://raw.githubusercontent.com/s0rp/ABT/main/main.js?t=" + Date.now()).then(r => r.text()).then(c => (0, eval)(c));
```

> **CDN Önbellek Yenileme:** `main.js` dosyasını güncelledikten hemen sonra jsDelivr önbelleğini temizlemek için şu adresi tarayıcıda açabilirsiniz:  
> `https://purge.jsdelivr.net/gh/s0rp/ABT@main/main.js`

---

### Yöntem 2: Chrome DevTools Snippet (Doğrudan Iframe'de Başlatma)

Snippet kaydettiğinizde kodu her seferinde yapıştırmanız gerekmez; ancak `top` yerine oyun iframe'inde çalışması için alt çekmeceden bağlam seçmeniz gerekir:

1. **`F12`** ile DevTools'u açın ve üstten **`Sources`** sekmesine geçin.
2. Sol panelde **`Page`** sekmesinin yanındaki **`Snippets`** bölümünü açın *(görünmüyorsa `>>` simgesine tıklayın)*.
3. **`+ New snippet`** butonuna tıklayın ve adını örneğin `ABT` yapın.
4. Sağdaki editöre aşağıdaki yükleyici kodu *(veya CSP engeli varsa doğrudan `main.js` dosyasının tamamını)* yapıştırıp **`Ctrl + S`** ile kaydedin:

```javascript
Object.assign(document.body.appendChild(document.createElement("script")), { src: "https://cdn.jsdelivr.net/gh/s0rp/ABT@main/main.js?t=" + Date.now() });
```

5. **IFrame'i Seçme (`top` yerine oyun iframe'i):** **`Sources`** sekmesindeyken klavyeden **`Esc`** tuşuna basıp alt kısımda **Console çekmecesini** açın.
6. Alt çekmecedeki **`top`** yazan açılır menüye tıklayıp **`index.html (...playables.usercontent...)`** seçeneğini işaretleyin.
7. Snippet editörüne tıklayıp **`Ctrl + Enter`** tuşlarına basın (veya sağ alttaki **Run `▶`** butonuna tıklayın). Snippet artık doğrudan oyun iframe'inin içinde çalışacaktır.

---

### Yöntem 3: Tampermonkey / Violentmonkey (Hiçbir Şey Seçmeden Otomatik Başlatma)

Eğer her seferinde `top` yerine iframe seçmek istemiyorsanız ve sayfa CSP kısıtlamalarına takılmadan oyun açıldığı anda modun **kendiliğinden doğrudan oyun iframe'inde başlamasını** istiyorsanız bir Userscript yöneticisi kullanabilirsiniz:

1. Tarayıcıya **Tampermonkey** veya **Violentmonkey** eklentisini kurun.
2. Eklenti menüsünden **Yeni Betik Oluştur** deyin ve aşağıdaki kodu yapıştırıp kaydedin:

```javascript
// ==UserScript==
// @name         AB Tactical Suite
// @namespace    https://github.com/s0rp/ABT
// @version      10.0
// @description  Tactical Aim, Custom Characters, Physics & Smartboard Suite
// @match        *://*.playables.usercontent.goog/*
// @grant        none
// ==/UserScript==

(() => {
    const s = document.createElement("script");
    s.src = "https://cdn.jsdelivr.net/gh/s0rp/ABT@main/main.js?t=" + Date.now();
    document.body.appendChild(s);
})();
```

> `@match *://*.playables.usercontent.goog/*` satırı sayesinde betik doğrudan oyun iframe'i içinde tetiklenir; `top` sekmesine müdahale etmez ve manuel seçim gerektirmez.

---

## Özellik Özeti

- **Varsayılan Güvenli Başlangıç:** Özel karakterler, nişan çizgisi, çözücü, ESP ve telekinezi ilk açılışta **kapalı** gelir. Değiştirilen tüm ayarlar `localStorage` üzerine kaydedilir ve sonraki açılışlarda otomatik yüklenir.
- **Nişan & Analitik Çözücü:**
  - **4 Strateji:** *Dar Geçiş (5 ışınlı sıfır temas taraması)*, *Güvenli Mod*, *Sekme & Zincir (yüzey normaliyle 2 aşamalı sekme, kırma ve TNT zinciri)*, *Yörünge Güdümlü*.
  - Canlı tam boy yörünge çizgisi, patlama yarıçapı önizlemesi, Matilda bırakma noktası ve havada otomatik yetenek tetikleme.
  - Ölü ve dost (mavi) domuzları kesin olarak hedef dışı bırakır.
- **22 Özgün Karakter:**
  - Her karakterin kendi vektör çizimi, deste kartı, özel uçuş fiziği, parçacık efekti ve YouTube Playables ses durumuyla senkronlu WebAudio sesi bulunur.
  - Özel karakter aktifken arkadaki orijinal kuş görseli ve orijinal yeteneği tamamen devre dışı bırakılır.
- **Sınırsız Canlı Güçler & Harita Araçları (Reload Gerektirmez):**
  - *Telekinezi (Tut & Fırlat)*, *Domuz Takası (resmi animasyonlu)*, *Kara Delik*, *Yörünge Lazeri*, *TNT Şok Patlaması*, *Buz / Taş / Tahta Dönüşümü*, *Ters Yerçekimi*, *Mavi Kalkan*, *Taraf Değiştir*.
- **AI & Adil Rekabet:**
  - **Adil Rekabet:** AI'a maç başına 3 power-up bütçesi tanır ve nerfleri kaldırır.
  - **AI Pro Nişan:** AI atışlarına akıllı yönelim sağlar.
  - İsteğe bağlı manuel AI güç limiti, kalkan silme, TNT iptali ve dost domuz koruması.
- **Akıllı Tahta & Tam Ekran Desteği:**
  - Dokunmatik ekranları otomatik algılar; başlıkta ve küçültülmüş çubuktaki **Akıllı Tahta** butonuyla büyük dokunmatik düzeni ve projektör kontrastını tek dokunuşta açar.
  - Oyun tam ekrana alındığında arayüz ve küçültülmüş kontrol çubuğu otomatik olarak tam ekran katmanına taşınır.
- **Ödül & Kayıt Yönetimi:**
  - Sayfa yenilemesi gerektirmeden Terence süresi, Günlük Ödül günü, Mighty Scope, rütbe (1–10) ve Power-Up slotlarını arka planda kaydeder ve korur.

---

## Kısayollar

| Tuş / Eylem | İşlev |
| :--- | :--- |
| **`F2`** veya **`Insert`** | Kontrol panelini küçült / aç |
| **`F`** | Seçili hedefe otomatik atış yap |
| **`Space`** | Uçuş halindeki kuşa ek hava itkisi ver |
| **Sağ Tık Sürükle** | Haritadaki blok veya domuzları tut ve fırlat *(Telekinezi açıkken)* |
| **`ESC`** veya **Sağ Tık** | Aktif harita aracını iptal et |
