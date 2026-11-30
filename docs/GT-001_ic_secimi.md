# GT-001 — IC Seçimi (28v-buck-5v)

**Tarih:** 30.11.2026 · **Karar:** **ADI LT8641** (65 V, 3.5 A senkron buck, Silent Switcher)

## Karşılaştırma

| Kriter | LT8641 | LMR38020 |
|---|---|---|
| VIN max (R2: ≥ 60 V) | 65 V ✅ | 80 V ✅ |
| Sürekli çıkış akımı | 3.5 A | 2 A |
| 2 A'e göre pay | **%75** ✅ | **%0** ❌ |
| t_on,min (en kötü) | 50 ns | 131 ns |
| fsw_max @ 50 V (t_on ≥ 1.5 × t_on,min) | 1.33 MHz | 509 kHz |
| t_on @ 50 V, 400 kHz | 250 ns → **5.0×** ✅ | 250 ns → 1.9× ✅ |
| Kompanzasyon | İç (slope comp RT'ye bağlı → min. L şartı) | İç |
| LTspice modeli | **Yerleşik** ✅ | **Yok** ❌ |

## fsw seçimi
- 50 V'ta D = 5 / 50 = 0.1 → t_on = D / fsw.
- Araç/uçak elektroniğinde fsw AM bandının (≈530–1700 kHz) dışında tutulur.
- AM üstü (≥ 2 MHz) iki IC için de 50 V'ta t_on,min'i ihlal ediyor → **fsw = 400 kHz** (AM altı).
- Sonuç: fsw iki aday arasında ayırt edici değil.

## Gerekçe
1. **Akım payı:** LMR38020 2 A'i tam sınırda veriyor; 85 °C ortam ve yük basamağında derating karşılanmıyor. LT8641 %75 pay bırakıyor (85 °C'de doğrulama termal hesapta).
2. **Simülasyon:** LT8641 LTspice'ta yerleşik; LMR38020 modeli yok → GT-001 (simülasyonla doğrulama) yapılamaz.
3. LMR38020'nin 80 V VIN max'ı avantaj, ama 50 V üstü Kart 3 (input-protection) kapsamında.

## Dersler
- Sistem gereksinimi (50 V geçici) LT8641'in 2 MHz yeteneğini kullanılmaz kılıyor — datasheet'in ilk sayfası senin çalışma noktanda geçerli olmayabilir.
- D, regülasyon gereken en yüksek girişle hesaplanır; IC VIN max dayanım sınırıdır, çalışma noktası değil.
- Slope compensation (subharmonik osilasyon) ≠ loop compensation (döngü kararlılığı).
