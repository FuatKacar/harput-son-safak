# Harput: Son Şafak

**Üç anahtar, iki kader, tek kaçış.**

Yıl 1122. Savaşı kaybeden hükümdar Harput Kalesi'nin zindanında, gün doğunca idam edilecek. Gece yarısı hücresine yaklaşan görevli, yıllar önce bu kaleye kendi gönderdiği Sadık Muhafız çıkar. Şafak sökmeden üç anahtarı bulup ana kapıya ulaşmaları gerekiyor.

Tarayıcıda oynanan, tek kişilik, 3B bir gizlilik ve bulmaca oyunudur. Bir oyun yaklaşık 5 dakika sürer.

### ▶ [Hemen oyna](https://fuatkacar.github.io/harput-son-safak/)

Kurulum ve üyelik gerekmez. Bilgisayarda, Google Chrome'da, klavye, fare ve açık sesle oynayın.

![Ana menü](gorseller/menu.webp)

| Zindan | Kale içi | Surlar |
|---|---|---|
| ![Zindan](gorseller/zindan.webp) | ![Kale içi](gorseller/avlu.webp) | ![Surlar](gorseller/surlar.webp) |

## Nasıl oynanır

İki karakteri sırayla yönetirsiniz. **Hükümdar** anahtarları alır ama görülürse yakalanır. **Sadık Muhafız** kalede tanındığı için rahat dolaşır, kapıları açar ve muhafızları oyalar.

- **Süre:** 5 dakika.
- **Can:** 3 kalp. Yakalanınca bir kalp gider ve bulunduğunuz bölüm baştan başlar.
- **Kazanmak için:** Üç anahtarı toplayın ve iki karakteri de ana kapıya ulaştırın.

### Kontroller

| Tuş | İşlev |
|---|---|
| `W` `A` `S` `D` | Yürü |
| Fare | Etrafa bak |
| `E` | Etkileşim |
| `Tab` | Karakter değiştir |
| `Shift` | Koş (gürültülüdür, dayanıklılık harcar) |
| `Ctrl` veya `C` | Sessiz yürü |
| `F` | Bulunan parşömeni veya defteri yeniden oku |
| `Boşluk` veya tık | Ara sahneyi atla |
| `Esc` | Duraklat |

Ses, grafik kalitesi ve fare hızı ana menüden ve duraklatma ekranından ayarlanır.

## Bölümler

1. **Zindan:** Uyuyan görevliyi uyandırmadan hücre anahtarını alın. Yırtık parşömenin iki yarısını bulun ve taş bulmacasını çözün.
2. **Kale içi:** Teslim defterini okuyun, anahtarı taşıyan muhafızı bulun. Sadık Muhafız onu konuşmaya tutarken Hükümdar arkadan yaklaşsın. Küçük haritada muhafızların gördüğü alan kırmızıdır.
3. **Surlar:** Makaranın üç dişlisini doğru sırayla takın, platformla kuleye çıkın ve son anahtarı alın.

### Sürpriz kural: Kale Uyanıyor

Üçüncü anahtar alınınca kale uyanır: çanlar ve davullar çalar, surlardaki ateşler yanar, ana kapı inmeye başlar. Kapıya ulaşmak için **45 saniyeniz** vardır. Kapı kapanırsa kaç kalbiniz kaldığına bakılmaz, oyun kaybedilir.

### Üç son

Kapıda bir karar verirsiniz: tek başınıza kaçmak ya da Sadık Muhafız için geri dönmek. Her kararın kendi sonu var. Üçüncü son ise kaçamayanları bekliyor.

<details>
<summary><b>Takılanlar için çözümler (oyunu ele verir)</b></summary>

- **Hücre anahtarı:** Sadık Muhafız'a geçin ve masaya `Ctrl` basılı yaklaşın.
- **Taş bulmacası:** Soldan sağa süt, kale, güneş.
- **İkinci anahtar:** Defteri okuduktan sonra eğik minareyi gören nöbet noktasına gidin. Anahtarı taşıyan muhafız haritada altın rengine döner.
- **Dişliler:** Tamburdan dışa doğru büyük, orta, küçük. Küçük dişliyi yalnız Hükümdar alabilir.

</details>

## Oyundaki Harput

- **Harput Kalesi:** Zindanı, avlusu ve surlarıyla oyunun geçtiği yer.
- **Süt Kalesi rivayeti:** Rivayete göre kale yapılırken su bulunamamış, harç sütle karılmış. İlk bölümdeki bulmacanın ipucu bu rivayettir.
- **Eğik minare:** Harput Ulu Cami'nin minaresi, oyunda inşaat halindedir. İkinci bölümde doğru muhafızı bulmak için yön işaretidir.

Hikâye, dönemden esinlenen bir kurgudur. Kişiler, olaylar ve minarenin 1122'deki hali tarihsel bilgi olarak sunulmaz.

## ZIP'ten çalıştırma

`index.html` dosyasına çift tıklamak yetmez, çünkü tarayıcı oyunun dosyalarını bu yolla açmaz. ZIP'i bir klasöre çıkarın, o klasörde terminal açıp şunu yazın (Python gerekir):

```
python -m http.server 8000
```

Sonra Chrome'da `http://localhost:8000` adresini açın. Oyun internet bağlantısı olmadan da çalışır.

## Sorun olursa

- **Oyun takılıyorsa:** Grafik ayarını "Düşük" yapın ve Chrome ayarlarında donanım hızlandırmanın açık olduğuna bakın.
- **Eski sürüm açılıyorsa:** Sayfayı `Ctrl` + `F5` ile yenileyin.
- **Kare hızını görmek için:** `F3`.

## Kullanılanlar

- **Oyun:** JavaScript, [three.js](https://threejs.org) (MIT) ve Vite. Oyun çalışırken hiçbir dış servise bağlanmaz.
- **Dokular ve eşyalar:** [Poly Haven](https://polyhaven.com) (CC0).
- **Karakterlerin gövdesi ve yürüyüşü:** Adobe Mixamo. Kıyafetler, saçlar ve başlıklar bu oyun için yapıldı.
- **Yazı tipleri:** Cinzel ve Almendra (SIL Open Font License 1.1).
- **Sinematik görseller ve sesler:** Bu oyun için hazırlandı.

Bu depoda oyunun yayına hazır, derlenmiş hali bulunur.

