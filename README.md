# People Analytics Dashboard

HTML, CSS ve JavaScript ile hazırlanmış Türkçe İK analitik uygulaması. Sentetik örnek verilerle başlayın veya kendi CSV dosyanızı içe aktarın.

## Canlı uygulama

[GitHub Pages üzerinde aç](https://nis35nisa.github.io/people-analytics-dashboard/)

## Özellikler

- Yıllık ve departman bazlı çalışan devir hızı
- Aylık devir trendi, kıdem ve ücret dağılımları
- Memnuniyet ve fazla mesai kırılımları
- Çalışan ekleme, düzenleme, silme ve arama
- CSV içe ve dışa aktarma
- Şirket adı ve yıllık devir hedefi ayarları
- Markdown yönetici raporu ve departman CSV çıktısı
- Tarayıcıda yerel kayıt ve mobil uyumlu arayüz

## Çalıştırma

`index.html` dosyasını tarayıcıda açın. Kurulum ve harici grafik kütüphanesi gerekmez. Yerel kayıt tarayıcı ayarlarına bağlıdır. GitHub Pages üzerinden açıldığında da veriler kullanıcının tarayıcısında kalır.

## CSV biçimi

```csv
id,departman,ise_giris,ayrilis,aylik_ucret,memnuniyet,fazla_mesai
C001,Satış,2024-01-15,,45000,4,0
```

Tarihler YYYY-MM-DD biçimindedir. Ayrılış tarihi çalışanın aktif olmadığı ilk gündür. Ayrılmamış çalışanlarda alan boş bırakılır. Memnuniyet 1–5, fazla mesai 0 veya 1 olmalıdır. İçe aktarma mevcut kayıtların tamamını değiştirir.

## Yöntem

Devir hızı = dönem içinde ayrılan çalışan sayısı / ((dönem başı çalışan + dönem sonu çalışan) / 2) × 100. Payda sıfırsa oran hesaplanmaz. Ortalama çalışan sayısı iki uç noktadan tahmin edilir. Departman ve diğer çalışan özellikleri tarih boyunca sabit varsayılır.

Başlangıç verileri sentetiktir. Memnuniyet ve ayrılma ilişkileri nedensellik göstermez. Bu uygulama ortak şirket veritabanı veya kullanıcı erişim yönetimi içermez. Gerçek çalışan verileriyle kullanmadan önce kurumun veri koruma ve saklama gereksinimlerini değerlendirin.

## Geliştirici

Nisa Nur Bayburt · [GitHub](https://github.com/nis35nisa)
