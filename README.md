# Emossify Updater

Emossify Android uygulamasının resmi güncelleme akışı. Uygulama içi güncelleyici
`latest.json` dosyasını Emossify arka ucu (`https://emossify.vercel.app/api/app/update`)
üzerinden okur; APK'yı indirir, boyut ve SHA-256 doğrulaması yaptıktan sonra sistem
paket kurucusuyla kurar.

- `latest.json`: yayındaki en son sürümün bildirimi (versionCode, versionName, url, size, sha256, fileName, notes, publishedAt).
- `releases/`: sürümlenmiş APK dosyaları.

Yeni sürüm yayınlamak için ana projede sürüm numarası yükseltilir, APK derlenir ve
`scripts/publish-update.sh` ile bu depoya push edilir. Token ve gizli bilgiler bu
depoda tutulmaz.
