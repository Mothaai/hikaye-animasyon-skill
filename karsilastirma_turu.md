# Karşılaştırma turu: kendi karelerine bak, farkı yaz, düzelt

"Daha güzel yap" işe yaramaz, çünkü neyin kötü olduğu belli değildir. Bu turda neyin kötü olduğunu **sen** bulursun ve somut bir cümleyle yazarsın. Kalite bu turlardan gelir.

## Adımlar
1. **Kare al.** Her sahnenin başından, ortasından ve sonundan tek kare: `cikti/onizleme/s<N>_<bas|orta|son>.png`. Ayrıca 1 kare/sn kontak tablosu: `cikti/kareler.jpg`.
2. **Tam boy bak.** Her kareyi tek tek, tam boy aç. Küçük kontak tablosundan karar verme.
3. **Yan yana koy.** Her sahneyi `ornekler/` içindeki en yakın kareyle (varsa `referans/` ile de) yan yana düşün: ışık, gölge, açı, mekân yoğunluğu, ayrıntı.
4. **Listeden geçir.** Aşağıdaki kontrol listesini her sahne için ✓ / ✗ olarak işaretle.
5. **Farkı yaz.** `kontrol_notlari.md` içine her ✗ için tek, somut bir cümle:
   - İyi: "Sahne 3: kamera göz hizasında ve cepheden → ufku aşağı çek, eli ön planda iki kat büyüt, haçları küçült."
   - İyi: "Sahne 1: yüz her yerden eşit aydınlık → ışık soldan, yüzün sağ yarısı tek gölge düzlemi, sol kenara turuncu kontur ışığı."
   - Kötü: "Sahne 3 daha iyi olmalı." (Belirsiz not yazma.)
6. **Düzelt.** En zayıf sahneden başla. Düzelttiğin sahnenin karesini yeniden al ve tekrar bak; düzeldiğini görmeden "tamam" deme.
7. **Tekrarla.** En az 2 tur. Listede ✗ kalmayınca ya da 3 tur dolunca final render.

## Kontrol listesi (her sahne)
**Işık**
- Tek ana ışık kaynağı belli mi, sahne planındaki yönle aynı mı?
- Gölgeler ışığın tersinde mi; ton düzlemleri sert kenarlı mı (yumuşak gradyan değil)?
- Işığa bakan kenarda kontur ışığı var mı?
- Yetişkin yakın planında yüzün uzak yarısı gölgede mi?

**Kamera**
- Kadraj cepheden ve ortalanmış mı? (✗)
- Açı bilinçli mi: alçak açı, POV, omuz üstü, 3/4, yakın plan?
- Kamera hareket ediyor mu, katmanlar arasında paralaks var mı?

**Mekân**
- Ön, orta ve arka katman var mı?
- En az 6 hikâye anlatan nesne var mı? Boş, düz renkli alan kaldı mı?

**Karakter**
- Oranlar doğru mu (yetişkin yarı gerçekçi, bebek sevimli ve iri kafalı)?
- Eller parmaklı ve nesneyi gerçekten tutuyor mu?
- Yüz ifadesi bir bakışta okunuyor mu?

**Anlaşılırlık**
- Kareye 1 saniye bakan kişi ne olduğunu anlıyor mu? Karanlık sahnede konu ışıkla ayrılıyor mu?
- Yer etiketi ile çizilen yer uyumlu mu (coğrafya, dönem, mekân)?

**Teknik**
- Kenarda kesilen yazı, üst üste binen etiket, kadraj dışına taşan nesne var mı?
- Titreyen, sıçrayan ya da yanlış katmanda duran nesne var mı?
- Parçacıklar çizgi deseni oluşturuyor mu?
- Pencere içi ışık/alev pencereden taşıyor mu?

**Özgünlük**
- Başka bir işin kopyası gibi mi duruyor? Filigran ya da başka kanalın logosu var mı?

## Kullanıcıdan gelen düzeltme
- **1 tur = 1 düzeltme.** Sadece söylenen şeyi değiştir, başka sahneye ve öğeye dokunma.
- Önce/sonra kırpmasını yan yana kaydet (`cikti/once_sonra_<konu>.jpg`) ve göster.
- Bir önceki videoyu silme; `cikti/video_v1.mp4` gibi sakla.

## RAPOR.md
- Ne yaptın (sahne sahne, kısa).
- Her turda listede ✗ çıkan maddeler ve nasıl düzelttiğin.
- Toplam süre.
- Hâlâ en zayıf kalan yer ve kaliteyi bir adım daha yukarı taşıyacak şey.
