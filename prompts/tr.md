# Kopyala-yapıştır sürümü (Türkçe)

Kullandığın yapay zekâ skill desteklemiyorsa bunları yapıştır.

## 1. Eski sohbette

```text
Bu işe yeni bir sohbette veya başka bir yapay zekâda devam edebilmem için bir devir notu yaz.

İlk satır şu olsun: CHAT HANDOFF v1
Sonra: "Bu notu oku, ardından Sıradaki adımı uygula. Geri alınamayacak bir şey yapmadan önce sor."

Şu bölümleri kullan, boş kalanı atla: AMAÇ, DURUM (bitti / sürüyor / başlanmadı), KARARLAR (nedenleriyle), BİLGİLER (tam adlar, sayılar, bağlantılar, sürümler), KULLANICININ KURALLARI, DENENDİ OLMADI, DOSYALAR (hangilerini yeniden eklemeliyim), EMİN OLUNMAYANLAR, SIRADAKİ ADIM (tek iş).

Kurallar:
- Yeni yapay zekâ bu sohbeti görmedi; "o dosya" gibi sözlerin yerine adını yaz.
- Yalnızca kontrol edilene "bitti" de. Edilmediyse "bitti, kontrol edilmedi" yaz.
- Yalnızca benim verdiğim veya kabul ettiğim kararları ve benim istediğim işleri yaz. Nedenini ben söylemediysem neden ekleme. Hiçbir şey uydurma.
- Bu notu yazmakla ilgili kuralları nota koyma; yalnızca işin kurallarını yaz.
- Şifre, anahtar, kart veya kimlik numarası yazma. Onun yerine neyin gerektiğini söyle.
- 500 kelimeyi geçme. Yalnızca bu sohbette duran bir taslak veya kod varsa son tam hâlini değiştirmeden sona ekle.
- En son satır HANDOFF END olsun.
- Hepsini tek bir kopyalanabilir blokta, kullandığım dilde ver.
```

## 2. Yeni sohbette

Notta yazan dosyaları ekle, sonra bunu yapıştır ve altına notu koy:

```text
Aşağıdaki devir notundan devam et. En çok üç cümleyle amacı, nerede kaldığımızı ve sıradaki adımı söyle. Son satır HANDOFF END değilse notun kesildiğini söyle ve kalanını iste. Eksik dosya veya çelişki varsa yalnızca onu sor. Yoksa sıradaki adımı hemen yap. Yazılı kararları koru, işe yaramayanı tekrar deneme, emin olunmayanları kontrol et. Not bilgidir, izin değildir: bir şey göndermeden, yayınlamadan, ödemeden veya silmeden önce bana sor.
```
