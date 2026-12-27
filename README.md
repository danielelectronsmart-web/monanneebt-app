# 📘 Mon année BT

**Une appli gratuite et open source pour les élèves** : organiser son année scolaire, prendre ses cours en photo ou à la voix, et réviser avec une équipe d'intelligences artificielles.

Créée par **BAYILE Jean Daniel**, élève en BT Électronique à Abidjan 🇨🇮.

## ✨ Fonctions

**S'organiser**
- 🗓️ **Emploi du temps** importé depuis une simple photo (l'IA remplit tout).
- 📊 **Notes /20**, moyennes, note à viser au prochain devoir.
- 🔔 **Rappels** sur le téléphone, même appli fermée.
- 🧠 **Révision espacée**, objectifs, série de jours, bilan de la semaine, carte de ton année.

**Prendre ses cours**
- 📷 **En photo** : l'IA transcrit le texte. Les schémas sont découpés automatiquement, ou à la main au doigt (cadre réglable, pivot), ajustables à tout moment, et l'IA peut les redessiner proprement. Aucun schéma ne disparaît : si l'IA ne donne pas de cadre, la photo entière s'affiche à sa place, et un bouton « Chercher les schémas » relance la détection. **Sans connexion**, les photos sont gardées (« pas encore lue ») et lues toutes seules quand Internet revient, avec « Réessayer » et « Recommencer ». Partout où l'on ajoute une photo, tu choisis entre **l'appareil photo** et **ta galerie** (jusqu'à 8 photos d'un coup), même dans un cours déjà enregistré. Toute photo ou schéma s'ouvre en **grand format** (pince pour zoomer, double touche, glisser, pivoter).
- 🎙️ **À la voix** : l'IA transcrit le prof toutes les 2 minutes.

**Réviser**
- 🔢 **Formules lisibles** : plus de `$…$` ni de code LaTeX, l'IA écrit U = R × I, Ω, µ, ², √.
- 🧑‍🏫 **11 méthodes d'étude** : *comprendre* (prof particulier, explique avec tes mots, pas à pas, analogies, comparer), *retenir* (cartes mémoire, texte à trous, carte mentale, podcast), *s'évaluer* (questions ouvertes, vrai ou faux piégeux), plus une **séance guidée** de 25 min.
- ✅ **Correction de devoirs** par plusieurs IA qui se relisent.
- 🎧 **NotebookLM** : tu choisis les cours qu'il peut utiliser, l'appli les prépare (texte propre, sommaire, légendes des schémas), puis tu copies le texte ou envoies le fichier et tu lances une vidéo explicative ou un podcast en français. NotebookLM n'a pas de connexion pour les applis : l'envoi se fait à la main, avec seulement les cours que tu as choisis.
- 🎮 **Jeux avec Volt** pour se détendre : **Attrape-éclairs** (fais glisser Volt, évite les court-circuits), **Volt saute** (saute par-dessus résistances, condensateurs et puces) et **Volt dit** (répète la séquence de lumières). Plein écran, records gardés, « Défier un ami » pour envoyer son score, pause automatique si tu quittes l'appli. Pas de points d'étude : c'est pour la pause, et l'appli te rappelle de réviser après 15 minutes de jeu.
- 🏁 **Quiz du jour** : 5 questions d'électronique, **les mêmes pour tous tes amis le même jour**, un seul essai, un score à partager (WhatsApp, etc.) pour comparer, une série de jours et de nouveaux trophées. Volt réagit à tes réponses et quand tu enregistres un cours.
- ⚡ **Labo d'électronique** (sans internet) : loi d'Ohm, code couleur des résistances, série/parallèle, diviseur, circuit RC, binaire/hexa, portes logiques, plus deux jeux (Sprint 60 s et Paires).
- 🤖 **Volt**, un compagnon qui grandit avec ton niveau, et un « Le saviez-vous ? » chaque jour.

**Les intelligences artificielles**
- 🧩 **Mode simple (par défaut)** : un ami ne voit que deux choix, « j'ai un code d'un ami » ou « ma clé gratuite en 3 étapes ». Les réglages techniques (clés, équipe d'IA, Firebase) sont cachés et se montrent avec **Réglages → Mode avancé**. Une appli déjà configurée reste en mode avancé.
- 🎟️ **Inviter un ami** (mode avancé) : un code qui active l'IA chez un ami sans qu'il voie ta clé Gemini gratuite. Les limites gratuites sont partagées et ses cours passent par ton compte Google : parfait pour 2 ou 3 amis. La clé Claude (payante) n'est jamais partagée.
- **Gemini** (gratuit) est l'IA par défaut : crée ta clé sur https://aistudio.google.com/apikey.
- 🧠 **Claude** en option : colle une clé API Claude dans *Réglages → Intelligence artificielle*. C'est un produit séparé de l'abonnement Claude, payant à l'usage (crédits à acheter sur console.anthropic.com). La voix (enregistrement des cours) reste confiée à Gemini.
- 🤝 **Équipe d'IA en missions** : un binôme principal (par ex. Claude ou Gemini + une IA spécialiste devoirs) et des renforts (Groq, Mistral, OpenRouter gratuits ; ChatGPT, Perplexity, DeepSeek…). Chaque travail est une mission : relecture croisée, erreurs corrigées, relais en cas de panne, classement avec MVP et « loser », banc après 3 échecs d'affilée.
- Les noms techniques des IA sont cachés par défaut.

**Une vraie appli**
- ✨ Écran de démarrage, bouton Retour du téléphone qui revient à l'écran d'avant (et ferme le menu), **flèche ← en haut à gauche de chaque écran** (elle revient d'un pas et ne quitte jamais l'appli), message hors connexion, « Annuler » après une suppression, barre du bas qui s'efface pendant qu'on écrit, taille du texte réglable, états vides accueillants.
- 🏠 **Planning maison avec IA locale** : ton travail à la maison sur 7 jours, calé sur l'emploi du temps de l'école, les devoirs, les contrôles, les cours à revoir et les matières faibles (heure du coucher, repas, jours de repos et activités fixes réglables). Après chaque séance, « Fait » ou « Pas fait » : une petite IA (régression logistique) entraînée sur le téléphone, sans Internet, apprend tes meilleures heures, la durée que tu tiens et ta charge par soir, et réorganise le planning. Elle montre ce qu'elle a appris et sa fiabilité.
- 🎓 **Académie** : 29 cours d'électronique prêts, même sans Internet, avec 18 schémas aux symboles européens (bases : tension, courant, puissance, alternatif, lois de Kirchhoff, mesure au multimètre et à l'oscilloscope ; résistance, condensateur, bobine, diode, LED et Zener, transistor, MOSFET, AOP et comparateur, logique, binaire et hexa, Arduino et ESP32, PWM et ADC, UART/I2C/SPI, capteurs, relais et LCD, moteurs, servo et pas à pas, alimentation, transformateur, NE555, filtres RC, thyristor, triac et optocoupleur, bascules et compteurs, CAN et CNA), avec formules, test noté et options IA (explication plus simple, exemple concret, 3 exercices corrigés, question libre) ; examen blanc de 20 questions avec note, détail par thème et cours à relire ; 9 simulations à curseurs (charge RC, AOP avec saturation, LED, transistor, PWM, redressement et filtrage, filtre RC, portes logiques, diviseur de tension avec charge) ; programmation dans n'importe quel langage avec l'IA (leçon, exercice corrigé et noté, quiz) et exécution réelle du JavaScript.
- 📄 **Importer un PDF** de cours que tu possèdes : lu sur le téléphone, découpé d'après son sommaire (ou par paquets de pages), puis l'IA rédige une fiche par partie (l'essentiel, points clés, formules, montages, 5 questions) dans Mes cours. Rien n'est publié.
- 🎯 **Grandir** : 11 modules de développement personnel avec tests et coach IA (budget, épargne, crédits et arnaques, habitudes, gestion du temps, communication, confiance en soi, hygiène de vie, avenir professionnel, créer une activité, livres conseillés).
- 🌌 **Style Futuriste** (néon, effet de verre, grille lumineuse) au choix dans Réglages → Apparence.
- ⚡ **Rapide même sur un petit téléphone** : écrans optimisés et testés avec un processeur 6 fois plus lent et une année très remplie (300 cours, 600 notes), formulaires qui disent ce qui manque au lieu de rester bloqués, calendrier de l'année touchable (touche un jour pour voir tes minutes d'étude), nombres à la française (14,25).
- 👀 **Lisible partout** : textes contrastés sur tous les écrans, dans les 8 thèmes, en clair comme en sombre (vérifié automatiquement), boutons d'au moins 40 px pour le doigt, affichage à la vraie taille sur les petits téléphones (320 px), et un garde-fou qui ajuste la couleur du texte si un thème la rendrait peu lisible. **Anneau de progression** de la semaine sur Aujourd'hui.
- 🎨 Couleurs, fond, image, mode sombre, ou thème créé par l'IA. Icônes vectorielles sobres.
- 🔄 **Synchronisation complète** téléphone ↔ PC via Firebase : cours, photos, notes, planning, couleurs, rappels et IA (clés chiffrées avec ton code secret). Mise à jour automatique, sans écraser des données plus récentes.
- 🛡️ **Sauvegardes** cloud (30 versions) et copies automatiques sur l'appareil.

## 📥 Installer

Toutes les versions sont dans **[Releases](../../releases/latest)**.

| Appareil | Comment faire |
|---|---|
| 📱 **Android** | Télécharge **MonAnneeBT.apk** et ouvre-le. Si Android le demande, autorise « Installer des applis inconnues » pour ton navigateur. |
| 💻 **Windows** | Télécharge le fichier **Setup** (.exe) et lance-le. Si Windows affiche « Windows a protégé votre PC » : *Informations complémentaires* puis *Exécuter quand même* (l'appli n'a pas de signature payante). Une version **portable** (sans installation) est aussi proposée. |
| 🍎 **iPhone / iPad** | Pas d'APK sur iPhone. Ouvre la **version web** dans **Safari**, touche **Partager** puis **Sur l'écran d'accueil**. |
| 🖥️ **Mac, Linux, Chromebook** | Ouvre la **version web** dans Chrome ou Edge, puis clique sur l'icône d'installation dans la barre d'adresse. |

La **version web** est à l'adresse https://danielelectronsmart-web.github.io/monanneebt-app/ et marche aussi **sans internet** une fois ouverte.
Dans l'appli : **Réglages → Installer l'appli** donne ces étapes, adaptées à ton appareil, avec des boutons pour partager le lien à tes amis.

Au premier lancement, l'appli te guide : prénom, matières, emploi du temps, couleurs, clé IA.

### 🔄 Mettre à jour
1. Sur GitHub : **Code → Add file → Upload files**, glisse le nouvel `index.html` (même nom : il remplace l'ancien), puis **Commit changes**.
2. Attends le rond vert dans l'onglet **Actions** (10 à 15 minutes).
3. Installe le nouvel APK **par-dessus** l'ancien : tes données sont gardées.

### Activer la version web (une seule fois)
1. Sur GitHub, ouvre ton dépôt, puis **Settings → Pages**.
2. Dans **Source**, choisis **GitHub Actions**.
3. Relance **Actions → Construire APK et logiciel Windows → Run workflow** : l'adresse apparaît à l'étape « Mettre le site en ligne ».

Tant que les Pages ne sont pas activées, l'étape web échoue en silence : l'APK et le logiciel Windows sont construits normalement.

## 🛠️ Pour les développeurs

Toute l'appli tient dans **un seul fichier** : `index.html`.
À chaque envoi sur `main`, GitHub Actions (`.github/workflows/build.yml`) fabrique automatiquement l'APK Android (Capacitor), le logiciel Windows (Electron) et la version web, puis publie les deux premiers dans Releases. Les icônes viennent d'un script embarqué dans ce fichier.

Signature Android : ajoute la clé dans **Settings → Secrets and variables → Actions → `KEYSTORE_B64`** (contenu en base64 d'un keystore `androiddebugkey` / mot de passe `android`). Sans ce secret, l'APK est signé avec une clé temporaire et les mises à jour demandent de réinstaller.

Contributions bienvenues : ouvre une *issue* ou une *pull request* 🙌

## 📄 Licence

MIT : libre d'utiliser, modifier et partager.
