# Projet de vision par ordinateur avec OpenCV

## Présentation

Ce projet regroupe des exercices et démonstrations de vision par ordinateur réalisés en Python avec OpenCV. Le notebook principal est `getting_started.ipynb`. Le fichier `main.py` est encore le fichier de démarrage généré par PyCharm et ne contient pas le pipeline principal.

Les travaux présents dans le notebook couvrent notamment :

- lecture, affichage, conversion couleur/gris, séparation des canaux, redimensionnement et recadrage d'images ;
- dessin de lignes, cercles, rectangles et texte ;
- opérations de luminosité, histogrammes, seuillage global et adaptatif ;
- combinaison d'un logo et d'un arrière-plan avec des masques ;
- capture, lecture et écriture vidéo, filtres de flou, détection de contours Canny et détection de coins ;
- assemblage panoramique avec `cv2.Stitcher` ;
- fusion HDR et tonemapping ;
- détection de visages en direct avec le module DNN d'OpenCV ;
- suivi d'une cible sélectionnée dans une vidéo avec GOTURN et export d'une vidéo annotée.

Les modèles utilisés pour la détection et le suivi sont préentraînés. Le projet les charge pour l'inférence ; il n'entraîne pas ses propres modèles. La détection de visages ne fait pas de reconnaissance d'identité et le suivi GOTURN ne fait pas de détection automatique de la cible : la boîte initiale est choisie par l'utilisateur.

## Prérequis

- Windows 10/11 et Python 3.10 à 3.13 ; le projet a été utilisé avec Python 3.13.
- PyCharm avec la prise en charge des notebooks Jupyter, ou Jupyter Notebook/Lab.
- Une webcam pour la détection de visages en direct.
- Les images, vidéos et modèles décrits dans la section suivante.

Les dépendances Python sont listées dans `requirements.txt`. `opencv-contrib-python` fournit OpenCV et ses modules contrib ; la version est fixée à 4.12.0.88 afin de conserver l'API GOTURN utilisée par ce projet. N'installez pas simultanément `opencv-python` et `opencv-contrib-python`, car les deux paquets fournissent le module `cv2`.

## Installation dans PyCharm sous Windows

Ouvrir le terminal PyCharm à la racine du projet, puis exécuter :

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name open-cv-project --display-name "Python (Open CV Project)"
```

Dans `getting_started.ipynb`, choisir le kernel **Python (Open CV Project)**. Si l'environnement `.venv` existe déjà, ne pas recréer le venv : l'activer puis exécuter les deux commandes `pip` et `ipykernel`.

Vérifier l'environnement depuis une cellule du notebook :

```python
import sys
import cv2
import numpy as np
import matplotlib

print("Python :", sys.executable)
print("OpenCV :", cv2.__version__)
print("NumPy :", np.__version__)
print("Matplotlib :", matplotlib.__version__)
print("GOTURN disponible :", hasattr(cv2, "TrackerGOTURN_create"))
```

La version d'OpenCV attendue est `4.12.0`. Redémarrer le kernel après toute installation ou modification de paquets.

## Fichiers d'entrée et modèles

Les médias et poids de modèles sont ignorés par `.gitignore` pour éviter de les ajouter aux commits. Ils ne seront donc pas forcément présents après un clone. Le code du notebook utilise les noms suivants ; les fichiers doivent être dans le dossier courant du notebook, sauf lorsqu'un chemin différent est indiqué dans le code.

### Détection de visages

Le fichier d'architecture `deploy.prototxt` est inclus à la racine du dépôt. Télécharger uniquement les poids du modèle depuis le dépôt officiel OpenCV : [`res10_300x300_ssd_iter_140000_fp16.caffemodel`](https://raw.githubusercontent.com/opencv/opencv_3rdparty/dnn_samples_face_detector_20180205_fp16/res10_300x300_ssd_iter_140000_fp16.caffemodel). Placer ce fichier à la racine du projet.

### Suivi GOTURN

Le fichier d'architecture `goturn.prototxt` est inclus à la racine du dépôt. Le poids `goturn.caffemodel` est volumineux et n'est pas versionné. Le dépôt [opencv_extra, répertoire testdata/tracking](https://github.com/opencv/opencv_extra/tree/c4219d5eb3105ed8e634278fad312a1a8d2c182d/testdata/tracking) fournit ce modèle sous forme de quatre morceaux `goturn.caffemodel.zip.001` à `.004`. Télécharger les quatre morceaux, les concaténer dans l'ordre, puis extraire l'archive pour obtenir `goturn.caffemodel`. Placer ce fichier à la racine du projet.

### Images et vidéos d'exercice

Les cellules d'exemple utilisent notamment `Image.jpeg`, `Apollo11.jpeg`, `mont.jpeg`, `buildingWindows.jpeg`, `buildingWind.jpeg`, `coca-cola-logo.jpeg`, `background.jpeg`, `videosRailley.mp4` et un dossier `images/` pour le panorama. Fournir ces médias localement avec les noms attendus, ou modifier les chemins dans les cellules correspondantes.

Vérifier le dossier de travail et les fichiers requis depuis le notebook :

```python
from pathlib import Path

print("Dossier courant :", Path.cwd())
print("Modèle visage :", Path("deploy.prototxt").is_file())
print("Poids visage :", Path("res10_300x300_ssd_iter_140000_fp16.caffemodel").is_file())
print("Modèle GOTURN :", Path("goturn.prototxt").is_file())
print("Poids GOTURN :", Path("goturn.caffemodel").is_file())
```

## Lancer les démonstrations

1. Ouvrir `getting_started.ipynb` dans PyCharm et choisir le kernel du projet.
2. Exécuter les cellules de haut en bas pour les exercices qui partagent des variables, ou exécuter uniquement la section voulue après avoir chargé ses fichiers d'entrée.
3. Pour la détection de visages, lancer la cellule correspondante. Elle ouvre la caméra d'indice `0`; appuyer sur Échap pour fermer la fenêtre.
4. Pour GOTURN, lancer la cellule de suivi vidéo. Dans la fenêtre de sélection, cliquer-glisser autour de la cible de la première trame puis appuyer sur Entrée. La fenêtre affiche le suivi ; `q` ou Échap arrête le traitement. La sortie est enregistrée sous `car_tracked.mp4`.
5. Pour le panorama et le HDR, fournir les images correspondantes et vérifier les chemins, l'ordre des images et, pour le HDR, les temps d'exposition réels.

Les fenêtres `cv2.imshow` sont des fenêtres OpenCV externes au notebook. Sous Windows, le backend DirectShow (`cv2.CAP_DSHOW`) peut être utilisé pour la webcam si le backend par défaut ne l'ouvre pas.

## Dépendances système et limites

Les modules `os`, `sys`, `glob`, `math`, `time`, `pathlib`, `zipfile` et `urllib` utilisés dans le notebook font partie de la bibliothèque standard de Python ; ils n'ont pas besoin d'être installés avec pip. Le notebook utilise aussi `IPython.display`, fourni avec `ipykernel`.

Les cellules qui utilisent des fichiers absents échoueront jusqu'à ce que ces fichiers soient ajoutés ou que leurs chemins soient modifiés. Les performances dépendent de la caméra, du processeur, de la résolution et du backend vidéo. Le suivi GOTURN peut perdre sa cible en cas d'occultation ou de mouvement important.

## Git

`.gitignore` exclut les images, vidéos, poids de modèles et archives volumineuses. Git ignore les nouveaux fichiers correspondants, mais ne cesse pas automatiquement de suivre ceux déjà ajoutés à l'index. Les médias déjà suivis dans ce dépôt restent donc suivis jusqu'à leur retrait explicite de l'index.

