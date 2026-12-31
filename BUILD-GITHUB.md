# Build lewat GitHub Actions

Tidak perlu install Docker di komputer. Semua build jalan di server GitHub.

## 1. Upload project ke repo GitHub

Pakai repo **private** kalau file game-nya tidak boleh dibagikan.
Upload semua isi folder ini, termasuk `.github/workflows/build.yml`.
Kalau folder `.github` tidak ikut ter-upload lewat browser, buat manual:
**Add file > Create new file**, ketik `.github/workflows/build.yml`, lalu tempel isinya.

## 2. Upload file game

1. Zip game DOS M.U.G.E.N. kamu dengan nama `mugen.zip`
   (harus berisi `mugen.exe` dan `CWSDPMI.EXE` dalam satu folder).
2. Buka **Releases > Draft a new release**, buat tag `game`, lampirkan `mugen.zip`,
   lalu klik **Publish release** (draft tidak bisa dibaca workflow).

Ganti `icon.png` di root repo dengan ikon game kamu.

## 3. Signing (opsional)

Di **Settings > Secrets and variables > Actions**, tambahkan:

| Secret | Isi |
| --- | --- |
| `KEYSTORE_BASE64` | hasil `base64 -w0 game_certificate.key` |
| `KEYSTORE_PASSWORD` | password keystore |
| `KEY_ALIAS` | alias key |
| `KEY_PASSWORD` | password key |

Tanpa secret ini hasilnya APK/AAB belum ditandatangani, dan APK seperti itu tidak bisa di-install di HP.

Membuat keystore baru (simpan baik-baik, jangan di-commit):

```sh
keytool -genkeypair -v -keystore game_certificate.key -alias game -keyalg RSA -keysize 2048 -validity 10000
```

## 4. Jalankan

**Actions > Build DOS MUGEN Android > Run workflow**, isi nama game dan versinya.
Setelah selesai, download hasilnya di bagian **Artifacts** pada halaman run tersebut.

Push ke `Dockerfile` atau `script/` hanya menguji build Docker image, tanpa membuat APK.
