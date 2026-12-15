# Sınava Hazırlık: Öğrenci ve Sınıf Yönetimi

Öğrencileri ve sınıfları ekleyip güncelleyip silebildiğin, EF Core ile çalışan bir ASP.NET Core MVC CRUD uygulaması.

## Özellikler

- Sınıf ekleme / güncelleme / listeleme (`SinifController`)
- Öğrenci ekleme / güncelleme / listeleme (`OgrenciController`)
- Öğrenci ile sınıf arasında ilişki
- EF Core migration'ları

## Teknolojiler

ASP.NET Core MVC · Entity Framework Core (SQL Server)

## Çalıştırma

1. Depoyu klonla: `git clone https://github.com/Mehmet4602can/Sinavahazirlik.git`
2. `Hazırlık.sln` dosyasını Visual Studio ile aç (ya da proje klasöründe `dotnet run`).
3. `appsettings.json` içindeki bağlantı cümlesini kendi SQL Server'ına göre düzenle.
4. `dotnet ef database update` ile veritabanını oluştur.
