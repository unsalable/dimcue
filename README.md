<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="gorseller/logo.svg">
    <img src="gorseller/logo-acik-zemin.svg" alt="Dimcue" height="76">
  </picture>
</p>

<p align="center">
  Bilgisayarındaki ve telefonundaki dizi ve filmleri kendi kalitesinde izle.<br>
  Dimcue Türkçe altyazısını bulur ve sese oturtur.
</p>

<p align="center">
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue-kurulum.exe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="gorseller/indir.svg">
      <img src="gorseller/indir-acik-zemin.svg" alt="Windows için indir" height="60">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.dmg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="gorseller/mac.svg">
      <img src="gorseller/mac-acik-zemin.svg" alt="Mac için indir" height="44">
    </picture>
  </a>
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.ipa">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="gorseller/iphone.svg">
      <img src="gorseller/iphone-acik-zemin.svg" alt="iPhone için indir" height="44">
    </picture>
  </a>
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.AppImage">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="gorseller/linux.svg">
      <img src="gorseller/linux-acik-zemin.svg" alt="Linux için indir" height="44">
    </picture>
  </a>
</p>

<p align="center">
  <sub>Ücretsiz. Mac, iPhone ve Linux'ta kurulum biraz farklı, <a href="#kurulum">adımlar aşağıda</a>. <a href="https://github.com/unsalable/dimcue/releases/latest">Bu sürümde neler yeni?</a></sub>
</p>

<br>

<p align="center">
  <img src="gorseller/kutuphane.webp" alt="Dimcue kütüphanesi: üstte son izlenen film, altında kaldığın yerden devam edebileceğin filmler" width="100%">
</p>

## Altyazıyı sen aramazsın

Bir bölümü açarsın, Dimcue hangi dizinin hangi bölümü olduğunu anlar, birkaç kaynakta birden arar ve sana en uygun altyazıyı getirir. Altyazı kaymışsa konuşma sesine bakıp düzeltir. Türkçesi yoksa İngilizcesini gösterir.

<p align="center">
  <img src="gorseller/oynatici.webp" alt="Oynatıcıda Türkçe altyazı ve altyazı seçme ekranı" width="100%">
</p>

## Görünüşü sana kalmış

Rengini, boyutunu, arka planını ve yüksekliğini seçersin, sonucu anında görürsün.

<p align="center">
  <img src="gorseller/altyazi.webp" alt="Altyazı görünümü ayarları: renk, boyut, arka plan ve yükseklik" width="72%">
</p>

## Kurulum

### Windows

Windows 11, 64 bit.

1. [Dimcue-kurulum.exe](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue-kurulum.exe) dosyasını indirip çalıştır.
2. Uygulama henüz imzalı olmadığı için Windows uyarı gösterebilir: **Ek bilgi**, sonra **Yine de çalıştır**.
3. Dizilerinin ve filmlerinin olduğu klasörü seç. Afişler ve altyazılar kendiliğinden gelir.

Sonraki sürümler de kendiliğinden gelir, Dimcue her açılışta yenisi var mı diye bakar.

### Mac

macOS 26 ve sonrası, Apple çipli Mac.

1. [Dimcue.dmg](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.dmg) dosyasını aç, Dimcue'yu Uygulamalar klasörüne sürükle.
2. İlk açılışta Mac, uygulamayı doğrulayamadığını söyler. **Sistem Ayarları › Gizlilik ve Güvenlik** sayfasının en altında **Yine de Aç**'a bas.

Yeni sürüm çıkınca aynı dosyayı indirip eskisinin üstüne sürüklersin.

### iPhone

iOS 26.1 ve sonrası. Dimcue App Store'da yok, kendi Apple hesabınla kurarsın:

1. [Dimcue.ipa](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.ipa) dosyasını bilgisayarına indir.
2. Telefonu kabloyla bağla, dosyayı [Sideloadly](https://sideloadly.io) ile telefona yükle. Apple hesabını sorar.
3. Telefonda **Ayarlar › Genel › VPN ve Aygıt Yönetimi**'nden hesabına güven, **Ayarlar › Gizlilik ve Güvenlik › Geliştirici Modu**'nu aç.

Videolarını Dosyalar uygulamasındaki Dimcue klasörüne koyabilir ya da bir klasör veya takılı bir disk seçebilirsin. Ücretsiz Apple hesabıyla kurulan uygulama 7 gün açılır, sonra aynı yolla yeniden yüklersin.

### Linux

64 bit. Ubuntu 24.04, Debian 13, Fedora 40 ve daha yenileri.

- **Her dağıtımda:** [Dimcue.AppImage](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.AppImage) dosyasını indir, `chmod +x Dimcue.AppImage` ile çalıştırılabilir yap ve aç. Bu sürüm kendini günceller.
- **Ubuntu, Debian, Mint:** [Dimcue.deb](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.deb) indir, `sudo apt install ./Dimcue.deb` ile kur.
- **Fedora:** [Dimcue.rpm](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.rpm) indir, `sudo dnf install ./Dimcue.rpm` ile kur.

Paketle kurulan Dimcue kendini güncellemez, yeni sürümü aynı yolla kurarsın.

## Bilmen gerekenler

- **Hangi dosyaları açar?** MKV, MP4, MOV, AVI, WebM, TS, WMV ve fazlası. H.264, H.265, AV1, VP9; Dolby, DTS ve FLAC ses. Görüntüyü yeniden sıkıştırmaz, ekran kartınla oynatır.
- **Film ya da dizi içerir mi?** Hayır. Dimcue yalnızca cihazındaki dosyaları oynatır, hiçbir şey barındırmaz ve indirmez.
- **Dışarıya ne gönderir?** Altyazı ararken dosyanın adını, boyutunu ve kısa özetini açık olan altyazı kaynaklarına gönderir. Kaynakları Ayarlar'dan kapatabilirsin.

<br>

<sub>Dimcue kapalı kaynaktır. İçindeki açık kaynak çalışmaların lisansları her sürümdeki <code>Lisanslar.txt</code> dosyasındadır. Mac ve iPhone sürümünde video motoru uygulamanın içine gömülüdür; Dimcue'yu değiştirilmiş bir video motoruyla yeniden bağlamak için gereken nesne dosyalarını, LGPL'nin istediği gibi, isteyen herkese veririz: bir konu (issue) açman yeter. Ekran görüntülerindeki filmler Blender Foundation'ın açık filmleridir: <a href="https://studio.blender.org/films/sintel/">Sintel</a>, <a href="https://studio.blender.org/films/tears-of-steel/">Tears of Steel</a> ve <a href="https://studio.blender.org/films/big-buck-bunny/">Big Buck Bunny</a> (CC BY 3.0), <a href="https://commons.wikimedia.org/wiki/File:SpringOpenMovie-aplha.jpg">Spring</a> (CC BY-SA 4.0).</sub>
