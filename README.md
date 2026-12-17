# Loire Kayak — widget Android 4×2

Projet source d'un widget Android natif pour l'écran d'accueil (Redmi / HyperOS).

## Données affichées
- Débit instantané de la Loire à Bas-en-Basset : station Hub'Eau `K055001011`.
- Débit instantané du Lignon au Pont de Lignon : station débitmétrique `K046301001`.
- Tendance calculée entre les deux dernières observations reçues.
- Météo actuelle du secteur Bas-en-Basset : température, vent et précipitations.

Les débits Hub'Eau sont reçus en litres/seconde et convertis en m³/s. Les données hydrométriques sont quasi temps réel, mais la fréquence dépend de la station et du producteur. La météo vient d'Open-Meteo.

## Important — navigation kayak
Ce widget est un tableau de suivi, pas un feu vert de navigation. Il ne calcule pas de seuil de sécurité, ne remplace pas Vigicrues / RiverApp, et ne tient pas compte des obstacles, lâchers de barrage, embâcles, portages ou conditions locales. Une tendance calculée sur deux observations peut être trompeuse si les mesures sont espacées ou non qualifiées.

## Construire l'application
Ce dossier est un projet Android Studio :
1. Installer Android Studio sur un ordinateur.
2. Ouvrir le dossier `LoireKayakWidget`.
3. Laisser Android Studio synchroniser Gradle et installer le SDK Android 35 si demandé.
4. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Installer l'APK généré sur le Redmi.
6. Sur l'écran d'accueil : appui long > Widgets > **Loire Kayak**. Ajouter puis redimensionner en 4×2 si le lanceur le permet.

Le widget s'actualise au mieux toutes les 30 minutes selon les règles Android et peut être actualisé manuellement en touchant sa surface.

## Sources
- Hub'Eau Hydrométrie : https://hubeau.eaufrance.fr/page/api-hydrometrie
- Station Loire Bas-en-Basset : https://id.eaufrance.fr/StationHydro/K055001011
- Station débitmétrique Lignon Pont de Lignon : https://hydro.eaufrance.fr/stationhydro/K046301001/fiche
- Open-Meteo : https://open-meteo.com/en/docs

## Limites de cette première version
- Le point météo est un point de référence dans le secteur de Bas-en-Basset, pas une mesure au bord de l'eau sur tout le parcours.
- La météo affichée est la météo actuelle, pas encore les rafales ni les prévisions heure par heure.
- Le widget n'affiche pas de valeur si une station ne renvoie pas de mesure récente.
- Vérifier les autorisations de données et la qualité des mesures avant de se fier aux chiffres.


## Compilation cloud (sans Android Studio)
Le dépôt contient `.github/workflows/build-apk.yml`.
1. Créer un dépôt GitHub vide.
2. Envoyer tout le contenu de ce dossier dans le dépôt (branche `main`).
3. Ouvrir l'onglet **Actions** du dépôt.
4. Sélectionner **Build Loire Kayak APK**, puis **Run workflow** si le lancement automatique n'a pas déjà démarré.
5. Ouvrir l'exécution terminée et télécharger l'artefact **loire-kayak-debug-apk**.
6. Décompresser l'artefact : `app-debug.apk` est le fichier à installer sur Android.

Il s'agit d'un APK debug non publié sur le Play Store. Android peut demander d'autoriser l'installation depuis le navigateur ou le gestionnaire de fichiers.
