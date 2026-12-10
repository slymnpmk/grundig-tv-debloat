# Grundig Android TV sadeleştirme listesi

[English](README.md) · **Türkçe**

Grundig Android TV 11'de (Arçelik `sinchon` kartı) devre dışı bırakılabilen 13 arka plan paketi.
Hiçbir şey kaldırılmaz, her değişiklik geri alınabilir. Sorumluluk size aittir: başka model veya yazılım sürümü farklı olabilir.

## Kullanım

TV'de USB hata ayıklamayı açın, sonra aynı ağdaki bir bilgisayardan (`adb` gerekir):

```bash
adb connect <TV_IP>:5555

# devre dışı bırak (önce zaten kapalı olanları not edin: adb shell pm list packages -d)
grep -v '^#' debloat.txt | grep . | while read -r p; do adb shell -n pm disable-user --user 0 "$p"; done

# geri al
grep -v '^#' debloat.txt | grep . | while read -r p; do adb shell -n pm enable "$p"; done
```

`com.fusion.android.tv.demo` açık kalmalı: kumandanın Giriş tuşunu o yönetiyor.

## Sade ana ekran

Reklamsız ana ekran için Gathin'in [CleanYourTV](https://github.com/Gathin23/cleanyourtv) projesine bakın.
Bu TV'ye altı sütunlu düzen iyi oturuyor (`launcher/app/src/main/res/values/config.xml` içinde `columns`).

## Lisans

[MIT](LICENSE)
