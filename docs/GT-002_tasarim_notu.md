# GT-002 — KiCad Şematik: Tasarım Notu

**Kart:** 28v-buck-5v (Kart 2) · **Rev:** A · **Tarih:** 02.12.2026
**Girdi:** GT-001 el hesabı, LTspice A1–A6, termal analiz (`GT-001_tasarim_notu.md`)
**Çıktılar:** `hardware/28v-buck-5v.kicad_sch` · `docs/GT-002_sematik.pdf` · `docs/GT-002_ERC.rpt` · sembol kütüphanesi `hardware/28v-buck-5v.kicad_sym`

---

## 1. Amaç
GT-001'de simülasyonla doğrulanan devreyi, son parça kararlarıyla KiCad şematiğine aktarmak. GT-001'den kalan açık arayüz kararlarını (PG seviyesi, SYNC/MODE) kapatmak ve şematiği ERC ile doğrulamak.

## 2. GT-001 → GT-002 farkları
LTspice A1 dosyası test fixture'ından türetildi. Şematikte A3–A6 ve GT-002'de alınan kararlar uygulandı.

| Blok | A1 (sim) | Şematik (son) | Gerekçe |
|---|---|---|---|
| Cff | 10 pF | **47 pF C0G** | A3: çınlama yok, en düşük sapma |
| Cout | 2 × 47 µF | **4 × 22 µF 25 V X7R 1210** | 47 µF / X7R / 1210 pratikte yok; X5R → G9 ❌ |
| SYNC/MODE | GND (Burst) | **INTVCC (spread spectrum)** | A3: Burst reddedildi; EMI (§3.2) |
| PG pull-up | 100 kΩ → INTVCC | **100 kΩ → VOUT, DNP** | Seviye uyumu (§3.1) |
| Giriş / yük | V1 / Rload | **J1 / J2** | Konnektörler |

## 3. Kararlar

### 3.1 PG seviye uyumu
**Sorun:** PG open-drain. Pull-up VOUT'a bağlanırsa PG'nin yüksek seviyesi 5 V olur. Bu seviye 3.3 V'luk bir MCU girişi için zararlıdır.

| Seçenek | Yüksek seviye | Back-powering | Parça | |
|---|---|---|---|---|
| Pull-up → 5 V | 5 V | var | 1 R | ❌ |
| Bölücü 18k / 33k | 3.24 V | azalır, kalır (~0.24 mA) | 2 R | — |
| BSS138 seviye çevirici | 3.3 V | yok | 1 FET + 2 R | gereksiz (PG tek yönlü) |
| **Pull-up alıcının lojik rayına** | alıcının rayı | **yok** | 1 R | ✅ |

**Karar:** PG konnektöre (J2 pin 3) **open-drain** olarak çıkar. Pull-up **alıcı kartta**, alıcının lojik rayına bağlanır. Kart üstündeki R7 (100 kΩ → VOUT) **DNP**. Sadece kartı tek başına test etmek için takılır.
**Gerekçe:** Alıcı kendi seviyesini belirler (1.8 / 3.3 / 5 V uyumlu). Kartlar arasında ray taşınmaz, back-powering yolu oluşmaz. Birden fazla kartın PG'si tek hatta bağlanabilir (wired-OR).

**Alıcı pull-up aralığı** (LT8641 Electrical Characteristics):
- **Alt sınır:** PG pull-down direnci en kötü 2 kΩ, V_IL = 1.0 V (3.3 V CMOS) → R_pu ≥ 2 kΩ × (3.3 − 1.0) / 1.0 = **4.6 kΩ**
- **Üst sınır:** PG sızıntısı ±40 nA → 25 MΩ. Pratikte MCU giriş sızıntısı (~1 µA → 1 MΩ) ve gürültü bağışıklığı belirleyici → **≤ 100 kΩ**
- **Öneri: 10 kΩ** (aralık 4.7 kΩ – 100 kΩ). 10 kΩ ile V_OL en kötü durumda 0.55 V, tipik 0.23 V.

### 3.2 SYNC/MODE → spread spectrum
| Bağlantı | Mod | |
|---|---|---|
| GND | Burst Mode | ❌ A3: yük bırakmada rampa |
| Boşta | Pulse-skipping | sim'de kullanıldı |
| **INTVCC** | **Spread spectrum** | ✅ |
| Dış saat | Senkron | TP1 ile denenebilir |

**Gerekçe:** MIL-STD-461 CE102 (iletimli emisyon). Sabit frekansta enerji harmoniklerde keskin tepeler yapar. Spread spectrum bu enerjiyi bir banda yayar, tepeleri düşürür ve giriş filtresini küçültür. Bedeli: ripple frekansı sabit değil.
**Datasheet:** Frekans +%22 taranır, modülasyon frekansı 2.5 kHz → 400 … 488 kHz. Tarama AM bandının başının (~530 kHz) ~42 kHz altında kalır ✅.
**Esneklik:** R8 = 0 Ω → INTVCC (takılı), R9 = 0 Ω → GND (**DNP**), TP1 = test pedi. Mod lehimle değiştirilebilir.

### 3.3 Pasif parça notları
- **C8 (Cff) ve C11 (TR/SS) C0G:** Zamanlama ve kararlılığı belirliyorlar. DC bias ve sıcaklıkla kaymamalılar.
- **C1 / C2 ayrı tutuldu:** VIN1–C1–GND1 ve VIN2–C2–GND2 ayna simetrik iki sıcak döngü oluşturur. Zıt akımlar manyetik alanları birbirini sönümler. Küçük paket (0603) → düşük ESL → hızlı kenarlarda düşük empedans. C3 (4.7 µF) 400 kHz ripple'ını karşılar.

## 4. Referans tablosu
| Ref | Değer | İşlev |
|---|---|---|
| U1 | LT8641HUDC#PBF | Regülatör (−40 … 150 °C) |
| L1 | Coilcraft XGL6060-153, 15 µH | Güç bobini |
| R1 / R2 | 1.02 MΩ / 196 kΩ %1 | FB bölücü (5.025 V) |
| R3 / R4 | 1.5 MΩ / 100 kΩ | EN/UV bölücü |
| R5 | 10 MΩ | UVLO histerezisi (VOUT → EN) |
| R6 | 110 kΩ %1 | RT (400 kHz) |
| R7 | 100 kΩ **DNP** | PG pull-up → VOUT |
| R8 / R9 | 0 Ω / 0 Ω **DNP** | SYNC/MODE → INTVCC / GND |
| C1, C2 | 1 µF 100 V X7R 0603 | VIN1 / VIN2 yüksek frekans |
| C3 | 4.7 µF 100 V X7R 1210 | Toplu giriş |
| C4–C7 | 22 µF 25 V X7R 1210 | Cout (etkin 70.4 µF) |
| C8 | 47 pF C0G | Cff |
| C9 | 100 nF | BST |
| C10 | 1 µF | INTVCC |
| C11 | 10 nF C0G | TR/SS (~4 ms) |
| J1 | 2 pin | VIN, GND |
| J2 | 3 pin | VOUT, GND, PG |
| TP1 | Test pedi | SYNC/MODE |

## 5. LT8641HUDC sembolü
KiCad kütüphanesinde LT864x bulunmadığı için sembol projeye özel kütüphanede (`28v-buck-5v.kicad_sym`) çizildi.
- **Paket:** 18-lead 3 × 4 mm QFN (UDC), top mark LGSN. 20 bağlantı (1–4, 6–11, 13–22).
- **Pin 5 ve 12 yok:** VIN komşuluğunda aralık (creepage) için çıkarılmış.
- **Pin 21, 22 = SW:** Ortadaki açık pedler anahtarlama düğümü, GND değil (bkz. §7).
- **Yerleşim işleve göre:** Sol: VIN1, VIN2, EN/UV, RT, SYNC/MODE, TR/SS · Sağ: SW, BST, BIAS, INTVCC, FB, PG · Alt: GND1, GND, GND2. Sembol mantıksaldır, fiziksel yerleşimi footprint belirler. Bağlayıcı olan tek şey numara ↔ isim eşleşmesi.
- **Elektriksel tipler:** VIN, BIAS, GND → power input · INTVCC, SW → power output · PG → **open collector** · EN/UV, FB, SYNC/MODE → input · BST, RT, TR/SS → passive.
- **SW pinleri:** Pin 8 görünür (power output). 9, 21, 22 aynı konumda, passive ve görünmez. Gerekçe: aynı nette iki power output ERC hatası verir. Görünmez power input pinleri kendi adlarındaki global nete gizlice bağlandığı için gizli kopyalar passive yapıldı.
- Symbol Checker: hata yok.

## 6. Doğrulama
- **ERC: 0 hata, 0 uyarı.** Göz ardı edilen 4 test KiCad'in varsayılanı: global label tek, dört bağlantı noktası, SPICE modeli, footprint filtresi.
- **PWR_FLAG:** VIN, GND, VOUT. Bu netler konnektörden ve bobinden beslendiği için ERC kaynağı göremiyor.
- **Elle net kontrolü (Net Navigator):** ERC topolojiyi doğrulamaz. Bu yüzden şu netler elle kontrol edildi:
  - EN = R3, R4, R5, U1.14 ✅
  - SYNC/MODE = TP1, R8, R9, U1.17 (TR/SS ve C11 yok) ✅
  - VIN = J1.1, C3, R3, U1.4, U1.13 ✅
  - VOUT = L1, R1, R5, R7, C4–C8, U1.1 (BIAS), J2.1 ✅

## 7. GT-003'e devredilenler
- **Footprint:** LT8641 UDC footprint'i ADI'den indirilecek ve datasheet'in Package Description çizimiyle doğrulanacak (ped ölçüleri, eksik pin 5/12, 21/22 SW pedleri, pin 1 işareti, 3D model). Diğer parçaların footprint'leri atanacak.
- ⚠️ **Termal yol düzeltmesi:** GT-001'deki "thermal pad altına GND via dizisi" varsayımı geçersiz. Ortadaki pedler **SW**. GND'ye via kısa devre yapar. SW bakırını büyütmek EMI'yi artırır. Isı GND1/GND2 pinleri ve bakır alanı üzerinden çıkarılacak. θJA ≈ 40 °C/W varsayımı yeniden değerlendirilecek.
- **Sıcak döngüler:** C1 ve C2 VIN1/GND1 ve VIN2/GND2 pinlerinin dibine, simetrik yerleşim.
- **G13:** Kart ≤ 35 × 25 mm.

## 8. Sınırlamalar
- Spread spectrum taramasının tepesi (488 kHz), osilatör toleransıyla AM bandı kenarına (~530 kHz) yaklaşabilir. Seri üretimde nominal frekans ~380 kHz'e çekilebilir.
- PG pull-up değeri alıcı tarafın sorumluluğunda. README'de belirtilecek:
  > *PG is open-drain. Add a pull-up to the host's logic rail (1.8–5 V) on the receiving side: 10 kΩ recommended (range 4.7 kΩ – 100 kΩ).*
- Kart üretilmedi. Tüm doğrulama simülasyon, hesap ve ERC ile yapıldı.
