# SECOM Dönem Projesi: Yüksek Boyutlu ve Dengesiz Üretim Verisinde Makine Öğrenmesi ile Hata Tahmini

Yazar: Büşra Yakacık
Danışman: Doç. Dr. Onur Uğurlu
Kurum: İzmir Bakırçay Üniversitesi, Lisansüstü Eğitim Enstitüsü, Yapay Zeka Mühendisliği (tezsiz yüksek lisans)

## İçerik

- `[BİLGİ EKSİK: defter dosyasının adı].ipynb`: Tüm analizleri içeren Kaggle defteri.
- `requirements.txt`: Kütüphane sürümleri.
- `README.md`: Bu dosya.

## Veri

Çalışmada UCI Machine Learning Repository'deki SECOM veri seti kullanılmıştır (McCann ve Johnston, 2008):
https://archive.ics.uci.edu/dataset/179/secom

Kullanılan dosya `secom_fixed_time.csv` (1567 satır, 592 sütun) olup yaygın CSV kopyasındaki gün/ay hatası
düzeltilmiş zaman sütununu içerir. Düzeltmenin ayrıntısı raporun Bölüm 3.2'sindedir.
[BİLGİ EKSİK: veri dosyasının depoya eklenip eklenmediği ve lisans bilgisi]

## Ortam

Kaggle Notebooks ortamında Python 3.13.15 ile çalıştırılmıştır. Kütüphane sürümleri `requirements.txt` dosyasındadır.

## Çalıştırma

Kaggle'da: defteri açın, veri dosyasını girdi olarak ekleyin ve "Run All" ile baştan sona çalıştırın.

Yerelde: `pip install -r requirements.txt` komutundan sonra defteri yukarıdan aşağıya sırayla çalıştırın.
Defterdeki veri yolunu kendi ortamınıza göre değiştirin.

Rastgelelik içeren tüm adımlarda (çapraz doğrulama, SMOTE, karşılıklı bilgi, rastgele orman, L1-lojistik) tohum 42 kullanılmıştır.

## Sonuçların doğrulanması

Defter baştan sona çalıştırıldığında aşağıdaki değerler elde edilmelidir.

| Kontrol | Değer |
|---|---|
| PR-AUC, 10×5 çapraz doğrulama: Dummy / lojistik / sınıf ağırlığı / SMOTE | 0,066 / 0,170 / 0,168 / 0,163 |
| Karar eşiği ayarı: MCC / F2 / duyarlılık | 0,143 / 0,300 / 0,442 |
| Eşiğin 0,02'de seçildiği kat sayısı | 32 / 50 |
| Zaman sıralı ayrım, PR-AUC: Dummy / lojistik / sınıf ağırlığı / SMOTE | 0,055 / 0,061 / 0,060 / 0,060 |
| Rastgele %70/%30 ayrım, lojistik PR-AUC | 0,149 ± 0,027 |
| Kuncheva indeksi, L1-lojistik, k = 80 | 0,608 ± 0,056 |
| Geniş ızgara, eşik ayarı duyarlılığı | 0,595 ± 0,152 |

## Lisans

[BİLGİ EKSİK: kod için lisans]

## Atıf

McCann, M. ve Johnston, A. (2008). SECOM [Veri seti]. UCI Machine Learning Repository.
