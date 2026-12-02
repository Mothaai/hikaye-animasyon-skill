# hikaye-animasyon-skill

Bir karakterin hayatını izleyiciye "sen" diye anlatan ("X olarak doğsaydın…"), çizgi film kalitesinde 2D animasyonu **sadece kodla** çizdiren skill. Görsel üretme modeli ya da stok görsel kullanılmaz; her şey Remotion + SVG ile çizilir.

Siz sadece fikrinizi ve karakterinizi yazarsınız. Ajan hikâyeyi kurar, sahneleri planlar, çizer, kendi karelerine bakıp düzeltir ve videoyu teslim eder. Referans görsel toplamanız gerekmez.

## İçindekiler
- `SKILL.md` — akış ve kurallar (ajanın ilk okuduğu dosya)
- `hikaye.md` — hikâye kurma: "sen" dili, açılış formülü, bölümler, tohum, ritim
- `gorsel_kalite.md` — ışık, yüz gölgesi, karakter, el, mekân, kamera, hareket ve teknik tarifler
- `karsilastirma_turu.md` — ajanın kendi karelerine bakıp düzelttiği kontrol turu
- `ornekler/` — kalite çıtası: bu skill'le, referans vermeden, tek cümleyle ("Piri Reis olarak doğsaydın") kodla çizilmiş 15 saniyelik testin kareleri

## Kullanım

**Gemini (Antigravity):** Bu klasörü proje klasörünüzün içine koyun. Modeli seçin (biz Gemini 4 Neon, yüksek eforla denedik) ve ajana şunu yazın:

```
hikaye-animasyon-skill/SKILL.md dosyasını oku ve ona göre çalış.
Fikrim: <karakter> olarak doğsaydın — 15 saniyelik bir giriş animasyonu.
```

**Claude (Claude Code):** Klasörü `.claude/skills/hikaye-animasyon/` altına kopyalayın ya da proje klasörüne koyup aynı cümleyi yazın.

Gerekenler: Node.js 18+ (Remotion için). Kurulumu ajan kendisi yapar.

## Bir şey beğenmezseniz
- Tek ve net söyleyin: "ışık soldan gelsin", "kamera alçaktan baksın". Bir turda bir düzeltme en iyi sonucu verir.
- Belirli bir tarz istiyorsanız birkaç kareyi `referans/` klasörüne koyabilirsiniz. Bu isteğe bağlıdır.

## Özgünlük
Tarzdan öğrenin, kopyalamayın. Başka kanalların karakter tasarımlarını, sahnelerini, logolarını ve filigranlarını kullanmayın. Fikir ve karakter sizin olsun.

## Lisans
MIT. Ücretsiz kullanabilir, değiştirebilir ve paylaşabilirsiniz; ayrıntı `LICENSE` dosyasında.

Hazırlayan: Motha AI
