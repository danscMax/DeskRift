# Безопасность и приватность

[English below](#security-and-privacy)

## Как проверить установщик

Скачайте `DeskRift-Setup.exe` с [сайта DeskRift](https://deskrift.app/) или со [страницы релизов](https://github.com/danscMax/DeskRift/releases). Откройте в PowerShell папку со скачанным файлом и выполните команды ниже.

```powershell
Get-AuthenticodeSignature .\DeskRift-Setup.exe | Select-Object Status, @{Name='Publisher';Expression={$_.SignerCertificate.Subject}}
Get-FileHash .\DeskRift-Setup.exe -Algorithm SHA256
```

У установщика версии 0.5.2 статус подписи должен быть **Valid**, а имя издателя должно начинаться с **IP Matsiiak Maksim Viktorovich**. Сравните SHA-256 с контрольной суммой в описании именно вашей версии. Если подпись недействительна, издатель другой или сумма отличается, не запускайте файл. Напишите нам.

## Когда DeskRift выходит в сеть

Для бесплатной версии вход в кабинет не нужен. DeskRift проверяет обновления приложения и компонента загрузки видео. Поиск, каталоги и видео по ссылке обращаются к соответствующим сайтам. Вход в кабинет и проверка годовой лицензии требуют связи с сервером DeskRift. Подробнее об этих запросах и обращениях в поддержку читайте в [политике конфиденциальности](https://deskrift.app/privacy/).

Перед отправкой снимков экрана и журналов удалите из них личные данные, коды входа и ключи. В журналах могут быть пути к файлам и названия роликов.

## Сообщить об уязвимости

Напишите на [matsiyak@gmail.com](mailto:matsiyak@gmail.com). Укажите версию программы и шаги для воспроизведения. Пожалуйста, не публикуйте подробности в открытом обращении на GitHub.

# Security and privacy

## Verify the installer

Get `DeskRift-Setup.exe` from the [DeskRift website](https://deskrift.app/en/) or [GitHub Releases](https://github.com/danscMax/DeskRift/releases). Run the PowerShell commands above in the folder where you saved the download.

For version 0.5.2, look for **Valid** and a publisher name starting with **IP Matsiiak Maksim Viktorovich**. Compare the SHA-256 hash with the one in the release notes for your version. If the signature is invalid or the publisher or hash differs, stop before running the installer and contact us.

## Network access

Free works without signing in. DeskRift checks for updates to the app and its video downloader. Search, online catalogs and streaming links contact the relevant websites. Account sign-in and yearly license checks contact DeskRift servers. See our [privacy policy](https://deskrift.app/en/privacy/) for details on these requests and support messages.

Remove personal information, login codes and license keys before sharing screenshots or logs. Logs may include local file paths and video titles.

## Report a vulnerability

Email [matsiyak@gmail.com](mailto:matsiyak@gmail.com) with your app version and steps to reproduce. Please keep the details out of public GitHub issues.
