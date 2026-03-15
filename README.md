# 🚌 Obilet Bilet Arama - Case Study

Bu proje, Obilet Business API'si kullanılarak geliştirilmiş, uçtan uca bir otobüs bileti arama ve listeleme (ASP.NET Core MVC) web uygulamasıdır. Geliştirme sürecinde Kurumsal Yazılım Mimarisi (Clean Code, SOLID, Separation of Concerns) standartlarına, esneklik (resilience) prensiplerine ve üst düzey kullanıcı deneyimine odaklanılmıştır.

## 🚀 Proje Özellikleri

- **Oturum Yönetimi (Session Management):** Uygulamaya giren her kullanıcı için arka planda otomatik olarak Obilet API'den `session-id` ve `device-id` alınır ve ASP.NET Core Session üzerinde güvenle saklanır.
- **Akıllı Lokasyon Arama:** Kullanıcılar "Nereden" ve "Nereye" alanlarında yazmaya başladığında, JavaScript ve MemoryCache kullanılarak veriler anlık (hızlı) filtrelenir.
- **Tarayıcı Hafızası (LocalStorage):** Kullanıcının yaptığı son arama kriterleri tarayıcıda tutulur, uygulama tekrar açıldığında form otomatik olarak doldurulur.
- **Hata Toleransı (Resilience):** Obilet API'sine yapılan isteklerde yaşanabilecek anlık kopmalara veya gecikmelere karşı **Polly (Retry & Circuit Breaker)** desenleri kullanılmıştır.
- **Merkezi Hata Yönetimi:** Uygulamanın herhangi bir katmanında oluşabilecek hatalar `GlobalExceptionMiddleware` ile yakalanıp, kullanıcılara anlamlı mesajlar gösterilir ve sistemin çökmesi engellenir.
- **Güçlü Validasyon:** Sunucu taraflı doğrulamalar için **FluentValidation** kullanılarak, Controller'lar iş kurallarından (business logic) arındırılmıştır.
- **Responsive Tasarım:** Bootstrap 5 kullanılarak masaüstü ve mobil cihazlarla tam uyumlu, modern bir arayüz (UI) tasarlanmıştır.

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

- **Backend:** ASP.NET Core MVC (.NET 9)
- **Frontend:** HTML5, CSS3, JavaScript (jQuery), Bootstrap 5
- **Mimari Desenler:** Dependency Injection, Repository Pattern
- **Paketler:**
  - `FluentValidation.AspNetCore` (Veri doğrulama)
  - `Polly` & `Microsoft.Extensions.Http.Polly` (API esnekliği ve Circuit Breaker)
  - `Microsoft.Extensions.Caching.Memory` (Lokasyon verilerinin önbelleğe alınması)
  - `System.Text.Json` (API veri dönüştürme ve özel Converter'lar)

## 🏗️ Mimari ve Tasarım Kararları

1. **Typed HttpClient:** Obilet API ile iletişim kuran `ObiletApiClient` sınıfı, `Program.cs` içerisinde konfigüre edilmiş ve Dependency Injection ile sisteme dahil edilmiştir. Header ve Base URL tanımlamaları merkezileştirilmiştir.
2. **Defensive Programming (Savunmacı Programlama):** Obilet API'sinden gelebilecek tip uyuşmazlıklarına (örneğin string veya int olarak gelebilen değerler) karşı özel `FlexibleIntConverter` (JsonConverter) yazılmıştır.
3. **Caching (Önbellekleme):** Otobüs durakları listesi (Bus Locations) sık değişmeyen bir veri olduğu için her aramada API'ye gitmek yerine `IMemoryCache` kullanılarak 5 dakika boyunca RAM'de tutulur.
4. **Güvenlik (Configuration):** API erişim anahtarı (Token) gibi hassas veriler kaynak koddan ayrılarak `appsettings.json` üzerinden `IOptions` pattern ile okunmaktadır.
