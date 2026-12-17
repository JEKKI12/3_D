# 3D AR Skaner — `index.html` (GitHub Pages uchun)

## 1. Texnik arxitektura va AI chuqurlik ishlash prinsipi

- **Yagona fayl, CDN:** Three.js `0.170.0` (import map orqali `three` va `three/addons/`), eksportchilar: `GLTFExporter`, `OBJExporter`, `PLYExporter`, `STLExporter`, `OrbitControls`. AI: `@huggingface/transformers@3` (`dist/transformers.min.js`), model `onnx-community/depth-anything-v2-small`.
- **Zero-Lag arxitektura:** kamera, giroskop, HUD va AR qoplama asosiy oqimda (`setAnimationLoop`). AI chuqurlik **alohida Web Worker** da (fayl ichidagi `<script type="text/plain">` dan Blob URL bilan module-worker). Kalit-kadr faqat burchak ≥ 4–6° (sozlanadi) yoki 6 sm siljishda, yoki 📸 tugmasida, va oldingi inference tugagach (`isInferring` qulfi) yuboriladi.
- **Backend tanlash:** WebGPU + `shader-f16` → `fp16`; WebGPU → `fp32`; aks holda WASM `q8` → WASM `fp32`. Hammasi muvaffaqiyatsiz boʻlsa ilova qulamaydi, Rejim 3 ga oʻtadi. Model brauzer Cache API da saqlanadi (keyingi ochilish tez).
- **Chuqurlik → 3D:** Depth Anything nisbiy teskari chuqurlik (disparity) beradi. `z = k / disp`:
  - *Buyum rejimi:* `k` markaz nishonidagi disparity medianasi × foydalanuvchi bergan masofa.
  - *Xona rejimi:* `k` mavjud voksel xaritani yangi kadrga proyeksiyalab, `z·disp` medianasi bilan moslanadi (kadrlar orasida masshtab izchil).
  - Pinhole unprojection: `f = (uzun_tomon/2)/tan(FOV/2)`, keyin giroskop kvaternioni va kamera markazi bilan global fazoga.
- **Pozitsiya (Pose):** aylanish — `DeviceOrientation` → `THREE.Quaternion` (YXZ + −90° X + ekran burchagi, Slerp filtr; Euler ishlatilmaydi → Gimbal Lock yoʻq). Siljish:
  - *Buyum 360°:* orbital cheklov `c = C − R·nur(marker)·d`.
  - *Xona:* Visual Odometry — Shi-Tomasi burchaklar + piramidal Lucas-Kanade (giroskop bilan oldindan bashorat, forward-backward tekshiruv) + maʼlum aylanishda 3 nomaʼlumli Gauss-Newton (Huber).
  - *WebXR:* ARCore 6DoF.
- **Depth-Grid Mesh:** har kadrda chuqurlik toʻridan uchburchaklar; qoʻshni chuqurliklar nisbati chegaradan oshsa (discontinuity) yuz tashlanadi; takroriy qoplama yacheyka-egalik xeshi bilan oldi olinadi.
- **Spatial Voxel Hashing:** pozitsiya va rang voksel ichida oʻrtachalanadi; maks nuqta/uchburchak limitlari va «Zichlik/Tozalik» slayderi.
- **AR qoplama 1:1:** shaffof WebGL canvas `<video object-fit: cover>` ustida; `vfov = 2·atan(H/2 / (f·s))`, `s = max(W/vw, H/vh)`. FOV slayderi 45–85°.
- **Qamrov:** firuza = zich (≥3 kuzatuv), sariq = siyrak, qizil kontur = ekranda 3D maʼlumot yoʻq katak; burchakda 12×6 sferik sektorli mini-radar va qamrov %.

## 2. Debugging va tuzatilgan xatolar hisoboti

Headless Chrome da tekshirildi: Demo rejimi (Optik oqim), AI yoʻli sintetik haqiqiy chuqurlik bilan (model serveri sinov muhitida bloklangan), soxta kamera + `deviceorientation` hodisalari, barcha 4 eksport fayli tuzilmasi.

| # | Topilgan nuqson | Tuzatish |
|---|---|---|
| 1 | Magnitometrsiz qurilmada `deviceorientationabsolute` `null` bilan keladi va keyingi barcha nisbiy hodisalar eʼtiborsiz qolib, kamera «muzlab» qolardi | `null` tekshiruvi `abs` bayrogʻidan oldinga koʻchirildi; absolute oqim 1 s toʻxtasa, nisbiy oqimga qaytadi |
| 2 | three.js r170 `depth-sensing` yoqilganda `glBinding.getDepthInformation()` ni chaqiradi; `cpu-optimized` sessiyada bu `InvalidStateError` bilan render siklini buzadi | `XRWebGLBinding.prototype.getDepthInformation` xavfsiz try/catch oʻramiga olindi |
| 3 | `PLYExporter.parse` natijani qaytarmaydi, callback (`onDone`) orqali beradi | Promise oʻrami; `STLExporter` → `DataView`, `GLTFExporter` binary → `ArrayBuffer`, `OBJExporter` → `String`; hammasi `Blob` ga toʻgʻri oʻraladi |
| 4 | PLYExporter Mesh va Points aralash sahnada `faceCount` xatosi beradi | PLY/OBJ ga faqat bitta obyekt (mesh yoki nuqtalar) uzatiladi |
| 5 | Eksportchilar `drawRange` ni hisobga olmaydi → boʻsh bufer qismi faylga yozilardi | Eksport uchun kesilgan (slice) yangi geometriya, keyin `dispose()` |
| 6 | Ranglar sRGB da saqlansa, eksportchilar ikkinchi marta gamma qoʻllaydi | Vertex ranglar chiziqli (linear) fazoda saqlanadi, shader `colorspace_fragment` bilan chiqaradi |
| 7 | WebGPU fp16 natijasi `Uint16Array` boʻlishi mumkin | Worker da half-float → float32 dekoderi |
| 8 | Depth Anything kirishi doim 518 px ga kattalashtirilardi (sekin) | `image_processor.size` sozlamadan (196–518) olinadi |
| 9 | Optik oqimda kichik parallaksdagi triangulyatsiya nur boʻylab «iz» qoldirardi | Xaritaga faqat ≥3° parallaks va ≥3 barqaror oʻlchovdan keyin yoziladi |
| 10 | Xona rejimida 1.2 sm voksel bilan limit 15 s da toʻlardi; ogohlantirish har kadrda chiqardi | Ssenariyga mos boshlangʻich voksel (buyum 1 sm, xona 2.5 sm); ogohlantirish bir marta; toast takrorlanmaydi |
| 11 | Mobil brauzer URL paneli koʻrinish oʻlchamini oʻzgartirganda tracker qayta tiklanib VO uzilardi | Tracker faqat kadr oʻlchami oʻzgarsa qayta yaratiladi |
| 12 | `--safe-t` CSS oʻzgaruvchisi px emas, xom `env()` matni qaytaradi | Safe-area probe element bilan oʻlchanadi |
| 13 | Inference osilib qolsa skan toʻxtab qolishi mumkin | 30 s taymaut qulfni ochadi; worker xatosi → Rejim 3 |
| 14 | Kamera toʻxtatilmasdan qolishi | Inspect, `visibilitychange`, `pagehide` da `track.stop()`; WebGL context loss/restore ishlovchilari |

## 3. Kod
`index.html` — yagona fayl, qisqartirishsiz.

## 4. GitHub Pages ga joylash va skanerlash boʻyicha koʻrsatma

1. GitHub da yangi repo oching, `index.html` ni ildizga yuklang.
2. **Settings → Pages → Branch: `main` / root** → Save. 1–2 daqiqadan soʻng `https://<login>.github.io/<repo>/` ochiladi (HTTPS majburiy — kamera va giroskop faqat HTTPS da ishlaydi).
3. Telefonda oching → «Kamera va datchiklarni yoqish» → ruxsat bering (iPhone da harakat/orientatsiya ruxsati ham soʻraladi).
4. Birinchi marta AI modeli (~27–50 MB) yuklanadi; Wi-Fi tavsiya etiladi. Keyingi safar keshdan tez ochiladi.

**Maksimal aniqlik uchun:**
- **FOV ni moslang:** devordagi toʻgʻri burchakni skanerlab, AR nuqtalari kameradagi qirralarga aniq tushguncha FOV slayderini suring (koʻp telefonlarda 63–72°).
- **Buyum 360°:** buyumni yaxshi yoritilgan, naqshli stol ustiga qoʻying; «Buyumgacha masofa» ni haqiqiy masofaga, «radius» ni buyum oʻlchamiga moslang; ekranga bosib markazni belgilang; nishonni buyum ustida ushlab, telefonni bir xil masofada sekin aylantiring (≈15–20°/s), keyin yuqoriroqdan yana bir aylana qiling. Radar sektorlari firuza boʻlguncha davom eting.
- **Xona:** sekin yuring, 2–3 sm voksel ishlating; oq devorlarda VO zaiflashadi — naqshli joylarni kadrda saqlang. ARCore li Android da WebXR rejimi eng aniq masshtabni beradi.
- Qizil konturli joylarga qayting; ogohlantirish chiqsa sekinlashing.
- 🧊 → koʻrinishni tekshiring, «Kesish» va «Shovqinni tozalash», soʻng `.GLB` (eng toʻliq), `.PLY` (rangli), `.OBJ`, `.STL` (3D chop etish).

**Cheklovlar (halol eslatma):** AI chuqurlik nisbiy boʻlgani uchun Rejim 1 da masshtab foydalanuvchi masofasi yoki xarita mosligidan olinadi (±5–15%). Oddiy telefon giroskopi orbitada sekin yaw drift beradi. Bu professional fotogrammetriya yoki LiDAR darajasida emas. AI modeli bu sinov muhitida yuklab boʻlmagani uchun haqiqiy telefonda tekshirilmadi; uning yoʻli sintetik chuqurlik bilan sinaldi.
