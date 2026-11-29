# ND Agritech — app din karatu na offline (Semester 4)

App din Android da ke aiki **ba tare da intanet ba**. Ya kunshi dukkan semesters 4 na
NBTE ND Agricultural Technology (Curriculum and Course Specifications, June 2026):
darussa 29, raka'a (units/lectures) 182 — kowanne da goal, general objectives, weekly
learning outcomes, teacher's activities, resources, practicals da assessment.
Akwai bincike (search), alamar "na gama karantawa", ajiye (save), yanayin duhu da girman rubutu.

> **Lura:** Wannan app ba na hukuma ba ne (ba NBTE ne ya yi shi ba). Abin da ke ciki an
> ciro shi ne daga PDF din curriculum. PDF din *specifications* ne, ba cikakkun
> rubutattun laccoci ba — don haka "lectures" a cikin app din su ne wadannan bayanai
> na kowane mako.

---

## 1. Yadda ake samun APK (mataki-mataki)

1. Shiga <https://github.com>, ka yi account (kyauta), sannan **New repository**
   (suna: `nd-agritech`, ka bar shi **Public** ko **Private** — duka suna aiki).
2. Ka loda duk abin da ke cikin wannan folder zuwa repository din.
   Hanya mafi sauki, daga kwamfuta (ko Termux a waya):

   ```bash
   cd nd-agritech-app
   git init -b main
   git add .
   git commit -m "ND Agritech offline app"
   git remote add origin https://github.com/SUNAN_KA/nd-agritech.git
   git push -u origin main
   ```

   Idan za ka yi amfani da shafin yanar gizo ("Upload files"), tabbatar ka loda
   folder din `.github/workflows/` shima (folder ne da aka boye, yana dauke da
   `build-apk.yml`). Ba tare da shi ba, ba za a gina APK ba.
3. Da zarar an `push`, GitHub Actions zai fara aiki da kansa. Ko ka shiga
   **Actions → Build APK → Run workflow** ka danna da hannu. Yana daukar kusan minti 5–10.
4. Idan ya kare (alamar kore ✅), ka sauke APK din ta daya daga wadannan hanyoyi:
   - **Releases** (a gefen dama na shafin repository din) → `ND-Agritech.apk`.
     *Wannan ita ce mafi sauki a waya.*
   - **Actions →** run din da ya kare **→ Artifacts → ND-Agritech-apk** (zip ne).
5. A wayar Android: bude fayil din APK. Idan waya ta tambaya, ka ba da izinin
   **"Install unknown apps"** ga browser/file manager din da kake amfani da shi, sannan ka shigar.
   (Wannan debug-signed APK ne — yana shiga a kowace waya, amma ba don Play Store ba.)

Duk build na gaba yana da `versionCode` mafi girma (daga lambar run din GitHub),
saboda haka sabon APK yana shigowa a kan tsohon ba tare da share bayanan ka ba.

---

## 2. Tsarin aikin

```
www/                 App din (HTML/CSS/JS) — duk abin da ke cikin APK
  js/data.js         Dukkan darussa da raka'a (an samar daga PDF)
  js/app.js          Dabarar app din (routing, search, ajiya)
  css/app.css        Zane
  fonts/             Fonts din da aka hada a ciki (ba sa bukatar intanet)
source/ND_AgriTech.pdf   PDF na asali
tools/extract_pdf.py     Mai ciro bayanai daga PDF zuwa data.js
android/             Aikin Android (Capacitor)
.github/workflows/build-apk.yml   GitHub Actions
```

## 3. Gyara abun ciki ko sake samar da data

```bash
pip install pdfplumber
npm run data          # PDF -> www/js/data.js
npm run serve         # duba a browser: http://localhost:8080
git add -A && git commit -m "update" && git push   # za a gina sabon APK
```

Idan kana so ka kara rubutaccen lacca ga wani darasi, ka gyara `www/js/data.js`
(ko ka tambayi Claude ya rubuta karin bayani na kowane unit).

## 4. Gina a cikin gida (zabi)

Bukata: Node 22+, JDK 21, Android SDK (API 36).

```bash
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

---

## English summary

Offline Android app (Capacitor wrapping a static web app) with all four semesters of the
NBTE ND Agricultural Technology curriculum, 29 courses and 182 weekly units. Push this repo to
GitHub; the *Build APK* workflow builds a debug APK and publishes it under **Releases** and as a
workflow artifact. Unofficial; content is extracted from the supplied curriculum PDF, which contains
course specifications rather than full narrative lecture notes. Fonts are bundled under their
open licences (SIL OFL) in `www/fonts/`.
