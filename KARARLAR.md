# Karar defteri (decision log)

`realtime_websocket.py` içindeki parametrelerin ve kuralların **geçmişi**: neden bu değer, neler denenip
reddedildi, hangi karneyle kabul edildi. Kod yorumları yalnızca "ne + neden"i kısaca söyler ve buraya
`[Kxx]` ile atıf yapar. (Metinler koddan taşındı; tarih ve puanlar o günün değerlendirme setlerine göredir.)

Puan dili: RMSE °C; "ayar" = kalibrasyon seti, "sınav" = yalnız son kontrol seti, "Eylül çekirdek" =
21–25.09 kalibrasyon logları (`benchmark/*.csv`). Ayrıntılı protokol: README "Evaluation".

---

## K01 — Model sürümü (`MODEL_VERSION`)
- v3 (2026-09-27): fan eşiği + K_FIL 0.0058 (adım 8).
- v4 (2026-09-28): tabla voltaj düşümü + K_FIL 0.0054 (adım 10).
`twin_state.json` farklı sürümden kalmışsa devralınmaz.

## K02 — Tabla açıkken besleme düşümü (`BED_SAG = 0.042`)
Tabla ısıtıcısı açıkken 24 V besleme düşer, nozzle kartuşunun gücü azalır:
gerçek güç = pwm · P_MAX · (1 − BED_SAG · tabla_pwm). Adım 10 (2026-09-28): multimetre ile ölçüldü — kartuş
voltajı tabla kapalı ~23.9 V, tabla %100'de 23.4 V → (23.4/23.9)² = 0.958. Tabla kayıtlı 2 baskıda 150 °C bekleme
hatası −4.1 → +0.1 °C, ısınma −12.8 → −7.6 °C, ilk katmanlar −3.7 → −1.6 °C. Tabla kaydı yoksa etki 0.

## K03 — Fan eğrisi (`FAN_EXP`, `FAN_F0`, `HA2_FAN`)
Eşik üstünde fan soğutması ~ ((f−F0)/(1−F0))^FAN_EXP (karekök benzeri: zorlanmış taşınım h ~ hava_hızı^0.5).
Adım 8 (2026-09-27): deney 6 fan eğrisi (%30–100, 245 °C tutma) + deney 5 (%20, %50) uyumu; eski saf karekök
(F0 = 0) %20'de soğutmayı 4–5 kat fazla tahmin ediyordu. FAN_F0: 5015 blower bu PWM'in altında kanal direncini
yenemiyor (%20'de ölçülen soğutma tam hızın 0.08–0.13'ü). HA2_FAN: fan dönemine fit (adım 2c), fanlı/fansız tutma
güç farkından beklenen ~0.033 ile uyumlu.

## K04 — Filaman ısı katsayısı (`K_FIL = 0.0054`)
Filamanın aldığı ısı = K_FIL · net besleme hızı · (T1 − T_amb).
- Adım 10: tabla voltaj düzeltmesiyle tabla kayıtlı baskılara uyum (0.0058, tabla kaynaklı güç kaybının bir kısmını
  "filaman fazla ısı çekiyor" diye yutuyordu).
- Adım 8: yeni fan eğrisiyle 8 baskı loguna (25–26.09) ORTAK uyum. Eski 0.0043 tek baskıya eski fan kuralıyla
  uydurulmuştu; %20–50 fanda fazla hesaplanan fan soğutması eksik filaman yükünü telafi ediyordu.
- Serbest ekstrüzyonda (deney 1b/5) fandan bağımsız ~0.0057–0.0071 ölçüldü. PETG teorik tam ısınma
  1.27e-3 · 2.405 · cp, cp 1.6–1.8 J/gK → ~0.0049–0.0055.
- Bilinen ödün: fan %30–60 baskılarda (25.09) hata 1.7 → 3.5 °C; PETG profilindeki (fan %0/%20) baskılarda 4–7 → 1–2 °C.

## K05 — Kayıp çarpanı `k` öğrenmesi: tutma pencereleri
245 °C'deki gerçek kayıp günden güne ~±0.5 W değişiyor (hava akımı, oda vb.) ve 245 °C'de 1 W hata ~7.6 °C kalıcı
sapma demek. Sıcaklık TUTULURKEN enerji dengesinden k yavaşça öğrenilir. Yalnız ≥230 °C (`ADAPT_TMIN`): 150 °C'de
öğrenilen oran 245 °C'ye uymuyordu (bkz. K11).

## K06 — Baskı sırasında öğrenme (2026-10-09)
Baskılar ısınır ısınmaz başladığı için tutma penceresi hiç oluşmuyor; k Ekim boyunca 1'de kaldı (blok kaybı ~%7
azalmıştı: residual +5..9 °C). Baskı sırasında da aynı enerji dengesinden ÇOK YAVAŞ öğrenilir (`PRINT_TAU` = 30 dk:
arıza — saniye/dakika — k'ya sızmaz, saatler/günler süren kayma emilir).

## K07 — Ortak öğrenme [k, k_fil] Kalman (2026-10-09)
Tek k, baskıda filamana giden fazla ısıyı da yutuyordu. Ekim'de tutmada doğru k 0.92, baskıda öğrenilen 0.95–0.965;
baskı k'sı yavaş ilk katmanlara taşınınca +7 °C residual. Eylül baskı pencereleri (ayar seti, 112 × 300 s)
regresyonu: fazla kayıp akışla ölçekleniyor, fanla değil (fan ×0.91, filaman ×1.21 = 0.0065; serbest ekstrüzyon
deney 1b/5 de 0.0057–0.0071 ölçmüştü). O yüzden k (blok + fan kaybı) ve k_fil (K_FIL çarpanı) BİRLİKTE, küçük bir
Kalman filtresiyle öğrenilir:

    ölçüm  y = (verilen − depolanan − heatsink yolu) / süre   [W]
    model  y = k · (blok + fan kaybı) + k_fil · K_FIL · akış · (T − T_amb)

Tutma pencerelerinde akış 0: sadece k. k'nın hızı eski üstel öğreniciyle aynı kalır (tutma τ 60 s, baskı 1800 s;
`_kalman` kovaryans tabanı). Saf Kalman ısınmadan hemen sonraki sapmalı ilk pencerelere fazla güvenip kazancı
daraltıyordu (çekirdek 3.77 → 4.13); k varyansı her pencerede span/τ kazancını verecek değere tabanlanır.

## K08 — k_fil'in anlamı ve sınırları (2026-10-13)
"BASKIYA GİDEN ISI" çarpanı, yalnız filaman değil: akışla orantılı kayıp = filamanın ısınması (PETG cp'sinden
K_FIL ~0.0052, k_fil ~1.0) + nozzle'ın düz yüzünden bastığı sıcak plastiğe iletim (baskı hızıyla, yani akışla
büyür). Bakım sonrası baskı regresyonu (300 s pencereler): k 1.00, k_fil 1.56, artık 0.21 W.
Sınırlar: 12.10'da 0.8–1.3'e çekilmişti ("filaman fiziksel olsun"); 13.10'da tavana dayanan k_fil'in taşan kısmını
k'ya ittiği görüldü (baskıda k 0.96 → 1.03; söndürme kuralı kalkınca 150 °C'de +8 °C). 1.6: ayar zincir 3.90 → 3.91
(nötr), 13.10 zinciri baskı RMSE 6.14 → 3.25, k 1.029 → 1.010. Alt sınır 0.8 (filamanın kendisi ~1.0'ın altına düşmez).
16.10 notu: k_fil yavaş bir "filaman özelliği" değil; fan hızı, parça geometrisi ve malzemeyle değişiyor (K17).

## K09 — A0: fan durumuna göre baskıya giden ısı (2026-10-14)
Fan soğutmuyorken (`fan_conductance == 0`: kapalı ya da eşik altı) baskıya giden ısı yalnız filamanın ısınması,
çarpan 1.0 SABİT; k_fil yalnız fanlı kısımda uygulanır ve oradan öğrenilir. Neden: fanlı baskıda öğrenilen ek kayıp
fansız ilk katmanlara taşınıyor, ilk katmanlarda +8..+10 °C residual ve +1.5 W eksik güç üretiyordu; bakım sonrası
kalibrasyon değerleriyle fansız ilk katman zaten doğru (−1.7 °C). Ek kayıp parçadan bağımsız (14.10 havaya baskı:
parça koptuktan sonra da aynı). Karne: Eylül çekirdek 3.99 → 3.73 (yalnız fanlı tutma 3.21 → 2.16, diğer fazlar
aynı); yeni ayar logları canlı başlangıçtan 7.92 → 4.18 (fansız +8.1 → −1.0) ve 5.21 → 4.16; sınav zincir 3.13 → 2.91
(245 fansız bias +1.7 → +0.1), canlı başlangıç 3.55 → 3.50; arıza kütüphanesi aynı.

## K10 — HOLD_SETTLE iki kez reddedildi
- (2026-10-14, ablasyon) Isınmadan sonra 120 s tutma öğrenmesini atlamak: varıştan sonraki ilk ~60 s'de pencere
  k'sı +0.06..+0.10 yüksek çıkıyor (fiziksel olarak doğru), ama ayar zincir 4.05 → 4.06 (nötr), sınav 3.06 → 3.31
  (kötü): yüksek k, modelde eksik olan "baskıda sabit ek kayıp" terimini kazara telafi ediyordu.
- (2026-10-14 akşam, A0 üstüne aynı 120 s) Eylül TÜMÜ 3.73 → 3.69, ayar zincir 4.70 → 4.71 (nötr), sınav 2.94 → 3.16
  (tutma245 4.04 → 4.64); bakımın KAYIP_ARTTI alarmı kayboldu, bakım sonrası ilk baskıda k 0.964 kaldı (ilk katman
  −10.8 °C, yanlış GUC_ARTTI). Bakımdan hemen sonraki yüksek k (~1.05) büyük ölçüde GERÇEKTİ; bir günde ~1.01–1.02'ye
  indi. Erken pencereler fazla değil, baskılar yavaş öğreniyor.

## K11 — 150 °C ön ısıtmadan öğrenme reddedildi (2026-10-12, ayar zincir)
TÜMÜ 4.07 → 4.55, alarm 6 → 15; oturum bazında 150 °C tutması 245 °C'yi temsil etmiyor (tabla nozzle'ın altında
ısınıyor). O tutma bakım göstergesi olarak `gecmis.py`'de (P150_W).

## K12 — k söndürme kuralı kaldırıldı (2026-10-13)
`K_LOSS_FADE_LOW` (150 °C altında k uygulanmazdı). Öğrenilen k artık her sıcaklıkta aynen uygulanır.
Geçmiş: ayar zincirde iki kez reddedilmişti (C(T)'siz TÜMÜ 4.07 → 4.07; C(T) ile 3.88 → 3.88). Neden kaldırıldı:
kuralın "soğumada k yanlış" gerekçesi ölçümle çürüdü. Isıtıcı kapalı soğumada fit edilen kayıp çarpanı (T > 150)
tutmadaki k'yı izliyor: Eylül baskıları soğuma ~0.99 / tutma ~0.97, 12.10 ~0.93 / 0.85–0.96. Ekim kaybı gerçek, her
sıcaklıkta geçerli. Sınav zincir (C(T) açık): TÜMÜ 3.46 → 3.21, 150 °C tutma 8.71 → 4.30 (bias +7.45 → +0.87), soğuma
4.07 → 3.49. Bedeli: ısınma 4.41 → 5.82 (bias −1.75 → −4.81) — açık gözlem (deney 9, K18).

## K13 — Sıcaklığa bağlı ısı kapasitesi C(T) (2026-10-13, KABUL)
Isıtıcı doygunken (pwm = 1) enerji dengesi: gerçek/model oranı 60–100 °C'de ~1.10, 145 °C'de 1.00, 230–240 °C'de ~0.92
(soğuk ısınmalar, tabla kapalı). Efektif güç/kapasite oranı sıcaklıkla ~%0.12/K düşüyor: Al'nin cp'si bunun ~1/3'ü,
kalanı kartuş direnci (sıcaklık katsayısı) ya da termistör ölçeği olabilir. Tek terimle
C(T) = C · (1 + CAP_T_COEF · (T − CAP_T0)), her düğüm kendi sıcaklığında; kararlı duruma etkisi yok. 4 soğuk ısınmada
fit, 9 baskı ısınmasında (fit'e girmedi) RMSE 7.23 → 3.76 °C. Karne (ayar zincir, TÜMÜ/ısınma/varış/diğer
tutmalar/soğuma): 4.07/5.57/5.70/3.65/4.45 → 3.88/3.34/3.18/3.27/4.07, alarmlar aynı. Çekirdek TÜMÜ 3.91 → 3.76.
Ödün: Eylül diğer tutmalar 0.81 → 2.58.

## K14 — KAYIP alarmının referansı (dara → yavaş filtre → kabul)
Öğrenme yavaş bir arızayı (çorap düştü, hava akımı, kanal kayması) zamanla "normal" sayıp residual'dan silebilir;
o yüzden k'nın kendisi de izlenir.
- "Dara" (2026-10-09): bant 1.0'a değil oturum başında devralınan k'ya göre. Ekim'de hotend kalıcı olarak k = 0.92'ye
  oturdu: 1.0'a göre bant her oturumda boş alarm çaldırıyordu (deney 8: 12 kez aç-kapa).
- Yavaş referans (2026-10-12): oturum başı referansı kısa oturumlarda merdiven gibi kayıyordu (12.10 sabahı k
  0.939 → 0.890 → 0.858 iki kısa oturumda, her adım bandın altında, alarm yok). Saatlik alçak geçiren filtreye geçildi.
- Kabul (2026-10-13, filtrenin yerine): 13.10 bakımından sonra k 0.88 → 1.0'a çıkıp orada kaldı; 8 saatlik filtre
  yüzünden alarm bütün baskı boyunca çaldı (ISA-18.2 "nuisance"). Artık: k referanstan bant kadar sapınca alarm çalar;
  k yeni seviyede `K_ACCEPT_TIME` boyunca (sıcak çalışma) `K_ACCEPT_RANGE` içinde kalırsa yeni seviye KABUL edilir.
- Histerezis (`K_ALARM_CLEAR = 0.06`): deney 8'de k 0.92 bant kenarında 13 kez aç-kapa.
- Sınır: kayan referans yavaş bozulmayı adım adım kabul edip yutar → sabit referanslı bakım göstergesi (K20).

## K15 — Eksik güç alarmı (`GUC_*`) ve eşikleri
Neden sıcaklık değil güç (2026-10-11): PID gerçek sıcaklığı sabit tuttuğu için ısıtıcı gücü gerçek yükün ölçümü
(kalorimetre); açık çevrim model bilmediği ~0.3–0.6 W'ı 52 s'lik ısıl zaman sabitiyle biriktirip residual'da ±2 °C
gezinir. Eksik güç bu birikimi yapmaz ve ~15–20 s'de oturur. Kayıplar öğrenilmiş k ve k_fil ile ölçeklenir (k'sız
halde Ekim'de taban ~+1.2 W kaymıştı). Eşikler (2026-09-26, ~50 dk normal veri 230 °C üstü): 20 s / 2.5 W / 5 s onay.
Arıza kütüphanesi: filaman akmıyor 6/6 (18–28 s), çorapsız 73 s. Hedef değişiminden ve ısıtıcı doygunluğundan sonra
30 s bekleme: 27.09 baskı başında yanlış GUC_AZALDI.

## K16 — Akış girdisi: 10 s işaretli ortalama ve `pos_e` farkı
- Adım 9 (2026-09-27): 2 s → 10 s. Boşluk dolgusu gibi uzun ileri-geri desenlerde 2 s pencere geri kısımları kırpıp
  akışı ~3 kat fazla sayıyordu (27.09: 10 yanlış alarm, residual +12 °C). 10 s: yanlış alarm 0, RMSE 3.23 → 2.68 °C;
  bedeli filaman akmama tespitinde +3–5 s. Örnekleri tek tek kırpmak net akışı %12 fazla gösteriyordu.
- 2026-10-11: `live_extruder_velocity` ~4 Hz'de alınan ANLIK örnek; geri çekmeler ~0.03 s sürdüğü için örnek ya hiç
  denk gelmiyor ya da −35 mm/s'yi 0.25 s tutuyor (aliasing) → 30 s dilimlerde 0.3–0.45 W hayalet yük, ~200 s'lik
  salınım. `live_position[3]` (pos_e) KONUM: iki mesaj arası fark gerçek besleme. Skor: ayar 4.27 → 4.13, sınav
  5.26 → 5.11, sınav arızaları 28 → 16.
- `EXT_EPS`: Klipper boşta 8.9e-16 gibi kırıntılar veriyor; deney 8'de tüm tutma pencerelerini reddettirmişti.

## K17 — Baskı öğrenme penceresi 300 → 60 s (2026-10-16, KABUL)
300 s pencerelerin çoğu fan/hedef değişimi ya da kısa olay içerdiği için atılıyordu; k_fil 5 dk'da bir 0.1–0.15'lik
basamakla, geç oturuyordu. 60 s pencere geçişlerin arasına sığıyor (Ekim ayar: 82 → ~435 geçerli güncelleme).
Filtrenin zaman sabiti ~√(R/Q): R ~1/pencere, pencere başına Q ~pencere → DEĞİŞMEZ, yavaş arızalar eskisi kadar
yutulmaz. Q_FIL'i büyütmek (k_fil'i hızlandırmak) REDDEDİLDİ: yapay yavaş arıza testinde (logdaki pwm, fanlı baskıda
rampa ile X W azaltıldı, 5 enjeksiyon) yutma. Puanlar (Eylül TÜMÜ / ayar canlı baş. TÜMÜ, arıza / sınav TÜMÜ /
3 W-10 dk, 4 W-30 dk rampa):

| Varyant | Eylül | Ayar, arıza | Sınav | 3 W 10 dk | 4 W 30 dk |
|---|---|---|---|---|---|
| 300 s, Q ×1 | 3.73 | 3.95, 15 | 3.60 | 5/5 7.0 dk | 5/5 21.7 dk |
| **60 s, Q ×1 (seçilen)** | 3.62 | 3.76, 12 | 3.30 | 5/5 8.8 dk | 5/5 24.9 dk |
| 60 s, Q ×2 | 3.62 | 3.74, 12 | 3.29 | 5/5 9.5 dk | 4/5 |
| 60 s, Q ×4 | 3.61 | 3.72, 12 | 3.27 | 4/5 | 3/5 |
| 60 s, Q ×16 | 3.61 | 3.68, 12 | 3.25 | 2/5 | 2/5 |
| 60 s, Q ×256 | 3.60 | 3.57, 10 | 3.20 | 1/5 | 2/5 |

Eylül fanlı tutma 2.16 → 1.63, kötüleşen faz yok; etiketli arızalar tüm varyantlarda aynı sürede yakalanıyor.

## K18 — Isınma hatası ve deney 9 (2026-10-15)
Tutma k'sı 120–245 °C arası düz (1.07–1.13) → k(T) yok. Isıtıcı gücünün sıcakken düşmesi çürüdü. Adımlarda ayna
imzası (yukarı ilk 5–10 s model −3.3 °C önde, aşağı +1.6 geride) = ısıtıcı ile sensör arasında ~0.5–1 s gecikme.
Termistör gecikmesi (yalnız çıkış) puanlandı: τ 0.5 s Eylül ısınma 2.16 → 1.97 ama soğuma 6.45 → 6.68, TÜMÜ
3.73 → 3.79 → UYGULANMADI.

## K19 — Duraklatma (gölge mod)
- 2026-10-16: GUC_AZALDI kesintisiz `PAUSE_AFTER` sürerse duraklat (ilk geri besleme: dijital gölge → ikiz).
  Örnek az → önce GÖLGE (yalnız kayıt). KAYIP_* asla duraklatmaz.
- 2026-10-17: 60 → 150 s. Gölge modun ilk günü iki ZARARSIZ ilk katman olayı (TPU feet tek nesne ~56 s, TPU küp ilk
  katman başı ~110 s; baskılar sağlam) "duraklatırdım" dedi. 150 s en uzun zararsız olaya 40 s pay bırakır; kalıcı
  gerçek arızalar (filaman durdu 246 s+, topak/havada baskı 286 s+, filaman bitmesi) yine yakalanır.

## K20 — Bakım göstergesi (2026-10-16)
k'nın tek bilinmeyen olduğu her pencerenin kendi k'si (tutma; fansız baskı) kaydedilir. Açılışta FANSIZ BASKI
pencerelerinin günlük medyanı SABİT referansla (kalibrasyondaki temiz hotend, 1.00) kıyaslanır; son 3 veri gününde
aynı yönde ±0.06 dışındaysa bakım önerisi. Geriye dönük (28.09–15.10): Ekim bozulması (heatsink'te kurumuş PETG,
heat break macunsuz) 0.92/0.92/0.92/0.91 → 11.10'da öneri (bakım 13.10'da yapıldı); Eylül ve bakım sonrası yanlış
öneri yok. Bakım gününde referansı yenilemek daha kötüydü (bakım sonrası geçici rejim 1.04 → 0.98). Tutma k'sı
kaydedilir ama kurala girmez (seyrek; deney 9 havada 1.09). Tek bakım olayına dayanır: tavsiye.

## K21 — Malzeme profili ve durum yedeği (2026-10-16)
k ortak (hotend özelliği). k_fil malzemeye bağlı → malzeme başına saklanır; malzeme G-code başlığından okunur,
değişince k_fil o malzemenin kaydından ve oturum başı belirsizliğiyle (P0_FIL) başlar. Aynı malzemede nozzle sıcaklığı
(240/245) ayrılmaz: filaman terimi zaten (T − T_amb) ile ölçekli. Her açılışta `twin_state.json` yedeklenir (son 30).


## K22 — Baskı dışı tutma pencereleri (2026-10-18) — REDDEDİLDİ
Olay (17.10): filaman değişimi sırasında (240 °C, Z 98, elle çekme/itme Klipper'da görünmez) 3 tutma penceresi k'yı
1.012 → 0.955 çekti; KAYIP 30 dk sonra kabul etti (k_ref 0.953); ardından PETG baskısında k_fil 1.60 sınırda kaldı,
eksik güç −0.3…−0.56 W. Durum `durum_yedek/twin_state_20261017_202503.json`'dan geri alındı (kullanıcı onayı).
Tabla gerilim düşüşü (BED_SAG) hipotezi test edilemedi: tabla açık ve kapalı tutma pencereleri farklı dönemlerden
(bakım öncesi/sonrası), aynı oturumda ikisi birden yok.
Aday "tutma öğrenmesi yalnız print_state = printing/paused": ayar canlı başlangıç TÜMÜ 3.50 = 3.50, arıza 13 = 13,
tutma245 4.14 → 4.43 (kötü), fansız baskı eksik güç p95 1.45 → 1.65, etiketler aynı, 250 pencere atıldı; filaman
değişimi logunda log sonu k 0.980 → 1.000. Deney G-code'ları Klipper'da baskı sayıldığından onları ayırmaz.
Ayar iyileşmesi yok, bir faz kötü → UYGULANMADI. Sınırlılık: sıcakken yapılan elle işlemler (filaman değişimi,
temizleme) k'ya öğrenilebilir; nadir, durum yedeğinden geri alınır.


## K23 — "Canlı başlangıç" `degerlendir.py --canli` oldu (2026-10-18)
README'deki 3.76 / 3.30 (K17) belgelenmiş bir komutla üretilemiyordu: canlı başlangıç (her log kaydedildiği andaki
k_loss / k_fil ile, KAYIP referansı = k) geçici betikle hesaplanmıştı ve setler o günden beri büyüdü. `--canli`
eklendi (yalnız değerlendirme aracı, model aynı). Doğrulama: 15.10 setleriyle ayar 3.76 / 12 arıza, sınav 3.30 / 12
(K17 ile birebir); taze mod çıktısı değişmedi. Bugünkü setler (README): Eylül 3.62, ayar 34 log 3.50 / 13,
sınav 45 log 3.36 / 14; taze başlangıçla sınav 4.83 (Ekim k'sı 1'den uzak). Değerlendirme verisi temiz bir
klonda (yalnız git + veri arşivi) satırı satırına aynı skoru veriyor.


## K24 — Dışa açık adlar İngilizce (2026-10-18, v0.1 öncesi)
Dil kuralı: kullanıcının yazdığı adlar yayından sonra değiştirilemez. Bu tarihten önceki kayıtlarda eski adlar geçer:
`degerlendir.py` → `evaluate.py`, `ariza_siniflandir.py` → `fault_classifier.py`, `gcode_tahmin.py` → `gcode_plan.py`,
`gecmis.py` → `session_history.py`, `kapali_dongu.py` → `closed_loop.py`, `tabla_model.py` → `bed_model.py`,
`ikiz_baslat.bat` → `start_twin.bat`. Bayraklar: `--set ayar|sinav|hepsi` → `calibration|test|all` (setler.csv'deki
değerler Türkçe kalır), `--canli` → `--live-start`, `--zincir` → `--chain`, `--kaydet` → `--save`, `--karsilastir`
→ `--compare`, `--etiketler` → `--labels`, `--pencere` → `--window`, `--yol` → `--toolpath`, `--goreli-e` →
`--relative-e`, `--doldur` → `--backfill`, `--ekle` → `--add`. Davranış aynı: eski kodla (`pre-english` etiketi) skorlar,
plan, takım yolu, arıza sınıflandırıcı ve kapalı döngü çıktıları birebir karşılaştırıldı.
Adım 2 (aynı gün): Python yorumları ve docstring'leri İngilizce. Docstring'ler çıkarılınca AST adım 1 ile birebir aynı
(kod tek karakter değişmedi); Eylül skoru ve etiketli arıza çıktısı aynı. Konsol/telefon mesajları Türkçe kalır (v0.5),
tanımlayıcılar v0.3 refactor'uyla.


## K25 — Abonelikte çift `gcode_move` anahtarı (2026-10-18, HATA DÜZELTMESİ)
14.10'da Z ofseti kaydı için `"gcode_move": ["homing_origin"]` ikinci bir anahtar olarak eklenmiş; Python sözlüğünde
son anahtar kazandığı için `absolute_extrude` (planın başlangıç ekstrüzyon modu, 14.10) hiç abone edilmedi ve plan
her baskıda mutlak modu varsaydı (`gmove.get("absolute_extrude", True)`). Etkilenen aralık: z_offset sütununun ilk
göründüğü 14.10 ~15:06'dan START_GCODE'daki M82'nin etkin olduğu ana kadar (15.10, Klipper yeniden başlatma); o
aralıkta oturumun ilk baskısı olmayan ve önceki baskı M83'te bıraktıysa plan prime çizgisinde 14 mm eksik filaman
saydı (Unity takım yolu ilerlemesi 14 mm kayar). Bugün etkisiz: Pi'deki printer.cfg'de M82 var, planlayıcı makrodaki
M82'yi işliyor. Önemi v0.4: makrosunda M82 olmayan yazıcılarda mod yine Klipper'dan okunmalı. Model ve alarmlar
etkilenmez (plan girdisi). Düzeltme: iki alan tek listede; canlı ikizle henüz doğrulanmadı.


## K26 — k_fil tavanı (1.6) 17.10'da: incelendi, v0.1'de DEĞİŞİKLİK YOK (2026-10-18)
17.10 TPU küp serisinde k_fil baskıdan baskıya 1.42 → 1.60 tırmandı, son baskılarda %83–100 tavanda; ardından PETG
baskısı TPU değeriyle başladı (PETG kaydı yok: malzeme takibi 16.10'da TPU ile başladı) ve %98 tavanda kaldı; fanlı
baskıda eksik güç −0.2…−0.44 W. Deneme (overrides, model değişikliği değil) `K_FIL_MAX` 1.6 → 2.0: k_fil serbest
kalınca yalnız 1.65–1.73'e çıkıyor (kaçmıyor); Eylül fazları aynı, ayar canlı başlangıç TÜMÜ 3.50 → 3.47 (fanlı tutma
3.39 → 3.35), arıza 13 = 13, 17.10 loglarında olay 0 = 0. PETG baskısındaki k düşüşü (1.012 → 0.980) tavandan DEĞİL:
2.0 ile de 0.975; nedeni K22'deki filaman değişimi tutma pencereleri. Sonuç: tavanın hatası ~0.1 k_fil ≈ 0.2–0.4 W,
alarm eşiğinin (2.5 W) çok altında; alarmlar değişmiyor → yayın haftasında model değişikliği yapılmadı. Tavanı 2.0'a
çıkarmak v0.2 adayı (tam kabul kapısı: sınav, etiketler, yapay yavaş arıza testi). Malzeme tablosu (ρ·A·cp) bunu
çözmez: malzemeler arası fark ≤ %10, oysa aynı malzemede k_fil iki günde 0.98 → 1.60 (TPU) oynuyor → baskıya giden
ısıyı malzeme sabiti değil geometri/hız belirliyor (K08, K17). Açık soru: PETG profili fanı %20'de (eşiğin hemen
üstü, soğutma ~0) ama k_fil ~1.7 istiyor; A0'a göre fansızda 1.0 yetiyordu → k_fil'i fan değil baskı evresi (ilk
katman tabla üstü / sonraki katmanlar plastik üstü) belirliyor olabilir.


## K27 — k_fil çapası (v0.2 adayı, 2026-10-18) — AYAR AŞAMASI
Fikir: k makinenin özelliği (oturumlar arası taşınır), k_fil baskının özelliği (geometri/hız; K26) → baskı başında
k_fil = a + (k_son − a)·exp(−Δt/τ); a = malzeme çapası, τ = 0 her baskı çapadan, τ = ∞ bugünkü yapı, arası "yay".
Değerlendirme düzeneği (model değişmedi): ayar seti, canlı başlangıç, baskı başı/sonu `print_state`'ten (34 logun
15'inde var; diğerlerinde aday = temel). Çapa = temel koşuda baskı sonu k_fil medyanı: PETG 1.35, TPU 1.32 (neredeyse
aynı → malzeme ayrımı belki gereksiz).
| aday | TÜMÜ | fanlı tutma | arıza | eksik güç fanlı rms | tavanda |
|---|---|---|---|---|---|
| temel (τ ∞, tavan 1.6) | 3.497 | 3.39 | 13 | 0.616 W | %9 |
| τ 0 / 15 dk / 1 sa / 4 sa, tavan 1.6 | 3.463 | 3.36 | 12 | 0.609 W | %7 |
| τ ∞, tavan 2.0 | 3.474 | 3.35 | 13 | 0.612 W | %0 |
| τ 0…4 sa, tavan 2.0 | 3.449 | 3.33 | 12 | 0.607 W | %0 |
τ 0–4 sa arası sonuç aynı → yay sabiti önemsiz, en basiti τ = 0 (her baskı çapadan). Kaybolan arıza: 15.10 TPU duvarsız
gyroid küpte etiketli YANLIŞ GUC_AZALDI (3 → 2). Log bazında karışık: gyroid 6.35 → 5.86, yarıda durdurulan 3.98 → 3.72,
17.10 PETG 2.82 → 2.73; havaya basılan 4.12 → 4.22, voronoi 2.60 → 2.75. Eylül logları print_state içermediği için
etkilenmez (yapı gereği). Kalan kapı adımları: etiketli arızalar, yapay yavaş arıza (baskı BAŞINDA enjekte edilen dahil:
her baskıda yeniden öğrenme baştan var olan arızayı yutabilir), sonra kullanıcı onayı ve sınav. Tek değişiklik kuralı:
önce çapa, sonra ayrı adım olarak tavan 2.0. Uygulama notu: Twin baskı başını bilmeli (on_message'a print_state),
canlı ve evaluate aynı kodu kullansın.
**Kapı adım 5 (2026-10-18, ayar):** yapay yavaş arıza (K17 yöntemi: ölçülen ısıtıcı gücü rampayla azaltıldı, sonra
sabit), ayardaki print_state'li 7 baskı, fan açılınca + baskı ortası, 3 W/10 dk ve 4 W/30 dk = 20 senaryo:
| yer | arıza | temel | çapa |
|---|---|---|---|
| baskı ortası | 3 W / 10 dk | 3/3, 8.9 dk | 3/3, 8.9 dk |
| baskı ortası | 4 W / 30 dk | 3/3, 23.8 dk | 3/3, 23.7 dk |
| fan açılınca | 3 W / 10 dk | 3/7, 11.0 dk | 3/7, 10.1 dk |
| fan açılınca | 4 W / 30 dk | 7/7, 27.5 dk | 7/7, 27.5 dk |
Çapa hiçbir senaryoda kötü değil (2'sinde daha erken). Gyroid'in 0.1 dk'sı yapay arıza değil, oradaki mevcut zararsız
olay. Ayar etiketleri: gyroid yanlış GUC 50 → 38 s, feet 61 = 61 s (ikisi de duraklatma eşiğinin altında); Eylül
etiketleri yapı gereği aynı. → Adım 5 ayarda GEÇTİ; sıradaki: kullanıcı onayı, sonra sınav (adım 4).
**Ayrı ve ESKİ bir zayıflık bulundu:** fan açılırken başlayan 3 W/10 dk arıza temelde de 4/7 yutuluyor (baskı
ortasında 3/3 yakalanıyor). Neden: k_fil'in Kalman belirsizliği boşta Q_FIL·süre ile büyüyor (bir gecede ~0.03,
P0_FIL'den büyük) → her baskı başında filtre hızlı → baskı başındaki yavaş arıza k_fil'e (0.8'e kadar) öğretiliyor.
Çapanın bunu ne bozduğu ne düzelttiği: iki yapı da başlangıçta aynı belirsizlikte. Sonraki aday (ayrı adım): çapa iyi
bir başlangıç verdiği için baskı başı belirsizliği küçültmek (P0_FIL ↓ ya da boşta büyümeye tavan) → erken yutma azalır;
bedeli yeni geometriye yavaş uyum, karne gerekli.
**Çapa duyarlılığı (ayar, τ 0, tavan 1.6):** tek çapa 1.15 / 1.25 / 1.33 / 1.45 / 1.55 → TÜMÜ 3.456 / 3.458 / 3.465 /
3.508 / 3.554, arıza 12 / 12 / 12 / 13 / 15, fanlı eksik güç bias +0.023 / +0.036 / +0.046 / +0.064 / +0.076 W. Malzeme
başına 1.35/1.32 = tek 1.33 (3.464) → malzeme ayrımı gereksiz (k_fil'i geometri belirliyor, K26). 1.15–1.33 düz, 1.45 üstü
uçurum: yüksek çapa eksik gücü GUC_AZALDI yönüne kaydırıp yanlış alarm üretiyor. Medyan baskı SONU değerinden; k_fil
baskı içinde tırmandığı için doğru başlangıç biraz aşağıda.
**Adım 5, tek çapa 1.25:** yakalama sayıları aynı (3/3, 3/3, 3/7, 7/7); 1 senaryo YAVAŞ (feet, fan açılınca, 4 W/30 dk:
29.4 → 34.7 dk), 3'ü hızlı (voronoi 11.2 → 10.1, PETG ortası 12.1 → 11.2 ve 24.5 → 23.7). Gyroid yanlış GUC 1 → 0.
Düşük çapa baskı başında eksik gücü negatife kaydırır → arızanın önce bu sapmayı aşması gerekir (yüksek çapanın tersi):
çapa erken baskıda alarm istatistiğine bir bias, yanlış alarm ↔ tespit gecikmesi ödünleşimi. 1.35/1.32'de yavaş
senaryo yoktu (gyroid 50 → 38 s). Karar kullanıcıda: 1.33 (kapıyı temiz geçmesi beklenir, adım 5 tek 1.33 ile tekrar)
ya da 1.25 (yanlış alarm 0, bir senaryoda +5 dk gecikme: kapı kuralına açık istisna).
**Seçim: tek çapa 1.33 (kullanıcı). Kapı sonucu — GEÇTİ (2026-10-18):**
- Adım 5 (ayar): 20 yapay senaryonun hiçbirinde temelden yavaş/yutan yok (voronoi 11.2 → 10.1, PETG ortası 24.5 → 23.7
  daha hızlı; yakalama 3/3, 3/3, 3/7, 7/7 aynı). Ayar etiketleri: gyroid yanlış GUC 50 s → YOK; feet 61 = 61 s.
- Adım 4 (sınav, onaydan sonra): TÜMÜ 3.36 → 3.34, fanlı tutma 2.18 → 2.12, soğuma 4.38 → 4.43 (+0.05; soğumada akış
  yok, fark k ile k_fil'in Kalman'daki bağından k'ya küçük yansıma), diğer fazlar aynı; arıza 14 = 14; fanlı eksik güç
  bias −0.018 → −0.004 W, rms 0.435 → 0.427 W. Sınav etiketleri birebir aynı (11.10 ve 15.10 B arızaları aynı anda
  yakalanıyor, 12.10 ikisinde de yok, 16.10 zararsız olay aynı).
- Adım 3: Eylül logları print_state içermediği için yapı gereği aynı.
Sıradaki: uygulama (Twin baskı başını bilmeli; malzeme kaydı baskı başında çapayı ezmemeli → `malzeme_kfil` deposu
çapayla gereksizleşiyor), uygulanan kodun bu düzenekle aynı skoru verdiğinin doğrulanması. v0.1'i etkilememesi için
ayrı dalda.
**Uygulandı (dal `v0.2-kfil-capa`, kullanıcı onayı):** `K_FIL_ANCHOR = 1.33`; `Twin.on_message(print_state=)` printing'e
girişte (pause'dan dönüş hariç, ilk mesaj hariç) ve `set_material`'de `anchor_kfil()` (k_fil = çapa, P = P0_FIL; k'ya
dokunmaz). Malzeme başına k_fil deposu (`malzeme_kfil`, `load_materials`) kaldırıldı; son malzeme yalnız CSV için
saklanır. Canlı döngü ve `evaluate.replay` aynı yoldan print_state geçirir; `gcode_plan` yeni baskıyı çapayla planlar.
`MODEL_VERSION` değişmedi (durum anlamı aynı; öğrenilmiş k korunur). Doğrulama: Eylül çıktısı ve arıza sınıflandırıcı
etiket çıktısı v0.1 ile BİREBİR aynı; ayar 3.46 / 12 arıza, sınav 3.34 / 14 arıza, fanlı tutma 2.12, soğuma 4.43 —
düzenekteki sayılarla aynı. Birim testi: standby → printing çapaya döner; paused → printing, ilk mesaj ve bilinmeyen
durum dönmez.
**Canlı test ve v0.1'e alınması (18.10, kullanıcı kararı):** dal kodu iki PETG baskısında (Articulated Coffee Buddy
1 sa 42 dk ve 37 dk, ikinci baskı oturum yeniden başlatıldıktan sonra): ikisinde de baskı başında k_fil 1.59 / 1.38 →
1.33, sonra 1.33 → ~1.45 → 1.38 ve 1.33 → 1.46; tavana değmedi; baskıda eksik güç +0.09 / −0.13 W, rms 0.42 / 0.41 W;
alarm ve gölge duraklatma yok; k 1.012 → 1.007 → 1.010 (17.10'daki tavan-PETG baskısında 1.012 → 0.980'di). Oturum sonu
yolu (durum kaydı, twin_gecmis özeti, durum yedeği) çalıştı. Demo kayıtlarının alarmları çapayla aynı. `main` dalın
ucuna ileri alındı (birleştirme); README skorları güncellendi: ayar 3.46 / 12, sınav 3.34 / 14.


## K28 — Duraklatma kuralının geriye dönük raporu (2026-10-19, v0.2 gün 1)
Bütün arşiv (loglar/baskilar + deneyler, 115 log, 88.6 saat; print_state'li 53 log, 48.8 baskı saati) güncel kodla,
her log kaydedildiği andaki k/k_fil ile yeniden oynatıldı (bozuk 2809_string ve 3 "_geometri" dosyası atlandı).
GUC_AZALDI olayı 46; süre medyanı 35 s, %90 76 s, %95 110 s. 150 s kuralıyla duraklatma 2, ikisi de gerçek ve kesintisiz
arıza (2909 topak/havada baskı 286 s, 3009 stand2 filaman durdu 246 s). **Yanlış duraklatma 0.** Kullanıcı 150 s'den önce
durdurduğu için duraklatmaya varmayan gerçek arızalar: 1510 goofy bust filaman bitti (63 s) ve 0810_1451 (119 s,
14:35; eksik güç +3.8 W, baskı 1.9 dk sonra iptal; Mainsail'de 08.10 benchy PETG 0.3 mm iptal, kullanıcı: temizlikten
sonraki ilk benchy'ler hatalıydı, elle durdurdu → gerçek). En uzun bilinen zararsız olay 83 s (1610_2005 TPU küp) →
eşik payı 67 s. Aktif moda geçiş kararı gün 4'te (yeni baskılar + arıza deneyleri ile).
Betik (19.10 akşam): `py benchmark/report_v02.py` aynı raporu tek komutla üretir (yanlış alarm / baskı saati ayar–sınav
ayrı, etiketli arızaların alarm ve duraklatma gecikmesi, gölge duraklatmalar; kopyalar zaman aralığından eşleşir).
19.10 dahil: 129 log, 57.4 baskı saati, GUC_AZALDI 46 (medyan 37 s), duraklatma 2 (stand2 + 2909 havada baskı),
etiketli 12 arızadan 10'u yakalandı (medyan gecikme 28 s), yanlış alarm 0.14 / baskı saati (etiketsizler dahil).
2909 havada baskı ve 08.10 olayları etiketsiz: betik "false?" listeler, elle etiketlenene kadar yanlış sayılır.
**20.10 yeniden koşum** (19.10'un 7 Pi baskısı setlere eklendi, dönüşüm deney12 = sınavdan devam: 1122 ayar, 1148
sınav, 1238 ayar, 1600 sınav, 1731 ayar, 1809 sınav, 1909 ayar; deney10–13 dahil): 134 log, 59.3 baskı saati.
19.10 baskılarında alarm 0, duraklatma 0 (Pencil ve LCD Case sarı adayları eşik altında kaldı). Etiketli 15 arızadan
13'ü yakalandı (medyan gecikme 26 s; kaçanlar deney2 kanal folyo — yalnız KAYIP — ve 1210 tabla kirli ilk katman),
duraklatma 3/15 (stand2 167 s, deney10 173 s, deney11b 171 s). Yanlış alarm / baskı saati: ayar 0.111, sınav 0.155
(sınavın 10 "yanlışı"nın 7'si etiketsiz 08.10/13.10 olayı, gerçek oranın üst sınırı; etiketli "arızasız" yanlışlar
yalnız 16.10 TPU ilk katman olayları). Tek "yanlış" duraklatma 2909 havada baskı (286 s) — gerçek arıza, etiketsiz
(yukarıda). Gerçek yanlış duraklatma hâlâ 0. v0.2 bitti ölçütü için kalan: etiketsiz sınav olaylarını elle etiketlemek.


## K29 — 7/24 çalışma: baskı başına log, günlük işler, kod sürümü (2026-10-19, v0.2 gün 1, MODEL DIŞI)
- **Log baskı başına** (kullanıcı kararı): her yeni baskıda (`print_state` → printing, pause dönüşü hariç) canlı CSV
  kapanır, `realtime_log_ws_onceki_<son yazma>.csv` olarak arşivlenir, aynı adla yeni dosya açılır; ilk satırı baskının
  ilk mesajı. 240 satırdan (~1 dk) kısa parça ayrılmaz. Aynı dakikada ikinci arşive saniye eklenir (üzerine yazma yok).
  Arşivlenen parçanın oturum özeti arka planda `twin_gecmis.csv`'ye (çıkışta da son parçanınki). Unity canlı görünüm
  baskı başında sıfırlanır (LiveCsvTail dosya küçülünce baştan okur).
- **Günlük işler:** durum yedeği ve bakım göstergesi açılışta ve tarih değişince (`daily_jobs`).
- **`code_version` sütunu** (yalnız her dosyanın ilk satırı): `MODEL_VERSION` + `realtime_websocket.py` ve `bed_model.py`
  içeriğinin 8 haneli sha1'i (satır sonu CRLF/LF farkı yok sayılır; git gerektirmez, Pi için).
Test: sahte Moonraker (14.10 cap/chain/glass logunu websocket'ten 60× hızla yeniden yayınlar, `main()` gerçek döngüsüyle):
3 baskı → 3 dosya, her biri tek `printing → complete`; satır kaybı yok (8665 / kaynak 8666, fark abonelik cevabı);
`code_version` her dosyanın ilk satırında; ikinci arşiv saniye ekli; 3 oturum özeti; parçalar `evaluate.py` ile
oynatılıyor. Model sınıfları (Twin, KLossLearner, EnergyMonitor, FaultMonitor, model_step) AST'de aynı, Eylül 3.62.


## K30 — İkiz Raspberry Pi'de servis (2026-10-19, v0.2 gün 2, MODEL DIŞI) — PI'DE ÇALIŞIYOR (19.10, bkz. K31)
Neden: PC uyuyunca baskı ortasında ikiz kesiliyordu (17.10 13:05). Kurulum: PC'de `deploy.ps1` (scp ile kod + istenirse
öğrenilmiş durum, sonra Pi'de `pi/install.sh`): Python 3.11+ kontrolü, venv, websockets (zorunlu) + numpy/pandas (plan,
sınıflandırıcı, özet için; kurulamazsa ikiz yine çalışır), `config.toml` = `127.0.0.1:7125` (Moonraker doğrudan) ve
telefon sayfası 8090 (8080 genelde crowsnest webcam), systemd servisi `Nice=10`, `IOSchedulingClass=idle` (Klipper'ın
zamanlaması öncelikli; baskı başındaki plan hesabı da bu öncelikte), `Restart=on-failure`. İsteğe bağlı salt-okunur
Samba paylaşımı (Unity veri klasörü `\\<pi>\ender3-twin`). Kod: `web_port` config anahtarı (0 = kapalı); SIGTERM
(systemctl stop) Ctrl+C gibi biter (durum kaydı + oturum özeti). Unity: `LiveCsvTail` boyutu açılan dosyadan okur
(Windows ağ paylaşımında FileInfo.Length ~10 s önbellekte kalabiliyor), "script çalışıyor" eşiği paylaşımda 15 s.
`.gitattributes`: .sh ve .service LF. Pi'de doğrulanacak: kurulum, Klipper "Timer too close" yok, baskı başı plan
süresi, Unity'nin paylaşımdan canlı akıcılığı.

## K31 — Pi servisi saat senkronunu bekler; Pi'de ilk gün (2026-10-19, v0.2 gün 2, MODEL DIŞI)
Olay: Pi'nin pilli saati yok. Açılışta saat son kaydedilen zamandan (02:03) başlıyor, NTP sonra 11:11'e atlatıyor;
ikiz o arada başladığı için log adı (`_0203`), ilk satırların `time`'ı ve durum yaşı ("0.0 saat önce") yanlıştı,
Unity'de 9 saatlik sahte boşluk. Model etkilenmedi: adım zamanı Klipper `eventtime`. Çözüm `pi/ender3-twin.service`:
`ExecStartPre` `timedatectl NTPSynchronized=yes` olana kadar en çok 120 s bekler (`-` önekli: internetsiz zaman
aşımı hata sayılmaz, ikiz senkronsuz saatle yine başlar), `TimeoutStartSec=180`, `After=time-sync.target`.
`systemd-time-wait-sync` seçilmedi (zaman aşımı yok, internetsiz Pi'de ikiz hiç başlamazdı). Elektrik kesintisi
sonrası açılışta henüz denenmedi.
Pi'de ilk gün (servis 11:46–20:21, yeniden başlama 0): 7 baskı (PETG), her birinde log döndü, k_fil çapalandı, plan
3–14 s'de hazır; resmi alarm 0, gölge duraklatma 0, k 1.017 → 1.009; klippy.log'da "Timer too close" 0. SSH anahtarla
(kullanıcı `batu63562`), Samba paylaşımı, telefon sayfası (8090) ve Unity'nin paylaşımdan canlı izlemesi çalışıyor. Konsoldaki
telefon adresi Pi'de `<bilgisayar-IP>` yazıyordu (yazıcı adresi `127.0.0.1:7125`: port + loopback); düzeltildi, 21:39'da
deploy edildi.

## K32 — Kasıtlı arıza deneyleri: plan (2026-10-19) ve sonuçlar (2026-10-20) (v0.2, MODEL DIŞI: veri)
Neden: eylül deneyleri (deney1–4) baskı değildi; `print_state`, gölge duraklatma (150 s) ve k_fil çapası/öğrenmesi ile
arıza etkileşimi hiç denenmedi. Bugünkü kodla yeniden oynatma: çorapsız GUC_ARTTI 332 s (güçlü), folyolu kanal yalnız
KAYIP_AZALDI_FAN (+0.2 W), mandal açık GUC_AZALDI 29–35 s (1.65 mm/s: eşik sınırında, duraklatmaya varmaz).
Tasarım (`yazici/ARIZA_DENEYLERI.md`, G-code'lar `yazici/ariza_deneyleri.py` ile): taşıyıcı ~7 mm³/s kare tüp
(tam akış kesilmesi eşiği ancak ~3.8 mm³/s üstünde geçer); arıza pencereleri PAUSE/RESUME ile çerçeveli: etiket
sınırları `print_state` geçişinden, arıza kaldırıldıktan sonraki pencere kontrol. Sıra (kullanıcı kararı):
deney10 mandal açık (B, tahmin +4.6 W, gölge duraklatma), deney11 fan emişi kapalı %25 (~+2.7 W, sınırda) ve %60
(~+5 W), deney13 çıkıntı lalesi 0 → 70° (sarı adayı, +1…1.5 W), deney12 cereyan (C, GUC_ARTTI, büyüklük bilinmiyor).
Elenenler: filaman kesme (deney10 ile aynı ısıl imza), kısmi tıkanma (`M221` ikiz için arıza değil, ikiz akışı step
konumundan okur; gerçek tıkanma all-metal + PETG'de riskli), çorap çıkarma (Pi'deki k'yı kirletir; eylülde zaten
yakalanıyor), kanal çevirme (deney11 aynı fizik, daha güvenli). Etiket ve set satırları deneylerden sonra, set ataması
mekanik dönüşümle.
**Sonuçlar (20.10, Pi'deki canlı ikiz, gölge mod):**
- deney10 mandal açık (fan %25): +4.0…4.7 W, GUC_AZALDI Resume'dan 28 s sonra, **gölge duraklatma 173 s**, sınıflandırıcı B.
- deney11 fan %25'te kanal ağızları (emiş kanala bakıyor, ulaşılamadı; tek/iki ağız, sıra karışık): hep ±0.5…+1 W,
  alarm yok → **%25 fanda kanal/fan arızası eşik altı** (model fan soğutması %25'te ~1.5 W; eşik %19). Etiketsiz.
- deney11b fan %60, iki ağız folyolu: +3.9…4.2 W, GUC_AZALDI 26 s, **gölge duraklatma 172 s**; sınıflandırıcı A|B|C
  (fan sabitken A/B/C aynı şekil, kod bunu söylüyor).
- deney12 cereyan (vantilatör bozuk → saç kurutma soğuk, en güçlü ayar, 50 cm, ~50 s): −4…−5.7 W, GUC_ARTTI ~20 s,
  sınıflandırıcı C. Baskı içindeki ilk GUC_ARTTI.
- deney13 çıkıntı lalesi 0 → 70° (çökmeden tamamlandı): eksik güç düz −0.3 W; k_fil 1.33 → 1.49. k_fil 1.33'te sabit
  sayılırsa −0.16 → −0.8 W: baskıya DAHA FAZLA ısı (aday: katman süresi 12.5 → 26 s, alttaki katman soğuyor).
  **Temas kaybı imzası yok**; deney10'daki havaya baskı da ±0.7 W → Pencil Topper +1.5 W'ın kaynağı başka (topak?).
- Arızasız duraklat/devam pencereleri (5): resmi alarm 0, yanlış gölge duraklatma 0.
- Park sorunu: Mainsail `PAUSE` varsayılanı X230 Y230; her Resume'da baskı sola kaydı (araba gövdeye çarpıp adım
  kaçırıyor olmalı; END_PRINT'in X0 Y220'si sorunsuz). Üretici `PAUSE X=0 Y=220` yazıyor (deney12 bununla basıldı).
  Mainsail Pause düğmesi için kalıcı çözüm: Pi'deki `printer.cfg`'ye `_CLIENT_VARIABLE` (özel park X0 Y220, dz 2)
  20.10 13:32'de eklendi (yedek `printer.cfg.bak_20261020_park`, Klipper yüklü; PC kopyası `yazici/printer.cfg`).
  Gerçek bir Pause/Resume ile henüz denenmedi (aktif duraklatmadan önce bir deneme baskısında doğrulanacak).
- Etiketler (8 satır, hepsi sınav; setler dönüşümü 10 sınav, 11 ayar, 11b sınav, 13 ayar, 12 sınav):
  `fault_classifier --labels` sınav 5/12 doğru, 4 kısmen, 3 yanlış. Üç yanlışın üçü de arızasız pencere ve sebep
  sınıflandırıcının referansı: pencereden önceki 180 s arızayı (11b +3.3 W, 12 −3.1 W) ya da fansız ilk katmanları
  (10) içeriyor, arızanın KALKMASINI arıza sanıyor. Canlı ikiz bu pencerelerde alarm vermedi. Etiketler araca göre
  kaydırılmadı (sınıflandırıcının sınırı olarak kayıtlı; bakımda tutulan modül, değişiklik ayrı karar).
- Duraklatma kararına katkı: iki gerçek B/A arızasında duraklatma ~172 s'de, kontrollerde yanlış duraklatma yok.

## K33 — Klipper yeniden başlayınca yeniden abonelik + sessizlik bekçisi (2026-10-20, v0.2, MODEL DIŞI)
Olay: 20.10 13:32'de park makrosu için Klipper RESTART (Moonraker `POST /printer/restart`). Websocket açık kaldı,
servis "active", hata yok ama CSV 13:32:38'de durdu; servis elle yeniden başlatılana kadar ikiz verisizdi. Sebep:
Moonraker Klippy koptuğunda nesne aboneliklerini düşürür ve `notify_klippy_disconnected` / `_shutdown` / `_ready`
gönderir; ikiz bunları yok sayıyordu. Yazıcının elektriği kesilip açılınca (v0.2 hedefi) aynısı olurdu.
Çözüm (`main()`, model sınıfları dokunulmadı):
- `notify_klippy_ready` → bağlantı kapatılır, mevcut yeniden bağlanma yolu abone olur (ilk cevabın anlık görüntüsüyle
  baskı durumu, konum, hedefler, fan tazelenir — kopuştaki değişiklikler kaçmaz). Ayrı bir yeniden abonelik kodu yok.
- `notify_klippy_disconnected` / `_shutdown` → yalnız konsola yazılır, "Klipper yok" bayrağı.
- Bağlanırken abonelik cevabı hata ise (Klipper henüz hazır değil) aynı bayrak; `ready` gelince yeniden abone olunur.
- **Bekçi:** Klipper hazırken 60 s (`STATUS_TIMEOUT`) durum mesajı gelmezse yeniden abone olunur (bildirimi kaçan
  bilinmeyen durumlar için). Boşta bile mesaj aralığı ≤ 1.3 s (19.10 logları, sıcaklık gürültüsü) → yanlış tetik
  beklenmez; Klipper yokken bekçi kapalı (gece kapalı yazıcıda dakikada bir yeniden bağlanma olmasın).
Test (sahte Moonraker, coffee buddy logu 30×, bekçi testte 5 s): %30'da disconnected → 3 s → ready, eski soket
sessiz; ikinci bağlantıda abonelik hatası, 2 s sonra ready; %60'ta bildirimsiz sessizlik. 4 bağlantı, 9117 / 9117 satır
yazıldı, Klipper zamanında boşluk 0.5 s'yi geçmedi, alarm 0. AST: yalnız `main` değişti + yeni `STATUS_TIMEOUT`;
Twin, KLossLearner, EnergyMonitor, FaultMonitor, model_step aynı. Eylül TÜMÜ 3.62.
Pi'de doğrulandı (20.10 13:44 deploy, 13:45:17 `curl -X POST …/printer/restart`, boşta): disconnected → 5 s sonra
ready → 5 s bekleme → yeniden abone, 10.2 s veri boşluğu, ikiz yeniden oturdu, CSV akmaya devam etti.
Yazıcı şalterini kapatıp açma (13:46–13:48, Pi ayrı adaptörde): Klipper kopmadı — kart USB'den beslenip açık kaldı
(klippy.log'da "Lost communication" yok, ikiz bu arada 417 satır yazdı; şalter kapalıyken MCU ve termistör çalışıyor,
yalnız ısıtıcı/motor gücü yok). Ardından FIRMWARE_RESTART: disconnected → ready → yeniden abone, 11.3 s boşluk.
`notify_klippy_shutdown` yolu 14:05 M112 (acil durdurma, boşta) ile denendi: shutdown → 43 s (Klipper shutdown durumunda da durum mesajı göndermeye devam etti, 125 satır; yeniden
bağlanma döngüsü yok) → FIRMWARE_RESTART → disconnected → ready → yeniden abone, 11.1 s veri boşluğu.

## K34 — Durum dosyası atomik yazılır; bozuk durumda çökme yok (2026-10-20, v0.2, MODEL DIŞI)
Olay (K33'ün USB testi, 13:49:59): yazıcı–Pi USB kablosu çekilince **Pi'nin kendisi** anında kapandı (günlük son
satıra kadar normal veri, Klipper kopma bildirimi yok, kapanma kaydı yok; sebep bilinmiyor — çekme/takma anında 5 V
geçici olayı adayı, yeni açılışta `get_throttled` 0x0). Açılışta `twin_state.json` 0 bayttı: `save_state` dosyayı
yerinde yazıyordu (`open("w")` önce sıfırlar, 5 s'de bir) ve kesinti o pencereye denk geldi. Sonuç: `load_state`
JSON hatasıyla çöktü, systemd 10 s'de bir yeniden başlattı ve her açılışta `backup_state` BOŞ dosyanın kopyasını
`durum_yedek/`'e ekledi — son 30 yedek tutulduğu için ~5 dk'da tüm sağlam yedekler silinecekti. Elle kurtarıldı
(13:52, 13:43:58 yedeği geri kondu; k = 1.007, k_fil = 1.317 kayıpsız).
Çözüm (üç küçük değişiklik):
- `save_state`: geçici dosyaya yaz + `fsync` + `os.replace` (atomik; bakım durumu dosyası zaten böyle yazılıyordu).
- `load_state`: bozuk dosyada çökme yerine uyarı + sıfırdan başlangıç (diğer yükleyiciler zaten böyleydi); uyarı
  sağlam yedeğin yerini söyler. Yedekten otomatik geri yükleme EKLENMEDİ (atomik yazmayla olmaması gerekir).
- `backup_state`: okunamayan/bozuk dosyayı yedeklemez (kötü kopya sağlam yedekleri döndürüp silemez).
Test: boş dosyayla `backup_state` yedek eklemedi, `load_state` (24, 24, 24) döndü, `save_state` sonrası `.tmp`
kalmadı; sahte Moonraker döngüsü boş durum dosyasıyla başladı, K33 senaryoları yine 9117 / 9117 satır, çıkışta durum
sağlam yazıldı. AST: model sınıfları aynı (değişen: `load_state`, `backup_state`, `save_state`, `main`). Eylül 3.62.
`notify_klippy_shutdown` (MCU kopması) gerçekte hâlâ görülmedi: USB çekilince Pi de kapandı.
Pi'de 20.10 13:58 deploy (kod sürümü `34ffc9b9`): durum her 5 s atomik yazılıyor, `.tmp` kalmıyor, k/k_fil devralındı.

## K35 — Kapanışta son log arşivlenir; boş log arşivlenmez (2026-10-20, v0.2, MODEL DIŞI)
Olay (20.10 Pi kontrolü): `twin_gecmis.csv`'de kapanışta yazılan 5 özet satırı (19.10 19:09; 20.10 12:52, 13:36,
13:52, 13:57) dosya olarak `realtime_log_ws.csv` gösteriyordu: özet kapanışta canlı dosyanın adıyla yazılıyor, bir
sonraki açılış o dosyayı `_onceki_<son yazma>` adına taşıyordu → özet artık var olmayan bir adı gösteriyordu (veri
kaybı yok). Ayrıca K34'teki çökme döngüsü, her açılışta yalnız başlıklı canlı dosyayı arşivleyip 4 boş (275 bayt) log
bırakmıştı.
Çözüm: (1) kapanışta (`main` finally) son parça önce kapatılıp arşivlenir (`LogFile.close_archive`), özet arşivin
adıyla yazılır; arşivlenemezse eski davranış (canlı adla). Çökmede (finally çalışmaz) açılıştaki `archive_log` eskisi
gibi taşır. Yan etki: ikiz çalışmıyorken `realtime_log_ws.csv` yok, son oturum hemen Unity'nin kayıt listesinde
(UNITY_ARAYUZ.md). (2) `archive_log` yalnız başlık satırı olan dosyayı taşımaz; yeni `LogFile` üstüne yazar.
Test (sahte Moonraker, 14.10 cap/chain/glass 60×, başlangıçta yalnız başlıklı canlı dosya): boş arşiv yok, 3 parça
2148 + 2302 + 4215 = 8665 satır (K29 ile aynı), kapanış özeti `_1416.csv`'yi gösteriyor ve dosya var, kapanıştan sonra
canlı dosya yok. AST: değişen `archive_log`, `LogFile`, `main`; model sınıfları aynı.
Pi'de 20.10 14:41 deploy (kod sürümü `5c7029fb`; eski kod kapanırken son kez yanlış adla yazdı). Pi verisi elle
düzeltildi (yedek `durum_yedek/twin_gecmis_K35_oncesi.csv`): Pi dönemindeki 8 satır arşivin ilk satır zamanıyla
eşlenip doğru adı aldı, 4 boş log silindi. 26.09–18.10 arasındaki 115 eski satır (PC dönemi, `-WithState` ile gelen
geçmiş) aynı hatayı taşıyor; o loglar PC'de `loglar/` altında başka adlarla, Pi'de eşlenemedi, olduğu gibi bırakıldı.

## K36 — Soğuma hatasının teşhisi: ısınma ile soğuma farklı kapasite görüyor (2026-10-20, v0.2, ANALİZ, MODEL DEĞİŞMEDİ)
Eylül soğuma 6.44 (bias −6.1). Şekil: ısıtıcı kapanınca residual 10–20 s −1.3, 1–2 dk −7.5 (tepe), 4–8 dk −5.0 → hata
dakikalar boyunca birikiyor, ilk saniyelerin sıçraması değil (kartuş enerjisi τ = C3·R31 ≈ 2.5 s'de boşalır, elendi).
Aynı sıcaklıkta gerçek/model soğuma hızı (27 log, Eylül + ayar, fansız): 40–160 °C ~1.05, 160–220 °C 1.08–1.13.
Model bağımsız kapasite (deney9, ayar): tutma gücü = kayıp L(T); C_soğuma = L/|dT/dt| 100–220 °C'de DÜZ ~6.2–6.5 J/K;
C_ısınma = (P − L)/(dT/dt) sıcaklıkla artıyor (80–100 °C 6.49 → 220–240 °C 7.98). Model C(T) (K, 13.10 `CAP_T_COEF`)
ısınmaya fit edilmişti, ısınmanın eğimini kopyalıyor: 140 °C'de 6.87, 200–220 °C'de 7.44 → soğumada %7–15 fazla.
Tanı taraması (Eylül, taze k): `CAP_T_COEF` 0.0006 / 0 soğumayı yalnız 6.44 → 6.25 / 6.30 yapıyor (seviye de yüksek);
düz C ×0.93 (ölçülen seviye) soğuma 6.44 → 3.47 AMA ısınma 2.32 → 7.22, varış 1.79 → 10.13. Tek kapasite ikisini
tutturamaz: ısınmada %100 güçte sıcaklıkla büyüyen, soğumada geri gelmeyen bir enerji akışı/eksiği var. Adaylar:
(a) tam güçte ısıtıcı gücü sıcakken düşüyor (230 °C'de ~%10 gerekir; deney9 tutma k'sı 120 → 245 °C 1.07 → 1.13, bu
kısmen buna uyar — 15.10'daki "P(T) çürüdü" sonucu bu gözle yeniden incelenmeli), (b) hızlı rampada heat break'e
geçici ısı akışı (dT/dt ile ölçeklenir), (c) kartuş–blok temas direnci sıcaklıkla artıyor (güçle ölçeklenir, gradyanda
enerji). Ayırıcı deney: aynı sıcaklık aralığında farklı sabit güçlerle (ör. `max_power` 1.0 / 0.6) rampa + aynı
tutmalardan serbest soğuma. Alarm etkisi yok (GUC yalnız ≥230 °C tutmada). Ayrıca oda sıcaklığı ölçüldü (uzun boşta
nozzle + tabla): Eylül sonu 24.4–24.8 °C (T_AMB = 25 doğru), 16–20.10 20.6–22.3 °C → Ekim/kış için ayrı aday.
**deney14 planı (20.10):** `yazici/deney14a_kapasite_fan.gcode` (yazıcı değişmeden, ~35 dk): odadan 245'e %100 fan
kapalı (A1), 245 tutma, serbest soğuma → 100 (A2), 150/200 tutmalar fan kapalı (A3) ve fan %100 (A4), 150 → 245 %100
fan %100 (A5: aynı güç, ~%30 yavaş rampa), 245 tutma fan %100, serbest soğuma fan %100 (A6).
`yazici/deney14b_kapasite_guc60.gcode` (`max_power: 0.6`, ~20 dk): odadan 235'e %60 (B1), tutma, soğuma → 120, 120 → 200
%60 (B3). Okuma: ΔP(T) = (C_ısınma − C_soğuma)·dT/dt; A1 = A5 ise (a), ΔP ∝ hız ise (b), ΔP ∝ güç × hız ise (c).
Deney öncesi Pi durumu: k 1.0073, k_fil 1.3175, k_ref 1.045 (fan %100 tutmaları k'yı oynatabilir; sonra kontrol).
**deney14 sonuçları (20.10, ayar; modelden bağımsız, `scratchpad soguma/d14.py`):**
- Serbest soğuma kapasitesi C = L/|dT/dt| fan kapalı ve %100'de AYNI (130–210 °C 5.8–6.5 / 5.7–6.1 J/K; 14b 5.9–6.5) →
  gerçek bir kapasite, ~6.3 J/K; model 140 °C'de 6.86, 210 °C'de ~7.4.
- Tutma kaybı (oda 24.4 °C): 245 °C fan kapalı 18.13 W (model k=1 18.74 → k ≈ 0.97), fan %100 25.77 W; 150 °C 8.27 / 12.20 W.
- Rampalarda eksik güç ΔP = P − L(T) − C_soğuma·dT/dt (W) ve ek kapasite ΔC = ΔP/(dT/dt):
  | T (°C) | A1 40 W fan kapalı | A5 40 W fan %100 | B1 24 W fan kapalı |
  | 170–190 | 4.90 (3.78 K/s, ΔC 1.30) | 2.68 (3.39, 0.79) | 1.58 (1.77, 0.89) |
  | 190–210 | 6.18 (3.25, 1.90) | 3.74 (2.80, 1.34) | 2.04 (1.35, 1.51) |
  | 210–230 | 5.72 (2.98, 1.92) | 4.05 (2.26, 1.79) | 1.64 (1.08, 1.52) |
  ΔP 90–110 °C'de ~0.4 W, sıcaklıkla 6–8 W'a büyüyor.
- (a) güç düşüşü REDDEDİLDİ: aynı 40 W'ta fanla yavaşlayan rampada ΔP ~0.6×, %60 güçte ~0.3× (a 1.0× / 0.6× der).
- (b) ile (c) arası: B1/A1 ΔC oranı 0.69–0.79; (b) saf hız 1.0, (c) saf güç 0.6 der. A5'in ΔP'si düşük taraflı (fanın
  rampadaki kaybı tutmadan küçük: T2 geride). Ek enerji yalnız ısıtıcı açıkken var, sıcaklıkla büyüyor, kabaca hem hız
  hem güçle ölçekleniyor → ısıtıcı–blok arayüzü (kartuş sıcaklığı ölçülemiyor) baş şüpheli; tek mekanizmaya oturmuyor.
- Yan etki: fan %100 tutmaları Pi'de k'yı 1.007 → 0.959 indirdi, KAYIP_AZALDI; deney öncesi durum geri yüklenecek
  (`durum_yedek/twin_state_20261020_144115.json`).
- Pi durumu 16:06'da geri yüklendi (k 1.007, k_fil 1.317, KAYIP_AZALDI kapandı).
**Karar (20.10, kullanıcı):** soğuma çekirdek için önemli değil (alarm, k öğrenmesi, plan kullanmıyor; yalnız görüntü
ve TÜMÜ puanı) → v0.2'de SINIRLAMA (README Limitations, ROADMAP v0.2). Yapısal aday v0.3 kalibrasyon baskısına not
edildi (ROADMAP v0.3 madde 2): C(T) yerine R31(T) = R31₀ + β·(T − T₀) (alüminyum blok çelik kartuştan ~2× genleşir →
temas boşluğu/direnci sıcaklıkla artar → tam güçte kartuş bloğun üstünde giderek daha sıcak, enerji yalnız ısıtıcı
açıkken birikir). Açık sorunlar: C3 0.83 J/K ile ~300 K kartuş farkı gerekir (gerçek kartuş ~1.5–2 J/K olmalı), ΔP'nin
bir kısmı hızla ölçekleniyor (heat break?). Olası yan kazanç: ilk katmanların ~2. dakikasındaki +1.2–1.4 W sarı aday
(19.10) bu deponun varıştan sonra oturması olabilir — sarı seviyeye geçince bu gözle yeniden açılacak.

## K37 — Etiketsiz alarmların incelenmesi; ısınma sonrası ilk katman geçicisi (2026-10-20, v0.2, ANALİZ, KARAR KULLANICIDA)
K28 raporundaki etiketsiz GUC olayları bağlamıyla incelendi (replay, canlı başlangıç; eksik güç, akış, z, hedef).
Öneriler `benchmark/ariza_ornekleri/etiket_onerileri.csv`'de (etiketler.csv'ye YAZILMADI; güven + gerekçe sütunlu,
göreli yolla orijinal loglara bağlı): 0810_sonunda_basarili, 0810_2135, 0810_1804 (16 s), 1510 goofy bust → "-"
(ısınma sonrası ilk katman geçicisi); 0810_1804 (486 s) → "-" (baskı sonu hareketi); 2909 havada baskı → B (K28: gerçek,
286 s); 0810_duz_baski_x_takildi ve 1310 bakım testi (GUC_ARTTI, bakım kaybı gerçekten artırdı, k 0.876 bayattı; C mi
"-" mi) → düşük güven, kullanıcı kararı.
**Bulgu:** sınavdaki "yanlış" alarmların çoğu AYNI imza: 245'e varıştan 25–90 s sonra, ilk katman başında (z 0.3),
eksik güç +1.4…+4.3 W, 4 dk'da sıfıra iner; 16–34 s sürer, duraklatmaya varmaz. K36'nın ısınma deposu hipoteziyle
uyumlu (ısınmada biriken ek enerji varıştan sonra bloğa döner → ısıtıcı daha az güç ister → GUC_AZALDI).
Önerilerle rapor (bilgi): yanlış duraklatma ayar 0 / sınav 0, sınav yanlış alarm 0.155 → 0.093 / baskı saati.
`ENERGY_SETTLE` taraması (bilgi, kod değişmedi; etiketler + öneriler): 30 s (bugün) yanlış 38, yakalanan 15/17;
90 s yanlış 26 (sınav 8 → 4), yakalanan 14/17 (kaçan yalnız düşük güvenli 1310 bakım etiketi; çorapsız 78 → 134 s);
150 s yanlış 23, 13/17 (deney1 mandalı da kaçar). 90 s alarm kuralı adayı — kabul kapısından geçmeli; ama tolerans
genişletmek kök nedeni gizler: fiziksel çözüm K36'nın ısınma deposu (v0.3 R31(T)). Karar kullanıcıda.
**Ek (20.10 akşam): enerji korunumu sınaması (`soguma/store.py`) — depo DEĞİL, rampada kayıp.** Rampada (>120 °C)
eksik enerji ∫(P − L − C_soğuma·dT/dt)dt: 40 W rampalarda 80–180 J (14a A1 179, A5 125; deney9 60–131), 14b B1 751 J
(193 s'lik yavaş rampa). Varıştan sonraki temiz tutmada geri dönen ∫(P_ss − P)dt (kalan sıcaklık değişimi düzeltilmiş):
−128…+−4 J, yani ≈ 0 ya da tersi (ilk 30 s ısıtıcı kararlıdan 0.6–1.5 W FAZLA). Kartuşta depo (c) olsaydı PID 40 W'tan
tutma gücüne inerken ~100–200 J geri verirdi; görülmüyor → ek ısı rampada kaybolan ısı (heat break/heatsink'e?), basit
R31(T) adayı zayıfladı (ROADMAP v0.3 notu düzeltildi). Modelin eksik gücü de temiz tutmalarda varıştan sonra ±1.2 W
(14a, deney9) → K37'deki ilk katman tümseği (+1.4…+4.3 W) ısınmadan DEĞİL, ilk katmanın kendisinden (tabla yakınlığı,
ekstrüzyon başlangıcı, prime). K37'deki "K36 deposu" bağlantısı geri alındı.
**K37 ek (20.10 akşam): tümseğin büyük kısmı başlangıç k'sı.** 08.10 loglarının ilk satırındaki k 1.000 (o dönem k
canlıda öğrenilmiyordu; gerçek fansız k ~0.92, bkz. ilk katman = k ölçer) → yeniden oynatmada model ilk katmanda
~1.4 W fazla kayıp bekliyor (17.8 W / birim k × 0.08); 1510 goofy bust k 1.080 ile başladı (gerçek ~0.98, +1.8 W).
Üstüne binen küçük geçici sapma eşiği aşıyor. Bugünkü sistemde (k doğru taşınıyor) 19.10'un 7 Pi baskısında bu tip alarm
0. → Sınav yanlış alarm oranı büyük ölçüde k öğrenmesi olgunlaşmadan önceki logların ürünü; `ENERGY_SETTLE` 90 s önerisi
bu yüzden zayıf (eski hatayı gizler, bugünkü sistemde sorunu yok). v0.2 raporu için öneri: "bugünkü sistem" dönemi
(k_fil çapası, K27, 18.10 sonrası) ayrı satır olarak raporlansın.
**Bugünkü sistem karnesi (20.10, `report_v02.py --extra loglar/pi --since 2026-10-18`, yeni `--since` seçeneği):**
29 log, 15.6 baskı saati (ayar 8.8, sınav 6.8): yanlış alarm 0, yanlış duraklatma 0; etiketli 3 kasıtlı arızanın 3'ü
yakalandı (medyan 26 s), 2'si gölge duraklatmaya vardı (171–173 s; deney12 cereyanı ~50 s sürdü, duraklatma gerekmez).
v0.2 iddiasının asıl ölçüsü bu satır; saat sayısı küçük, normal baskılarla büyümeli.

## K38 — Log hacmi ve saklama (2026-10-20, v0.2, ÖNERİ, KARAR KULLANICIDA, MODEL DIŞI)
Ölçüm (Pi'nin 24 arşiv parçası, 28.9 saat): boşta (hedef 0, T < 40 °C, baskı yok) 3.26 MB/saat, 3.7 satır/s; baskıda
4.43 MB/saat, 4.0 satır/s. 7/24 açık Pi günde ~80–100 MB yazar; kartta 4.7 GB boş → ~50 gün (önceki "~100 gece"
tahmini yalnız geceyi sayıyordu). Journal 200 MB ile sınırlı (sorun değil). Seçenekler:
- A) Boşta seyreltme: boştayken en çok 1 satır/s yaz (model her mesajı işlemeye devam eder, yalnız CSV seyrekleşir).
  Boşta ~3.7× az (~0.9 MB/saat); Unity'nin "veri yok" eşiği 3 s, "script çalışıyor" 5 s → 1 Hz ikisini de karşılar.
  Silme yok. Yeniden oynatmada yalnız boşta (oda sıcaklığı) adım aralığı büyür. Veri sözleşmesi notu: "her mesaj bir
  satır" kuralı boşta gevşer (UNITY_ARAYUZ.md'ye yazılmalı).
- B) N günden eski arşivleri gzip'le (~8–10×). Unity kayıt listesi yalnız .csv görür → eski oturumlar listeden düşer;
  `sync_pi_logs.py` N günden önce çalıştırılırsa PC'de .csv kopyası kalır.
- C) N günden eski, yalnız boşta parçaları sil. Önerilmez (geri dönüşsüz; bilgi değeri düşük ama sıfır değil: oda sıcaklığı).
Öneri: A (basit, silme yok, 7/24 boşta ağırlıklı kullanımda ~4 aya çıkarır); gerekirse sonra B. Deploy `sudo` ister.
**Uygulama (20.10 akşam, kullanıcı onayı; DEPLOY EDİLMEDİ):** `IDLE_LOG_INTERVAL` 1 s, `idle_row`: iki ısıtıcının da
hedefi ve gücü 0, ikisi < `IDLE_T_MAX` 40 °C, baskı/duraklatma yok, kafa hareketsiz; alarm ya da baskı durumu değişince
satır her hâlükârda yazılır; aralık ikizin zamanıyla (Klipper eventtime) ölçülür, saat geri giderse yazılır.
Çevrimdışı (24 Pi logu): 108 → 68 MB, boşta gece 43.6 → 11.5 MB; sıcak önce gelen loglarda yeniden oynatma birebir.
Sahte Moonraker (gece boşta 20 dk + deney10): aktif satır 7312 = 7312, ilk aktif satır aynı an, boşta aralık 1.00 s
(en çok 1.51), alarm aynı saniyede. Yeniden oynatmada k farkı ~2e-5, model bir yerde en çok 0.30 °C: öğrenici
pencereleri (20/60 s) bir öncekinin bittiği mesajda başladığı için seyreltme pencere ızgarasını < 1 s kaydırıyor.
CANLI ikizi etkilemez (her mesaj işlenir), yalnız logun yeniden oynatılmasını. Doğrulama (20.10 akşam): model
sıcaklıkları baskıya geçişte ve sonrasında birebir aynı; ilk ayrışma baskının 486. s'sinde bir öğrenme penceresinin
kapanışında (önce k / k_fil, sonra model): pencere 20 s'yi geçen ilk mesajda kapandığı için boşta 1 s aralıklı mesajlar
ızgarayı ≤ 1 s kaydırıyor. Replay'i 1–3 satır geç başlatmak fark YARATMIYOR (0.25 s'lik kayma ilk pencerelerde aynı
mesajlara oturup sönüyor), 1 s'lik kayma sönmüyor. Büyüklük: k_fil geçici en çok 0.02 (sonda 2e-5), k 0.0012, model en
çok 0.30 °C (%99 0.25), alarm aynı saniyede. Tam eşitlik istenirse öğrenici pencereleri mutlak zaman ızgarasına
bağlanabilir (model kodu → kabul kapısı); şimdilik gerek görülmedi.
**? (hocalara sorulacak):** "Olay yokken seyrek, olay olunca tam hız" kaydın gözlemleri bozmadığı argümanı (CFD'de çıktı
yazma sıklığı benzetmesi; boşta tek gözlem oda sıcaklığı, saatlik ölçekte; her etkinlik seyreltmeyi anında bitirir;
yeniden oynatmada öğrenme penceresi fazının kayması kabul edilebilir mi?).
**Düzeltme (20.10 gece, `scan_subthreshold.py --extra loglar/pi`):** "ilk katman tümseği ısınmadan değil" sonucu yalnız
HIZLI rampalara (%100 güç; 14a, deney9) dayanıyordu. 14b'nin yavaş rampasından (%60, 193 s) sonra, z 50'de baskısız
tutmada da +1.46 W / 71 s eşik altı sapma var → ısınma sonrası geçici en azından yavaş rampada var; ilk katmanla ayrımı
henüz kesin değil. Bugünkü sistemde (19.10, k doğru) 7 baskının 5'inde ilk katman ~2. dk +1.2…+1.4 W, 76–138 s (sarı
aday, eşik altı). Sarı seviye incelemesinde ikisi birlikte ele alınmalı.

## K39 — Fit aracı (`calibrate.py`) ve ilk tanılama sonucu (2026-10-20, v0.3 hazırlığı, ANALİZ, MODEL DEĞİŞMEDİ)
v0.3'ün asıl iş yükü kalibrasyon logundan parametre çıkaran araç; v0.2 baskıları beklenirken paralel başlandı
(kullanıcı isteği). `calibrate.py`: canlı ikizin `model_step`'i logdaki ısıtıcı gücü + fanla açık çevrimde koşar,
seçilen sabitleri T1 farkının en küçük kareleriyle fit eder (scipy; canlı ikiz gerektirmez), her loga kendi k'sını verir
(oturum seviyesi), tanılanabilirliği raporlar (Jacobian'dan ±1 se, bilgisiz parametreler, |r| > 0.9 çiftler).
- **Araç doğrulaması (sentetik):** bugünkü modelin kendi çıktısı (0.01 °C yuvarlama) rastgele bozulmuş başlangıçtan fit
  edildi: deney9 + 14a + 14b ile 10 parametrenin hepsi %1 içinde geri bulundu (yalnız deney9: fan yok → HA2_FAN bilgisiz).
- **Ayrılamayanlar (gürültüsüz bile):** HA1~HA2 −1.00 (blok yüzeyi ve heat break kaybı ikisi de T − T_oda ile orantılı,
  T2 ≈ T1), HA2~HA2_FAN, C2~kayıplar. Gerçek veride ayrıca C3~R31 −1.00 (yalnız τ = C3·R31 belirlenebiliyor), C1~C3,
  C1~R31. → kalibrasyon için parametre azaltma: tek toplam kayıp (HA1 + HA2), kartuş için yalnız τ.
- **Gerçek veri (3 log, her log kendi k'sıyla):** bugünkü parametreler 3.59 °C (k: deney9 1.102, 14a 1.015, 14b 0.975);
  10 parametre fit 2.19 °C (deney9 2.39 → 1.62, 14a 4.63 → 2.88, 14b 3.65 → 1.57). AMA 4 parametre sınırda ve fiziksel
  değil: C1 2 → 5.06, C2 4.03 → 1.35, C3 0.83 → 0.21 (sınır), R_HB 1.8 → 7.2 (sınır), HA2 /4 (sınır), CAP_T_COEF
  0.0012 → 0.0017. τ_kartuş = C3·R31: 2.5 → 0.59 s (deney9'un ~0.5–1 s gecikme bulgusuyla uyumlu). Fit, yapıdaki
  eksiği (K36 ısınma–soğuma asimetrisi) telafi ediyor → değerler modele ALINMADI.
- **v0.3'e dersler:** (1) oturum k'sı her zaman ayrı fit edilmeli; (2) serbest fit fiziksel olmayan değerlere kaçıyor →
  ROADMAP'teki "profil = başlangıç tahmini + belirsizlik" doğrudan önsel (prior) olarak fit'e girmeli (cezalı/MAP fit);
  (3) parametre sayısı tanılanabilir olanlara indirilmeli; (4) 3 log az, her aday Eylül + ayar setinde puanlanmadan
  kabul kapısına gelmez. Sıradaki: önselli fit + azaltılmış parametre seti, sonra kalibrasyon G-code'u bu
  tanılanabilirliğe göre tasarlanır.
**K39 ek — azaltılmış + önselli fit ve genelleme (20.10 gece):** varsayılan set C_ALL (üç kapasite tek çarpan), R31 (C3
sabit = kartuş τ), R_HB, CRAD (kayıp şekli; seviye log başına k), HA2_FAN, CAP_T_COEF. Veri ağırlığı dürüst: açık çevrim
hatası ~60 s ilişkili → 5444 örnek ≈ 91 bağımsız değer. Sonuç: ayrılamayan çift yok, se %0.5–9, sınırda değer yok;
C_ALL 0.925 (= deney14 soğuma ölçümü 6.3 J/K), HA2_FAN ×1.20 (= deney8'in 1.2–1.4×), R31 ×1.37, R_HB ×1.14, CRAD ×1.01,
CAP_T_COEF ×1.31; kalibrasyon logları 3.59 → 2.27 °C. ±%30 önsel neredeyse hiç değiştirmiyor (veri baskın).
Genelleme (`--score`):
| fit | Eylül TÜMÜ (ısınma / varış / soğuma) | 14.10+ ayar 22 log, canlı baş. TÜMÜ (ısınma / varış / soğuma) |
| bugünkü | 3.53 (2.32 / 1.79 / 6.44) | 2.88 (3.76 / 5.26 / 4.55) |
| 6 param | 3.82 (7.24 / 8.02 / 4.54) | 3.12 (4.78 / 3.78 / 4.21) |
| yalnız fan ×1.22 | 4.43 (2.32 / 1.79 / 8.40) | 3.20 (3.64 / 5.21 / 4.42) |
| C_ALL 0.93 + C(T) ×1.39 | 3.65 (9.26 / 8.25 / 2.78) | 2.80 (6.57 / 3.94 / 4.31) |
Hiçbiri bugünkü baskılarda açık kazanç vermiyor. (1) Kapasite: soğumaya göre inen C baskıların hızlı ısınmasını bozuyor
— K36 asimetrisi v0.3 kalibrasyonunun ASIL ENGELİ (yapı değişmeden kalibrasyon ısınma ile soğuma arasında bir yer seçer).
(2) Fan: %100'de ölçülen çarpan %25–40 baskı fanına genellenmiyor → eğri şekli (FAN_F0, FAN_EXP) de ölçülmeli,
kalibrasyon G-code'u fanı baskıda kullanılan seviyelerde adımlamalı. (3) Eylül seti eski donanım durumu (13.10 bakım,
kanal yeniden takıldı): yapı sınaması için doğru, bugünkü parametrelerin sınaması için değil → kalibrasyon aynı
donanım dönemindeki loglarla sınanmalı (`--score-since`).

## K40 — Isınma asimetrisi için yapı adayları (2026-10-20 gece, v0.3 yolu A, ANALİZ, MODEL DEĞİŞMEDİ)
Soru (K36, K39): ısınmada kaybolan 80–180 J nereye gidiyor? Adaylar `calibrate.py` ile kalibrasyon loglarında (deney9,
14a, 14b; log başına k) fit edildi; geçici yamalarla (model_step + öğrenici/eksik güç kartuş kaybını ayırır + başlangıç
k'sı K_MAP ile ölçeklenir) Eylül ve 14.10+ ayar setinde (22 log, canlı başlangıç) puanlandı.
| aday | kalibrasyon rms | sonuç |
| bugünkü yapı, log başına k | 3.59 | referans |
| bugünkü yapı, 6 param yeniden fit (K39) | 2.27 | baskılara genellenmedi |
| S1: heat break + heatsink düğümü (C4, G24, G4A) | 2.27 | C4 alt sınıra → veri istemedi, ELENDİ |
| kartuştan doğrusal kayıp (G3A), CRAD sabit | 2.28 | G3A alt sınıra, ELENDİ |
| kartuştan radyasyon (EPS3), CRAD sabit | 2.22 | EPS3 alt sınıra, ELENDİ |
| **S3d: radyasyon bloktan kartuşa (CRAD serbest + EPS3)** | **1.36–1.43** | ayrılamayan çift yok |
S3d değerleri: CRAD /4 (sınırda), EPS3 4.1e-11, R31 ×2.5 (7.5 K/W: tam güçte kartuş bloktan ~300 K sıcak — sınırda
fiziksel), C_ALL 0.82, CAP_T_COEF ×0.84, R_HB ×1.67, HA2_FAN 0.87; log k'ları bugünkünün ~1.16 katı (K_MAP).
Fizik: ısınırken çok ısınan kartuş fazla ısıyı radyasyonla (T⁴) kaybeder, soğumada kartuş = blok → kayıp yok.
Adil puanlama (K_MAP 1.16; 1.05 ile tutmalarda −4 °C bias çıktı — eşleme önemli):
- 14.10+ ayar 22 log: TÜMÜ 2.88 → 3.68; ısınma 3.76 → 3.71, varış 5.26 → 3.85, soğuma 4.55 → 3.79, diğer tutmalar
  3.40 → 3.15, tutma245 4.66 → 4.57, FANLI TUTMA 2.12 → 3.83 (baskıların çoğu), geçiş 4.95 → 5.22.
- Eylül (eski donanım): TÜMÜ 3.53 → 5.34 (ısınma 2.32 → 3.97, varış 1.79 → 3.76, soğuma 6.44 → 7.73).
Hüküm: S3d mevcut yapının yapamadığını yapıyor (aynı dönemde ısınma bozulmadan varış + soğuma iyileşiyor), ama fanlı
baskı ve Eylül kötüleşiyor → bu hâliyle KABUL EDİLMEZ. Fanlı baskıdaki kayıp büyük ölçüde puanlama yamalarının
eksikleri olabilir (fan eğrisi yalnız %100'de ölçüldü, k_fil çapası 1.33 eski yapıya göre, K_MAP kaba eşleme); bunlar
geçici yamayla değil, yapıyı ikizin içine tutarlı yerleştirip (öğrenici, eksik güç, initial_state, çapa) ölçülebilir —
gerçek model değişikliği, kabul kapısı. Araç: `benchmark/structure_cartridge_loss.py` (K_MAP ortam değişkeni).
v0.3'e not: kalibrasyon baskısına baskı fan seviyelerinde (25/40/60/100 %) fan adımları + iki güç sınırlı rampa şart.
**K40 karar ve sıra (20.10, kullanıcı):** S3d yolu sürdürülecek; ölçüt soğuma DEĞİL (çekirdeğe hizmet etmiyor):
fanlı baskı aynı ya da daha iyi, ısınma/varış daha iyi; asıl değer v0.3 (ısınma + soğuma aynı parametrelerle →
kalibrasyon başka yazıcıya taşınabilir). Sıra: (1) `yazici/deney15_fan_egrisi.gcode` (fan 0/15/20/25/40/60/100 ve geri,
245 + 215 °C, ~45 dk; Eylül deney5/6'nın bakım sonrası tekrarı) — v0.2 beklenirken alınabilir, sonra Pi durumu geri
yüklenir; (2) v0.2 kapanınca S3d ayrı dalda ikizin içine tutarlı yerleştirilir (öğrenici, eksik güç, initial_state,
k_fil çapası) ve kabul kapısından geçirilir.

## K41 — v0.3 hazırlığı: kalibrasyon baskısı üreteci, sanal yazıcı, karne aracı, baskı kuyruğu (2026-10-20 gece)
Kullanıcı isteği: v0.3 için onay gerektirmeyenleri yap; baskı gerektirenleri tek listede topla. Canlı koda dokunulmadı.
- **`yazici/calibration_print.py` → `yazici/calibration_245.gcode`** (~52–58 dk, ekstrüzyon yok, tabla kapalı, Z50):
  soğuk başlangıç, odadan tam güç rampa + tutma, serbest soğuma → MID, **yavaş rampa = hedefi 1 °C'lik adımlarla
  artırmak** (PID doymaz: sanal baskıda güç medyan 0.47, en çok 0.63, 0.83 °C/s; deney14b'nin `max_power` değişikliği
  gerekmez), fan merdiveni (15/25/40/60/100 ve 0), ±10 °C küçük adımlar, inen tutmalar (215/185/150; 215'te fan
  40/100), 150 → 185 → 215 → 245 tam güç adımları (kartuş bloktan çok sıcakken farklı sıcaklıklar), 60 °C'ye serbest soğuma.
- **`yazici/virtual_print.py`**: ısıtıcı G-code'unu sanal yazıcıda koşar (closed_loop.KlipperPID, katsayılar
  `printer.cfg` SAVE_CONFIG'den: 38.530 / 12.232 / 30.342) ve ikiz logu yazar → baskıdan önce süre ve
  `calibrate.py --synthetic` ile tanılanabilirlik. (Not: `closed_loop.py`'nin kendi sabitleri 40.262 / 12.201 / 33.216
  eski; G-code planı PID'i printer.cfg'den okuduğu için canlı plan etkilenmez; yalnız closed_loop'un çevrimdışı
  doğrulama aracı. Bakımda tutulan modül, değişiklik ayrı karar.)
- **Tasarımın tanılanabilirliği** (sanal baskı, belirsizlik ~1 °C model hatası ve ~52 bağımsız değer varsayımıyla):
  bugünkü yapı 6 parametre: kapasite ±%0.8, fan ±%2.7, CRAD ±%5, R_HB ±%14, C(T) ±%14, R31 ±%20, ilişkili çift yok
  (yalnız deney9: fan bilgisiz). Yukarı adımlar eklenmeden önce R31 ±%28, R31~R_HB 0.91. S3d: EPS3 ×2.25, CRAD ±%39,
  CRAD~EPS3 −0.96, CRAD~HA2_FAN 0.98 → kartuş ve blok kaybı tek baskıda zayıf ayrılıyor (T3 ölçülmüyor); gerçek veride
  deney9 + 14a + 14b birlikte EPS3 ×1.14 verdi → S3d sınanacaksa kalibrasyon baskısı deney loglarıyla birlikte.
- **`benchmark/baseline_snapshot.py`**: `--save NAME` Eylül (taze), ayar ve sınav (canlı başlangıç) her logun faz
  skorlarını, alarm sayılarını, son k / k_fil'i ve kod sürümünü `benchmark/baseline_NAME.json`'a yazar; `--check NAME`
  farkları listeler. v0.3 refactor'unun "v0.2 skorlarını birebir üret" şartı bununla. Sınav yalnız özdeşlik denetimi.
- **`yazici/BASKI_KUYRUGU.md`**: bekleyen tüm baskı/deneyler (Pause/Resume, gölge mod baskıları + ikize yararlı baskı
  önerileri, deney15, kalibrasyon baskısı, K38 deploy, iki etiket) ve deney öncesi/sonrası durum yedekleme.

## K42 — Yol haritası: baskılar ve diğer filamentler (2026-10-20 gece, PLAN)
Sıra: v0.2 kapanış (Pause/Resume, 5–10 PETG, deney15, K38 deploy, 2 etiket, `v0.2` etiketi) → v0.3a refactor (baskısız:
profil + kalibrasyon dosyası, İngilizce adlar, göreli sıcaklık eşikleri; `baseline_snapshot --check` IDENTICAL) → v0.3b
PETG kalibrasyon baskısı (fit + kapı, S3d kararı) → v0.3c malzemeler → v0.4 ikinci yazıcı. Baskı listesi:
`yazici/BASKI_KUYRUGU.md`.
Kodun PETG'ye bağlı yerleri: (1) `ADAPT_TMIN` / `ENERGY_TMIN` 230 °C → PLA (200–215) için ikiz hiç öğrenmez ve alarm
vermez; öneri: hedefe göreli (ör. hedef − 15 °C), eski loglarla sınanır (baskısız); (2) model 235–245 °C'de doğrulandı
→ malzeme başına kalibrasyon baskısı (`calibration_print.py --temp 210 / 255`); (3) fan modeli %20–40'ta → deney15 +
kalibrasyon fan merdiveni %100'ü ölçer (PLA); (4) `K_FIL` PETG ısı kapasitesine sabit, k_fil çapası 1.33 (PETG/TPU
≈ aynı, K27) → PLA/ABS'de 3–5 baskıyla doğrulanır, malzeme tablosu v0.3; (5) `T_AMB` 25 sabit → kapalı kasada ABS/ASA
kapsam dışı. Fiziksel sınırlar: PLA'da filaman ısısı (T − T_oda) 210 °C'de 245'in ~%84'ü → aynı akışta tam kesinti
eşiğe daha geç ulaşır; `printer.cfg` `max_temp: 260` → üst sınır ~255 °C (PC, naylon kapsam dışı).
**K42 ek:** elde yalnız PETG ve TPU (kullanıcı, 20.10). Kalibrasyon baskısı ekstrüzyonsuz → 210 ve 255 °C kalibrasyonu
filamentsiz yapılır (model doğrulaması). 230 °C altı baskı durumu TPU'yu 220–235 °C'de basarak sınanır (göreli eşik).
PLA/ABS baskı içi doğrulaması (k_fil çapası, %100 fanla baskı, tespit hassasiyeti) v0.4 test kullanıcılarına kalır.

## K43 — Etiketler, ENERGY_SETTLE reddi, closed_loop PID geçmişi (2026-10-21, kullanıcı onayları)
- **Etiketler** (`etiketler.csv` 30 → 37, göreli yolla orijinal loglara): 0810_sonunda_basarili, 0810_2135, 0810_1804
  (16 s ve 486 s), 1510 goofy bust → "-"; 0810_duz_baski_x_takildi → "-" (kullanıcı: 19:53 işi tamamlandı; alarm
  19:56:22, ilk katman başı; X takılmasının zamanı bilinmiyor); 2909 havada baskı → B (ayar). 1310 bakım testi (C mi
  "-" mi) kullanıcı kararını bekliyor (`etiket_onerileri.csv`'de tek satır). Rapor (`--extra loglar/pi`): etiketli
  arıza 14/16 yakalandı (medyan 26 s), duraklatma 4/16, **yanlış duraklatma her sette 0**; sınav yanlış alarm
  0.155 / baskı saati (değişmedi; 10'un 8'i artık doğrulanmış "-", 2'si 1310).
- **`ENERGY_SETTLE` 90 s adayı REDDEDİLDİ** (K37; kullanıcı onayı): yanlış alarmlar eski logların yanlış başlangıç
  k'sından; bugünkü sistemde (18.10+) bu tip alarm yok; tolerans genişletmek kök nedeni gizlerdi.
- **`closed_loop.py` PID geçmişi** (bakımda tutulan modül, hata düzeltmesi, kullanıcı onayı): 28.09'dan beri hep
  40.262 / 12.201 / 33.216 varsayılıyordu. Pi'deki SAVE_CONFIG yedeklerinden (printer-YYYYMMDD_HHMMSS.cfg, kaydetmeden
  ÖNCEKİ içerik): 08.10 17:50:33'e kadar 40.837 / 13.612 / 30.628, 13.10 11:06:51'e kadar 40.262 / 12.201 / 33.216,
  sonra 38.530 / 12.232 / 30.342 (bakım). `PID_HISTORY` + `pid_gains_at(t)` (yerel saat, Europe/Istanbul);
  `simulate` logun başlangıç zamanının katsayılarını kullanır; varsayılan = güncel. Etki: ayar seti kapalı çevrim
  doğrulaması değişmedi (güç rms 1.47 W, sıcaklık rms 1.11 °C; katsayılar ~%5 farklı, kapalı çevrim duyarsız).
  `gcode_plan.py` katsayıları printer.cfg'den kendisi verdiği için etkilenmez. (deney14b ısınma 96 / 47 s: closed_loop
  `max_power` 1.0 varsayar, o deneyde 0.6 — bilinen istisna.)
**K43 ek (21.10, kullanıcı):** 1310 bakım testi → C (ikiz ısıl yoldaki gerçek değişimi 29 s'de yakaladı). Etiketler 38;
rapor: etiketli arıza 15/17 yakalandı (medyan 26 s), duraklatma 4/17, yanlış duraklatma 0; sınav yanlış alarm
0.155 → 0.093 / baskı saati (8 yanlış, hepsi doğrulanmış "-"), tümü 0.100. Sınavda etiketsiz olay kalmadı; ayarda
3 kısa olay etiketsiz (2909 benchy1 1410 s / 17 s, 1510 gyroid küp 305 s / 20 s ve 345 s / 29 s; dosya adları
"ariza_yok", baskılar sağlam — etiketlenirse "-"). `etiket_onerileri.csv` boşaltıldı.

## K44 — deney15: fan eğrisi bakım sonrası (2026-10-21, ANALİZ, MODEL DEĞİŞMEDİ)
Log `loglar/deneyler/deney15_fan_egrisi.csv` (Pi `realtime_log_ws_onceki_20261021_1056.csv`, 09:06 başlangıç,
complete). 20.10 gece önce yarıda kesilen bir deneme (pause/cancel; park X≈0 Y220 Z+2 doğrulandı, havada) k'yı
1.007 → 0.917 indirdi; durum geri yüklenmeden deney15 ve ardından PETG sıcaklık kulesi (10:56) başladı (k 0.926) →
kule bitince geri yükleme.
Her tutmanın son 90 s ortalama ısıtıcı gücü (245 °C fan 0: 17.34 W, iniş 17.34; tekrarlanabilirlik ≤ 0.1 W):
245 °C fan %15 / 20 / 25 / 40 / 60 / 100 → +1.09 / 1.19 / 2.93 / 4.38 / 6.15 / 8.04 W (iniş %60 6.23, %25 2.96);
215 °C (fan 0 14.21 W) %25 / 40 / 100 → +2.32 / 3.57 / 6.52 W. Model (k=1) 0 / 0.65 / 1.67 / 3.13 / 4.36 / 6.08 W →
fan etkisi 1.3–1.8× az tahmin, eşik çok yüksek (%15'te model 0, ölçülen +1.1 W).
Fit (ΔP = HA2_FAN·((f − F0)/(1 − F0))^EXP·(T2 − T_oda)): HA2_FAN 0.0293 → 0.0369 (+%26), FAN_F0 0.191 → 0.138, FAN_EXP
0.508 → 0.520 (aynı: zorlanmış konveksiyon h ∝ hız^0.5 korunuyor); rms 1.23 → 0.35 W. Uymayan tek nokta %20 (1.19 / fit
2.04): blower %15–20'de düzgün dönmüyor olabilir (baskılarda ≥ %25 kullanılıyor). Deney8'in "fan 1.2–1.4×" bulgusu ve
K39'un "%100 çarpanı %25–40'a taşınmıyor" bulgusu bununla açıklanıyor: eşik + genlik birlikte değişmiş (bakım, kanal).
MODELE ALINMADI: baskıda k_fil fan hatasını kısmen telafi ediyor (çapa 1.33 değişir) → kabul kapısı; v0.3'te
kalibrasyon baskısı + S3d ile birlikte (PROFILE_DESIGN: fan eşiği/üssü kalibrasyondan).

## K45 — İlk gerçek kalibrasyon baskısı (2026-10-21, v0.3, ANALİZ, MODEL DEĞİŞMEDİ)
`yazici/calibration_245.gcode` 12:08–13:01 basıldı (başlangıç k 0.926: önceki havada deneylerden; sonra durum
13:05'te geri yüklendi, k 1.007). Log `loglar/deneyler/kalibrasyon_245_ilk.csv` (ayar). Aynı gün PETG sıcaklık kulesi
(10:56–12:05, Pi `..._1208.csv`) ve deney15 (K44).
`calibrate.py --params C_ALL,R31,R_HB,CRAD,HA2_FAN,FAN_F0,CAP_T_COEF`: 3419 örnek (~57 bağımsız), rms 5.88 → 1.83 °C
(log k 0.957). C_ALL 0.947 ±0.8 %, R31 ×1.03 ±18 %, R_HB ×1.00 ±13 %, CRAD ×0.97 ±5 %, HA2_FAN ×1.30 ±3 %, FAN_F0 0.186
±4 %, CAP_T_COEF ×1.25 ±10 %; ilişkili çift yok → tasarım gerçekte de sanal baskının öngördüğü gibi tanılanabilir
(K41), değerler bağımsız ölçümlerle tutarlı (deney14 C ×0.92; deney15 fan ×1.26).
Genelleme: Eylül TÜMÜ 3.53 → 4.31 (ısınma 2.32 → 7.29, varış 1.79 → 7.57; eski donanım); 14.10+ ayar 26 log (canlı
başlangıç) TÜMÜ 3.05 → 3.08: varış 5.33 → 4.33, tutma245 4.55 → 3.89, soğuma 4.96 → 3.72, geçiş 5.20 → 4.09 iyi;
ısınma 4.54 → 6.25, fanlı tutma 2.12 → 2.46 kötü. → K36 ödünleşimi gerçek kalibrasyonda da: ölçüm zinciri (baskı,
araç, tanılanabilirlik) ÇALIŞIYOR; v0.3'ün kalan engeli yalnız yapı (ısınmadaki fazla ısı; K40 S3d yolu).
Not: deney15'in tek başına fit'i FAN_F0 0.138 (FAN_EXP serbest) verdi, burada 0.186 (FAN_EXP sabit 0.508): eşik ile
üs birbirine bağlı; fan eğrisi v0.3'te ikisi birlikte, deney15 + kalibrasyon logu ortak fit edilmeli.

## K46 — USB kopması ikinci kez Pi'yi resetledi; K34 gerçek kesintide doğrulandı (2026-10-21, MODEL DIŞI)
13:19 civarı yazıcı–Pi USB kablosu kazara çıktı → Pi yeniden başladı (20.10 13:49'daki gibi). Servis 13:20:03'te
kendiliğinden başladı; `twin_state.json` sağlam (k 0.997, k_fil 1.33): K34 atomik yazma gerçek kesintide ilk kez
sınandı ve çalıştı (20.10'da dosya 0 bayta düşmüştü). Önceki log korundu (`..._1319.csv`). Kullanıcı baskıyı
(left-top, PETG, 2 sa 7 dk) yeniden başlattı; ikiz baskı başladıktan sonra açıldığı için G-code planı üretilmedi
(bilinen davranış). Donanım önerisi: USB'nin 5 V pinini bantla yalıtmak (kartın Pi'ye geri beslemesi / takma-çıkarma
anında besleme düşmesi bilinen sebep) ya da Pi adaptörünü kontrol.

## K47 — Gerçek baskıda Pause/Resume ve ilk eksen kayması yakalandı (2026-10-21)
PETG left-top (`loglar/baskilar/2110_1320_petg_left_top_kayma.csv`, sınav; Pi resetinden sonra yeniden başlatıldı,
G-code planı yok). 14:11:18 baskı ortası Pause → park X≈0 Y220 Z+2, 14:11:26 Resume → baskı devam etti: **park makrosu
gerçek baskıda doğrulandı** (K32 kapandı). İlk katman köşeleri kalktı: z ≤ 0.35 eksik güç medyan +1.03 W (p95 +1.64;
eşik altı, sarı aday). 15:16:56 GUC_AZALDI 21 s +3.2 W z 6.3 (sınıflandırıcı "en olası B"); kullanıcı 15:22'de "tarrr"
(eksen kaydı) duydu, 15:22:48 GUC_AZALDI 22 s +3.1 W z 6.6, 15:23:02 durdurdu. Etiket 15:22:00–15:23:02 B (sınav):
kayma → nozzle parçanın yanına/havaya → baskıya giden ısı azalır. 15:17 olayı olası öncül (kalkmış köşeye takılma?),
kanıtsız → etiketsiz. CLAUDE.md'deki "mekanik hatalar ısıl olarak görünmez" yargısının bir istisnası: kayma
nozzle'ı temassız bırakırsa ısıl iz var (kısa, < 150 s → gölge duraklatma yok).
Yan bulgu: KAYIP_AZALDI 13:38'den baskı sonuna kadar aktif (resmi alarm 9737 satır): k_ref 1.045 (13.10 bakım sonrası)
eskimiş, bugünkü k 0.953–0.997, bant alt sınırı 0.965; kabul kuralı (30 dk, 0.02 aralık) k 0.04 gezindiği için
devreye girmedi → normal baskıda sürekli kırmızı. Ayrı konu: referans yenileme (kabul aralığı / bakım onayı).

## K48 — Benchy fan %40 / %60 çifti; çatı kusuru yakalandı, topak eşik altı (2026-10-21 akşam)
22:02 1. deneme (fan %25): tutunmadı, nozzle'a kocaman topak (kullanıcı); 2.–6. katman eksik güç 60 s ortalaması
+1.6…+1.9 W, EŞİK ALTI, alarm yok → etiket A|C (ayar; 25.09 topak emsali): **sarı seviyenin ilk temiz, gözle doğrulanmış
örneği** (gerçek, sürekli, ~1.5 dk). 22:14–22:30 üç kısa deneme ilk katmanda iptal (tutunma), iz yok (−0.6…0 W).
22:30 benchy fan %40 (Orca min = max = %40), tamamlandı: alarm yok, eksik güç ±0.2 W, k_fil 1.16 (sınav).
23:07 benchy fan %60, tamamlandı: çatı (z 36–41) boşluklu, üstü düz değil (kullanıcı) → GUC_AZALDI 23:38, 47 s,
+3.1 W (60 s ortalama en çok +2.52) → etiket B (ayar); ilk katman +1.7 W (kusur bildirilmedi, etiketsiz); k_fil 1.11.
Aynı parça iki fan seviyesinde: k_fil %40 1.16, %60 1.11 (fan arttıkça k_fil biraz düşüyor; deney15'e göre model fan
etkisini az tahmin ettiği halde — baskıda fan havasının parçaya/nozzle'a etkisi tutmadan farklı; fan eğrisi
değişikliğinde (K44) bu çiftle sınanacak).
Bugünkü sistem karnesi (`report_v02 --extra loglar/pi --since 2026-10-18`): 44 log, 22.2 baskı saati; etiketli arıza
5/6 yakalandı (medyan 28 s; kaçan = eşik altı topak), duraklatma 2/6, yanlış duraklatma 0; sınav yanlış alarm
0.106 / baskı saati (tek olay: sol-üst 15:17 öncülü, etiketsiz).

## K49 — v0.2 kapanış analizleri: aktif duraklatma, KAYIP referansı, sıcaklık kulesi, sarı taslak (2026-10-22)
**1. Aktif duraklatma (karar kullanıcıda):** arşiv raporu (`report_v02 --extra loglar/pi --list`): 160 log, 66.5 baskı
saati; GUC_AZALDI 52 olay, süre medyan 37 s, %90 116 s; 150 s'yi geçenlerin hepsi gerçek arıza (havada baskı 286 s,
stand2 246, deney10 241, deney11b 250) → gölge duraklatma 4, yanlış 0; etiketli en uzun zararsız 83 s (TPU küp) → 67 s
pay ("en uzun yanlış 119 s" görünen 08.10 benchy K28'de kullanıcı onaylı gerçek, etiketsiz). Etiketli arıza 17/20
(medyan 28 s). Bugünkü sistem (18.10+): 22.2 baskı saati, 5/6, yanlış duraklatma 0. Pi'de normal baskı 11.
Uçtan uca test (scratchpad `aktif/aktif_test.py`: sahte Moonraker + sahte HTTP, PAUSE_MODE aktif): deney10 logunda
tam 1 `POST /printer/print/pause` (HTTP 200, "duraklatma istegi gonderildi"), temiz benchy %40 logunda 0 istek.
Park X0 Y220 gerçek baskıda doğrulandı (K47). → Teknik engel yok; öneri: `PAUSE_MODE = "aktif"`, PAUSE_AFTER 150 s.
**2. KAYIP referansı:** k_ref 1.045 14.10'da durum dosyasına elle konmuş, kabul hiç tetiklenmemiş. 19.10'un 7 baskısında
k 1.003–1.020, KAYIP 0; KAYIP yalnız havadaki deneylerden sonra (geri yükleme ile düzeldi) ve sol-üst baskısında
(k 0.997 → 0.942, sıcak sürenin %30'u). Sol-üst'te k'nın düşüşü kalkan köşelerle uyumlu (fansız ilk katmanda baskıya
giden ısı sabit → eksik ısı k'ya yazılıyor). Yeniden oynatma k_ref 1.007 ile: KAYIP %30 → %0, GUC olayları aynı
(kayma yakalanıyor). Öneri: kod değil, durum dosyasında k_ref → 1.007 (bir kez, "bakım onayı"; sudo ister).
**3. PETG sıcaklık kulesi** (`loglar/baskilar/2110_1056_petg_sicaklik_kulesi.csv`, sınav; canlıda k 0.926 ile
başladı): k0 1.00 ile yeniden oynatma alarm 0. Kat (hedef, eksik güç medyan, p95, k_fil sonu): 250 +0.18/+1.46/1.28,
245 +0.13/+0.48/1.26, 240 +0.35/+0.95/1.23, 235 +0.35/+0.95/1.20, 230 +0.59/+1.05/1.20 → baskı içi hedef değişimi
sorunsuz; sıcaklık düştükçe eksik güç hafif artıyor, k_fil izliyor (baskıya giden ısı (T − T_oda)'dan biraz hızlı
azalıyor). 230 katı ENERGY_TMIN sınırında (K42 göreli eşik).
**4. Sarı seviye taslağı** (`scan_subthreshold.scan`, ≥1 W 60 s ortalama ≥60 s; 19 baskı, gerçek/sağlam bilinen):
zararsız ilk katman tümsekleri ilk ekstrüzyondan 0.5–0.8 dk sonra başlıyor (76–197 s, 1.20–1.39 W); gerçek ilk katman
kusurları daha geç (LCD 7.6 dk) ya da çok uzun (sol-üst köşeler 626 s, 1.73 W). PETG'de zararsız tepeler 1.17–1.45 W
(benchy %40 1.45, kule 1.17–1.44), gerçekler 1.21–1.97 W. Aday ölçüt "PETG, ≥1.5 W, ≥70 s, ilk 1.5 dk hariç": gerçek
7 olayın 5'i (Pencil, topak, sol-üst kayma öncesi 3 olay), 6 PETG zararsızın 0'ı; kaçan LCD (1.21), sol-üst 86. dk
(1.41). TPU'da ayrım yok (stress ball 1.88, gyroid periyodik 2.37). Sol-üst'te kaymadan önceki 10 dk'da (z 6.0–6.6,
~15:11–15:21) üç eşik altı olay → ikiz kaymanın öncülünü görüyordu. KARAR YOK: örnek az, aşırı uyum riski.

## K50 — Duraklatma AKTİF; KAYIP referansı 1.007 (2026-10-22, kullanıcı onayı)
K49'un iki önerisi onaylandı. (1) `PAUSE_MODE = "aktif"`: GUC_AZALDI 150 s kesintisiz + baskı yazdırılıyorsa ikiz
Moonraker'a `POST /printer/print/pause` gönderir (park X0 Y220, K32/K47). Dayanak K49: 66.5 baskı saatinde 4 duraklatma,
hepsi gerçek, yanlış 0; uçtan uca test 1 istek / 0 istek. Deploy kullanıcıda. Aktif modda ilk duraklatmalar
izlenir; yanlış duraklatma olursa log + olay K'ye yazılır, gerekirse `"golge"`ya dönülür. (2) Pi durum dosyasında
k_ref 1.045 → 1.007 (kod değişmedi; sol-üst yeniden oynatma KAYIP %30 → %0). Unity: `duraklat` sütunu zaman
çubuğunda işaretlenecek (CLAUDE.md'deki not; ayrı iş).
**K50 ek (22.10 00:15):** deploy (kod `1707732c`, aktif) ve k_ref 1.007 yapıldı; servis yeni referansla başladı (KAYIP bandı
0.927–1.087). Not: kabul kuralı 21.10'da iki kez kendiliğinden tetiklenmişti — 11:32 havadaki deneylerin düşürdüğü k ile
(0.933; 13:05 geri yüklemeyle geri alındı) ve 14:18 sol-üst baskısında kalkan köşelerin düşürdüğü k ile (0.956) →
kural çalışıyor ama deney ve sorunlu baskı seviyelerini "yeni normal" sayabiliyor (ayrı konu: deneylerde KAYIP/öğrenmeyi
dondurmak ya da kabulü yalnız sağlam baskılarla sınırlamak). Durum düzeltme yardımcısı `pi/set_kref.py` (servis
durmuşken: `python3 ~/ender3-twin/set_kref.py 1.007`); PowerShell'den iç içe tırnaksız çalıştırılır.

## K51 — v0.2 kapandı (2026-10-22, kullanıcı kararı); v0.3 başladı
"Bitti" ölçütü karşılandı (ayrılmış sette yanlış alarm 0.11 / baskı saati ve gecikme raporlandı; duraklatma aktif, K50).
Karne donduruldu: `benchmark/baseline_v0.2.json` (kod `1707732c`; Eylül 9, ayar 49, sınav 57 log). README tablosu
(KLIPPER ZAMANLI TÜMÜ): Eylül 3.62 / 0 alarm, ayar 3.43 / 17, sınav 3.54 / 19 (setler v0.1'den büyüdü; model aynı).
`baseline_v0.2-aday.json` kaldırıldı. Git etiketi `v0.2` (yerel; push kullanıcıda). Sürüm notu
`release/RELEASE_NOTES_v0.2.md`. v0.3'e taşınanlar: gözetimsiz çalışma (Pi'de v0.2 koduyla sürüyor) ve v0.1 demo
videosu (v0.3 sonunda; yeni gerçek olaylar daha iyi malzeme). v0.3 sırası: refactor (profil yükleyici, İngilizce
tanımlayıcılar, göreli sıcaklık eşikleri; her adım `baseline_snapshot --check v0.2` IDENTICAL, ayrı dalda, Pi'ye
ancak doğrulanınca), sonra kalibrasyon dosyası, sonra yapı (S3d + fan eğrisi) kabul kapısından.

## K52 — v0.3 adım 1: yazıcı sayıları dosyadan (2026-10-22, dal `v03-refactor`, DAVRANIŞ NÖTR)
`realtime_websocket.load_printer_numbers()`: sabitler kod varsayılanı olarak yerinde; ardından varsa `profile.toml`
(kullanıcının bildiği: `room_c`, `hotend.heater_power_w`, `part_fan.threshold/exponent`, `power.bed_sag`) ve
`calibration.json` (`params`: C1 C2 C3 R31 R_HB HA1 CRAD HA2 HA2_FAN FAN_F0 FAN_EXP CAP_T_COEF K_FIL) modül
değişkenlerini değiştirir; T_AMB_K yeniden hesaplanır. Bozuk dosya raporlanır, yok sayılır (ikiz çalışmaya devam eder);
bilinmeyen parametre raporlanır. `evaluate` override'ları aynen çalışır (yeniden yüklemeden sonra uygulanıyor).
`code_version` hash'i profil + kalibrasyon dosyalarını da kapsar (dosya yoksa eskisiyle aynı). Açılışta konsol
"yazici sayilari: ..." satırı. Dosyalar git dışı (`config.toml` gibi); `profile.example.toml` ve
`calibration.example.json` Ender'in v0.2 değerleri (izleniyor). `deploy.ps1` varsa ikisini de taşır;
`pi/set_kref.py` pi/ klasöründen de çalışır.
Doğrulama: profil + kalibrasyon dosyasıyla `baseline_snapshot.py --check v0.2` → IDENTICAL (858 satır; v0.3 "bitti"
ölçütünün ilk yarısı). Ters test (kopya klasörde, Eylül): kalibrasyonda C1 2.0 → 2.2 TÜMÜ 3.53 → 4.22; dosya yokken
3.53 = dosyayla 3.53 → yükleyici etkili ve nötr.

## K53 — v0.3 adım 2: İngilizce tanımlayıcılar (dil geçişinin 3. adımı) (2026-10-22, dal `v03-refactor`, DAVRANIŞ NÖTR)
Önceki adımlar (dışa açık adlar K24, yorumlar) işin çoğunu yapmıştı: 1535 tanımlayıcının yalnız ~25'i Türkçe ve iç.
Belirteç (tokenize) düzeyinde yeniden adlandırma (yorumlar, diğer dizgiler, biçim dokunulmadı; betik scratchpad
`rename/rename.py`), 7 dosyada 169 değişiklik. Adlar: T_cam/C_CAM/H_CAM/l_cam/Tcam → T_glass/C_GLASS/H_GLASS/l_glass/
Tglass; GECMIS_FILE → HISTORY_FILE; TAHMIN_COLS/TAHMIN_DIR/YOL_TOL → PLAN_COLS/PLAN_DIR/TOOLPATH_TOL; yerel etiket/deney/
guc/sure → alarm_note/experiment/power_alarms/duration_txt. İç anahtarlar (tam dizgi): ikiz mesaj sonucu yeni_sicaklik/
senkron/ariza_basladi/ariza_bitti/k_kabul → new_temperature/resynced/faults_started/faults_ended/k_accepted;
fault_classifier kategori/kodlar/notlar/oran/uygun/neden → category/codes/notes/ratio/fits/reason; closed_loop
tutma_dk/guc_bias/guc_rmse/P_gercek/doyum_*/isinma_* → hold_min/power_bias/power_rmse/P_real_mean/sat_*_pct/heat_*_s.
DOKUNULMAYANLAR (veri sözleşmesi): CSV sütunları (T_yeni, ariza, anomali, eksik_guc, duraklat, malzeme …), plan CSV
sütunları (akis, akis_anlik, katman_z, tip; Unity PlanHistory okur), setler/etiketler/twin_gecmis sütunları (dosya,
baslangic_s, bitis_s, beklenen, gozlenen, oturum, k_son, sure_dk …), evaluate faz adları ve skor sütunları (faz,
sure_s …), telefon sayfasının JSON anahtarları (bakim …), durum dosyası anahtarları, alarm kodları.
Doğrulama: `baseline_snapshot --check v0.2` IDENTICAL; bed_model skorları, closed_loop --set calibration,
fault_classifier --labels, session_history, gcode_plan (CSV) önce/sonra birebir (plan çıktısında yalnız geçen süre ve
dosya yolu); canlı döngü sahte Moonraker + sahte HTTP (deney10, 30×): 7006 = 7006 satır, time/code_version dışında tüm
sütunlar aynı, kategori + duraklatma + tek pause isteği aynı.
Ayrıca (ayrı commit): `fault_classifier --labels` saati geri giden logda (1310 bakım testi, Klipper yeniden başladı)
zaman ızgarası boş kalıp çöküyordu → "ATLANDI (saat geri)". Sınıflandırıcı yeni etiketlerde zayıf (sınav 6/20 doğru,
4 kısmen; ayar 13/21): bilinen sınır, bakımda tutulan modül, ayrı konu.

## K54 — v0.3 adım 3: sıcaklık eşiği hedefe göreli (2026-10-22, dal `v03-refactor`, MODEL DEĞİŞİKLİĞİ — KAPI)
`hot_threshold(target) = max(HOT_FLOOR 180, target − HOT_BELOW_TARGET 15)`; hedef yok / ≤ 0 ise eski sabit
ADAPT_TMIN 230. Tutma öğrenmesi, baskı öğrenmesi (`KLossLearner.t_hot`), eksik güç (`EnergyMonitor.t_hot`) ve KAYIP
kabul sayaçları bu eşiği kullanır (Twin her adımda hedeften ayarlar; metot imzaları değişmedi). PETG 245 → 230 (aynı),
250 → 235, TPU 235 → 220, PLA 210 → 195; 150 °C ön ısıtma → 180 (K11'in reddettiği ön ısıtmadan öğrenme dışarıda).
Kapı: (1) fiziksel: "baskı sıcaklığı" malzemeye bağlı, sabit 230 PLA'yı hiç kapsamıyordu (K42). (2) ayar (canlı
başlangıç) TÜMÜ 3.43 → 3.32; boşta 1.84 → 1.83, ısınma 4.17 → 3.83, varış 4.91 → 4.66, tutma245 4.07 → 4.04, fanlı
tutma 3.12 = 3.12, diğer tutmalar 3.95 → 3.45, soğuma 4.83 → 4.71, geçiş 4.75 → 4.46 — kötüleşen faz yok. (3) Eylül
fazları birebir aynı (Eylül baskıları 245). (5) etiketli arızalar ayarda aynı (report_v02 yalnız ayar, eski eşik
`hot_threshold → 230` yamasıyla: 13 GUC olayı, 10/12 yakalandı, yanlış duraklatma 0 — iki koşu birebir); yapay yavaş
arıza testi KOŞULMADI (araç eski oturumun scratchpad'inde). (6) tek değişiklik. (4) sınav: kullanıcı onayından sonra.
Yan etki: ayardaki "arıza" sayısı 17 → 26, artışın tamamı KAYIP ve dört tanı deneyinde (deney9 4 → 7, deney14b 1 → 4,
deney15 2 → 4, kalibrasyon 1 → 2): ikiz artık 200–215 °C havadaki tutmalardan da k öğreniyor ve havadaki tutmalar k'yı
çekiyor (K44/K47). GUC yok, duraklatma riski yok; deneylerde öğrenmeyi dondurma fikri (K50 notu) daha anlamlı.
PLA davranışı bu yazıcıda doğrulanamaz (filament yok): TPU'yu 220–235 °C'de basmak (baskı kuyruğu) gerçek donanımda
230 altı sınamasıdır.
**K54 sınav (22.10, kullanıcı onayıyla):** sınav (canlı başlangıç) TÜMÜ 3.54 = 3.54, alarm 19 = 19; fazlar aynı ya da
±0.01 (diğer tutmalar 4.37 → 4.36, soğuma 4.39 → 4.40, geçiş 5.24 → 5.23). Kapı tamam → `v03-refactor` `main`'e
birleştirildi (adım 1–3). Not: adım 3 davranış değiştirdiği için `baseline_v0.2.json`'a karşı `--check` artık
IDENTICAL vermez (beklenen); v0.2 karnesi v0.2 kodunun referansı olarak kalır, yeni karne v0.3 sonunda.
**K54 yapay yavaş arıza (22.10, kapı 5'in eksik yarısı):** araç artık kalıcı: `benchmark/slow_fault_test.py` (K17/K27
yöntemi: ölçülen ısıtıcı gücü X W rampayla azaltılır, baskı sonuna kadar sabit; canlı başlangıç; yakalama = temiz
oynatmada olmayan yeni GUC olayı; noktalar fan açılınca ve baskı ortası, baskı rampa + 5 dk sürmüyorsa atlanır;
`--variants new,old`, old = sabit 230 °C). Ayar seti, 57 senaryo:
| yer | arıza | yeni (K54) | eski (230) |
|---|---|---|---|
| fan açılınca | 3 W / 10 dk | 8/20 | 7/20 |
| fan açılınca | 4 W / 30 dk | 13/13 | 12/13 |
| baskı ortası | 3 W / 10 dk | 17/18, 8.7 dk | 17/18, 9.0 dk |
| baskı ortası | 4 W / 30 dk | 6/6, 20.8 dk | 6/6, 20.8 dk |
Gerçek baskıların hepsi (PETG ve TPU) iki varyantta birebir aynı. Değişen yalnız düşük sıcaklık bölümü olan iki tanı
deneyi ve ikisi de yeni lehine: deney15 4 W/30 dk yakalandı (33.8 dk; eski yutuyordu), kalibrasyon baskısı 3 W/10 dk fan
açılınca yakalandı (44.9 dk, geç) ve ortada 22.3 → 18.7 dk. Eski yakalanıp yenide kaçan senaryo YOK → kapı 5 tamam.
Fan açılınca 3 W/10 dk'nın 12/20 yutulması K27'deki ESKİ zayıflık (baskı başında k_fil belirsizliği büyük), K54'le
ilgisi yok; aday (P0_FIL ↓ / boşta büyümeye tavan) hâlâ açık.

## K55 — Baskı başında yavaş arıza yutma: tanımlanabilirlik sınırı, model değişikliği YOK (2026-10-22)
Soru (K27'deki eski zayıflık): fan açılınca başlayan 3 W/10 dk yapay arızanın 20'de 12'si yutuluyor. Varyantlar
`benchmark/slow_fault_test.py` yöntemiyle ayar setinde (fan açılınca 3 W/10 dk; diğer üç senaryo hep tam ya da ±1):
| varyant | yakalanan | ayar TÜMÜ (canlı baş.) | arıza |
|---|---|---|---|
| bugünkü | 8/20 | 3.32 | 26 |
| boşta saat birikimi 12 sa (canlıdaki durum, aşağıda) | 7/20 | – | – |
| Q_FIL ×0.5 / ×0.25 | 8/20 / 8/20 | – | – |
| P0_FIL 0.10² / 0.07² / 0.05² | 10 / 12 / 12 | – | – |
| K_FIL_MIN 0.8 → 1.0 | 9/20 | 3.33 | 26 |
| K_FIL_MIN 1.0 + P0 0.10² | 10/20 | 3.34 | 28 (fanlı tutma 7 → 9) |
| K_FIL_MIN 1.0 + P0 0.07² | 12/20 | 3.36 | 29 (fanlı tutma 7 → 10) |
İzleme (coffee buddy): arıza 10. dk'da tam 3 W'a varınca pencere yeniliği yalnız −2.1 W (k_fil ~0.3 W, k ~0.2 W
yutmuş, baskının kendi başlangıç sapması ±0.5 W) → eşik 2.5 W'ın altında. Sonuç: 3 W, eşiğin yalnız 0.5 W üstünde;
baskı başında bu kadar yavaş gelen bir sapma güç sinyalinde "farklı geometri" ile ayırt edilemiyor (çapadan sonraki
gerçek baskılarda öğrenilen k_fil 1.11–1.60, yani meşru baskı farkı ~±1 W). Yutmayı azaltan her ayar (P0 ↓)
fanlı baskılarda yanlış alarmı artırıyor — K17'deki Q_FIL ödünleşiminin aynısı. Fiziksel taban K_FIL_MIN = 1.0 (fan
açıkken baskıya giden ısı filamanı ısıtmaktan az olamaz; yüksek akışta eritme sınırı hariç, maxflow 1.13) zararsız
ama kazancı 1 senaryo → şimdilik UYGULANMADI. Tespit sınırı (ayar seti): hızlı arızalar ≥ 2.5 W; yavaş arızalar
baskı ortasında 3 W, baskı başında ~4 W. README sınırlamalarına yazılacak (v0.3 belge adımı).
Yan bulgu (hata, küçük): `anchor_kfil` P'yi P0_FIL'e döndürüyor ama Kalman saatini (`t_kal`) sıfırlamıyor → canlıda
yeni baskının ilk penceresi önceki güncellemeden beri geçen boşta süre kadar Q_FIL ekliyor (gece ~+0.03, P0'dan büyük).
Yeniden oynatmada görünmüyor (baskı başına loglar `t_kal = None` ile başlıyor); 12 sa'lik boşluk benzetimi 8 → 7/20.
Düzeltme tek satır (`anchor_kfil` içinde `t_kal = None`), canlıyı yeniden oynatmayla aynı yapar.
Araç: scratchpad `yutma/variants.py` (geçici; varyant söz dizimi P0= Q= kmin= gap=).
**K55 düzeltme UYGULANDI (22.10, kullanıcı onayıyla, hata düzeltmesi):** `anchor_kfil` Kalman saatini de sıfırlıyor.
Yalnız log ortasında baskı başlayan üç eski çok baskılı logda (1310, 1410, 1710) ±0.002 düzeyinde fark; ayar (canlı
baş.) TÜMÜ 3.32 = 3.32, arıza 26 = 26 (yalnız soğuma bias −2.31 → −2.30); sınav 3.54 = 3.54, 19 = 19; Eylül yapı gereği
aynı (print_state yok); `report_v02` etiket raporu birebir; yapay yavaş arıza 8/20, 13/13, 17/18, 6/6 aynı. Canlıda
etkisi: her baskı gerçekten P0_FIL belirsizliğiyle başlar (önceden gece boyunca biriken Q_FIL eklenerek).
**K55 ek — sol-üst (21.10) k_fil düşüşü yutma mı? (22.10 gece):** baskıda fan açıldıktan sonra k_fil 1.375 → 1.152
(14:00 → 15:20) indi, eksik güç +0.1…+0.4 W kaldı. 10 dk'lık dilimlerde: düşüşün ilk yarısı fanın %25 → %40–46'ya
çıktığı 14:30–14:50'ye, ikinci yarısı akışın 2.1 → 3.9 mm/s'ye çıktığı 15:00 sonrasına denk geliyor; ikisi de bilinen
meşru yön (K48: fan ↑ → k_fil ↓; SpeedTest: akış ↑ → k_fil ↓). Köşelerin kalkmasına bağlamak için ayırıcı bir iz yok
→ gerçek bir yutma örneği SAYILMADI (etiket değişmedi). Belge: README sınırlamaları ve "Not detected" tablosu
(baskı başı yavaş arıza, nozzle'ı parçanın yanında bırakan kayma görünür), ROADMAP v0.3 ilerleme listesi.

## K56 — `calibrate.py --write` (2026-10-22, model dışı araç)
`--write PATH [--force]`: fit sonucunu ikizin okuduğu biçimde yazar (`PROFILE_DESIGN.md`): `params` = bütün
`CALIBRATED` sabitleri (fit edilenler yeni değerle, diğerleri şu an geçerli olan: kod ← profile.toml ← calibration.json),
ayrıca `fitted`, `uncertainty_log_factor` (bilgi yoksa null), `fit_rms_c`, log başına `k_logs`, `source_logs`,
`code_version`. Var olan dosyanın üstüne `--force` olmadan yazmaz; canlı `calibration.json`'a kendiliğinden yazmaz
(fit edilmiş dosya model değişikliğidir, kapıdan geçer, sonra elle kopyalanır). Sınama: `--params ""` ile yazılan
dosya bugünkü 13 değeri BİREBİR veriyor (float repr); kalibrasyon + deney14a fit'i (prior 0.3) ikizin
`load_printer_numbers`'ından notsuz geçti. O fit UYGULANMADI (K45/K40: ısınma–soğuma yapı sorunu, kapı gerekli).

## K57 — Tabla sayıları da profil/kalibrasyondan (2026-10-22, davranış nötr)
`load_printer_numbers` tabla ikizinin sayılarını da `bed_model` modülüne uygular: profil `[bed] heater_power_w` →
`P_BED`, `room_c` → tabla `T_AMB` de (önceden yalnız hotend'e gidiyordu: profilde oda 22 yazılsa tabla 25'te kalırdı —
iki ikizde iki oda); `calibration.json` `params` içindeki C_AL C_GLASS R_AC H_AL H_GLASS EPS_A tablaya. Tek yükleyici,
tek yer. `bed_model.py`'nin kendi `__main__` değerlendirmesi yine kod değerleriyle (yazarın logları). Sınama:
`baseline_snapshot --check` (değişiklik öncesi karne) IDENTICAL; sahte profil (oda 22, tabla 200 W) + kalibrasyon
(C_AL 400) doğru modüllere yüklendi. `profile.example.toml`'a `[bed]` eklendi; Pi'deki profile.toml'da yok → değer aynı.

## K58 — Kod GPL-3.0 ile açılır, tek public repo (2026-10-22, kullanıcı kararı, MODEL DIŞI)
**Karar:** kod reposu v0.3 kapanışında public olur, lisans GPL-3.0. Ayrı vitrin reposu (`showcase/`) ve `-core`
yeniden adlandırması iptal: tek repo (`batu63562/ender3-hotend-twin`) README + kod + release. 19.10'daki "kod v0.3'e
kadar private, open-core kararı v0.3'te" kararının sonucu budur.
**Neden:** (1) proje satılacak bir üründen çok portföy parçası (kullanıcı, 22.10): fikir README'den kopyalanabilir,
kodu saklamak bunu engellemez; değerli olan doğrulama (kapı, ayar/sınav, etiketler, yavaş arıza testi), o da ancak
kod ve veri açıkken gösterilebilir. (2) Kodun bir kısmı zaten Klipper'dan (GPLv3) türetilmiş: `closed_loop.KlipperPID`
(`heaters.py` ControlPID'in birebir kopyası) ve `gcode_plan` lookahead (`toolhead.py` LookAheadQueue.flush uyarlaması).
Kod birine verildiği anda (özel test kullanıcısı dahil) bu parçalar GPL ile gider; MIT ya da kapalı/kaynak-görünür
lisans bunlarla çelişirdi. (3) Klipper topluluğu GPL'i benimsiyor; GPL, kodun kapalı bir ürün olarak satılmasını engeller.
**Bilinçli sonuç:** CLA yok, çift lisans hedefi yok. Dış katkı geldikten sonra kapalı lisansa dönmek fiilen mümkün
değil; açıktan kapalıya dönüş zaten yok (yayınlanan sürüm dünyada kalır).
**Zamanlama:** `v03-refactor` zaten `main`'de; açılış v0.3 kapanınca (yapı adayı + fan eğrisi kapıdan ya da sınırlama
olarak kapandı, `baseline_v0.3.json` donduruldu, demo video hazır). Paylaşım (r/klipper ilk) açılış gününe bağlanır;
LinkedIn kod beklemez.
**Açılış kontrol listesi** (her madde açılıştan önce; görünürlüğü public yapmayı kullanıcı yapar):
1. Lisans: `LICENSE` → GPL-3.0 tam metin; README'ye lisans bölümü; `KlipperPID` ve `flush`/`set_junction`
   docstring'ine kaynak notu (Klipper, GPLv3, dosya/sınıf adı). Bağımlılıklar (numpy, pandas, websockets…) GPL ile uyumlu mu.
2. Gizli/kişisel bilgi taraması, **git geçmişi dahil** (`git log --all -p`): Pi kullanıcı adı ve IP'leri
   (`deploy.ps1`, `sync_pi_logs.py`, `pi/`, belgeler), `config.toml`/`profile.toml`/`calibration.json` takipte mi,
   e-posta (noreply), log/state dosyaları. Gerekirse geçmiş yeniden yazımı, önce yedek bundle.
3. Takip edilen dosyalar: kökteki eski/geçici dosyalar (`realtime_log_ws_*.csv`, `.docx`, `twin_state*`, `durum_yedek/`)
   git'te mi; `eski/` kalsın mı; `claude/*` worktree dalları push edilmez, açılıştan önce temizlenir.
4. Vitrin birleştirme: `showcase/README.md`'deki "try it without a printer", demo GIF ve tespit tabloları ana README'ye;
   README'deki private/vitrin ifadeleri; `showcase/` ve `SHOWCASE_RELEASE_NOTES_v0.1.md` arşive.
5. Release v0.3 (tek release; v0.1/v0.2 etiketleri geçmişte kalır, notları özetlenir): viewer zip (sahnede
   `StartMenu.dataFolder` BOŞ, temiz PC'de açılış testi), örnek veri, değerlendirme verisi (`evaluate.py` ile
   `baseline_v0.3` birebir üretiliyor mu), `RELEASE_NOTES_v0.3.md`.
6. Unity ve CAD: Unity reposu açılacak mı (ayrı karar); `Ender-3 Parts` CAD'inin kaynağı ve lisansı — glb viewer'ın
   içinde dağıtılıyor, bu yüzden yalnız kod açılsa bile geçerli.
   **Tarama (22.10):** glb'de (`ender3dt 1.glb`) üç dış parça var. Satsana 5015 kanalı: eric-anastas, Printables
   467942, **CC BY-NC 4.0** (ücretsiz viewer'da atıfla serbest; viewer ticari olursa kanal çıkar; Unity reposu
   açılırsa bu glb GPL'e alınamaz, "3D varlıklar kendi lisanslarıyla" notu). Direct drive mount: asd913'ün
   "Ender 3 direct drive mount for BMG extruder (Drivinator remix)" (Printables), **CC BY 4.0**; kullanıcı
   değiştirdi → "modified" atfı yeterli. Radyal fan 50×15: genel şekil, risk düşük (kaynak belirsizse SolidWorks'te
   basit gövdeyle değiştirilebilir). Ender 3 gövdesi: Creality açık kaynak yayını (repo GPL-3.0; CAD'i kapsadığı
   doğrulanmadı, açılıştan önce Creality3DPrinting/Ender-3 LICENSE'a bakılacak). Git geçmişinde gizli bilgi yok
   (madde 2: şifre/anahtar yok, commit'ler noreply; yalnız yerel IP 192.168.0.25 belgelerde, zararsız); takipte
   eski log/state yok (madde 3). Atıf metni (README, release notları, viewer credits):
   "3D model includes the Satsana 5015 Fan Duct for Ender 3 / CR-10 by eric-anastas (CC BY-NC 4.0) and a modified
   Ender 3 direct drive mount for BMG extruder (Drivinator remix) by asd913 (CC BY 4.0), both from Printables.
   Ender 3 frame from Creality's open-source release."
7. Dış belgeler: README girişinde KARARLAR'ın Türkçe mühendislik defteri olduğu bir satır; issue şablonu
   ("test on my printer": yazıcı, hotend, fan, Klipper sürümü). Başka süreç belgesi yok (sadelik).
8. GitHub: açıklama, topics, social preview, Issues açık; görünürlük → public (kullanıcı).

## K59 — v0.3 madde 1: fan eğrisi + yapı (S3d) kapı denemesi — hiçbiri geçmedi (2026-10-22 gece, ANALİZ, MODEL DEĞİŞMEDİ)
**Fan eğrisi, kalorimetri:** deney15 + kalibrasyon baskısının 28 kararlı tutması (son 90 s ısıtıcı gücü = kayıp, dinamik
yok), log başına k: bugünkü eğri 0.66 W rms (fan 0'da +1.2 W fazla, %100'de −0.9 W eksik güç bekliyor) → ortak fit
HA2_FAN 0.0395, F0 0.195, EXP 0.448: 0.27 W (EXP 0.508 sabit: 0.0402 / 0.183, 0.29 W). Fan %15'te ölçülen +1 W'ı hiçbir
eşikli eğri tutmuyor (blower %15–20 düzensiz, K44).
**Tek başına uygulanınca kötü** (ayar canlı baş. 3.32 → 4.20, alarm 26 → 54): yeni eğri log k'larını 0.98 → 0.94'e
çekiyor, canlı başlangıç eski modelin k'sıyla → kayıp %4 fazla. **Ders (K40'ın K_MAP sorunu da bu):** yapı/kalibrasyon
değişikliğinde k'nin anlamı korunmalı → fit'te log k'ları bugünkü yapının değerlerinde SABİT, seviyeyi parametreler
taşır (Pi'deki k / k_ref taşınmaz). Bu kurguyla fan + blok kaybı ölçeği (s 0.957) ve çapa 1.20: ayar14 (14.10+, 29 log)
3.01 → 2.98, alarm 21 → 8 (çoğu deneylerdeki KAYIP), ısınma 4.02 → 4.76, soğuma 4.76 → 5.28; tüm ayar 3.32 → 3.51;
etiket raporu (tüm arşiv): yanlış alarm 0.106 → 0.061 / baskı saati, topak 2202 yakalandı, 1110 ilk katman kaçtı → karışık.
**Ortak yeniden kalibrasyon (k'lar sabit, 5 log: kalibrasyon, deney9, 14a, 14b, 15, prior 0.3):**
| aday | kal. rms | ayar14 TÜMÜ / alarm | ısınma | fanlı tutma | Eylül TÜMÜ (ısınma / varış) |
|---|---|---|---|---|---|
| bugünkü | 3.33 | 3.01 / 21 | 4.02 | 2.26 | 3.53 (2.32 / 1.79) |
| bugünkü yapı, 8 param fit | 2.29 | 2.88 / 9 | 5.40 | 2.39 | 3.92 (6.95 / 8.19) |
| aynı + çapa 1.25 | – | 2.85 / 8 | 5.40 | 2.35 | aynı |
| yalnız kayıp + fan (C sabit) | 2.59 | 3.04 / 9 | 6.10 | 2.45 | 3.89 (4.86 / 3.29) |
| S3d + fan (9 param) | 2.06 | 3.38 / 18 | 3.98 | 3.17 | 4.14 (3.96 / 4.74) |
(tüm ayar: 8 param 3.35 / 16, S3d 3.60 / 27.)
**S3d ELENDİ:** R31 8.6 K/W → sıradan tutmada kartuş ~460 °C ve ~7 W radyasyon; güçle hızla büyüyen bu kayıp baskıda
fanın ve filamanın payını yiyor (fanlı tutma 2.26 → 3.17). Fiziksel değil, K40'ın sonucu doğrulandı.
**Yeniden kalibrasyon kapıdan GEÇMİYOR:** bakım sonrası ayarda iyi (2.85, alarm 8) ama ısınma ve Eylül ısınma/varış
belirgin kötü (K36 ödünleşimi: fit kapasiteyi soğumaya göre küçültüyor; kapasiteler sabitlenince R31 yarıya inip aynı
şeyi yapıyor), fanlı baskı (çekirdek) biraz kötü, tüm ayar düz. Kullanıcının K40 ölçütü (fanlı baskı aynı/iyi, ısınma/varış
iyi) sağlanmıyor. Alarm düşüşünün çoğu deneylerdeki KAYIP, baskı GUC'u değil → çekirdeğe net katkı yok.
Sonuç: ısınma–soğuma asimetrisi (K36) bu yapı ailesinde kalibrasyonla çözülmüyor; v0.3'ün "fizik taşınabilir" iddiası
yapı + kalibrasyon dosyası mekanizmasıyla sağlandı (K52, K56), sayıların yeniden fit'i bekliyor. Karar kullanıcıda
(sınırlama olarak kapatmak önerildi). Betikler: scratchpad `fan/` (holds.py tutma fit'i, score.py, chain.py, codes.py,
rep.py) ve `s3d/` (fit.py: k sabit ortak fit, score2/3.py).

## K60 — Isınma/soğuma asimetrisi v0.3'te SINIRLAMA olarak kapandı (2026-10-22, kullanıcı kararı)
Gerekçe (K59 + başlangıç k duyarlılığı, bakım sonrası 29 ayar logu, canlı başlangıç k × 0.95 / 1 / 1.05):
ısınma bias −4.03 / −1.77 / +0.41, soğuma −4.19 / −2.53 / −0.88, 245 tutma −2.11 / +2.43 / +6.77, fanlı tutma
−1.11 / −0.02 / +0.97, TÜMÜ 3.33 / 3.01 / 4.36 → model, sıcaklık DEĞİŞİRKEN tutmadakinden ~%5 fazla kayıp görüyor (iki
yönde); tutmalar (kalorimetri) doğru. Tek sayı seti ikisini tutturamaz; k'yi hızlandırmak da çözmez (k yavaş, kararlı
pencerelerden öğrenir; geçişte k'yi şişirmek ek kaybı k'ya gizlemek olur). Etkisi: geçişte residual 2–4 °C (görüntü,
skor), plan ısınma süresi ort. mutlak 6 s (gerçek 32 / tahmin 32 s, ayar 38 log, `closed_loop --set calibration`);
etkisiz: eksik güç, GUC, duraklatma, k/k_fil, baskıda güç tahmini (bias +0.08 W, rms 1.47 W). Kalibrasyon kuralı
(v0.4): kayıplar tutmalardan, log k'ları sabit. README sınırlamaları ve ROADMAP güncellendi.
**Not (ayrı oturumda denenecek, kullanıcı):** fenomenolojik geçiş kaybı Q = β·|dT/dt| (tutmada sıfır → alarm ve
öğrenme etkilenmez), kapıdan "bilinen sınırlamanın fenomenolojik modeli" etiketiyle; zayıf yanı fiziksel gerekçe
(kapı 1). Kök neden için ikinci sensör (heat break / heatsink termistörü, Klipper `temperature_sensor`).

## K61 — Fenomenolojik geçiş kaybı Q = β·|dT1/dt| kapıdan GEÇMEDİ (2026-10-22, ANALİZ, MODEL DEĞİŞMEDİ)
K60 notunun denemesi. Aday, "bilinen sınırlamanın fenomenolojik modeli" etiketiyle: blok düğümünde ek kayıp β·|dT1/dt|
(tutmada sıfır → eksik güç, GUC, KAYIP, k/k_fil öğrenmesi değişmez). Yalnız bellekte: `benchmark/structure_transition_loss.py`
(evaluate'in her yeniden yüklemesinden sonra `model_step`'i yamalar; `BETA`, `BETA_DOWN`, `TR_TAU`, `HEATER_ONLY`).
Fit: 5 kalibrasyon logu (kalibrasyon_245_ilk, deney9, 14a, 14b, 15), log k'ları SABİT (0.965 / 1.102 / 1.015 / 0.975 /
0.987, K59 kuralı), betikler scratchpad `beta/` (fit.py, score.py, summ.py, drain.py).
**1. Ham terim tutmada sıfır DEĞİL:** örtük çözümde (C1·dT1/dt = F − β|dT1/dt| → ısınırken C1+β, soğurken C1−β) PID'in
aç-kapa dalgalanması model T1'i tutmada ort. 0.76 K/s (!) oynatıyor (ısınma ~3.6 K/s); |·| bunu doğrultup tutmada net
kayıp yapıyor (β 0.1: Eylül 245 tutma 2.89 → 3.21, bias +1.72 → +2.35). Çözüm: hızı τ = 5 s alçak geçirenle süzmek
(tutmada 0.12 K/s, ısınmada 3.57; oran ~30:1). Bundan sonrası τ = 5 s.
**2. Kalibrasyon logları "iki yönde ek kayıp" demiyor:** simetrik β = 0.077 ± 0.049 J/K (60 s korelasyonla; ham terimde
−0.01 ± 0.04), rms 3.328 → 3.313 °C (%0.5). İki yön serbest: β_up −0.30 ± 0.07 (ısınırken KAZANÇ), β_down +0.43 ± 0.06,
rms 3.00 → bu "geçiş kaybı" değil, iki yönde de efektif C1'i ~0.3–0.4 J/K (%15–20) küçültmek = K59'daki kapasite ödünleşimi.
Sabit (tutma/tüm log) k'larla model kalibrasyon loglarında ısınmada zaten YAVAŞ (up bias model − gerçek −0.3…−2.8), ayar
setinde canlı (tutmadan öğrenilmiş) k ile HIZLI (−1.77, gerçek − model) → K60'taki %5, terimin değil k tanımının farkı.
**3. Karne** (RMSE, parantezde bias = gerçek − model; alarm: anomali satırı / arıza / k_anom — tüm adaylarda AYNI):
| aday (τ 5 s) | Eylül ısınma / varış / 245 / soğuma / TÜMÜ | ayar canlı ısınma / varış / 245 / soğuma / TÜMÜ | ayar14 TÜMÜ (ısınma / varış / soğuma) | alarm (ayar) |
|---|---|---|---|---|
| bugünkü | 2.32 / 1.79 / 2.89 / 6.44 / 3.53 | 3.80 / 4.63 / 4.03 / 4.71 / 3.32 | 3.01 (4.02 / 4.93 / 4.76) | 8481 / 26 / 2707 |
| β 0.077 (fit) | 2.01 / 1.24 / 2.97 / 5.80 / 3.28 | 3.59 / 4.99 / 4.09 / 4.39 / 3.33 | 3.02 (3.82 / 5.34 / 4.41) | aynı |
| β 0.15 | 2.25 / 1.55 / 3.08 / 5.19 / 3.09 | 3.55 / 5.40 / 4.15 / 4.16 / 3.35 | 3.04 (3.76 / 5.78 / 4.15) | aynı |
| β_up −0.30 / β_down 0.43 | 6.03 / 5.97 / 3.08 / 2.95 / 2.98 | 5.48 / 4.27 / 4.00 / 4.16 / 3.30 | 2.93 (5.51 / 4.19 / 4.02) | aynı |
(ham, τ 0: β 0.1 ayar TÜMÜ 3.39, ayar14 3.07.)
**Neden geçmiyor:** ayarda ısınma ve soğuma iyileşiyor ama varış belirgin kötüleşiyor (ayar14 4.93 → 5.34, bias +2.42 →
+3.10): ayar setinde model rampada ÖNDE, varıştan sonra GERİDE (15.10'daki ayna imzası = gecikme izi); hızla orantılı
kayıp eğrinin tamamını aşağı iter, şeklini düzeltemez. Tutmalar hafif kötü (245: +0.06…+0.12, varıştaki açığın 52 s'lik
açık çevrim kuyruğu). Ayar TÜMÜ düz/kötü (3.32 → 3.33, ayar14 3.01 → 3.02) → kapı 2 yok; kapı 1 zaten zayıftı ve fit değeri
istatistiksel olarak sıfırdan ayrılmıyor. Eylül'de iyi (3.53 → 3.28, 245 tutma +0.08 dışında her faz iyi) ama ayarda
tekrar etmediği için tek başına yetmez. Asimetrik varyant K59'un elenen kapasite küçültmesi (ısınma 4.02 → 5.51).
Kapı 3 (sınav) koşulmadı; 5 (etiketler, yapay yavaş arıza) gereksiz: terim GUC/öğrenme zincirine girmiyor, alarm
sayıları tüm varyantlarda birebir aynı (yapı gereği report_v02 / slow_fault_test çıktısı da aynı olur).
**Sonuç: RET.** Asimetri K60'taki gibi sınırlama olarak kalır. Ders: (a) |·| içeren her terim, dalgalanan bir girdide
tutmada sıfır değildir (doğrultma) — süzmeden "tutmada sıfır" iddiası yapılmaz; (b) sorun kayıp miktarı değil zamanlama
(rampada önde, varışta geride) → aday yapı bir gecikme/ikinci depo, yani ikinci sensör (K60).

## K62 — Köprü testi: yüksek akışta eriyik sınırı yakalandı, tekrarlandı, çözümle sustu (2026-10-22, ETİKET, MODEL DEĞİŞMEDİ)
Orca köprü testi (PETG 245, 0.3 mm), aynı G-code iki kez + çözümlü bir kez:
| baskı | üst katman (z 7.5–8.1) akışı | eksik güç | alarm | üst yüzey (kullanıcı) |
|---|---|---|---|---|
| 10:09 | 3.4 mm/s (~8.4 mm³/s), fan %25 | +3.4 W | GUC_AZALDI 72 s (etiketten 49 s sonra) | boşluklu, ince |
| 10:37 (tekrar) | 3.5 mm/s | +3.0…3.2 W | GUC_AZALDI 96 s (39 s) | aynı (fotoğraf) |
| 11:01, max volumetric speed 6 mm³/s | 2.24 mm/s | +0.3…0.5 W | yok | daha iyi |
Köprülerin kendisi (z ≤ 7.2, fan %68, 0.7 mm/s) üçünde de < 1 W: köprü ipliklenmesi/sarkması ısıl iz bırakmıyor (havaya
baskıyla aynı fizik; filaman ısınıyor). Yorum: 3.5 mm/s'de filaman ısısı ~5 W olmalı; ~3 W eksik → komut edilen
plastiğin yarıdan fazlası erimeden/akmadan geçmiyor = hotend eriyik kapasitesi sınırı (PETG 245 °C'de ~6–8 mm³/s
arası). Akış sınırlanınca hem kusur hem alarm kayboldu → neden kesin. SpeedTest'teki (19.10) akış > 5.5 mm/s'de büyüyen
+0.6…+2.0 W ve k_fil kayması "eritme kapasitesi sınırı" adayı bununla güçlendi (orada akış daha yüksek ama sapma daha
küçüktü: k_fil öğrenmesi kısmen yutmuş olabilir, K55). Etiketler: B (ayar), B (sınav), "-" (ayar). Kullanıcı Orca PETG
profilinde max volumetric speed 6 mm³/s'yi kalıcı bıraktı → sonraki PETG baskılarında üst katman/hızlı dolgu daha
yavaş, eski loglarla karşılaştırmada akış farkına dikkat. İkiz için ders: eriyik sınırı, ikizin güç sinyaliyle gerçek
zamanlı yakalanan, tekrarlanabilir, fiziksel nedeni doğrulanmış ilk dilimleme kaynaklı kusur (demo adayı).
## K63 — Sarı (eşik altı) seviye: ön kayıt, canlıya EKLENMEDİ (2026-10-22, kullanıcı kararı, MODEL DIŞI)
K49 madde 4 taslağının kararı. Tarama tüm loglarda tekrarlandı (147 log, Pi arşivi 22.10 dahil; yeniden oynatma canlı
başlangıçla). Kural (K49 taslağının işletilebilir hâli): PETG; eksik gücün 60 s ortalaması ≥ 1.0 W'ta kalan olay
(< 20 s ve ≥ 0.8 W'lık kısa düşüşler bölmez) ≥ 70 s sürmüş VE ≥ 1.5 W'a ulaşmışsa sarı; baskının ilk ekstrüzyonundan
sonraki ilk 90 s sayılmaz (K37 ilk katman başı geçicisi); olayda GUC sarıdan önce geldiyse sarı yok (GUC zaten söyledi).
Gerekçe: 1.5 W, baskıdan baskıya meşru ±1 W farkın (K55, ilk katman 0.4–0.9 W) üstü; 70 s, 60 s pencereden uzun.
**Yeni etiketler (kullanıcı, 22.10):** benchy %60 gövde z 8.1–9.0 (23:18, +1.56 W 87 s) gözle görülen kusur → B, ayar;
21.10 13:05 baskısı (Pi arşivi `onceki_20261021_1319`, `loglar/baskilar/2110_1305_petg_ilk_katman_nozzle_yuksekligi.csv`,
yeni AYAR logu): ilk katman düzensiz ve tutunmuyor, nozzle yüksekliği → B (+1.84 W 207 s).
**Bugünkü sistem (18.10+, PETG):**
| set | baskı saati | sarı | gerçek | yanlış | kaçan gerçek |
|---|---|---|---|---|---|
| ayar | 8.5 | 7 | 7: maxflow 18.10 ×3 (eritme sınırı, plandan düşük güç), Pencil, 2110_1305 ilk katman, topak, benchy %60 z 8–9 | 0 | LCD Case ilk katman (1.21 W) |
| sınav | 9.9 | 8 | 8: maxflow 19.10 ×4, sol-üst ilk katman köşeleri, sol-üst kaymadan önceki 3 olay (15:12, 15:18, 15:21) | 0 | sol-üst 86. dk (1.41 W) |
| setsiz (Pi arşivi) | 6.0 | 0 | – | 0 | – |
Yanlış sarı 0 / 24.4 baskı saati; gerçeklerin 15/17'si. 18.10 öncesi (k o dönemde baskıya doğru taşınmıyordu, K37):
57 PETG baskı saatinde 16 sarı, çoğu ilk katmanda, etiketsiz (bugünkü sistemi temsil etmez). GUC'un da yakaladığı olaylarda
(benchy çatısı, köprü ×2, deney10/11) GUC hep önce geliyor → sarı yalnız GUC'un görmediğini ekliyor.
**Neden canlıya eklenmedi:** (1) sınav kanıtı kirli: K49 taslağı kurulurken sınav logları (sol-üst, kule, benchy %40,
maxflow 19.10) da incelenmişti, sınav artık bu kural için bağımsız son kontrol değil; (2) pay küçük:
gerçek Pencil 1.52 W; sağlamların tepesi ayarda 1.39 W (holder storage ilk katman), sınavda 1.45 W (benchy %40 gövde
tümseği; aynı parça %60'ta 1.56 W ve kusurlu) ve 1.44 W (kule);
(3) yalnız PETG (TPU sağlamlar 1.9–2.4 W). Ama sinyal ve kural ucuz (yeni hesap yok, eksik gücün ikinci seviyesi),
yeniden oynatma deterministik → canlıda gölge moda gerek yok.
**Ön kayıt (değiştirilmez):** kural `benchmark/scan_subthreshold.py --yellow` içinde sabit (`YELLOW_*`). Yalnız
**2026-10-23 ve sonrası başlayan PETG baskıları** sayılır (`--since 2026-10-23`, ayar + sınav birlikte, hepsi yeni veri).
Her baskı için kullanıcı kalite notu düşer (kusur var/yok, yeri) — etiket yoksa olay "belirsiz" sayılır, yanlış değil.
≥ 20 yeni PETG baskı saati birikince karar: **kabul** = yanlış sarı ≤ 0.1 / baskı saati VE bildirilen eşik altı kusurların
≥ yarısı sarı alıyor → danışma seviyesi olarak uygulanır (asla duraklatmaz, GUC/KAYIP'e dokunmaz, yeni çıktı adları
İngilizce, mevcut CSV sütunları/alarm kodları aynı; UNITY_ARAYUZ); **ret** = ikisinden biri tutmazsa README sınırlaması.
Sayılar ara sonuçlarda görülse bile eşik değiştirilmez; değişirse yeni ön kayıt, yeni tarih.
Doğrulama: aracın eski modu (`--level`) 5 logda birebir aynı (scan → replay + runs ayrıştırması); `--yellow` çıktısı
bağımsız betikle (scratchpad `yellow_eval.py`) aynı olaylar. Model, canlı ikiz, GUC/KAYIP değişmedi → kapının
model maddeleri (Eylül fazları, `baseline_snapshot`, yapay yavaş arıza) uygulanmaz.
Paylaşım dili (kullanıcı isteği): "deneysel, ön kayıtlı testte" — yakalananlar ve 0 yanlış, sınavın kirli olduğu notuyla.
**Sonuç (27.11): K95** — tespit ölçütü geçti, yanlış sarı sınırda karşılanmadı (0.106 > 0.1); canlıya eklenmedi,
araç olarak kalır, aynı kuralla ikinci tur sürüyor.

## K64 — TPU günü: K54 gerçek donanımda doğrulandı, ilk gerçek aktif duraklatma, kasıtsız arıza serisi (2026-10-22, ETİKET, MODEL DEĞİŞMEDİ)
**TPU sıcaklık kulesi 240 → 210** (5 °C, 22 dk/kat, 16:43–19:21, 2 sa 38 dk, fan %66, akış 1.67 mm/s):
| hedef | eksik güç değerlendirilen | ort / p95 W | k | k_fil (kat sonu) | residual |
|---|---|---|---|---|---|
| 240 | %97 | −0.23 / 0.43 | 0.97 | 1.46 | −1.3 |
| 235 | %98 | +0.03 / 0.59 | 0.97 | 1.45 | +0.1 |
| 230 | %98 | +0.15 / 0.63 | 0.97 | 1.42 | +1.0 |
| 225 | %98 | +0.32 / 0.80 | 0.96 | 1.37 | +2.2 |
| 220 | %98 | +0.67 / 1.62 | 0.96 | 1.28 | +4.7 |
| 215 | %98 | +0.67 / 1.91 | 0.96 | 1.19 | +4.8 |
| 210 | %98 | +0.85 / 2.12 | 0.95 | 1.08 | +6.3 |
**K54 açık testi KAPANDI:** 230 altında eksik güç her katta değerlendirildi (eski sabit 230 eşiğinde 225–210'da %0),
öğrenme sürdü, 2.6 saatte alarm 0. Kullanıcı: 230'dan aşağı bozulma, 210'da en üst kat "yok gibi" → eksik güç kat kat
artıyor, k_fil bunu yutuyor (K55 yavaş arıza sınırının gerçek örneği; p95 2.1 W, eşiğin hemen altı = sarı bölge). PETG
kulesindeki (K49) daha küçük aynı eğilim yüzünden bir kısmı modelin düşük sıcaklık hatası olabilir; ayrılamadı. Etiket
225–210 B (ayar; beklenen kaçırma).
**İlk gerçek AKTİF duraklatma (16:15:04):** TPU takılıyken yanlışlıkla PETG profiliyle (245 °C, PETG hız/geri çekme)
kule → nozzle ucunda birikme; GUC_AZALDI 16:12:39 (+5.6 W), 150 s sonra ikiz Moonraker'a pause gönderdi, Klipper aynı
saniyede `paused` (kullanıcı iptal etti). Sınıflandırıcı C (B elendi). Etiket C (sınav); aynı hatanın tekrarı 16:16
(GUC 65 s, kullanıcı elle durdurdu, C ayar).
**Kasıtsız arızalar, hepsi doğru adla yakalandı:** makara dönmedi → GUC_AZALDI 78 s (B, sınav); topak temizlenirken
çorap çıkarıldı → GUC_ARTTI −2.8 W ve KAYIP_ARTTI (k 0.99 → 1.10, "silikon çorap düşmüş") (C, sınav); çorapsız deneme
(C, ayar); çorap takıldı ama filaman çıkmadı → GUC_AZALDI 59 s (B, sınav).
**Gözlem (bayat k):** çorap geri takıldıktan sonra k birkaç dakika çorapsız değerde (~1.10) kaldı; iptal sonrası 240
tutmasında eksik güç +2.3…+2.9 W → zararsız GUC_AZALDI 33 s ("-" etiket). Öğrenici |eksik güç| > 2.5 W pencereleri
attığı için bayat k'nın yarattığı sapma kendi düzeltmesini geciktiriyor (KAYIP 16:42'de kapandı). Fiziksel düzeltmeden
(çorap, bakım) sonra hedefte birkaç dakika tutma yeterli; kuyruğa/README'ye pratik not. Model değişikliği önerilmiyor.
Rapor (`report_v02`): ayar 58 log 33.5 baskı saati, sınav 61 log 36.6 saat; yanlış duraklatma 0.

## K65 — v0.4 madde 1: iki aşamalı kalibrasyon `calibrate.py --staged` (2026-10-22, ARAÇ, MODEL DEĞİŞMEDİ)
Yeni bir hotend'in kalibrasyon baskısından tek komutla `calibration.json`: `py calibrate.py LOG --staged --write
calibration_new.json`. K59 kuralı yapıya gömülü: (1) kararlı tutmalar (hedef + fan ≥ 140 s sabit, son 90 s ısıtıcı
gücü = kayıp) → blok kaybı ölçeği (HA1, CRAD birlikte) + fan eğrisi (HA2_FAN, FAN_F0; üs sabit), dinamik yok;
(2) bu kayıplar sabitken yörüngeden C_ALL, R31, R_HB, CAP_T_COEF (prior ±0.3). k = 1 sabit: kalibrasyon baskısı
referans kayıp seviyesini TANIMLAR (öğrenilen k o günkü duruma göre okunur). Kontroller: fan-off tutma < 2 sıcaklık
→ dur; fan-on < 2 seviye → fan eğrisi korunur. Adım 0.3 s (Klipper rapor aralığı): 1 s'de kartuş τ ≈ 2.5 s çözülmüyor,
sanal baskıda R31 %28 sapıyordu; 0.3 s'de sanal baskı (245 ve 210 kalibrasyon G-code'u, `virtual_print.py`) bilinen
değerleri BİREBİR geri veriyor (aşama 1 iki sıcaklıkta da tam).
Ender'in gerçek kalibrasyon baskısı (`kalibrasyon_245_ilk`): 13 tutma, güç rms 0.73 → 0.24 W; blok kaybı ×0.941,
HA2_FAN 0.0368, eşik 0.160 (K44/K59 ile tutarlı); T1 rms 2.29 → 1.96 °C; C_ALL 0.944, R31 ×1.45, R_HB ×1.11,
CAP_T_COEF ×1.08. Canlıya ALINMADI: model değişikliği → kapı (v0.4 madde 2: kendi yazıcımızda sıfırdan kalibrasyonun
sınaması; K59'daki ısınma ödünleşimi beklenir, k anlamı değişir → değerlendirme zincirli ya da yeni kalibrasyon
baskısı sonrası loglarla).

## K66 — v0.4 madde 2 ÖN KAYIT: taze kalibrasyonun sınanması (2026-10-22, sonuç görülmeden donduruldu)
Soru: `calibrate.py --staged` ile kendi yazıcımızı sıfırdan kalibre etmek (taze kalibrasyon baskısı, 23.10) bugünkü
elle oturtulmuş sayılardan iyi mi, ve araç kendini tekrarlıyor mu? Araç: `benchmark/calibration_check.py CAL.json`.
**Değerlendirme kurgusu (adil k):** iki model de 14.10+ ayar loglarında (bakım sonrası, zaman sırası) ZİNCİRLE oynatılır,
ikisi de k = 1 başlar ve k'yı kendisi öğrenir (yeni kalibrasyon k = 1'i tanımlar; eski modelin kayıtlı canlı k'sı yeni
modelde anlamsız, K59). Eylül seti taze k = 1 ile. Sınav yalnız onaydan sonra.
**GEÇER, hepsi sağlanırsa:**
1. ayar14 zincir TÜMÜ en az 0.05 °C iyileşir;
2. çekirdek: ayar14 zincir fanlı tutma (tutma245fan) RMSE en çok +0.10 °C kötüleşir;
3. GUC olayları: ayar14 zincirde etiketsiz/yanlış GUC sayısı artmaz; `report_v02` (tüm arşiv, yeni sayılarla) etiketli
   arıza yakalama 24/31'den az değil, yanlış duraklatma 0;
4. `slow_fault_test` (ayar): dört senaryonun hiçbirinde yakalanan sayısı azalmaz;
5. Eylül fazları: ısınma ve soğuma (K60 sınırlaması) RAPORLANIR, ölçüt değil; tutma fazları (245, fanlı, diğer)
   açıklamasız +0.3 °C'den fazla kötüleşmez (Eylül eski donanım: fan/kanal 13.10'da değişti, fan farkı açıklama sayılır).
**Tekrarlanabilirlik (ayrı rapor, geçme ölçütü değil, v0.4 için asıl bilgi):** taze kalibrasyon ile 21.10 kalibrasyonu
(`kalibrasyon_245_ilk`, aynı araç) arasında her parametre farkı birleşik ±2 se içinde mi; blok kaybı ölçeği ve fan
eşiği/genliği özellikle. İkisi arasındaki k farkı (o günlerin kayıp seviyesi) ayrıca yazılır.
Geçmezse: kalibrasyon aracı yine v0.4'te yeni yazıcılar için kullanılır (Ender'in elle oturtulmuş sayıları yerinde
kalır); geçerse kullanıcı onayıyla `calibration.json` değişir, Pi'nin k ve k_ref'i 1.0'a döndürülür (k'nin anlamı yeni
kalibrasyon günü).
**K66 araç kuru koşusu (22.10, ölçütler yazıldıktan SONRA; asıl sınama değil):** `calibration_check.py` 21.10
kalibrasyonunun `--staged` sonucuyla: ayar14 zincir TÜMÜ 3.22 → 3.27 (soğuma −0.63, geçiş −0.82 iyi; ısınma +0.40,
245 tutma +0.42 kötü; fanlı tutma 2.40 → 2.39), Eylül ısınma/varış çok kötü (K59 ödünleşimi), etiketli 24/31 → 22/31,
yavaş arıza fan açılınca 3 W 9 → 7/21, 4 W 14 → 12/14, ortada 18 → 16/19 → K66'ya göre GEÇMEZDİ. Araç çalışıyor;
`TWIN_CALIBRATION` ortam değişkeni (realtime_websocket, ayarlanmazsa `calibration.json`) değerlendirme araçlarına başka
kalibrasyon dosyası verir, `baseline_snapshot --check v0.3` IDENTICAL. Beklenti: taze kalibrasyonun da büyük olasılıkla
aynı ödünleşimle geçmemesi; asıl kazanç tekrarlanabilirlik ölçüsü (v0.4'te yeni yazıcılar için aracın güvenilirliği).
**Ek (2026-10-26, taze kalibrasyon basılmadan, sonuç görülmeden):** pirinç nozzle 23.10'da tıkandı, yerine farklı tip
gelecek (TZ3.0 bi-metal sertleştirilmiş çelik). Ölçütler yerinde kalır ama bu sınama YAPILAMAZ: kalibre edilecek donanım
(yeni nozzle) ile sınama verisi (14.10+ loglar, eski nozzle) farklı; çelik ısıyı pirinçten kötü iletir, nozzle tarafı
iletimi (R_HB), heatsink yolu ve baskıya giden ısı değişir, öğrenilen k bunların yalnız bir kısmını karşılar. Yerine K74.

## K67 — Sentetik ikinci yazıcı: kalibrasyon farklı hotend'i buluyor, ısıtıcı direnci (α) ayrı terim ister (2026-10-22, ANALİZ, MODEL DEĞİŞMEDİ)
Soru (Reddit, v0.3 paylaşımı): seramik ısıtıcının direnci sıcaklıkla değişir (PLA/ASA arası watt farkı), CPAP gibi
çok farklı fan. v0.4 için diğer yazıcı yokken sanal deney (scratchpad `synth/synth.py`): `yazici/calibration_245.gcode`
sanal yazıcıda (Klipper PID, kazançlar 40/P_MAX ile ölçekli) "gerçek" parametrelerle koşuldu, `calibrate.py`
(DEFAULT_PARAMS + FAN_F0, FAN_EXP) Ender değerleri + kullanıcının profile yazacağı P_MAX'ten başladı.
Gerçek yazıcı: P_MAX 60, C1×1.3 C2×1.2 C3×1.4, R31×0.8, R_HB×1.2, HA1×1.15, HA2_FAN×2.5, FAN_F0 0.05, FAN_EXP 0.8
(CPAP benzeri). Isıtıcı: P = pwm·P_MAX/(1 + α·(T3 − 25)).
- Ender kendi verisinden: rms 0.19 °C, kararlı eksik güç ±0.01 W. R31 3 → 1.7 kayıyor (0.3 → 1 s yeniden örnekleme;
  kararlı duruma etkisiz, araç notu).
- α = 0: kalibrasyon öncesi kararlı eksik güç +1…+9 W (fanla büyür, yanlış alarm), sonrası ±0.03 W; fan eğrisi
  bulundu (F0 0.052, EXP 0.79). Kalibrasyon farklı hotend + fanı karşılıyor (sanal veride).
- α modelde yokken: α 0.0005 → kararlı hata ≤ 0.6 W (yutuluyor); α 0.002 (seramik mertebesi) → fit rms 7.9 °C,
  k 1.30 sınırda, eksik güç −8…+29 W: alarmlar kullanılamaz.
- α sabit tutularak fit (rms °C, α_fit 0 / 0.0005 / 0.001 / 0.002 / 0.003):
  gerçek 0: 0.27 / 0.65 / 0.97 / 1.50 / 2.30; gerçek 0.001: 1.11 / 0.58 / 0.25 / 0.39 / 0.60;
  gerçek 0.002: 2.32 / 1.14 / 0.65 / 0.23 / 0.23. → küçük α net, α yoksa 0'da kalıyor (uydurmuyor); büyük α'nın
  varlığı net, büyüklüğü 0.002–0.003 arası belirsiz (kapasite/kayıp telafi ediyor). Ayırt eden bilgi soğuma
  (ısıtıcısız) + tam güç rampası karşılaştırması.
- Uyarı: Ender'in gerçek ısınma anomalisi (K59–K61, 230 °C'de 6–8 W) α'yı taklit edebilir; deney 14 güç düşüşünü
  rampa anomalisinin sebebi olarak REDDETTİ (K59). α modele eklenmeden önce gerçek kalibrasyon loglarında fit
  edilen α'nın ~0 kaldığı gösterilmeli.
Sonuç: v0.4 hazırlığı olarak α (varsayılan 0, v0.3 skorları birebir) + calibrate.py'de fit adayı.
**Gerçek loglarda α (aynı gün, ek):** kalibrasyon_245_ilk + deney9 + deney14a/b, α sabit, DEFAULT_PARAMS fit (rms °C):
α 0 / 0.0003 / 0.0006 / 0.001 / 0.002 → 2.20 / 1.77 / 1.50 / **1.41** / 2.02. En iyi α ≈ 0.001, ama: çelik/NiCr
kartuşta fiziksel değil (~0.0001), deney 14 güç düşüşünü reddetti (K59), ve α'yla k 0.94 → 1.12–1.30, CRAD /3,
C_ALL 0.93 → 0.76 kayıyor. Fit ısınma anomalisini α'ya yazıyor → α serbest fit EDİLMEMELİ (sentetikteki "α yoksa
0'da kalır" sonucu anomalisiz yazıcı içindi). Ayırıcı test: aynı sıcaklıkta farklı güç (α gücü orantılı düşürür,
anomali öyle ölçeklenmiyor), ama `max_power` G-code ile değişmiyor.

## K68 — Isıtıcı direnç katsayısı α: seramik ısıtıcıda test edilene kadar EKLENMEDİ (2026-10-22, kullanıcı kararı)
Denendi ve geri alındı: P = pwm·P_MAX/(1 + α·(T3 − 25)), `profile.toml` `hotend.heater_alpha` (varsayılan 0), model
adımı + eksik güç (T3 ile), k öğrenici + sınıflandırıcı (kararlı T3 = T1 + P·R31 kapalı çözümü). α = 0'da
`baseline_snapshot --check v0.3` IDENTICAL; α = 0.001 Ender logunda RMSE 4.5 → 35 °C (bağlantı çalışıyor).
Karar: α > 0 yolu gerçek bir seramik ısıtıcıda doğrulanmadan modele ve profile girmez. Kod commit b26eab4'te (geri
alındı, revert ile); seramik ısıtıcılı testçi gelince oradan alınıp o yazıcının loglarıyla kapıdan geçirilir.

## K69 — Prusa termal modeli (MK3/S firmware 3.12–3.13) kaynak koddan incelendi (2026-10-23, ANALİZ, MODEL DEĞİŞMEDİ)
Kaynak: Prusa-Firmware v3.13.0 (`Firmware/temperature.cpp`, `temp_model.h`, `temp_model/*.h`, `variants/*`); blog
3.12-BETA yazısı (Reddit'te bir kullanıcı sordu). Lisans GPLv3 (bizimle uyumlu).
- **Model:** tek düğüm, 0.27 s'de bir, ölçülen T'den bir adım ileri: P = P_nom·pwm·(U·T + V), kayıp (T − Ta)/R[fan]
  (16 seviyeli tablo), dT = (P − kayıp)·Δt/C; tahmin taşıma gecikmesi (V6 2.1 s, Revo 0.27 s) + IIR filtreden geçer;
  hata = gerçek dT − beklenen dT, IIR (fE 0.05 → τ ≈ 5 s). Ekstrüzyon terimi YOK, öğrenme YOK. Ortam = anakart
  sensörü + Ta_corr (−7 K).
- **Bu da bir güç dengesi:** hata K/s, ×C = anlık eksik güç. Eşikler: V6 uyarı 1.2 K/s × 12.1 J/K ≈ 15 W, hata
  1.74 ≈ 21 W (ısıtmayı keser); Revo 0.85 / 1.23 K/s × 8.8 ≈ 7.5 / 11 W. Bizde 2.5 W, 20 s ortalama + 5 s onay.
  → Aynı büyüklük, ~6 kat kaba eşik, ~4 kat kısa süre: termistör/kablo, cereyan, topak gibi büyük ani olaylar;
  2–8 W'lık akış arızaları eşiğin altında.
- **Kalibrasyon (M310 A, ~15 dk):** <50 °C'den 230 °C'ye ısınırken 60 s → C; 230 tutma 60 s → R0 (2 tur);
  fan %100'den 4 seviye (15/11/7/3) → R[i], arası interpolasyon. Her parametre tek tek altın oran araması.
  P, U, V, gecikme, filtre, eşikler FİT EDİLMEZ: hotend tipine göre sabit (Revo ayrı firmware).
- **Isıtıcı sıcaklık katsayısı:** V6 (çelik kartuş) U = 0; Revo ve Revo HF 60 W (seramik) U = −0.0014, V = 1.05 →
  250 °C'de güç ~%70. K67'teki seramik tahminiyle (α 0.001–0.002) uyumlu; K68 yaklaşımı (fit etme, hotend tipinden
  ver) ile aynı. Kural 7 gereği modele eklenmez; seramikli testçi için başlangıç değeri.
- **Bizim için ipuçları:** (1) sensör gecikmesi V6'da 2.1 s taşıma gecikmesi olarak modelleniyor; bizim ısınma/soğuma
  asimetrisi (K59–K61, ~0.5–1 s denendi, soğumayı bozdu) için ayrı bir aday — model değişikliği, kapıdan geçmeli.
  (2) Ortam vekili: Klipper'da Pi/MCU sıcaklığı Ta_corr ile denenebilir (README sınırlaması "oda sabit").
- Reddit cevabındaki "Prusa sıcaklığa, biz güce bakıyoruz" ayrımı eksikti; doğrusu: ikisi de aynı enerji dengesi,
  Prusa kaba/hızlı (güvenlik), biz ince/yavaş (baskı arızası) + öğrenme + ekstrüzyon terimi. Buddy firmware
  (MK4/Core One) incelenmedi.

## K70 — Duraklatma modu config.toml'da; yeni kurulum gölge modda, 24 baskı saati + 12 baskı sonra aktif önerisi (2026-10-25, kullanıcı kararı, MODEL DEĞİŞMEDİ)
Sorun: TESTING.md testçiden ilk iki hafta gölge mod istiyordu ama yolu `realtime_websocket.py` içinde `PAUSE_MODE`'u
elle değiştirmekti: "kod değişikliği olmadan" (v0.4) iddiasıyla çelişiyor, `git pull`'da da kayboluyor.
- `config.toml` `pause_mode` = golge | aktif | kapali; anahtar yoksa **aktif** (yazarın Pi'si değişmez); bilinmeyen
  değer → golge (güvenli taraf). `pi/install.sh` yeni kurulumda `pause_mode = "golge"` yazar.
- Süre takvimle değil baskıyla (kullanıcı: "iki hafta" kişiden kişiye çok farklı): gölge modda baskı saati (Klipper
  eventtime ile, yalnız `printing` durumunda, 60 s'den uzun boşluk sayılmaz), baskı sayısı (standby/complete →
  printing; duraklat/devam ve ikizin baskı ortasında başlaması sayılmaz) ve "duraklatırdım" sayısı `golge_sayac.json`'da.
  **24 baskı saati ve 12 baskı** sonra açılışta, bir kez konsolda ve telefon sayfasında öneri; geçiş OTOMATİK DEĞİL
  (kullanıcı kayıtları gözden geçirip `pause_mode = "aktif"` yapar). Referans: yazarın gölge evresi 11 baskı, ~22 saat
  (K49); kullanıcı biraz yukarı aldı.
- Doğrulama: sahte Moonraker'a deney10 (mandal açık) logu oynatıldı: gölge 2 karar, Moonraker'a istek 0, sayaç +0.73 sa,
  +2 olay; standby → printing ile 12. baskıda eşik mesajı bir kez; aktif ve anahtarsız config 2 duraklatma isteği
  gönderdi. `baseline_snapshot --check v0.3` IDENTICAL.

## K71 — Filaman çapı Klipper'dan; PID'siz ısıtıcıda plan referans kontrolcüyle (2026-10-25, kullanıcı kararı, UYUMLULUK, kural 7 kapsamı dışı)
Başka yazıcı engelleri taramasından (K70 ile aynı gün). İkisi de bilinen geometri/yapılandırmadan gelir, yeni fizik
değil (kural 7'nin güncel hali).
- **Filaman çapı:** K_FIL 1.75 mm filamentin mm/s'si başına tanımlıydı; 2.85 mm'de aynı uzunlukta (2.85/1.75)² = 2.65 kat
  plastik akar, k_fil (tavan 1.6) bunu karşılayamaz → yanlış alarm/kaçırma. Artık `FLOW_RATIO = (d/1.75)²` K_FIL'in
  kullanıldığı her yerde (model adımı, eksik güç, öğrenicinin iki baskı terimi, sınıflandırıcı). d: canlıda bağlanırken
  Klipper'ın `configfile.settings.extruder.filament_diameter`'ı (Klipper'da zorunlu alan), okunamazsa uyarı + profil
  değeri; çevrimdışı araçlar `profile.toml` `hotend.filament_diameter_mm` (varsayılan 1.75). Plan `printer.cfg`'deki
  çapı kullanır (sabit 1.75 kaldırıldı). 1.75'te oran tam 1.0 → sonuçlar birebir.
- **PID'siz ısıtıcı:** plan `printer.cfg`'den pid_kp/ki/kd okuyordu; watermark ya da MPC'li yazıcıda plan "KeyError"
  ile düşüyordu (ikiz etkilenmiyordu). Kullanıcı "ideal kontrolcü"yü seçti; simülasyonda sıcaklığı her an hedefte
  tutan bir kontrolcü 3 düğümlü modelde gecikme yüzünden kararsız, bu yüzden ideal kontrolcü referans yazıcının ayarlı
  PID'siyle gerçeklendi (yazici/printer.cfg; nozzle kazançları 40 W / P_MAX ile ölçekli, tabla aynen): ısınmada tam
  güç, hedefte yükün gücü. Konsolda ve plan özetinde "PID yok (control = watermark) - referans kontrolcu, isinma sureleri
  yaklasik" uyarısı.
- Doğrulama: `baseline_snapshot --check v0.3` IDENTICAL. Plan (30 katmanlı deneme G-code'u): normal printer.cfg ile
  CSV değişiklik öncesiyle byte byte aynı; PID'siz cfg + 60 W profil: hedefe 0.52 dk (40 W: 0.89), tutmada T1 − hedef
  std 0.07 °C (ayarlı PID ile aynı), pwm 0.411 = 0.619 × 40/60 (aynı watt); 2.85 mm cfg: akış 10.79 / 4.09 mm³/s =
  2.64 (beklenen 2.65), tutma std 0.19 °C. Sahte Moonraker: 2.85 → "filaman capi ... x2.65", 1.75 → sessiz, alan yok →
  uyarı.

## K72 — Klipper nesne adları config.toml'da (fan_generic parça fanı, tablasız yazıcı) (2026-10-25, kullanıcı kararı, UYUMLULUK)
İkiz yalnız `[extruder]`, `[fan]`, `[heater_bed]` adlarını dinliyordu; parça fanı `[fan_generic …]` olan ya da tablası
olmayan yazıcılar desteklenmiyordu (TESTING.md'de açık engel). Yeni fizik değil (kural 7 kapsamı dışı).
- `config.toml` `[klipper]` `hotend` / `part_fan` / `bed` (varsayılan stok adlar; `bed = ""` = tabla yok). Abonelik,
  ilk durum, bildirimler, bağlanırken filaman çapı (`configfile.settings.<hotend>`) bu adları kullanır. Klipper'da
  olmayan bir ad bağlanınca açıkça yazılır (hotend: "ikiz sicaklik alamaz", fan/tabla: "0 kabul ediliyor").
- Plan: `Machine(cfg, hotend, bed, part_fan)` aynı adlarla (canlı ikiz geçirir). `[fan_generic X]` parça fanı
  `SET_FAN_SPEED FAN=X SPEED=` ile okunur (M106 de okunmaya devam eder: çoğu yapılandırma M106'yı buna bağlar).
  Tabla yoksa G-code'daki M140/M190 yok sayılır (yoksa plan bir tabla simüle edip besleme düşümü ekliyordu).
- Çok takımlı yazıcılar (IDEX, takım değiştirici) hâlâ desteklenmiyor (TESTING.md).
- Doğrulama: `baseline_snapshot --check v0.3` IDENTICAL; plan varsayılan adlarla değişiklik öncesiyle byte byte aynı;
  `[fan_generic part_fan]` + `SET_FAN_SPEED … 0.50196` → fan 0.502, ısıtıcı farkı < 1e-9 W (M106 S128 ile aynı); ad
  verilmezse fan komutu yok sayılır; tablasız: bed_pwm 0. Sahte Moonraker (deney10): stok adlar ve fan_generic +
  tablasız config aynı 2 duraklatma kararı, fan %25 okunuyor; config'te ad yoksa iki uyarı, çökme yok.

## K73 — Baskıya giden ısı test kulesi `yazici/heat_tower.py` (2026-10-25, ARAÇ, MODEL DEĞİŞMEDİ, gerçek baskı bekliyor)
Fikir Reddit'ten (ekstrüzyon kalibrasyonu); havaya ekstrüzyon yalnız filamentin ısınmasını verir, nozzle'dan taze
plastiğe iletim baskıda olur (K08) → slicer'sız üretilen bir kule. Kalibrasyon baskısından AYRI (kullanıcı kararı):
tabla, filament ve sıra farklı; kulenin analizi kalibrasyonun kayıplarına dayanır.
- **generate:** 40 mm kare, 4 duvar, 0.45 mm çizgi, bölüm içinde sabit hız. Merkez (4 mm³/s, fan %60, 0.2 mm) +
  her seferinde tek değişken: akış 2/6, fan 0/30/100, katman 0.15/0.3; merkez her gruptan sonra tekrar (kayma
  kontrolü); başta ölçülmeyen bir giriş bölümü (fan ilk açılınca nozzle tarafı depoladığı ısıyı bırakıyor). Baskıdan
  önce fansız 150 s tutma (günün k'sı). Bölüm ≥ 180 s. 245 °C PETG: 12 bölüm, 32 mm, ~43 dk, ~11 g. Bölümlerin Z
  aralıkları `_sections.csv`'de. 6 mm³/s üst sınır: K62'de ~8 eriyik sınırını aştı.
- **analyze:** her bölümde baskıya giden ısı = ısıtıcı gücü − (k × (blok + fan kaybı) + heatsink yolu), öğrenicinin
  denklemiyle aynı; ölçülen/beklenen filaman ısısı = bölümün k_fil'i. Bölüm başından 40 s (fan adımında depolanan ısı)
  ve sondan 10 s (net besleme 10 s ortalama) atılır; yalnız bölümün kendi akışının yarısından fazlasıyla basılan ve
  hedefi açık anlar. k: logdaki k_loss'un ilk bölümden hemen önceki değeri (ya da `--k`).
- **Sentetik sınama** (`--synthetic`: planın simülasyonu, k_fil bilinen): k_fil 1.0 / 1.33 / 1.6 her bölümde
  ±0.006 içinde geri bulundu (ilk taslakta ilk bölüm 1.24, son bölüm −2.0 / 1.39 idi → giriş bölümü, hedef ve uç
  kırpma eklendi). Bölüm 90 s'de analiz penceresi ~50 s: R_PRINT'e göre gürültü ~1 W, ölçülen 1.3–3.7 W → 180 s'ye
  çıkarıldı (~145 s analiz, ~0.6 W).
- Sınırlar: geometri (ince duvar, dolgu, köprü) değişmiyor; kule k_fil için daha iyi bir başlangıç verir, baskı içi
  öğrenme yine gerekir. Sentetik doğrulama aracın kendisini sınar, yazıcıyı değil: ilk gerçek baskı (yeni nozzle,
  taze kalibrasyondan SONRA) asıl sınav.

## K74 — ÖN KAYIT: nozzle değişiminde uyum mu, yeniden kalibrasyon mu? (2026-10-26, sonuç görülmeden donduruldu)
K66'nın yerine (K66 eki). Pirinç → TZ3.0 bi-metal sertleştirilmiş çelik nozzle. Soru (kullanıcı: "ikiz değişen parçalara
uyum sağlayabilmeli"): eski sayılarla devam edip k'yı öğrenmeye bırakmak mı yeterli, yoksa taze kalibrasyon mu gerekli?
- **Modeller:** A = bugünkü sayılar (eski nozzle, calibration.json/kod), B = yeni nozzle'ın taze kalibrasyonu
  (`calibrate.py --staged`, `calibration_245` baskısı). İkisi de k = 1 başlar ve k'yı kendisi öğrenir (zincir oynatma).
- **Sınama verisi:** yalnız yeni nozzle kayıtları, kalibrasyon baskısının KENDİSİ HARİÇ (B ona fit edilir): ısı kulesi +
  sonraki ilk normal PETG baskıları, toplam ≥ 4 baskı saati. Kısa tutuldu (kullanıcı: 10–15 saat beklemek adil değil).
- **Ölçütler (K66 ile aynı):** B kabul edilir, hepsi sağlanırsa: (1) TÜMÜ en az 0.05 °C iyileşir; (2) fanlı tutma RMSE
  en çok +0.10 °C kötüleşir; (3) etiketsiz/yanlış GUC olayı artmaz; (4) `slow_fault_test` dört senaryoda yakalanan
  azalmaz. Eylül ve eski etiketli arşiv bu sınamada kullanılmaz (eski donanım). Geçmezse A kalır ve "aynı yazıcıda nozzle
  değişimini öğrenme karşılıyor" sonucu yazılır; geçerse kullanıcı onayıyla calibration.json B olur.
- **Raporlanacak (ölçüt değil):** değişim sonrası 245 °C fansız 5 dk tutmada k'nın seyri (başlangıç, 5. dk) ve KAYIP
  alarmının kabul süresi; ısı kulesinde k_fil (çelik uç taze plastiğe daha az ısı verebilir); B'nin C/R değerlerinin
  21.10 kalibrasyonundan farkı (±2 se ile); bakım göstergesinin sabit 1.00 referansına göre kayması (k kalıcı ±0.06'dan
  fazla kayarsa yanlış bakım önerisi riski).
- **Nozzle günü sırası:** yedek → takarken ikiz KAPALI (elle müdahale tutma sanılmasın, K22) → ikizi başlat, 245 °C
  fansız 5 dk (isteğe bağlı fan %60 3 dk) → kalibrasyon baskısı → ısı kulesi → normal baskılar. Logları Claude'a ver.
- **Ek (2026-10-26, basılmadan): değişimden önce pirinç referansı.** Kalibrasyon baskısı filamentsiz, tıkalı asıl
  pirinç nozzle'la basılabilir (akış yok; tıkaçtaki plastiğin ısı kapasitesi ~%1). Amaç: 23.10'da heatsink vidaları
  sıkıldığı için 21.10 kalibrasyonu (K45) bugünkü "eski donanımı" temsil etmeyebilir → nozzle dışında her şey
  aynıyken bir "önce" (A'); aynı baskının ikinci tekrarı, aracın tekrarlanabilirliğini de gösterir. İkinci
  pirinç nozzle (uzun, fan akışını bozuyor) KULLANILMAZ: fan kaybı geometrisi değişir. A' **ölçüt değil**: K74'ün
  modelleri (A, B), sınama verisi ve dört ölçütü değişmez. Raporlanacak: A' ile 21.10'un C/R farkı (vida etkisi,
  ±2 se) ve B'nin farkı A'ya göre (nozzle etkisi). Baskıdan sonra ikiz durumu yedekten geri yüklenir (fan tutmaları
  k'yı oynatır).
- **Ek 2 (2026-10-26, nozzle gelmeden): bakım göstergesinin referansı.** Çelik nozzle'ın kalibrasyon baskısında fan
  SONRASI fansız tutmaların k'sı (o günkü calibration.json'a göre; K76 fan hafızası yüzünden fan öncesi tutmalar
  sayılmaz) 1.00 ± 0.06 içindeyse sabit referans 1.00 kalır; dışındaysa referans o değere yenilenir (donanım değişti,
  K20 "referans yalnız donanım değişince elle değişir"). Bant K20'nin kendi bandı: soru "eski referans yanlış BAKIM
  ÖNERİSİ üretir mi" ve gösterge bunu tam ±0.06 ile karar verir. K63 sarı seviye sayacı bu kurala BAĞLANMADI (k seviyesi
  değil k_fil/ilk katman davranışı önemli; karar nozzle sonrası, parça değişimi konusuyla birlikte).
- **Ek 3 (2026-10-27, nozzle gelmeden): fizik tahminleri (ölçüt değil; hangisi tutar, raporlanır).** Bi-metal =
  genellikle iletken gövde + sertleştirilmiş çelik uç (iç yapı kesin bilinmiyor). Değişim 0.6 pirinç → 0.4 çelik uçlu.
  1. **C:** nozzle kütlenin ~%10'u, cp benzer (0.46 / 0.38 J/gK) → C_ALL farkı ≤ %3 (A' fan sonrası ile).
  2. **k (fan sonrası fansız tutmalar):** 21.10 / A' seviyesinden ±0.03 içinde (çelik uç biraz soğuk → kayıp hafif az).
  3. **R31, R_HB:** termistör bloğu ölçer, uç–blok farkı görünmez → B'nin değerleri A' ile ±2 se içinde.
  4. **k_fil (ısı kulesi tare, 4 mm³/s merkez):** pirinç provasındaki 1.19'dan %10–20 düşük (~0.95–1.07); taze plastik
     ısıyı uçtan alır, çelik uç az iletir.
  5. **Eritme sınırı:** kulede 6 mm³/s bölümünün k_fil'i merkezden belirgin düşük (sağlam pirinçte K62: ~6 temiz).
  6. **Fan hafızası (deney16):** K76'nın kaynağı eski nozzle/dişlerse A ≈ B ≈ C; değilse A > B sürer (tahmin yok,
     iki sonuç da bilgi).
  Not: 0.4'e geçişin ısıl etkisi küçük, asıl etkisi slicer'da (daha ince çizgi, daha düşük akış → k_fil'in gördüğü
  koşullar değişir); 1.33 çapası artık en iyi başlangıç olmayabilir.

## K75 — Baskı dışındaki k kayması baskıya taşınmaz (`IDLE_K_REVERT`) (2026-10-26, MODEL DEĞİŞİKLİĞİ — KAPI, kullanıcı onayı)
Olay: 23–26.10 nozzle açma (iğne, cold pull, nozzle değişimi) sırasında ikiz açıktı (Pi servisi; kullanıcı kapalı
sanıyordu). Tutma öğrenicisi elle müdahaleyi kayıp ölçümü saydı: 23.10 tıkanma oturumu sonu k 0.850 (alt sınır),
25.10 12:45–12:49 0.85 → 1.15 (üst sınır), 26.10 cold pull sonrası 1.093 (k_ref 1.007). 26.10 iki Benchy k 1.093 ile
başladı; baskılar k'yı öğretmediği için k baskı boyunca ~1.09 kaldı, yalnız duraklatılmış 245 °C beklemede 1.006'ya
döndü (gerçek değer). Kirli durum `durum_yedek/twin_state_bakim_kirli_20261026.json`'a alınıp 23.10 yedeği geri
yüklenecek (kullanıcı).
- **Kural:** KAYIP alarmı baskı dışında (print_state bilinen ve printing/paused değil) başladıysa ve sonraki baskı
  başında hâlâ açıksa k → k_ref (son kabul edilen seviye), alarm ve kabul sayaçları sıfırlanır; konsol ve
  `ariza_raporlari.txt`'ye "KAYIP_GERI_ALINDI". Geri dönüş noktası k_ref, "son baskı sonundaki k" DEĞİL: baskılar k'yı
  neredeyse öğretmediğinden o, gerçek bir bakım değişikliğini her baskı başında yeniden geri alırdı. Yeni eşik yok:
  KAYIP bandı (0.08) kullanılır. K22'nin reddettiği "yalnız baskıda öğren" bu değil: baskı dışı öğrenme sürer.
- **Kapı:** (1) fiziksel: baskı dışında elle yapılan iş donanımın durumunu ölçmüyor. (2) ayar (canlı başlangıç) TÜMÜ
  3.50 = 3.50, tüm fazlar birebir: 13 log içi baskı başlangıcının hiçbirinde baskı dışı açık alarm yok. 19.10'dan beri
  log baskı başında bölündüğü için log başına oynatma etkiyi göremez → olaylar servis çalışması başına birleştirilip
  oynatıldı (aşağıda). Kapalı varyant "baskı dışında KAYIP kabulü yok" da birebir aynı → alınmadı. (3) Eylül birebir
  (print_state yok, kural devre dışı). (4) sınav (onaydan sonra) TÜMÜ 3.81 = 3.81, tüm fazlar ve alarmlar birebir;
  not: `report_v02` arşivin tamamını oynattığı için sınav alarm sayıları onaydan önce görüldü (iki varyantta aynı, kural
  ayarlanmadı). (5) etiketler: 153 log, 67 GUC olayı, 24/31 yakalama, 5 duraklatma birebir; yavaş arıza ayar ve sınavda
  değişen senaryo 0. (6) tek değişiklik. `baseline_snapshot --check v0.3` IDENTICAL (kural açıkken de).
- **26.10 olayı (servis çalışması 11:56 → 12:47 birleşik):** kapalı: 12:25 baskı k 1.093, 12:33 GUC_AZALDI 64 s
  (kullanıcı iptal), 12:34 baskı k 1.093, 12:42 GUC_AZALDI 175 s → duraklatma; normal bölümde eksik güç ort +0.91 W.
  Açık: 12:25'te 1.093 → 1.007, ilk Benchy'de alarm yok, ikinci Benchy k 1.005, GUC_AZALDI 164 s → yine duraklatma;
  normal bölümde −0.30 W. Kullanıcı: ilk baskıda küçük sorun vardı ve bekleniyordu; mesele duraklatma değil k.
  **Etiket sonrası (26.10 akşam):** ilk Benchy'de ilk katman tabladan uzaktı ve filaman nozzle'a dolanmaya başladı
  (B|C); kullanıcı babystep yapıp iptal etti. Yani K75 açıkken kaybolan 64 s'lik alarm gerçek (küçük) bir sorundu:
  doğru k ile eşik altı kalıyor, yanlış k onu tesadüfen eşiğin üstüne itmişti. Bu bir tespit kaybı değil, yanlış k'nın
  verdiği şans; ama eşik altı ilk katman sorunları K63 sarı seviyenin konusu olarak not edildi.
  23.10 ve 25–26.10 gecesi oturumlarında baskı yok (değişmez; kayma 26.10 ilk baskı başında geri alınıyor).
- **Sınırlar:** bant altı kaymalar geçer (17.10/K22: 0.057, ~1 W). 26.10'da pay 0.006 idi (1.093 − 1.007 = 0.086).
  Gerçek donanım değişikliği 30 dk sabit boşta tutma olmadan baskıya girerse geri alınır; nozzle gününde kalibrasyon
  baskısı (iş) k'yı yeniden öğrenir (K74 sırası uygun). Bakımda ikizi durdurmak hâlâ en temizi; kural güvenlik ağı.
- **AÇIK — ayrı geri alma eşiği:** geri alma için banttan dar bir eşik (ör. 0.05) bugünkü olayı güvenle yakalardı ama
  ayarlanacak tek olay var (veriyi ezberleme riski). Bant altı ya da kıl payı bakım kaymaları tekrarlarsa ayrı aday
  olarak kapıdan geçirilecek (kullanıcı kararı 26.10). Not: 0.08 bandının kendisinin de türetilmiş gerekçesi yok
  (v0.1 öncesinden; geriye dönük: doğal gezinme 0.02–0.05'in ~2 katı, ilk katmanda ≈ 1.4 W, GUC eşiğinin ~yarısı).
- Canlı konsol mesajı sahte Moonraker ile SINANMADI (araç eski oturumun scratchpad'inde); `Twin` yolu olay
  oynatmasıyla sınandı.

## K76 — Pirinç referansı (A', K74 eki): ikinci kalibrasyon baskısı ilk 10 dakikada +2 W (2026-10-26, ANALİZ, MODEL DEĞİŞMEDİ)
`calibration_245.gcode` 26.10 13:37–14:31, tıkalı (iğne + cold pull ile açılmış) asıl pirinç nozzle, filamentsiz;
log `loglar/deneyler/kalibrasyon_245_ikinci.csv`. Öncesinde durum yedeği (k 1.031, k_ref 1.007), sonra geri
yüklendi (doğrulandı). K75 canlıda: baskı başında alarm yoktu, geri alma olmadı (beklenen).
- **Tam log `--staged`, 21.10 (`_ilk`) ile aynı araç:** güç rms 1.05 → 0.62 W (21.10: 0.73 → 0.24), blok kaybı
  ×1.015 (×0.941), HA2_FAN 0.0307 (0.0368), eşik 0.076 (0.160), T1 rms 5.34 → 5.19 °C (2.29 → 1.96); C_ALL 1.026 ±0.007
  (0.944), R31 ×1.65 ±0.09 (×1.45), R_HB ×1.40 ±0.07 (×1.11). Çoğu fark ±2 se DIŞINDA → bu hâliyle tekrarlanamaz.
- **Neden:** 245 °C fansız tutmalar 3.2 ve 8.8. dk'da 20.0 W, 24.4 ve 28.6. dk'da 18.1–18.3 W; 21.10'da beşi de
  17.3–17.6 W. Basamak arada, 11–23. dk fan tutmaları sırasında; tutmaların İÇİNDE sönüm yok. Ortak nokta: iki baskıda
  da fan bir kez çalıştıktan sonraki fansız kayıp aynı seviyede. 21.10 sıcak başladı (T1 66 °C, tabla 70 °C) ve G-code'un
  "soğuk başlangıç" adımı fanı %100'de T < 40'a kadar çalıştırdı; 26.10 soğuk başladı (26 °C), adım atlandı, fan ilk
  kez 11. dk'da döndü. Fizik adayı açık: nozzle ucunda asılı PETG (cold pull artığı, ısınınca sarkan iplik = kanat) ya
  da gevşek oturan çorap, ikisini de fan akışı değiştirebilir; "soğuk çevre" ısınması değil (tutma içinde sönüm yok).
  Kullanıcıya soruldu (kâğıtta damla, uçta iplik, çorap).
- **Fan sonrası kısım (23.5. dk'dan, tanı amaçlı kesim, 6 tutma):** güç rms 0.53 → 0.05 W; blok kaybı ×0.964 (21.10'a
  göre +%2.4), HA2_FAN 0.0371 / eşik 0.158 (21.10: 0.0368 / 0.160, aynı); R31 ×1.29 ±0.13, R_HB ×1.17 ±0.10 (21.10
  ile ±2 se içinde); C_ALL 0.905 ±0.010 ve CAP_T_COEF ×1.53 kesimde ısınma rampası olmadığından birbirine bağlı
  (karşılaştırılamaz). → 23.10 vida sıkma ve nozzle temizliği donanımı ölçülebilir biçimde DEĞİŞTİRMEMİŞ (kayıp
  +%2–4, fan eğrisi birebir). K74'ün "önce"si için fan sonrası değerler kullanılır; tam log değil.
- **Paylaşmadan önce ders (K74'ün de nedeni):** kalibrasyon baskısının başlangıcı başlangıç sıcaklığına bağlı
  (soğuk başlangıç adımı koşullu) ve araç ilk tutmalardaki bir geçici olayı fark etmeden fit ediyor. Aday düzeltmeler
  (kök neden anlaşılınca, tek tek): G-code başında koşulsuz bir fan adımı; `calibrate.py --staged` aynı sıcaklık/fan
  tutmaları arasında > ~0.5 W fark görürse uyarsın. Nozzle gününde (K74 adım 4) uç ve çorap kalibrasyon baskısından
  önce kontrol edilecek.
- **Deney16 (`yazici/deney16_fan_hafiza.gcode`, 26.10 14:52, soğuk başlangıç 25 °C, log
  `loglar/deneyler/deney16_fan_hafiza.csv`):** 245 °C fansız tutmalar A (fan hiç dönmemiş) 19.9–20.3 W, B (2 dk %100
  sonrası) 18.2–18.3 W, C (ikinci çalışma sonrası) 17.9–18.4 W → **tekrarlanabilir**, tek seferlik iplik değil; tutma
  içinde sönüm yok (ısıl kütle değil, bir "durum" değişiyor). Kullanıcı uçta iplik/damla görmedi. Fanlı %100 ikinci
  çalışmada 1.5 W daha yüksek (24.1 → 25.6 W). **Yeni:** arşiv taraması (aynı oturumda fan öncesi ve sonrası 245 °C
  fansız tutma) yalnız deney15'i buluyor: 21.10 soğuk başlangıç (23 °C), önce 17.37 / sonra 17.14 W (+0.22) → etki
  21.10'da YOKTU, 23–26.10 nozzle işlerinden (tıkanma, iğne, cold pull, vida sıkma) sonra çıktı; fan sonrası seviye de
  21.10'dan +0.8 W. Uzaktan ayrılamayan adaylar: çorap oturmuyor (ısıl çevrimde açılıp fan akışıyla oturuyor),
  dişlerden sızan plastik bloğu sarıyor, blok/heat break teması, fan kanalı konumu. Nozzle günü fiziksel kontrol +
  değişimden sonra deney16 bir kez daha: etki kaybolursa kaynak eski nozzle/dişler. Kullanıcı kontrolü (26.10 15:30):
  çorap ve dişlerde görünür bir şey yok → görünür sızıntı/çorap adayı zayıfladı; karar nozzle günündeki deney16'ya.
  Model için anlamı: her baskının fansız ilk katmanı "fan öncesi" durumda; etki kalırsa ilk katmanda ~+2 W fazla kayıp
  (GUC_ARTTI yönü) beklenir.

## K77 — Isı kulesi: bölüm başı dara, çizgi genişliği printer.cfg'den (2026-10-26, ARAÇ, MODEL DEĞİŞMEDİ, basılmadan)
Kuru prova (kullanıcı: kendi kullanmadan paylaşmamak). Klipper sınırları, E modu, başlangıç/bitiş sorunsuz; iki sorun:
- **k duyarlılığı:** K73 analizi baskıya giden ısıyı "ölçülen güç − k × model kaybı" diye okuyordu; fan %60'ta kayıp
  ~23 W, sinyal ~2.5 W (büyük iki sayının farkı). Sentetik koşuda analize k'yı kaydırınca merkez k_fil (doğrusu 1.33):
  +0.05 → 0.75, +0.10 → 0.18, −0.10 → 2.48. k ise kulenin fansız 150 s tutmasından (fan hiç dönmemişken, K76 fan
  hafızası ~+0.1) ve gün içi gezinmeden (0.02–0.05) geliyordu → sonuç kullanılamazdı.
  **Dara:** her analiz bölümünden önce (giriş hariç) 1 mm geri çekme, kule tepesinin 1.1 mm üstü, ilk köşenin 3 mm
  dışı, bölümün fanında 80 s; baskıya giden ısı = baskı gücü − daranın son 40 s gücü (küçük sıcaklık farkı model
  kaybıyla düzeltilir). k ve fan hafızası farkta sadeleşir, gezinme her bölümde yeniden daralanır. Baştaki fansız
  tutma kaldırıldı. Model tabanlı tahmin `k_fil_model` sütunu olarak karşılaştırmaya kaldı. Kule ~43 → ~56 dk.
  Sentetik: k 0.9 / 1.0 / 1.1 ve k_fil 1.0 / 1.33 / 1.6'da her bölüm ±0.001 (model sütunu aynı k hatalarında
  0.18…3.59). Sınır: sentetikte dara ile baskı konumu arasında kayıp farkı yok; gerçekte nozzle kulenin üstündeyken
  ve yanındayken fan akışı biraz farklı (tekrarlanan merkez bölümleri bunun ve kaymanın tutarlılığını gösterir).
- **Z filtresi hatası (K73'ten):** bölüm satırları `z ≥ z_from − 0.001` ile seçiliyordu; z_from = önceki tepe + 0.001
  olduğundan önceki bölümün son katmanı da bölüme giriyordu (sentetikte görünmüyordu, gerçekte fan %100'ün son katmanı
  merkeze sayılırdı). Tolerans 0.0005'e indi.
- **Çizgi genişliği:** 0.45 sabitti (0.4 nozzle); Klipper'da şu an 0.6. Artık `--cfg` printer.cfg'nin
  `nozzle_diameter` × 1.125 (0.4 → 0.45, 0.6 → 0.68), filament çapı da oradan (K71 gibi); `--nozzle`, `--width`
  elle. Prime çizgisi de bu genişlikte. `; filament_type` satırı eklendi (`--material`, ikiz CSV'ye yazar).
  `heat_tower_245.gcode` yeni nozzle için `--nozzle 0.4` ile üretildi (repo'daki printer.cfg kopyası hâlâ 0.6).
- Nozzle günü sırasına (BASKI_KUYRUGU) eklendi: `nozzle_diameter: 0.400`, Orca 0.4 profili, eski "245 °C fansız
  5 dk" boşta tutmasının yerine deney16 (bir iş: K75 öğrenilen k'yı geri almaz).
- **İlk gerçek prova (27.10, 0.6 pirinç, kısmen tıkalı; `heat_tower_245_n06.gcode`, `--nozzle 0.6`):** 1. deneme
  filaman takıldı, 2. tablaya tutunmadı; 3. deneme (`loglar/baskilar/2710_1154_petg_heat_tower_n06_prova.csv`)
  4 bölüm. Tare ile baskıya giden ısı: merkez (4 mm³/s) 2.31 W → k_fil 1.19, flow 2 1.22 W → 1.25, flow 6 0.27 W →
  0.10 (beklenen 2.88 W: tıkalı nozzle akışı veremedi, havaya baskı; eksik güç bölüm boyunca +3…+4 W, GUC_AZALDI
  174 s → ikiz duraklattı, doğru). Model tabanlı sütun merkezde 1.60 (k hatasının gerçek veride görünüşü), flow 2'de
  1.24. Tare sonrası ilk 20 s eksik güç merkezde −0.4, flow 2'de +0.2 W → sızıntı ısıl olarak sorun değil; köşedeki
  sızıntı görsel (aday: tare sonrası kısa prime çizgisi, sağlam nozzle'da bakılacak). K75 canlıda ilk kez tetiklendi
  (1. deneme başı: boşta 1.078 → 1.007; konsol mesajı çalıştı).
  Analiz düzeltmeleri: (1) yarıda kalan baskıda boş pencere çökmesi; (2) gerçek logda `pos_z` tare kalkışını bölümün
  Z aralığına koyuyor ve 10 s net besleme tare başında hâlâ yüksek → bölüm başı tare başı sanılıyordu (sentetikte Z
  `;Z:` yorumundan geldiği için görünmedi); satırlar artık anlık ekstrüzyonla (`extrude_velocity` / plan `akis_anlik`)
  ayrılıyor. Sentetik iki nozzle'da da ±0.001.
  Bilinen küçük hata (model dışı, ertelendi): canlı G-code planı k'yı `twin_state.json`'dan okuyor ve K75 geri
  almasından önce başlatılıyor → 1. denemenin planı 1.078 ile üretildi.


## K78 — Çelik nozzle günü (K74 sonuçları, kısım 1): fan çeliği %30 az soğutuyor, Benchy'lerde yanlış duraklatma (2026-10-27, ANALİZ, MODEL DEĞİŞMEDİ)
TZ3.0 bi-metal sertleştirilmiş çelik 0.4 takıldı (`nozzle_diameter: 0.400`). Sıra K74'ten saptı: kullanıcı önce
z/tabla ayarı + Benchy denedi, deney16 ve kalibrasyon baskısı sonra. Loglar `loglar/baskilar/2710_1421…1529_*celik*`,
`loglar/deneyler/deney16_fan_hafiza_celik.csv`, `kalibrasyon_245_celik.csv`; etiketler `-` (yanlış alarm), setlere
henüz girmedi (K74 sınama verisi ayrı).
- **K75 canlıda:** sıcakken sıkma (anahtar teması) k'yı boşta 1.109'a itti; ilk Benchy başında 1.007'ye geri alındı.
- **Benchy'ler (k 1.007, pirinç sayıları):** baskıda eksik güç +2.5…+5 W, sıcaklık residual'ı +13…+21 °C; 5 denemede
  10'dan fazla GUC_AZALDI, 15:09'da 190 s → ikiz DURAKLATTI. Kullanıcı: baskı normaldi → **ilk yanlış duraklatma**
  (K50'den beri 0 idi). Duraklatmada 245 °C, fan %33, akışsız 10 dk tutma: k 0.89'a oturdu, eksik güç 0. Baskıda GUC
  açık olduğu için k öğrenilemedi, her deneme eski k ile başladı: donanım değişince sıra (önce deney/kalibrasyon) şart.
- **Kalibrasyon baskısı `--staged`, 21.10 pirinç (`_ilk`) ile aynı araç:** fansız tutmalar 245: 17.35/17.19/16.96 W
  (pirinç 17.57/17.62/17.42), 215: 13.86 (14.19), 185: 11.05 (11.30), 150: 7.99 (8.09) → fansız kayıp ~%2 az
  (blok kaybı ×0.916, pirinç ×0.941). **Fan:** HA2_FAN 0.0246 (0.0368, −%33), eşik 0.189 (0.160); 245 °C'de fan
  %100'ün ek kaybı 5.2 W (7.6), %40'ın 2.6 W (4.1). Aşama 2: C_ALL 0.870 ±0.008 (0.944 ±0.007, −%8), R31 ×1.84 ±0.11
  (×1.45 ±0.09, ~2.8 se), R_HB ×1.08 ±0.12 (×1.11, aynı), CAP_T_COEF ×0.93 (×1.08, ±se içinde); güç rms 1.67 → 0.14 W.
  Fizik: çelik uç pirincin ~1/5'i kadar iletir → fanın estiği uç soğuk, konveksiyon az; fansız kaybı blok + çorap
  belirlediği için orada fark küçük. Tek k ikisini karşılayamaz (fansız ~0.92–1.00, fan %33'te 0.89 → fanlı baskıda
  k'yı ortalamak iki tarafta da hata bırakır).
- **Deney16 (çelik, soğuk başlangıç 36 °C):** 245 °C fansız A 18.72 / B 18.82 / C 18.81 W → A ≈ B ≈ C, **fan hafızası
  yok** (K76'nın kaynağı eski nozzle/dişler). Fan %100: 23.5 / 23.7 W (pirinç 24.1 / 25.7).
- **AÇIK — oturumlar arası 1.5 W:** deney16'nın fansız tutmaları 18.8 W, 40 dk sonraki kalibrasyon baskısının (o da
  soğuk başlangıç, aynı konum X117 Y117 Z50) 17.0–17.4 W; fan %100'de de +1.1 W. Tutmaların içinde sönüm yok. Fark yalnız
  oturumlar arasında; K76'daki pirinç A/B farkıyla aynı büyüklük (20.0 / 18.0) → "fan hafızası" büyük olasılıkla bu
  oturum durumunun pirinçteki görünümüydü. Tek fark: deney16'da tabla Benchy'den ılık (50 → 29 °C), kalibrasyonda 24
  °C (ılık tabla kaybı AZALTMALI, ters yön). Kullanıcıya soruldu (arada nozzle ucu temizlendi mi, sarkan PETG, çorap).
- **K74 tahminleri (Ek 3):** 1 C ≤ %3 → TUTMADI (−%8; nozzle kütlesi beklenenden farklı olabilir); 2 fansız k ±0.03
  → kalibrasyonda tuttu (−%2), deney16 ile çelişik (+%7, yukarıdaki açık); 3 R31 → TUTMADI (~2.8 se), R_HB tuttu;
  4–5 (k_fil, eritme sınırı) ısı kulesini bekliyor; 6 fan hafızası → "kaynak eski nozzle" (A ≈ B ≈ C).
- **Bakım referansı (Ek 2):** kalibrasyonun fan sonrası fansız tutmalarında ikizin k'sı 0.90–0.92 → kurala göre
  1.00 ± 0.06 DIŞINDA (referans yenilenir); ama aynı gün deney16 1.00. Açık madde çözülene kadar referans kararı ERTELENDİ.
- **Ek (27.10 gece): ısı kulesi çelikte (`heat_tower_245.gcode` 0.4, brim 10 halka, tabla 85 °C, merkez 100,100,
  START_GCODE; log `loglar/baskilar/2710_1922_petg_heat_tower_celik.csv`, tamamlandı, gölge mod).** İlk denemeler
  tutunmadı: üreteç tablayı 80 °C ve merkezi 117,117 (Klipper hareket alanı) alıyordu; Orca profili 200 × 200 / 85 °C.
  Dara (`analyze`) k_fil: merkez 4 mm³/s dört kez 1.30 / 1.54 / 1.43 / 1.58 (ort. 1.46); akış 2: 1.06, akış 6: 1.15;
  fan 0 / 30 / 100: 1.42 / 1.25 / 1.56 (fana belirgin bağlılık yok); katman 0.15 / 0.3: 1.55 / 1.33. Model tabanlı
  sütun 1.30–1.79 (k hatası, K77'nin gösterdiği gibi). Dara gücü baskı boyunca düştü (merkez 21.68 → 20.4 W) ve ilk
  bölümler düşük k_fil verdi: oturum başında yüksek kayıp durumu baskı içinde sönüyor (yukarıdaki AÇIK maddeyle aynı
  aile; dara bölüm başında alındığı için erken bölümlerde baskıya gideni küçük gösterir).
  **Tahmin 4 TUTMADI** (0.95–1.07 beklenmişti, ters yönde: ~1.45; karşılaştırılan pirinç 1.19 kısmen tıkalı nozzle'dan,
  zayıf referans). Fan kapalıyken bile 1.42 → baskıya filamanın ısınmasından fazlası gidiyor (uç–katman teması; modelin
  fansız 1.0 sabiti çelikte eksik kalabilir, A0 ile karşılaştırılacak). **Tahmin 5 kısmen:** akış 6 merkezden ~%20
  düşük (eritme sınırı adayı), ama akış 2 de düşük (sapma erken bölümde, sönen durumla karışık).
  Canlıda KAYIP kabul edildi: k_ref 1.007 → 0.903 (fanlı baskı seviyesi). Fansız baskılar artık bu k ile başlar
  (fansız gerçek ~0.92–1.00) → K74 B kararı verilene kadar bakım göstergesinin "k düşük" önerisine dikkat.
- **Ek (27.10 gece, ARAÇ): kule üreteci düzeltmeleri (kullanıcı gözlemleri).** Tabla 85 °C ve merkez 100,100 varsayılan;
  `--start` verilince kendi prime çizgisi çizilmez (makro çiziyor, çift çizgi vardı); brim (`--brim`, 10 halka) içten
  dışa. Dara sızıntısı: geri çekme 1 → 2 mm (all-metal hotend'de uzun geri çekme 80 s beklemede ısı kırıcıda tıkanma
  riski, bu yüzden 2'de kaldı), daradan sonra havada 1 mm prime (F120, analizin akış eşiğinin altında: bölüm başı
  değişmez) + 10 mm hızlı silme. Sentetik analiz yine her bölümde 1.33; dara örneği ~140 → ~115. Basılmadı.
- **Ek (27.10 gece): oturum başı 1.5 W için ayırma deneyi (deney17, basılmadan).** Arşivde tabla sıcaklığı adayı
  zayıf: 27.10 çelik deney16 tabla 46 → 29 °C soğurken 18.8 → 19.0 W düz kaldı, 26.10 pirinç tabla 26 °C'de 20.2 W.
  Yüksek seviyeler nozzle işi ya da baskı sonrası (cold pull, Benchy'ler), düşükler boşta bekleme ya da fan sonrası →
  aday: uçta kalan plastik (kanat gibi ek yüzey; %100 fan pirinçte kopardı, çelikte yapışık kaldı). Deney17: A bulunduğu
  gibi → PAUSE, uç temizlenir → B → havada 15 mm purge → C → fan %100 → D → PAUSE, temizlik → E. Kalıntı ise A > B,
  C > B, E ≈ B; değilse A = B = C = E (aday çürür; sonra besleme gerilimi / oturma). Ölçüt: tutmaların son 180 s
  ortalaması, fark > 0.5 W anlamlı (tutma içi gürültü ~0.2 W).
- **Ek (27.10 gece, HATA DÜZELTMESİ, model dışı): canlı planın k'sı (K77 ekindeki bilinen hata).** Plan baskı başında
  ikiz o mesajı işlemeden başlatılıyor ve k'yı `twin_state.json`'dan okuyordu → K75 geri alması plana yansımıyordu
  (27.10 ilk kule denemesi: plan 1.078, baskı 1.007). Artık plan isteği bekletiliyor, `Twin.on_message`'dan sonra
  ikizin o anki k'sıyla başlatılıyor (`plan_for_live(k=)`; verilmezse eski davranış). Tahmine/alarma dokunmaz:
  `baseline_snapshot --check v0.3` öncesi/sonrası skorlar birebir aynı (63 fark yalnız karneden sonra eklenen loglar).
  Canlı döngü sahte Moonraker'la SINANMADI; doğrulama ilk baskıda "G-code plani hazir … (k X)" satırının ikizin
  k'sına eşit olması.

## K79 — Deney işaretli işlerde öğrenilen durum iş sonunda geri yüklenir (2026-10-28, ÖN KAYIT, kod yazılmadan)
Sorun: filamentsiz deneyler (deney16/17 …) tutmaları bilerek uç koşullarda yapar (fan %100, uç kirli/temiz); öğrenici
bunları normal tutma sayıp k'yı (ve kabul olursa k_ref'i) taşır. Bugün elle: yedek → deney → sudo ile geri yükleme
(27.10'da bir kez unutuldu). Öneri: G-code'da `; twin: experiment` satırı (yeni dışa açık arayüz → İngilizce, kalıcı)
olan iş bitince (printing/paused → başka durum) ikiz k, k'nin kovaryansı, k_ref ve KAYIP alarm/kabul sayaçlarını iş
başındaki değerlerine kendi içinde döndürür (K75 geri alımından SONRAKİ değerler); k_fil zaten her baskı başında
çapalanır. Log tam yazılır (analiz kaybı yok); deney sırasında alarm/öğrenme davranışı değişmez. İşaret G-code planıyla
birlikte okunur (planın indirdiği dosyadan); okunamazsa geri yükleme olmaz (güvenli varsayılan: bugünkü davranış).
**Kalibrasyon baskısı İŞARETLENMEZ:** donanım değişiminden sonra amacı yeni seviyeyi öğretmek (K74 sırası); aynı
donanımda tekrar kalibrasyonda geri yükleme elle kalır. Bilinen sınır: deney sırasında servis yeniden başlarsa iş başı
durumu kaybolur (yedek yok), geri yükleme olmaz.
**Kapı (ölçütler, sonuç görülmeden):** (1) fiziksel gerekçe yukarıda; (2)–(5) işaretsiz loglarda davranış BİREBİR
aynı: `baseline_snapshot --check v0.3` öncesi/sonrası aynı skorlar (evaluate işaret görmez; etiketli arızalar ve yavaş
arıza testi bu yüzden değişemez); (6) işlev testi: çelik deney16 logu (k 1.025 → 1.018, arada fan %100'de 0.95) işaretli
oynatılınca iş sonunda k, k_ref ve alarm durumu iş başıyla aynı; işaretsiz oynatmada k serisi bugünküyle birebir aynı.
Kullanıcı onayı (tek değişiklik).
**K79 karnesi (28.10, kod yazıldıktan sonra):** (2)–(5) `baseline_snapshot --check v0.3` skorları öncesi/sonrası
BİREBİR aynı (63 fark yalnız karneden sonra eklenen loglar, değişiklikten önce de vardı). (6) çelik deney16 logu iş
başı k 1.025 / k_ref 1.007 ile: işaretsiz oynatmada k 0.947–1.047 gezip 0.990'da bitiyor, seri `evaluate.replay` ile
birebir; işaretli oynatmada iş sonuna kadar seri aynı, `complete` satırında k 1.008 → 1.025 geri, k_ref, alarm ve k
varyansı iş başıyla aynı. SINANMAYAN: deney içinde KAYIP kabulü (bu logda olmadı; aynı yol, k_ref de geri döner),
canlı döngüde işaret okuma (`plan_job` → `on_plan`; sahte Moonraker yok, ilk işaretli deneyde konsol satırı ve
`DENEY_GERI_YUKLENDI` raporu). İşaret 12 `yazici/deney*.gcode`'a ve `ariza_deneyleri.py` üretecine eklendi (üreteç
deney10–13'ü işaret dışında birebir yeniden üretiyor); kalibrasyon ve ısı kulesi işaretsiz.
**K79 KABUL** (28.10, kullanıcı onayı): commit + deney dosyaları Mainsail'e; Pi'ye deploy kullanıcıda.

## K80 — Kalibrasyon araçlarında printer.cfg sınırları ve uyarılar (2026-10-28, ARAÇ, MODEL DEĞİŞMEDİ)
Başka bir yazıcıda kalibrasyonun sessizce yanlış sayı üretmesine karşı (K78'den sonraki "neden çalışmaz" listesi).
- **`yazici/calibration_print.py`:** konum, park ve sıcaklık sınırı `--cfg` printer.cfg'den: merkez = X/Y hareket
  aralığının ortası (tam mm'ye aşağı; Ender 0–235 → 117, eskisiyle aynı), park X_min, Y_max − 15 (Ender X0 Y220, K32),
  `--temp` > `max_temp` − 5 ise ya da merkez aralık dışındaysa ya da Z < 60 mm ise durur. 245/210/255 dosyaları komut
  olarak BİREBİR aynı (yalnız başlık: kalibrasyon K79 işaretsiz, aynı donanımda yedek elle).
- **`calibrate.py --staged` kontrolleri (uyarır, durdurmaz; başka hotend gerçekten farklı olabilir):** (1) aynı sıcaklık
  ve fandaki tutmalar > 0.5 W farklı → baskı sırasında hotend değişti (uç plastiği, çorap, oturma; K78); (2) bir tutma
  fit edilen kayıp eğrisinden > 0.5 W uzak (fan eşiğinin ±0.05'i hariç: modelin keskin eşiği orada bilinen
  basitleştirme, 21.10 fan %15 −0.70 W); (3) aşama 2 T1 rms > 3 °C → model bu hotend'i izlemiyor; (4) çarpanlar
  profile göre aralık dışı (kayıp ×0.7–1.4, C ×0.7–1.4, R31 ×0.5–2.5, R_HB ×0.6–1.7, HA2_FAN ×0.4–2.5); (5) kayıp ve
  C aynı yönde > ~%10 → `heater_power_w` şüpheli (ikisi de güçle ölçeklenir).
- **Sınama (arşiv):** 21.10 pirinç 0 uyarı; 27.10 çelik 0 uyarı; 26.10 pirinç (oturum durumu olan baskı) 3 uyarı:
  245 °C fansız tutmalar 20.20 / 19.93 / 18.07 W (2.13 W fark), 6 tutma eğri dışı, aşama 2 rms 5.19 °C. Kartuş gücü
  yanlış girilmiş gibi (21.10 logu P_MAX ile): 48 W (+%20) → kayıp ×1.14, C ×1.12 → uyarı (tahmin ×1.13); 32 W (−%20) →
  ×0.74 / ×0.76 → uyarı. Eşik ilk denemede 0.15'ti, +%20'yi kaçırdı → 0.10 (çelik 0.92 / 0.87 eşiğin altında kalıyor).

## K81 — Sahte Moonraker repoda; K79 ve plan-k canlı döngüde sınandı (2026-10-28, ARAÇ)
`benchmark/fake_moonraker.py LOG [LOG …] --gcode FILE --sandbox DIR`: logu (birden çok ise aynı oturumun ardışık
dosyalarını, tek Klipper saati) websocket'ten `notify_status_update` olarak `--speed` kat hızlı yayınlar; G-code ve
printer.cfg indirmesine, pause isteğine cevap verir; `--sandbox` ikizi (deploy.ps1'in dosyaları) ayrı klasöre kopyalayıp
config.toml (bu sunucu, telefon sayfası yok, gölge) ve isteğe bağlı twin_state.json yazar → gerçek dosyalara dokunmaz.
Eski scratchpad aracının yerine (kaybolmuştu). Baskıyla başlayan logun önüne 5 s 'standby' eklenir.
- **K79 canlı döngüde:** çelik deney16 + işaretli G-code, k 1.025 / k_ref 1.007 → `deney isi` satırı, iş sonunda
  "Deney bitti: … k 1.018 geri alindi, k 1.025 ve k_ref 1.007", rapor `DENEY_GERI_YUKLENDI`, kaydedilen durum k 1.025.
  İşaretsiz ısı kulesi G-code'unda satır yok (negatif kontrol).
- **Plan-k (K78 eki) canlı döngüde:** 27.10 nozzle değişimi oturumu + ilk çelik Benchy art arda: K75 "1.109 → 1.007"
  aynen yeniden üretildi, plan satırı **k 1.007** (27.10'da canlı plan 1.109 ile üretilmişti). İki "SINANMADI" notu kapandı.
- **Bulunan kenar durum (kod değişmedi):** servis açıldıktan sonraki İLK mesaj baskı başlangıcıysa `Twin` önceki
  durumu bilmediği için bunu iş başı saymaz (k_fil çapası, K75, K79 atlanır). Canlıda servis baskıdan çok önce açık;
  yalnız yeniden bağlanma tam baskı başına denk gelirse olur. Bilinen sınır olarak bırakıldı.

## K82 — K74 karşılaştırma aracı `benchmark/k74_check.py` (2026-10-28, ARAÇ, sonuç görülmeden)
K74'ün ön kaydını koda döker; çelik baskıların SKORLARINA 4 saat dolana kadar bakılmadı (`--status` yalnız liste + saat).
- **B:** `calibrate.py loglar/deneyler/kalibrasyon_245_celik.csv --staged --write benchmark/k74/calibration_celik.json`
  (0 uyarı; kayıp ×0.916, HA2_FAN 0.0246, eşik 0.189, C_ALL 0.870, R31 ×1.84). A = `calibration.json` (kullanımda).
- **Sınama verisi (kural):** `loglar/baskilar`'da ilk satırı çelik kalibrasyon baskısının bitişinden sonra olan her log,
  adında deney/kalibrasyon/bakım geçenler hariç, zaman sırasıyla. 28.10 itibarıyla 4 log, **1.39 baskı saati** (ısı kulesi
  + üç denemesi) → K74'ün ≥ 4 saati için ~2.6 saat daha. Pi'deki yeni loglar adlandırılıp buraya kopyalanmalı.
- **Ölçütler:** K74 (= K66) dördü; (4) yavaş arızalar `slow_fault_test`'in enjeksiyonlarıyla, her model KENDİ zincir
  durumundan (K66 aracı canlı başlangıç k'sını kullanıyordu, B için anlamsız).
- **Araç sınaması (çelik verisi değil):** (a) K66 kuru koşusunun tekrarı: 21.10 pirinç `--staged` B, 14.10+ ayar zinciri
  (bugün 39 log): TÜMÜ 3.43 → 3.42, ısınma +0.98, 245 tutma +0.93 kötü; soğuma −0.51, fanlı tutma −0.32 iyi; GUC dışı 5 = 5;
  yavaş arıza fan açılınca 3 W 9 → 8/23, 4 W 15 → 11/15, ortada 3 W 18 → 16/20 → GEÇMEZ. K66'nın 22.10 kuru koşusuyla
  (3.22 → 3.27, ısınma/245 kötü, soğuma iyi, yavaş arıza azalır, geçmez) aynı yön; zincir o günden beri uzadı.
  (b) Özdeşlik: B = calibration.json kopyası → bütün farklar 0.00, yavaş arıza aynı, karar "A kalır" (ölçüt 1 iyileşme ister).

## K83 — Parça değişimi: donanım dönemleri dosyası; otomatik "fan ayrışması" uyarısı REDDEDİLDİ (2026-10-28)
Kullanıcı sorusu (26.10): ikiz değişime uysun ama öncesini de hatırlasın; bakım ile parça değişimi nasıl ayrılır?
Cevap: değişim anında ısıl veride ikisi de bir k sıçraması; ayıranlar sonrası — kalıcılık (KAYIP kabulü zaten bunu
yapıyor; elle müdahaleyi K75, deneyi K79 ayıklıyor) ve ŞEKİL (çelikte fan tepkisi değişti, tek k karşılamadı).
Asıl soru "bakım mı parça mı" değil, "tek k yetiyor mu, kalibrasyon mu gerekli".
- **Dönemler (elle, `hardware_log.csv`, İngilizce: dışa açık; yerelde, repoda `hardware_log.example.csv` — `calibration.json` / `profile.toml` düzeni):** başlangıç, 13.10 bakım (fan kanalı), 23.10 bakım
  (ölçülebilir değişim yok, K76), 27.10 çelik nozzle (kalibrasyon logu, aday B, canlı k_ref 0.903). Değişimi en güvenilir
  bilen kullanıcı; ikize kod eklenmedi. Araçların tarih sabitleri (calibration_check `SINCE`, K74 kuralı) bugün elle;
  dosyadan okumaları ancak bir sonraki değişimde gerekirse (şimdi kullanılmayan kod yazılmadı).
- **Otomatik uyarı adayı (keşif, ön kayıtsız):** baskı başına S = eksik güç medyanı (fan > 0.25, baskı, T > hedef − 15)
  − fansız medyanı, her biri ≥ 3 dk. 14.10–21.10 pirinçte 25 baskı: S −1.76 … +0.74 W (çoğu −1.5 … +0.5; fansız kısım
  ilk katman, K37 tümseğiyle karışık). Çelik kule S +0.35 (k 0.90'a uymuştu); çelik Benchy'lerde fanlı/fansız ≥ 3 dk yok.
  → Ayırmıyor, kurulmadı. Şekil değişimini güvenilir gösteren şey kalibrasyon baskısının kendisi (fan basamakları).
- **Yerine (model dışı, mesaj):** KAYIP kabul satırı artık "parça değiştiyse tek k her fan seviyesini karşılamayabilir:
  kalibrasyon baskısı önerilir, hardware_log.csv'ye yazın" diyor. 27.10'da bu satır kule sırasında çıkardı.
- **K63 sayacı:** karar kullanıcıda (öneri: çelik döneminden, 27.10 17:17, sonuç görmeden K63 eki).
- **K63 sayacı, kullanıcı kararı (28.10):** sayaç 23.10'dan saymaya DEVAM eder; ön kayıt (kural, ölçütler, ≥ 20 PETG
  saati) değişmez ("eski dönemi niye çöpe atalım"). Birkaç gün baskıdan sonra duruma göre değerlendirilir. Değerlendirmede
  ölçüt değil, ek rapor: sonuçlar dönem dönem de verilir (23–27.10 pirinç, kısmen tıkalı; 27.10+ çelik, `hardware_log.csv`),
  karışımın sonucu nasıl etkilediği görünür olsun.

## K84 — K74 sonucu: A kalır (çelik kalibrasyonu B kabul edilmedi); duraklatma yeniden AKTİF (2026-10-28, SINAMA, MODEL DEĞİŞMEDİ)
`py benchmark/k74_check.py` (K82 aracı, kural değişmeden), 13 log, **6.03 baskı saati** (27.10 ısı kulesi + 3 denemesi,
28.10 Benchy'ler, yafic_v2 2.5 sa, iptal denemeleri; K74 ≥ 4 saat). Zincir k = 1'den, RMSE °C A → B:
ısınma 18.35 → 20.83, varış 19.66 → 23.61, 245 tutma 5.98 → 4.14, fanlı tutma 7.39 → 7.81, diğer tutma 3.81 → 2.92,
soğuma 7.82 → 4.33, geçiş 5.72 → 3.23, **TÜMÜ 7.94 → 8.31**. Etiket dışı GUC 7 → 3. Yavaş arıza: fanlı 3 W / 10 dk
A 2/4, **B 0/4**; fanlı 4 W / 30 dk 3/3 → 2/3; ortada aynı (2/3, 2/2).
- **Ölçütler:** 1 ✗, 2 ✗, 3 ✓, 4 ✗ → **A kalır**, Pi'ye bir şey gitmez. K66'nın pirinç kuru koşusuyla (K82 a) aynı
  yön: kalibrasyon tutma/soğuma/yanlış GUC'u iyileştiriyor, ısınma/varışı bozuyor ve fan açıkken yavaş arızayı yutuyor.
- Mutlak sayılar büyük (ısınma 18 °C) çünkü zincirde iki Pi kesintisi (28.10 10:43, 10:47; ikiz sıcak hotend'e
  "sıfırdan" başladı) ve kısa iptal denemeleri var; ikisi de iki model için aynı.
- **Duraklatma (kullanıcı kararı, 28.10):** K78'in gölge modu "K74 karar verene kadar"dı → Pi `config.toml`'dan
  `pause_mode` satırı silindi (varsayılan aktif; yedek `durum_yedek/config_golge_20261028.toml`), servis bir sonraki
  boşta yeniden başlatılır. Gerekçe: canlıda k 1.007 → 0.903 öğrendi (KAYIP kabulü 27.10); 28.10'da ~6 baskı saatinde
  canlı yanlış GUC yok, tek GUC gerçek arıza (fan kapağı düştü, C, etiketli). **Risk:** yeniden oynatmada A'nın 28.10
  Benchy'sinde yanlış GUC_AZALDI 139 s (150 s eşiğine yakın; zincir k = 1'den, canlıdakinden farklı başlangıç).
- **Fan kapağı olayı (28.10 10:20, etiket C):** Benchy ~12.5. dk, kapak düştü, fan havası doğrudan bloğa; +6…8 W,
  16 s'de oluştu, sınıflandırıcı C (yalıtım/çevre, "cereyan") doğru; kullanıcı alarmdan 68 s sonra durdurdu.

## K85 — deney17 (uç kalıntısı, K78 açık maddesi): etki YOK, oturum başı 1.5 W bugün görülmedi (2026-10-28, DENEY, MODEL DEĞİŞMEDİ)
`loglar/deneyler/deney17_uc_kalintisi.csv` (çelik 0.4, 16:21–17:01), paper punch baskısından hemen sonra, temizlenmeden.
**Sapma:** nozzle 142 °C'den başladı (protokol < 40 °C; G-code beklemiyor). 245 °C fansız tutmalar, ısıtıcı gücü
(40 W × pwm, son 180 s): A bulunduğu gibi 17.06 · ilk PAUSE (park, 8 dk) 17.27 · B temiz 17.41 · C 15 mm akıtma sonrası
17.28 · D fan %100'den sonra 17.35 · E yeniden temiz 17.32 W; eksik güç hepsinde −0.05…+0.12 W. Fan %100: 22.55 W.
- **Uç kalıntısı hipotezi ÇÜRÜDÜ:** A ilk PAUSE'da görünürde temizdi (kullanıcı); A, B, C, E ±0.2 W içinde (aranan 1.5 W).
  A > B'nin tersine A en düşük; sıcak başlangıçla uyumlu (heatsink ılık) ama fark gürültü düzeyinde.
- **Oturum başı yüksek tutma (19–20 W) bugün yok:** baskıdan hemen sonra bile 17.1 W, yani K78'deki "baskı/nozzle işinden
  sonra yüksek" gözlemi bu koşulda tekrarlanmadı. Açık madde: 26–27.10 yüksek tutmaları başka nedenli (aynı gün nozzle
  sökme/sıkma, cold pull — oturmamış temas? zamanla düşen bir şey?); şimdilik izlenir, yeni deney yok.
- Fan sonrası (D) hafıza yok: deney16'nın çelikteki sonucuyla aynı.
- Log setler.csv'ye eklenmedi (çelik dönemi logları ayar/sınav dağıtımında değil, K74/K84).

## K86 — Kullanıcıya görünen mesajlar İngilizce; `pause_mode` İngilizce değer alır (2026-10-28, v0.5 maddesi v0.4 için öne çekildi, MODEL DEĞİŞMEDİ)
Gerekçe: v0.4 testçisi `TESTING.md` gereği konsolu (`journalctl`) ve `ariza_raporlari.txt`'yi okuyacak; Türkçe konsol
ilk geri bildirimi "bu ne diyor?" yapardı. Yol haritasında v0.5'teydi; dil kuralına (18.10: sınırda İngilizce) uygun.
- **Çevrilen (yalnız string sabitleri):** `realtime_websocket.py` (konsol, telefon sayfası `lang="en"`, alarm açıklamaları,
  bakım önerisi metni, gölge sayacı notu, duraklatma ve KAYIP mesajları), `fault_classifier.py` (rapor ve kategori
  metinleri; `--labels` puanlama çıktısı geliştirici aracı, Türkçe kaldı), `session_history.py` CLI, `gcode_plan.py`
  (plan özeti, CLI). `bed_model.py`, `evaluate.py`, `benchmark/` geliştirici araçları: dokunulmadı. `calibrate.py`,
  `calibration_print.py`, `pi/install.sh` zaten İngilizceydi.
- **Değişmeyen (veri sözleşmesi):** CSV sütunları ve değerleri (`duraklat` = `aktif`/`golge`, `bakim_izleme.csv` `tur`,
  `twin_gecmis.csv` `not`), alarm kodları, rapor başlık etiketleri (`DURAKLATMA`, `BAKIM`, `KAYIP_KABUL`,
  `KAYIP_GERI_ALINDI`, `DENEY_GERI_YUKLENDI`; README sözlüğünde), dosya adları, telefon JSON anahtarları.
  `bakim_durumu.json` `text` değeri İngilizce oldu; Unity bu alanı okumuyor (yapısal alanlar aynı).
- **Kanıt:** string sabitleri maskelenmiş AST `pre-english-messages` etiketine göre birebir aynı (f-string yer
  tutucuları küme olarak: İngilizce söz dizimi iki yerde sırayı değiştirdi). Canlı döngü sahte Moonraker'la (K81) 28.10
  fan kapağı logunda: aynı GUC_AZALDI, aynı kategori C, rapor İngilizce.
- **`pause_mode`:** config `shadow`/`active`/`off` alır, Türkçe değerler geçerli kalır (eski kurulumlar, Pi'de satır
  yok = aktif). İç değer ve CSV `golge`/`aktif` kalır. `install.sh` ve sahte Moonraker artık `"shadow"` yazar;
  `config.example.toml`, `TESTING.md`, README güncellendi. Bilinmeyen değer → gölge (önceki gibi). Ayrı commit.
- Pi'ye deploy edilmedi (baskı yokken `deploy.ps1`). → 28.10 18:17 deploy edildi (kullanıcı), açılış "pause mode: active",
  k 0.924 / k_ref 0.903 devralındı.

## K87 — Testçiler için standart karşılaştırma baskısı: 3DBenchy, sabit ayarlar (2026-10-28, v0.4 maddesi, KOD YOK)
- **Neden Benchy, ısı kulesi (K73) değil:** kule bir ölçüm aracı (k_fil'i dilimleyici ayarlarına bağlamak), henüz gerçek
  baskıda sınanmadı ve testçiden ayrı bir iş ister; karşılaştırma baskısı herkesin zaten bastığı, kusuru gözle görülen
  bir nesne olmalı. İkisi aynı bilgiyi ölçmüyor (kule: bölüm başına k_fil; Benchy: modelin bir yazıcıdaki genel uyumu).
- **Ayarlar = bu yazıcının 28.10 Benchy'sinin Orca ayarları** (0.2 mm, %110 çizgi, 3 duvar, %15 gyroid, hızlar 50/75/60,
  maks. 9 mm³/s, fan ilk 3 kat kapalı sonra 25–50 % katman süresine göre, çıkıntı/köprü 70 %, PETG 245/85). Böylece
  Ender için ayrı referans baskısı gerekmez: `2810_1049_petg_benchy_celik` referans. PLA varyantı (210/60, fan 100 %)
  yazıldı ama bu yazıcıda PLA referansı yok: PLA'da karşılaştırma modelin uyumu üzerinden, mutlak watt değil.
- **Karşılaştırılan (testçinin logundan, mevcut sütunlarla, yeni araç yok):** baskı sırasında eksik güç medyanı ve
  %5–95 bandı (Ender: +0.05 W, −0.51…+0.59, %97 değerlendirildi), k_fil'in oturduğu yer (1.33 → 1.49), alarm sayısı (0),
  plan ↔ gerçek süre (73.7 / 73.6 dk). Karşıt örnek: 27.10 çelik ilk Benchy (k pirinçten kalma) bant +0.37…+5.11 W →
  bant, kalibrasyon/öğrenme yerine oturmamışsa açıkça görünür.
- **İki kez:** kalibrasyondan sonraki ilk baskı ve testin sonu (kayma). STL dağıtılmıyor (lisans: resmi siteden indirilir).
- Gerekirse sonra küçük bir özet aracı; şimdilik veri gelince elle.

## K88 — Testçi yolu provası: temiz klon, Python 3.11, sahte Moonraker (2026-10-28, v0.4 maddesi, model değişmedi)
- **Yöntem:** GitHub'dan temiz klon (git dışı dosya yok) + yerel `a9db4e6`; uv ile Python 3.11.16 venv (TESTING'in en
  düşük sürümü; Pi'de Debian 13 / 3.13), `requirements.txt` (numpy 2.4.6, pandas 3.1.0, websockets 17.3). Tüm `.py`
  3.11'de ayrıştı, ikiz import edildi. TESTING adım adım: `profile.toml`, `calibration_print.py` (58 dk G-code),
  kalibrasyon logu sahte Moonraker'dan canlı ikize oynatıldı (`kalibrasyon_245_celik`, ×60), `calibrate.py --staged
  --write calibration.json`, durum sıfırlandı, sonra 28.10 Benchy (K87) aynı klonda oynatıldı.
- **Sonuç (testçinin ilk Benchy'si gibi: kalibrasyondan k = 1):** eksik güç medyanı +0.02 W, bant −0.55…+0.48 W, %97
  değerlendirildi, k_fil 1.33 → 1.51, 0 alarm; referans (canlı, k 0.91): +0.05, −0.51…+0.59, 1.49, 0. Kalibrasyon yolu
  referansı tutturuyor. Kalibrasyon: güç rms 1.67 → 0.14 W, T1 rms 3.45 → 1.58 °C, 0 uyarı (TESTING'in "iyi" ölçütü).
- **Bulunanlar, düzeltildi:**
  1. TESTING 5. adım YANLIŞ dosyayı seçiyordu: log bir sonraki baskı başında (ya da kapanışta) arşivlenir, kalibrasyon
     bitince hâlâ `realtime_log_ws.csv`; `ls -t realtime_log_ws_onceki_*.csv | head -1` kalibrasyon ÖNCESİ boşta logu
     verirdi. Artık `calibrate.py realtime_log_ws.csv` (başka baskıdan önce), arşivlenmişse not. Aynı sebeple 8. adımın
     zip'i son baskıyı atlıyordu → `realtime_log_ws*.csv`.
  2. Kalibrasyon baskısı sırasında kalibresiz ikiz (Ender sayıları, burada çelik nozzle) `GUC_AZALDI` 23 s ve
     `KAYIP_AZALDI(_FAN)` verdi: TESTING 4. adıma "beklenen, anlamsız, gölgede duraklatmaz" notu (kod yok).
  3. `calibrate.py --write calibration.json` "not live … then copy to calibration.json" diyordu, testçi için yanlış:
     yazılan yol ikizin okuduğu dosyaysa "restart the twin to use it" (yalnız mesaj).
  4. `fake_moonraker.py`: ilk satırda taze sıcaklık olmayan logda anlık görüntü 25 °C veriyordu → ikiz modeli sıcak
     nozzle'ın 150 °C altında başlatıyordu (yalnız araç; canlı Moonraker cevabında sıcaklık hep var). İlk ölçülen değer.
- **Bakılmadı:** `pi/install.sh` Pi'de çalıştırılmadı (gerçek servisin üstüne yazar), satır satır okundu: sorun yok.
  32-bit Raspberry Pi OS'ta pandas 3 tekerleği olmayabilir (kaynaktan derleme); betik bu durumda ikizi numpy/pandas'sız
  çalıştırır, yalnız plan/kategori düşer. Kapanış özeti (SIGTERM) Windows'ta sınanmadı (Pi'de her gün çalışıyor).

## K89 — Outer baskısı: iki havaya baskı kaçtı; fan iptalde açık kalıyordu → `M107` (2026-11-08, YAZICI AYARI + ETİKET, MODEL DEĞİŞMEDİ)
- **Olay:** aynı G-code (Outer, PETG, çelik 0.4) dört kez; dördü de ilk katman yakın/tıkanma → filaman kesildi, havaya
  baskı. Etiketler `etiketler.csv`'de (`0611_1815`…`0811_0957`, beklenen B).
  1. 06.11 18:15, **yakalandı:** fansız ilk katman (k_fil 1.0 sabit), eksik güç kademeli +1 → +3.5 W, GUC_AZALDI 18:25,
     aktif duraklatma 18:34. Şans payı: baskı k'sı 0.965, duraklatmada öğrenilen 0.909 → +0.8 W taban eşiği geçirdi.
  2. 06.11 18:46, **kaçtı, alarm yok:** 19:01'de filaman kesildi, 30 dk havaya baskı. İlk katman %25 fanla basıldı,
     çünkü 1. denemenin iptali fanı açık bırakmıştı (`CANCEL_PRINT`'te de `START_GCODE`'da da `M107` yoktu, Klipper
     baskı başında fanı sıfırlamıyor). Fan açık → k_fil öğreniyor: 1.37 → **0.80 (alt sınır)**, eksik ısının ~yarısını
     (≈ 1.0 W) yuttu, eksik güç +1.1…1.8 W'ta kaldı.
  3. 08.11 09:57, **alarm verdi ama duraklatmadı:** fansız ilk katmanda 10:09'da +0.5 W basamak (+1.0 → +1.5 W), 10:18'de fan
     açılınca k_fil 1.33 → 1.14 kısmen yuttu, 10:27'de ikinci basamak +2…3 W. GUC_AZALDI 19 dk boyunca ARALIKLI (17 parça,
     en uzun 45 s, toplam 472 s; 60 s ortalama medyanı 2.26 W): eksik güç katman deseniyle (akış 1.2 ↔ 1.8 mm/s) eşiğin
     iki yanında salınıyor, `PAUSE_AFTER` 150 s kesintisiz koşulu hiç sağlanmadı.
- **Ortak kök neden (fizik):** bu akışta (~1.5 mm/s, 245 °C) filamanın taşıdığı ısının TAMAMI ≈ 1.9 W × k_fil
  (1.14–1.37) ≈ 2.2–2.6 W. Tam tıkanma bile en fazla bu kadar eksik güç üretir; eşik 2.5 W. Yani düşük akışta GUC tam
  tıkanmaya yapısal olarak sınırda (CLAUDE.md'deki "düşük ilk katman akışında filaman ısısı eşiğin sınırında" notunun
  baskı ortasındaki karşılığı). Eşik altında kalan kısmı k_fil öğrenmesi "yeni normal" sayıyor (16.10 hızlı k_fil
  yutması, K55 tanımlanabilirlik sınırının gerçek baskıdaki örneği).
- **Yapılan (model dışı):** Pi'deki `printer.cfg`'de `START_GCODE` başına ve `CANCEL_PRINT`'e `M107` (yedek
  `printer.cfg.bak_20261108_m107`), Klipper yeniden başlatıldı, iki makroda da yüklü olduğu doğrulandı; `yazici/printer.cfg`
  Pi'den güncellendi (nozzle 0.4 ve z_endstop −2.105 de eski kopyada kalmıştı). Her baskı yine fansız ilk katmanla
  başlar (k_fil 1.0 sabit; PETG tutunması için de doğru). 3. olayı (08.11) bu düzeltmez.
- **K63 kanıtı (kural dondurulmuş, sayılara dokunulmadı):** `scan_subthreshold.py --yellow` 06.11 3. denemede 19:02'de
  sarı (31 dk, tepe 1.83 W), 08.11'de 10:29'da sarı (yeniden oynatmada) verdi. İlk gerçek eşik altı arıza örnekleri.
- **Açık (kabul kapısı gerekir, yapılmadı):** (a) duraklatma kuralı kesintisiz süre yerine birikimli süre/oran
  (aralıklı GUC; geriye dönük yanlış duraklatma taraması gerekir), (b) eksik gücü beklenen filaman ısısına oranlamak
  ("filaman ısısı kayboldu" doğrudan fizik), (c) eşik altı sapma sürerken k_fil öğrenmesini dondurmak. K63
  değerlendirmesi bitmeden hiçbiri canlıya girmez.
- **Ek (08.11): birikimli duraklatma geriye dönük tarandı (`benchmark/pause_rule_scan.py`), kural DEĞİŞMEDİ.**
  Kural: son W s içinde GUC_AZALDI süresi ≥ X s (baskıda); W 300/600, X 120/150/180, mevcut kural "150 s kesintisiz".
  İki kaynak: tüm arşivin bugünkü kodla yeniden oynatılması (yerel + Pi, 142.8 baskı saati, 39 etiketli arıza) ve
  bugünkü model sürümüyle kaydedilmiş logların canlı alarm kayıtları (53.2 saat, 25 arıza).
  - X = 150: yeniden oynatmada yeni yakalanan yok (06.11 1. deneme iki kuralda da 18:34'te; etiket sonuna denk geliyor).
    Canlı kayıtta tek kazanç 08.11 (W 600: 10:36:30, W 300: 10:42:30; arıza 10:27'de, iptal 10:46). Bedeli bir olası yanlış
    duraklatma: `2710_1457_petg_benchy_celik_4` (K78 koşulu; yeniden oynatmada mevcut kural da orada yanlış duraklatıyor).
    W 300 ile 600 arasında 08.11'in zamanı dışında fark yok.
  - X = 120: 4–5 arıza daha yakalanıyor (2509 topak, 2710 ısı kulesi akış 6, 2210 TPU topak, 2610 benchy) ama iki yanlış
    duraklatma (`2710_1421_benchy_celik_1`, `_4`). X = 180: 2610 benchy kaçıyor.
  - **08.11 kazancı k farkına dayanıyor:** yeniden oynatmada (k_ref = k, K75 geri alması yok, k 0.89) 08.11'de HİÇ GUC
    yok. Canlıdaki aralıklı alarmın bir kısmı baskı başında k'nin 0.99'a geri alınmasından geliyordu (06.11 1. denemede
    de k 0.965). Yani kural şekli darboğaz değil; 39 arızanın 30'undan fazlası hiçbir kuralda duraklatmıyor, çünkü sinyal
    eşiğe hiç yaklaşmıyor ya da kısa kalıyor.
  - **Sonuç:** duraklatma kuralına dokunulmadı (bir kazanç, bir yanlış duraklatma riski; kazanç da şansa bağlı). Asıl
    kaldıraç sinyalin kendisi: (b) eksik gücü filaman ısısına oranlamak ya da (c) eşik altında k_fil'i dondurmak, ikisi de
    kabul kapısından geçmeli. Tarama aracı, kural yeniden ele alınırsa diye `benchmark/`'ta.
- **Ek 2 (08.11): filaman ısısına oran tarandı, Benchy yanlışları incelendi; MODEL DEĞİŞMEDİ.** Oran r = eksik güç (60 s)
  / beklenen filaman ısısı k_fil·K_FIL·akış·(T1−T_amb) (60 s, ≥ 0.8 W). Ayar + atanmamış loglar (89 baskı saati, 25 arıza,
  sınava bakılmadı): r ≥ 0.6 / 120 s 8/25 yakalıyor, GUC'un kaçırdığı 4'ü dahil (06.11 Outer 3 19:05'te, 08.11 Outer 4,
  22.10 TPU kulesi, 21.10 ilk katman); GUC'ta olmayan ~5 yanlış (~0.06/saat). Çapaya göre oran (k_fil 1.33 sabit) daha
  kötü (19 yanlış): k_fil 1.0–1.6 arasında meşru geziniyor. Oran k_fil yutmasına kendiliğinden dirençli (payda da küçülür).
  - Yanlışların kaynağı oran değil, eksik güçteki filaman DIŞI ~1 W'lık hatalar; düşük akışta küçük paydaya bölününce
    büyüyorlar: ilk katman başı (31.10 yafic, 17.10 TPU küp; K37), K78 çelik fan katsayısı (27.10 ısı kulesi), iki Benchy.
  - **Benchy: köprü hipotezi ÇÜRÜDÜ.** Aynı z bandı iki ayrı baskıda (29.09 z 28–33.6, 21.10 z 27.6–32.1). G-code
    (0.3 mm, 21.10'un birebir dosyası; Orca `;TYPE:`): bu aralıkta köprü %0, çıkıntı ≤ %6; köprüler z 0.6, 3, 5.7, 7.5,
    14.1 ve 36.9–39 (çatı). Bu bant modelin EN KÜÇÜK katmanları (kabin pencereleri, katman başına 13–16 mm filaman, en
    kısa katman süresi). Fan iki logda da sabit (%59/%60). 29.09'da eksik güç taban ~+0.3 → z 28–32'de +1.4…1.6 W, sonra
    geri iniyor (gerçek artış, payda 1.2–1.4 W → r 0.87–1.09); 21.10'da z 18'den 30'a katmanlar küçüldükçe +0.2 → +0.86 W,
    r'yi asıl büyüten paydanın 2.0'dan 1.1 W'a düşmesi. Yani küçük katmanlar hem payı büyütüyor hem paydayı küçültüyor.
  - Mekanizma açık (iki aday): (1) fan havası büyük katmanlardan bloğa geri çarpıyor (çarpan jet, durma noktası ısı
    transferi), küçük kabinde hava geçip gidiyor → blok daha az soğur; (2) kısa katman süresi → alttaki katman sıcak →
    baskıya iletim azalır. (2) 29.09 için nicel olarak zayıf: k_fil 1.04, temas terimi ~0.05 W, +1.1 W'ı açıklayamaz.
    Ayırmak için deney: aynı küçük geometri fanlı/fansız (aday 1 fansızda kaybolur).
  - **Sonuç:** oran bu haliyle GUC_AZALDI'ya (duraklatabilen) GİRMEZ: küçük üst katmanlı her baskıda (kule, ince parça)
    tıkanma kadar büyük sinyal üretebilir (29.09 Benchy +1.56 W > Outer tıkanmaları +1.1…1.5 W); mutlak taban da ayırmaz.
    Önce geometri etkisinin mekanizması. Analiz betikleri depoya alınmadı (scratchpad).
- **Ek 3 (08.11): deney18 hazırlandı (`yazici/deney18_katman_boyutu.py` → `.gcode`), BASILMADI.** Ek 2'deki "(2) kısa
  katman süresi nicel olarak zayıf" yargısı aceleydi: öğrenilmiş k_fil net bir değer, başka hataları da telafi edebilir;
  deney13'te katman süresi 12.5 → 26 s uzayınca baskıya DAHA FAZLA ısı gitmişti (−0.6 W), işaret (2)'ye uyuyor.
  Deney iki adayı ayırıyor, her ölçüm segmentinde aynı çizgi (0.45 × 0.2 mm), hız (25 mm/s) ve akış (planlayıcı
  1.8–2.0 mm³/s): blok 40×40 (L, 22.9 s/katman) → 3 katman zemin → 4 kolon 16×16 (C4, 22.2 s) → 2 kolon (C2, 11.1 s)
  → 1 kolon (C1, 5.2 s, Benchy kabini ~7 s). L ve C4 fan kapalı/%50 dönüşümlü 4'er dk (ABAB, kayma görülsün diye),
  C2 ve C1 fan %50, sonda C1 fansız 90 s. Fan %50 = Orca profilinin üst sınırı; %60'ta çelikteki K78 fan hatası
  büyüyor. Beklenen: (1) fan havası → fanlıda C4 > L, fansızda C4 = L, C1 ≈ C4; (2) katman süresi → C1 > C2 > C4,
  L ≈ C4. Analiz: log z ile segmentlere kesilir, k ve k_fil donuk yeniden oynatılır (fanlı segmentlerde k_fil öğrenir,
  fansızda 1.0: karşılaştırma ham enerji dengesiyle).
- **Ek 4 (08.11): deney18 basıldı → fan havası ÇÜRÜDÜ, kısa katman süresi DESTEKLENDİ; MODEL DEĞİŞMEDİ.** Log
  `loglar/deneyler/deney18_katman_boyutu.csv` (14:07–15:02, alarm yok, K79 k'yı geri aldı). k 0.894 ve k_fil 1.33 donuk
  yeniden oynatma (`_kalman` kapalı; canlı loglanan eksik güç ±0.1–0.4 W içinde aynı), her segmentin ilk 2 katmanı atıldı.
  Eksik güç (W) segment ortalaması / segment sonu:

  | Segment | Fan | Katman | Eksik güç | Not |
  |---|---|---|---|---|
  | L1 / L3 (blok) | kapalı | 22.7 s | +0.05 / +0.05 | |
  | C4_1 / C4_3 (4 kolon) | kapalı | 21.8 s | +0.09 / +0.13 | C4_3 sonu +0.2…0.28 |
  | L2 / L4 (blok) | %50 | 22.7 s | −0.19 / +0.55 | L4 +1.0'dan +0.27'ye sönüyor |
  | C4_2 / C4_4 (4 kolon) | %50 | 21.8 s | −0.09 / +0.75 | C4_4 +0.6 → +0.96 yükseliyor |
  | C2 | %50 | 10.9 s | +1.17 | başlangıçtan ~45 s sonra +0.8 → +1.2 basamak |
  | C1 | %50 | 5.1 s | +1.57 | ~1 dk'da +1.26 → +1.6 |
  | C1 fansız | kapalı | 5.1 s | +1.06 | fan kapanınca 0.85'e iner, sonra 1.15'e çıkar |

  - **(1) fan havası / geometri çürüdü:** aynı katman süresinde blok ile 4 kolon eşit: fansız +0.05 ↔ +0.11, fanlı
    +0.18 ↔ +0.33 (fark ≤ 0.15 W, fanlı tekrarlar arası yayılmanın çok altında).
  - **(2) kısa katman süresi destekleniyor:** fansız 5 s katman, fansız 22 s katmandan +0.9…1.0 W (fan gerekmiyor);
    fanlıda C1 > C2 > C4 sırası. Basamaklar segment geçişinden 45–60 s SONRA geliyor (katman süresi değişince
    kolon birkaç katmanda ısınıyor) → rastgele topak değil, baskının ısıl geçmişi. Benchy kabini (~7 s, +1.1…1.6 W)
    C2–C1 arasına düşüyor: K89 Ek 2'deki yanlış oran alarmlarının kaynağı bu.
  - İnce mekanizma ayrılamıyor: sıcak kolona iletim azalması mı, sıcak kolonun bloğu çevreleyen havayı ısıtması mı
    (fansız C1'de eksik güç ≈ filaman ısısının tamamı, 1.06 / 0.97 W: yalnız iletimle açıklamak zor). İkisi de katman
    süresinin fonksiyonu ve G-code planından önceden bilinir.
  - **Zayıf nokta:** fanlı tekrarlar 0.75–0.9 W farklı (L2/L4, C4_2/C4_4; fansızlar ±0.05 tutarlı). Aday: nozzle'da
    biriken plastik fanın ucu soğutmasını perdeliyor. Kaynak benim G-code'um: kolonlar arası travel'da GERİ ÇEKME
    YOK (`ariza_deneyleri` hareketleri ekstrüzyonsuz deneyler için yazıldı) → kullanıcı genel ipliklenme ve en uzun
    kolonda topak gördü. Topak C1 fanlı değerini şişirmiş olabilir; fansız C1 farkı (+0.9) ve gecikmeli basamaklar
    bundan bağımsız. Baskı sonunda nozzle'da yalnız hafif iplikler vardı (büyük topak yok, kullanıcı): ucu perdeleyen
    plastik küçük, fanlı tekrar farkının (0.9 W) tamamını açıklaması zor → fanlı tekrarlanabilirlik AÇIK.
  - **Sonuç:** eksik güçte katman süresine bağlı ~+1 W'lık fiziksel bir terim var (≲ 10 s katmanlarda). Oran kuralı
    (Ek 2) bunu bilmeden GİRMEZ. Seçenekler: kısa katman bölgelerinde oranı susturmak (plan katman süresini biliyor) ya
    da modele katman süresi terimi (kabul kapısı; tek deney + iki Benchy veri olarak az). Şimdilik SINIRLAMA olarak not.
  - İlk deneme (13:52, tabla tutmadı, iptal 14:00): GUC_AZALDI 13:59:54–14:00:12 (19 s), ilk ekstrüzyondan 20 s sonra,
    150 → 245 ısınmanın hemen ardından = ilk katman başı geçici rejimi (K37), tutunmama değil (filaman akıyordu).
    Etiket `-`; < 150 s, duraklatma yok.

## K90 — Case baskısı iki kez havaya bastı; "k_fil tabanı" adayı REDDEDİLDİ (2026-11-11, ANALİZ, MODEL DEĞİŞMEDİ)
- **Olay:** aynı G-code (`Case_0.2mm_PETG..._2h9m`, PETG, çelik 0.4) iki kez; kullanıcı: kök neden z offset hatası,
  tıkanma → havaya baskı. İkisinde de duraklatma yok. Loglar Pi'de `realtime_log_ws_onceki_20261111_1859.csv`
  (1. baskı, 17:50, iptal 18:56) ve 19:00'da başlayan baskının logu (2. baskı, 20:47'de hâlâ havaya basıyordu).
  1. **1. baskı, yavaş:** z ≈ 0.44–0.64'te (18:14, fansız) eksik güç +1.8…2.2 W; akış 0.9 → 1.6 mm/s artarken pwm
     0.46 → 0.40 DÜŞTÜ (filaman akmıyor). Fansız bölümde tek serbest öğrenici k: 0.893 → **0.85 (K_LOSS_MIN)**, fan
     açılınca k_fil 1.33 → 0.83. GUC hiç yok (yalnız iptalden sonra 9 s).
  2. **2. baskı, ani:** 19:48'de (z 1.45, fan %70'e çıkınca) +2.6…2.9 W basamak, GUC_AZALDI 137 s + 42 s + 83 s (arada
     17 s ve 13 s boşluk; 4 dk'da 262 s) → 150 s kesintisiz koşulu 13 s farkla sağlanmadı. Alarm bitince k_fil 25 dk'da
     1.34 → **0.80 (K_FIL_MIN)**, k 0.85'te; kalan eksik güç 1.0…1.4 W. Akış 1.15 → 2.0 mm/s iken pwm 0.477 → 0.473.
  K63 sarı ikisini de başlangıcında yakaladı (19:48, 996 s, tepe 2.65 W; 18:16, 764 s, 2.24 W).
- **Aday 1, K_FIL_MIN 0.8 → 1.0 (model değişikliği, fiziksel taban):** 5 gerçek havaya baskıda (Outer 1/3/4, Case 1/2)
  canlı başlangıçla yeniden oynatma, GUC olayları ve duraklatmalar birebir AYNI. Taban eksik güce ≈ 0.3–0.4 W ekliyor,
  2.5 W'a yetmiyor (K55'teki 9/20 ↔ 8/20 sonucunun gerçek baskıdaki karşılığı). Reddedildi.
- **Aday 2, gösterge "fanlı baskıda k_fil < 1.0" (model dışı):** 120 baskı logu (74 fanlı baskı saati, 06–11.11 Pi
  logları dahil) bugünkü kodla yeniden oynatıldı. k_fil, eksik gücün Kalman ile birikmiş hâli; sarı kuralın baktığı
  sinyalin gecikmiş kopyası (sadelik kuralı: aynı bilgiyi ikinci yoldan hesaplama). Yakalama anı (sarı / k_fil):
  Case 2 19:48 / 20:00, Case 1 18:16 / 18:51, Outer 3 19:02 / 19:14, Outer 4 10:29 / hiç. Yanlış: sağlam TPU gyroid küp
  (1510, etiketli sağlam) 44 dk k_fil < 1.0.
  **Deneme serisi (kullanıcı etiketi 11.11):** deneme3/4'ün son iki baskısı SAĞLAM (10.11 19:53 deneme3, 11.11 11:31
  deneme4; deneme5 12:45 de sağlam), öncekiler BOZUK ("belirli bir z'den sonra kopma", bugünküne benzer: 10.11 12:32,
  13:22, 14:21 iptal, 16:36). z'ye göre eksik güç: 12:32 z ≥ 20'de +1.5 → +2.4 W, 16:36 z 16–24'te +1.0…+1.6 W,
  14:21 z 4–10'da +2.3…+2.6 W, 13:22 z ≥ 4'ten sonuna +1.2…+1.4 W; ama SAĞLAM 19:53 da baştan sona +1.1…+1.7 W ve
  k_fil 0.80'e iniyor (13:22 bozuktan ısıl olarak ayırt edilemiyor). Katman süresi tepeye doğru 20 → 8 s (K89 Ek 4 kısa
  katman terimi bu serinin üst kısmında da var).
  | kural | bozuk deneme (4) | sağlam deneme (3) |
  |---|---|---|
  | k_fil < 1.0 | 1 (13:22) | 2 yanlış (19:53, 11:31) |
  | K63 sarı | 3 (12:32, 14:21, 16:36) | 2 baskıda 3 yanlış olay (19:53 ×2, 11:31 ilk katman) |
  → k_fil göstergesi sarıdan hem geç hem daha kötü ayırıyor. REDDEDİLDİ.
- **K63 ara durum (kural dondurulmuş, sayılara dokunulmadı; resmi karar ≥ 20 PETG saatinde):** 06–11.11, 13.2 PETG
  baskı saatinde 13 sarı olay, 10 gerçek (Case ×3 olay, Outer 1/3/4, deneme bozuk ×4 olay), 3 yanlış → 0.23 yanlış /
  baskı saati, ön kayıtlı ölçüt ≤ 0.1'in üstünde. Kaçırılan bozuk: 13:22 deneme3.
- **Açık:** (a) birikimli duraklatma (K89 Ek) için Case 2 ikinci gerçek örnek (4 dk'da 262 s GUC); yeniden tarama
  gerekir. (b) Bu logların `loglar/baskilar/`'a kopyalanıp etiketlenmesi (başlangıç saniyeleri z profilinden).
  Araçlar: scratchpad `kfil_replay.py`, `kfil_ozet.py`, `deneme_z.py`, `kmin_faults.py` (geçici).
- **Ek (11.11): birikimli duraklatma YENİDEN tarandı (`benchmark/pause_rule_scan.py`, kural DEĞİŞMEDİ, karar
  kullanıcıda).** Arşiv: yerel + Pi'nin 164 logu, bugünkü kodla yeniden oynatma 154.1 baskı saati / 45 etiketli arıza;
  canlı alarm kaydı (model v4 logları) 64.6 saat / 31 arıza. Yeni etiketler GEÇİCİ dosyada (scratchpad
  `etiketler_gecici.csv`; Case 1/2, deneme3 bozuk ×4 başlangıç z'den tahmin, deneme sağlam ×3), `etiketler.csv`'ye
  yazılmadı.
  | kural | yeniden oynatma: arıza / yanlış | canlı kayıt: arıza / yanlış |
  |---|---|---|
  | kesintisiz 150 s (bugünkü) | 5/45 / 1 (+2 belirsiz) | 2/31 / 0 |
  | son 300 s'de ≥ 120 s | 11/45 / 2 | 9/31 / 2 |
  | son 300 s'de ≥ 150 s | 8/45 / 1 (+1 belirsiz) | 6/31 / 1 |
  | son 600 s'de ≥ 150 s | 8/45 / 1 (+1 belirsiz) | 6/31 / 1 |
  | son 300/600 s'de ≥ 180 s | 6/45 / 1 | 6/31 / 1 |
  - X = 150 kazancı (canlı): Case 2 (11.11, arızadan 168 s sonra = 19:51), Outer 4 (08.11; W 600 ile 1650 s, W 300 ile
    2012 s), Outer 1 (06.11, 440 s; mevcut kural etiket sonunda 18:34'te), deneme3 14:21 (610 s). Kaybedilen yok.
  - Tek yanlış: `2710_1457_petg_benchy_celik_4` (K78 dönemi, çelik nozzle'da pirinç fan katsayısı). Yeniden oynatmada
    BUGÜNKÜ kural da orada yanlış duraklatıyor → birikimli kural yeni yanlış eklemiyor (yeniden oynatmada yanlış kümesi
    aynı; canlıda mevcut kural 1457'yi duraklatmamıştı). X = 120 ikinci bir yanlış ekliyor (`2710_1421_benchy_celik_1`);
    X = 180 `2610_1234 benchy`'yi kaybediyor.
  - 08.11'deki taramaya göre fark: kazanç artık tek ve şansa bağlı bir örnek değil, dört gerçek örnek (ikisi bugünkü
    yeniden oynatmada da). Outer 4 hâlâ yalnız canlıda (K75 k farkı).
  - Aday: `GUC_AZALDI` son 600 s içinde toplam ≥ 150 s (baskıda) → duraklat; olay başına bir kez. Model dışı (tahmine
    ve alarma dokunmaz), `Twin.on_message` içindeki `pause_flagged` bloğunun yerine. Sınırlama: Case 1, Outer 3,
    deneme3 12:32/13:22/16:36 hiçbir kuralda duraklamıyor (sinyal eşiğe ulaşmıyor; darboğaz sinyal genliği, K89).
- **Ek (11.11, UYGULANDI, kullanıcı onayı): duraklatma kuralı birikimli.** `GUC_AZALDI` son `PAUSE_WINDOW` = 600 s
  içinde, baskıdayken toplam `PAUSE_AFTER` = 150 s açık → duraklat; bölüm başına bir kez, sonraki duraklatma için önce
  600 s alarmsız geçmeli. Onaylanmış olay başlangıcından sayılır (onay süresi dahil, eski kuraldaki gibi); mesajlar
  arası boşluk en çok 2 s sayılır (veri yok = alarm süresi yok). `Twin.pause_update` (eski `pause_flagged` bloğunun
  yerine); konsol mesajı, README, UNITY_ARAYUZ güncellendi. MODEL DIŞI: tahmin, alarm, k/k_fil aynı.
  - Doğrulama: GUC_AZALDI içeren 78 oturum yeni kodla yeniden oynatıldı; ikizin `duraklat` anları taramadaki
    `cum600/150` ile 78/78 aynı (±2 s). Eski kurala göre değişen 4 oturum: Case 2 (`realtime_log_ws.csv` 52.7 dk = 19:51), deneme3 14:21 (`onceki_20261110_1630` 25.7 dk),
    Outer 1 (13.3 dk, eskisi 18.6), 1457 benchy_4 (9.5 dk, eskisi 12.8; ikisi de yanlış).
  - `benchmark/report_v02.py` artık duraklatmayı ikizin kendi `duraklat` çıktısından alıyor (kuralın ikinci kopyası
    yok; değişirse rapor kendiliğinden izler).
  - İzlenecek: aktif modda ilk birikimli duraklatmalar; yanlış olursa log + olay buraya, gerekirse `pause_mode = "shadow"`.
  - Deploy 12.11 12:05 (kullanıcı, sudo): Pi `code_version` `3aa360ad` = yerel. Açılış durumu k = 0.850 (= `K_LOSS_MIN`),
    k_ref 0.903, bakım önerisi açık ("low", fansız baskı k'sı 09–11.11: 0.877 / 0.873 / 0.842).
  - Not (12.11, analiz): fansız baskı k'sı pirinçte ~1.00, çelikte (28.10–) 0.92 → 11.11'de 0.84; ama boşta 150 °C
    tutma kaybı (`twin_gecmis.kayip150_pct`) çelik döneminde düz −9…−20 % (medyan ≈ −13 %), belirgin kayma yok. Baskı içi
    düşüş büyük ölçüde arızalı baskıların (az ekstrüzyon → k'ye yutulan eksik güç) izi; bakım önerisinin referansı
    (1.00) hâlâ pirinç → çelik değişiminden sonra elle güncellenmedi (açık, kullanıcı kararı). Risk: gerçek k 0.85'in
    altına inerse öğrenici tabanda doyar → model fazla kayıp bekler → eksik güç + yönde → yanlış GUC_AZALDI / birikimli
    duraklatma. Sonraki baskılarda izlenecek.
- **Ek (24.11): daha kısa X tarandı (Outer 6 sonrası, kullanıcı isteği), kural DEĞİŞMEDİ.** Outer 6'da eksik güç
  11:47:43'te 20 s'de 0.4 → 2.7 W çıktı ve 2.1–3 W'ta SÜREKLİ kaldı; alarm 2.5 W eşiği etrafında açılıp kapandı (24–43 s
  parçalar) → 150 s birikmesi 257 s (~4 katman, katman ~60 s) sürdü. `pause_rule_scan.py rules PKL 45,60,75,90,120,150 600`
  (yeni isteğe bağlı X/W argümanları), Pi'nin 228 logu + yerel, geçici etiket (Outer 6: 4519–4777 s).
  | X (600 s) | canlı kayıt 89 sa: arıza / medyan gecikme / etiketli sağlamda yanlış | Outer 6 gecikme (canlı/oynatma) |
  |---|---|---|
  | 150 (bugünkü) | 4/27 / 309 s / 1 | 257 s (gerçek duraklatma) |
  | 120 | 8/27 / 212 s / 2 | 227 / 207 s |
  | 90 | 9/27 / 167 s / 2 | 197 / 156 s |
  | 60 | 12/27 / 104 s / 3 | 141 / 99 s |
  | 45 | 13/27 / 94 s / 4 | 95 / 84 s |
  Eklenen etiketli yanlışlar hep 27.10 çelik+pirinç fan katsayısı dönemi (1421, 1432, 0008 19:26; K78). Etiketsiz
  tetikler X ≤ 120'de 11–14: 15.11 245 °C baskıları (kullanıcı: hepsi bozuk) + sınıflandırılamayan 10.11 19:28,
  12.11 19:42, 14.11 19:45/20:17/21:52 ve Outer 6'nın ilk katmanı (10:39–10:46, dört GUC 22–43 s; X ≤ 90 orada
  duraklatırdı). En iyi durumda bile (X 45) Outer 6'da ~1.5 katman kayıp: eşik kayıp katmanı 4 → ~2'ye indirir,
  sıfırlamaz (darboğaz yine K89 sinyal genliği).
  **Kullanıcı etiketi: Outer 6 ilk katmanı SAĞLAM** (biraz yakın geldi, 10:39'da babystep +0.035 mm). Fansız ilk 4
  katmanda (Z 0.28–0.88) eksik güç 2.0–2.5 W, fan açılınca (10:54) 0.3 W → bilinen ilk katman tümseği + k tabanı
  (K37, K91 12.11 riski), eşiğin hemen altında gezindiği için GUC 22–43 s parçalarla açılıp kapanıyor. → X ≤ 90 sağlam
  bir baskıyı ilk katmanda duraklatırdı; X 120 Outer 6'da yalnız 30 s kazandırıyor (257 → 227 s) ve 1421'i ekliyor.
  **Sonuç: 150 s kalır** (K90 kararı yeniden doğrulandı).

## K91 — 15.11 baskı günü: iki taşınma hatası düzeltildi (duraklatma bölümü ve boştaki k kayması baskı başında) (2026-11-15, HATA DÜZELTMESİ, kullanıcı onayı)
- **Gün (Pi logları `realtime_log_ws_onceki_20261115_1037…1929`, riff'ler hariç):** `r_pi_4_b_case` (PETG, çelik 0.4)
  245 °C'de 13 kez başlatıldı, hepsi iptal (kullanıcı: hatalı); 255 °C'ye çıkınca 18:21 baskısı ve 19:29 `deneme5`
  sağlam. İkiz 09:53, 11:47, 15:26 baskılarını ilk katmanda duraklattı (GUC_AZALDI, sınıflandırıcı B|C; 13:53'te
  13:06 baskısında B = filaman akmıyor, duraklatma yok). Uzun kaçırılanlar: 10:39 (Z 6.0), 12:12 (Z 6.1), 15:50
  (Z 9.1), 17:10 (Z 1.6): eksik güç ilk katmandan sonra +1…+2 W, k = 0.85 (`K_LOSS_MIN`) ve k_fil 1.33 → 1.02…0.80.
  Sağlam 255 °C baskısının (18:21) son katmanlarında da k_fil 0.80, eksik güç +0.9…+1.3 W → bozuk 245 °C'den ~0.7 W
  ayrılıyor, eşiğin altında (K89 sinyal genliği). 12.11 notundaki risk gerçekleşti: k tabanda, 245 °C tutma kaybı
  bugün −17.5…−21.9 %, 150 °C −14.9…−23.7 % (çelik medyanı −13 %) → her baskıda ~+1 W eksik güç tabanı.
  K63 sarı (dondurulmuş kural, `scan_subthreshold.py --yellow`): 6.1 PETG saatinde 16 olay; 245 °C'deki iptallerin
  hepsinde (1133, 1147, 1208, 1306, 1550, 1656, 1710, 1756) ve 17:56 (255 °C, iptal) baskısında; sağlam 18:21'de yok.
  Etiketler kullanıcıdan bekleniyor (kusur türü; 17:56 gerçekten hatalı mıydı — sınıflandırıcı "anlamlı sapma yok").
- **Hata 1 — duraklatma bölümü baskıdan baskıya taşınıyordu (K90 kuralı):** 17:56 baskısı 18:17:23'te duraklatıldı,
  iptal edildi; GUC_AZALDI iptalden sonra da (nozzle 255 °C'de elle temizlenirken) aralıklı açık kaldı → 600 s'lik
  pencere hiç boşalmadı → `pause_flagged` 18:21 baskısına geçti: o baskıda GUC_AZALDI 651 + 410 s açık, duraklatma
  YOK. Baskı bozuk olsaydı ikiz onu duraklatmayacaktı. **Düzeltme:** yeni baskı başında (`print_state` → printing,
  pause'dan dönüş hariç; `anchor_kfil` ile aynı yer) duraklatma bölümü sıfırlanır (`pause_samples`, `pause_on_s/n`,
  `pause_flagged`). MODEL DIŞI.
- **Hata 2 — boştaki k kayması bant içine dönünce baskıya taşınıyordu (K75 kuralı):** 18:19–18:21 iptalden sonra
  255 °C'de elle müdahale: k 0.85 → 1.04 (GUC_ARTTI, KAYIP_ARTTI 18:20:30), sonra 0.935'e indi; `k_alarm` histerezis
  (|k − k_ref| < 0.06, k_ref 0.903) ile baskı başlamadan **7 s önce** kapandı → K75 koşulu (`k_alarm and k_alarm_idle`)
  sağlanmadı, k 0.935 baskıya taşındı → model ~1.7 W fazla kayıp bekledi → sağlam baskıda ilk 25 dk yanlış GUC_AZALDI.
  Zamana duyarlı: aynı olay 1821 logundan tek başına oynatılınca (k 0.968, alarm açık) eski kural da geri alıyor.
  **Düzeltme:** `k_alarm_idle` artık "son baskı başından beri baskı dışında başlamış bir kayıp alarmı oldu (açık ya da
  kapanmış)"; baskı başında bu doğruysa k → k_ref (K75'teki gibi), her baskı başında ve k kabulünde sıfırlanır.
  Geri dönüş noktası K75'teki gibi k_ref; yeni eşik yok. Sınır: alarm boşta kapandıktan sonra saatlerce boşta
  öğrenilen k da baskı başında k_ref'e döner (fark < 0.06, bant içi).
- **İkisinin etkileşimi (olay oynatması, servis çalışması 15:26 → 19:29 birleşik, k_ref 0.903):**
  | kod | 18:21 baskı başı k | 18:21 baskısında GUC_AZALDI | duraklatma |
  |---|---|---|---|
  | eski (canlıyla aynı; 17:10 zincirinde 0.956, 1264 s) | 0.935 | 657 + 416 + 41 s | yok (bayrak taşındı) |
  | yalnız Hata 1 düzeltmesi | 0.956* | 1264 s | **18:26:51 yanlış** (sağlam baskı) |
  | ikisi birlikte | 0.903 (geri alındı) | 15 s | yok |
  *17:10 logundan başlayan zincir. Bugün iki hata birbirini götürdü; tek başına Hata 1 düzeltmesi zararlı olurdu.
  Sabah zinciri (09:53 → 13:01) eski/yeni birebir aynı; 15:26 → 18:21 arası birebir aynı.
- **Kapı (davranış yalnız baskı başında, boşta k alarmı ya da açık duraklatma bölümü varken değişir):** (1) iki
  hata düzeltmesi. (2–4) `baseline_snapshot --check v0.3` çıktısı öncesi/sonrası birebir aynı (Eylül 9, ayar 59, sınav
  65 log; v0.3'ten sonra eklenen 63 yeni satır ikisinde de aynı). (5) `report_v02 --list` (212 log, 224.3 saat, 98.1
  baskı saati) birebir aynı: yakalama 30/39, duraklatma 7/39, yanlış olaylar aynı; `slow_fault_test --set calibration`
  birebir aynı (fan_on 3 W 9/23, 4 W 15/15; mid 3 W 18/20, 4 W 7/7). Log başına oynatma baskı başını göremez (log 19.10'dan
  beri baskı başında bölünüyor, K75 notu) → etki yalnız birleşik olay oynatmasında (yukarıdaki tablo). (6) tek konu
  (baskı başında taşınan durum), kullanıcı onayı 15.11. Eski kod: scratchpad `onceki/realtime_websocket.py`; olay
  aracı scratchpad `olay.py` (geçici).
- **Açık:** (a) `K_LOSS_MIN` 0.85 ile k_ref 0.903 iken KAYIP_AZALDI yapısal olarak İMKÂNSIZ (k_ref − 0.08 = 0.823 <
  0.85): yavaş düşüşü yalnız sabit referanslı bakım göstergesi görüyor (9.11'den beri her gün uyarıyor). Tabanın
  indirilmesi model değişikliği (kapı). (b) Bakımdan sonra (heat-break / blok çevresi / nozzle) k'nin dönüp dönmediği.
  (c) Bugünkü logların yerel arşive kopyalanıp etiketlenmesi; 13:06 (`_1414`) ve `deneme5` logu Pi kapalıyken
  incelenemedi. (d) Deploy YAPILMADI: Pi'nin USB denetleyicisi (VL805) 15.11
  ~20:09 ani güç kesintisinden sonra arızalandı (Klipper yazıcıya ulaşamıyor); Pi değişince (aynı SD kart) `deploy.ps1`.
- Destek bitişindeki çizgiler (kullanıcı sorusu, ikizle ilgisiz): 18:21 baskısında Z 3.24 katmanı 128 s (komşular
  36–50 s), bunun 96 s'i 13 mm/s ve fan %70 ile x ≈ 70 duvarında dar şeritte (destek üstü köprü); Z 7.44'te 20 s.
  Nozzle sıcaklığı bu katmanlarda da 254.4–255.7 °C, eksik güç değişmiyor → hotend değil, parçanın soğuması
  (dilimleyici köprü fanı/hızı). Öneri: köprü fanı %70 → ~%40, tek değişiklik.
- **Ek (16.11, ANALİZ, model değişmedi): k neden ~0.90 → ~0.80?** Pi bozuk; yerel loglar (27.10–08.11 çelik baskıları,
  kalibrasyon_245_celik, deney17/18) + 15.11 logları. Araçlar scratchpad `kdir.py`, `rates.py`, `coolshape.py` (geçici).
  - **Tutmada da düştü, yalnız baskıda değil:** ekstrüzyonsuz, fansız 245 °C tutmada doğrudan güç dengesinden k
    (`(pwm·40 W·(1−0.042·bed_pwm) − ısı kırığı yolu) / natural_loss(T)`): 27.10 kalibrasyon 0.911, 28.10 deney17 0.919,
    08.11 deney18 0.892 → 15.11 0.798 / 0.806. Fansız baskı k'sı 15.11'de aynı (0.79–0.81) → 12.11 notundaki "baskı
    içi düşüş az ekstrüzyonun izi" bugün geçerli DEĞİL; ısı bloktan gerçekten ~1.8 W az gidiyor (ya da öyle görünüyor).
    150 °C tutmalar (gürültülü, ±0.05): önce ort. 0.89 (16 baskı) → 15.11 0.78 (3) → göreli düşüş 150 ve 245'te benzer.
  - **Isıtıcı gücü artışı ELENDİ:** 170 → 220 °C tam güç ısınma (tabla açık) medyan 13.04 s (31) → 12.53 s (11), %4
    hızlı; 230 → 180 °C serbest soğuma (ısıtıcı, fan kapalı) 24.3 s (25) → 26.8 s (10), %10 YAVAŞ. Güç artışı soğumayı
    değiştirmez, ısınmayı ~%16 hızlandırırdı; kayıp azalması ikisini de doğru büyüklükte açıklıyor.
  - **Kalan iki aday, eldeki veriyle ayrılamadı:** (a) bloktan havaya kayıp gerçekten azaldı (çorap / blok üstünde
    plastik / blok çevresindeki hava akışı ya da sıcaklığı); soğuma eğimi oranı her bantta aynı olmalı (~0.90).
    (b) termistör ~15 °C YÜKSEK okuyor (gerçek blok 245 yerine ~230 °C); oran soğukta küçülmeli (225: 0.90, 145: 0.85,
    75: 0.69). Ölçülen oran (sonra/önce): 225 0.90, 185 0.96, 145 0.90, 105 0.83, 75 0.81 (düşük bantlarda 2–5 örnek)
    → ikisinin arası. (b) 245 °C'de az ekstrüzyon / 255 °C'de düzelmeyi de tek başına açıklıyor; (a) açıklamıyor.
    Ortam (oda) ısınması büyüklükçe elendi (1.8 W için ~35 K gerekir); ısı kırığı yolu modelde yalnız ~1 W.
  - **Zaman çizgisi (bakım göstergesi, fansız baskı k'sı günlük medyan):** 06.11 0.923, 08.11 0.897, 09.11 0.877,
    10.11 0.873, 11.11 0.843, 12.11 0.816, 13.11 0.802, 14.11 0.805, 15.11 ~0.80 → 08–13.11 arası düştü, 13.11'den
    beri düz. Kullanıcı bu dönemde birkaç şey değiştirdi (liste bekleniyor). Ayırıcı test: bağımsız termometre
    (K tipi termokupl) ile 245 °C hedefte blok/nozzle sıcaklığı.

## K92 — Hareket ikizi (v0.6+) v0.4'ten önce başlıyor; ADXL345 takıldı (2026-11-22, YOL HARİTASI KARARI, kullanıcı kararı, MODEL DEĞİŞMEDİ)
- **Neden:** v0.4 ("başka bir yazıcıda çalışır") ikinci bir Klipper yazıcısı bekliyor; ne kullanıcı ne testçi bulabildi.
  ROADMAP'teki "v0.4'ten sonra" sırası bir tercihti (önce tek genelleşmiş ikiz); dışarıya bağlı bir sürüm yüzünden
  proje durmasın diye kullanıcı hareket ikizini öne aldı. v0.4 kapanmadı, testçi/yazıcı bulununca devam eder; termal
  çekirdek ve kabul kapısı değişmez. Hareket ikizi termal ikize dokunmaz (ayrı sinyal, ayrı alarm).
- **Donanım (22.11):** GY-291 (ADXL345) Pi'nin kendi SPI'ında (`[mcu rpi]`, `[adxl345] cs_pin: rpi:None`), kafaya basılmış
  braketle vidalı. Pinler: VCC 1, GND 25, SDA 19, SDO 21, SCL 23, CS 24 (Pi dikey, USB altta → pin 1 ÜSTTE). Kablo iki
  ekli bölgede renk değiştiriyor, renge değil pine bak. Aynı gün VCC yanlışlıkla pin 39'a (GND) takıldı, kart ısındı,
  `got 0 vs e5`; doğru bağlanınca sağlam (≈ 9.65 m/s²).
- **İlk ölçümler (`loglar/rezonans/`, input shaper):** X 33 Hz + 21 Hz (oran 0.24), Y 27 Hz; tekrar aynı. Sağ gantry
  eksantriği ayarlandıktan sonra X 32 + 41 Hz, **21 Hz yok**, X tepe gücü 5970 → 4360 (−27 %); Y 28 Hz. → Bir mekanik
  boşluğun spektrumda izi ve onarımla kaybolması: ROADMAP'teki "rezonans frekansı = k'nin karşılığı, gevşeme = yavaş
  kayma" fikrinin elle yapılmış ilk örneği. Uygulanan ayar (kullanıcı onayı, elle): X 3hump_ei 80.6 Hz, Y mzv 30.0 Hz,
  `max_accel` 3000 → 2700 (yedek `printer-20261122_202422.cfg`). Gantry tek Z'li yapıdan dolayı baskılar arası hâlâ
  eğilebiliyor (çift Z / senkron kayış önerildi, yapılmadı); ilk katman k gürültüsünün (14.10 notu) adayı.
- **İlk adım, kod yok:** baskı sırasında birkaç dakikalık ham kayıt (`ACCELEROMETER_MEASURE`) → hareket komutları ivmede
  görünüyor mu, fan titreşimi ne kadar, saatte kaç MB, Pi yükü. Sonra tek iddia seçilir (aday: ani darbe / çarpma
  tespiti, kasıtlı olayla sınanır). Konum ölçülmez (çift integral t² ile kayar); geometri G-code'dan kalır.
- **İlk kayıt sonucu (22.11 21:22, `boxaaaaa` baskısı %39, 120 s, `loglar/hareket/`):** 386 210 örnek, 3205 Hz,
  boşluk yok. **Hacim:** 18.8 MB / 2 dk ≈ 560 MB/saat → ham kayıt sürekli tutulamaz; termal ikiz gibi canlı işlenip
  4 Hz özet saklanmalı. **Pi yükü:** ölçüm sırasında klippy %13, klipper_mcu %16.5 (tek çekirdek; Pi 4'te 4 var),
  loadavg 0.19; ölçümsüz taban ölçülmedi. **Sinyal:** < 20 Hz bantta sensörün x ekseni komut edilen ivmeleri
  gösteriyor (99. yüzdelik 2344, maks 3347 mm/s² ≈ `max_accel` 2700 + sönüm), y 536, z 213 → kafadaki sensör yalnız
  X'i görüyor; Y tablada (bed slinger), Y için ayrı/tablaya takılı sensör gerekir (Y shaper ölçümü de bu yüzden zayıf).
  **Gürültü:** ham rms ~4000 mm/s² (≈ 0.4 g), çoğu > 200 Hz (268/272/297 Hz; y,z'de 155–191 Hz; fan / step motor
  adayları) → darbe tespiti bant ayırmalı. 4 Hz ikiz logu (pos_x) ivmeyle karşılaştırmak için kaba (korelasyon
  ≤ 0.2): beklenen ivme planlayıcıdan (`gcode_plan` Klipper lookahead kopyası) gelmeli. **Dikkat:** kaydı durduran
  `ACCELEROMETER_MEASURE` G-code akışını ~1.25 s bekletti (dosya yazımı) → baskıda start/stop ile kayıt yapılmaz;
  sürekli ölçüm Klipper API'den (`adxl345/dump_adxl345` aboneliği) akış olarak alınmalı.
- **Plan ↔ ölçüm karşılaştırması (22.11, aynı 120 s; araçlar scratchpad `hareket/*.py`, geçici):**
  - **Sensör X'i doğru ölçüyor:** sensör ivmesinin integrali (0.3 Hz yüksek geçiren) ile ikiz logundaki X hızı
    (`pos_x` farkı, 4 Hz) korelasyonu **−0.92**, genlik oranı 1.07; Y ile ≤ 0.4. Sensörün x ekseni = **−makine X**
    (brakette ters). Zaman tabanı da doğru (ADXL print_time ↔ log eventtime, kayma 0 ms'de en iyi).
  - **`gcode_plan` ince ölçekte "beklenen ivme" olamıyor:** plan konumları gerçek yola 5 s'lik parçalarda 0.02–8 mm
    oturuyor ama bu katmanlarda gerçek hareket plandan **%5.7 yavaş** (plan saati 0.946 s / gerçek s); zaman bükülüp
    1 s'lik pencerelerde kaydırılsa bile < 20 Hz ivme korelasyonu medyan 0.42 (açıklanan varyans %17), pencere başına
    en iyi kayma ±110 ms dağınık. Plan baskı süresi için kalibre (dakika ölçeği), ivme darbesi (0.1 s) için değil.
    %5.7'nin kaynağı açık (tel ucunda silme/geri çekme sınırı `max_extrude_only_*` ile hesaplandı, bu baskıda sınır
    devreye girmiyor → neden o değil); termal plan için ayrı not, hareket ikizi için gereksiz (aşağı).
  - **Sonuç → model girdisi:** beklenen ivme G-code planından değil, Klipper'ın gerçekten yürüttüğü yörüngeden
    (`motion_report/dump_trapq` API akışı: her hareketin başlangıç zamanı, hızı, ivmesi; ADXL ile aynı print_time
    tabanında) alınmalı. Plan hesabı ve zaman hizalaması gereksizleşir; residual = ölçülen − (trapq ivmesi ⊗ input
    shaper ⊗ makine dinamiği). Sonraki adım: aynı anda ADXL + trapq kaydı (ikisi de API'den, baskıyı bekletmeden).
- **API akışı denemesi (22.11 21:36, aynı baskı Z 4.24, 60 s; `loglar/hareket/api_*_20261122_2136.csv`, araçlar
  `loglar/hareket/araclar/`):** Klipper API soketinden (`~/printer_data/comms/klippy.sock`) iki abonelik:
  `adxl345/dump_adxl345` + `motion_report/dump_trapq` (Klipper'ın `motan` aracıyla aynı yol). G-code yok → baskı
  beklemedi; 192 650 örnek (3215 Hz), 6757 trapq parçası, hata/taşma yok. Yük: kaydedici %4 çekirdek, klippy %13.5
  (önceki ACCELEROMETER_MEASURE ile aynı). Ham hacim CSV 7.1 + 0.6 MB/dk.
  **Sonuç — komut edilen ivme ölçüleni açıklıyor:** hiç hizalama yapmadan (aynı print_time tabanı, en iyi kayma
  +0.6 ms) < 20 Hz'de korelasyon **0.946**, kazanç 1.05, **açıklanan varyans %89.5**, residual rms 293 mm/s²
  (ölçülen 903). < 60 Hz'de input shaper'ı (X 3hump_ei 80.6 Hz) komuta uygulamak açıklananı %68 → %75'e çıkarıyor
  (shaper'ın etkisi ölçümde görünüyor). Residual 0.25 s pencerelerde medyan 245, %95 484, maks 847 mm/s²; residual
  spektrumunun < 20 Hz tepesi **3.8 Hz** (aday: tablanın Y hareketinin gövdeyi sallaması ya da gantry; açık).
  → Hareket ikizinin "modeli" ilk hâliyle hazır: beklenen ivme = trapq ⊗ shaper; residual tabanı ~0.025 g.
  Termal ikizdeki eksik gücün karşılığı bu residual. Sonraki: tek iddia seçimi (aday: ani darbe/çarpma, kasıtlı
  olayla sınanır) ve residual'ın baskılar arası tabanı.
- **Residual tabanı (22.11 21:54–22:04, aynı baskı %71→%83, 600 s API kaydı `loglar/hareket/api_*_taban_20261122_2154.csv`,
  araç `loglar/hareket/araclar/residual_taban.py`):** 1 927 760 örnek, boşluk yok. < 20 Hz: korelasyon 0.966, kazanç
  1.15, **açıklanan %93.3**, residual rms 158 mm/s². 0.25 s pencere (ikizin satır hızı) residual rms: medyan 107,
  %99 446, **maks 798**; anlık tepe medyan 261, %99 1094, maks 2529 (normal baskıda tek örnek tepeleri büyük →
  kural pencere rms'ine bakmalı). Travel (≥ 150 mm/s, 47 pencere) rms medyanı 223, maks 502. Bu 10 dakikada Z hareketi
  (katman değişimi) YOK → taban katman değişimini ve ilk katmanı kapsamıyor; tek baskı, tek gün (baskılar arası oynama
  bilinmiyor). Residual < 20 Hz spektrumunda 0.5–0.9 Hz baskın (60 s kayıttaki 3.8 Hz bu sefer öne çıkmadı).
- **ÖN KAYIT — çarpma/darbe kuralı (22.11, kullanıcı onayı, test öncesi DONDURULDU):** X ekseni, residual =
  −sensör_x − (trapq ivmesi ⊗ X shaper), 4. derece Butterworth 20 Hz alçak geçiren (filtfilt), 0.25 s pencere rms'i
  **> 1000 mm/s²** → "darbe". (Taban maks 798, medyan 107; araç `residual_taban.py` ile aynı hesap.)
  **Test (yapılmadı, kullanıcı sonra yapacak):** soğuk nozzle, Z 50 mm, X'te 75 mm/s ileri geri ~3 dk (test G-code'u
  hazırlanacak); kafaya yandan kalemle **10 orta şiddet** vuruş (zamanlar not edilir / sesli sayılır), birkaç hafif
  vuruş yalnız keşif; 1 dk hiç dokunmadan. **Başarı:** orta vuruşların ≥ 8/10'u ±0.5 s içinde yakalanır VE vuruşsuz
  dakikada 0 yanlış. Diğer bantlar (20–200 Hz vb.) yalnız keşif olarak raporlanır, başarı sayılmaz. Not: kalem darbesi
  kısa/yüksek frekanslı, gerçek çarpma (nozzle engele takılıp yavaşlar) düşük frekanslı → test başarısızsa kural
  gerçek çarpma için çürümüş sayılmaz, yalnız bu uyarım için.
  **Testten ÖNCE yazılan tahmin (23.11, kural değişmedi):** sinyal tarafının hesabı (4. derece 20 Hz Butterworth
  filtfilt, 0.25 s pencere): tek, kısa (~1 ms) bir darbenin pencere rms'i 1000'i ancak Δv ≈ 85 mm/s'de geçiyor
  (Δv 30 → rms 360, 60 → 720, 100 → 1200; tepe değer Δv × ~41 /s). Kalem vuruşunun kafada bıraktığı ana iz X
  rezonansında (~33–41 Hz) sönümlü salınım; 20 Hz filtre onu ~%2'ye indirir. → Eşik yalnız gürültü tarafından
  (yanlış alarm) seçildi, sinyal tarafı hesaplanmamıştı; **tahmin: kural kalem testinde büyük ihtimalle başarısız**.
  Başarısız olursa yeni kural (ör. rezonansı içeren bant) aynı veride değil, YENİ bir test oturumunda sınanır.
- **Otomatik kayıt (23.11, MODEL DIŞI, kullanıcı onayı "tam hız"):** `motion_logger.py` + `pi/ender3-motion.service`
  (ayrı servis, termal ikize dokunmaz; `install.sh` yalnız printer.cfg'de `[adxl345]` varsa kurar). Klipper API
  soketinden `print_stats` dinlenir; `printing`/`paused` boyunca (ısınma dahil) baskı başına
  `motion/motion_YYYYMMDD_HHMM_{adxl,trapq}.csv.gz`. ADXL tam hızda (~3250 Hz) ham sayım olarak (API değerleri
  ölçek × tam sayı, doğrulandı → kayıpsız), zaman µs farkı. Okuma `read_adxl` / `read_trapq` (aynı dosyada).
  400 Hz'e indirme REDDEDİLDİ: sürtme/kazıma (ilk katman Z offset sorusu) büyük ihtimalle 200 Hz üstünde; hassasiyet
  (hangi bant gerekli) veri biriktikçe yeniden bakılacak. Silme yok; boş yer < 800 MB iken kayıt başlamaz/durur
  (SD Klipper ve termal ikizle ortak; 23.11'de 3.2 GB boş). Pi testi: CPU ~%5, durağan ~23 MB/saat (baskıda daha çok,
  ilk baskıda ölçülecek); SIGTERM'de dosyalar düzgün kapanıyor.
- **İkinci baskı (23.11, Outer, 80 dk, ANALİZ):** komut ⊗ shaper ölçülen X'in yalnız **%78**'ini açıklıyor (kutu %93),
  kazanç 1.13; normal baskıda residual pencere medyanı 210–350 (kutu 107). **Dondurulmuş kural normal baskıda 256 / 19211
  pencerede (%1.3, dakikada ~3) 1000'i aştı** → gürültü tarafı tek baskıdan (kutu) seçilmişti, başka geometriye
  TAŞINMADI. Kalem testi yine planlandığı gibi yapılabilir, ama kural gerçek kullanım için yanlış alarm yönünden
  ÇÜRÜDÜ. Fiziksel aday: model kayış-kütle rezonansını (X ~33 Hz) içermiyor; tek serbestlik dereceli sistemde
  15 Hz'te genlik oranı 1/(1−(15/33)²) ≈ 1.26 → hızlı yön değişimli geometride (Outer) 10–20 Hz içeriği büyüyünce
  sabit kazanç tutmuyor (kutuda içerik daha yavaştı). Sonraki model adayı: beklenen ivme = komut ⊗ shaper ⊗ 2. derece
  rezonans (f, ζ kalibrasyondan) — ROADMAP'teki "kütle-yay (kayış) modeli"; yeni eşik birden çok baskıdan seçilir.
  Termal ikizin aynı baskıdaki GUC_AZALDI duraklatmasından (11:59, Z ≈ 15 mm, kategori B) önceki 6 dk'da residual
  ve 200–1500 Hz bandında değişim YOK (beklenen: akmayan filaman kafa hareketini değiştirmez).
- **Kaydedici düzeltmeleri (23.11):** 30 s'deki gzip flush'ı çöküyordu (test 30 s'den kısaydı); duraklatma süresince
  kayıt sürüyordu (8.7 saat park, 357 MB) → yalnız `printing` kaydedilir, devamda yeni dosya. Hız ~34 MB/saat.

## K93 — Duraklatmada konum korunuyor: 10 dk sonra yalnız hotend kapanır (2026-11-23, YAZICI AYARI, kullanıcı onayı, MODEL DEĞİŞMEDİ)
- **Sorun:** aktif duraklatma (K84/K90) doğru çalışıyor ama kullanıcı evde değilse işe yaramıyordu. Klipper'ın
  varsayılan `idle_timeout`'u (600 s) duraklatmada da ısıtıcıları VE motorları kapatıyor → X/Y konumu kayboluyor,
  RESUME imkânsız. 23.11 Outer 5. deneme: tıkanma Z 14.8'de 4 dk'da yakalandı (11:59:39), 12:10'da motorlar kapandı,
  kullanıcı 9 saat sonra geldi, baskı iptal (`2311_1021_petg_outer_celik_duraklatti.csv`).
- **Değişiklik (`printer.cfg`, yedek `printer.cfg.bak_20261123_pause`):** `[idle_timeout]` gcode'u duraklatılmışsa
  yalnız `M104 S0` (PETG saatlerce pişmesin); tabla ve motorlar açık kalır (konum ve parçanın tutunması korunur).
  Mainsail'in RESUME'u idle durumunu görüp hotend'i kaydedilen sıcaklığa (M109) ısıtıp devam ediyor (mainsail.cfg'de
  hazır yol). Güvenlik ağı `[delayed_gcode _PAUSE_ALL_OFF]`: duraklatma 4 saat daha sürerse eskisi gibi her şey kapanır;
  RESUME zamanlayıcıyı `_CLIENT_VARIABLE.user_resume_macro` ile durdurur. Duraklatılmamışken davranış aynı.
- **Doğrulama:** Klipper yeniden başlatıldı, ayar yüklendi (shaper ve `max_accel` 2700 korunuyor); ikiz ve hareket
  kaydedicisi yeniden bağlandı. Uçtan uca test 24.11'de gerçek arızayla oldu (Outer 6. deneme, tıkanma): ikiz 11:52:00'de
  duraklattı, 12:02:06 "Paused for 10 min: hotend off..." (yalnız hotend kapandı), kullanıcı nozzle'ı açıp 12:16:37'de
  RESUME → hotend 245'e ısındı, aynı konumdan devam etti = MEKANİZMA ÇALIŞIYOR. Baskı yine kurtarılamadı: eksik güç
  Z 10.88'de (11:48:23) başlamış, duraklatma Z 11.68'de → ~0.8 mm (4 katman) eksik, devam havaya bastı, kullanıcı
  12:17:02'de yeniden duraklattı. Darboğaz artık tespit gecikmesi (aralıklı GUC 24–41 s'lik parçalar, K90 birikimli
  150 s ~3.6 dk sürdü), devam mekanizması değil.
  Repo kopyası `yazici/printer.cfg` Pi ile eşitlendi (ADXL bölümleri, 2700, shaper da girdi).

## K94 — 23–24.11 Outer tıkanma serisi: teşhis kaydı, retraction çürüdü, makara dolanması yeni aday (2026-11-24, BAKIM + ETİKET, MODEL DEĞİŞMEDİ)
- **Olaylar (aynı G-code `Outer (1)_0.2mm_PETG..._3h39m`, PETG, 250 °C, çelik 0.4):** altı denemenin beşi tıkanmayla
  bitti, hepsi `etiketler.csv`'de (B):
  | deneme | başlangıç | tıkanma | ikiz |
  |---|---|---|---|
  | Outer 5 | 23.11 10:21 | Z 14.8 | duraklattı (K93 öncesi, motorlar kapandı) |
  | Outer 6 | 24.11 10:32 | 11:47:43, Z 10.88 | duraklattı 11:51:56; RESUME (K93) havaya bastı |
  | Outer 7 | 14:34 | 14:55:35, Z 0.94 | duraklattı 15:01:32 |
  | Outer 8 | 15:10 | 16:03:31, Z 7.04 | duraklattı 16:08:35 |
  | Outer 9 (retraction 0.6) | 17:11 | 17:47:10, Z 3.83 | duraklattı 17:52:48 |
  | Outer 10 (nozzle sıkıldı) | 18:08 | 21:15:20, Z 39.6 | **KAÇIRDI** (aşağıda) |
  | Outer 11 | 25.11 11:44 | 13:47:53, Z 21.2 | **KAÇIRDI** (Ek 26.11) |
- **Tıkanma imzası:** eksik güç ~40 s'de +0.2 → +2.4…3 W basamak (akış tamamen duruyor; ~1.5 mm/s'de tüm filaman ısısı
  ≈ 2.5 W). Kullanıcı: elle sert itince akmıyor, ucu kesip yeniden takınca düzeliyor, yanık iz yok, "bir yere
  takılıyor" hissi, yalnız baskı sırasında; tablada ve nozzle ucunda topak. Isıl olarak gerisi normal: 150 °C tutma
  gücü (`twin_gecmis.csv` P150) çelik nozzle döneminde 6.6–7.5 W düz → blok/fan kaybında bozulma YOK.
- **Elenen adaylar:** retraction (Outer 9'da tek değişiklik 1 → 0.6 mm, yine 32. dk'da tıkandı); nozzle içinde yanık
  PETG/kalıntı (yanık iz yok, yeniden takınca normal akıyor). k_fil'in baskı içinde düşmesi ÖNCÜ DEĞİL (sağlam
  görünen bölümlerde de 1.27 → 0.95).
- **Bakım 17:56–18:08 (kullanıcı):** çelik nozzle sıcakken sıkıldı (27.10'dan beri takılı; alüminyum blok çelikten
  çok genleşir → gevşeyip heatbreak ile boşluk bırakmış olabilir), içi temizlendi. Outer 10 ilk 3 saat sorunsuz; ama
  sıkma ve temizlik birlikte yapıldığı için karışık (confounded) test.
- **Outer 10 (21:15'te kaçırılan tıkanma):** 20:42'de kullanıcı ekstrüderden "cık cık" (adım kaçırma) ve makarada
  dolanma bildirdi; eksik güç o an normaldi. 21:15:20 (Z 39.6) +1.8 W basamak: k_fil 0.92 iken tüm filaman ısısı
  ~1.5–1.8 W olduğundan akış büyük ölçüde durdu, ama 2.5 W'a ulaşamadı → GUC yok, duraklatma yok. k_fil 25 dk'da
  0.80'e (K_FIL_MIN) indi, kalan +1.1…1.4 W; parça ~46 mm'de bitti, kullanıcı 22:09'da Z 65.8'de durdurdu. Bu K89/K90
  "sinyal genliği" sınırının yeni bir örneği; K90'da K_FIL_MIN 1.0 tabanı yalnız ~0.3–0.4 W ekleyip 2.5 W'a
  yetmediği için reddedilmişti, bu olay o sonucu değiştirmez. **K63 sarı (dondurulmuş kural) 21:17'de yakaladı**
  (Z 39.8, 1101 s, tepe 1.86 W; 21:42'de ikinci olay). Aynı günün diğer sarı olayları: Outer 7 başlangıcı (14:56,
  gerçek) ve dört ilk katman olayı (10:41, 15:17, 17:18, 18:21; ilk katman tümseği, K37) → K63 kararında sayılacak.
- **Yeni aday: makara/besleme tarafı direnci.** Redüksiyonsuz ekstrüder (`rotation_distance` 33.683, orijinal tek
  dişli direct drive'a taşınmış; motor akımı kart potansiyometresinde) küçük tork payı bırakıyor: makara dolanması,
  çap şişkinliği ya da hafif ısı sürünmesi önce adım kaçırmaya (cık cık), sonra dişlinin filamanı oymasına ve tam
  durmaya dönüşür; ucu kesmek oyulmuş bölümü atar. Bu, "takılıyor" hissini ve ucu kesince düzelmeyi nozzle
  boşluğundan daha iyi açıklıyor. Ekstrüder motoru "biraz sıcak" (normal aralık). Nem ikincil aday (topak/sızıntıyı
  açıklar, tam durmayı açıklamaz; ısıl olarak görünmez: %0.3 su ≈ 0.03 W).
- **Açık (ayırt etmek için):** çıkarılan filaman ucunun biçimi (mantar = ısı sürünmesi, dişli izi = kayma), dolanma
  çözülünce sesin kesilmesi, baskı sırasında heatsink sıcaklığı (elle), havaya ekstrüzyonda nem testi, filaman çapı.
  Hareket kaydedicisinin (K92) Outer 10 kaydında ekstrüder kaçışlarının darbe olarak görünüp görünmediği
  (retraction'da mı, düz ekstrüzyonda mı) ayrıca bakılabilir. Log: `2411_1711_petg_outer_celik_duraklatti_1808_havaya.csv`
  (Outer 9 + 10 aynı logda: Klipper 18:08:24'te yeniden başlatıldı, ikiz baskının başlangıcını görmediği için
  `LogFile.rotate` çalışmadı; plan da üretilmedi).
- **Ek (26.11, ETİKET, model değişmedi): Outer 11 (25.11 11:44, aynı G-code) — ikinci kaçırılan tıkanma.** 13:47:53
  (Z 21.2, 123. dk) eksik güç ~35 s'de +0.1 → +1.9…2.1 W basamak; kullanıcı doğruladı: tıkandı, havaya bastı, geç
  fark edildi, 14:01:31'de Z 24.4'te iptal (~14 dk havaya). ~1.4 mm/s'de tüm filaman ısısı ~2 W < 2.5 W → GUC yok,
  duraklatma yok; k_fil 1.07 → 0.96 yutmaya başladı. Öncü yok (k_fil 1.07'de düz), ilk katman temiz (sarı yok).
  **K63 sarı 13:49'da yakaladı** (831 s, tepe 2.04 W) → Outer 10'la birlikte sarının yakalayıp GUC'nin kaçırdığı iki
  gerçek tıkanma. Log `2511_1144_petg_outer_celik_havaya.csv` (etiket 7400–8220 s). `2411_1711_…` yerel kopyası
  22:14'te yarım satırda kesikti, Pi'deki tam hâliyle değiştirildi (ön ek birebir aynı, etiket saniyeleri geçerli).
  Bakım göstergesi: fansız baskı k'sı 24.11 0.797 → 25.11 0.861 (nozzle sıkmadan sonraki ilk gün, tek gün; K91 Ek).

## K95 — K63 sarı seviye sonucu: tespit geçti, yanlış sarı sınırda kaldı; araç olarak kalır, ikinci tur (2026-11-27, ÖN KAYIT SONUCU, kullanıcı kararı, MODEL DEĞİŞMEDİ)
- **Veri:** dondurulmuş kural (`scan_subthreshold.py --yellow --since 2026-10-23`), yerel loglar + Pi'nin 23.10 sonrası
  180 logu (aynı oturum ilk zaman damgasıyla bir kez sayıldı): **75.4 PETG baskı saati, 62 sarı olay.** Her olay
  Moonraker baskı geçmişiyle (`/server/history/list`: dosya, completed/cancelled) eşlendi; sınıf etiketlerden, K89–K94
  notlarından ve kullanıcı notlarından (27.11). Araçlar: scratchpad `match_jobs.py`, `firstlayer.py` (geçici).
  | sınıf | olay | hangileri |
  |---|---|---|
  | gerçek | 30 | Outer 1/3/4/7/10 (×2)/11, deneme3 bozuk (10.11 12:32, 14:21 [Z 3–13], 16:36), Case 1/2 (2'nin havaya baskı süresi ×3), 15.11 245 °C bozuk case baskıları (15 olay; ilk katman olayları dahil: 11:47 ve 15:26 ilk katmanda duraklatılmıştı), 26.10 benchy |
  | teyitli yanlış | 8 | 27.10 18:03 çelik ısı kulesi deneme1 (K78), 31.10 yafic ilk katman, 10.11 19:53 deneme3 ×2, 11.11 11:31 deneme4 ilk katman, 15.11 19:29 deneme5, 22.11 17:58 deneme5 ilk katman, 24.11 Outer 6 ilk katmanı (kullanıcı: sağlam) |
  | belirsiz | 24 | 12–14.11 Lid / r_pi serisi (15, kalite notu yok), Outer 5/8/9/10 ilk katmanları (baskılar sonra tıkandı; ilk katman kusuru bilinmiyor), 10.11 14:21 ilk katman, 15.11 17:56 (255 °C, iptal), 22.11 16:52 deneme5, 22.11 boxaaaaa, 27.10 17:34 ısı kulesi |
  Not: kullanıcının "deneme5 ilk baskı olmadı, ikincide end G-code uygulanmadı ama başarılı" notu geçmişteki sıraya
  göre 22.11 16:52 (iptal) → 17:58 (tamamlandı) kabul edildi.
- **Ölçüt 1 (bildirilen eşik altı kusurların ≥ yarısı): GEÇTİ.** GUC'un kaçırdıkları: Outer 3, 4, 10, 11, Case 1,
  deneme3 bozukları, 15.11 uzun kaçırılanlar (10:39, 12:12, 15:50, 17:10) hepsi sarı; kaçan: deneme3 13:22 ve 15.11
  18:21 case'teki braket ağzı erime izi (kullanıcı 27.11: baskı sağlam, raspayla düzeldi; ısıl kusur sayılıp
  sayılmayacağı tartışmalı).
- **Ölçüt 2 (yanlış sarı ≤ 0.1 / baskı saati): SINIRDA KARŞILANMADI.** Yalnız teyitli yanlışlarla 8 / 75.4 = 0.106
  (Poisson %95 aralığı 0.046–0.209: veri 0.1 ile 0.106'yı ayırt etmiyor; belirsizlerden biri bile sağlamsa oran artar).
- **Sonuç (kullanıcı kararı):** ön kayıt gereği canlıya danışma seviyesi olarak EKLENMEDİ; "ret" değil, "kabul ölçütü
  sınırda karşılanmadı" diye anılır. Kural ve araç aynen kalır (teşhiste kullanılmaya devam, K89–K94'te iki kaçırılan
  tıkanmayı yalnız o gösterdi). Ölçüt veriyi gördükten sonra esnetilmedi.
- **Yanlışların deseni:** neredeyse hepsi ilk katman ve çelik dönemi; k alt sınırda (`K_LOSS_MIN` 0.85, fansız baskı
  k'sı 0.80'e kadar, K91) → her baskıda ~+1 W eksik güç tabanı + K37 ilk katman tümseği → 1.5 W'ı aşıyor. Sarının değil
  ikizin sıfır noktasının kayması. **Elenen yama:** ilk katmanı saymamak yanlışları siler ama gerçeklerin ~13/30'unu
  (Outer 1/3/7, Case 1, 15.11 ilk katmanları, benchy) götürür. **Açık (kök neden, kapı gerekir):** k tabanı / çelik
  kalibrasyonu (K74/K84). Sarının yeni bir kural sürümü ancak bundan SONRA, yeni ön kayıtla.
- **"İlk katman sarısı sonraki bozulmanın öncüsü mü?" (kullanıcı sorusu, sonradan doğan hipotez):** 23.10 sonrası
  ≥ 15 dk PETG baskıları: ilk 15 dk'da Z ≤ 1 sarı, iptal edilenlerin 16/40'ında, tamamlananların 8/29'unda (Fisher
  p = 0.32; yalnız Kasım 15/29 – 7/19, p = 0.38). Tamamlanan 8 baskıda ilk katman sarısı var (yeterli değil), Outer 11
  ilk katmanı temizken tıkandı (gerekli değil); ayrıca iptallerin bir kısmı ilk katmanın kendisi yüzünden (karışık).
  → DESTEKLENMEDİ. Geometri (babystep sabit kayma: katmanlar arası fark değişmez) fazla ezmenin birikmediğini söylüyor;
  dolaylı yollar (PETG nozzle topağı, karşı basınç–ekstrüder, eriyiğin heat break'e itilmesi) tek değişkenli deneyle
  sınanır. Kullanıcı topağın her arızada olduğunu söyledi; ikizin imzası B (önce akış kayboluyor) → topak büyük olasılıkla
  sonuç. Planlanan: filaman kurutma (önce/sonra tartı; başka hiçbir şey değişmeden aynı Outer G-code'u).
- **İkinci tur (kullanıcı kararı 27.11, K63'ün aynısı, sonuç görülmeden):** aynı dondurulmuş kural ve aynı iki ölçüt;
  yalnız **2026-11-27 ve sonrası başlayan PETG baskıları** (`--since 2026-11-27`), ≥ 20 yeni PETG baskı saatinde karar.
  Her baskıya kalite notu (`etiketler.csv`, sağlam olanlar `-` ile); notsuz olay belirsiz. Tur sırasında bir model
  değişikliği (ör. k tabanı) girerse veri o tarihte bölünür, iki parça ayrı raporlanır (kural yine değişmez). İki tur
  birlikte raporlanır; aynı kuralla üçüncü tur yok (ölçüt tutana kadar sınama yapılmaz). İlk yeni baskıdan önce
  koşullar değiştirilebilir.

## K96 — Çelik dönemde k_fil çapası ve k kayması: çapa DEĞİŞMEZ; Kasım'da k alt sınıra (0.85) dayandı (2026-11-28, ANALİZ, MODEL DEĞİŞMEDİ)
- **Soru (kullanıcı):** çelik nozzle için `K_FIL_ANCHOR` (1.33) eskidi mi? Tetik: 28.11 16:56 deney tüpü baskısı
  (`yazici/ariza_deneyleri.py` taşıyıcısı, fan %25, arızasız, baskı sağlam). Fan açılınca k_fil 1.33 → 0.93 (10 dk),
  ilk 2 dk eksik güç +1.35…+1.77 W (tepe 1.93), alarm yok.
- **Ölçüm (yalnız tekrar oynatma, canlı başlangıç):** 18.10'dan beri baskı sırasında fan açılışı olan 41 baskı.
  | | baskı | baskı sonu k_fil (medyan) | fan açılınca ilk 2 dk eksik güç (medyan) |
  |---|---|---|---|
  | pirinç (18–26.10) | 18 | 1.37 | −0.36 W |
  | çelik (27.10–28.11) | 23 | 1.37 | −0.22 W |
  → Çapa çeliğin genelinde doğru, **değişmez**. Çapa 1.0 tekrar oynatmada sınanamadı: baskı başına loglar zaten
  `printing` ile açıldığı için canlı başlangıç k_fil'i logdan alıyor.
- **Düşük k_fil yalnız ~23.11'den sonra:** Outer 9–12, rpi4 case, print3 ve 28.11 deney tüpü. Baskı sonu k_fil
  0.80–1.18, fan açılınca ilk 2 dk +0.35…+0.82 W. 27.10–08.11 çelik baskıları 1.31–1.50 ve negatif.
- **Sebep k, k_fil değil.**
  - Bakım göstergesi (`bakim_izleme.csv`, günlük medyan; tutma / fansız baskı):
    | 28.10 | 08.11 | 10.11 | 12.11 | 13–15.11 | 22–24.11 | 26–28.11 |
    |---|---|---|---|---|---|---|
    | 0.92 / 0.92 | 0.89 / 0.90 | 0.97 / 0.87 | 0.85 / 0.82 | 0.82–0.84 / 0.79–0.80 | 0.81–0.84 / 0.78–0.80 | 0.90–0.91 / 0.82–0.85 |
  - Öğrenilen k (`twin_gecmis.csv` k_son) 12.11'den beri oturumların çoğunda tam **0.850 = `K_LOSS_MIN`**. Gerçek
    (pencere) k 0.78–0.80'e indiği için aradaki ~0.05–0.07 × ~17 W ≈ **+1 W kalıcı eksik güç tabanı** kalıyor.
  - Fanlı baskıda k_fil öğrenicisi bu tabanı yutuyor; düşük k_fil ve pozitif fan geçişi bunun sonucu. Ayrı bir
    "daha az filaman ısınıyor" sebebi gerekmiyor.
- **Modelden bağımsız teyit, K94'ün düzeltmesi:** baskı başı 150 °C ön ısıtma gücü (`twin_gecmis.csv` P150)
  27–29.10'da 7.6–8.5 W, 12–24.11'de 6.6–7.0 W, 24.11 sıcak sıkmadan sonra 7.3–7.8 W. K94'teki "P150 çelik döneminde
  düz" ifadesi yanlış: ~%12 düşüş var. Kaybın azalması gerçek, ikizin öğrenme hatası değil.
- **Zamanlama:** kademeli; en hızlı düşüş 10–15.11. O hafta çok sayıda kısa, iptal edilen deneme var (deneme3 13,
  Lid 17, rpi4 lid/case ~20; her biri bir ısınma-soğuma döngüsü). 15–21.11 Pi arızası, kayıt yok. 24.11 18:00'deki
  sıcak sıkmadan sonra tutma k'sı 0.81 → 0.90–0.91'e çıktı; fansız baskı k'sı 0.82–0.85'te kaldı (tam toparlanma yok).
- **Hipotez (K94 ile aynı yön, kanıt değil):** çelik nozzle termal döngüyle gevşiyor (alüminyum blok çelikten yaklaşık
  iki kat fazla genleşir) → blok–nozzle temas direnci artar → uç soğuk kalır, kayıp azalır (k ↓, P150 ↓). Gevşek dişte
  erimiş PETG sızar → tıkanma. Sınama: sıcak sıkmadan sonra k ve P150 izlenir; yeniden düşerse gevşeme güçlenir.
  Bakım göstergesi 25–27.11 için öneri verdi ("k düşük → ısı kırıcı tarafı, ısı sürünmesi/tıkanma riski"): yönü doğru.
- **Etkisi:** +1 W taban GUC_AZALDI'nın eşik payını yiyor (2.5 W'ın ~1.5'i kalıyor). K95'teki çelik dönemi sarı
  yanlışlarının bir kısmı da muhtemelen bu taban.
- **AÇIK (uygulanmadı, kabul kapısı gerekir):** `K_LOSS_MIN` 0.85 çelikte 12–24.11 arası bağlayıcıydı. Alt sınırı
  düşürmek ödünleşim: k sınırı, yavaş arızanın k'ya sızmasına karşı fiziksel güvenlik ağı (K06). Konu K95'in "k tabanı"
  açık maddesiyle aynı. Sarı 2. turda böyle bir değişiklik girerse veri bölünür (K95). Önce nozzle sıkılığı kontrol
  edilmeli: kök neden donanımdaysa sınırı değiştirmek belirtiyi gizler.
- **Bugünkü durum (kullanıcı, 28.11):** nozzle 24.11'deki sıcak sıkmadan beri sıkılmış hâlde; 26–28.11 kayıtları ve
  28.11 deney tüpü bu durumda. İzleme: tutma k'sı ya da P150 yeniden düşerse gevşeme hipotezi güçlenir.

## K97 — Hareket kayıtlarının ilk toplu analizi: sensör 2 gün kafada değildi; rezonans modeli REDDEDİLDİ; darbe kümeleri aday (2026-11-29, ANALİZ, MODEL DIŞI, MODEL DEĞİŞMEDİ)
- **Veri:** 23–28.11 arası kaydedicinin (K92) 30 dosyası Pi'den PC'ye taşındı (`loglar/hareket/motion/`, sha256 doğrulandı,
  Pi'de silindi; kart %90 → %80). ~22.5 baskı saati + 23.11'deki 8.7 saatlik park. Kayıp yok (0 taşma, ADXL ile trapq
  aynı süreyi kapsıyor). Özet: `araclar/ozet_cikar.py` (200 Hz ızgara, iki tarafta aynı nedensel 40 Hz süzgeç; 0.25 s
  pencerede 200–1500 Hz ve 20–200 Hz rms, tepe), `ozet/*.npz`. Araçlar `loglar/hareket/araclar/` (git dışı, K92 gibi).
- **Sensör 26.11 11:34 → 28.11 15:56 kafaya bağlı DEĞİLDİ** (9.6 baskı saati, kullanılamaz): yerçekimi eğimi normalde
  2–3°, bu aralıkta her baskıda farklı 27–92° (27.11 öğleden sonra X ekseni aşağıda); komut edilen X/Y ile korelasyon
  0.00 ± 0.03; 200–1500 Hz titreşim 1100–2400 yerine 100–210 mm/s² (kafanın titreşimini görmüyor). Kullanıcı
  doğruladı (29.11): sensör o arada yerinden çıkmıştı, 28.11'de yeniden takıldı. S11 kontrol baskısından beri yerinde
  (29.11 Outer: eğim 2.0–2.4°). Bu aralığın sağlam baskıları (Pi kutusu, print3) yüzünden
  sağlam baskı tabanı hareket tarafında YOK. → Kayıtta eğim denetimi (açılışta ya da baskı başında |eğim| > 10° uyarısı)
  aday; model dışı, yapılmadı.
- **Rezonans modeli (K92'nin sonraki adayı), ön kayıtlı ayrım (sonuçtan önce sabit):** kalibrasyon Outer 5–10 (23–24.11),
  test Outer 11 + S11 ×5. M1 = komut ⊗ shaper ⊗ H(f, ζ) (kayış-kütle, taban uyarımı), kalibrasyonda f 35 Hz, ζ 0.45,
  kazanç 1.055. Açıklanan pay (0.3–20 Hz): kalibrasyon 83.1 → 83.6 %, test 65.6 → 66.1 %; geometri farkı (S11 19–61 %,
  Outer 80–87 %) değişmedi → **REDDEDİLDİ** (ön kayıt ölçütü: testte artış VE geometri farkının daralması). ζ 0.45 =
  rezonans değil, hafif süzgeç; K92'nin "15 Hz'te ×1.26" gerekçesi veriyle desteklenmedi.
  **"Açıklanan pay" geometriler arası yanıltıcı:** S11'de komut ivmesi küçük (rms ~130 vs Outer ~550 mm/s²), residual
  mutlak olarak Outer'dan küçük ya da eşit (124–323 vs 163–320) → S11'deki düşük pay kötü model değil, küçük sinyal.
  Outer residual'ının tepesi her baskıda 2.9–3.0 ve 1.6 Hz (kaynağı açık). Elenen: Y hareketi (katsayı ~0), kafa
  X konumuna bağlı eğim (yalnız +0.3 puan; katsayı 4°/100 mm = fiziksel değil, 3 Hz'te süzülmüş konum ivmenin kopyası).
- **K92 dondurulmuş çarpma kuralı (> 1000 mm/s², 0.25 s rms) 13 saatlik bağlı veride: saatte ~100–115 yanlış alarm**
  (Outer 99.9 % pencere rms ~1200) → K92'deki çürüme tüm baskılarda doğrulandı; kural kalem testi için bile anlamsız.
- **Tıkanma anında kafa titreşimi (zaman: ikiz `eventtime` + kayma, pos_x eşlemesi 0.05–1 mm; print_time − eventtime
  ≈ −17…−18 s):** Outer 6–11'in 6 tıkanmasında 200–1500 Hz rms'in 1 dk medyanı ±%10–15 içinde (tıkanma öncesi
  dağılımla aynı) → K92'nin "tıkanma kafa hareketini değiştirmez" sonucu 6 olayda tekrar etti. (Outer 7'de −3 dk'dan
  ×1.3–1.5, ilk katmanlarda tek olay, katman değişimi olabilir.)
- **Aday sinyal — kısa darbeler (keşif, iddia değil):** 200–1500 Hz tepesi > 51.7 m/s² (Outer 10'un %99.9'u) olan
  pencereler. Darbeler ~1 ms sönen geniş bantlı vuruşlar (5–10 g, üç eksende), Outer 10 kümesinde hepsi 75 mm/s SABİT
  hızda (komut ivmesi 0, hareket sınırından 10–90 ms uzakta) → komut edilen hareketten gelmiyor, mekanik bir olay.
  Outer 10'da 20:15–21:15 arası 44 darbe (öncesi/sonrası 15 dakikada ~1): kullanıcının "cık cık" bildirdiği 20:42'yi
  kapsıyor ve 21:15'teki tıkanmada bitiyor. Aynı G-code'un aynı Z bantlarında denemeler arası çok farklı (Z 2–8 mm:
  Outer 6/8'de 15–35, Outer 9–11'de 0–4) → yalnız geometri değil. Tıkanmadan sonra Outer 6/8'de sürüyor (4–5 dk'da
  20–25), Outer 10/11'de kesiliyor. S11 (doğal akış arızaları dahil) 0–4 / 15 dk. İki aday: ekstrüder adım kaçırması
  (K94 besleme direnci hipoteziyle uyumlu: kaçırma → oyma → durma) ya da nozzle'ın topağa sürtmesi (kullanıcı tablada
  ve uçta topak bildirmişti; bu bir "çarpma" olurdu). Tek sensörle ayırmak için: darbe aralıklarında ekstrüder dişli
  periyodu, darbenin yönü. **Sağlam Outer tabanı yok** (sensörün bağlı olduğu tüm Outer'lar tıkandı) → bu bir kural
  değil; eşik aynı veride seçildiği için doğrulama YENİ baskılarda yapılmalı (önce taban: sağlam baskılarda darbe oranı).

## K98 — Hareket: "nozzle tablaya çok yakın" kafanın X titreşiminde görünüyor; tıkanma yine görünmüyor; darbeler arıza göstergesi değil (2026-12-10, ANALİZ, MODEL DIŞI, MODEL DEĞİŞMEDİ)
- **Veri:** 07–08.12 Record Holder (PETG, çelik 0.4) 10 deneme, hepsinin hareket kaydı (K92 kaydedici) Pi'den
  `loglar/hareket/motion/`'a kopyalandı, `araclar/ozet_cikar.py` ile özetlendi; karşılaştırma `araclar/darbe_0712_0812.py`
  (git dışı, K92 araçları gibi). Sensör bağlı: eğim 1.8–2.1°, X komut korelasyonu 0.44–0.90. Etiketler aynı gün
  (`etiketler.csv`, 08.12 #4/#5 ve 07.12 #2/#3 B; kör değil). Aynı G-code → sağlam baskılar (08.12 #6, 07.12 #4) aynı
  yerde taban.
- **Zaman eşlemesi:** print_time − eventtime 07.12'de −24.1 s, 08.12'de −19.4 s, 08.12 14:27'deki Klipper yeniden
  başlatmasından (SAVE_CONFIG, `position_endstop` −2.04 → −2.19) sonra −1432.4 s → K97'deki "−17…−18 s, −40…+10 ara"
  varsayımı genel değil; kayma geniş aralıkta (±3000 s) ve park konumu (X = 0) dışlanarak aranmalı.
- **"Nozzle çok yakın" (08.12 #4, kullanıcı: çok yakındı, filaman çıkmıyordu):** ilk katman dolgu taramasında 200–1500 Hz
  X rms'i 14:35:41'de 10 s içinde 1100–1330 → 2380 mm/s² (sonra 2450–3260), Z değişmiyor (~1690 → ~1830); ikizin eksik
  gücü aynı 10 s'de yükselmeye başlıyor ve ~20 s'de +0.9 → +2.0 W'a oturuyor (blok zaman sabiti). Sağlam baskılarda aynı
  taramada düz (1190–1350 ve 1780–1930). Yorum: eriyik kesilince nozzle önceki çizgilere/tablaya kuru sürtünüyor →
  hareket yönünde geniş bantlı titreşim. İki bağımsız sensör aynı olayı aynı 10 s'ye koyuyor; mekanik sinyal gecikmesiz,
  termal birinci dereceden süzgeçli. **Tek olay** → kural değil; benzer ilk katman olaylarında tekrar bakılacak.
  Termal tarafta da aynı olay sağlam baskıdan ~3 W ayrık (sağlam dolguda eksik güç −0.4…−1.0 W, #4'te +2.0 W; filaman
  ısısı 1.07 mm/s'de ~1.4 W) → fazlası ezme/temas iletiminin kaybı adayı (açık).
- **Tıkanma (07.12 #3, Z 4.41, 2.23 mm/s, ikiz K90 ile duraklattı):** X/Z titreşimi tıkanma öncesi ve sonrası sağlam
  baskının aynı katmanlarıyla aynı aralıkta (Z 4.4: 2700 vs 3200; Z 4.6: 4100 vs 3880) → K92/K97 "tıkanma kafa
  hareketini değiştirmez" 7. olayda tekrar etti (nozzle parçanın üstünde, sürtecek şey yok).
- **Kısa darbeler (K97 adayı) zayıfladı:** sağlam 08.12 #6'da katman başına 5–18 darbe/dk, tıkanan 07.12 #3'te 0–3,
  sağlam 07.12 #4'te 1–3 (Z 1.8–2.0'da 14–19) → darbe oranı arızadan çok günden güne değişiyor; tıkanma öncüsü değil.
- **Pi disk:** 10.12'de %86 (2.0 GB boş; kaydedici 800 MB altında durur, baskı saati ~30–45 MB) → doğrulanmış kayıtlar
  Pi'den silindi (aşağıdaki işlem notu).
- **Ek — geriye dönük, etiketsiz kalan 28–29.11 (10.12):** S11 yapay arıza deneyleri (28.11, `yazici` dışında üretilmiş
  `s11_besleme_*`: 70×70 kare boru, 7 mm³/s = 2.87 mm/s filaman, fan Z 7.8'de %25, besleme Z 8.1'den 10 dk'da %50–80
  düşürülüp Z 27.3'te geri) `loglar/deneyler/2811_*_s11_*`'e dosyalandı ve etiketlendi. **Dört yapay denemenin dördünde de
  yapay düşüş etkili olmadan DOĞAL akış arızası var:** f60 Z 3.9 (fan kapalı), f50 Z 6.9–7.2 ve f80 Z 7.5 (fan açılmadan
  hemen önce), f70 Z 8.1 (fan açılış katmanı, yapay düşüş %2); hepsi 20–30 s'de +2.5…4 W (akışın %60–100'ü). Kontrol
  (besleme %100) sağlam, fan geçişi yalnız +0.8 W. İkiz dördünü de GUC ile yakaladı, üçünü duraklattı (f70 aralıklı
  kaldı, k_fil 0.80 tabanına indi, besleme geri gelince eksik güç +2.2 → +0.3 W). → S11 yapay rampanın ölçümü olarak
  KULLANILAMAZ (doğal arıza üst üste). Doğal arızalar fan açılışına yakın kümeleniyor: Outer 12 (fan açılışında
  tıkanma) ve 07.12 #3 (fan %25 → %70'ten 2 dk sonra tıkanma) ile birlikte **"fan açılışı/artışı ↔ akış arızası" aday**
  (f60 bunun dışında: fan kapalı); ikinci aday 7 mm³/s'nin çelik 0.4 + redüksiyonsuz ekstrüder için yüksek olması (K94).
  Hareket: f70/f80/f50'de arıza anında X/Z titreşimi değişmiyor (tıkanma imzası, yukarıdaki gibi); f60'ta ilk
  katmanlardan beri X titreşimi kontrolün 2–2.5 katı (arızadan önce; kaynak açık). Zaman kayması S11'de her denemede
  farklı (+9.5…+435 s; denemeler arası FIRMWARE_RESTART) → geniş arama gerekli.
  29.11 Outer (12:12 GUC_AZALDI 12:51:52 Z 4.3, kullanıcı 12:59 durdurdu; 13:22–14:27 üç ilk katman iptali; 14:46
  sağlam, 255 dk) `loglar/baskilar/2911_*`'e dosyalandı. Kullanıcı hatırlamıyor ("çoğu tutunma; birinde tıkanmadan sonra filaman ucunu kesmeyi unutmuş olabilirim") → etiketler sinyalden: 12:12 B (12:48:10 Z 3.67'de +1.8 W basamak, akışın ~%90'ı), üç ilk katman iptali − (akış var; 13:23 sağlamdan yalnız ~+0.5 W yüksek, tam durma değil), 14:46 −. Aynı G-code'da
  12:12'nin üst katmanlarında X titreşimi sağlam baskının 1.6 katı (4570 vs 2830 mm/s²), darbe ~25 katı (20.8 vs
  0.8 /dk); GUC'tan sonra 5000 → 6500'e çıkıyor. Araç `loglar/hareket/araclar/darbe_s11_2911.py`.

## K99 — GUC_ARTTI da duraklatır (aynı sayaç, iki yön; 2026-12-10, MODEL DIŞI, MODEL DEĞİŞMEDİ, kullanıcı onayı)
- **Olay (V8, 10.12 20:14, PETG, çelik 0.4):** kullanıcıya göre baskının başından beri çıkan plastiğin tamamı parçaya
  değil hotend etrafında topak oldu; topak heatsink'in kalıbını aldı, termal çorap yırtıldı. İkiz topağın büyümesini
  GÖREMEZDİ: topaktaki plastik de bloktan normal eriyip çıkıyor (ısıtıcı yalnız bloktan çıkan entalpi akısını görür,
  plastiğin nereye gittiğini değil). Ölçüm: fan açıldıktan sonra ilk 10 dk eksik güç sağlam tamper-station baskısından
  yalnız ~0.3 W aşağıda (−0.76/−0.49 vs −0.44/−0.17 W; baskıdan baskıya taban 0.4–0.9 W), k_fil 1.44 vs 1.41.
  20:45 (Z 8.5) ek kayıp 4 dk'da 0.2 → 6.5 W (topak heatsink'e değdi: PETG köprüsü k·A·ΔT/L ≈ 0.2·3 cm²·200 K/2 mm
  ≈ 6 W ve/veya çorap düştü, fan %25 → %40); GUC_ARTTI 20:49, sınıflandırıcı C (doğru). GUC_ARTTI duraklatmıyordu,
  baskı 20:54'te "complete". Sarı (K63) yok; hareket: darbe yok, titreşim değişimi fan değişimiyle karışık.
  Önceki "tıkanma" sınırı (K89: 0.7 mm/s'de tam tıkanma ≤ 1.4 W) ayrıca geçerli. Etiket `etiketler.csv` (C, sinyalden).
- **Değişiklik:** `PAUSE_CODES = ("GUC_AZALDI", "GUC_ARTTI")`; `Twin.pause_update` iki kodun açık kaldığı süreyi aynı
  K90 sayacında toplar (600 s içinde 150 s, yalnız baskıda, baskı başına K91). Eşik/pencere aynı → yeni parametre yok.
  Mesaj alarmın adını yazar ("PAUSE: GUC_ARTTI on for 150 s ..."). `duraklat` değerleri (veri sözleşmesi) aynı.
  `report_v02.py` ve `pause_rule_scan.py` `PAUSE_CODES`'u kullanır.
- **Geriye dönük test (model dışı ekleme = geriye dönük çalıştırma):**
  - Canlı alarmlar, Pi'deki tüm loglar (19.10–10.12, 226 baskı, 128.6 baskı saati, hepsi `gecikenkutle-v4`): baskı
    sırasında açık GUC_ARTTI yalnız V8 (333 s, −5.3 W) ve deney12 cereyanı (46 s); 08–12.11'deki dört 10 s'lik olay
    iptalden taşınan alarm (K91'den beri yok). Diğer ~30 GUC_ARTTI baskı dışında (temizlik, çorabı elle çıkarma).
    V8 ve deney12 dışında hiçbir baskıda 60 s ortalama eksik güç −1.92 W'ın altına inmedi (V8 −6.5 W).
  - Bugünkü kodla tüm arşiv (398 oturum, 177.4 baskı saati; print_state'siz eski loglar baskı sayılır): duraklatma
    27 → 29, yeni ikisi etiketli C: V8 (+2195 s = 20:51:29, Z ≈ 12; baskı sonuna 3 dk) ve deney3 çorapsız (+223 s).
    Kaybolan duraklatma yok, yeni yanlış duraklatma yok. deney12 cereyan (baskıda 51 s) duraklatmaz.
  - Topak C etiketleri (25.09, 21.10 benchy, 22.10 TPU) GUC_AZALDI yönünde ya da eşik altı: bloğu saran topak yalıtır;
    ARTTI ancak topak heatsink'e köprü kurunca ya da çorap düşünce çıkar.
- **Sınırlar:** V8'de kazanç küçük (topak 25 dk görünmeden büyüdü); değer uzun baskılarda. Çorapsız baskının baskı
  başı davranışı (22.10 TPU: önceki ısıtmada k 1.11 öğrenilmiş, GUC yok) yeniden oynatmada sınanamıyor (report_v02
  k_ref = k, K75 geri dönüşü yok); canlıda K75/K91 k'yi k_ref'e döndürdüğü için ARTTI beklenir, doğrulanmadı.
  Araçlar: scratchpad `artti_scan.py`, `artti_replay.py`, `k99_retro.py` (yalnız analiz).

## K100 — Hareket ikizi için kasıtlı testler: ön kayıt (deney19 adım kaçırma, deney20 X kayışı) (2026-12-11, ÖN KAYIT, MODEL DIŞI, kullanıcı kararı)
- **Neden:** ~34 baskı saatlik kafada-sensör kaydında (23.11–10.12, ~18 etiketli olay) hareket ikizinin asıl iki hedefi
  hiç kendiliğinden olmadı: katman kayması/çarpma ve kayış gevşemesi (K92). Akış arızaları için veri yeterli ve cevap
  "görünmez" (konum kontrollü kafa, K97/K98); "nozzle çok yakın" tek olay (K98). Beklemek veri getirmiyor → kasıtlı test.
  Kullanıcı 11.12'de "kasıtlı test planla" dedi. Termal ikize dokunmaz; iki dosya da `; twin: experiment` (K79).
- **Donanım sınırı:** sürücüler UART'sız (printer.cfg'de `tmc*` yok) → `SET_TMC_CURRENT` ile akım düşürülemez; adım
  kaçırma hız/ivme merdiveniyle üretilir (stok motorun hızla düşen torku). Sensör yalnız X'i görür (Y tabla, K92).
- **deney19 — adım kaçırma (`yazici/deney19_adim_kacirma.gcode`, üretici `deney19_20_hareket.py`):** ısı ve filaman yok,
  Z 20. 14 blok: kontrol 150 mm/s / 2700 ×2, merdiven 250/4000, 350/6000, 450/9000, 550/12000, 650/16000 (her biri ×2),
  kontrol ×2. Blok: `G28 X` → `GET_POSITION` → 5 gidiş-dönüş X30↔X200 (Y117) → yavaş dönüş → `G28 X` → `GET_POSITION`.
  - **Yer gerçeği:** blok içindeki iki `GET_POSITION`'ın `mcu: stepper_x` farkı (mikroadım, 80/mm, işaretli; kayıp adım
    arabayı kaydırır, ikinci homing anahtara farklı adım sayısında varır). Kaçırma = |Δ| ≥ 32 mikroadım (0.4 mm; stok
    motor 4 tam adım = 64 mikroadım katlarıyla kaçırır; anahtar tekrarlanabilirliği kontrol bloklarından raporlanır).
  - **Sinyal (sonuçtan önce sabit):** `ozet_cikar.py` 200 Hz ızgarası (iki tarafta aynı nedensel 40 Hz süzgeç):
    v_ölçülen = ∫mx dt, v_komut = ∫cx dt, ikisi de 0.5 Hz birinci derece yüksek geçiren; e = v_ölçülen − v_komut;
    blok başına M = patlama penceresinde e'nin 0.25 s rms'inin en büyüğü. (İkincil: e'nin aştığı ilk an = kaçırma zamanı.)
  - **Ölçüt:** koşu A'da kaçırmalı her bloğun M'si kaçırmasız her bloğun M'sinden büyük (sıra ayrımı; eşik yok). Eşik
    T = A'daki ayrımın ortası; aynı dosyanın ikinci koşusu (B) T ile tüm blokları doğru sınıflamalı. A'da hiç kaçırma
    yoksa sonuç YOK (motor merdivenden güçlü) → merdiven 850/25000'e uzatılır (ölçüt aynı).
    Kaçırmasız yüksek basamaklarda M'nin büyümesi (titreşim) beklenir; ayrım bu yüzden aynı merdivende sınanır.
- **deney20 — X kayışı (`yazici/deney20_kayis.gcode`):** aynı dosya üç kez: N1 (şimdiki), L (gevşek, diş atlamadan),
  N2 (geri). Koşu: 3 × (`TEST_RESONANCES AXIS=X` + ~1.5 dk baskı benzeri hareket: 3 kare 60 mm 100 mm/s, 40 zikzak
  60 mm 150 mm/s, ivme 2700).
  - **Yer gerçeği:** her koşudan önce X kayışının serbest açıklık ortasında tıngırdatma tonu (telefon, Hz).
  - **Aktif sinyal:** Klipper'ın `resonances_x_*.csv` psd_x'inde 20–60 Hz en büyük tepe frekansı (22.11: 32/41 Hz).
  - **Pasif sinyal:** baskı benzeri bölümde H1 = S(cx,mx)/S(cx,cx) (Welch), 15–60 Hz'de |H1| tepe frekansı (belirgin
    tepe yoksa |H1|² ağırlık merkezi).
  - **Ölçüt (her sinyal için ayrı):** |ort(L) − ort(N1)| > 3 × durum içi en büyük aralık (3 tekrar) VE |ort(N2) − ort(N1)|
    durum içi aralığın içinde, yön tıngırdatma tonuyla tutarlı.
  - **Önceden yazılan beklenti:** aktif geçer; pasif büyük olasılıkla geçmez (K97: baskıda komut → ölçüm aktarımı
    sönümlü, ζ 0.45, belirgin rezonans yok). Pasif geçmezse yavaş kayış kayması sürekli izlemeyle değil, periyodik
    aktif testle (bakım göstergesi gibi) izlenir; o da ayrı karar.
- **Sıra:** önce deney19 (bağımsız, keskin yer gerçeği, elle ayar yok), sonra deney20 (kullanıcının kayış ayarı).
  Her koşudan sonra Moonraker konsolu (`/server/gcode_store`) hemen alınır (GET_POSITION satırları), hareket kaydı
  Pi'den kopyalanır. Pi diski: kaydedici 800 MB altında durur (11.12'de 1.8 GB boş).

## K101 — "Tıkanan baskı baştan fazla titrer" deseni eski çiftlerde sınandı: arıza öncüsü DEĞİL; kafa durumu adayı (2026-12-11, ANALİZ, MODEL DIŞI, MODEL DEĞİŞMEDİ)
- **Soru:** 10.12 tamper 12:23 (tıkandı) X 200–1500 Hz titreşimi aynı G-code'un sağlam 16:12 baskısının baştan sona
  1.5–1.8 katıydı; 29.11 Outer'da da 1.6 kat (K98). Kafada sensörlü tüm aynı-G-code çiftlerinde tekrar ediyor mu?
- **Yöntem (hesaptan önce sabit):** çift başına katman medyanı hx oranı (arızalı / sağlam), Z 0.2'den arıza Z − 0.4
  mm'ye ve arızadan 60 s öncesine kadar; özet = medyan oran. Hizalama aynı günde Z ile (z_offset/z_endstop aynı);
  Z ofseti değişen çiftlerde (08.12 SAVE_CONFIG, 29.11 Outer) basılan filamanla (pos_e, 25 mm kutu) — ilk denemede
  Z kutuları günler arası kayıyordu (RH sağlam-sağlam 0.35/2.99 çıktı), bu yüzden değiştirildi. Araç scratchpad
  `desen_test.py` (git dışı). Sensör montajı tüm çiftlerde aynı (eğim 1.8–2.8°).
- **Sonuç (arıza öncesi oran):** S11 f60 **1.91**, f70 0.86, f80 1.04, f50 1.11 (kontrolle, aynı akşam); Outer 29.11
  **1.59**; RH 07.12 #3 0.93 (#4 ile), 1.10 (08.12 #6 ile); Tamper 12:23 **1.63–1.66**. → 7 arızalı baskının 3'ü
  yüksek, 4'ü değil. **Taban:** aynı gün sağlam bölümler ±%15 içinde (S11 f70/f80/f50 ↔ kontrol), ama aynı G-code'un
  iki sağlam baskısı farklı günlerde 1.49 kat (RH 07.12 #4 ↔ 08.12 #6). → **Arıza öncüsü olarak REDDEDİLDİ**
  (yarıdan azında var, günler arası sağlam yayılımı aynı büyüklükte).
- **Kalan aday (doğrulanmadı):** yüksek olduğu üç durumda referans, araya kafada bakım/temizlik girdikten sonraki
  baskı (Tamper 12:23 → temizlik → 16:12; Outer 12:12 → temizlik → 14:46; S11 f60 kontrolden SONRA yükselmiş, f60'taki
  akış arızasından sonra f70 normal). Yüksek olmayan RH #3, #2'deki "çıkmadı" müdahalesinden hemen sonra basıldı. Yani
  titreşim seviyesi arızadan çok **kafanın mekanik durumunu** (gevşek bir parça, nozzle/hotend sıkılığı; K96'nın
  "termal döngüyle gevşeyen nozzle" hipoteziyle uyumlu) gösteriyor olabilir; bakım onu sıfırlıyor. Sınamak için bakım
  kaydı (ne zaman ne sıkıldı/temizlendi) ve sabit bir "parmak izi" hareketi gerekir: deney20'nin pasif bloğu (3 kare +
  40 zikzak, K100) bakımdan önce ve sonra koşulabilir. Kural değil, tek başına alarm değil.
- **Ek (11.12, kullanıcı):** 10.12'de hotend'e dokundu, vidalarıyla oynadı, **sensöre de doğrudan dokundu** (hangi
  baskılar arasında belli değil). → Tamper 12:23 ↔ 16:12 farkı kafanın durumu kadar **sensör bağlantısı** da olabilir:
  200–1500 Hz genliği bağlantının sıkılığına doğrudan bağlı (gevşek ivmeölçer kendi montaj rezonansıyla bu bandı
  büyütür). Eğim 12:23 2.22° → 15:48 2.47° → 16:12 2.03° → 20:14 2.40° (yön −99…−106°); 0.2–0.45° değişim ~4–8 mg,
  sensörün oynadığını kanıtlamaya yetmez, sıkılığı da göstermez. Sonuç: bir dokunuşun iki yanındaki yüksek frekans
  genliği karşılaştırılamaz; "kafa durumu" adayı bu verilerle sensör montajından AYRILAMAZ. Bundan sonra: sensör
  braketi sıkı, testler (K100) bitene kadar dokunulmaz; dokunulursa not edilir ve deney20'nin pasif bloğu montaj
  denetimi olarak yeniden koşulur.
- **K100 eki (11.12):** X gerdirici döner düğme. deney20 L = düğme 2 tam tur gevşetme (ton ~%20 düşmezse +1 tur),
  diş atlama denetimi Mainsail'de X'i uçtan uca 10 mm adımlarla yürütmek (tıklama = 1 tur geri), N2 = aynı tur sayısı
  geri, kalem işaretine. Her iki testte: sensör braketi başta bir kez sıkılır, testler bitene kadar kafaya ve sensöre
  dokunulmaz (K101 eki).

## K102 — Arıza sınıflandırıcısı: yavaş başlayan arızada referans arızanın içine düşüyordu (2026-12-11, HATA DÜZELTMESİ, MODEL DIŞI)
- **Olay:** 10.12 15:48 tamper (akmadı, B) canlı raporu "kategori –": "reference: 170 s before the event, missing
  power +4.95 W (daily wander)". Sapma 16:03:05'te başladı, alarm 16:06:20'de onaylandı (195 s eşik altında birikti).
- **Kök neden:** `find_onset` başlangıcı onaydan en fazla 120 s geriye arıyordu ve "önceki seviye"yi onaydan 60 s
  önce biten pencereden alıyordu; ikisi de arızanın içindeydi → başlangıç = onay anı, referans = arızalı bölüm,
  sapma ≈ 0 → "–". Alarm ve duraklatma etkilenmedi (sınıflandırıcı yalnız tanı).
- **Düzeltme:** `ONSET_LOOKBACK` = 300 s geriye arama; önceki seviye aranan aralığın ÖNCESİNDEN (onay − 300 − 180 …
  onay − 300). Canlı tampon 600 s: +60 s raporunda referans 60–240 s, +180 s raporunda 120 s (≥ REF_MIN 30 s) kalır.
- **Test (canlı sınıflandırmanın taklidi, 600 s tampon, +60/+180 s; etiketli 48 arıza logu, yeniden oynatmanın GUC
  onayları; araç scratchpad `onset_test.py`):** +60 s isabet 22 → 25, yanlış 7 → 5, "–" 3 → 2; +180 s isabet 24 → 25,
  "–" 9 → 7. Kötüleşen: 07.12 #2 "çıkmadı" (+180 s "–" → C; başlangıç ısınmaya uzanıyor, ikisi de yanlış) ve 10.12
  12:23'ün ilk raporu ("büyük olasılıkla B" → "büyük olasılıkla C", ikinci adayda B; sonraki raporlar B). 15:48 gerçek
  onay anlarında: dört raporun dördü "–" → B (referans +4.95 → +3.42 W).
- Sınır: 300 s'den uzun sürünen arızada aynı hata kalır.
