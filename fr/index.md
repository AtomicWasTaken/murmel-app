# Murmel

> Murmel est l’app de dictée gratuite pour Mac et Linux. Elle écrit avec toi dans toutes les apps, sans les euh et avec les virgules au bon endroit.

Gratuit. Pour macOS 26 sur Apple Silicon, aussi pour Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/fr/

## Télécharger

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## Ce que deviennent tes données

- **Enregistrement:** Supprimé après chaque dictée, sauf si tu le gardes pour le faire réécouter. Après un plantage, Murmel s’en sert pour récupérer ton texte.
- **Fenêtre:** Pendant la dictée, Murmel lit ce qui est autour pour bien écrire les noms. Rien n’en est enregistré, et les champs de mot de passe sont ignorés.
- **Historique:** Il se trouve dans ton dossier utilisateur. Tu peux le supprimer à tout moment.
- **Internet:** Seulement pour télécharger une fois les modèles de voix et d’IA, chercher les mises à jour et quand tu dictes une recherche web. La recherche de mises à jour peut être désactivée.

## Touches

- **Dicter:** Maintiens, parle, relâche. Le texte apparaît là où se trouve ton curseur. Mac: fn. Linux: Ctrl droite.
- **Mains libres:** Relâche et continue de parler. Appuie encore une fois sur la touche de dictée pour finir. Mac: fn + Espace. Linux: Ctrl droite + Espace.
- **Donner un ordre:** Maintiens et dis ce qui doit se passer. « Rends ça plus court » modifie ta dernière dictée. Mac: fn + ⌃. Linux: Ctrl droite + Ctrl gauche.
- **Réécrire:** Sélectionne un texte, appuie et choisis : plus court, plus formel ou en liste. Mac: ⌃ + ⌘ + U. Linux: Ctrl + Super + U.
- **Coller à nouveau:** Place ta dernière dictée à un autre endroit. Mac: ⌃ + ⌘ + V. Linux: Ctrl + Super + V.
- **Note:** Ouvre une petite fenêtre pour tout ce qui n’a pas encore de place. Mac: ⌃ + ⌘ + M. Linux: Ctrl + Super + M.

## Questions et réponses

### De quel ordinateur ai-je besoin ?

Un Mac avec Apple Silicon et macOS 26 ou plus récent. Ou Linux avec glibc 2.39 ou plus récent, par exemple Arch, Fedora ou Ubuntu à partir de 24.04. Les deux versions savent faire la même chose.

### À quoi sert l’IA ?

Elle démêle les lapsus, trouve le bon ton et modifie le texte à la demande. Sur Mac, Murmel utilise Apple Intelligence ou un modèle téléchargé, sous Linux un modèle téléchargé. Elle ne tourne que sur ton ordinateur. Sans elle, Murmel supprime quand même les mots de remplissage et suit ton dictionnaire.

### Ça marche sans internet ?

Oui, une fois les modèles téléchargés. La reconnaissance vocale prend jusqu’à 574 Mo. Si tu veux l’IA, il faut compter 3,4 ou 5,2 Go de plus.

### Quelles langues comprend-il ?

Murmel est optimisé pour le français, l’anglais, l’allemand, l’espagnol, l’italien et le portugais du Brésil, y compris pour les commandes vocales et l’app elle-même. Tu choisis jusqu’à trois langues et Murmel reconnaît celle que tu parles. Il en écrit d’autres, comme le néerlandais ou le polonais, mais les nettoie moins à fond.

### Ça marche vraiment dans toutes les apps ?

Murmel peut insérer du texte presque partout, sauf dans les champs de mot de passe. Reprendre les noms de la fenêtre et apprendre de nouveaux mots fonctionne dans les apps qui partagent leur texte avec les fonctions d’accessibilité. Sous Linux, Murmel apprend aussi dans d’autres apps comme Discord en suivant tes touches jusqu’à deux minutes après l’insertion. Modifier la dernière dictée ne marche pas dans les terminaux.

### Pourquoi faut-il des autorisations ?

Le micro pour écouter, l’accessibilité pour insérer le texte et remarquer la touche. Si tu veux, tu peux ajouter le presse-papiers pour conserver ce que tu avais copié. Sous Linux, Murmel t’ajoute au groupe input pour remarquer la touche de dictée. Cela vaut alors pour tous les programmes que tu lances : eux aussi pourraient lire ton clavier.
