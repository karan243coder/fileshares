# FileDrop — v4 (Mobile App-Feel + Auto Upload + Short Expiry + Preview) 📱⚡

## 🆕 v4 me naya: Mobile par app jaisa feel (WhatsApp style)

| Cheez | Pehle | Ab |
|-------|-------|-----|
| File rows | Bade cards, buttons neeche | WhatsApp attachment jaisa compact row — icon + naam + 2 chhote buttons |
| Download All | Page ke top par | **Screen ke neeche sticky bar** — hamesha haath ke paas |
| Buttons | Chhote | Full-width, 44px+ (thumb friendly) |
| Expiry pills | Lambe buttons | 4-column grid, ek line me |
| iPhone notch | Text cut ho jata tha | `safe-area-inset` handled |
| Marketing sections | Bohot lamba scroll | Compact, 2-column feature grid |
| Preview | Chhota window | Full-screen, X button aukaat me |

**Test kiya gaya:** 320px, 375px, 390px, 412px width par — koi horizontal scroll nahi, koi overflow nahi, sab buttons 40px+ ✅

---

## 🆕 v3 features (pehle se hai)

| Feature | Details |
|---------|---------|
| ⚡ **Auto Upload** | File choose karte hi upload **turant shuru** ho jata hai — koi "Upload" button nahi |
| 🔗 **Sirf "Get Link"** | Upload khatam hone par button sirf **link dikhata** hai (dobara upload nahi karta) |
| ⏱️ **5 / 10 min expiry** | Default **5 minute** — link khud delete ho jata hai |
| 🧹 **Auto delete** | Expired link **60 second ke andar** server se delete (request ka wait nahi) |
| 🚀 **Faster upload** | 1 MB chunk streaming save + 4 workers + keep-alive |
| 📋 **Auto copy** | Link banne par khud clipboard me copy ho jata hai |
| 📌 **Paste to upload** | Ctrl+V se bhi file upload ho jati hai |
| 👁️ **Preview** | Photo/PDF/video/text download page par preview |

---

## ⏱️ Expiry options (naya)

- **5 Min** ← default (sabse safe, server par load nahi)
- **10 Min**
- 1 Hour
- 24 Hours

> Pehle 7 days / 30 days the — hata diye, kyunki lambe time tak files server par rehne se **Render free ka disk bhar jata hai** aur purani files delete hone lagti hain. Chhoti expiry = server hamesha halka = tez.

**Server par load kam** kaise hua:
1. Files 5-10 min me khud delete → disk kabhi full nahi hota
2. Background cleaner har 60 second me expired files hatata hai
3. Upload chunk-by-chunk stream hota hai (RAM me poori file load nahi hoti)

---

## ⚠️ Update karne ka tareeka

**Dono jagah update karna hai** (backend me naye features hain).

### STEP A — Backend (Render) — PEHLE
1. `filedrop-backend-V3.zip` download → extract
2. https://dashboard.render.com → service `file-7fkw`
3. **Manual Deploy** → naya code upload / GitHub push
4. **Important:** Render → Settings → **Start Command** check karo, ye hona chahiye:
   ```
   gunicorn app:app --bind 0.0.0.0:$PORT --workers 4 --threads 4 --worker-class gthread --timeout 600 --keep-alive 75
   ```
   (4 workers = zyada tez, ek saath zyada upload handle karega)
5. 2-3 min wait

**Check:** browser me `https://file-7fkw.onrender.com/api/preview/test/0`
- ❌ `404 Not Found` (HTML) = purana chal raha hai
- ✅ `{"error":"Not found."}` (JSON) = naya chal raha hai

### STEP B — Frontend (Netlify)
1. `file-share-netlify-V3.zip` download → extract
2. Netlify → apni site → **Deploys** → extracted folder **drag & drop**
3. ⚠️ `app.netlify.com/drop` par **mat** jao (naya URL ban jayega)

---

## 🧪 Test kaise karo

1. Site kholo → **Choose Files** dabao
2. File select karo → **upload khud shuru** ho jayega (progress bar dikhega)
3. "Upload complete ✓ Ready to share" aayega
4. **Get Link** dabao → link milega (khud copy ho jayega)
5. Link kholo → preview + download
6. **5 minute baad** link kholke dekho → "Link not found or expired" ✅ (auto-delete kaam kar raha hai)

---

## 📁 ZIP me kya hai

**`file-share-netlify-V3.zip`** (Netlify ke liye)
```
index.html      ← auto upload + 5/10 min expiry
download.html   ← preview + thumbnails
config.js       ← backend URL
netlify.toml
_redirects
README_DEPLOY.md
```

**`filedrop-backend-V3.zip`** (Render ke liye)
```
app.py           ← fast chunk upload, burn endpoint, background cleaner
requirements.txt
Procfile
render.yaml
runtime.txt
```

---

## 🎨 Preview support

| Type | Preview |
|------|---------|
| JPG, PNG, GIF, WebP, BMP, SVG, AVIF, HEIC | ✅ Image |
| PDF | ✅ Andar khul jayega |
| MP4, WebM, MOV, MKV | ✅ Video player |
| MP3, WAV, OGG, M4A, FLAC | ✅ Audio player |
| TXT, MD, CSV, JSON, code | ✅ Text |
| ZIP, DOCX, XLSX, APK | ℹ️ Seedha Download |

---

## ❓ Problems

**Purani file upload ka button dikh raha hai**
→ Netlify par naya `index.html` deploy nahi hua. Browser me **Ctrl+Shift+R** (hard refresh) karo.

**Upload bahut slow hai**
→ Render free server so jata hai. Pehla upload slow hoga (cold start ~50s), uske baad tez. Render par paid plan lene se ye problem khatam ho jati hai.

**"Network error"**
→ Backend URL check karo `config.js` me. End me `/` nahi hona chahiye.

**Link turant expire ho gaya**
→ 5 min chuna tha? 10 Min ya 1 Hour select karo.

**Thumbnail toota hua dikh raha hai**
→ Backend update nahi hua. STEP A dobara karo. (Naya frontend auto-fallback karta hai — download URL se load kar leta hai.)

---

## 💰 Cost: ₹0

## ⚠️ Render free limitation
Server restart ya 15 min inactivity → files delete. Ab 5-10 min expiry hai to ye problem jyada nahi aayegi.
Permanent storage chahiye to Render Persistent Disk (paid) ya Cloudinary/Supabase (free tier) — batao to jod dunga.
