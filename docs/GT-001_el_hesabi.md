# GT-001 — El Hesabı (28v-buck-5v, LT8641)

**Tarih:** 30.11.2026 · Simülasyon öncesi tasarım değerleri. Hepsi GT-001 LTspice adımında doğrulanacak.
**Numaralandırma:** G1…G13 = gereksinimler, R/C/L = parçalar.

## Çalışma noktaları
| VIN | D = 5/VIN | Not |
|---|---|---|
| 18 V | 0.278 | G1 alt sınır, D_max |
| 28 V | 0.179 | Nominal |
| 32 V | 0.156 | G1 üst sınır |
| 50 V | 0.100 | G2 geçici, D_min, t_on kontrolü |

## 1. Frekans — RT
- fsw = **400 kHz** (AM bandı altı; 50 V'ta t_on = 250 ns ≥ 5 × t_on,min).
- Datasheet Table 1 (s. 15): **RT = 110 kΩ** (Eq. 3: 111.05 kΩ).

## 2. Bobin — L
- Eq. 6: L = (V_OUT + V_SW(BOT)) / f_SW = (5 + 0.15) / 0.4 = 12.875 µH → ripple @ 50 V %43.7 (hedef %30–40 dışı).
- **L = 15 µH** → ΔI_L @ 50 V = 0.75 A (%37.5), @ 28 V = 0.68 A (%34). I_L(PEAK) = 2.38 A.
- **Şartlar:** I_sat ≥ 3.5 A (85 °C) · I_rms ≥ 6 A (G11 kalıcı kısa devre; LT8641 doymuş bobini tolere ediyor, ısınma sınırlayıcı) · ekranlı.
- Akım sınırı (en kötü: min I_LIM 6.2 A, D = 0.28) → I_LIM ≈ 5.7 A → I_OUT(MAX) ≈ 5.3 A ≫ 2 A.

## 3. Çıkış gerilimi — FB bölücü
- V_OUT = 0.81 × (1 + R1/R2). **R1 = 1.02 MΩ, R2 = 196 kΩ** (%1) → nominal 5.025 V.
- WCA (V_REF 0.79–0.822 V tam sıcaklıkta, %1 direnç): **4.82 … 5.19 V (≈ ±%3.7)** → G4 ±%4 ✅. (G4 ±%2'den gevşetildi: referans tek başına −%2.5/+%1.5.)
- Faz ilerletme: VOUT → FB, 4.7–22 pF; başlangıç **10 pF**, sim'de ayarlanacak.
- Büyük direnç: bölücü akımı çıkışa yük gibi görünür → boşta akım düşük kalır.

## 4. UVLO — EN/UV
- Pin: yükselme 1.01 V (0.95–1.07), histerezis 45 mV. Bölücü tek başına → giriş histerezisi ≈ 0.74 V ❌ (G3: 1.5 V).
- Çözüm: **V_OUT → EN histerezis direnci (R_hys)**. Kart çalışınca 5 V'tan EN'e akım enjekte eder → kapanma eşiği aşağı kayar.
  - Açılma (V_OUT = 0): (V_ON − 1.01)/R3 = 1.01/R4 + 1.01/R_hys
  - Kapanma (V_OUT = 5 V): (V_OFF − 0.965)/R3 + (5 − 0.965)/R_hys = 0.965/R4
- **R3 = 1.5 MΩ, R4 = 100 kΩ, R_hys = 10 MΩ** → açılma **16.3 V**, kapanma **14.8 V**, histerezis **1.48 V** ✅
- Eşik toleransı (±%6) → açılma ≈ 15.4–17.3 V; G1 alt sınırı (18 V) her durumda çalışıyor.

## 5. Çıkış kondansatörü — Cout
- **2 × 47 µF, 1210, X7R** (datasheet tipik uygulaması 47 µF/1210). DC bias + sıcaklık sonrası etkin ≈ **50 µF** varsayıldı (seçilen MPN'in DC bias eğrisinden doğrulanacak).
- G6 ripple @ 50 V: ΔI_L / (8 · fsw · C) = 0.75 / (8 · 400k · 50µ) ≈ **4.7 mV** + ESR (~1.5 mΩ) ≈ 1.1 mV → **≈ 6 mVpp ≪ 30 mVpp** ✅
- G7 yük bırakma (2 → 0.2 A), bobin enerjisi sınırı: ΔV ≈ L · ΔI² / (2 · C · V_OUT) = 15µ · 1.8² / (2 · 50µ · 5) ≈ **97 mV < 150 mV** ✅ (kaba üst sınır; döngü bant genişliği iç kompanzasyonda bilinmiyor → **asıl doğrulama sim A3**).

## 6. Giriş kondansatörü — Cin
- RMS akım: I_OUT · √(D(1−D)) → 18 V'ta **0.90 A** (en kötü), 28 V'ta 0.77 A, 50 V'ta 0.60 A.
- **Yerleşim (datasheet s. 13, 17–18, Silent Switcher):** 2 × **1 µF 0603** (VIN1/GND1 ve VIN2/GND2, IC'ye en yakın) + 1 × **4.7 µF 1210**.
- Gerilim sınıfı **100 V X7R**: 50 V geçici + Kart 3 TVS kıstırma gerilimi (IC max 65 V altında) + DC bias payı.
- Giriş ripple (etkin ≈ 3.5 µF varsayımı): 18 V'ta ≈ 0.29 Vpp, 28 V'ta ≈ 0.21 Vpp.
- **Açık:** uzun giriş kablosunda yalnızca seramikle hot-plug çınlaması → sönümleme (elektrolitik/RC) Kart 3 ile birlikte değerlendirilecek.

## 7. Diğer pinler (datasheet önerileri)
| Pin | Değer | Not |
|---|---|---|
| BST | 0.1 µF | IC'ye en yakın |
| INTVCC | 1 µF | Düşük ESR seramik, yük bağlanmaz |
| BIAS | → V_OUT | 3.3–25 V çıkışlar için önerilen; verim ↑ |
| TR/SS | 10 nF | İç 1.9 µA → t_ss ≈ C · 0.8 V / 1.9 µA ≈ **4.2 ms** (türetilmiş, sim'de doğrulanacak) |
| PG | 100 kΩ pull-up → V_OUT | G11 durum çıkışı |
| SYNC/MODE | **Açık karar** | Burst / pulse-skip / spread spectrum — GT-002'de |

## 8. Kayıp, verim ve termal (kestirim)
Varsayımlar: R_DS(on) üst 105 mΩ, alt 55 mΩ (typ, 1 A); sıcakta ×1.5; anahtarlama geçişi ~5 ns (Silent Switcher); kapı/iç kayıp ~30 mW; bobin DCR ~20 mΩ + çekirdek ~50 mW (MPN seçilince güncellenecek).

| Durum | Üst FET | Alt FET | Anahtarlama | IC toplam | Bobin | Verim |
|---|---|---|---|---|---|---|
| 28 V, 2 A, 25 °C | 76 mW | 182 mW | 56 mW | **0.34 W** | 0.13 W | **≈ %95.5** |
| 32 V, 2 A, sıcak | 99 mW | 281 mW | 64 mW | **0.48 W** | 0.13 W | ≈ %94.3 |

- **G8 (≥ %88 @ 28 V):** ≈ %95 ✅ (geniş pay)
- **G9 (Ta = 85 °C, 32 V, 2 A):** Tj = 85 + 0.48 × θJA. Datasheet θJA = 40 °C/W (JEDEC kartı) → **104 °C**; küçük kartımız için kötümser 50 °C/W → **109 °C** ≤ 125 °C ✅ (~16 °C pay). Termal pad + GND düzlemi + termal via'lar GT-003'te.

## Simülasyona devredilenler (GT-001 adım 4)
- A3: G7 yük basamağı (döngü yanıtı), feedforward C değeri.
- A1/A2: G4, G6, G8 tüm VIN noktalarında.
- A4: 28 → 50 V basamak (G2).
- A5: soft-start süresi, UVLO açılma/kapanma (16.3 / 14.8 V).
