# VAE ile Sentetik Yüz Üretimi

CelebA veri setiyle eğittiğim bir Beta-VAE. Rastgele gürültüden 64x64 yeni yüzler üretiyor. PyTorch ile yazdım, Colab'da eğittim.

![Modelin ürettiği yüzler](gorseller/uretilen_yuzler.png)

Bu yüzlerin hepsini model üretti, gerçek fotoğraf değiller.

## Nasıl yaptım

- 202.599 yüz görseli, 10 epoch
- Kodlayıcı ve kod çözücüde üçer evrişim katmanı, 128 boyutlu gizli uzay
- Kayıp: yeniden oluşturma + 2 x KL

![Eğitim kaybı](gorseller/egitim_kaybi.png)

Kayıp en çok ilk iki epoch'ta düştü, sonra yavaşladı (6475'ten 6352'ye).

## Çalıştırma

`sentetik_yuz_uretimi_vae.ipynb` dosyasını Colab'da aç, GPU seç, kendi `kaggle.json` dosyanı yükle ve hücreleri sırayla çalıştır. Veri seti yaklaşık 1,33 GB.

## Veri

[CelebA](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html), [Kaggle kopyası](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset). Sadece ticari olmayan araştırma için kullanılabiliyor, o yüzden veri setinden görsel koymadım.

## Eksikler

- Yüzler bulanık, bazıları bozuk çıkıyor. VAE'lerde sık görülen bir durum.
- Kaliteyi FID gibi bir ölçüyle ölçmedim, gözle baktım.
- Ayrı bir test kümesi ayırmadım.
