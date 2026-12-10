# GT-003 — PCB Tasarımı: Tasarım Notu

**Kart:** 28v-buck-5v (Kart 2) · **Rev:** A · **Tarih:** 04–10.12.2026
**Girdi:** GT-002 şematiği (`GT-002_tasarim_notu.md`), GT-001 termal ve simülasyon sonuçları
**Çıktılar:** `hardware/28v-buck-5v/28v-buck-5v.kicad_pcb` · `gerber/` (11 Gerber + PTH/NPTH drill + job) · `production/28v-buck-5v-gerber.zip` · `docs/GT-003_DRC.rpt`

---

## 1. Sonuç
- **DRC:** 0 hata · 0 uyarı · 0 bağlantısız · **şematik parity 0** · 1 gerekçeli muafiyet (§7)
- JLCPCB görüntüleyicisi: "4 layer board, 26 × 35 mm" olarak algılandı. Montaj delikleri NPTH, arka yüz yazıları düz okunuyor.
- Kart üretilmedi (müfredat kararı).

## 2. Footprint doğrulama
| Parça | Kaynak | Doğrulama / değişiklik |
|---|---|---|
| U1 LT8641HUDC | Ultra Librarian | Dosya adı `05-08-1956` = datasheet paket çizim no ✅. 3 IPC varyantından **`-L`** seçildi: datasheet'in önerdiği ped düzeniyle birebir (dış 3.50 / 4.50, iç 2.10 / 3.10, ped boyu 0.70 mm). Orta SW pedleri (21, 22) UL'nin tolerans dahil değerlerinden **datasheet nominaline** küçültüldü: 0.22 × 0.40 / 0.22 × 0.356 mm. 5 ve 12 numaralı pinler yok, 20 ped. |
| L1 XGL6060-153 | KiCad `L_Coilcraft_XAL6060` | XGL6060 önerilen land pattern ile karşılaştırıldı ✅ |
| J1, J2 | KiCad Molex Micro-Fit 3.0 dik açılı THT | KiCad 10'da 3D model yok → Molex STEP, Rotation X 90 / Z 180 + offset ile hizalandı |
| H1, H2 | `MountingHole_3.2mm_M3` (NPTH) | Şematiğe `Mechanical:MountingHole` olarak eklendi (Exclude from BOM). `_Pad` varyantı seçilirse F8 deliği kaplamalı pede çevirir (yaşandı, düzeltildi). |

Ders: İndirilen footprint'e körü körüne güvenilmez. Paket çizim numarası, ped ölçüleri, eksik pinler ve pin 1 tek tek kontrol edilir.

## 3. Stackup ve kurallar
| Katman | Kullanım |
|---|---|
| F.Cu | Parçalar, sıcak döngü / SW / VOUT bakırı, sinyaller, GND dökümü |
| In1.Cu | **Kesintisiz GND (hiç bölünmez)** |
| In2.Cu | VIN adası + VOUT adası + GND |
| B.Cu | GND + birkaç yavaş sinyal (INTVCC, SYNC, TR/SS) |

- **4 katman gerekçesi:** Silent Switcher'ın EMI performansı, sıcak döngünün hemen altında kesintisiz bir GND düzlemine dayanıyor. Ayrıca GT-001'deki θJA ≈ 40 °C/W varsayımı çok katmanlı termal yayılım gerektiriyor.
- 1.6 mm, L1–L2 prepreg **0.1 mm** (düzlem döngüye yakın), **4 × 1 oz** (iç katman 1 oz termal için).
- Kurallar: iz/aralık 0.15 · via 0.6/0.3 · min. delik 0.3 · kenar 0.3 mm · net class clearance 0.2 · silkscreen min. yazı 0.8 mm.

## 4. Mekanik
- **35 × 26 mm** (G13 ≤ 35 × 25 hedefi **1 mm aşıldı**, iki M3 delik için).
- **Montaj:** 2 × M3, **çapraz** (H1 sol üst, H2 sağ alt). Alt kenarda iki delik reddedildi: Konnektörlerin olduğu üst kenar serbest kalıp bir menteşe ekseni etrafında esniyordu.
- Delikler **yalıtılmış (NPTH)**. Şasi–GND bağlantısı tek noktada yapılması gereken bir sistem kararı. Stitching via'ları delik merkezinden ≥ 4 mm uzakta (rondela ~3.5 mm yarıçap).
- **Konnektörler:** Micro-Fit 3.0 (pozitif kilit, titreşim; ~5 A/pin). Dik açılı: Kablo pinlerin karşı yüzünden girer, açık yüz kart kenarında.
- **Pin kuralı:** Pin 1 = güç, ortada GND, sinyal sonda. Layout kolaylığı için J2'yi ters çevirmek reddedildi (kazanç ~4 mV; arayüz tutarlılığı daha değerli).
- J1, L1'in SW pedinden **9.5 mm** uzakta (giriş kablosu bir anten).

## 5. Yerleşim
- Güç akışı J1 → U1 → L1 → C4–C7 → J2. Referans: datasheet'teki "Recommended PCB Layout".
- **C1 / C2** VIN–GND pin çiftlerinin dibinde, **ayna simetrik**. **C3** U1'in sağında. U1'in **üstü sessiz sinyallere** ayrıldı.
- FB grubu (R1, R2, C8) + R7 U1'in hemen üstünde, FB pedleri U1'e bakıyor. Sinyal kolonu (R8 → R3) pin sırasıyla (17 → 14).
- Routing yerleşim hatalarını gösterdi (C8 pin 19'u kapatıyordu, C1 BST koridorunu daraltıyordu). İki taraf arasında birkaç tur gidip gelindi.

## 6. Routing
| Yol | Yöntem | Gerekçe |
|---|---|---|
| **Sıcak döngüler** | F.Cu zone (Solid), pin 5/12 boşlukları kullanılarak genişletildi | Alan ~1.5–2 mm² → ~1 nH → 0.4 A/ns'de ~0.4 V sıçrama. Büyük döngü: SW çınlaması, 65 V abs max'a karşı 50 V girişte sadece 15 V pay, RE102 ışınımı |
| **SW** | Küçük zone: orta pedler → paket altında sütun → pin 8/9 → L1. Via yok | dV/dt → elektrik alanı anteni. "Akımı taşıyacak kadar geniş, alanı minimum" |
| **VOUT** | F.Cu zone L1 → Cout + In2 VOUT adası. L1'de 4 via + her Cout'ta 1 | 0.3 mm via ≈ 1 A → 2 A × 2 pay = 4 |
| **FB** | F.Cu, via'sız, U1'in hemen üstünde | En hassas düğüm (0.81 V referansla karşılaştırılıyor) |
| **VOUT algılama** | **Kelvin**: C4 pedinden, sessiz bölgeden R1/C8'e | Regülasyon noktası filtrelenmiş Cout. J2'de algılama reddedildi (~4 mV kazanç; uzun hassas iz + döngüye bakır girer) |
| **BST / INTVCC** | Kısa, via'sız, FB'den uzak | BST, SW ile birlikte 0 ↔ 55 V salınır |
| **BIAS** | R1'in VOUT pedine | 5 mA × 60 mΩ = 0.3 mV, ihmal |
| **SYNC, TR/SS, R8 → INTVCC** | B.Cu | Kelvin iziyle kesişiyor. DC seviyeler, via bedelsiz |
| **PG** | Via → In2 → J2 pin 3 (THT) | F.Cu ve B.Cu dolu. In2'de GND bölgesinden geçti, VIN adası bölünmedi |

**Komşu pin aralıkları:** Sıcak döngü zone'ları ile EN (pin 14) ve SW (pin 9) arasında 0.21 mm (paketin kendi 0.25 mm aralığına yakın). IPC-2221 (31–50 V): çıplak dış katman 0.6 mm, kaplamalı 0.13 mm → **conformal coating önerilir**.

## 7. Zone'lar, via'lar, stitching
- İç katman zone'ları: clearance 0.3 (IPC iç katman 31–50 V min. 0.1), **Reliefs for PTH** (THT lehimi), remove islands. Öncelik: VIN, VOUT, SW > GND.
- In2: VIN adası (J1 → L1'in solundan → U1 altı) · VOUT adası (L1 → Cout → J2) · aradaki GND şeridi ≥ 1.1 mm.
- **Via kuralları:** Kondansatör ile U1 arasına ya da kondansatörün iki pedi arasına konmaz. Pedin U1'den uzak tarafına konur, sinyal koridorlarını kapatmaz. Via-in-pad yok (lehim kılcallıkla deliğe akar).
- **Stitching:** Kart kenarı boyunca ~3 mm aralık (λ/20: 1 GHz harmonik → 7.5 mm), konnektör gövdelerinin altından da devam ediyor.
- **Muafiyet:** J2 pin 2 (GND) In2'de VOUT bölgesinin içinde, tek thermal kol. In1 ve B.Cu'da tam GND bağlantılı olduğu için kabul edildi.

## 8. Silkscreen
- Footprint'lerdeki `${REFERENCE}` metinleri F.Silkscreen'e geçmişti (her referans iki kez basılacaktı) → F.Fab'a taşındı.
- Referanslar 1.0 mm (kalabalık yerlerde 0.8), kalınlık 0.15. C11, J2, H1 ve H2'nin referansları gizli (yer yok ya da gereksiz). Montaj F.Fab çizimi ve pick-and-place dosyasıyla yapılır.
- **Arka yüz:** Her THT pinin yanında etiket + bilgi bloğu ("28V-BUCK-5V Rev A", J1/J2 pin satırları).

## 9. Gereksinim kontrolü (GT-003 kapsamı)
| # | Gereksinim | Durum |
|---|---|---|
| G9 | Termal | θJA ≈ 40 °C/W varsayımı için 4 katman, 1 oz iç katmanlar, GND dökümü ve stitching sağlandı. **Ölçülmedi.** |
| G11 | PG arayüzü | Open-drain J2 pin 3'te, pull-up önerisi README'de ✅ |
| G13 | ≤ 35 × 25 mm | ⚠️ **35 × 26 mm**, iki M3 delik için 1 mm aşım (gerekçeli) |

## 10. Sınırlamalar
- Üretilmedi. Termal ve EMI performansı yalnızca kurallarla ve hesapla destekleniyor.
- Komşu pin aralıkları (0.21 mm, 50 V) için conformal coating önerilir.
- Spread spectrum taramasının tepesi osilatör toleransıyla AM bandı kenarına yaklaşabilir (GT-002).
- İki montaj deliği, yüksek titreşimde konnektör tarafı için ek destek (kasada kart kılavuzu) gerektirebilir.

## 11. Dersler
- Zone ↔ iz: Zone bir sınırdır, KiCad doldurur ve her değişiklikte yeniden doldurulması gerekir. İz kesin genişliktedir.
- SMD pedler sadece F.Cu'da. B.Cu'da altlarından geçilebilir. Engel olan sadece ped ve via.
- Via'nın dezavantajları (parazitik L/C, stub, dönüş yolu, düzlemde delik) yüksek hız ve RF için önemli, DC sinyaller için değil.
- F8, PCB'deki footprint'leri şematiktekiyle değiştirir: PCB'ye elle bağlanan 3D modeller ve delik tipleri kontrol edilmeli.
- DRC uyarıları ya düzeltilir ya da gerekçesiyle muaf tutulur. Listede açıklamasız hiçbir şey kalmaz.
