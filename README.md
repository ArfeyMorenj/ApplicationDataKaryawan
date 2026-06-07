# Application Data Karyawan

Aplikasi Data Pribadi untuk technical test Junior Programmer.

## Teknologi

- ASP.NET Core MVC (.NET 8)
- Entity Framework Core
- Pomelo EntityFrameworkCore MySQL
- MySQL/MariaDB
- Bootstrap

## Fitur

- Monitoring data pribadi
- Search data berdasarkan NIK, nama lengkap, atau negara
- Tambah data
- Detail data
- Edit data
- Hapus data dengan konfirmasi

## Field

- NIK: numeric, primary key, mandatory
- Nama Lengkap: text, mandatory
- Jenis Kelamin: radio button
- Tanggal Lahir: date
- Alamat: text area
- Negara: dropdown

## Konfigurasi Database

Connection string berada di `appsettings.json`.

Default database:

```text
application_data_karyawan
```

Jika username, password, port, atau nama database berbeda, ubah bagian berikut:

```json
"ConnectionStrings": {
  "DefaultConnection": "server=localhost;port=3306;database=application_data_karyawan;user=root;password=;"
}
```

## Cara Menjalankan

Restore package:

```powershell
dotnet restore
```

Build project:

```powershell
dotnet build
```

Jalankan migration database:

```powershell
dotnet tool restore
dotnet tool run dotnet-ef database update
```

Jalankan aplikasi:

```powershell
dotnet run
```

Buka aplikasi:

```text
http://localhost:5109/
```
