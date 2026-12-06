# v3.4.0 — LLM entegrasyonu, kırmızı alarm, PDF dili, gizlilik mimarisi

## Harici yapay zekâ (isteğe bağlı)
- `llm_analiz.py`: Google Gemini veya Groq (yalnızca standart kütüphane `urllib`; yeni bağımlılık yok).
- Secrets `[ai]` bölümü ve geçerli anahtar yoksa **kapalı**; hiçbir veri dışarı gitmez.
- Servise yalnızca **maskelenmiş** metin + 4 form cevabı gider. Takip kodu, saat, ad, sınıf, cihaz/IP gitmez. Anahtar yalnızca istek başlığındadır; arayüzde ve günlükte gösterilmez.
- Üretilenler: risk puanı (1-10), 1-2 cümlelik özet, spam/şaka/test etiketi. Çıktı doğrulanır (puan sınırlanır, uzunluk sınırı, özet tekrar maskelenir).
- **Yumuşak geçiş:** anahtar yok / ağ kopuk / kota / bozuk yanıt → yerel kural motoru. 3 ardışık hatadan sonra 2 dk istek atılmaz (devre kesici). Zaman aşımı 8 sn.
- **Güvenlik tabanı:** yerel puan ≥7 ise yapay zekâ puanı bunun altına indiremez. Risk kelimesi, acil destek, "devam ediyor", Tehdit/Fiziksel zorbalık türü veya sık tekrar varsa kayıt, model "spam" dese de karantinaya girmez (komut enjeksiyonuna karşı da).
- Şema v5: `ai_kaynagi` sütunu (boş = yerel). Kayıt kartı ve geçmiş hangi motorun kullandığını gösterir.
- Yeni bildirim sayfası, yapay zekâ açıkken öğrenciyi bilgilendirir.

## Panel
- **Kırmızı alarm banner'ı:** açık, karantinada olmayan, risk puanı ≥8 kayıt varsa Bildirim inceleme sayfasının en üstünde yanıp sönen uyarı (en yüksek 5 kod). Sonuçlandırılınca kalkar.
- 3 sekme (Acil / Genel / Spam-Karantina) v3.3'teki gibi; karantina sayacı istatistiğe "filtrelenen veri" olarak girer.

## PDF
- PDF proje raporu sayfasında **Rapor dili (Türkçe / English)** seçimi; dosya adı dile göre.

## Gizlilik ve güvenlik mimarisi sayfası
- Herkese açık yeni sayfa: sıfır profil ilkesi, veri yolculuğu, güvenlik önlemleri, yapay zekâ ve veri, sınırlar. Yapay zekânın o an açık/kapalı olduğunu gösterir.
- Yalnızca gerçekte uygulananlar yazıldı. **"Veriler şifreli saklanıyor" ifadesi KULLANILMADI**: SQLite dosyası uygulama tarafından şifrelenmiyor; sayfa bunu açıkça belirtir.

## Testler
164 otomatik test geçti (32 yeni). LLM testleri **sahte ağ çağrısıyla** yapıldı: Gemini/Groq'a gerçek istek atılmadı, gerçek anahtarla denenmedi, model adları ve yanıt biçimi canlı doğrulanmadı. Yapılmayanlar: canlı API testi, gerçek tarayıcı/mobil görsel test, PDF'in İngilizce görsel kontrolü.

## v3.4.1
- "Gizlilik ve güvenlik mimarisi" sayfasına yöneticiye özel **Yapay zekâ bağlantısını test et** düğmesi: sentetik cümleyle servisi dener, başarısızsa nedeni (HTTP kodu/Google mesajı; anahtar gizli) gösterir. Çağrı hatalarının nedeni artık görülebilir.
