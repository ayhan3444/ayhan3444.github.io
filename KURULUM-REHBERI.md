# Nook Barista: Google Play'e yükleme rehberi

Bu paketin içinde oyunun telefona uygulama olarak kurulabilen hâli, gizlilik politikası ve Google Play mağaza sayfası için gereken her şey var. Aşağıdaki adımları sırayla izleyin.

## Paketin içi
| Dosya / klasör | Ne işe yarıyor |
|---|---|
| `index.html` | Oyunun kendisi |
| `manifest.webmanifest` | Telefona "bu bir uygulama" diyen ayar dosyası (isim, simge, renkler) |
| `sw.js` | Oyunun internetsiz de çalışmasını sağlıyor |
| `privacy.html` | Gizlilik politikası (Google zorunlu tutuyor) |
| `icons/` | Uygulama simgeleri |
| `store/` | Mağaza görselleri, ekran görüntüleri ve açıklama metinleri (`store-listing.md`) |

---

## 1. Oyunu internete koyun (yaklaşık 5 dakika, ücretsiz)
En kolay yol **Netlify Drop**:
1. https://app.netlify.com/drop adresine gidin ve ücretsiz bir hesap açın.
2. Zip'i açın. Çıkan **nook-barista-app** klasörünü sayfadaki kutuya sürükleyip bırakın.
3. Birkaç saniye içinde oyununuzun adresi çıkar, örneğin `https://nook-barista.netlify.app`. Site ayarlarından adı değiştirebilirsiniz.
4. Adresi telefonda açıp oyunun çalıştığını kontrol edin.

İleride kafenin domainini aldığınızda bunu Netlify'a bağlayabilirsiniz, örneğin `game.thenookcafe.co.uk`.

## 2. Android dosyasını oluşturun (PWABuilder, ücretsiz)
1. https://www.pwabuilder.com adresine gidin.
2. Oyunun adresini yapıştırıp **Start** deyin. Site paketi kontrol eder, simge ve ayarlar hazır olduğu için yeşil görünmesi gerekir.
3. **Package for stores**, sonra **Android**, sonra **Generate Package**.
4. Açılan ayarlarda:
   - **Package ID:** `uk.co.thenookcafe.barista`. Bu sonradan değiştirilemez, dikkatli seçin.
   - **App name:** Nook Barista
   - **Signing key:** "Create new" seçili kalsın.
5. İndirdiğiniz zip'in içinde şunlar olacak:
   - `.aab` dosyası: Google Play'e yükleyeceğiniz dosya bu.
   - `signing.keystore` ve `signing-key-info.txt`: **ÇOK ÖNEMLİ.** Bunları güvenli bir yerde (örneğin Google Drive'da ve bir USB bellekte) saklayın. Kaybederseniz oyuna bir daha güncelleme yükleyemezsiniz.
   - `assetlinks.json`: bir sonraki adımda kullanılacak.

## 3. Tarayıcı çubuğunu kaldırın
Bu adım atlanırsa oyunun üstünde bir adres çubuğu görünür.
1. Oyun klasörünüzün içinde `.well-known` adında yeni bir klasör açın. Adın başında nokta var. Mac'te noktalı klasörler gizli görünebilir, Cmd + Shift + . tuşlarıyla görünür yapabilirsiniz.
2. PWABuilder'dan gelen `assetlinks.json` dosyasını bu klasöre koyun.
3. Klasörü Netlify'a tekrar sürükleyip bırakın: Site ayarları → Deploys → bu klasörü yeniden yükle.

## 4. Google Play Console
1. https://play.google.com/console adresinde geliştirici hesabı açın. Ücret 25 dolar, tek seferlik. Kimlik doğrulaması isteniyor.
2. **Create app** deyin. Bilgiler `store/store-listing.md` içinde hazır, kopyalayıp yapıştırın.
3. Görselleri `store/` klasöründen yükleyin: simge, tanıtım görseli ve ekran görüntüleri.
4. **Privacy policy** kutusuna: `oyun-adresiniz/privacy.html`
5. Data safety, içerik derecelendirmesi ve hedef kitle sorularının cevapları da `store-listing.md` içinde.

## 5. Kapalı test (kişisel hesaplar için zorunlu)
- **Testing → Closed testing** bölümünde bir test oluşturun ve `.aab` dosyasını yükleyin.
- En az **12 kişinin** Gmail adresini ekleyin. Her biri gelen davet linkinden teste katılıp oyunu telefonuna kursun.
- Bu 12 kişi **14 gün boyunca kesintisiz** testte kalmalı. Biri çıkarsa süre baştan başlayabilir, o yüzden 15–20 kişi eklemek daha güvenli.
- Kafe için fikir: "Nook Barista test ekibine katıl, 14 gün oyna, bir kahve bizden!"
- 14 gün dolunca **Apply for production** deyin. Google birkaç gün içinde inceler.

## 6. Yayın
Onay gelince oyun Google Play'de herkese açılır. Sonra kafede küçük bir QR kodlu kartla tanıtabilirsiniz: "En yüksek skoru göster, kahven %10 indirimli!"

---

### Oyunda değişiklik yapmak isterseniz
Oyunu değiştirdiğinizde (yeni karakter, yeni içecek gibi) yapmanız gereken tek şey yeni dosyaları Netlify'a tekrar yüklemek. Uygulama internete bağlandığında güncellenmiş oyunu otomatik olarak alır. Google Play'e yeni dosya yüklemeniz yalnızca simge ya da isim değişirse gerekir.

**Not:** `sw.js` dosyasının ilk satırlarındaki `nook-barista-v1` yazısını her büyük güncellemede `v2`, `v3` diye artırırsanız, telefonlardaki eski kopya daha hızlı yenilenir.
