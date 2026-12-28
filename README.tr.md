<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/main/resources/META-INF/pluginIcon_dark.svg">
  <img src="src/main/resources/META-INF/pluginIcon.svg" width="96" height="96" alt="FairyGUI Preview ikonu">
</picture>

# FairyGUI Preview

**FairyGUI ekranlarının canlı görüntüsü, XML'in hemen yanında.**

[![Son sürüm](https://img.shields.io/github/v/release/sertacdincel-byte/rider-fairygui-preview?label=s%C3%BCr%C3%BCm&color=3574F0)](https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest) ![Rider 2026.2+](https://img.shields.io/badge/Rider-2026.2%2B-6C707E)

<a href="README.md">English</a> · <b>Türkçe</b>

[Kurulum](#kurulum) · [Kullanım](#kullanım) · [Sorun giderme](#sorun-giderme) · [Değişiklikler](CHANGELOG.md)

</div>

<div align="center">
  <img src="docs/images/diff.png" width="860" alt="Örnek bir ekranın görsel diff'i: değişen, eklenen ve silinen elemanlar çerçeveli">
  <br>
  <sub>Örnek bir ekranın görsel diff'i: değişen, eklenen ve silinen elemanlar çerçeveli</sub>
</div>

## Ne işe yarar

FairyGUI editörü her ekranı bir component `.xml` dosyası olarak kaydeder. Rider'da bu yalnızca metindir. Bu eklenti sen yazarken ekranı yanında çizer ve iki sürüm arasında neyin değiştiğini görsel olarak gösterir.

Her şey IDE'nin gömülü tarayıcısında, yerelde çalışır ve sadece FairyGUI projesinin dosyalarını okur.

## Özellikler

| Özellik | Ne sağlar |
|---|---|
| **Canlı önizleme** | Kaydedilmemiş değişiklikleri yazarken takip eder; başka bir component ya da görsel kaydedilince yenilenir |
| **Görsel diff** | İki sürüm yan yana; eklenen (yeşil), silinen (kırmızı) ve değişen (turuncu) elemanlar çerçevelenir ve listelenir |
| **Geniş çizim desteği** | İç içe component'ler, görseller (9-slice, tile, tint, flip, fill), text ve rich text, graph, loader, list, group ve maskeler; movie clip ve Spine için yer tutucular |
| **Component mantığı** | Label, Button, ProgressBar ve Slider override'ları, `<property>` override'ları, controller'lar, gear'lar ve relation'lar |
| **Controller ve ekranlar** | Controller sayfalarını değiştir, tam ekran component'leri projenin cihaz çözünürlüklerinde gör |
| **İki yönlü gezinme** | Elemana tıklayınca XML etiketine gidilir; imleç hareket edince eleman vurgulanır |

## Gereksinimler

| Ne | Sürüm ya da ayrıntı |
|---|---|
| **Rider** | 2026.2 (build 262) veya üstü |
| **FairyGUI** | Editör proje formatı 5.x |
| **İşletim sistemi** | Windows 11'de geliştirildi. İşletim sistemine özel kod yok; macOS ve Linux denenmedi. |

## Kurulum

### Önerilen: eklenti deposundan

Bir kez kur, güncellemeler Rider üzerinden kendiliğinden gelsin.

1. Rider'da **Settings → Plugins** ekranını aç, üstteki **⚙** simgesine tıkla ve **Manage Plugin Repositories…** seç.
2. **+** düğmesine bas, şu adresi yapıştır ve **OK** de:

   ```
   https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest/download/updatePlugins.xml
   ```

3. **Marketplace** sekmesinde **FairyGUI Preview** ara ve **Install**'a bas.
4. Rider'ı yeniden başlat.

**1.3.0'dan eski bir sürüm mü kurulu?** 1.3.0 yeni bir eklenti kimliği taşıdığı için Rider onu kendiliğinden güncellemez. Yukarıdaki adımları bir kez uygula, yeni sürüm eskisinin yerine geçer.

**Çalışıyor mu?** FairyGUI projesindeki bir component `.xml` dosyasını aç ve editörün sağ üst köşesinde **Split**'e tıkla. Component'in çizimi XML'in yanında görünmeli.

<details>
<summary><b>Zip dosyasından kurulum</b></summary>

<br>

1. [Son sürümden](https://github.com/sertacdincel-byte/rider-fairygui-preview/releases/latest) `FguiPreview-<sürüm>.zip` dosyasını indir. Zip'i açma.
2. **Settings → Plugins → ⚙ → Install Plugin from Disk…** seç ve zip'i göster.
3. Rider'ı yeniden başlat.

Bu yolla güncellemeler kendiliğinden gelmez.

</details>

<details>
<summary><b>Kaldırma</b></summary>

<br>

**Settings → Plugins → Installed → FairyGUI Preview → Uninstall**, ardından Rider'ı yeniden başlat.

</details>

## Kullanım

<div align="center"><img src="docs/images/preview.png" width="640" alt="Örnek bir ekranın önizlemesi"></div>

- **Ekranı önizle:** Bir component `.xml` aç ve sağ üst köşeden **Preview** ya da **Split**'i seç. Seçim dosya başına hatırlanır.
- **Elemana git:** Üzerine tıkla. İç içe bir component'e çift tıklayınca kendi dosyası açılır.
- **Sürümleri karşılaştır:** Bir component'in herhangi bir diff'ini aç ve diff penceresindeki görüntüleyici seçiminden **FairyGUI preview**'ı seç. Çalışma kopyası olan taraf düzenlemelerini takip eder.
- **Yakından bak:** Araç çubuğunda zoom, gizli elemanlar, çerçeveler, boş loader'lar ve düz graph'lar var.

Bir dosyanın önizleme alması için, üst klasöründe `*.fairy` dosyası bulunan bir `assets` klasöründe olması, kök elemanının `<component>` olması ve `package.xml` olmaması gerekir.

## Bilmekte fayda var

Yerleşim kararlarında önizlemeye güvenmeden önce bunları oku.

- **Safe area ve çentikler modellenmez.** *Screen* yalnızca tasarım çözünürlüğü ölçeklemesini uygular ve relation'ları yeniden çalıştırır.
- **Transition'lar oynatılmaz**; gelişmiş group yerleşimleri ve group sınırları yeniden hesaplanmaz.
- **Yazılar birkaç piksel kayabilir,** çünkü ölçümü TextMeshPro değil tarayıcı yapar.
- **Diff'te yalnızca karşılaştırılan dosya o sürümden gelir.** İç component'ler ve görseller çalışma kopyasından okunur. PR ile yeni gelenler, branch'i checkout edene kadar pembe kutu olarak görünür.
- **Controller'lar dosyada kayıtlı sayfayla başlar,** bu yüzden bir overlay sayfası üstte olabilir. Sayfayı araç çubuğundan değiştir.
- **Dolgu rengi olmayan graph'lar kesikli çerçevedir.** FairyGUI onları beyaz boyar; **Plain graphs** da aynısını yapar.
- **Renkler yaklaşıktır:** Önizleme FairyGUI editörü gibi gamma renkleri gösterir, oyun ise linear uzayda çizilebilir.
- **Runtime içeriği yoktur:** List'ler `<item>` girişlerini, boş loader'lar kesikli bir kutu gösterir.
- Her önizleme ayrı bir Chromium sürecidir. Bir dakika gizli kalınca bırakılır ve aynı ayarlarla geri gelir.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| XML dosyasında Preview / Split düğmeleri yok | Dosya *Kullanım* altındaki kurallara uymuyor. FairyGUI proje klasöründe `.fairy` dosyasının olduğunu kontrol et. |
| "…needs the embedded browser (JCEF)…" | IDE, JCEF içermeyen bir Java runtime ile çalışıyor. Paketle gelene geri dön: **Help → Find Action → Choose Boot Java Runtime for the IDE**. |
| Kırmızı şerit "XML error in …" | XML okunamıyor, çoğu zaman düzenlemenin ortasında. Okunabilir olana kadar son geçerli hali görünür. |
| Kırmızı şerit "Missing resources (…)" | XML'in kullandığı bir şey `package.xml`'de ya da diskte yok. Pembe kesikli kutu olarak çizilir. |
| Başka bir dosyadaki değişiklik görünmüyor | O dosyayı kaydet ya da önizleme araç çubuğunda **Reload**'a bas. |
| Diff penceresinde **FairyGUI preview** yok | Yalnızca FairyGUI projesindeki component'ler için sunulur. Yine de yoksa **Help → Diagnostic Tools → Debug Log Settings…** içine `#com.byteplugins.fguipreview` ekle ve `idea.log`'da "FairyGUI preview not offered" ara. |
| *FairyGUI Preview* Marketplace sekmesinde çıkmıyor | **Manage Plugin Repositories…** altındaki adresi ve bilgisayarının github.com'a erişebildiğini kontrol et. |

Çözülmedi mi? **Help → Show Log in Explorer** ile `idea.log`'u aç, `fguipreview` ara ve [bir issue aç](https://github.com/sertacdincel-byte/rider-fairygui-preview/issues).

## Geliştirme

Derleme, sürüm çıkarma ve kodun nasıl çalıştığı: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) (İngilizce). Sürümlerdeki değişiklikler: [CHANGELOG.md](CHANGELOG.md) (İngilizce).
