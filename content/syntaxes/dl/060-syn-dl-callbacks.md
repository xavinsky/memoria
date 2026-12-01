---
title: Autres callbacks — ModelCheckpoint, ReduceLROnPlateau
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Sauvegarder automatiquement le meilleur modèle
Keras:
```
from keras.callbacks import ModelCheckpoint
mc = **ModelCheckpoint**('best_model.keras', monitor='val_loss', save_best_only=True)
```
PyTorch:
```
# à la fin de chaque epoch
if val < best:
    best = val
    torch.**save**(model.state_dict(), "best_model.pt")
```
Résultat: écrit sur disque à **chaque** amélioration de val_loss pendant l'entraînement — utile pour ne rien perdre même si l'entraînement est interrompu

## Réduire le learning rate quand la loss stagne
Keras:
```
from keras.callbacks import ReduceLROnPlateau
rlr = **ReduceLROnPlateau**(monitor='val_loss', factor=0.1, patience=3)
```
PyTorch:
```
scheduler = torch.optim.lr_scheduler.**ReduceLROnPlateau**(
    optimizer, factor=0.1, patience=3)
# à chaque epoch : scheduler.step(val)
```
Résultat: si val_loss ne s'améliore plus pendant patience epochs, multiplie le learning rate par factor — alternative/complément à un scheduler fixe (cf. [Hyperparamètres](#dl-hyperparameters))

## Combiner plusieurs callbacks
Keras: model.fit(X_train, y_train, validation_data=(X_val, y_val), callbacks=[es, mc, rlr])
PyTorch:
```
for epoch in range(100):
    train_one_epoch()
    val = evaluate(X_val, y_val)
    scheduler.**step**(val)
    if val < best:
        best = val
        torch.save(model.state_dict(), "best_model.pt")
```
Résultat: tous les callbacks passés dans la liste s'exécutent en parallèle, chacun à sa propre logique

## Suivre l'entraînement visuellement — TensorBoard
Keras:
```
from keras.callbacks import TensorBoard
tb = **TensorBoard**(log_dir='logs/fit', histogram_freq=1)
model.fit(X_train, y_train, callbacks=[tb])
# puis, dans le notebook :
%load_ext tensorboard
%tensorboard --logdir logs/fit
```
PyTorch:
```
from torch.utils.tensorboard import **SummaryWriter**
writer = SummaryWriter("logs/fit")
# à chaque epoch :
writer.add_scalar("loss/val", val, epoch)
```
Résultat: écrit les métriques à chaque epoch dans log_dir ; l'interface TensorBoard permet de suivre/comparer plusieurs entraînements en direct
