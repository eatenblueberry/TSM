# TSM-GHPC release 1.0.0

A Turkish sound mod for Gunner HEAT PC. There's ONE voice pack built in and you don't have to make anything, you just turn it on/off per tank.

The Turkish audio comes as one encrypted file, there are no public .wav/.ogg files, so you can't go digging through the action names and folders.
If a line is missing you get SILENCE, not vanilla. there's no mix toggle and no way to turn vanilla fallback back on. don't look for it, silly.

## installing it:

1. get MelonLoader (0.7.x) working on gunner HEAT PC.
2. drop `TSM.dll` into `Gunner HEAT PC/Bin/Mods/`.
3. launch the game once so `Bin/UserData/MelonPreferences.cfg` gets a `[TSM]` section, then close it.
4. every tank has a true/false switch in there. `M60A3TTS_CustomVoices = true` means the M60A3 TTS uses the pack, `false` means vanilla. that's the ONLY setting per tank.
5. if you want to see which files are getting hit, set `VerboseLogging = true` in the same section and it logs every lookup.

## American doctrine

every tank you turn on gets forced onto the american voice protocol. so the game asks for american lines (gunnersabottank, gunnerheattank, gunnersabotpc, ...) even in german or soviet tanks. that's how one pack works on everything. tanks you leave on false keep their own doctrine and vanilla voices. when it switches, the log says `Set <vehicle> -> American doctrine (US84)`

---

# TSM-GHPC sürüm 1.0.0

Gunner HEAT PC için Türkçe ses modu. İçinde hazır TEK bir ses paketi var, hiçbir şey hazırlamanıza gerek yok, her tank için configden açıp kapatmanız yeterli.

Türkçe sesler tek bir şifreli dosya olarak geliyor, ortalıkta .wav/.ogg dosyası yok, yani replik isimlerini ve klasörleri kurcalayamazsınız.
Bir replik eksikse orijinal sesleri DEĞİL, HİÇBİR ŞEY duymazsınız. Karıştırma ayarı yok, orijinal seslere geri dönmeyi açmanın bir yolu da yok. Boşuna uğraşmayın, şapşikler sizi.

## Kurulum

1. Gunner HEAT PC'ye MelonLoader'ı (0.7.x) kurup çalıştırın.
2. `TSM.dll` dosyasını `Gunner HEAT PC/Bin/Mods/` içine atın.
3. `Bin/UserData/MelonPreferences.cfg` dosyasında `[TSM]` bölümü oluşsun diye oyunu bir kere açın, sonra kapatın.
4. O bölümde her tankın bir true/false ayarı var. `M60A3TTS_CustomVoices = true` demek M60A3 TTS bu paketi kullanır, `false` demek orijinal sesler. Tank başına TEK ayar bu.
5. Hangi dosyaların çalıştığını görmek istiyorsanız aynı bölümde `VerboseLogging = true` yapın, her aramayı loga yazar.

## Amerikan doktrini

Açtığınız her tank zorla Amerikan ses protokolüne geçer. Yani oyun, Alman veya Sovyet tanklarında bile Amerikan repliklerini ister (gunnersabottank, gunnerheattank, gunnersabotpc, ...). Tek paketin her araçta çalışması bu sayede. `false` bıraktığınız tanklar kendi doktrinini ve orijinal seslerini korur. Geçiş olduğunda logda `Set <vehicle> -> American doctrine (US84)` yazar.
