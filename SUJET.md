# AI FIRST — Meetup 14/12 — Pellicule

**Le sujet : Pellicule, l'appareil photo jetable de la soirée, en version numérique. Chaque invité photographie depuis son téléphone, l'organisateur récupère toute la soirée.**

> Brief du meetup AI First du 14/12 : une application web où chaque invité d'une soirée envoie ses photos depuis son téléphone, sans compte, dans une galerie partagée et un mur de fin de soirée. Thème de fond : l'hébergement, avec Supabase.

- **Document** : Brief du build
- **Format** : Talk produit et technique, 2 heures de build, démos de 3 à 4 minutes. Quatre paliers, plus un bonus.
- **Thème de fond** : L'hébergement. Où vivent l'application, les photos et la liste des photos.
- **Périmètre** : Une application web pour une soirée : création de la soirée, envoi de photos par les invités, galerie partagée, mur de fin de soirée.
- **Hors périmètre** : Application mobile à installer depuis un store, paiement, retouche des photos, vidéos, commentaires et likes, plusieurs organisateurs par soirée.
- **Imposé** : Les photos et la liste des photos vivent sur Supabase. L'application est publiée en ligne (Bailey ou l'hébergeur de votre choix). Le reste est libre : le design, l'outil d'IA, la façon de construire.
- **Votre outil** : AI First ne fournit pas l'IA. Vous venez avec votre outil et votre abonnement (Claude, ChatGPT, Codex, Cursor ou un autre).
- **Prérequis** : Un compte Supabase, un projet créé, son adresse et sa clé publique. Un téléphone chargé. Voir § 00.

---

## § 00 — Avant de commencer

Le palier 0, à faire avant le top départ si possible : trois minutes pour avoir votre serveur. Supabase vous donne une base de données et un stockage de fichiers en ligne, gratuitement. Chacun crée le sien.

1. **Créez votre compte** sur [supabase.com](https://supabase.com), avec GitHub ou une adresse e-mail.
2. **Créez un projet** : un nom, un mot de passe pour la base, une **région européenne** (Paris ou Francfort). Par exemple « pellicule-lea ».
3. **Copiez deux valeurs** : l'adresse du projet et sa clé publique. Gardez-les prêtes à être données à votre agent.
4. **Chargez votre téléphone.** Il sert à tester votre application en 4G, et à envoyer des photos dans celles de vos voisins.
5. **Le Discord d'AI First**, sur [discord.gg/U8QgjnDsn](https://discord.com/invite/U8QgjnDsn), pour les questions pendant le build et le partage de votre application à la fin.

### Ce qu'il faut savoir

| Point | Détail |
| --- | --- |
| C'est fait quand | Vous avez l'adresse du projet et sa clé publique sous la main. |
| La clé publique, pas la clé secrète | La clé publique de Supabase peut vivre dans la page. La clé secrète (service role) ne doit jamais apparaître dans l'application. |
| Le gratuit suffit | Deux projets actifs au maximum sur l'offre gratuite. Un projet gratuit inactif pendant une semaine est mis en pause. |
| AI First ne fournit pas l'IA | Vous venez avec votre outil et votre abonnement. |

> **Le réflexe du soir** — Gardez une copie de la version qui tourne avant chaque gros changement. **Une application cassée à 1:58 ne passe pas en démo**, une version plus simple qui marche, si.

---

## § 01 — Esprit de l'exercice

Aujourd'hui, chaque invité a un appareil photo dans la poche. Les photos sont instantanées, mais elles restent éparpillées : chacun garde les siennes, le groupe WhatsApp les compresse et les noie dans les messages. La mariée ne verra jamais la photo prise par sa tante.

**La promesse de Pellicule :** chaque invité est photographe, et à la fin l'organisateur récupère la soirée vue par tout le monde. Rien à installer, aucun compte pour les invités, et les photos arrivent pendant la soirée.

### Parti pris #1 — Est-ce que la tante y arrive ?

Chaque décision du build se teste avec cette seule question. L'invité scanne, photographie, voit : trois gestes, pas un de plus. Au-delà, la tante abandonne.

### Parti pris #2 — Trois choses à héberger

L'application (la page qui s'affiche), les photos (des fichiers, dans un bucket) et la liste qui dit quelle photo appartient à quelle soirée (une table de la base de données). Les photos et la liste vivent sur Supabase : c'est imposé. Où vit l'application, c'est votre choix.

### Parti pris #3 — Une version simple qui marche

À la fin de chaque palier, l'application tourne. Vous pouvez vous arrêter n'importe quand : une version simple qui marche passe en démo, une version ambitieuse cassée ne passe pas.

## § 02 — La mise en situation

*Sur les tables de mariage, il y avait un appareil photo jetable.*

Une poignée de poses, pas d'écran, pas de retouche. L'oncle s'en emparait, les enfants aussi, la grand-mère s'y mettait entre deux plats. Il capturait ce que le photographe officiel ne voit jamais : la table du fond, la piste à 2 h du matin, le gâteau vu à hauteur d'enfant.

Le défaut du jetable, c'était l'attente. Ramasser les appareils le lendemain, les faire développer, découvrir un mois plus tard une soirée à moitié floue.

L'organisatrice d'aujourd'hui veut les deux : que tout le monde participe, comme avec le jetable, et que les photos arrivent pendant la soirée, au même endroit, sans courir après personne le lendemain.

**C'est le besoin. À vous de le faire exister.**

## § 03 — Les paliers

Quatre paliers, calés sur le chrono du deck : la galerie à 0:30, en ligne à 1:15, la soirée protégée à 1:35, le mur à 2:00. Chacun se termine par un critère qui se vérifie à l'écran ou sur un téléphone. Le mode cave et les autres bonus sont pour qui a fini.

1. **La galerie** — 0:30
2. **En ligne** — 1:15
3. **La soirée protégée** — 1:35
4. **Le mur** — 2:00
5. **Bonus** — Le mode cave, et d'autres au choix

---

## Palier 1 — La galerie — 0:30

À la fin de ce palier, une photo envoyée depuis votre ordinateur arrive dans Supabase et s'affiche dans une galerie, avec les précédentes.

### Fonctionnalités

- **Envoyer une photo.** Une page permet d'envoyer une photo.
- **La voir dans la galerie.** La photo envoyée apparaît dans une galerie, avec les précédentes.
- **La ranger au bon endroit.** Les photos sont rangées dans un bucket Supabase, pas dans la page ni dans le navigateur.

### Règles de gestion — Palier 1

| Domaine | Règle |
| --- | --- |
| Fichiers | Le fichier de la photo va dans le stockage de fichiers (un bucket). Il ne va pas dans la base de données. |
| Liste | La base garde des lignes de texte : qui, quand, quelle soirée, et le chemin de la photo dans le bucket. |
| Bucket | Le bucket n'accepte que des images, avec une taille maximale par fichier (par exemple 5 Mo). |
| Rechargement | Les photos sont toujours là après un rechargement de la page : elles ne vivent pas dans le navigateur. |
| Clé | Seule la clé publique de Supabase figure dans la page. La clé secrète (service role) n'apparaît nulle part dans l'application. |

> **C'est fait quand** — Vous envoyez trois photos depuis votre ordinateur et les voyez toutes les trois dans la galerie après un rechargement de la page.

---

## Palier 2 — En ligne — 1:15

Sur votre ordinateur, ça marche. Sur le téléphone de votre voisin, en 4G, plus rien. À la fin de ce palier, n'importe quel invité ouvre votre soirée d'un scan.

### Fonctionnalités

- **Publier.** L'application est publiée à une adresse publique, sur Bailey ou l'hébergeur de votre choix.
- **Afficher un QR code.** L'application affiche un QR code qui mène à la soirée.
- **Envoyer depuis un téléphone.** Un invité peut envoyer une photo depuis son téléphone, en 4G, sans être sur le wifi de la salle.

### Règles de gestion — Palier 2

| Domaine | Règle |
| --- | --- |
| Adresse | L'adresse s'ouvre depuis un autre appareil que le vôtre, hors du wifi de la salle. |
| Sans compte | L'invité qui scanne arrive directement sur la soirée, sans application à télécharger ni compte à créer. |
| Trois gestes | Scanner, photographier, voir. L'invité envoie une photo en trois gestes au plus, depuis son téléphone. |
| Photo | Sur le téléphone, l'invité peut prendre une photo ou en choisir une dans sa galerie. |
| Téléphone | La page se lit et s'utilise sur un écran de téléphone, sans zoomer. |

> **C'est fait quand** — Votre voisin scanne votre QR code avec son téléphone en 4G, envoie une photo, et vous la voyez arriver dans votre galerie.

---

## Palier 3 — La soirée protégée — 1:35

L'organisateur garde la main sur sa soirée : c'est lui qui décide ce qui reste en ligne. À la fin de ce palier, chaque action (voir, envoyer, supprimer) a sa règle d'accès, et seule la bonne personne passe.

### Fonctionnalités

- **Fermer la galerie.** La galerie d'une soirée n'est visible qu'avec le lien ou le code de cette soirée.
- **Garder l'invité sans compte.** Un invité peut envoyer et voir les photos sans créer de compte.
- **Réserver la suppression.** Seul l'organisateur peut supprimer une photo. Il se connecte avec un compte.
- **Séparer les soirées.** Les photos d'une soirée ne sont pas visibles depuis une autre soirée.

### Règles de gestion — Palier 3

| Domaine | Règle |
| --- | --- |
| Règles d'accès | Supabase refuse tout par défaut une fois la sécurité activée. Chaque action (voir, envoyer, supprimer) a sa règle. |
| Tout passe | Une règle qui laisse tout passer « pour que ça marche » annule ce palier. |
| Photos | La protection vaut pour les fichiers comme pour la liste : connaître l'adresse d'une photo d'une autre soirée ne suffit pas à la voir. |
| E-mails | Sans serveur d'e-mails à vous, Supabase n'envoie que deux e-mails par heure pour tout le projet. Ce soir, la confirmation par e-mail est désactivée dans les réglages de l'authentification. |
| Accès | **À TRANCHER (participant) :** le lien ou le code ? Un lien qui contient la soirée ouvre tout d'un scan, mais quiconque reçoit le lien transféré entre aussi. Un code à saisir ajoute un geste à l'invité, et la tante doit le trouver quelque part sur la table. Choisissez, et sachez dire ce que vous avez protégé. |

> **C'est fait quand** — Un voisin qui n'a pas le code ne voit aucune photo, et un invité qui a le code ne peut pas en supprimer.

---

## Palier 4 — Le mur — 2:00

En fin de soirée, le mur s'allume. Ce soir, la salle joue la soirée : à la démo, chaque mur montre l'événement vu par tout le monde.

### Fonctionnalités

- **Passer en plein écran.** Un mode plein écran affiche les photos de la soirée, en grand, qui défilent.
- **Voir arriver les nouvelles.** Les nouvelles photos y apparaissent sans recharger la page.

### Règles de gestion — Palier 4

| Domaine | Règle |
| --- | --- |
| Soirée | Le mur ne montre que les photos de sa soirée. |
| Direct | Une photo envoyée par un invité apparaît sur le mur sans que personne touche à l'écran. |
| Grand écran | Le mur se lit de loin : il est fait pour l'écran de la salle, pas pour un ordinateur portable. |

> **C'est fait quand** — Le mur tourne sur l'écran de la salle pendant votre démo.

---

## Palier 5 — Bonus — Le mode cave, et d'autres au choix

**Le mode cave.** La soirée a lieu dans une salle sans réseau. L'invité photographie quand même : ses photos attendent sur son téléphone et partent dès que le réseau revient.

• Les photos prises hors réseau sont gardées sur le téléphone, avec un statut « en attente ».
• L'application s'ouvre même sans réseau, une fois chargée une première fois.
• L'invité voit combien de photos attendent l'envoi.
• L'application peut être ajoutée à l'écran d'accueil du téléphone.

*C'est fait quand une photo prise en mode avion arrive dans la galerie après le retour du réseau.*

**Autres bonus, au choix.**

• **Le téléchargement** : l'organisateur récupère toutes les photos de la soirée en un clic.
• **La compression** : les photos sont réduites avant l'envoi, pour aller plus vite en 4G et prendre moins de place.
• **La purge** : les photos sont supprimées automatiquement 30 jours après la soirée. Des photos de personnes sont des données personnelles.
• **La modération** : l'organisateur masque une photo du mur sans la supprimer.

---

## § 04 — Pour qui

Deux personnes, deux besoins. Chaque décision du build se teste avec une seule question : **est-ce que la tante y arrive ?**

|  | L'organisateur |
| --- | --- |
| Qui | La mariée, l'hôte du réveillon, la personne qui fête son anniversaire. |
| Ce qu'il veut | Récupérer toutes les photos sans courir après personne. |
| Ses contraintes | Garde la main sur sa soirée : c'est lui qui décide ce qui reste en ligne. |
| Sa question | « Est-ce que j'ai bien toutes les photos ? » |

|  | L'invité |
| --- | --- |
| Qui | La tante, le cousin, l'ado, le collègue. |
| Ce qu'il veut | Participer en trois gestes, depuis son téléphone. |
| Ses contraintes | Souvent en 4G, parfois un verre à la main, aucune envie de créer un compte. |
| Sa question | « Je scanne, et après ? » |

---

## § 05 — Les parcours

### L'organisateur

1. **Il crée sa soirée** : un nom et une date. L'application lui donne un lien et un QR code.
2. **Il pose le QR code** : imprimé sur les tables, affiché à l'entrée, envoyé aux invités.
3. **Il voit arriver les photos** pendant la soirée, dans une galerie qui se remplit.
4. **Il allume le mur** : les photos de tous défilent sur l'écran de la salle.
5. **Il récupère tout** le lendemain, au même endroit, sans relancer personne.

### L'invité

1. **Il scanne** le QR code sur la table. La soirée s'ouvre directement, sans application à télécharger ni compte à créer.
2. **Il photographie** : il prend une photo ou en choisit une dans son téléphone, puis l'envoie.
3. **Il voit** sa photo apparaître avec celles des autres invités.

Trois gestes, pas un de plus. Au-delà, la tante abandonne.

---

## § 06 — Ce soir, la salle joue la soirée

Pendant le build, envoyez des photos du meetup dans les applications de vos voisins. À la démo, chaque mur montre l'événement vu par tout le monde.

---

## § 07 — Ce qu'il faut savoir

| Point | Détail |
| --- | --- |
| Trois choses à héberger | L'application (la page qui s'affiche), les photos (des fichiers, dans un bucket) et la liste qui dit quelle photo appartient à quelle soirée (une table de la base de données). |
| Les photos ne vont pas dans la base | La base garde des lignes de texte : qui, quand, quelle soirée, et le chemin de la photo. Le fichier lui-même va dans le stockage de fichiers (le blob storage). |
| La clé publique, pas la clé secrète | La clé publique de Supabase peut vivre dans la page. La clé secrète (service role) ne doit jamais apparaître dans l'application. |
| Les règles d'accès | Supabase refuse tout par défaut une fois la sécurité activée. Chaque action (voir, envoyer, supprimer) a sa règle. Une règle qui laisse tout passer « pour que ça marche » annule le palier 3. |
| Deux e-mails par heure | Sans serveur d'e-mails à vous, Supabase n'envoie que deux e-mails par heure pour tout le projet (confirmations d'inscription, mots de passe oubliés, liens magiques). Ce soir, désactivez la confirmation par e-mail dans les réglages de l'authentification, sinon votre troisième test d'inscription échouera. |
| Les limites du gratuit | 1 Go de stockage au total, 50 Mo maximum par fichier, deux projets actifs. Un projet gratuit inactif pendant une semaine est mis en pause. |
| Le bucket | Limitez-le aux images, avec une taille maximale par fichier (par exemple 5 Mo). |

---

## § 08 — Terminé veut dire

- L'application est en ligne, à une adresse publique.
- Un invité envoie une photo depuis son téléphone, en 4G, en trois gestes au plus.
- La photo apparaît dans la galerie de la soirée.
- Aucun compte n'est demandé à l'invité.
- Les photos vivent dans Supabase, pas dans la page.
- Il est possible de montrer la soirée sur grand écran.

Tout le reste est libre.

---

## § 09 — Les démos

Trois à quatre minutes par projet. Cinq choses à montrer, dans cet ordre.

### La grille de démo

1. **Votre soirée**, en une phrase.
2. **Le parcours de l'invité, en direct** : un voisin scanne et envoie une photo.
3. **Où vit quoi** : l'application, les photos, la liste.
4. **Le palier atteint**, et ce qui vous a bloqué.
5. **Votre méthode** : l'outil utilisé, ce que vous avez demandé à l'agent, ce que vous referiez autrement.

La section « Présenter votre projet » donne le prompt qui prépare votre slide. Postez-la sur le [Discord](https://discord.com/invite/U8QgjnDsn) avec l'adresse de votre application.

---

AI First, édition 14, chez EVER-T · [aifirsthq.fr](https://aifirsthq.fr) · [discord.gg/U8QgjnDsn](https://discord.com/invite/U8QgjnDsn)

Références : documentation Supabase (Storage, Row Level Security, Auth) · tarifs et limites de l'offre gratuite Supabase.
