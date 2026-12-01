# Staj ve İş İlanı Panosu

**Hazırlayan:** Saleh Huseynov  
**Canlı Site (GitHub Pages):** https://salehhuseynov1-ux.github.io/webtek-ilan-panosu/

## Adımlarda Yapılanlar

- **Adım 0:** `webtek-ilan-panosu` deposu oluşturuldu, başlangıç `index.html` dosyası gönderildi ve GitHub Pages üzerinden yayınlandı.
- **Adım 1:** Sayfanın iskeleti `header`, `nav`, iki `section` içeren `main` ve `footer` anlamsal HTML5 etiketleriyle kuruldu.
- **Adım 2:** Başvuru formu (`#basvuru`) HTML5 doğrulama kurallarıyla (`required`, `email`, `url`, `pattern`) eklendi ve `form.js` ile sayfa yenilenmeden gönderim mesajı gösterildi.
- **Adım 3:** `stil.css` dosyasında `:root` altında kişisel `--ton` değişkeni (`191`) tanımlandı ve tüm sayfa teması bu tondan türetildi.
- **Adım 4:** `#ilanlar` listesi CSS Grid (`auto-fit` / `minmax`) kullanılarak mobil ve geniş ekranlara duyarlı hâle getirildi.
- **Adım 5:** `ilanlar.json` ve `app.js` eklendi; `fetch` ile veri çekilip 404/JSON hata durumları yönetildi ve 9 ile 10 numaralı iki yeni ilan eklendi.
- **Adım 6:** Alan süzgeci (`#alan`) ve metin arama (`#arama`) eklenerek pozisyon/firma adına göre anlık filtreleme sağlandı.
- **Adım 7:** Kartlara `.basvur` düğmesi ve başlık yanına `#liste-sayisi` sayacı eklendi; seçimler `localStorage` üzerinde `basvuracaklarim` anahtarıyla kalıcı tutuldu.
- **Adım 8:** Veri çekme işlevi `veri.js` ES modülüne ayrıldı ve `app.js` içinden `import` edilerek `type="module"` ile bağlandı.

## Yapay Zekâ Kullanımı

Adımların yönlendirilmesi, istenen yapıların örneklenmesi, kod kontrolleri ve `README.md` taslağının hazırlanması aşamalarında yapay zekâ desteğinden yararlandım; yazılan kodları yerel ortamda inceleyip test ederek uyguladım.