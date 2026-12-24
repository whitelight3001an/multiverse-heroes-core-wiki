# Kahraman Yapma Rehberi: Java ve Bedrock

**Dil:** [English](../Hero-Tutorial.md) · **Türkçe** · [Español](../es/Hero-Tutorial.md) · [Português (BR)](../pt-br/Hero-Tutorial.md) · [Deutsch](../de/Hero-Tutorial.md) · [Русский](../ru/Hero-Tutorial.md) · [简体中文](../zh-cn/Hero-Tutorial.md)

[Ana sayfaya dön](../README.md) (wiki'nin geri kalanı İngilizcedir)

Bu sayfa seni sıfır kurulumdan kendi kahramanınla oynamaya kadar götürür. 1. bölüm Minecraft **Java Edition** (Fabric, NeoForge ya da Forge; Minecraft 26.3, 26.4, 1.21.1 ya da 1.20.1): kahramanı oyunun içinde fareyle yaparsın. 2. bölüm Minecraft **Bedrock Edition**: kahramanlarla eklenti üzerinden oynarsın.

| | Java Edition (mod 2.1.0) | Bedrock Edition (eklenti 1.1.0) |
|---|---|---|
| Oyunda yeni kahraman yapmak | Evet: MVHC Stüdyo (F8) | Hayır: Bedrock heropack'i dosya olarak yapılır (2. bölüm, 6. adım) |
| Kahramanlarla oynamak | Evet | Evet: altı örnek kahraman |
| Güçler, HUD, yetenek ağacı | Evet | Evet |

> **Bedrock eklentisi hâlâ erken bir sürüm.** Hatalar ve pürüzler olabilir; bulduğun her sorunu lütfen CurseForge sayfasından bildir.

---

## 1. Bölüm: Java Edition

### 1. Kurulum

1. **Minecraft 26.3 ya da 26.4** (Fabric Loader 0.20.1+ ve Fabric API ya da NeoForge; Java 25), **1.21.1** (Fabric ve Fabric API, NeoForge ya da Forge; Java 21) ya da **1.20.1** (Fabric ve Fabric API ya da Forge; Java 17) kur.
2. Multiverse Heroes Core jar dosyasını (Fabric'te Fabric API'yi de) `.minecraft/mods/` klasörüne koy.
3. Oyunu başlat ve bir **tek oyunculu dünya** aç.

Mod hazır kahramanla gelmez; kahramanları sen yaparsın. Bu bölümün geri kalanı bunu anlatır.

### 2. Basit Mod'u aç

**F8**'e bas. Stüdyo **Kahramanım** ekranıyla (Basit Mod) açılır: her biri bitince **Hazır** olan altı kart. Sağdaki 3B önizleme kahramanı değiştirdikçe gösterir. Burada JSON yazman ya da node'lara dokunman gerekmez.

![Basit Mod: altı kart ve canlı 3B önizleme](../images/tutorial/java_simple_mode.jpg)

### 3. Kart 1: Ad ve Renk

Kahramanın adını yaz ve ana rengini seç.

### 4. Kart 2: Görünüm

Üç görünümden birini seç:

- **Kendi skin'in:** kahraman senin Minecraft skin'ini kullanır.
- **PNG içe aktar:** 64×64 bir skin dosyası.
- **Kendin çiz:** piksel editörünü açar. **Ayna** iki yanı birden boyar, **Kılavuz** dokunun hangi kısmının hangi vücut parçası olduğunu gösterir, iki katman (temel ve üst katman) ceket ya da maske eklemeye yarar.

![Ayna, vücut parçası rehberi, katmanlar ve 3B önizlemeli piksel editörü](../images/tutorial/java_pixel_editor.jpg)

### 5. Kart 3: Kostüm ve Eşyalar

Kostüm parçalarını ekle: kask, göğüslük, pantolon ve bot. **Oyuncuyu senin kahramanına dönüştüren şey kostümü giymektir**, bu yüzden en az bir parça ekle. Her parçanın kendi ikonu olur; onu da çizebilirsin.

### 6. Kart 4: Güçler

İstediğin hazır güç kartlarını seç. Yeni bir güç yapmak için **Güç Tarifi**'ni aç ve dört kart seç:

1. **Nereden çıkar:** el, tutulan eşya, yer ya da gözler.
2. **Biçim:** ışın, etrafında halka, mermi, koni ya da önde patlama.
3. **Hareket:** anında, yol alır, hedef takip ya da yörünge.
4. **Etki:** hasar, geri itme, sersemletme, ateş ya da kendini iyileştirme.

Değiştirmek için karta tıkla (sağ tık geri alır). Sonra renk, hasar, bekleme süresi ve menzili ayarla ve **Tarifi uygula**'ya bas.

![Güç Tarifi: dört kart oynanabilir bir güç yapar](../images/tutorial/java_power_recipe.jpg)

### 7. Kart 5: Yaratıcı Sekme

Kostümünün ve eşyalarının hangi yaratıcı sekmede görüneceğini seç. Eşyaları istediğin sıraya sürükle. Başka sekmeler ekleyip her birine ad ve ikon verebilirsin.

![Yaratıcı sekme editörü](../images/tutorial/java_creative_tabs.jpg)

### 8. Kart 6: Dene

Son kart her şeyin hazır olduğunu kontrol eder. **Kaydet ve Kostümü Giy**'e bas: paket `.minecraft/mvhc/<paketin>/` içine kaydedilir, dünyaya hemen yüklenir ve kostüm üstüne giydirilir. **Sadece Kaydet** giydirmeden kaydeder.

### 9. Kahramanınla oyna

Kahraman paneli sol üst köşede görünür: can, enerji, güç kartların ve tuşları, varsa özel barlar.

![Kahraman HUD paneli](../images/tutorial/java_hud.jpg)

| Tuş | İşlev |
|---|---|
| **R F C X V** | Güç 1–5 |
| **B** | Güç listesi: hangi güç hangi tuşta |
| **[** | Güç setini değiştir |
| **]** | Yetenek ağacı |
| **\\** | Kahraman seçimi |
| **F7** | HUD tasarımcısı |
| **F8** | MVHC Stüdyo |
| **F9** | Fotoğraf Modu |

Bütün tuşları Seçenekler → Kontroller'den değiştirebilirsin. Kostümsüz kahramanlar **Kahraman seçimi**'nden (`\`) de seçilebilir.

![Kahraman seçimi](../images/tutorial/java_hero_select.jpg)

### 10. Daha ileri

- **Kahraman Sihirbazı** (F8 → Sihirbaz): altı arketipten birinden (uçan enerji, hız, tank, dövüşçü, element ustası, teknoloji) başla ve birkaç tıkla oynanabilir bir kahraman al.

  ![Kahraman Sihirbazı](../images/tutorial/java_wizard.jpg)

- **Uzman Mod** (**Uzman** düğmesi): her güç bir node grafiğidir. *Tuşa basıldı* → *Yumruk* → *Parçacık* → *Ses çal* bağla, hareketin hazır. Bkz. [MVHC Studio](../MVHC-Studio.md) ve [Node Reference](../Node-Reference.md).

  ![Node editörü](../images/tutorial/java_node_editor.jpg)

- **Elle:** bir heropack JSON dosyalarından oluşan bir klasördür. [Your First Hero](../Your-First-Hero.md) aynı kahramanı metin editöründe yapar.
- **Paylaş:** paketin `.minecraft/mvhc/` içinde normal bir klasördür. Zip'le ya da mühürlü bir `.mvhcpack` dışa aktar (bkz. [Sharing and Pack Protection](../Sharing-and-Protection.md)).
- **Bir şey ters mi gitti?** `/mvhc issues` çalıştır: dosyayı ve nedeni söyler. Dosyaları elle düzenledikten sonra F8 → **Yenile** (ya da **Ctrl+R** veya `/mvhc reload`).

---

## 2. Bölüm: Bedrock Edition

### 1. Eklentiyi kur

1. CurseForge'daki **Files** sekmesinden **MultiverseHeroesCore-Bedrock-1.1.0.mcaddon** dosyasını indir. Minecraft Bedrock **1.26.60 ya da daha yenisi** gerekir.
2. Dosyayı aç. Minecraft başlar ve davranış paketiyle kaynak paketini içe aktarır.
3. Bir dünya oluştur (ya da düzenle), **Davranış Paketleri**'ni aç ve **Multiverse Heroes Core**'u etkinleştir. Kaynak paketi onunla birlikte gelir.
4. `/give` ya da operatör komutlarını kullanacaksan hileleri aç. Kostümleri almanın en kolay yolu yaratıcı moddur.

Dünyaya girince bir **Controls** ekranı girdileri anlatır (ayrıntısı 4. adımda).

### 2. Kostümü al

Bedrock eklentisi altı kahramanla gelir: **Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard** ve **Volt Strider**. Yaratıcı envanterde kahramanın adını aratıp kostüm parçalarını bul.

![Yaratıcı envanter araması: Storm Monk kostümü](../images/tutorial/bedrock_inventory.jpg)

### 3. Kahraman ol

Kahramanın gerektirdiği kostüm parçalarını giy ya da bunu menüye bırak:

1. **`/mvhc:menu`** çalıştır. **Hero Equipment** ekranı bütün kahramanları listeler.
2. Bir kahramana tıkla. Sağ taraf statlarını ve hangi kostüm parçalarına sahip olduğunu gösterir (ör. *Equipped: 0 / 4 required*).
3. **Wear from inventory**'ye bas. Bütün parçalar giyilince kahraman **Current hero** olarak işaretlenir.

![Hero Equipment: kahraman seç](../images/tutorial/bedrock_menu.jpg)

![Dört parça giyildi: Storm Monk geçerli kahraman](../images/tutorial/bedrock_menu_worn.jpg)

### 4. Kontroller

Eklentiler yeni tuş ekleyemez; güçler normal girdilerle kullanılır:

| Girdi | İşlev |
|---|---|
| Boş elle sallamak (bir şeye vurmadan) | Seçili gücü kullan |
| Eğilme + sallama | Sonraki gücü seç |
| İki kez eğilme | Seçili gücü kullan (basılı tutulan güçlerde ikinci eğilmeyi basılı tut) |
| Havadayken zıplama | Kahramanın zıplama gücü |
| `/mvhc:act p1` … `/mvhc:act p9` | 1–9. gücü kullan |
| `/mvhc:act next` | Sonraki gücü seç |
| `/mvhc:menu` | Kahraman menüsü |
| `/mvhc:skills` | Yetenek ağacı |

İpucu: oyunun klavye ayarlarında `/mvhc:act p1` … `p5` komutlarını makro tuşlarına bağlarsan Java'daki gibi güç tuşların olur.

![Oyundaki Controls ekranı](../images/tutorial/bedrock_controls.jpg)

### 5. Oyna

Kahraman paneli canını, güç kartlarını (seçili olan vurgulanır) ve kahramanın barlarını gösterir; Storm Monk için **Chi** gibi.

![Storm Monk Palm Strike kullanırken, kahraman paneliyle](../images/tutorial/bedrock_hud_power.jpg)

Diğer komutlar: `/mvhc:skills` (yetenek ağacı), `/mvhc:photo` (fotoğraf modu), `/mvhc:accessibility reduce_motion on` (daha sakin ekran efektleri). Tam liste: [Commands and Settings](../Commands-and-Settings.md).

### 6. Bedrock'ta kendi kahramanların

Eklenti 1.0.4'ten beri Bedrock'ta kendi heropack'ini yapıp yükleyebilirsin, Java gerekmez. Bedrock heropack'i kendi başına bir eklentidir (bir davranış paketi ve bir kaynak paketi) ve Java ile aynı kahraman JSON'unu kullanır. Hazır şablondan başla ve [Bedrock Heropacks](../Bedrock-Heropacks.md) sayfasındaki adımları izle. Bedrock'ta neyin çalıştığı ve Java'dan neyin farklı olduğu [Bedrock Parity](../Bedrock-Parity.md) sayfasında.

### Hata bildirme

Bedrock eklentisi hâlâ erken bir sürüm. Bir şey bozulursa CurseForge sayfasından Bedrock sürümünü, kullandığın kahramanı ve gücü, ne olduğunu yazarak bildir. Ekran görüntüsü çok yardımcı olur.
