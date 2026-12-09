# MineServer JRE paketleri

Android (arm64) için OpenJDK 8, 17 ve 21 çalışma ortamları.
MineServer uygulamasında kullanmak için hazırlandı.

Kaynak: PojavLauncher projesinin derlediği OpenJDK
https://github.com/PojavLauncherTeam/PojavLauncher
https://github.com/PojavLauncherTeam/android-openjdk-build-multiarch
OpenJDK kaynak kodu: https://openjdk.org

Lisans: GNU GPL v2 + Classpath Exception
https://openjdk.java.net/legal/gplv2+ce.html

Değişiklikler: bin/java ve kütüphanelere RUNPATH eklendi,
Java 8'deki pack200 dosyaları jar'a açıldı. Başka değişiklik yok.

Bu repo Oracle, OpenJDK veya Mojang ile bağlantılı değildir.
Minecraft sunucu dosyaları içermez.
