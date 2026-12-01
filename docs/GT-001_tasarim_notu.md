# GT-001 — Tasarım Notu: 28v-buck-5v

> Kart 2 · Seviye 1 (Güç ve Koruma) · GT-001 (simülasyon + hesap) · 30.11 – 01.12.2026
> Kapsam: IC seçimi, el hesabı, LTspice doğrulama (A1–A6), termal analiz.
> Ayrıntılı hesap: `GT-001_el_hesabi.md` · IC karşılaştırması: `GT-001_ic_secimi.md` · Simülasyon dosyaları: `sim/`

## 1. Özet
28 V uçak/araç DC barasından (MIL-STD-704F normal zarf) 5.0 V / 2 A üreten senkron buck. **ADI LT8641 (J/H sınıfı)**, 400 kHz, akım modu, iç kompanzasyon. Tüm gereksinimler simülasyon ve/veya hesapla doğrulandı. Kart üretilmedi; sonuçlar simülasyon ve datasheet verilerine dayanır.

## 2. Gereksinimler (son hali)
| # | Gereksinim | Değer | Revizyon |
|---|---|---|---|
| G1 | Giriş, tam performans | 18 … 32 V sürekli | |
| G2 | Giriş geçici | 50 V / 50 ms → hasarsız ve regülasyonda; IC VIN max ≥ 60 V | |
| G3 | UVLO | Açılma ≈ 16.5 V, kapanma ≈ 15 V | |
| G4 | Çıkış gerilimi | 5.0 V ± %4 (en kötü durum) | ±%2 → ±%4 (30.11) |
| G5 | Çıkış akımı | 0 … 2 A | |
| G6 | Ripple | ≤ 30 mVpp | |
| G7 | Yük basamağı | 0.2 ↔ 2 A, 1 A/µs: ≤ ±250 mV (±%5), toparlanma ≤ 200 µs | ±%3 → ±%5 (01.12) |
| G8 | Verim | ≥ %88 @ 28 V, 2 A | |
| G9 | Sıcaklık | −40 … +85 °C ortam; IC Tj ≤ 125 °C; parçalar anmanın ≥ 15 °C altında | |
| G10 | fsw | 400 kHz … 2.2 MHz, gerekçeli; t_on,min @ 50 V | |
| G11 | Koruma / arayüz | Soft-start, PG, kısa devrede hasarsız | |
| G12 | Parça sınıfı | Tj −40 … +125 °C veya üstü | |
| G13 | Kart | ≤ 35 × 25 mm | GT-003'e devredildi |

## 3. Gereksinim – Doğrulama Matrisi
| # | Yöntem | Sonuç | Pay | Durum |
|---|---|---|---|---|
| G1 | A2 (18/28/32/50 V tarama) | V_OUT 5.0224–5.0229 V (Δ 0.49 mV) | — | ✅ |
| G2 | A2 (50 V kararlı) + A4 (28 ↔ 50 V basamak, 10 µs kenar) | Sapma +7.9 / −8.2 mV; 50 V'ta 5.0229 V | ~25× (±200 mV bandına göre) | ✅ |
| G3 | El hesabı + A5 (1 V/ms rampa) | Açılma 16.47 V, kapanma 14.82 V, hist. 1.65 V | Eşik toleransı ±%6 → 15.4–17.3 V, G1 (18 V) etkilenmez | ✅ |
| G4 | WCA (V_REF + %1 direnç) + A1/A2 | Nominal 5.025 V; WCA 4.82–5.19 V | ±%3.7 < ±%4 | ✅ |
| G5 | IC seçimi | LT8641 3.5 A sürekli | %75 | ✅ |
| G6 | El hesabı + A1/A2 | 2.0–2.7 mVpp (ideal C); gerçekçi Cout ile ≈ 3–4 mVpp | ~8× | ✅ |
| G7 | A3 (gerçekçi L/Cout modeli) | −158 / +146 mV, çınlama yok, toparlanma ≈ 130 / 150 µs | 92 / 104 mV | ✅ |
| G8 | A1 + gerçekçi bobin kaybı | ≈ %95 | ~7 puan | ✅ |
| G9 | Termal hesap (bölüm 6) | IC Tj 104–109 °C (J/H: 150 °C); L1 ~91 °C; C'ler ~86–87 °C | ≥ 38 °C | ✅ (θJA PCB'ye bağlı → GT-003) |
| G10 | IC seçimi (t_on @ 50 V) | 400 kHz, t_on 250 ns = 5 × t_on,min | 5× | ✅ |
| G11 | A1/A5 (soft-start, PG) + A6 (kısa devre) | SS 3.23 ms (10–90 %); PG ~%92'de yükselir, UVLO'da V_OUT'tan önce düşer; kısa devre tepe 5.46 A, sürekli 4.30 A, Tj ≈ 127–130 °C | J/H ile ~20 °C | ✅ |
| G12 | Parça seçimi | IC J/H (150 °C), L1 165 °C, C'ler X7R (125 °C) | — | ✅ |
| G13 | — | GT-003 (PCB) | — | ⏳ |

## 4. Ana kararlar
| Konu | Karar | Gerekçe | Reddedilen |
|---|---|---|---|
| IC | LT8641 | 3.5 A (%75 pay), 65 V VIN, LTspice modeli | LMR38020: akım payı 0, model yok |
| IC sıcaklık sınıfı | **J/H (−40 … 150 °C)** | Kısa devrede Tj ≈ 130 °C; E/I (125 °C) aşılıyor | E/I |
| fsw | 400 kHz | AM bandı (530–1700 kHz) altı; 50 V'ta t_on,min payı | ≥ 2 MHz: 50 V'ta t_on,min ihlali |
| Çalışma modu | Burst Mode kapalı (Sync/Mode boşta, sabit frekans) | Burst'te yük bırakmada IC uyuyor → 455 mV sapma | Burst Mode |
| Cff | 47 pF | Döngüyü hızlandırır; 22p'ye göre ~50 mV daha az sapma, çınlama yok | 68p: faz payı riski |
| L1 | Coilcraft XGL6060-153 (15 µH) | DCR 31.1 mΩ max, I_rms 7.8 A, 80 V, düşük kayıp | XAL6060-153: daha yüksek DCR, 60 V |
| Cout | 4 × Taiyo Yuden MBAST32MSB7226KPNA18 (22 µF, 25 V, X7R, 1210) | Etkin 70.4 µF @ 5 V; ESR 0.75 mΩ toplam; 125 °C | 47 µF X5R adaylar (85 °C → G9 ❌), 1812 (çatlama), polimer (ESR) |
| UVLO histerezisi | V_OUT → EN 10 MΩ | Pin histerezisi tek başına 45 mV | G3'ü gevşetmek; PG → EN |
| G4 | ±%2 → ±%4 | V_REF sıcaklıkta tek başına −%2.5/+%1.5 | Harici referans + op-amp (aşırı) |
| G7 | ±%3 → ±%5 | Gerçekçi modelle 158 mV; 400 kHz iç kompanzasyonda ±%3 iddialı | 5. Cout, Cff 68p, fsw ↑ |

## 5. Simülasyon özeti
Tüm koşular LT8641 test fixture'ından türetildi. A3 koşu 7'den itibaren **gerçekçi model**: L1 15 µH + 31.1 mΩ, Cout 4 × (17.6 µF + 3 mΩ), Cff 47 pF, Burst kapalı.

| Senaryo | Dosya | Kurulum | Sonuç |
|---|---|---|---|
| A1 | `A1_28V_2A.asc` | 28 V, 2 A kararlı hal | 5.0227 V, 2.38 mVpp, %96.7 (ideal L/C) |
| A2 | `A2_Vin_sweep.asc` | 18/28/32/50 V | Hat regülasyonu 0.49 mV; verim tepe 32 V'ta |
| A3 | `A3_load_step.asc` | 0.2 ↔ 2 A, 1 A/µs, 7 koşu | Burst kapalı + Cff 47p + gerçekçi model: −158 / +146 mV |
| A4 | `A4_line_step.asc` | 28 → 50 → 28 V, 10 µs kenar | ±8 mV |
| A5 | `A5_uvlo_startup.asc` | 12 ↔ 20 V, 1 V/ms | 16.47 / 14.82 V, SS 3.23 ms, PG doğru |
| A6 | `A6_short.asc` | 6 ms'de 10 mΩ kısa devre | Tepe 5.46 A, sürekli 4.30 A, V_OUT 43 mV |

**Yöntem notları:**
- A4'te 50 ms tutma 4 ms'ye sıkıştırıldı: döngü ~200 µs'de oturuyor, 50 V kararlı hal A2'de kanıtlı; 50 ms'nin sorusu (ısınma/stres) termal analizin konusu.
- A5'te Von, V_OUT = 0.1 V ile ölçüldüğünden ~0.17 V yüksek okunur (başlatma gecikmesi × rampa); gerçek eşik ≈ 16.3 V.
- Kısa devrede LT8641 hiccup yapmaz; akım sınırı + frekans düşürme ile sürekli ~4.3 A taşır → arıza termal analizi bölüm 6'da.

## 6. Termal analiz (Ta = 85 °C, en kötü durum)
| Parça | Kayıp / sıcaklık | Sınır | Pay |
|---|---|---|---|
| LT8641 (J/H), 32 V / 2 A | ≈ 0.48 W → Tj ≈ 104 °C (θJA 40) / 109 °C (50 °C/W) | 150 °C (G9: 125 °C) | 41–46 °C (16–21 °C) |
| LT8641 (J/H), kısa devre | Alt FET 4.3² × 0.055 ≈ 1.02 W (+ iç kayıplar) → Tj ≈ 127–130 °C | 150 °C | ~20 °C |
| L1 XGL6060-153 | DCR @ 95 °C = 31.1 × (1 + 0.00393 × 70) ≈ 39.7 mΩ → DC 0.16 W + çekirdek ~0.08 W ≈ 0.24 W → ~+6 °C (MAG Pro: ~26 °C/W) → ~91 °C | 165 °C | ~74 °C |
| L1 doyma | Normal tepe 2.38 A; I_sat 5.8 A (25 °C, typ, %30 düşüş); 85 °C'de %20 düşüş varsayımıyla ~4.6 A | — | ~2× (kısa devrede yumuşak doyma, akımı IC sınırlar) |
| L1 kısa devre ısınması | 40 × (4.3 / 7.8)² ≈ 12 °C | — | ✅ |
| Cout X7R | ~86 °C | 125 °C | ~39 °C |
| Cin X7R 100 V | ~87 °C | 125 °C | ~38 °C |

## 7. Bilinen sınırlamalar ve sonraki adımlara devredilenler
**Sınırlamalar**
- Kart üretilmedi; doğrulama simülasyon + hesaptır ("not yet fabricated").
- LT8641 makro modeli üretici modelidir; sıcaklık ve parça toleransı simüle edilmedi (WCA elle yapıldı).
- Cout DC bias kaybı elle uygulandı (sabit 17.6 µF); gerilimle değişen dinamik model kullanılmadı.
- L1 I_sat'ın 85 °C değeri datasheet'ten okunmadı (%20 düşüş varsayımı).
- Cout parçası Industrial sınıf (AEC-Q200 değil); seri üretimde otomotiv/askeri karşılığı değerlendirilmeli.

**GT-002 (şematik) açıkları**
- **PG seviye uyumu:** pull-up V_OUT'a → PG = 5 V; okuyan lojik 3.3 V ise seviye dönüştürme / bölücü / pull-up'ı 3.3 V'a bağlama.
- SYNC/MODE kesin bağlantısı (boşta / spread spectrum / dış saat).
- Referans isimleri: sim fixture isimlerinden kayıttaki isimlendirmeye geçiş; PG pull-up INTVcc → V_OUT.
- LT8641 J/H sınıfı sembol ve sipariş numarası.

**GT-003 (PCB) gereksinimleri**
- θJA ≈ 40 °C/W varsayımı: thermal pad altına via dizisi + yeterli bakır alanı (termal sonuçlar buna bağlı).
- Sıcak döngü (Cin – VIN – GND) en kısa; 0603 Cin'ler VIN1/VIN2 pinlerinin dibinde.
- G13: ≤ 35 × 25 mm.
