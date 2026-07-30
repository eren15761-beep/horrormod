# Nightmare Horror Mod (Forge 1.19.2)

## Bu mod ne yapıyor?

- **Stalker**: Görüş alanının dışındayken oyuncuya sessizce ışınlanarak yaklaşan,
  oyuncu ona baktığında donan, oyuncu bakmazken çok yaklaşmayı başarırsa tam
  karşısına ışınlanıp **jumpscare** tetikleyen özel bir mob.
- **Jumpscare**: Tetiklendiğinde ekranı kaplayan bir görüntü + yüksek sesli bir
  çığlık + kısa kamera sarsıntısı. Sadece Minecraft'ın kendi render/ses sistemi
  içinde çalışır; oyunun penceresi dışına ya da işletim sistemine erişmez.
- **Ortam korkusu**: Rastgele aralıklarla uzaktan ayak sesi, fısıltı, alçak bir
  uğultu ve nadiren gerçek bir Stalker spawn'ı.

## Eksik olan şey: ses ve görsel dosyaları

Ben metin/kod üretebiliyorum ama gerçek ses (.ogg) ve görsel (.png) dosyaları
oluşturamıyorum — bunları kendin eklemen gerekiyor:

1. **Jumpscare görseli**:
   `src/main/resources/assets/horrormod/textures/gui/jumpscare.png`
   — Tam ekran kaplayacak, ürkütücü bir yüz/figür görseli (öneri: 512x512 veya
   ekran oranına yakın bir boyut).

2. **Sesler** (`src/main/resources/assets/horrormod/sounds/` altına, `.ogg` formatında):
   - `whisper.ogg` — düşük sesli fısıltı
   - `jumpscare_scream.ogg` — ani, yüksek sesli çığlık
   - `distant_footsteps.ogg` — uzaktan gelen adım sesleri
   - `ambient_drone.ogg` — sürekli, alçak gerilim uğultusu

   Serbest lisanslı korku sesleri için freesound.org veya benzeri kaynakları
   kullanabilirsin (lisans şartlarına dikkat et).

## Kurulum / Derleme

1. [Forge MDK 1.19.2 (43.3.0)](https://files.minecraftforge.net/) indirip bu
   proje yapısıyla birleştir (ya da bu dosyaları resmi MDK'nın üzerine kopyala
   — `gradlew` wrapper dosyaları resmi MDK'dan gelir, ben onları üretemem).
2. Ses/görsel dosyalarını yukarıdaki gibi ekle.
3. `./gradlew build` çalıştır → `build/libs/horrormod-1.0.0.jar` oluşur.
4. Jar'ı `mods` klasörüne koy, Forge 1.19.2 ile başlat.

## Ayarlanabilir değerler

- `StalkerEntity.java` içindeki `distSq < 6.0*6.0` → jumpscare'in tetiklenmesi
  için gereken yakınlık (blok cinsinden, kare alınmış).
- `AmbientHorrorHandler.java` içindeki `globalCooldown` → ortam olaylarının
  ortalama sıklığı (tick cinsinden, 20 tick = 1 saniye).
- `ClientJumpscareHandler.DURATION_TICKS` → jumpscare görselinin ekranda kalma
  süresi.

## Güvenlik notu

Bu mod tamamen Minecraft'ın kendi oyun motoru içinde çalışır: mob spawn'ı,
ses çalma, ekran overlay'i. Sistem dosyalarına, diğer programlara, ekrana
(Minecraft penceresi dışında) ya da donanıma hiçbir şekilde erişmez ve
erişemez — böyle bir şey zaten Forge modding API'sinin kapsamı dışındadır.
