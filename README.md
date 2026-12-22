# 📱 Bir Tıkla Yardım: KADES Kullanıcı Deneyimi Analizi

**Metin madenciliği ile 4.372 gerçek kullanıcı yorumundan "kullanıcıları yardım çağrısı yapmaktan alıkoyan engeller" çıkarıldı.**

KADES (Kadın Acil Destek Uygulaması), Emniyet Genel Müdürlüğü'nün şiddet riski altındaki kadınların tek tuşla polise ulaşabilmesi için geliştirdiği mobil uygulamadır. Bu projede uygulamanın Google Play'deki **gerçek ve herkese açık** kullanıcı yorumları **duygu analizi** ve **konu modelleme** ile incelendi.

![Öncelik Matrisi](figures/oncelik_matrisi.png)

## TL;DR: Üç bulgu
1. **Olumsuz yorumların üçte ikisi (%66) acil durum anıyla değil, uygulamaya kayıt olamamakla ilgili.** "Kimlik bilgileri doğrulanamıyor" konusundaki yorumların %95'i, "SMS doğrulama kodu gelmiyor" konusundakilerin %68'i olumsuz.
2. **Bazı gruplar daha kayıt aşamasında dışarıda kalıyor.** Yabancı uyruklu kadınlar (%86 olumsuz), Kürtçe dil seçeneği isteyenler (%80) ve 18 yaş altındakiler bu grupta.
3. **Yıldızlar her zaman metinle örtüşmüyor.** BERTurk modelinin "en emin olduğu" 20 hata incelendiğinde 9'unda aslında modelin haklı olduğu görüldü; kullanıcı şikâyet yazıp 5 yıldız vermişti (ör. "Sms gelmiyor" → ★★★★★). Bu kullanıcılar uygulamanın amacını destekliyor ama onu çalıştıramıyor.

## İş sorusu
> KADES kullanıcılarını yardım çağrısı yapmaktan alıkoyan teknik ve deneyimsel engeller neler ve bu engeller zaman içinde nasıl değişti?

## Veri
| | |
|---|---|
| **Kaynak** | Google Play herkese açık kullanıcı yorumları (`google-play-scraper`) |
| **Uygulama** | KADES (`tr.gov.egm.kades`, Emniyet Genel Müdürlüğü) |
| **Toplama tarihi** | 19 Aralık 2026 |
| **Kapsam** | 4.372 yorum, Mart 2018 – Aralık 2026 |
| **Alanlar** | yorum metni, yıldız (1–5), tarih, uygulama sürümü, faydalı oy sayısı |
| **Toplanmayan** | kullanıcı adı, profil fotoğrafı (yorum kimliği SHA-256 ile özetlendi) |

**Veri hunisi:** 4.372 ham yorum → 6 yabancı dildeki yorum çıkarıldı → 10 kopya yorum çıkarıldı → **4.356** (duygu analizi) → 3 kelimeden kısa olanlar hariç **3.934** (konu modelleme).

**Yıldız dağılımı kutuplaşmış:** %57 ★★★★★, %28 ★.

> 🔒 **Etik ve KVKK:** Yorumlar şiddet deneyimleri gibi hassas içerikler barındırabilir. Bu yüzden **ham yorum metinleri bu repoda paylaşılmamıştır**; yalnızca toplu sonuçlar ve metin içermeyen tablolar paylaşılmıştır. Analizin amacı uygulamanın kullanılabilirliğini iyileştirmeye yönelik içgörü üretmektir; tek tek kişiler hakkında çıkarım yapılmamıştır.

## Yöntem
```mermaid
flowchart LR
  A[01 · Veri toplama<br/>Google Play] --> B[02 · Temizlik<br/>Türkçe ön işleme, dil filtresi]
  B --> C[03 · Duygu analizi<br/>5 yöntem karşılaştırması]
  B --> D[04 · Konu modelleme<br/>LDA + BERTopic + etiketleme]
  C --> E[05 · Birleşik içgörü<br/>konu × duygu, öncelik matrisi]
  D --> E
```

**Ön işleme (02):**
- Türkçeye özgü küçük harf dönüşümü (`I→ı`, `İ→i`).
- Telefon numaralarının maskelenmesi.
- Transformer modeller için hafif temizlenmiş, klasik modeller için stopword'leri atılmış iki ayrı metin sütunu.
- Dil filtresi `langdetect` + Türkçe ipucu kuralları ile yapıldı. İlk denemede büyük harfli Türkçe yorumların yabancı dil sanıldığı fark edilip düzeltildi.

**Duygu analizi (03):**
- Etiketler yıldızlardan türetildi (1–2 → negatif, 4–5 → pozitif; zayıf etiket).
- Veri 70/15/15 bölündü (eğitim / doğrulama / test, stratified). Model seçimi doğrulama setine göre yapıldı, test setine en sona kadar dokunulmadı.

**Konu modelleme (04):**
- LDA taban çizgisi olarak kullanıldı.
- Ana model BERTopic: çok dilli embedding, UMAP, HDBSCAN ve KeyBERTInspired temsilleri.
- 20 konu bulundu; aykırı (−1) oranı %5,8.
- Konular Claude (LLM) ile insanın anlayacağı adlarla etiketlendi ve temsilî yorumlarla karşılaştırılarak kontrol edildi.
- Ayrıca mDeBERTa zero-shot sınıflandırma ile karşılaştırıldı.

## Sonuçlar
### Duygu analizi (test seti, 619 yorum, negatif / pozitif)
| Model | Macro-F1 | Accuracy |
|---|---|---|
| Taban çizgisi (hep "pozitif") | 0,396 | 0,654 |
| Sözlük tabanlı | 0,736 | 0,774 |
| TF-IDF + Lojistik Regresyon | 0,821 | 0,834 |
| TF-IDF + LinearSVC | 0,825 | 0,837 |
| **BERTurk ince ayarı** | **0,847** | **0,859** |

- BERTurk, olumsuz yorumların **%83'ünü** yakalıyor (recall 0,832).
- "Olumsuz" dediği yorumların **%78'i** gerçekten olumsuz (precision 0,777).
- **3 sınıflı denemede** (nötr dahil) BERTurk bile zorlandı: macro-F1 0,537, TF-IDF modeli 0,577. "3 yıldız = nötr" etiketi çok gürültülü ve az örnekli (%5). Bu yüzden ana analizde ikili etiket kullanıldı.

![Ayırt edici kelimeler](figures/ayirt_edici_kelimeler.png)

### Konular ve olumsuzluk oranları
![Konu bazında olumsuzluk](figures/konu_olumsuz_orani.png)

| Üst tema | Yorum | Olumsuz oranı | Tüm olumsuzlar içindeki payı |
|---|---|---|---|
| **Kayıt ve erişim engelleri** (SMS, kimlik, kayıt, internet, hata, yabancı uyruklular) | 1.303 | **%74** | **%66** |
| Kapsam ve erişilebilirlik (yalnızca kadınlar, 18 yaş altı, Kürtçe, acil anda kullanım) | 986 | %34 | %23 |
| Olumlu deneyim ve destek (övgü, teşekkür, güvende hissetme, hızlı polis müdahalesi) | 844 | %12 | %7 |
| Toplumsal bağlam (uygulamaya ihtiyaç duyulmasına tepki, "umarım kullanmam") | 354 | %14 | %3 |

*Olumsuzluk oranları BERTurk tahminlerine dayanır. Birleşik analizde 3.487 yorum vardır: konusu belli olan ve 3 yıldız olmayan yorumlar.*

![Tema dağılımı](figures/tema_dagilimi.png)

#### Konu atamalarının doğrulanması
Konulardan orantılı seçilen **149 yorum**, modelin verdiği konu gizlenerek (kör) yeniden etiketlendi. Etiketlemeyi bir insan değil **Claude (LLM)** yaptı; yani bu bir *LLM ile bağımsız doğrulama*, insan doğrulaması değil.

| Düzey | Uyum |
|---|---|
| 20 konunun tam eşleşmesi | **%49** (138 yorumdan 68'i; 11 "konusuz" yorum hariç) |
| 4 üst tema düzeyinde | **%71** (138 yorumdan 98'i) |
| "Kayıt ve erişim engelleri" teması | kesinlik **%81**, duyarlılık **%88** |

Ana bulgunun dayandığı kayıt teması güvenilir. İnce konu ayrımları ise zayıf. En sık karışıklıklar "Kapsam: sadece kadınlar" konusuna atanmış genel övgüler (8 yorum) ile "SMS kodu gelmiyor" konusuna atanmış genel kayıt sorunları ve "umarım kullanmam" yorumları (5'er yorum). Bu nedenle sonuçlar konu düzeyinde değil, **tema düzeyinde** yorumlanmalı.

### Zaman içinde
![Aylık trend](figures/aylik_trend.png)

- Yorum hacmi **Kasım 2020 – Nisan 2021** arasında zirve yaptı. En yoğun ay Mart 2021: tek ayda 576 yorum.
- Yorum sıçraması yaşanan 12 ayın 9'unda "SMS doğrulama kodu gelmiyor" ya da "Kimlik bilgileri doğrulanamıyor" en sık üç konu arasında. Kayıt sorunları 2018'den bugüne çözülmemiş görünüyor.

## Öneriler
*Öneriler kullanıcı yorumlarındaki örüntülerden türetilmiştir. Nedensellik değil, ilişki gösterirler.*

| Öncelik | Bulgu | Öneri |
|---|---|---|
| 1 | Kimlik doğrulama hatası (351 yorum, %95 olumsuz) | Hata mesajını somutlaştırmak ("doğum tarihi eşleşmedi" gibi); e-Devlet ile giriş gibi alternatif doğrulama yolu |
| 2 | SMS kodu gelmiyor (548 yorum, %68 olumsuz) | Kodu yeniden gönderme ve sesli arama ile doğrulama seçeneği; SMS durumunu kullanıcıya göstermek |
| 3 | Yabancı uyruklular ve dil (63 yorum, %80 ve üzeri olumsuz) | Yabancı kimlik numarası / Mavi Kart doğrulamasının desteklenmesi; dil seçeneklerinin genişletilmesinin değerlendirilmesi |
| 4 | Acil anda kullanım zorluğu (88 yorum) | Kayıtlı kullanıcının acil durumda yeniden bilgi girmeden tek tuşla çağrı yapabilmesi |

## Sınırlılıklar
- Yorum yazanlar tüm kullanıcıları temsil etmez; memnuniyetsiz kullanıcılar daha çok yorum yazar.
- Duygu etiketleri yıldızlardan türetildi (zayıf etiket). Hata analizi bu etiketlerin gürültülü olduğunu gösterdi.
- Konular denetimsiz bir modelden geldi. Claude ile yapılan kör doğrulamada konu düzeyinde uyum %49, tema düzeyinde %71 çıktı; bulgular tema düzeyinde daha güvenilir. Bu doğrulama bir insan tarafından değil bir dil modeli tarafından yapıldı.
- Uygulamanın geliştiricisi yorumlara hiç yanıt vermediği için sorunların çözülüp çözülmediği yorumlardan izlenemiyor.

## Nasıl çalıştırılır (Kaggle)
1. `01_veri_toplama.ipynb`: **Internet: On** → Run All → `raw_data.csv`.
2. `raw_data.csv`'yi **Private** bir Kaggle veri seti olarak yükleyin. Notebook'ları sırayla çalıştırın ve her birinin çıktısını sonrakine **Add Input** ile bağlayın.
3. 03 ve 04 için **GPU T4 x2** gerekir.
4. Her notebook'ta `ORNEK_GOSTER` ve `METIN_KAYDET` ayarları `False` yapılarak yorum metni gizlenebilir.

## Repo yapısı
```
VERI_KARTI.md  verinin kaynağı, toplama yöntemi, hunisi, sınırlılıkları ve etik notlar
notebooks/   01–05 arası Kaggle notebook'ları
figures/     grafikler (öncelik matrisi, trendler, konu olumsuzluğu…)
sonuclar/    metin içermeyen sonuç tabloları (model karşılaştırması, konu × duygu, temalar)
```

## Kullanılan araçlar
Python · pandas · scikit-learn · Hugging Face Transformers (BERTurk: `dbmdz/bert-base-turkish-cased`) · BERTopic · sentence-transformers · UMAP · HDBSCAN · gensim · mDeBERTa zero-shot · Kaggle · Claude (kod yazımı ve konu etiketleme)

---
*Veri Madenciliği dersi, metin madenciliği uygulaması.*

## 📜 Lisans
- **Kod:** MIT (bkz. `LICENSE`)
- **Sonuç tabloları ve grafikler:** CC BY 4.0
- **Yorum verisi:** Bu repoda paylaşılmamıştır. Yorumlar Google Play kullanıcılarına aittir ve hassas içerik barındırabilir.
