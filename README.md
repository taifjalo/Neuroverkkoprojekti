# Neuroverkot-kurssin projektit

*Neural networks course projects (in Finnish): image classification, transfer learning, transformers and audio classification with Keras 3 / TensorFlow.*

Neuroverkot-kurssin oppimisprojektit, jotka teimme ryhmänä (Ryhmä 2: Elias Eide, Miska Voutilainen, Taif Jalo ja Veijo Kasanen). Jokainen projekti on omassa kansiossaan, ja jokaisessa on oma README.

| Kansio | Projekti | Keskeinen tulos |
|---|---|---|
| [01-CIFAR-10](01-CIFAR-10/) | CIFAR-10-kuvien luokittelu: täysin yhdistetty verkko vs. konvoluutioverkko | CNN 86,7 % vs. FCN 57,2 % |
| [02-Kuvantunnistus](02-Kuvantunnistus/) | Itse kuvattujen kotitalousesineiden tunnistus (5 luokkaa): oma CNN, VGG16-piirteet ja hienosäätö | VGG16 97,1 % vs. oma CNN 68,6 % |
| [03-Transformers](03-Transformers/) | Oma transformer-tekstigeneraattori ja Whisper-puheentunnistus | Whisper small WER 0,21 |
| [04-VBASE](04-VBASE/) | Loppuprojektin suunnittelupohja (tavoitteet, tehtävät, työnkulku) | – |
| [Elainaanet-CNN](https://github.com/taifjalo/Elainaanet-CNN) | **Loppuprojekti:** eläinäänten tunnistus (ESC-50) neljällä mallilla, oma repositorio | YAMNet + luokitin 87,5 % |

## Tekniikat

Keras 3 (TensorFlow), konvoluutioverkot, Batch Normalization ja Dropout, data-augmentaatio, siirto-oppiminen (VGG16, YAMNet, EfficientNet), transformerit (SentencePiece, Whisper), Jupyter Notebook.

## Alkuperä

Kopio ryhmän alkuperäisestä repositoriosta [Kasanen/Neuroverkkoprojekti](https://github.com/Kasanen/Neuroverkkoprojekti), jossa projektit olivat eri haaroissa (`CIFAR-10`, `Kuvantunnistus`, `Transformers`, `VBASE`). Tässä kopiossa ne on koottu kansioihin, READMEt on täydennetty ja Kuvantunnistus-projektin alkuperäiset täysikokoiset kuvat (noin 340 Mt) on jätetty pois. Työkirjat käyttävät valmiiksi esikäsiteltyä `dataset/`-kansiota, ja koko git-historia löytyy alkuperäisestä repositoriosta.
