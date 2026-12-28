# Beta-VAE ile Sentetik Yüz Üretimi

CelebA yüz görselleriyle eğittiğim evrişimli bir Beta-VAE. Eğitimden sonra rastgele gürültüden 64x64 piksel yeni yüz görselleri üretiyor. PyTorch ile yazıldı, Google Colab'da (T4 GPU) çalıştırıldı.

![Modelin ürettiği yüzler](gorseller/uretilen_yuzler.png)

Yukarıdaki yüzlerin tamamı model çıktısıdır; veri setinden alınmış fotoğraf değildir.

## Veri

- Veri seti: CelebA, 202.599 görsel ([resmî sayfa](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html), [kullandığım Kaggle kopyası](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset))
- CelebA yalnızca ticari olmayan araştırma amacıyla kullanılabilir ve gerçek kişilerin yüzlerini içerir. Bu nedenle depoda veri setinden görsel ve eğitilmiş model ağırlığı yok. Kullanmadan önce resmî sayfadaki koşulları okuyun.

## Yöntem

- Kodlayıcı: 3 evrişim katmanı (32, 64, 128 kanal), BatchNorm ve LeakyReLU
- Gizli uzay: 128 boyut
- Kod çözücü: 3 transpoze evrişim katmanı, çıkışta sigmoid
- Kayıp: ikili çapraz entropi (yeniden oluşturma) + beta x KL ıraksaması, beta = 2
- Eğitim: Adam, öğrenme oranı 0,001, batch 32, 10 epoch, rastgele yatay çevirme

## Çalıştırma

1. `sentetik_yuz_uretimi_vae.ipynb` dosyasını Colab'da açıp GPU seçin.
2. Kendi `kaggle.json` dosyanızı çalışma klasörüne yükleyin.
3. Hücreleri sırayla çalıştırın. İlk hücreler veri setini (1,33 GB) indirip `celeba_data/` klasörüne açar.

Kabuk komutları (`!cp`, `!unzip`) Linux/Colab içindir. Yerelde çalıştırmak için gerekli paketler: `pip install -r requirements.txt`

## Sonuçlar

Görsel başına ortalama eğitim kaybı (toplam = yeniden oluşturma + 2 x KL):

| Epoch | Toplam | Yeniden oluşturma | KL |
|---|---|---|---|
| 1 | 6475,16 | 6309,94 | 82,61 |
| 5 | 6362,59 | 6196,99 | 82,80 |
| 10 | 6352,09 | 6186,60 | 82,75 |

![Eğitim kaybı](gorseller/egitim_kaybi.png)

Kaybın büyük bölümü ilk iki epoch'ta düştü, sonrasında iyileşme yavaşladı.

## Sınırlılıklar

- Üretilen yüzler bulanık. Saç, arka plan ve yüz kenarları belirsiz; bazı örneklerde yüz bozuk çıkıyor. Bulanıklık, piksel bazlı kayıpla eğitilen VAE'lerde sık görülür.
- Çözünürlük 64x64 ile sınırlı. Görseller kareye doğrudan ölçeklendiği için en-boy oranı korunmuyor.
- Doğrulama veya test ayrımı yapmadım; tablodaki değerler yalnızca eğitim kaybıdır.
- FID gibi nicel bir kalite ölçüsü hesaplamadım, değerlendirme gözle yapıldı.
- Rastgelelik tohumu sabitlenmedi; tekrar çalıştırınca sonuçlar biraz değişir.
- CelebA ünlülerin fotoğraflarından oluşur ve toplumu dengeli temsil etmez; model bu yanlılığı taşıyabilir.
