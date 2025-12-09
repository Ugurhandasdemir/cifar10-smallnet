# cifar10-smallnet

CIFAR-10 için hafif bir PyTorch sınıflandırma modeli. Eğitim ve değerlendirme akışı Jupyter Notebook üzerinde sağlanır.

## İçerik
- [train.ipynb](train.ipynb): Eğitim, doğrulama ve test akışı.
- [small_cifar10.pt](small_cifar10.pt): Eğitilmiş model ağırlıkları (state dict).

## Gereksinimler
- Python 3.10+
- PyTorch, torchvision
- numpy, matplotlib, Pillow

Kurulum:
```bash
pip install torch torchvision matplotlib pillow numpy
```

## Kullanım
Notebook'u açın ve sırasıyla hücreleri çalıştırın:
1) Veri seti indirme ve bölme
2) Dataloader oluşturma
3) Model tanımlama ve optimizasyon
4) Eğitim ve değerlendirme

Eğitim sonunda ağırlıklar `small_cifar10.pt` dosyasına kaydedilir.

## Lisans
MIT