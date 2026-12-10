# Grundig Android TV debloat list

**English** · [Türkçe](README.tr.md)

13 background packages that can be disabled on a Grundig Android TV 11 (Arçelik `sinchon` board).
Nothing is uninstalled, so every change is reversible. Use at your own risk: other models or firmware may differ.

## Use

Turn on USB debugging on the TV, then from a PC on the same network (needs `adb`):

```bash
adb connect <TV_IP>:5555

# disable (note first which packages are already disabled: adb shell pm list packages -d)
grep -v '^#' debloat.txt | grep . | while read -r p; do adb shell -n pm disable-user --user 0 "$p"; done

# restore
grep -v '^#' debloat.txt | grep . | while read -r p; do adb shell -n pm enable "$p"; done
```

Keep `com.fusion.android.tv.demo` enabled: it handles the remote's Input key.

## Clean launcher

For an ad-free home screen see [CleanYourTV](https://github.com/Gathin23/cleanyourtv) by Gathin.
A six-column grid fits this TV well (`columns` in `launcher/app/src/main/res/values/config.xml`).

## License

[MIT](LICENSE)
