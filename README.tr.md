# Chat Handoff (Sohbet Devri)

**İşini bir yapay zekâ sohbetinden diğerine, baştan anlatmadan taşı.**

[English](README.md)

Sohbet çok mu uzadı? Mesaj hakkın mı bitti? İşe başka bir yapay zekâ mı devam etsin? Chat Handoff konuşmayı tek bir kısa nota çevirir. Yeni sohbete yapıştır, kaldığın yerden devam et.

- Düz metin: kod yok, hesap yok, skill'in kendisi hiçbir yere veri göndermez
- Metin kabul eden her yapay zekâ sohbeti için: Claude, ChatGPT, Gemini, Copilot ve benzerleri
- Her tür iş için: yazı, ders, plan, araştırma, kod
- Yapay zekâya şifre ve anahtarları yazmamasını, kontrol edilmeyeni belirtmesini söyler

## Kurmadan hemen kullan

1. [prompts/tr.md](prompts/tr.md) içindeki ilk metni eski sohbetine yapıştır.
2. Çıkan notu kopyala.
3. Yeni sohbete notta yazan dosyaları ekle, ikinci metni notla birlikte yapıştır.

## Skill olarak kur

`SKILL.md` biçimini destekleyen araçlarda [`skills/chat-handoff`](skills/chat-handoff) klasörünü aracının anlattığı şekilde ekle. Sonra şunu yaz:

> Bu sohbeti devret

Devam etmek için notu yeni sohbete yapıştır.

## Deneme

İlk metnin kısaltılmış hâli Gemini'de bir kez denendi (28 Aralık 2026). Amaç, durum, bilgiler ve sıradaki adım doğruydu. Kimsenin istemediği bir iş ve tahmini nedenler de ekledi, elimize ulaşan not da yarıda kesilmişti; bu yüzden kuralları sıkılaştırdık ve `HANDOFF END` satırını ekledik. Yeni hâli ve nottan başka bir yapay zekâda devam etme henüz denenmedi.

## Bilmen gerekenler

- Not `HANDOFF END` ile bitmiyorsa kesilmiştir. Kalanını iste.

- Paylaşmadan önce notu oku. Yapay zekâ bir ayrıntıyı atlayabilir veya özel bir bilgi yazabilir.
- Yapay zekâ yalnızca hâlâ görebildiği kısmı devredebilir. Çok uzun sohbetlerde notu limit dolmadan al.
- Dosyalar notla birlikte taşınmaz. Yeniden eklemen gerekir.

Bu bağımsız bir projedir. Anthropic, OpenAI, Google veya Microsoft ile bağlantısı yoktur ve onlar tarafından desteklenmez. Ürün adları sahiplerine aittir.

## Diğer ücretsiz skiller

- [customer-desk](https://github.com/iioztekinn-spec/customer-desk): müşteri mesajlarını topluca cevaplar
- [text-desk](https://github.com/iioztekinn-spec/text-desk): metinde yalnızca düzelmesi gereken cümleleri verir

## İletişim

Hazırlayan: ioztekin. Soru ve öneri: [iioztekinn@gmail.com](mailto:iioztekinn@gmail.com). Lütfen müşteri bilgisi veya başka özel bilgi göndermeyin.

## Lisans

[MIT](LICENSE). Kullan, değiştir, paylaş.
