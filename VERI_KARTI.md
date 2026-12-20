# Veri Kartı: KADES Google Play Kullanıcı Yorumları

| Alan | Değer |
|---|---|
| **Kaynak** | Google Play herkese açık kullanıcı yorumları (ana kaynak). App Store herkese açık RSS akışı da denendi, ancak yorum dönmedi. |
| **Uygulama** | KADES: Emniyet Genel Müdürlüğü Kadın Acil Destek Uygulaması (`tr.gov.egm.kades`) |
| **Toplama yöntemi** | `google-play-scraper` Python kütüphanesi. Resmî bir API değildir; yalnızca herkese açık yorumları okur. İstekler arasında 1–2,5 saniye beklendi, hata durumunda 3 kez yeniden denendi. |
| **Dil / ülke** | Türkçe (`lang='tr'`), Türkiye (`country='tr'`) |
| **Toplama tarihi** | 19 Aralık 2026 |
| **Kayıt sayısı** | 4.372 yorum (Google Play: 4.372, App Store: 0) |
| **Tarih aralığı** | 24 Mart 2018 – 16 Aralık 2026 |
| **Alanlar** | `kayit_id` (SHA-256 özeti), kaynak, uygulama, metin, puan (1–5), tarih, faydali_oy, surum, gelistirici_cevabi_var, cevap_tarihi, dil, karakter ve kelime sayısı |
| **Toplanmayanlar** | Kullanıcı adı, profil fotoğrafı, cihaz bilgisi |
| **Yıldız dağılımı** | ★★★★★ %57,2 · ★★★★ %4,8 · ★★★ %5,4 · ★★ %4,3 · ★ %28,3 |
| **Geliştirici yanıtı** | Hiçbir yoruma geliştirici yanıtı verilmemiş |

## Veri hunisi
| Adım | Kalan yorum |
|---|---|
| Ham veri | 4.372 |
| Temizlik sonrası boş kalanlar çıkarıldı | 4.372 |
| Yabancı dildeki yorumlar çıkarıldı (6) | 4.366 |
| 5 kelime ve üzeri birebir kopyalar çıkarıldı (10) | **4.356** → duygu analizi |
| 3 kelimeden kısa yorumlar hariç | **3.934** → konu modelleme |
| İkili duygu etiketi (3 yıldızlılar hariç) | 4.121 → BERTurk eğitimi ve değerlendirmesi |

## Bilinen sınırlılıklar
- **Temsil:** Yorum yazanlar tüm kullanıcıları temsil etmez; memnuniyetsiz kullanıcılar daha çok yorum yazar.
- **Kapsam:** Google Play tüm yorumları göstermeyebilir. App Store yorumları alınamadığı için yalnızca Android kullanıcıları temsil ediliyor.
- **Zayıf etiket:** Duygu etiketleri yıldızlardan türetildi. Hata analizi, şikâyet yazıp 5 yıldız veren kullanıcılar olduğunu gösterdi.
- **Zaman:** Yorumların büyük kısmı 2020 sonu ile 2021 başında yoğunlaşıyor (en yoğun ay: Mart 2021, 576 yorum).

## Etik notlar
- Yorumlar şiddet deneyimleri gibi **hassas kişisel içerikler** barındırabilir.
- Kullanıcı adı ve profil bilgisi toplanmadı. Yorum kimlikleri SHA-256 ile özetlendi. Metinlerdeki telefon numaraları maskelendi.
- **Ham yorum metinleri herkese açık paylaşılmamıştır.** Kaggle veri seti Private tutulmuştur; GitHub'da yalnızca metin içermeyen toplu sonuçlar vardır.
- Kişiyi tanıtabilecek yorum alıntıları raporlarda kullanılmamıştır.
- Veri, 6698 sayılı KVKK'ya uygun olarak kişisel veri içermeyecek şekilde işlenmiştir. Kamuya açık olması, verinin kişisel veri olmadığı anlamına gelmez.

## Kullanım ve atıf
Yorumların telif ve kullanım hakları yazarlarına ve Google Play'e aittir. Veri yalnızca eğitim ve araştırma amacıyla analiz edilmiştir.
