---
name: hikaye-animasyon
description: Bir karakterin hayatını izleyiciye "sen" diye anlatan ("X olarak doğsaydın…"), çizgi film kalitesinde 2D animasyonu SADECE KODLA çizer (Remotion + SVG). Hikâye kurma, sahne planı, zengin mekânlar, tek yönden sinematik ışık, yaşayan kamera ve kendi karelerine bakıp düzelttiği kontrol turu dahil. Görsel üretme modeli ve stok görsel kullanmaz. Claude (Claude Code) ve Gemini (Antigravity) ile aynı şekilde çalışır. Kullanıcı "bu skill'i kullan", "hayat hikâyesi animasyonu", "X olarak doğsaydın", "kodla çizgi film yap" dediğinde kullan.
---

# Hikâye Animasyonu (kodla çizilmiş)

Kullanıcı sadece fikrini ve karakterini söyler. Sen hikâyeyi kurar, sahneleri planlar, her şeyi kodla çizer, kendi karelerine bakıp düzeltir ve videoyu teslim edersin. **Kullanıcının referans görsel toplamasına gerek yok:** kalite kuralları bu klasörde, kalite çıtası `ornekler/` klasöründe.

Hedef: izleyici kareye bakınca "bu bir çizgi film stüdyosunun işi" desin. Düz, boş, cepheden çekilmiş, her yeri aynı aydınlıkta bir kare teslim edilmez.

## Bu klasördeki dosyalar
- `hikaye.md` — hikâye nasıl kurulur ("sen" dili, açılış formülü, bölümler, tohum, ritim). **Sahne planından önce oku.**
- `gorsel_kalite.md` — çizim kuralları ve teknik tarifler (ışık, yüz gölgesi, karakter, el, mekân, kamera, hareket, efekt). **Kod yazmadan önce TAMAMINI oku.**
- `karsilastirma_turu.md` — kendi karelerine bakıp düzelttiğin kontrol turu ve kontrol listesi. **İlk ön izlemeden sonra uygula.**
- `ornekler/` — kalite çıtası: bu yöntemle kodla çizilmiş 15 saniyelik bir testin kareleri. Işığa, gölgeye, kamera açısına, mekân yoğunluğuna bak. **Tarzı ve kaliteyi örnek al; karakteri ve kompozisyonu kopyalama.**
- `referans/` (isteğe bağlı) — kullanıcı belirli bir tarz isterse buraya kendi seçtiği kareleri koyar. Varsa `ornekler/` ile birlikte onlara da bak.

## Altın kurallar
1. **Sadece kod.** Görsel üretme modeli, stok görsel, internetten indirilmiş çizim yok. Her şey SVG / Canvas / CSS ile çizilir.
2. **Özgün iş.** Başka bir kanalın karakter tasarımını, sahnesini, logosunu ya da filigranını kopyalama. Tarzdan öğren, kendi çizimini yap.
3. **Ara onay isteme** (kullanıcı aksini söylemedikçe) ve sadece sana verilen klasörde çalış.
4. **Gerçek kişi ya da olay:** bilinen olayları kullan. Emin olmadığın tarih, yer ya da ismi ekrana yazma. **Yer etiketi ile çizilen yer çelişmesin:** etikette yazan şehirde deniz yoksa deniz çizme, mekânı o yerin gerçek coğrafyasına göre kur.
5. **Ekranda altyazı yok.** Anlatım metni seslendirme içindir; ekrana sadece etiket ve başlık yazılır.
6. **Türkçe karakter** (ç ğ ı İ ö ş ü) kullandığın fontta görünür olmalı; büyük harfe `tr-TR` ile çevir.

## Akış
1. **Fikir.** Kullanıcıdan karakter ve fikir. Eksik bir şey varsa en fazla bir kez sor; "sen seç" dendiyse kendin seç. Süre verilmediyse **15 sn** (5 sahne × ~3 sn): açılış ve test için ideal. Uzun video istenirse `hikaye.md` → Bölümler.
2. **Hikâye ve plan.** `hikaye.md`'ye göre anlatım metnini yaz (`anlatim.txt`) ve sahne planını çıkar (`sahne_plani.md`). Her sahne için yaz: zaman · ne görünür · kamera açısı ve hareketi · **ana ışık kaynağı ve yönü** · etiket. Planı yazmadan kodlamaya başlama.
3. **Kurulum.** Remotion projesi (Node 18+): `npm i remotion @remotion/cli react react-dom` ya da `npx create-video@latest --blank`. Kompozisyon 1920×1080, 30 fps.
4. **Çizim.** `gorsel_kalite.md`'yi uygula. Her sahne kendi dosyasında; ortak parçalar (ışık parıltısı, gren, vinyet, etiket, el, yüz parçaları) bileşen olsun.
5. **Ön izleme.** Her sahnenin başından, ortasından ve sonundan tek kare al (`npx remotion still <giriş> <kompozisyon> cikti/onizleme/s1_orta.png --frame=N`) ve 1 kare/sn kontak tablosu yap (`cikti/kareler.jpg`).
6. **Kontrol turu.** `karsilastirma_turu.md`: karelerini `ornekler/` ile yan yana koy, kontrol listesinden geçir, farkları somut cümlelerle yaz, en zayıf sahneden başlayarak düzelt. **En az 2 tur.**
7. **Render ve teslim.** `npx remotion render … cikti/video.mp4` (H.264). Teslim: `cikti/video.mp4`, `cikti/kareler.jpg`, `RAPOR.md` (ne yaptın, hangi turda neyi düzelttin, süre, hâlâ en zayıf kalan yer).

## Teslimden sonra
- Kullanıcı düzeltme isterse: **1 tur = 1 düzeltme.** Sadece söyleneni değiştir, başka sahneye dokunma; önce/sonra kırpmasını göster.
- Kullanıcı "olmadı" der ama neyin olmadığını söyleyemezse: `karsilastirma_turu.md`'deki listeyle hangi maddenin tutmadığını sen bul ve ona sor ("ışık mı, kamera mı, karakter mi?").
- Tarif yetmiyorsa ve kullanıcı belli bir tarz istiyorsa: o tarzdan birkaç kareyi `referans/` klasörüne koymasını öner. Bu isteğe bağlıdır; zorunlu adım değildir.
