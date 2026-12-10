# cihaz-test — Claude Code test skill'i (telefon, emülatör, iPhone Safari)

Claude Code'un uygulamayı gerçek telefonda, Android emülatöründe ve iPhone Safari (WebKit) öykünmesinde kullanıcıyı yormadan, hızlı ve eksiksiz test etmesi için kurallar.

## Ne yapar
- adb ile cihaz seçimi; kullanıcı telefonu kullanırken araya girmeme, kilit ekranı kuralı.
- Ekran görüntüsü + arayüz ağacı (`uiautomator dump`) ile tek betikte gezme, görüntüleri birleştirip tek seferde bakma.
- Gerçek veriyle test: telefondaki uygulama verisini emülatöre kopyalama.
- Emülatörde iPhone/iPad ölçü matrisi (`wm size` / `wm density`), yazı boyutu, bölünmüş ekran; emülatör tuzakları.
- WebView'a CDP ile bağlanma, Playwright WebKit (iPhone) ve chromium-headless-shell, bildirim ve çevrimdışı testi.
- Bitince temizlik: emülatör ayarları, test verisi, süreçler.

## Kurulum
```bash
git clone https://github.com/kaanvargun/cihaz-test-skill ~/.claude/skills/cihaz-test
```
Windows (PowerShell):
```powershell
git clone https://github.com/kaanvargun/cihaz-test-skill "$env:USERPROFILE\.claude\skills\cihaz-test"
```

## Kardeş skill'ler
- [mobil-paketle-skill](https://github.com/kaanvargun/mobil-paketle-skill) — web uygulamasını Android/iOS uygulamasına çevirme (Capacitor).
- [yerel-uygulama-skill](https://github.com/kaanvargun/yerel-uygulama-skill) — Kotlin/Compose, Compose Multiplatform ile iOS, SwiftUI.
- [tasarim-skill](https://github.com/kaanvargun/tasarim-skill) — arayüz tasarımı.
