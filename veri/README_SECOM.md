# SECOM veri seti — bu klasördeki dosyalar

Kaynak: UCI Machine Learning Repository, SECOM (id=179), lisans CC BY 4.0.
https://archive.ics.uci.edu/dataset/179/secom

## Dosyalar
- `secom_fixed_time.csv`  → KULLANILACAK DOSYA. 1567 satır × 592 sütun:
    `Time` (ISO, YYYY-MM-DD HH:MM:SS, kronolojik sıralı), `0`…`589` (590 anonim sensör özniteliği), `Pass/Fail` (-1 = geçti, 1 = kaldı).
- `uci-secom.csv`         → Kaggle/GitHub'daki yaygın kopya (ham). Zaman sütununda gün/ay hatası var (aşağıya bak).

## Doğrulanan özellikler (UCI tanımıyla birebir uyumlu)
- 1567 örnek, 590 öznitelik
- 104 hatalı (1), 1463 sağlam (-1) → hata oranı %6,64
- 41.951 eksik hücre (%4,54); 28 sütunda eksiklik >%50; 116 sütun sabit değerli
- Zaman aralığı: 19.07.2008 11:55 → 17.10.2008 06:07

## Zaman sütunu düzeltmesi
Orijinal etiket dosyasında tarihler gg/aa/yyyy biçimindedir. Yaygın CSV kopyası üretilirken
gün ≤ 12 olan 604 kayıt aa/gg olarak yorumlanmış (ör. 02/08/2008 → 8 Şubat). Düzeltme kuralı:
ayrıştırılan "gün" alanı ≤ 12 ise gün ve ay yer değiştirilir. Düzeltme sonrası tüm kayıtlar
Temmuz–Ekim 2008 içinde ve artan sırada olup UCI/literatürle uyumludur.

Python ile yeniden üretmek için:
    import pandas as pd
    df = pd.read_csv("uci-secom.csv")
    t = pd.to_datetime(df["Time"], format="%Y-%m-%d %H:%M:%S")
    M, D = t.dt.month, t.dt.day
    swap = D <= 12
    df["Time"] = pd.to_datetime(dict(year=t.dt.year, month=M.where(~swap, D),
                 day=D.where(~swap, M), hour=t.dt.hour, minute=t.dt.minute, second=t.dt.second))
    assert df["Time"].is_monotonic_increasing
