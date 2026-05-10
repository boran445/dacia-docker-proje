# Web Tasarım ve Docker Ödevi

## 1. Markdown Nedir?
Markdown, metinleri kolayca formatlamak için kullanılan bir dildir. Başlıklar, listeler ve kalın yazılar oluşturmak için kullanılır.

## 2. Nginx Güvenlik Ayarları
* **server_tokens off;**: Versiyon bilgisini gizleyerek saldırganların açık aramasını engeller.
* **X-Frame-Options**: Sitenin başka siteler içinde gizlice açılmasını (Clickjacking) engeller.

## 3. Çalıştırma
`docker-compose up -d` komutu ile sistem 8080 portunda çalışır.