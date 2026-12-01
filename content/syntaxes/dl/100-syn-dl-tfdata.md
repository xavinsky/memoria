---
title: Charger un gros dataset — tf.data.Dataset
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Charger des images depuis un dossier, batch par batch
Keras:
```
from keras.utils import image_dataset_from_directory
ds = **image_dataset_from_directory**(data_dir, batch_size=32)
```
PyTorch:
```
from torchvision import datasets
from torchvision.transforms import v2
tf = v2.Compose([v2.ToImage(), v2.Resize((256, 256)),
                 v2.ToDtype(torch.float32, scale=True)])
ds = datasets.**ImageFolder**(data_dir, transform=tf)
loader = DataLoader(ds, batch_size=32, shuffle=True)
```
Résultat: les classes sont inférées automatiquement depuis la structure des sous-dossiers ; les images ne sont chargées en RAM qu'au moment de leur utilisation, pas toutes d'un coup

## Entraîner directement sur le Dataset
Keras: model.**fit**(ds, epochs=10)
PyTorch:
```
for xb, yb in **loader**:
    optimizer.zero_grad()
    loss_fn(model(xb), yb).backward()
    optimizer.step()
```
Résultat: pas besoin de X_train/y_train séparés — Keras itère lui-même sur ds batch par batch

## Construire un Dataset à partir d'un array/tensor
Keras: ds = tf.data.Dataset.**from_tensor_slices**(array)
PyTorch:
```
ds = **TensorDataset**(torch.as_tensor(array))
```
Résultat: point de départ générique (pas seulement des images) — ex: un long texte encodé en entiers, un array Numpy...

## Chaîner les opérations (shuffle, batch, prefetch)
Keras:
```
ds = (ds
    .**shuffle**(buffer_size=10000)
    .**batch**(64, drop_remainder=True)
    .**prefetch**(tf.data.AUTOTUNE))
```
PyTorch:
```
loader = **DataLoader**(ds, batch_size=64, shuffle=True,
                    drop_last=True, num_workers=2,
                    pin_memory=True)
```
Résultat: shuffle = mélange par blocs de buffer_size (pas tout le dataset d'un coup) ; prefetch prépare le batch suivant **pendant** que le GPU traite le batch courant
