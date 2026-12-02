# Görsel kalite: çizim kuralları ve teknik tarifler

Bu dosyadaki kurallar, aynı yöntemle yapılan bir testte **üç turda bulunan düzeltmelerin** toplamıdır. İlk denemede her şey cepheden, ortalanmış ve aynı aydınlıkta çizilmişti; sonuç düzdü. Aşağıdakiler o farkı kapatan şeylerdir. Hepsini ilk turdan uygula.

## 0. Kalite çıtası: `ornekler/`
Her kareye tam boy bak. Neye bakacağın:
Bu kareler, skill'in bu hâliyle referans görsel verilmeden, tek cümlelik bir istekle ("Piri Reis olarak doğsaydın — 15 sn") yapılan bir testten alındı.
- `01_portre.jpg` — yüzde sert kenarlı ton düzlemleri; tek yönden gelen sıcak fener ışığı ve kenar konturu; gece göğü ve ay; solda büyük serif başlık ve altında "(o sensin)".
- `02_firtina_gemi.jpg` — ön planda dümeni tutan büyük el, arkada fırtınada kadırga, şimşek ışığı; oklu etiket sahneyi açıklıyor.
- `03_harita_masa.jpg` — yakın plan nesne anlatımı: mum ışığında harita, çizen el, pergel, kum saati, pusula; nesnelere düşen sıcak ışık ve etiket.
- `04_besik.jpg` — sıcak tek lamba ışığı, 3/4 perspektif beşik, iri gözlü bebek, başında kesikli beyaz "gelecek" çizgisi (sarık), "YAŞ 0" etiketi.

Bu testte bulunan zayıflıklar (bunları tekrarlama): fırtına sahnesinde gemi ve deniz sade kaldı; bir sahnede yer etiketi, çizilen mekânla çelişti.

## 1. Işık (en önemli madde)
- **Her sahnede TEK ana ışık kaynağı** var ve yönü sahne planında yazılı: ay, mum, ateş, lamba, kapı aralığı, şimşek.
- **Cel-shading:** yumuşak gradyan değil, **sert kenarlı 2–4 ton düzlemi** (aydınlık, ana ton, gölge, derin gölge). Her ton ayrı bir `path`, düz dolgu.
- Gölgeler ışığın tersine düşer; uzak taraf büyük tek bir gölge düzlemidir.
- **Kontur ışığı (rim light):** ışığa bakan silüet kenarında 3–6 px parlak şerit (ateş → turuncu, ay → soğuk mavi, mum → sarı).
- **Atmosfer:** ışık kaynağının çevresinde yumuşak parıltı (`radialGradient`, düşük opaklık, `mix-blend-mode: screen`), havada toz/kor/kar parçacıkları, sis bantları.
- Karanlık sahne de **okunur** kalır: konu ışıkla arka plandan ayrılır. Siyah ekran yok.
- **Yakın plan nesne sahnesinde de** (masa, harita, mektup) ışık yönlüdür: mum ya da lamba hangi yandaysa o yan aydınlık, karşı kenar ve nesnelerin arkası gölgede, gölgeler uzun ve tek yöne düşer. "Her yer sıcak ama eşit aydınlık" masa sahnesi düz durur.
- Yasak: her yerin eşit aydınlık olduğu "stüdyo" ışığı.

## 2. Yetişkin yüzü (yarı gerçekçi)
- **Ton düzlemleri** (her biri ayrı path, sert kenar): alın aydınlık bloğu; göz çukurlarının üstünde kaş gölgesi; kaştan burnun bir yanına inen burun gölge kaması; elmacık düzlemi; elmacık altı çukuru; burun-dudak çizgisi; alt dudak altı gölgesi; çene düzlemi; çene hattı boyunca gölge; çene altında gölgede kalan boyun.
- Işık bir yandan gelir: yüzün uzak yarısı (burun köprüsünden çeneye) **tek büyük gölge düzlemidir**; sınırı ortadan bıçakla kesilmiş gibi iner.
- Gözler: badem biçimli, kalın koyu üst kapak çizgisi, küçük iris ve tek küçük parlama. Kaşlar kalın, köşeli koyu şekiller.
- Kontur: dış silüette (kafa, kulak, saç) kalın; iç ayrıntıda (burun, ağız, kıvrımlar) ince çizgi ya da sadece ton.
- Saç: koyu bir kütle + açık bir parlama bandı. Sakal/kirli sakal: çene üstünde biraz daha koyu, hafif soluk ton.
- Baş hafif **3/4 dönük**; tam cepheden simetrik yüz yok. Kulaklar buna göre asimetrik.
- Yakın planda 2.5B hissi: başı 4–5 katmana ayır (arka saç/başlık, kulak, yüz tabanı, gözler, burun+ağız), katmanlara farklı küçük kayma ver, hafif `scaleX` ile birkaç derecelik dönüş yap.

## 3. Çocuk ve bebek (sevimli)
- Büyük yuvarlak kafa, küçük gövde; iri parlak gözler (iki parlama noktası), yanakta allık, küçük ağız.
- Sevimli olsa da sahnenin ışığına uyar: lamba hangi yandaysa o yan aydınlık, diğer yan gölge.
- Nefes alır (gövde ±%1 ölçek), göz kırpar.

## 4. Eller
- Dört parmak + başparmak, eklem çizgileri, tırnak; blok yumruk ya da kürek el yok.
- Tutulan nesneyi gerçekten kavrar: parmaklar nesnenin önünden ve arkasından geçer.
- Kameraya uzanan kol perspektifte kısalır (yakın uç büyük).

## 5. Mekân
- **Üç katman:** ön plan (kadraj kenarında bulanık nesne), orta plan (karakter), arka plan (oda, sokak, gökyüzü). Kamera hareketinde katmanlar farklı hızda kayar (paralaks).
- Her sahnede **en az 6–10 hikâye anlatan nesne**: mobilya, pencere, lamba, duvar kâğıdı deseni, raf, kitap, oyuncak, harita, halat…
- Dokular ince çizgiyle: tuğla, ahşap damarı, kumaş kırışığı, taş.
- Boş, düz renkli arka plan yok.

## 6. Kamera (yönetmenlik)
- **Cepheden, ortalanmış, göz hizasında düz kadraj YASAK.** Her sahnede bilinçli bir açı seç ve planda yaz:
  - alçak açı (güç, dram): ufku aşağı çek, ön plandaki konuyu büyüt;
  - POV / içeriden bakış (kapana kısılmışlık, merak);
  - omuz üstü, 3/4 açı, yakın plan, kuşbakışı nesne planı.
- Kamera hiç durmaz: yavaş yaklaşma (%5–12), kayma, paralaks. Darbe anında kısa sarsıntı (2–4 kare).
- 15 sn'lik açılışta 5 sahnenin en az 3'ü farklı açı türünde olsun.

## 7. Hareket
- İkincil hareket: kumaş, anten, saç, ip, alev; ana hareketten bir iki kare geç kalır.
- Yürüyüş: adımda dikey sıçrama + omuz ve kol salınımı + ceket eteği; tek parça kayan figür yok.
- Parçacıklar (toz, kıvılcım, kar, toprak): fiziğe uygun (yerçekimi, hız azalması), konumları **hash tabanlı sözde rastgele**. `i % n` gibi modülo formülleri ekranda çizgi deseni oluşturur; kullanma.
- Hızlı harekette kısa iz (motion streak) ya da hafif bulanıklık.

## 8. Efekt ve son katman
- Vinyet (kenarlar hafif koyu) ve hafif film greni (her 2 karede bir değişen gürültü, düşük opaklık).
- Darbe anında çizgi roman tarzı radyal darbe çizgileri, kıymık/toz.
- Pencere içindeki alev, ışık vb. pencere şekliyle kırpılır (`clipPath`); dışarı taşmaz.

## 9. Çizgi ve renk
- Kontur saf siyah değil, çok koyu kahve/lacivert (ör. `#1a1410`). Dış silüet 1080p'de 4–6 px, iç ayrıntı 1,5–2,5 px.
- Palet sahneye göre: gece mavileri + sıcak iç mekân turuncusu, ateş turuncu-sarısı, mum sarısı. Her sahnede bir baskın renk + bir karşıt vurgu. Doygunluk ölçülü.

## 10. Yazı ve etiket
- Başlık: büyük serif, krem renk, kalın koyu kontur; kadrajın kenarından kısmen taşabilir. Altında küçük italik satır.
- Etiket: beyaz, yuvarlak köşeli, ince koyu çerçeveli kart + kıvrık ok; karakterin yüzüne binmez.
- Sağ üst yer hapı: küçük, koyu yarı saydam, aralıklı büyük harf.
- Filigran, başka kanalın logosu ya da adı yok.

## 11. Teknik tarifler (Remotion + SVG)
- Her sahne bir `<Sequence>`; sahne içi tek SVG, `viewBox="0 0 1920 1080"`.
- Katmanlar `<g transform>`; paralaks = katman başına farklı kayma katsayısı.
- Zamanlama `interpolate(frame, […], […], { extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: Easing.bezier(…) })`.
- Parıltı: `radialGradient` + düşük opaklık + `mix-blend-mode: screen`.
- Ton düzlemi: ayrı `path`, düz `fill`; gradyanı sadece atmosferde kullan.
- Kendini çizen kesikli çizgi: çizgiyi `mask` içinde `strokeDashoffset` ile aç; kesikli görünüm ana çizgide kalır. Açık zeminde okunması için hafif `feDropShadow`.
- Gren: `feTurbulence` (`seed` her 2 karede değişir) + düşük opaklık.
- Sözde rastgele: `const h = (n) => { const x = Math.sin(n * 127.1) * 43758.5453; return x - Math.floor(x); }`.
- Yüksek ayrıntılı tekrar eden parça (diş, tuğla, yaprak) döngüyle ama her biri hafif farklı (boy, açı, ton) çizilir.

## 12. Yasak listesi
Çöp adam, geometrik kukla, emoji, boş düz arka plan, her yeri eşit aydınlık sahne, cepheden ortalanmış kadraj, blok el, yumuşak gradyanla "plastik" yüz, ekranda altyazı, kopyalanmış karakter tasarımı.
