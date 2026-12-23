# Neuroverkot: CIFAR-10, FCN vs. CNN

CIFAR-10-kuvien (60 000 värikuvaa, 32 × 32, 10 luokkaa) luokittelu ensin täysin yhdistetyllä verkolla (FCN) ja sitten konvoluutioverkolla (CNN). Pohjana olivat kurssin MNIST-työkirjat, joita muokattiin värikuville sopiviksi.

## Tulokset (testidata, 10 000 kuvaa)

| Notebook | Malli | Testitarkkuus | Parametrit |
|---|---|---:|---:|
| FCN | perusmalli: Dense 512 → 256 → 10 | 48,2 % | 1,71 M |
| FCN | parannettu: 1024 → 512 → 256, BatchNorm + Dropout | 57,2 % | 3,81 M |
| CNN | perus-CNN: 2 × (Conv + MaxPool) | 69,4 % | – |
| CNN | VGG-tyylinen, 3 lohkoa (32 → 64 → 128), BatchNorm + Dropout | **86,7 %** | 0,31 M |
| CNN | sama + data-augmentaatio (peilaus, siirto) | 86,5 % | 0,31 M |

Paras CNN on 29,5 prosenttiyksikköä parasta FCN:ää parempi, vaikka siinä on noin 12 kertaa vähemmän parametreja. Augmentaatio vähensi ylisovittumista, mutta ei nostanut testitarkkuutta (ero on yhden ajon kohinan sisällä).

## Toteutus

- Esikäsittely: skaalaus 0–1 ja kanavakohtainen standardointi opetusdatan tilastoilla.
- Koulutus: Adam (lr 0,001), eräkoko 128, 10 % opetusdatasta validointiin, enintään 60 epookkia, EarlyStopping (parhaat painot) ja ReduceLROnPlateau.
- Analyysi: oppimiskäyrät, luokittainen raportti, sekaannusmatriisi, väärin luokitellut kuvat, ensimmäisen konvoluutiokerroksen suodattimet ja FCN–CNN-vertailu.

## Tiedostot

| Tiedosto | Sisältö |
|---|---|
| `FCN.ipynb` / `FCN.html` | FCN-mallit. Tallentaa tulokset tiedostoon `results_fcn.json`. **Aja ensin.** |
| `CNN.ipynb` / `CNN.html` | CNN-mallit ja vertailu FCN:ään |
| `results_fcn.json` | FCN-mallien tulokset ja koulutushistoria |

HTML-versiot näyttävät notebookit tulosteineen ilman ajamista.

## Ajaminen

```bash
pip install tensorflow numpy matplotlib scikit-learn jupyter
jupyter notebook   # FCN.ipynb, sitten CNN.ipynb
```

CIFAR-10 latautuu automaattisesti Kerasin kautta (`keras.datasets.cifar10`).
