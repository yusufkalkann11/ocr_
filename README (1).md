# PDF Invoice OCR & FSC Certificate Validator

Staj dönemimde çalıştığım firmada geliştirilen bu proje; PDF faturalarından otomatik veri çıkarma ve FSC sertifika doğrulama işlemlerini otomatize ediyor.

> ⚠️ Proje firmaya aittir, izin alınarak paylaşılmaktadır. Hassas bilgiler (API anahtarları, bucket bilgileri, PowerBI URL vb.) kaldırılmıştır. Bu nedenle kodun tam çalışır hali paylaşılamamaktadır.

## Nasıl Çalışır?

1. Google Cloud Storage'daki PDF faturalar taranır
2. Gemini AI ile fatura bilgileri JSON olarak çıkarılır
3. FSC sertifika numaraları Selenium ile PowerBI üzerinden doğrulanır
4. Sonuçlar `.xlsx` olarak kaydedilir

## Kullanılan Teknolojiler

`Google Gemini API` · `Google Cloud Storage` · `Selenium` · `BeautifulSoup4` · `Pandas`
