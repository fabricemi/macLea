# Génération d'images avec un modèle de diffusion (Deep Learning)

## Présentation

Ce projet consiste à implémenter et entraîner un modèle de diffusion (*Diffusion Model*) avec **Python et Keras** afin de générer de nouvelles images de fleurs.

Le modèle apprend progressivement à supprimer le bruit ajouté aux images d'entraînement. Une fois entraîné, il est capable de générer de nouvelles images en partant d'un bruit aléatoire.

## Objectifs

- Comprendre le fonctionnement des modèles de diffusion.
- Découvrir le processus de diffusion directe (*Forward Diffusion*).
- Implémenter une architecture U-Net avec des blocs résiduels.
- Entraîner un réseau de neurones à prédire le bruit.
- Générer de nouvelles images à partir de bruit aléatoire.
- Visualiser l'évolution des images pendant l'entraînement.

## Technologies utilisées

- **Python** : langage de programmation.
- **Keras** : construction et entraînement du modèle.
- **Matplotlib** : visualisation des résultats.
- **NumPy** : manipulation des données numériques.
- **Google Colab** : environnement d'exécution.

## Jeu de données

Le projet utilise le dataset **Oxford Flowers 102**, qui contient des images de fleurs réparties en 102 catégories.

Les images sont :
- Redimensionnées en 128 × 128 pixels.
- Chargées par lots de 32 images.
- Utilisées sans leurs étiquettes, car le modèle apprend à partir des images elles-mêmes.

Source : [Oxford 102 Flowers Dataset](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/)

## Architecture du modèle

L'architecture repose sur un réseau de type **U-Net**, composé de trois grandes parties :

1. **Phase descendante (Downsampling)** : extraction des caractéristiques et réduction progressive de la résolution des images.
2. **Phase centrale (Middle)** : traitement des caractéristiques extraites.
3. **Phase ascendante (Upsampling)** : reconstruction de la résolution initiale grâce aux connexions de saut (*Skip Connections*).

Les blocs résiduels (*Residual Blocks*) facilitent l'apprentissage en conservant une connexion directe entre les entrées et les sorties des blocs.

## Fonctionnement du modèle

Le processus repose sur plusieurs étapes :

1. **Normalisation** : les images sont normalisées avant leur utilisation.
2. **Ajout du bruit** : un bruit aléatoire est ajouté aux images selon un instant de diffusion choisi aléatoirement.
3. **Prédiction du bruit** : le réseau U-Net apprend à prédire le bruit ajouté.
4. **Calcul de la perte** : la prédiction est comparée au bruit réel à l'aide de l'erreur absolue moyenne (*Mean Absolute Error*).
5. **Génération** : après entraînement, le modèle part d'un bruit pur et le débruite progressivement pour produire de nouvelles images.

## Calendrier de diffusion

Le modèle utilise un calendrier de diffusion cosinus (*Cosine Diffusion Schedule*) pour calculer les taux de signal et de bruit en fonction du temps.

- Le taux de signal diminue progressivement.
- Le taux de bruit augmente progressivement.
- La somme des carrés des deux taux reste égale à 1.

## Entraînement

Configuration utilisée :

| Paramètre | Valeur |
|---|---|
| Taille des images | 128 × 128 |
| Taille des lots | 32 |
| Architecture | U-Net |
| Largeurs des couches | 32, 64, 96, 128 |
| Profondeur des blocs | 2 |
| Optimiseur | AdamW |
| Taux d'apprentissage initial | 0.001 |
| Nombre d'époques | 100 |
| Fonction de perte | Mean Absolute Error |

Une visualisation des images générées est effectuée à la fin de chaque époque.

Les meilleurs poids du modèle sont sauvegardés dans le fichier :

`diffusion_model.weights.h5`

## Exécution sur Google Colab

1. Ouvrir le notebook dans Google Colab.
2. Exécuter les cellules dans l'ordre.
3. Laisser le dataset se télécharger et se charger.
4. Lancer l'entraînement.
5. Observer les images générées à chaque époque.
6. Récupérer le fichier des poids sauvegardés.

## Résultat attendu

À la fin de l'entraînement, le modèle doit être capable de générer de nouvelles images ressemblant statistiquement aux fleurs présentes dans le dataset d'entraînement.

La qualité des générations dépend notamment de la durée d'entraînement, de l'architecture et des paramètres utilisés.

## Conclusion

Ce projet permet de mettre en pratique les concepts fondamentaux des modèles de diffusion : ajout progressif de bruit, apprentissage de la prédiction du bruit et débruitage progressif pour générer de nouvelles images.

Il constitue une introduction pratique aux modèles génératifs modernes, notamment aux architectures utilisées dans des modèles plus avancés comme Stable Diffusion.