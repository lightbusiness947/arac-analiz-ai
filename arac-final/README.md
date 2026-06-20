# AraçExper AI — Kurulum Rehberi

Bu paket **hiçbir kod değişikliği gerektirmeden** hem **Vercel** hem **Replit**'te çalışır.
İki platform da aynı `/api/anthropic` adresini kullanır; frontend kodu hiç değişmez.

---

## 🟢 SEÇENEK A — Vercel (önerilen, en hızlı)

1. [vercel.com](https://vercel.com) → **Add New Project** → bu klasörü (veya GitHub reposunu) yükle
2. **Environment Variables** ekranında:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** Anthropic API key'in ([console.anthropic.com](https://console.anthropic.com))
3. **Deploy** butonuna bas — Vercel otomatik olarak:
   - Vite projesini build eder (`vite build`)
   - `api/anthropic.js` dosyasını serverless function olarak devreye alır
4. ~1 dakika içinde canlı linkin hazır olur ✅

---

## 🟣 SEÇENEK B — Replit

1. [replit.com](https://replit.com) → **Create Repl** → **Import from ZIP** → bu dosyayı seç
2. Sol menüden 🔒 **Secrets** sekmesine git:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** Anthropic API key'in
   - **Add Secret**
3. Yeşil **Run** butonuna bas
   - İlk çalıştırmada `npm install` + `vite build` yapılır (~2 dk)
   - Ardından Express sunucusu hem siteyi hem API proxy'sini aynı portta yayınlar
4. Sağ panelde uygulaman açılır ✅

---

## ⚙️ Nasıl çalışıyor?

```
Tarayıcı → POST /api/anthropic → [Vercel Function | Express Sunucu] → Anthropic API
                                   (API key burada, güvenli, frontend'e hiç çıkmaz)
```

- `api/anthropic.js` → **Vercel** bunu otomatik algılar, serverless function olarak çalıştırır
- `server.js` → **Replit**'te aynı işi Express ile yapar, ayrıca build edilmiş siteyi sunar
- Frontend (`src/App.jsx`) her iki platformda da aynı `/api/anthropic` adresine istek atar — platform farkını hiç bilmez

## ✅ Doğrulanan kontroller
- Tüm `.js` / `.jsx` dosyaları esbuild ile syntax doğrulamasından geçti
- Tam bundle derlemesi (React + JSX) hatasız tamamlandı
- `package.json` / `vercel.json` JSON geçerliliği kontrol edildi
- Frontend'de API key'e veya doğrudan Anthropic URL'ine hiç referans yok (güvenlik ✅)

## ⚠️ Önemli
- API key girilmeden uygulama "ANTHROPIC_API_KEY tanımlı değil" hatası verir — bu beklenen bir davranıştır, key'i eklediğinde otomatik düzelir
- Her iki platformda da key tamamen sunucu tarafında kalır, tarayıcıya hiç gönderilmez
