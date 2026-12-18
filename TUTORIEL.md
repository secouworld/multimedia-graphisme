# Tutoriel : réaliser une illustration avec Krita

Ce guide accompagne le dépôt **multimedia-graphisme** avec un premier flux de
travail reproductible : préparer un brief, créer une illustration en couches,
conserver le fichier modifiable et exporter une copie partageable.

**Logiciel :** Krita, projet libre sous GNU GPL-3.0.  
**Coût :** le téléchargement stable depuis le site officiel est gratuit. Les
versions proposées dans certaines boutiques sont facultatives et peuvent être
payantes.  
**Vérification des liens et de la licence :** 2026-12-18.

## 1. Télécharger Krita sans passer par une boutique

1. Ouvrir la [page de téléchargement officielle](https://krita.org/en/download/).
2. Choisir la version stable correspondant à Windows, macOS ou Linux et suivre
   les instructions d’installation de la page.
3. Éviter les versions « Next nightly » pour un premier projet : la page les
   décrit comme des versions quotidiennes destinées aux essais.
4. Consulter le [manuel officiel de démarrage](https://docs.krita.org/en/user_manual/getting_started.html)
   si l’installation ou l’interface diffère selon le système.

Le dépôt amont et sa licence sont consultables sur
[KDE/krita](https://github.com/KDE/krita) et dans son fichier
[COPYING](https://github.com/KDE/krita/blob/master/COPYING). La GPL-3.0 porte
sur le logiciel; elle ne détermine pas les droits des illustrations, polices,
brosses ou images que vous importez.

## 2. Préparer le projet

1. Copier le [brief d’illustration](templates/brief-illustration.md) dans le
   dossier de votre projet et compléter les champs avant de dessiner.
2. Réunir uniquement des images, polices et brosses que vous avez créées ou
   dont la licence autorise l’usage prévu. Garder leur attribution et leurs
   conditions avec le projet.
3. Dans Krita, choisir **Fichier > Nouveau** (raccourci `Ctrl+N`).
4. Pour une image destinée à l’écran, choisir un format paysage comme
   **1600 × 900 pixels**, en **RGB**, **8 bits par canal**. Pour une impression,
   sélectionner le format papier voulu et vérifier la résolution avec
   l’imprimeur; le manuel donne A4 à 300 ppi comme exemple.

Les dimensions et la résolution influent sur la mémoire utilisée. Si Krita
devient lent, réduire la taille du document et fermer les autres fichiers
volumineux.

## 3. Dessiner sans perdre les étapes

1. Enregistrer tout de suite le document avec **Fichier > Enregistrer sous**
   au format natif `.kra`, par exemple `illustration.kra`.
2. Dans le panneau **Calques**, créer des calques de peinture distincts pour
   l’esquisse, les couleurs et les détails. Les calques permettent de corriger
   une partie sans repeindre les autres.
3. Choisir un préréglage dans **Préréglages de brosses** (touche `F6` si le
   panneau n’est pas visible), puis tracer une première forme simple. La touche
   `E` active ou désactive le mode gomme du pinceau courant.
4. Renommer les calques avec des noms explicites, par exemple `esquisse`,
   `couleurs` et `détails`; masquer l’esquisse quand elle n’est plus utile.
5. Enregistrer régulièrement avec `Ctrl+S`. Garder le `.kra` en couches comme
   fichier de travail; ne l’écrasez pas avec une exportation aplatie.

Le manuel détaille la [création du document et l’enregistrement](https://docs.krita.org/en/user_manual/getting_started/starting_krita.html)
ainsi que les [calques et masques](https://docs.krita.org/en/reference_manual/layers_and_masks.html).

## 4. Exporter une copie pour le Web

1. Enregistrer le `.kra` et conserver une copie intacte.
2. Utiliser **Fichier > Enregistrer sous** pour créer un nouveau `.png` ou
   `.jpg`; ne pas remplacer le fichier `.kra`.
3. Choisir **PNG** pour les aplats, le pixel-art ou la transparence; choisir
   **JPEG** pour une peinture riche en couleurs sans transparence.
4. Si l’image doit rester transparente, exporter en PNG avec le canal alpha
   conservé.
5. Rouvrir l’image exportée pour contrôler le cadrage, les couleurs et la
   transparence avant de la partager.

Le [tutoriel officiel d’export Web](https://docs.krita.org/en/tutorials/saving-for-the-web.html)
décrit également la conversion en sRGB et le redimensionnement. Suivre ces
étapes seulement si elles conviennent à la destination et garder le `.kra`
original pour reprendre le travail.

## 5. Contrôle avant partage

- Le fichier `.kra` s’ouvre et contient les calques attendus.
- L’export s’ouvre dans une autre visionneuse et a les bonnes dimensions.
- Les ressources importées ont une provenance et une licence notées dans le
  brief ou dans un fichier d’attributions.
- L’image ne contient pas de donnée personnelle ni d’élément utilisé sans
  autorisation.

## Sources vérifiées

- [Téléchargement officiel Krita](https://krita.org/en/download/) — téléchargement stable, versions d’essai et versions de boutique.
- [Manuel Krita : démarrage](https://docs.krita.org/en/user_manual/getting_started.html) — 2026-12-18.
- [Manuel Krita : création et enregistrement](https://docs.krita.org/en/user_manual/getting_started/starting_krita.html) — 2026-12-18.
- [Manuel Krita : calques et masques](https://docs.krita.org/en/reference_manual/layers_and_masks.html) — 2026-12-18.
- [Manuel Krita : export pour le Web](https://docs.krita.org/en/tutorials/saving-for-the-web.html) — 2026-12-18.
- [Dépôt KDE/krita](https://github.com/KDE/krita) et [licence COPYING](https://github.com/KDE/krita/blob/master/COPYING) — GPL-3.0, contrôlée le 2026-12-18.
