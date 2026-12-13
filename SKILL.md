---
name: cihaz-test
description: Gerçek telefonda ve emülatörde (Android) ya da tarayıcıda (iPhone Safari/WebKit) test yaparken ÖNCE oku. "telefonda dene", "adb", "emülatör", "ekran görüntüsü al", "iPhone/iPad ölçüleri", "font_scale", "WebView'a bağlan", "bildirim testi", "çevrimdışı test", "Playwright", "telefon kilitli mi", "test bitince temizle" denince kullan. Kullanıcıyı yormadan, kilit/ön plan kuralları, tek betikle gezme ve bitince süreç/dosya temizliği burada.
---

# Cihaz ve emülatör testi

Uygulama türüne göre: Capacitor `mobil-paketle`, yerel Compose/Swift `yerel-uygulama`, tasarım eleştirisi `tasarim`. Bu skill yalnız test yöntemi.

## 1. Cihaz seçimi ve kullanıcıyı yormama
- Birden çok cihaz/emülatör bağlıysa her `adb` komutuna `-s <seri>`. Önce `adb devices`; USB'deki gerçek telefon (seri numarasıyla `-s <seri>`) önceliklidir. Tablet için emülatör ya da gerçek tablet.
- Telefonda test/kurulumdan ÖNCE kullanıcı telefonu kullanıyor mu bak: `adb shell dumpsys activity activities | grep topResumedActivity` + `dumpsys window | grep isKeyguardShowing`. Başka uygulama öndeyse (kullanıcı ya da başka oturum) araya girme, sor: ekranı kapatma/uygulama açma yok; kurulum yalnız arka planda ve uygulama açmadan; aramadaysa hiç dokunma.
- **Keyguard kuralı:** kullanıcı "kilit yok / telefon hep açık" dediyse `isKeyguardShowing=true` görünse bile testi atlama: `adb shell input keyevent KEYCODE_WAKEUP` + `adb shell wm dismiss-keyguard` ile aç ve telefonda test et (atlayınca kullanıcı kızdı). Yalnız ön planda başka uygulama (launcher dışı) varsa ya da aramadaysa dokunma.
- Kilitliyse ve kullanıcı "kilit yok" demediyse PIN girme: web kısmını Playwright cihaz öykünmesiyle (`devices['Pixel 7']`, `devices['iPhone 13']`) dene, telefonu kullanıcı açınca dön.
- Gerçek kişilere mesaj atarak test etme.

## 2. Görüntü ve öğe okuma
- Her değişiklikten sonra kur → aç → `adb exec-out screencap -p > x.png` → görüntüye bak.
- Öğe konumu: `adb shell uiautomator dump` (+ pull) ile bounds; dokunma `adb shell input tap x y` (WebView'da konum = CSS rect × devicePixelRatio).
- Ekranları tek betikte gez, küçültüp yan yana birleştir (PIL) ve tek seferde bak; tek tek etkileşimli dolanma yok. Ekran görüntüsü yalnız görsel kanıt gerekince.
- Gerçek veriyle dene: telefondaki uygulama verisini `adb exec-out run-as <paket> cat files/state.json` ile al, emülatöre `adb push ... /data/local/tmp` + `run-as <paket> cp` ile koy (debug APK gerekir). Büyük medyayı `adb pull/push` ile taşı. adb'nin uygulamanın dış dizinine (`Android/data/<paket>/files`) ittiği dosyayı uygulama okuyamayabilir: `run-as` ile `filesDir`'e kopyala.
- Görüntü işleme kalitesini çok fotoğrafta ölçmek: arayüzü sürme; yalnız `src/debug`'a dışa açık bir BroadcastReceiver koy (filesDir/girdi → ayar setleri uygula → filesDir/çıktı, logcat'e "BITTI"), `am broadcast` ile tetikle, çıktıları PIL ile kırpıp yan yana koy. Release'e girmez.
- Mesaj çubuğundaki (snackbar) onay düğmesi: `uiautomator dump` ~2 sn sürer, çubuk o arada kapanabilir. Önce bir kez tetikleyip düğmenin bounds'unu al, sonra yeniden tetikle ve dump'sız hemen dokun.

- Emülatörü başka bir oturum da kullanıyor olabilir (ön planda yabancı uygulama, emülatör kendiliğinden kapanıyor): araya girme; `avdmanager create avd -n <Proje>Test -k "<aynı sistem imajı>"` ile ayrı AVD aç, `-port 5556` ile başlat, her komuta `adb -s emulator-5556` (aynı AVD'nin ikinci örneği `-read-only` ister, o da ilki read-only değilse açılmaz).
- `logcat -s TAG:W TAG:E` yazma: aynı etiketin ikinci filtresi birinciyi ezer, yalnız E görünür; `-s TAG:W` yeter (E'yi de içerir).
- Video testi: ffmpeg `-display_rotation` saat yönünün TERSİ, Android `KEY_ROTATION` saat yönü; döndürmeyi "ffmpeg'in gösterdiği = uygulamanın çıktısı" diye karşılaştır. imageio-ffmpeg paketindeki ffmpeg.exe kurulum gerektirmez.
- `input swipe` ekran kenarından (x < ~80 ya da x > genişlik−80) başlarsa sistem geri hareketi sayılır ve uygulamadan çıkar: kaydırıcı uçlarına giderken kenardan 100 px içeride kal. Aralıklı görsel hatayı (ör. yarım çizilen tuval) tek denemeyle eleme: aynı açılışı betikte 10+ kez tekrarla, ekran görüntüsünden piksel sayarak oranı ölç; düzeltmeden sonra da aynı sayıda tekrarla.

## 3. Emülatörde iPhone/iPad ölçü matrisi
- Ölçüler (dp): iPhone SE 375×667, 15 393×852, Pro Max 430×932; iPad mini 744×1133, Air 820×1180 (+yatay), Pro 13" 1032×1376 (+yatay); Split View / Slide Over 320, 375, 507, 678.
- `wm density 320` + `wm size <dp×2>` ile hepsini bir betikte gez; yazı boyutu için `settings put system font_scale 1.3` (1.0'a geri al). Ayrıca 360 ve 320 genişlik + font_scale 1.3: bölünen kelime, kesilen düğme yazısı, bitişen sekme etiketi yok.
- Bitince: `wm size reset`, `wm density reset`, `font_scale` 1.0.
- Emülatör tuzakları: `wm size` sonrası ekranda ikinci bir gezinme çizgisi görünebilir (emülatör izi, uygulama değil). Penceresiz (`-no-window`) emülatörde WebView siyah çıkabilir: telefonda doğrula. x86 emülatörde arm64 yerel kütüphaneler (ffmpeg, whisper) çalışmaz.
- Telefon + emülatör matrisi birlikte "bitti" sayılır (yerel uygulamada).

## 4. WebView'a dokunmadan test (CDP)
- Debug ya da release fark etmez (debug'da WebView incelenebilir): `adb shell pidof <paket>` → `adb forward tcp:9233 localabstract:webview_devtools_remote_<pid>` → Playwright `chromium.connectOverCDP('http://localhost:9233')` → `page.evaluate` ile link/indirme/paylaşma tetikle, `Capacitor.Plugins.*` çağır, CSS/durum ölç. Ön plan uygulamasını `dumpsys activity activities | grep topResumedActivity` ile doğrula. Bitince `adb forward --remove`.

## 5. Tarayıcı testi (Playwright)
- Headless: Edge/Chrome `executablePath` VERME; Playwright `chromium-headless-shell` kullan (`npx playwright install chromium-headless-shell`, ~%40 az bellek). Alt ajan brief'ine de yaz.
- iPhone Safari için Chromium temsil etmez: `npx playwright install webkit` + `webkit.launch()` + `devices['iPhone 13']`; ana akışı (giriş, listeden sohbete gir, mesaj gönder, sekmeler) `pageerror` dinleyerek gez. Mobilde Enter = yeni satır, gönderme düğmeyle (testte düğmeye tıkla).
- Tuzaklar (testte ara): ana ekrana eklenmemiş Safari'de `Notification` global'i YOK, `ServiceWorkerRegistration.getNotifications` yok: korumasız tek çağrı React ağacını çökertir. Modül düzeyinde `class X extends AudioWorkletNode` yapan kütüphane statik içe aktarılırsa açılışta çöker. Tarih seçici `showPicker()` gizli input'tan açılmayabilir; video otomatik oynatma sessize düşer; gizli sekmede IndexedDB yok. Çok parmaklı ekranlarda `click` gelmez (`touchstart`/`pointerdown`).
- Test hızlı ve odaklı: önce neye bakılacağını listele, tarayıcıyı aç, hepsini tek betikte sırayla kontrol et (koşul bekle, sabit uzun sleep yok), sonucu al, tarayıcıyı HEMEN kapat. Etkileşimli dolanma/tek tek deneme yok. Ayrıntıdan ödün yok (gereken her madde kontrol edilir) ama oyalanma yok. Ajanlar paralel test yapabilir. Bu kuralı alt ajan brief'lerine de yaz.

## 6. Bildirim ve çevrimdışı
- Bildirim: sunucuda küçük betikle kendi FCM jetonuna gönder → `adb shell dumpsys notification --noredact` (small icon kaynak adı `aapt2 dump resources` ile). Uygulama kapalı ve arka planda iki durumda dene, dokununca doğru ekran açılsın, simge tek renk.
- Çevrimdışı: `adb shell cmd connectivity airplane-mode enable/disable` (kullanıcı telefonu boş dediyse), sonra MUTLAKA kapat.

## 7. Bitince temizlik (sormadan)
- Test dosyalarını MediaStore'dan sil: `adb shell content delete --uri content://media/external/images/media --where "_display_name='x'"` (Git Bash'te `MSYS_NO_PATHCONV=1`).
- Emülatörde `pm clear <paket>`, `/data/local/tmp` kopyalarını sil; telefonda eklediğin test kaydını uygulamadan sil. `wm size/density` ve `font_scale` sıfırla, uçak modunu kapat, `adb forward --remove`.
- Süreçler: Gradle/Kotlin/Maven daemon (`gradlew --stop`), headless tarayıcı, test node betikleri, sahipsiz süreçler kapanır. Sunucular (oyun/web dev sunucusu), MCP'ler ve başka projelerin süreçleri açık kalır. Alt ajanlara da "bitince kendi süreçlerini kapat" de.

## Skill'i geliştir (her işte geçerli)
Bu skill'le çalışırken aşağıdakilerden biri olursa işi bitirmeden önce:
- **Yeni kritik bilgi:** uğraşarak bulunan bir çözüm, tuzak ya da yöntem (birkaç deneme gerektirdiyse, bir dahaki sefere zaman kazandıracaksa).
- **Çelişki ya da eskime:** skill'deki bir kural gerçekte yanlış çıktı, araç/sürüm değişti, iki skill birbirini tutmuyor, kullanıcı tersini istedi.
Yap:
1. Kullanıcıya tek cümleyle bildir: ne bulundu, skill'in neresi değişecek.
2. Bu SKILL.md'ye (uzunsa `references/` altına) kısa madde olarak yaz: doğru bölüme, tekrar etmeden; çelişkide eski maddeyi düzelt, yanına iki madde bırakma. Başka bir skill'in konusuysa onu güncelle.
3. Projeye özel ayrıntı (dosya adı, tek seferlik durum) skill'e girmez; genel ders girer.
