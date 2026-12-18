# PandaVidyo

PandaVidyo için açık kaynaklı başlangıç deposu.

## Çok sahneli video denemesi (Kaggle / Colab)

1. `PandaVidyo_Kaggle_GPU.ipynb` dosyasını Kaggle veya Google Colab'a aktar.
2. Oturum ayarlarından GPU hızlandırıcısını seç (erişilebilir durumdaysa).
3. Notebook içindeki `scenes` listesinde görsel promptları ve Türkçe anlatım metinlerini düzenle.
4. Hücreleri sırayla çalıştır.
5. Son MP4, Kaggle'da `/kaggle/working/pandavidyo_output/PandaVidyo_Turkce_Video.mp4`, Colab'da `/content/pandavidyo_output/PandaVidyo_Turkce_Video.mp4` konumuna yazılır.

Notebook sahneleri sırayla üretir, Edge TTS ile Türkçe seslendirir ve MP4 dosyalarını birleştirir. Her sahne için kısa bir AI klibi üretildiğinden, anlatım daha uzunsa o sahnenin görüntüsü ses bitene kadar döngüye alınır; uzun videolarda görsel tekrarları olabilir.

## Gerçekçi kapsam ve sınırlamalar

- Bu bir deneysel üretim notebook'udur; 20 dakikalık kaliteli video, kesintisiz üretim veya belirli bir üretim süresi garanti etmez.
- 20 dakika için uzun anlatım metni ve çok sayıda sahne gerekir. Her sahne için farklı ve yeterli uzunlukta AI görüntüsü üretmek ciddi GPU belleği, işlem süresi ve maliyet gerektirir.
- Kaggle/Colab GPU erişimi, kota ve oturum süresi sağlayıcıya bağlıdır; notebook kalıcı GPU sunucusu sağlamaz.
- PandaVidyo web sitesinden sürekli üretim sunmak için ayrıca barındırılan GPU inference servisi, API backend, iş kuyruğu, dosya depolama, kullanıcı/erişim yönetimi ve izleme kurulmalıdır. Bu depo henüz bu servisleri barındırmaz veya Wix sitesine bağlamaz.
