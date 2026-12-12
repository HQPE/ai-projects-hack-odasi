# Hack Odası

Saat 01:12. Odanda bir CTF makinesi çözüyorsun: masada bilgisayar, yanında soğuyan çay ve klavyenin dibinde uyuyan gri kedim Loki. Tarayıcıda oynanan küçük bir piksel oyun.

### ▶ [Tarayıcıda oyna](https://hqpe.github.io/ai-projects-hack-odasi/)

![Oda](docs/oda.png)

## Nasıl oynanır

Bilgisayara tıklayınca terminal açılır. Hedef makine `10.10.42.7` (Fırın). Amaç sunucuya sızıp `user.txt` ve `root.txt` dosyalarındaki flagleri bulmak. Bir de bonus flag var.

- Terminalde `help` kullanılabilen komutları, `ipucu` sıradaki adımı gösterir.
- Odadaki eşyalara tıkla: yapışkan not, poster, kitaplık ve hatta çay bardağı küçük ipuçları verir.
- Defter, nerede kaldığını tutar.
- Loki (kedi) sunucuya girdikten sonra işe yarar bir şey yapabilir. Gerçek hayatta da her gece klavyemin yanında uyuyor.

![Terminal](docs/terminal.png)

## Bu odada neler var

Port taraması (`nmap`), web sayfası kaynağındaki yorumlar, `robots.txt`, `gobuster` ile klasör arama, herkese açık bırakılmış yedek dosyalar, base64, SSH ve `sudo -l` + GTFOBins ile yetki yükseltme. Hepsi gerçek bir TryHackMe odasındaki adımlara benziyor; ama her şey oyunun içinde, tarayıcında, uydurma bir makinede oluyor.

Tek bir HTML dosyası; çizimler ve sesler kodla üretiliyor. İnternet bağlantısı gerekmez.

Gerçek odaların çözümleri: [TryHackMe Writeups](https://github.com/HQPE/TryHackMe_Writeups)
