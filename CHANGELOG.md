# Journal des modifications — Club Photo

---

## Atelier groupes — visibilité photos restreinte pendant soumissions (2026-12-03)

- En mode groupes, les photos ne sont visibles que par les membres du groupe tant que les soumissions sont ouvertes.
- Les admins et organisateurs sont soumis à la même règle : ils ne voient que leur propre groupe jusqu'à la clôture.
- Une fois les soumissions clôturées (date ou fermeture manuelle), tous les groupes deviennent visibles par tous.

---

## RGPD — Migration email vers users_private (2026-11-25)

- L'email n'est plus stocké dans `users/{uid}` (collection publiquement lisible).
- Nouvelle collection `users_private/{uid}` : accessible uniquement par le propriétaire et les admins.
- Interface TypeScript `UserPrivate { email }` ajoutée ; `email` devient optionnel dans `UserProfile`.
- `getAllMembersOnce()` (admin uniquement) fusionne `users` + `users_private` pour afficher les emails dans le tableau des membres.
- `deleteMemberData` supprime aussi `users_private/{uid}`.
- Nouveaux comptes créés via `ensureUserDocument` ou `completer-profil` : email écrit directement dans `users_private`.
- Script de migration : `node scripts/migrate-email-private.js --sa <service-account.json>`
- Wizard de déploiement : `bash scripts/wizard-migrate-email.sh`

## Fix — burger menu mobile invisible sur admin/config (2026-11-23)

- Les lignes `.limit-row` et `.source-row` de la page Configuration débordaient horizontalement sur mobile, étendant le layout viewport et poussant le bouton burger hors de la zone visible.
- Ajout de `flex-wrap: wrap` sur `.limit-row` et `.source-row` + `flex: 1` sur `.source-segmented` pour que ces éléments se répartissent sur plusieurs lignes plutôt que de dépasser à droite.

## Hero page d'accueil — photo entière + fond flouté (2026-11-23)

- Le hero affiche désormais n'importe quel format de photo (portrait, paysage, carré) sans recadrage : `object-fit: contain` sur l'image principale, avec la même photo en arrière-plan flouté (`blur(24px)`, `object-fit: cover`) pour remplir les zones vides.
- Fonctionne pour les deux modes de configuration admin : photo fixe et photo gagnante du thème du mois.
- Corrections suite à code review : couleur des chips membres adaptée au dark mode (`var(--text-secondary)`), animation de la flèche de scroll respecte `prefers-reduced-motion`, `shareReplay` avec `refCount: true`, sections principales en `100dvh` pour un meilleur rendu mobile.

## CommentaireService — refactorisation commentaires (2026-11-20)

- Extraction d'un `CommentaireService` (plain class paramétrée sur `basePath`) portant les 6 opérations commentaires : `getCommentaires`, `addCommentaire`, `deleteCommentaire`, `toggleLikeCommentaire`, `addReply`, `deleteReply`.
- Les 5 services événements (`PhotoService`, `SortieService`, `OneShotService`, `DefiService`, `ExpositionService`) délèguent désormais à `CommentaireService` — tout code commentaire dupliqué supprimé.
- 12 tests Vitest couvrent le service via un fake Firestore en mémoire.
- Suppression des alias de types `SortieCommentaire` / `SortieReply` de `sortie.model.ts`.

## v1.0.0 — Sortie de bêta (2026-11-15)

### Notifications — nouvelles photos de portfolio (2026-11-15)

- Nouveau type de notification `newPhoto` dans le modèle.
- `PhotoService.uploadPhoto` : après upload réussi, broadcast vers tous les membres abonnés ("X a ajouté une nouvelle photo à son portfolio"), lien direct `/galeries/membres/{uid}`, en excluant l'uploader.
- Préférences : nouvelle section "Portfolios des membres" avec toggle "Nouvelles photos de portfolio" (actif par défaut, opt-out possible).
- `UserSubscriptions` : ajout de `portfolioPhotos?: boolean`.

### Cadenas 🔒 sur les activités membres uniquement (2026-11-15)

- `ActiviteCard` : computed `isMembre` sur `visibilite === 'membre'`; badge cadenas en haut à gauche de la couverture, identique à celui des fiches articles.

### Max photos par membre — Sortie (2026-11-15)

- `Sortie.maxPhotos?: number` : champ optionnel ajouté au modèle.
- Formulaire de création : champ "Max photos par membre" obligatoire (sauf atelier en mode groupes).
- `sortie-detail` : compteur "Mes photos X/max", upload bloqué + message quota si atteint.
- `canUpload` : vérifie le quota individuel en plus des règles existantes.
- Formulaire d'édition : champ maxPhotos visible et modifiable (même condition atelier).

### Max photos — Exposition : défaut 2 (2026-11-15)

- `maxPhotosParMembre` initialisé à 2 (au lieu de 1) dans le formulaire de création d'exposition.

### Likes dans les lightbox — sortie-detail et oneshot-detail (2026-11-15)

- `sortie-detail` : `toggleLike` met à jour le signal `photos` localement (signal writable).
- `oneshot-detail` : `toggleLike` appelle `refresh()` après le service (signal dérivé de `toSignal`).

### Ordre des actualités — 3 groupes (2026-11-15)

- Tri client : épinglés actifs (date croissante) → à venir non épinglés (date croissante) → passés (date décroissante).
- Chargement initial passé de 6 à 20 articles pour couvrir une majorité de cas sans pagination supplémentaire.

### Images actualités — affichage complet sans recadrage (2026-11-15)

- Accueil et page actualités : `aspect-ratio: 16/9` + `object-fit: contain` ; fin du recadrage dû à la hauteur fixe.

### Validation quota photos — obligatoire à la création (2026-11-15)

- `sortie-creer` : champ "Max photos" rendu obligatoire (required + min 1) pour tous les types sauf OneShot, via un effet dynamique qui pose/retire les validators selon le type et le mode groupes.
- Valeurs par défaut : 5 pour sortie/atelier simple, 10 pour atelier mode groupes, 2 pour défi/exposition (inchangé).
- `<mat-error>` ajouté sur les 4 champs max photos (sortie, atelier groupes, défi, exposition) ; placeholder "Optionnel" retiré.
- `defi-detail` — édition : guard `editMaxPhotos < 1` dans `saveEdit()` ; bouton Enregistrer désactivé si valeur invalide.
- Fallbacks incohérents corrigés : `defi ?? 1` → `?? Infinity` (un vieux défi sans limite = illimité, pas bloqué à 1) ; `exposition ?? 0` → `?? Infinity` (bug critique : bloquait tous les uploads si le champ était absent).

### Nettoyage — suppression de DefiCreer (2026-11-15)

- Composant `DefiCreer` (`/membre/defis/creer`) supprimé : route orpheline, aucun lien ne pointait dessus, la création des défis passe par `sortie-creer` (point d'entrée unifié pour tous les types d'événements).

### Atelier — unification du champ max photos (2026-11-15)

- `maxPhotosParGroupe` supprimé du modèle `Sortie` et de tous les formulaires ; `maxPhotos` couvre désormais les deux cas : limite par membre (sortie simple) et limite par groupe (atelier mode groupes).
- Le label du champ bascule dynamiquement : "Max photos par groupe" quand le mode groupes est actif, "Max photos par membre" sinon.
- `canUpload` et `processPhotoFiles` dans `sortie-detail` simplifiés : une seule branche `s.maxPhotos` pour les deux modes.
- Validators du formulaire d'édition simplifiés : `required + min(1)` statique sur `maxPhotos`, plus d'effet dynamique conditionnel.

### Upload documents — limite explicite 10 Mo (2026-11-15)

- Validation côté client dans `documents.ts` : fichier refusé immédiatement si > 10 Mo, signal `uploadSizeError` affiché en rouge sous la drop zone.
- Règles Storage (`isValidDoc`) : plafond abaissé de 50 Mo à 10 Mo.
- Drop zone : mention "Max 10 Mo" affichée en permanence sous la zone.

### Maintenance — réencodage photos portfolio lourdes (2026-11-17)

- Nouvelle section dans Admin → Maintenance : "Réencodage photos portfolio".
- Scanne tous les docs `photos/` avec `fileSize > 5 Mo`, re-compresse avec la cascade (3840 px → 2048 px), ré-uploade au même `storagePath`, met à jour `url`, `thumbnailUrl` et `fileSize`.
- Appelle `recalculateStorage()` pour chaque membre touché à la fin.
- Résultat affiché : nombre de photos scannées / réencodées / Mo récupérés.

### Compression — cascade de résolution + détection fallback PNG (2026-11-17)

- `image-compress.ts` : remplace la boucle qualité décroissante par une stratégie en cascade.
  - Étape 1 : encodage à 3840 px (pleine résolution), qualité 0.85, puis 0.70 si > 5 Mo.
  - Étape 2 : si encore > 5 Mo, recalcul du canvas à 2048 px (côté long), qualité 0.85 → 0.70 → 0.55 → 0.40.
- `COMPRESS_PORTFOLIO` : ajout de `fallbackLong: 2048`.
- Détection fallback PNG : si `canvas.toBlob` renvoie un blob non-WebP (vieux Safari < 14), rejet immédiat avec message explicite plutôt qu'upload silencieux d'un PNG de 11 Mo déguisé en `.webp`.

---

## v1.0.0-beta — En cours (2026-11-12)

### Images actualités — affichage complet sans recadrage (2026-11-15)

- Accueil (`.actu-img`) : remplacement de `height: 160px` + `object-fit: cover` par `aspect-ratio: 16/9` + `object-fit: contain`. La hauteur fixe avec `cover` créait un ratio ~2:1 qui coupait le haut et le bas des images.
- Page actualités (`app-article-card`) : idem `object-fit: contain` sur la zone `aspect-ratio: 16/9`.
- Les images non 16/9 s'inscrivent entièrement dans la zone ; un fond `--bg-surface-raised` comble les marges éventuelles.

### Cache session liste des membres (2026-11-15)

- `AuthService.getAllMembersOnce()` et `getPublicMembresOnce()` : première lecture Firestore mise en cache avec `shareReplay(1)`. Les appels suivants — quel que soit le composant — reçoivent le résultat en mémoire sans nouveau read.
- 10 endroits consomment `getAllMembresOnce` dans l'app ; désormais seul le premier déclenche un read (40 docs) ; les 9 suivants coûtent 0 read.
- `invalidateAllMembresCache()` : invalide les deux caches ; appelé uniquement dans `admin/membres` après `recalculateStorage` (cas où les données ont réellement changé côté serveur).

### Atelier groupes — box participants masquée pour les non-connectés (2026-11-15)

- En mode public, la box Participants est entièrement masquée pour les visiteurs non connectés (affichait les UID en clair faute de liste membres chargée).
- Les photos des groupes restent visibles normalement.

### Atelier groupes — ajout de membre par admin/organisateur (2026-11-15)

- Dans la box Participants de chaque groupe, admin et organisateur voient un bouton « + Ajouter » qui ouvre un select pour choisir un membre (tous les membres non suspendus et pas encore dans ce groupe).
- Confirmer ajoute le membre au groupe via `inscrireDansGroupe()` (gère inscription + transfert depuis un autre groupe si déjà dans un groupe).
- Signals : `addingMembreGroupeId` (groupe en mode ajout) et `selectedAddMembreUid`.
- Méthode `membresAjoutablesAuGroupe(groupeId)` : filtre `allMembres` sur non-suspendu + absent du groupe.

### Atelier groupes — suppression de la sélection de photo à présenter (2026-11-15)

- Workflow "photo choisie par le groupe" supprimé : bouton ⭐ Choisir, badge ⭐ sur les cartes et en-têtes de groupe, grille galerie post-fermeture (1 photo par groupe), avertissement à la fermeture si groupes sans photo choisie.
- Après fermeture des soumissions, l'accordéon affiche toutes les photos de tous les groupes (comportement déjà couvert par `arePhotosVisible()` + `estTermine()`).
- `sortie.model.ts` : suppression de `photoChoisieId` sur `AtelierGroupe`.
- `SortieService` : suppression de `choisirPhotoGroupe()`.
- `firestore.rules` : suppression de la règle spécifique `photoChoisieId` pour les inscrits.

### Suppression automatique de l'ancienne image lors du remplacement (2026-11-15)

- Corrige une fuite Storage : remplacer une image via « Changer » laissait l'ancien fichier en Storage sans le supprimer.
- 6 cas corrigés : couverture thème du mois, couverture défi, couverture oneshot, image événement sortie, image d'accueil (hero), logo partenaire.
- Pattern : avant l'upload du nouveau fichier, si un ancien chemin (`storagePath`) est connu, il est effacé d'abord (`.catch(() => {})` défensif si déjà absent).
- `PartenairesService` : ajout de `supprimerLogo(path)` utilisé lors de la modification d'un partenaire.

---

### Cache Firebase Storage — 1 an sur toutes les images (2026-11-12)

- `firebase.ts` : ajout de `uploadResumable()` et `uploadStatic()`, wrappers autour de `uploadBytesResumable` / `uploadBytes` qui injectent automatiquement `Cache-Control: public, max-age=31536000, immutable` sur tous les uploads.
- Tous les services (`auth`, `photo`, `theme`, `oneshot`, `defi`, `sortie`, `exposition`, `article`, `config`, `partenaires`) migrent vers ces wrappers — le cache 1 an est centralisé.
- **Cache-busting par timestamp** sur les fichiers remplaçables : profil, bandeau, couvertures events (sortie/oneshot/défi/expo/thème), couvertures articles, image héro, logos partenaires. Le nom du fichier inclut `Date.now()`, forçant un nouveau URL à chaque remplacement.
- **Soft migration** : `deleteMemberData` lit `photoProfilPath` / `photoBandeauPath` depuis Firestore, avec fallback sur l'ancien chemin hardcodé `profil.webp` / `bandeau.webp` pour les comptes existants.
- `user.model.ts` : ajout des champs `photoProfilPath` et `photoBandeauPath`.

---

## v1.0.0-beta — En cours (2026-10-31)

### Upload images — détection de format non supporté (2026-10-31)

- `image-compress.ts` : `compressImage` rejette maintenant avec `ImageDecodeError` au lieu de retourner silencieusement l'original non compressé quand le navigateur ne peut pas décoder le fichier (HEIC, TIFF, RAW, etc.). Ajout du helper `compressForUpload(file, opts, onError, maxMB)` pour centraliser la gestion d'erreur dans les composants.
- Portfolio, profil (photo + bandeau), thème, sortie, exposition, défi, oneshot-photos : message d'erreur clair en français au lieu d'une erreur Firebase incompréhensible.

---

## v1.0.0-beta — En cours (2026-10-12)

### Optimisation Firestore — home (2026-10-12)

- Ajout de `getPublicMembresOnce()` dans `AuthService` : query Firestore avec `where('visibilite', '==', 'public')` au lieu de charger tous les docs `users/`.
- `home.ts` utilise désormais cette méthode → seuls les membres publics sont lus (typiquement 15–20 docs au lieu de 40+), côté client ne filtre plus que `!isSuspended`.

### Optimisation Firestore — exposition-detail (2026-10-12)

- Cache `Map<uid, {photos, evaluations, monEvaluation}>` pour les dossiers participants.
- `selectParticipant()` et `openCloturePourMembre()` : cache hit = 0 read (retour immédiat); cache miss = fetch + stockage en cache.
- `sauvegarderEvaluation()` : met à jour le cache (monEvaluation + evaluations) sans re-fetch.
- Invalidation du cache sur : `doRouvrirMembre`, `doRouvrirMembreASoumission` (statut change), `supprimerPhoto`, `supprimerPhotoClotureInternal` (photo supprimée), `uploadOne` (photo ajoutée).

### Optimisation Firestore — sorties-liste (2026-10-12)

- Suppression des 10 `toObservable().pipe(switchMap())` déclenchés par la cascade `profile` au démarrage (undefined → null → UserProfile).
- Remplacement par le pattern `charger()` unique : tout chargé en parallèle une seule fois au montage.
- Données publiques/membres : même méthode service, visibilité gérée côté client selon `profile` au moment du chargement.
- Données personnelles (`mesSorties`, `mesOneShots`, `mesDefis`, IDs inscrits) : chargées uniquement si uid présent.
- `sortiesTerminees` : `fetchTerminees()` appelée une fois dans `charger()`, la pagination `loadMoreTerminees()` continue de fonctionner.
- Suppression des computed `loggedIn` et `uid` (devenus inutiles sans switchMap).

### Optimisation Firestore — theme-detail (2026-10-12)

- `charger()` conditionnel par statut : soumissions toujours, mesVotes seulement en phase vote/résultats, tousVotes seulement en résultats.
- Suppression du `refreshTick` et de la cascade `uid` (combineLatest profile → mesVotes).
- Like sur carte et en lightbox : `soumissions` signal mis à jour localement (± uid dans `likes[]`).
- Suppression soumission (carte et lightbox) : filtre local.
- Vote / désvote : `mesVotes` mis à jour localement (±entry).
- Upload : `uploadSoumission` ne retournant pas la soumission créée, un re-fetch ciblé des soumissions est fait en arrière-plan (1 read).

### Optimisation Firestore — defi-detail (2026-10-12)

- Même pattern que `sortie-detail` : `charger()` unique conditionnel par statut (a_venir / soumission / vote / résultats), mutations locales sur tous les signaux.
- Upload photo : photo retournée par l'observable `DefiUploadState.photo` ajoutée directement au signal sans re-fetch.
- Vote / désvote : `monVote` mis à jour localement (±photoId).
- Inscription / désinscription : signaux `inscriptions`, `photos`, `monVote`, `defi.nbInscrits` mis à jour sans re-lecture.
- Édition : `defi` signal mis à jour avec les valeurs du formulaire.

### Optimisation Firestore — sortie-detail (2026-10-12)

- **Suppression du `refreshTick`** : chaque action déclenchait 4 re-lectures simultanées (doc sortie + photos + inscriptions + groupes). ~20 appels/session = ~80 reads inutiles.
- **Pattern `charger()` unique** : chargement initial une seule fois au montage, conditionnel selon le profil (inscriptions) et le type (groupes atelier).
- **`allMembres` chargé une fois** dans `charger()` au lieu de réagir au signal `canManage` (évite la cascade `profile undefined→null→UserProfile`).
- **Mutations locales** : inscription/désinscription, like, groupe (rejoindre/quitter/créer/supprimer/renommer/choisir photo), fermer/rouvrir soumissions, édition — tous les signaux sont mis à jour en mémoire sans re-lire Firestore.
- **Re-fetch ciblé** : 1 seule lecture (doc sortie) uniquement si la photo de couverture change après suppression ou upload cover.

---

## v1.0.0-beta — En cours (2026-10-11)

### Expositions — interface soumission par onglets (2026-10-11)

- **3 onglets** dans la phase soumission selon le rôle : "Participer" (tous les membres), "Évaluer" (membres du comité), "Sélectionner" (responsable du comité).
- **Tab Participer** : zone d'upload, mes photos avec statut, bouton "Soumettre au comité", tableau récapitulatif des participants (lecture seule).
- **Tab Évaluer** : classement des photos par ordre de préférence (↑↓), enregistrement, filtre "À évaluer". Suppression des boutons "Mon ordre / Ordre général" (remplacés par la séparation en onglets).
- **Tab Sélectionner** : sélection visuelle des photos à retenir (mode liste avec case à cocher), scores agrégés du comité, clôture individuelle par dossier, boutons ↩ pour ré-ouvrir.
- **Dossier clôturé = sélection figée** : quand un dossier est clôturé, la sélection passe en lecture seule (★/· à la place de cases à cocher, boutons Sauvegarder/Clôturer masqués). L'évaluation et la sélection forment une seule étape ; une fois clôturé, le dossier ne change plus sans ré-ouverture explicite.
- **Fix noms comité** : à l'ouverture de la page soumission, les membres du comité étaient affichés avec leur UID au lieu de leur nom — corrigé en chargeant la liste des membres dès le chargement initial.
- **Bouton global** renommé en "Clôturer les sélections de photo — Ouvrir l'expo".
- **Visibilité photos (phase clôture)** : le bouton bascule unique est remplacé par deux boutons actif/inactif (👥 Membres / 🌐 Public) avec état mis en évidence.

### Guide du site — mise à jour exposition (2026-10-12)

- **Page guide Angular** (`/membre/guide`, onglet Contributeurs) : tableau des 3 onglets Participer/Évaluer/Sélectionner ajouté ; sections 4a/4b mises à jour (libellés filtres exacts, clôture = sélection figée + cases disparaissent) ; nouvelle section 4c Clôture globale (action finale irréversible) ; 4d Rouvrir un dossier avec les deux boutons ↩.
- **`guide_du_site.docx`** : même contenu, régénéré via `generate_guide.py`.

### Partenaires (2026-10-11)

- **Page publique `/le-club/partenaires`** : grille de logos cliquables (ouvre le lien en nouvel onglet si défini) filtrés sur `actif=true`, classés par ordre défini en admin.
- **Admin `/admin/partenaires`** : CRUD complet — ajout avec upload logo (compressé à 400×200 px), nom, lien optionnel ; toggle actif/inactif ; réordonnancement ↑↓ ; édition inline (remplacement logo optionnel) ; suppression avec confirmation.
- **Firestore `partenaires/`** : lecture publique, écriture admin uniquement.
- **Storage `partenaires/`** : lecture publique, écriture admin uniquement.
- Lien "Partenaires" ajouté dans le menu "Le Club" (desktop + mobile) et dans le menu Admin.
- **Fix sécurité Storage `config/`** : l'image de la page d'accueil était modifiable par n'importe quel membre connecté — corrigé en `isAdmin()`, aligné avec la règle Firestore déjà en place.
- **Zone drag & drop** sur les formulaires d'upload de logo (ajout et édition inline) : glisser-déposer directement sur la zone ou cliquer pour parcourir.

### Ateliers — mode groupes de travail (2026-10-11)

- **Mode groupes optionnel** sur les ateliers : l'organisateur active l'option "Mode groupes de travail" à la création ou en édition.
- **Groupes créés par l'organisateur** (et admins) : nom libre, ordre défini par la création. Renommer ou supprimer un groupe vide.
- **Inscription via groupe** : en mode groupes, les membres rejoignent directement un groupe (plus de bouton "S'inscrire" séparé). Un membre peut quitter son groupe ou en changer.
- **Isolation des photos** : pendant la phase active, chaque membre ne voit que les photos de son propre groupe. Après clôture (date limite ou bouton "Fermer les soumissions"), toutes les photos sont visibles par tous.
- **Max photos par groupe** (optionnel) : limite équitable entre groupes, définie à la création.
- **Max participants par groupe** (optionnel) : réutilise le champ `maxParticipants` existant.
- **Photo élue ⭐** : la photo avec le plus de likes dans un groupe est automatiquement mise en avant (badge étoile, bordure dorée). Aucune infrastructure supplémentaire — les likes servent de votes.
- **Bouton "Fermer les soumissions"** : l'organisateur peut clore les soumissions immédiatement (nouveau champ `soumissionsFermees`). Bouton "Rouvrir" si clôture manuelle.
- **Accordion groupes** : tous les groupes sont toujours dépliables pour voir la liste des membres. Les photos restent masquées hors de son propre groupe jusqu'à la clôture.
- **Auto-inscription** : chaque membre s'inscrit lui-même dans le groupe de son choix. L'organisateur/admin peut retirer un membre, mais ne l'ajoute pas manuellement.
- **Confirmation de changement de groupe** : si un membre est déjà dans un groupe et tente d'en rejoindre un autre, une modale de confirmation lui demande de valider le changement.
- **Compteur de photos visible** pour tous dès le titre de la ligne (via `nbPhotos` dénormalisé).

---

## v1.0.0-beta — En cours (2026-10-10)

### Exposition — notifications workflow (2026-10-10)

- **Soumissions ouvertes** : broadcast à tous les membres quand le thème est choisi et la phase soumission lancée.
- **Membre soumet au comité** : tous les membres du comité sont notifiés (le responsable reçoit le message habituel, les autres évaluateurs reçoivent un message "disponible pour évaluation"). Remplace la notification responsable-only.
- **Renvoyé en soumission** : notification individuelle au membre concerné lui indiquant qu'il peut à nouveau modifier et re-soumettre.
- **Exposition publiée** : broadcast à tous les membres quand la clôture globale passe l'exposition en « En exposition ».

### Exposition — remise à zéro du compteur d'évaluation à la réouverture (2026-10-10)

- **`comiteUidsEvalues` effacé à la réouverture** : quand un responsable ré-ouvre un dossier (vers évaluation ou vers soumission), la liste des évaluateurs est réinitialisée — le participant réapparaît automatiquement dans le filtre "Non évalués par moi" de chaque membre du comité. Les classements eux-mêmes (sous-collection `evaluations/{comiteUid}`) sont conservés et rechargés comme base de départ à la prochaine évaluation.

### Exposition — filtres tableau de bord comité (2026-10-10)

- **Filtre "Non évalués par moi"** (membres du comité) : affiche uniquement les participants dont le classement n'a pas encore été enregistré par le membre connecté. Personnel — chaque évaluateur voit sa propre liste de travail restant.
- **Filtre "Non clôturés"** (responsable) : affiche uniquement les participants dont le dossier n'est pas encore en statut « Clôturé ». Permet de voir rapidement ce qu'il reste à traiter.
- Les deux filtres sont indépendants et cumulables. Un compteur `(N)` s'affiche à côté du label quand le filtre est actif. Si tous les participants sont filtrés, un message "Aucun participant ne correspond aux filtres actifs" s'affiche.

### Exposition — galerie finale et corrections audit (2026-10-10)

- **Galerie d'exposition** : uniquement les photos retenues (filtrées sur `selectedPhotoIds`), triées par nom du membre. Aucun toggle — c'est l'exposition, pas le brouillon.
- **Étoile ★ en phase exposition** : un membre connecté voit une étoile ★ sur ses propres photos dans la galerie finale (complète l'étoile déjà présente dans "Mes photos" en phase soumission).
- **Audit de conformité** : revue systématique du code contre le workflow documenté — 100 % conforme après correction de l'écart étoile.

### Exposition — étoile photos retenues + colonne sélection (2026-10-10)

- **Étoile ★ sur les photos retenues** : dans la section "Mes photos" en haut de page ET dans la vue dashboard (propre ligne du membre), une étoile jaune ★ s'affiche sur chaque photo dont l'id est dans `selectedPhotoIds` du dossier — visible dès que le responsable sauvegarde une sélection, même sans clôturer.
- **Colonne "★ Sél." dans le tableau** : pour le responsable du comité, une colonne supplémentaire affiche le nombre de photos sélectionnées par participant (`★ N` en jaune, ou `—` si aucune).

### Exposition — sauvegarder la sélection + vue membre dashboard (2026-10-10)

- **Sauvegarder la sélection sans clôturer** : dans les deux panneaux de sélection (grille cliquable et mode "Ordre général"), un bouton « Sauvegarder » permet de persister la sélection en cours dans Firestore sans passer le dossier en « Clôturé ». Un point orange ● apparaît tant que la sélection n'est pas sauvegardée.
- **Warning sélection non sauvegardée** : le même mécanisme de warning "non sauvegardé" (dialog 3 boutons, `beforeunload`, `CanDeactivate`) s'applique maintenant aussi à la sélection de photos, en plus du classement d'évaluation. Le message précise ce qui est non sauvegardé (classement / sélection / les deux).
- **Vue membre dans le dashboard** : un simple membre qui clique sur sa propre ligne dans le tableau de bord voit ses photos triées par score d'agrégat (si le comité a déjà évalué), avec les badges de score visibles — identique à la section "Mes photos" en haut de page.

### Exposition — warning classement non sauvegardé (2026-10-10)

- **Guard "classement non sauvegardé"** : si un membre du comité a modifié l'ordre d'évaluation (↑/↓) sans cliquer "Enregistrer", trois situations déclenchent un avertissement :
  - **Changer de participant dans le tableau** → dialog 3 boutons : [Sauvegarder] [Ignorer] [Annuler].
  - **Quitter la page via le router Angular** → même dialog via `CanDeactivate` guard.
  - **Fermer l'onglet / F5 / navigation externe** → `window.beforeunload` déclenche l'alerte native du navigateur.
- **ConfirmService étendu** : nouvelle méthode `confirmTriple()` retournant `'primary' | 'secondary' | 'cancel'` et rendu dans le modal existant avec trois boutons.

### Exposition — workflow sélection, clôture et re-ouverture (2026-10-10)

- **Ré-ouverture à deux niveaux** : le responsable peut ré-ouvrir un dossier clôturé soit en « Évaluation » (le comité reclasse, le membre ne touche plus ses photos), soit en « Soumission » (le membre peut à nouveau ajouter/supprimer des photos). Deux boutons distincts dans la colonne actions du tableau de bord.
- **Clôture avec 0 photo autorisée** : le responsable peut clôturer un dossier sans retenir aucune photo (ex. abandon ou retrait).
- **Compteur global sélectionné / objectif** : la sidebar affiche le total de photos retenues toutes sélections confondues sur l'objectif `nbPhotosExposition`. Le compteur passe en rouge si le total dépasse la cible.
- **Warning avant clôture globale** : en phase soumission, un bandeau jaune/vert indique si le nombre de photos sélectionnées correspond ou non à l'objectif avant de valider la clôture générale.
- **Bouton global renommé** : « Clôturer la soumission → » devient « Clôturer la sélection — Prêt pour l'expo → ».
- **Étoile sur les photos retenues** : en phase clôture, une étoile ★ jaune s'affiche sur chaque photo qui a été retenue par le responsable, visible pour les membres connectés.
- **Chargement des participants en phase clôture** : la liste des participants (et leur `selectedPhotoIds`) est désormais chargée en phase clôture pour alimenter l'affichage des étoiles.

### Exposition — évaluation comité, améliorations UI (2026-10-10)

- **Upload multiple** : la zone de dépôt accepte désormais plusieurs fichiers en une seule sélection ; les photos sont envoyées séquentiellement avec un indicateur de progression "Photo X/Y — Z%". Le quota `maxPhotosParMembre` est respecté (envois surnuméraires ignorés silencieusement). Correction d'un bug de comptage (`nbPhotos` dans le tableau de bord) causé par un appel fire-and-forget dans `upsertParticipantNbPhotos`.
- **Lightbox dans le panel évaluation** : les miniatures de la liste de classement sont cliquables et ouvrent le lightbox standard (plein écran, navigation ←/→).
- **Scores d'agrégat visibles** : les scores (somme des positions 1-based de tous les évaluateurs) s'affichent sur chaque photo du drill-down participant ET dans la section "Mes photos" du membre (triée du meilleur au moins bon score).
- **Évaluation tableau de bord — accord ion** : chaque ligne participant se développe inline (un seul ouvert à la fois) avec auto-scroll doux vers la ligne sélectionnée. L'évaluation de sa propre série est autorisée pour les membres du comité.
- **Toggle Mon ordre / Ordre général** : le panel d'évaluation propose deux modes — « Mon ordre » (modifiable, boutons ↑/↓) et « Ordre général » (lecture seule, trié par score agrégat, score affiché en ligne).
- **Sélection photos pour clôture en mode Ordre général** : en mode « Ordre général », le responsable du comité voit une checkbox par photo pour sélectionner les photos retenues pour l'exposition. Un compteur et un bouton « Clôturer le dossier » s'affichent en pied de liste. L'action pré-charge la sélection existante du membre à la bascule vers ce mode.
- **Règles Firestore** : ajout des règles manquantes pour les sous-collections `participants` et `evaluations` (les deletes remontaient une erreur de permission).

### Phase de sélection exposition — comité d'évaluation (2026-10-10)

- **Page "Créer une exposition"** : nouvelle route `/membre/expositions/creer` (guard éditeur) avec formulaire de création complet (titre, description, dates idéation/exposition, quota photos, objectif final, visibilité). Bouton ajouté dans la page Événements pour les admins/contributeurs.
- **Comité d'évaluation** : l'organisateur peut désigner un *responsable de comité* et des *membres évaluateurs* depuis la phase soumission. La configuration est modifiable à tout moment.
- **Dashboard participants** : en phase soumission, remplace la grille globale de toutes les photos par un tableau de bord listant chaque participant avec son nombre de photos, son avancement d'évaluation (X/Y membres du comité ont classifié) et son statut (`Soumission`, `En évaluation`, `Clôturé`).
- **Soumission au comité** : chaque membre gère ses propres photos (upload/suppression) puis verrouille son dossier via « Soumettre au comité » — ses photos ne sont plus modifiables après soumission.
- **Mode évaluation comité** : un membre du comité clique sur un participant en statut "Évaluation" → classement des photos par ordre de préférence (boutons ↑/↓), enregistrement atomique en Firestore (sous-collection `evaluations`). Score d'agrégat calculé côté client (somme des positions).
- **Clôture d'un dossier** : le responsable du comité sélectionne les photos retenues pour un membre (visuellement, avec score d'agrégat affiché en surimpression), puis clôture le dossier. Notification envoyée au membre.
- **Ré-ouverture d'un dossier** : le responsable peut ré-ouvrir un dossier clôturé (remet le statut à "Évaluation", conserve le classement des évaluateurs).
- **Optimisation reads Firestore** : en phase soumission, seules les photos du membre courant et la liste des participants sont chargées au départ. Les photos d'un autre participant ne sont chargées qu'au clic (lazy). Les évaluations complètes ne sont chargées que par le responsable.
- **Fix notifications** : correction d'un bug où certaines notifications naviguaient vers la page cible mais le contenu ne se chargeait pas (le `await markAsRead` avant `navigateByUrl` causait un conflit de timing). Navigation synchrone, `markAsRead` en fire-and-forget.
- **Fix upload soumission** : un membre sans dossier participant (première connexion) ne voyait pas la zone de dépôt car `canUploadEnSoumission` rejetait le statut `null`. La condition accepte désormais `null` ou `'soumission'`.
- **Nom du responsable en sidebar** : la sidebar affichait l'UID brut du responsable. Le nom est maintenant stocké en Firestore (`responsableComiteNom`) lors de la configuration du comité et affiché directement, sans lecture supplémentaire.
- **Blocage temporaire indexation prod** : header `X-Robots-Tag: noindex, nofollow, noarchive` ajouté dans `firebase.json` jusqu'au 3 novembre.

## v1.0.0-beta — En cours (2026-09-08)

### Fix tri admin/membres (2026-09-08)

- **Tri insensible à la casse et aux accents** : le tri par nom utilisait `localeCompare('fr')` brut qui produisait un ordre erroné sur Windows/Chrome (notamment `Y` trié avant `p`). Remplacé par une normalisation NFD + suppression diacritiques + `toLowerCase()` — résultat déterministe quel que soit le navigateur.
- **Fallback prenom quand nom vide** : les membres sans champ `nom` (ex. Yves, dont seul le prénom est renseigné) remontaient en tête de liste car `''` précède toute lettre. Désormais, si `nom` est vide, le tri utilise `prenom` comme clé effective.
- **Tri secondaire par prenom** : à `nom` égal (ex. deux Pralong), le tri se poursuit sur `prenom`.

### Fix stockage affiché admin/membres (2026-09-08)

- **totalStorage corrigé** : la colonne Stockage n'additionnait que `portfolio + themes + oneshots + documents`, ignorant `defis`, `sorties` et `expositions`. Tous les champs sont maintenant inclus.

### Maintenance — recount compteurs OneShot (2026-09-08)

- **Nouveau bouton "Compteurs one-shots"** dans Admin → Maintenance → Recalculs : recalcule `nbInscrits` et `nbThemes` pour tous les one-shots en lisant les sous-collections réelles (même pattern que le recount thèmes existant).

### Script dump Firestore (2026-09-08)

- **`scripts/dump-firestore.js`** : script Node.js pour exporter une ou plusieurs collections Firestore en JSON local (`scripts/data/`, gitignorés). Usage : `node scripts/dump-firestore.js [collections…]`. Utile pour diagnostic et debug des données.

---

## v1.0.0-beta — En cours (2026-08-31)

### Gestion des photos OneShot — UX (2026-08-31)

- **Suppression de la zone "Déposez des photos ici"** : le hint CDK dans les sections thème était trompeur (ressemblait à une zone d'upload alors que l'upload se fait uniquement en haut de page). Supprimé ; le drag-and-drop entre sections reste fonctionnel.
- **Masquage des sections vides hors gestion** : quand la gestion des photos est clôturée (phase vote/résultats), les sections thème sans photos n'apparaissent plus.
- **Tri des photos par membre** : dans chaque section, les photos sans membre assigné apparaissent en premier, puis les autres triées alphabétiquement par nom de membre.

### Configuration de la fenêtre "En ce moment" (2026-08-31)

- **Paramétrage admin** : deux nouveaux champs dans Admin → Config → "Fenêtre des événements" : *Jours avant* et *Jours après* l'événement. Remplace les valeurs fixes de ±7 jours. Défaut : 7 / 7.

### Badges de statut des cartes événement (2026-08-31)

- **Fix badge sortie** : une sortie dont la date est passée mais encore visible en "En ce moment" (via `dateFinSoumission`) affichait incorrectement "À venir". Nouveau comportement : "Soumission en cours" (vert) si la soumission est encore ouverte, "Terminé" (gris) si elle est clôturée.

---

## v1.0.0-beta — En cours (2026-08-23)

### Visibilité invité et sidebar mobile (2026-08-23)

- **Épuration vue invité** : suppression de tous les textes "Connectez-vous pour…" sur les pages d'événements publics (défi, exposition) ; sections participants et stats membres (inscrits, votes) masquées pour les visiteurs non connectés — le contenu riche (description, photos, dates) reste visible.
- **Sidebar allégée pour invités** : chaque page événement n'affiche que l'essentiel à un visiteur non connecté — date de sortie uniquement pour sorties, clôture des votes pour les défis, dates d'exposition + thème (box dédiée) pour les expositions, date pour les one shots. Les box vides ou inutiles (participants, stats membres, visibilité) sont masquées.
- **Sidebar mobile en haut** : sur mobile, la sidebar des pages événement (sortie, défi, exposition) passe désormais au-dessus du contenu principal pour un accès immédiat aux informations clés.

### Algorithme "En ce moment" — date de fin effective (2026-08-23)

- **Prise en compte de `dateFinSoumission`** : une sortie reste dans la section "En ce moment" jusqu'à 7 jours après sa date de fin de soumission (et non plus 7 jours après sa date d'événement). La requête Firestore est étendue à 30 jours pour capturer les sorties récentes dont la fenêtre de soumission est encore ouverte ; les doublons éventuels dans la section "Terminés" sont dédupliqués côté client.

### Nettoyage Firestore (2026-08-23)

- **Suppression des listeners live orphelins** : 23 méthodes de service retournant des streams Firestore en continu (`collectionStream`/`docStream`) supprimées — elles avaient toutes un équivalent `Once` et n'étaient plus consommées par aucune page. Services nettoyés : `ThemeService`, `SortieService`, `OneShotService`, `DefiService`, `PhotoService`, `DocumentService`, `AuthService`.
- **Migration `documents.ts` (page membre)** : la page documents membres passe en lecture one-shot (chargement à l'ouverture + mises à jour locales après upload/modification/suppression), alignée sur le pattern de toutes les pages admin.

---

## v1.0.0-beta — En cours (2026-08-12)

### Corrections (2026-08-12)

- **Fix notification like portfolio** : le bouton ♥ sur les cartes de la galerie membre ne déclenchait pas de notification ; corrigé en passant le paramètre `notif` manquant à `toggleLikePhoto` dans `membre-detail.ts`.

---

## v1.0.0-beta — En cours (2026-08-11)

### Nettoyage, corrections et améliorations (2026-08-11)

- **Inscription supprimée** : la page `/register`, la route, le guard `loginGuard` et la méthode `register()` du service ont été supprimés. La seule façon de créer un compte est désormais l'invitation par un admin via lien email.
- **Tests supprimés** : les fichiers `.spec.ts` inutiles et les dépendances `vitest` / `jsdom` retirés de `package.json`.
- **Prettier appliqué** : 105 fichiers formatés pour uniformiser le style de code.
- **Articles — permissions d'édition** : seul le créateur de l'article ou un admin peut désormais le modifier. Les contributeurs peuvent créer des articles mais plus éditer ceux des autres.
- **Dark mode — pages Le Club** : les couleurs hardcodées du rendu Markdown (liens, en-têtes de tableau) corrigées pour le mode sombre. Overrides déplacés dans `styles.css` (ViewEncapsulation impose cette contrainte).
- **Modals scrollables** : les modals portfolio, login et changement de mot de passe peuvent maintenant scroller sur petits écrans quand le contenu dépasse la hauteur de l'écran.
- **Dernière connexion** : mise à jour au démarrage de l'app (session restaurée ou login explicite), au plus une fois par jour pour limiter les writes Firestore.

---


## v1.0.0-beta — En cours (2026-08-08)

### Infrastructure dev/prod + corrections UI admin (2026-08-08)

- **Branches git** : `develop` → site de test, `master` → prod. Deux workflows GitHub Actions séparés (`deploy-dev.yml` / `deploy-prod.yml`).
- **Firebase prod** : projet `clubphototaintournon-prod`, hosting `clubphoto-taintournon.web.app`. Dev : hosting `clubphoto-taintournon-test.web.app`.
- **`set-env.js`** : flag `PRODUCTION` lu depuis les secrets CI pour distinguer dev (`false`) et prod (`true`).
- **Pages admin centrées** : `margin: 0 auto` ajouté sur tous les conteneurs admin (manquait partout).
- **Pages admin — largeur** : `admin/config`, `admin/pages`, `admin/dossiers` élargis à 1200px pour être cohérents avec le reste du dashboard.

### Bannière site de test + suppression lien inscription (2026-08-08)

- **Bannière orange** affichée en haut du header sur le site de dev (`environment.production = false`), invisible en prod — indique clairement que les données ne sont pas réelles.
- **Lien "Pas encore de compte ? S'inscrire"** supprimé de la modale de login — l'inscription se fait uniquement par invitation.

### Couvertures événements comptabilisées dans le stockage (2026-08-08)

Les photos de couverture des événements (sorties, thèmes du mois, défis, one-shots, expositions) sont maintenant comptabilisées dans les statistiques de stockage du dashboard admin.
- **Taille stockée à l'upload** : chaque `setCouverture()` / `setImageEvenement()` enregistre `photoCouvertureFileSize` (ou `imageEvenementFileSize` pour les sorties) sur le document Firestore de l'événement.
- **Effacement à la suppression** : `removeCouverture()` / `removeImageEvenement()` supprime le champ avec `deleteField()`.
- **Dashboard** : les couvertures s'additionnent dans la catégorie de leur événement (ex. les couvertures de sorties s'ajoutent à la barre "Sorties") — pas une section à part, intégré naturellement dans la répartition existante.

### UX formulaires d'édition événements (2026-08-08)

Uniformisation des formulaires d'édition pour toutes les pages d'événements (sortie, OneShot, défi, exposition) :
- **Boutons Annuler / Enregistrer déplacés en haut à droite** du panneau d'édition, dans un header flex avec le titre à gauche.
- **Photo de couverture déplacée en bas** du formulaire sur toutes les pages (formulaires de création et d'édition).
- **Scroll automatique sur la première erreur** lors d'un enregistrement invalide, avec `markAllAsTouched()` sur les ReactiveForm et focus sur le premier champ `.ng-invalid`.
- **Icônes nettoyage exposition** remplacées par `mat-icon-button` Material.
- **Photo de couverture** : interface unifiée sur toutes les pages événements (overlay Changer/Retirer au survol, zone de drop 16/9, même CSS).

### Exposition — refonte workflow & nettoyage (2026-08-07)

Refonte profonde du workflow d'exposition après retours d'usage : les transitions d'état sont maintenant majoritairement **date-driven**, le code mort a été purgé et le label final renommé.

- **Workflow date-driven** : `getExpoStatut()` dérive l'état directement depuis les dates (`dateFinIdeation`, `dateFinSoumission`) — seuls `votation` et `cloture` restent des champs `statut` explicites. `passerNettoyage()` supprimé du service.
- **"Terminer l'idéation"** : le bouton raccourci avance `dateFinIdeation` à hier (déclenche le nettoyage immédiatement via la logique date-driven) plutôt qu'écrire un `statut`.
- **Visibilité des photos** : `dateOuverturePublic` remplacée par un booléen `photosPubliques`. Un bouton on/off "Publier les photos / Réserver aux membres" est affiché dans la section "En exposition" (visible si l'expo elle-même est publique). La sidebar affiche l'état en lecture seule.
- **Formulaire d'édition enrichi** : `themeChoisi` (effacer = revenir en nettoyage), toutes les dates éditables, avertissements contextuels selon la phase en cours.
- **Verrouillage des dates** : une fois le thème sélectionné, `dateDebutIdeation`, `dateFinIdeation` et `dateFinVote` sont verrouillées dans l'édition via `FormControl.disable()`. Vider le champ "Thème choisi" les déverrouille.
- **Modal de confirmation** au lancement de la soumission : récapitulatif thème + date limite, warning verrouillage, et "C'est votre dernier mot, [Prénom] ?" avec le prénom du membre connecté.
- **Label "En exposition"** : renomme l'ancien label "Clôturé" sur toutes les pages, badges et le guide — le terme reflète mieux la réalité (les photos sont visibles, l'expo existe).
- **`exposition_workflow.html`** : document HTML autonome et partageable à la racine du projet — diagramme de flux, cartes des boutons raccourcis, tableau des dates avec badges de verrouillage, tableau de visibilité.
- **Nettoyage de code** : 5 streams Observable supprimés de `ExpositionService` (seules les variantes `...Once()` sont utilisées), `statut: 'soumission'` retiré (date-driven), imports orphelins nettoyés, 3 classes CSS inutilisées supprimées (`.btn-toggle-vis`, `.btn-save-vote`, `.btn-retour`).

### Corrections et améliorations — Exposition & stockage (2026-08-07)

- **Taille thumbnail incluse dans fileSize** : tous les services d'upload (portfolio, thèmes, sorties, oneshots, défis, expositions) comptabilisent désormais `photo principale + thumbnail` dans `fileSize` et dans `storageUsed` — la taille affichée dans le dashboard correspond exactement à l'espace réellement occupé sur Firebase Storage.
- **Exposition — thumbnails** : les photos d'exposition génèrent maintenant un thumbnail 600px (comme tous les autres types d'activité) ; la grille affiche le thumbnail, la lightbox la pleine résolution.
- **Bug fileSize défis** : `defi.service.ts` capturait `file.size` avant compression ; corrigé en `compressed.size` — les compteurs de stockage afficheront désormais la taille réelle uploadée pour les nouvelles soumissions.
- **Exposition — max photos modifiable en soumission** : le champ "Max photos par membre" n'était éditable que jusqu'à la phase nettoyage ; désormais aussi accessible et sauvegardé en phase soumission.
- **Exposition nettoyage — votes visibles** : les scores de votes (issus d'un tour de votation précédent) s'affichent maintenant à côté de chaque suggestion dans la liste de curation.
- **Exposition nettoyage — sidebox** : le bloc "Votation" (membres ayant voté, votes exprimés, votes/membre) apparaît dans la sidebox dès que des votes existent, même en phase nettoyage.
- **Exposition nettoyage — sélecteur thème** : dans "Sélection du thème définitif", les gagnants (tous les ex-aequo) remontent en tête de liste (★) triés alphabétiquement, puis le reste en alpha — sans pré-sélection automatique.
- **Guide du site** : la section "Types d'activités" affiche maintenant des chips colorés (teal / rouge / ambre / violet) cohérents avec le code couleur du reste du site.

### Migration Firebase natif + Angular 22 (2026-08-06)

Suppression complète de `@angular/fire` (bloqué en `21.0.0-rc.0`) au profit du SDK Firebase natif, puis montée en version Angular 21 → 22.

- **SDK Firebase natif** : `src/app/utils/firebase.ts` — singletons `db`, `auth`, `storage` + helpers `collectionStream<T>()` et `docStream<T>()` (wrappers `onSnapshot` → Observable, remplacent `collectionData`/`docData` d'AngularFire).
- **Boilerplate éliminé** : 355 occurrences de `runInInjectionContext` supprimées sur 14 services. Les fonctions SDK natif n'ont jamais besoin du contexte d'injection Angular.
- **`AuthService`** : `authState(auth)` → `new Observable(sub => onAuthStateChanged(auth, ...))` + `docStream` pour le profil.
- **Guards** : `inject(Auth)` supprimé — `auth.authStateReady()` est une API native Firebase identique.
- **`@angular/fire` supprimé** du `package.json`.
- **Angular 22.1.0** (`ng update @angular/core@22 @angular/cli@22`) + TypeScript 6.0.3.
- **PrimeNG 22** mis à jour (peer dep Angular 22 requis).
- **Migration automatique** : `ChangeDetectionStrategy.Eager` ajouté à tous les composants (55 fichiers) par le schematic Angular 22.

### Exposition photo — nouvelle fonctionnalité (2026-08-06)

Nouveau type d'activité **Exposition** avec une machine à 5 statuts : Idéation → Nettoyage → Votation → Soumission → Clôturé.

- **Création** dans `membre/sorties/creer` (option "🖼 Exposition") : dates d'idéation (début + fin, obligatoires), date physique de l'expo et date d'ouverture au public (optionnelles, modifiables en tout temps), max photos par membre.
- **Page de gestion** `/galeries/expositions/:id` : titre et description éditables en tout temps. Sidebar avec calendrier complet, participation, et statistiques de vote.
- **Idéation** : les membres soumettent des thèmes librement. Bouton rapide "Terminer l'idéation" pour l'organisateur.
- **Nettoyage** : l'organisateur active/désactive/édite les suggestions. Tri A→Z ou par score de votes. Deux sous-phases : 1re passe (3 votes/membre par défaut), 2e passe si ex-æquo (1 vote/membre par défaut). Bouton "Mettre en votation".
- **Votation** : les membres votent avec leurs jetons. Statistiques en temps réel (membres ayant voté, votes exprimés). Bouton rapide "Terminer le vote". Retour au nettoyage possible si ex-æquo.
- **Soumission** : le thème définitif est sélectionné, les membres uploadent leurs photos (EXIF extrait, compression automatique). Lightbox plein écran avec infos EXIF au clic. Bouton "Clôturer" pour l'organisateur.
- **Clôturé** : galerie des photos soumises, accessible selon `dateOuverturePublic` pour les non-membres.
- **Catégorisation dans la liste** : À venir (si `dateDebutIdeation` future), En ce moment (en cours), Terminée (si `dateExposition` + 7 jours dépassée).
- **Notifications** : quand un admin/organisateur supprime la photo d'un autre membre, celui-ci reçoit une notification avec lien direct vers l'exposition.
- **Modale de confirmation contextuelle** : boutons non-destructifs en violet ("Terminer", "Clôturer") au lieu du rouge "Supprimer".

### Guide du site — refonte en 4 onglets (2026-08-06)

Le guide passe d'un unique long défilement (avec bouton PDF) à **4 onglets** accessibles à tous les membres connectés, sans restriction de rôle.

- **Informations générales** : rôle du site, fonctionnalités communes (navigation, upload, EXIF avec champ Définition ajouté, likes/commentaires), section dédiée à la description des 6 types d'activités. Le Calendrier est décrit comme accessible sans connexion (certains éléments masqués pour les visiteurs non connectés).
- **Pour les membres** : workflows de participation par activité — Actualités, Calendrier, Documents, Portfolio, Thème du mois, Sorties/Ateliers, Défi Photo, OneShot, Exposition.
- **Pour les contributeurs** : Thèmes du mois et Réunions en tête (accessibles aux contributeurs), puis création et gestion de chaque type d'activité, cycle de vie détaillé avec badges de statut.
- **Pour les admins** : Gestion des membres, Tableau de bord, Maintenance (avec mise en garde), Configuration du site (terme "Image de la page d'accueil" en lieu et place de "Image héro"), Pages du site, Dossiers documents.

Le bouton "Imprimer / Enregistrer en PDF" et le bouton "Retour en haut" ont été supprimés.

### Calendrier — correction erreur Firebase pour les visiteurs non connectés (2026-08-06)

`calendrier.ts` appelait `getExpositionsOnce()` pour tous les utilisateurs, déclenchant une erreur Firestore (`Missing or insufficient permissions`) pour les anonymes — la règle exige `isLoggedIn() || statut == 'cloture'`. Correction : `switchMap(loggedIn => ...)` bascule sur `getPublicExpositionsOnce()` pour les non-connectés. Le bouton "Gérer les réunions" passe de `isAdmin()` à `isEditor()` pour être cohérent avec la route déjà protégée par `editorGuard`.

### Navigation admin — raccourcis déplacés vers les pages concernées (2026-08-06)

Les liens "Thèmes du mois" et "Réunions" ont été retirés du menu admin du header. À la place, un bouton "Gérer les thèmes du mois" apparaît en haut à droite de `/galeries/themesdumois`, et un bouton "Gérer les réunions" en haut à droite de `/calendrier`. Ces boutons ne s'affichent que pour les admins et les contributeurs. Les routes `/admin/themes` et `/admin/reunions` sont désormais accessibles aux deux rôles (garde `editorGuard`).

### Actualités — correction de l'ordre après "Charger plus" (2026-08-04)

Après un chargement supplémentaire, les nouveaux articles s'inséraient au milieu de la liste déjà affichée (selon leur `dateCreation`), ce qui donnait l'impression que l'ordre changeait. Cause : le `filtered()` re-triait l'intégralité du tableau à chaque page. Correction : remplacement du `.sort()` global par une **partition stable** — les épinglés actifs d'abord (dans leur ordre Firestore), le reste ensuite (dans leur ordre Firestore). Les nouvelles pages s'ajoutent proprement à la fin, sans bouleverser ce qui est déjà affiché.

### Actualités — pagination + tri épinglé (2026-08-04)

Chargement initial de 6 articles, puis "Charger plus" par tranche de 3 (`getDocs` avec curseur `startAfter`). Le tri est géré au niveau Firestore (`orderBy('epingle', 'desc')` + `orderBy('dateCreation', 'desc')`) : les articles épinglés apparaissent toujours dans les premières pages, même s'ils sont anciens. Trois index composites ajoutés dans `firestore.indexes.json` (et créés dans la Console Firebase) pour couvrir les trois cas de la requête (anonyme / membre / admin). Côté client, un badge 📌 (`push_pin`) s'affiche en haut à droite des cartes d'articles épinglés actifs (épingle active et date événement future ou absente). Épinglés expirés (date passée) sont traités comme des articles normaux côté tri.

### Notifications — bouton "Supprimer les lus" (2026-08-04)

Inversion du comportement du bouton de suppression groupée : au lieu de supprimer les notifications non lues (contre-intuitif — on efface ce qu'on a déjà vu), le bouton supprime désormais les **notifications lues**. Phase 1 : "Supprimer les lus" (s'affiche tant qu'il reste des notifications lues) ; phase 2 : "Tout supprimer" (quand il ne reste que des non lues ou aucune). La suppression est basée sur les IDs déjà chargés dans le signal local plutôt qu'une re-query Firestore avec `where('lu', '==', false)` — évite de manquer les docs anciens sans le champ `lu`.

### Admin Réunions — rafraîchissement de la liste après création (2026-08-04)

La liste des réunions était chargée une seule fois au montage du composant (`getDocs` one-shot via `toSignal`). Après création d'une réunion, la liste ne se mettait pas à jour sans F5. Correction : `reunions` passe de `toSignal(observable)` à un `signal<Reunion[]>` avec méthode `loadReunions()` appelée au montage et après chaque `creer()`.

### Fix double étoiles sur les champs obligatoires (2026-08-04)

Angular Material ajoute automatiquement un `*` sur les labels de champs `Validators.required`. Un `*` manuel dans les `<mat-label>` produisait `**`. Correction dans : Thèmes du mois (titre, mois, année, fin du vote), Admin Réunions (titre), Compléter le profil (nom, mot de passe, confirmation), Sortie-détail (titre), Créer un événement (type, titre, thème à photographier). Le champ "Thème à photographier" dans le formulaire de création d'événement (type Défi) est simultanément rendu optionnel (`Validators.required` retiré de l'`effect()`).

### Défi — champ Thème optionnel + affichage dans la fiche détail (2026-08-04)

Le champ "Thème / sujet à photographier" n'est plus obligatoire à la création d'un défi (formulaire `defi-creer` et formulaire unifié `sortie-creer` type Défi Photo). Label mis à jour en "(optionnel)", message d'erreur réduit à "3 caractères minimum". Si le thème est renseigné, il apparaît dans la sidebar de `/galeries/defis/:id` dans une carte dédiée (entre le calendrier et les votes restants).

### Page Maintenance admin — séparation du tableau de bord (2026-08-04)

Les opérations d'entretien lourd sont extraites du tableau de bord vers une nouvelle page dédiée `/admin/maintenance`, accessible via **Admin → Maintenance** dans le header. Bannière d'avertissement en haut : "opérations à utiliser avec parcimonie — lecture approfondie". Deux sections : **Nettoyage photos** (6 panneaux : Thèmes, One-shots, Défis, Sorties, Actualités, Orphelins Storage, chacun avec date picker et badge lecture approfondie) et **Recalculs** (compteurs Thèmes du mois + espace utilisé par membre). Le tableau de bord (`/admin`) ne conserve que les KPIs, les graphes de stockage et le top membres. Suppression du composant mort `AdminDashboard` (sidenav jamais routé — 4 fichiers).

### Documents — modification par les admins (2026-08-03)

L'admin voit désormais le bouton "Modifier" sur tous les documents (pas seulement les siens). `canEdit()` accepte `isAdmin()` en plus du propriétaire. Correction associée : quand un admin remplace le fichier d'un autre membre, le delta de taille est imputé sur le quota de l'uploadeur original (`doc.uploadeurUid`) et non sur celui de l'admin.

### Notifications — fix dark mode et bouton adaptatif (2026-08-03)

Correction du survol des notifications non lues en mode sombre : la couleur de fond `#e4eeff` (codée en dur, invisible en dark) est remplacée par `var(--notif-unread-hover-bg)` (nouveau token CSS : `#ddeaff` en clair, `#1f3258` en sombre). Même correction pour le hover du bouton "danger" (`#ffebee` → `rgba(229,57,53,0.15)`). Comportement du bouton de suppression rendu adaptatif : quand il existe des notifications non lues, le bouton affiche "Supprimer non lus" (nouvelle méthode `deleteUnread` dans `NotificationService`) ; une fois toutes lues, il affiche "Tout supprimer".

### Calendrier — défis photo (2026-08-03)

Les défis photo apparaissent désormais dans la page `/calendrier` comme 4ᵉ type d'événement (aux côtés des réunions, one-shots et sorties). Filtre "Défi" ajouté. Carte verte avec badge statut (À venir / Soumissions / Vote / Résultats) et plage de dates. Le calcul "passé" repose sur `dateCloturVotes` (et non `dateDebutSoumission`). Membres connectés : chargement via `getDefisOnce()` (tous) ; visiteurs : `getPublicDefisOnce()`.

### Réunions — documents liés (admin + calendrier) (2026-08-03)

**Admin (`/admin/reunions`)** : chaque réunion (à venir et passées) dispose d'une section "Documents" dans son détail. Deux modes d'ajout : upload d'un nouveau fichier (type `'reunion'`, rangé automatiquement dans le dossier "Réunions" — créé à la volée si absent) ou liaison d'un document général existant via un picker avec recherche. Badge "Ajouté" (vert) pour les fichiers uploadés directement, "Lié" (bleu) pour les documents généraux liés. Croix de retrait : supprime le fichier si `type:'reunion'`, délier seulement si général. Suppression d'une réunion : délie les documents liés sans les supprimer. `ClubDocument` étendu avec `type?: 'general'|'reunion'` et `reunionId?: string`. Nouvelles méthodes dans `DocumentService` : `getDocumentsOnce`, `getDocumentsByReunion`, `lierAReunion`, `delierReunion`, `unlinkDocumentsByReunion`. Règle Firestore `documents` mise à jour : `allow update` accepte désormais `isAdmin()` en plus du propriétaire.

**Calendrier (`/calendrier`)** : les cartes réunion affichent la liste des documents liés (membres connectés uniquement), avec icône, nom et lien de téléchargement. Chargement paresseux et mis en cache par `reunionId` via un signal `Record<string, ClubDocument[]>`.

### Dashboard admin — Maintenance : actualités, storageUsed défis, corrections orphelins (2026-07-16)

**Nettoyage actualités** : nouveau panneau dans la section Maintenance du dashboard. Critère : `dateCreation < date choisie` (défaut −2 ans). Option checkbox « Expirés seulement » cochée par défaut (ne cible que les articles avec `statut === 'expire'`). Supprime le doc Firestore et l'image de couverture Storage (`articles/{id}/couverture.webp`) via `articleService.deleteArticle()`. Rafraîchit les KPI après exécution.

**Tracking storageUsed pour les défis** : les défis n'étaient trackés nulle part dans `storageUsed`. Ajout du champ `defis?: number` dans `UserProfile.storageUsed` (user.model.ts). `DefiService.uploadPhoto()` incrémente désormais `storageUsed.defis` à chaque upload ; `DefiService.deletePhoto()` le décrémente à chaque suppression. `AuthService.recalculateStorage()` scanne maintenant les sous-collections `defis/{id}/photos` et écrit `storageUsed.defis`. `AuthService.deleteMemberData()` supprime aussi les photos de défis du membre (Storage + Firestore). Dashboard : `storageByCat`, `storageTotal` et `topMembers` intègrent désormais les défis ; une 5ᵉ barre rouge apparaît dans le graphe stockage.

**Corrections scan orphelins** : 5 fichiers Storage légitimes étaient incorrectement identifiés comme orphelins (images couverture stockées sur le doc principal et non dans la sous-collection photos) : `sorties/{id}/evenement-cover` (`imageEvenementPath`), `themes/{id}/couverture` (`photoCouverturePath`), `oneshots/{id}/couverture` (`photoCouverturePath`), `defis/{id}/couverture.webp` (`photoCouverturePath`). Le préfixe `articles/` est maintenant inclus dans le scan orphelins avec les `couvertureStoragePath` des articles dans le known set. Le compteur de progression passe de 4 à 5 étapes.

### Dashboard admin — section Maintenance & nettoyage photos (2026-07-09)

Suppression de la section "Événements à venir" du dashboard (redondant avec le calendrier) et du compteur "à venir" dans la KPI card. Ajout d'un nouveau bloc **Maintenance** en bas du dashboard avec 5 panneaux : Thèmes du mois, One-shots, Défis, Sorties, et Orphelins Storage. Chaque panneau dispose d'un date picker (valeur par défaut : −2 ans), d'un bouton "Analyser" (preview à sec), d'un bouton "Nettoyer" (confirmation via `ConfirmService`) et d'une **checkbox "Conserver le top 3"** (cochée par défaut). Logique top-3 : conserve les 3 photos les mieux votées (ex-aequo inclus) ; si le 3ᵉ score est 0 (aucun vote), toutes les photos sont conservées. One-shots : top 3 par thème interne. Défis : top 3 global. Sorties : suppression totale des photos (pas de votes). Votes supprimés après chaque nettoyage. Barre de progression pendant l'exécution. Panel **Orphelins Storage** : `listAll()` récursif sur les 4 préfixes (themes/, oneshots/, defis/, sorties/), cross-référencé avec les `storagePath` Firestore ; affiche la liste des fichiers orphelins (max 100) avant suppression. Implémenté dans le nouveau `CleanupService` (`providedIn: root`). Règles mises à jour : `firestore.rules` — suppression des votes par admin (`|| isAdmin()`) sur les 3 collections de votes ; `storage.rules` — `allow list` pour utilisateurs connectés sur les 4 préfixes (`{allPaths=**}`) pour autoriser `listAll()`.

### Page d'accueil — alignement mode clair et animations (2026-07-09)

Correction du mix fond blanc/noir en mode clair sur la page d'accueil. La section "Nos activités" (`#141414` codé en dur) et les séparateurs film-strip (`#080808`) passent désormais par des variables CSS thématiques. Textes, cartes et badges de la section activités adaptés aux deux modes via `var(--text-*)` et `var(--bg-*)`. Ajout des variables `--film-strip-bg` et `--film-perf-color` dans `styles.css`. Navigation verticale (dots) adaptée au thème. Trigger des animations cartes décalé de `top 80%` à `top 50%` (toutes sections, galerie incluse) pour que les éléments n'apparaissent qu'une fois la section suffisamment visible. Cartes actualités (`actu-card`) : date (`0.72rem` → `0.82rem`) et espacement de label (`2px` → `3px`) alignés sur le style des cartes activités ; ajout de l'affichage conditionnel de `article.date` (📅) et `article.lieu` (icône localisation) quand renseignés.

### Uniformisation icône et couleur de lieu (2026-07-09)

Remplacement de l'emoji 📍 par `<mat-icon>location_on</mat-icon>` (classe `.lieu-icon`) dans l'ensemble de l'application : `event-hero`, `activite-card`, `calendrier`, `reunions`, `home`, `gps-consent-modal`. Ajout de `MatIconModule` dans les 4 composants qui en manquaient. Style global `.lieu-icon` dans `styles.css` (1 rem, `vertical-align: text-bottom`). Couleur du texte de lieu unifiée à `var(--c-blue)` dans tous les composants (`event-hero`, `activite-card`, `article-card`, `article-lightbox`, `calendrier`, `reunions`, `sortie-detail`) — liens cliquables vers Google Maps partout. Dans `home.html` les lieux convertis de `<p>` statiques en `<a>` cliquables. Icône calendrier dans `article-card` alignée sur `📅` (cohérence avec `activite-card`). Hero sombre : `.meta-lieu` passe de blanc `rgba(255,255,255,0.9)` à bleu clair `#90caf9` lisible sur fond d'image.

### Dashboard admin — indicateurs & visualisations (2026-07-08)

Refonte complète de la page `/admin` (Tableau de bord) : 4 KPI cards en temps-réel (membres, actifs 30 j., événements, articles publiés), section stockage avec barres de progression par catégorie (Portfolio / Thèmes / One-shots / Documents) + donut `conic-gradient` CSS avec total au centre, top-10 membres par stockage (barres horizontales), agenda des événements à venir (30 j.) fusionnant sorties et réunions. Bouton Actualiser. Responsive 4 → 2 → 1 colonne. Coût : **4 reads Firestore** au chargement (one-shot `getDocs`, aucun listener temps-réel).

### Admin — harmonisation titres et alignement gauche (2026-07-08)

Tous les titres des pages admin alignés sur le style des pages publiques : `font-weight: 300`, `letter-spacing: 1px`, `font-size: 2rem`, `color: var(--text-accent)`, soulignement `border-bottom: 3px solid #ffb300` (orange, remplace le rouge). Pages mises à jour : overview, membres, galeries, themes, reunions, config, pages, dossiers. Suppression des `margin: auto` sur les wrappers des pages à centrage incorrect (overview, membres, galeries, themes, reunions).

### Mode sombre — alignement des grands titres (2026-07-07)

Uniformisation du style des grands titres de pages publiques et membres : `color: var(--text-accent)` (bleu marine `#1a237e` en clair, indigo `#818cf8` en sombre) + soulignement orange `#ffb300`. Pages mises à jour : Portfolios des membres, Sorties & Défis, Thèmes du mois, Calendrier, Notifications, Préférences, Créer un défi, Portfolio personnel. Correction également des couleurs codées en dur dans `defi-creer.css` et des textes blancs sur fond blanc dans `portfolio.css`.

### Mode sombre — migration CSS complète (2026-07-07)

Remplacement de toutes les couleurs CSS codées en dur par des variables CSS (`--bg-page`, `--bg-surface`, `--text-primary`, `--border`, etc.) dans l'ensemble de l'application. Le thème clair/sombre est contrôlé via `html[data-theme]` dans `styles.css`. Ajout du token `--text-accent` (`#1a237e` / `#818cf8`) pour les titres. Correction du fond de page (layouts). Fichiers migrés : le-club, contact, actualites, register, completer-profil, admin-dashboard, overview, theme-detail, sortie-detail, defi-detail, profil, calendrier, reunions, config, galeries, admin-pages, membres, themes, membre-detail, oneshot-photos, guide, oneshot-detail (plus de 20 fichiers CSS).

### Optimisation lectures Firestore — galeries & pages événements (2026-07-03)

Réduction systématique des lectures Firestore sur toutes les pages galeries publiques : suppression des listeners temps-réel résiduels, pagination curseur côté Firestore, et chargement conditionnel par phase.

#### Galerie thèmes du mois (`/galeries/themesdumois`)
- **Visiteurs** : bouton "Voir & voter" masqué pour les visiteurs non connectés (accès résultats uniquement).
- **Liste — thèmes terminés** : passage d'un chargement unique (tous les thèmes en mémoire) à une vraie **pagination Firestore** avec curseur (`startAfter + limit(3)`). Cutoff = mois courant – 2 mois : les thèmes actifs/récents sont chargés en one-shot (≤ 5 docs), les terminés paginés 3 par 3 à la demande.
- **Page détail** (`theme-detail`) : **3 listeners temps-réel supprimés** (`collectionData/docData` → `getDocs/getDoc`). `soumissions`, `mesVotes` et `theme` passent en lecture ponctuelle avec signal `refreshTick` (appelé après upload, vote, like, suppression). `tousVotes` chargé une seule fois au passage en phase résultats (données figées). Nouvelles méthodes de service : `getThemeOnce`, `getMesVotesOnce`.

#### Galerie sorties / événements (`/galeries/sorties`)
- **Section "En cours"** : logique unifiée ±7 jours pour tous les types d'événements (Sorties, Défis, OneShots). Les OneShots passés en `resultats` restent visibles 7 jours via un nouveau champ `datePassageResultats` écrit automatiquement lors de la transition de statut.
- **Section "Terminés"** : **pagination Firestore** avec curseur (`startAfter + limit(4)`), 4 sorties affichées initialement, +4 par clic sur "Charger plus". Les autres types (Défis, OneShots) restent chargés intégralement (volume faible).

#### Portfolios membres (`/galeries/membres/:id`)
- Passage de listeners temps-réel à des lectures ponctuelles (`getPhotosMembreOnce` / `getPhotosVisiteurOnce`).
- Pagination client : 8 photos affichées initialement, bouton "Charger plus" par tranches de 4.

#### Défis photo (`/galeries/defis/:id`)
- **Chargement conditionnel par phase** pour `photos` et `votes` :
  - `a_venir` → aucune lecture (pas de photos ni de votes à ce stade).
  - `soumission` → uniquement les photos du membre connecté (`getMyPhotosOnce`, filtre Firestore), sauf admin/organisateur qui voient tout ; votes non chargés.
  - `vote` + `résultats` → toutes les photos et tous les votes (comparatif et classement universel).
- Nouvelle méthode de service : `getMyPhotosOnce(defiId, uid)`.

### Améliorations profil membre & galerie thèmes (2026-07-02)

- **Changement de mot de passe** : bouton "Changer le mot de passe" dans la sidebar de la page profil membre, ouvre une modale avec les champs mot de passe actuel / nouveau / confirmation. Ré-authentification Firebase avant la mise à jour (sécurité obligatoire). Fermeture automatique après succès.
- **Galerie thèmes du mois** : le thème "Vote en cours" s'affiche en première position dans le featured grid ; une fois le vote terminé, il descend dans la section "Thèmes terminés" (plus de doublon en haut).
- **Protection images** : clic droit désactivé sur toutes les images du site, drag-and-drop bloqué, sélection CSS désactivée — dissuasion téléchargement pour les visiteurs.

### Alignement layout pages détail événement (2026-07-02)

- **Sortie-detail** : refonte en hero + sidebar 280px + main. Édition du formulaire inline (signal `editMode`) au lieu d'une page séparée. Sidebar : Date, Lieu, Type, Participation, Inscrits N/max, Photos, Visibilité.
- **Oneshot-detail** : même pattern. `oneshot-gerer` absorbé dans `oneshot-detail` et supprimé (route `/membre/oneshots/:id/gerer` supprimée). Section Avancement (transitions de statut + barres de progression soumissions/votes) dans le main au-dessus des Participants. Thèmes CRUD inline dans le formulaire d'édition. `/membre/oneshots/:id/photos` reste une page séparée.
- **Admin thèmes** : champs `maxPhotos` et `maxVotes` verrouillés (disabled) quand le statut est `vote` — seule la date de fin de vote peut être étendue.

### Audit contraste CSS — correction des couleurs trop claires (2026-06-29)

- Audit complet de tous les fichiers CSS du projet (hors fichiers déjà corrigés).
- 57 corrections appliquées sur 15 fichiers : labels de champs rehaussés à `rgba(0,0,0,0.72)`, titres de sections à `rgba(0,0,0,0.65)`, textes informatifs (dates, métas, sous-titres) et textes d'aide/hint à `rgba(0,0,0,0.55)`, textes descriptifs à `rgba(0,0,0,0.58)`.
- Fichiers corrigés : `home.css`, `membres-galerie.css`, `membre-detail.css`, `theme-detail.css`, `defi-detail.css`, `notifications.css`, `sortie-creer.css`, `defi-creer.css`, `oneshot-gerer.css`, `admin/config.css`, `admin/admin-pages.css`, `vote-ranking.css`, `activite-card.css`, `event-hero.css`, `login-modal.css`.

### Défi photo — inscription optionnelle + nettoyage Storage (2026-06-28)

- Nouveau champ `inscriptionObligatoire` (coché par défaut) sur les défis : accessible à la création (formulaire dédié et formulaire unifié) et en édition.
- Workflow adapté : sans inscription, tout membre connecté peut soumettre directement ; la section Participants est remplacée par la liste des membres ayant uploadé une photo.
- Sidebar défi : ligne "Inscrits" renommée "Participants" pour les défis libres, avec le compte des soumetteurs uniques (`nbParticipants` dénormalisé) ; ligne "Photos soumises" ajoutée dès la phase soumission.
- Carte événement : badge "X inscrit(s)" ou "X participant(s)" selon le mode de participation.
- Label "Votes par participant" renommé "Votes par membre" partout (formulaires, fiches détail, guide).
- Style de la box Participants du défi aligné sur celui de la sortie-detail (rouge, vert, chips).
- **Cascade delete corrigée** : suppression d'un événement (sortie, oneshot, défi) efface maintenant tous les fichiers Storage associés (photos, miniatures, couverture) et toutes les sous-collections Firestore (inscriptions, thèmes, votes). La suppression d'une photo portfolio supprimait déjà correctement les deux fichiers.
- **Hero événements** : double dégradé (haut+bas), `object-fit: cover`, hauteur responsive `clamp(280px, 42vw, 560px)`. Hero contraint à 1200px (même largeur que le contenu) sur les pages sortie-detail, defi-detail et oneshot-detail.
- **Cohérence layout** : toutes les pages galeries publiques et gestion membre alignées à `max-width: 1200px` (themes-liste, theme-detail, oneshot-photos, oneshot-detail). Cartes "Ouvert" et "Résultats" de la page Thèmes du mois empilées pleine largeur avec hauteur `clamp(260px, 28vw, 400px)`.

### Page Événements — 3 sections (En cours / À venir / Terminés) (2026-06-28)

- La page `/galeries/sorties` passe de 2 à 3 sections : **En cours**, **À venir**, **Terminés**.
- Règle "programme de la semaine" : un événement à venir apparaît dans "En cours" dès le lundi de la semaine où il se déroulera, même s'il n'a pas encore commencé. Cela donne une visibilité sur le programme de la semaine en cours.
- Défis en phase `soumission` ou `vote en cours` → section "En cours" ; en `a_venir` → "À venir" (ou "En cours" si cette semaine).
- OneShots en `inscription`, `fermeture_inscriptions`, `vote` → "En cours" ; en `preparation` (créateur seul) → "À venir".
- Section "À venir" masquée automatiquement si vide et aucun filtre actif.
- Sous-titre de la page mis à jour : "organisés par les contributeurs et administrateurs".

### Rôle Contributeur + restriction création d'événements (2026-06-28)

- Rôle `redacteur` renommé `contributeur` partout : modèle `UserProfile`, garde `editorGuard`, `AuthService.getUserRole()`, sélecteur de rôle admin, page Actualités, règles Firestore.
- Création d'événement (Sortie, Défi, OneShot) désormais réservée aux contributeurs et administrateurs : `canActivate: [editorGuard]` ajouté aux routes `membre/sorties/creer` et `membre/defis/creer`.
- Guide du site (`/membres/guide`) mis à jour : toutes les occurrences "membre" dans les contextes de création d'événement corrigées en "contributeur ou administrateur".
- Firebase Analytics activé : `provideAnalytics` + `ScreenTrackingService` ajoutés dans `app.config.ts` (le `measurementId` était déjà présent dans `environment.ts`).

### Zone d'upload universelle drag & drop — Sortie (2026-06-28)

- Page `sortie-detail` : le bouton "+ Ajouter des photos" remplacé par une zone drag & drop cohérente avec le Défi et le Thème du mois.
- Logique d'upload extraite dans `processPhotoFiles(files)` (partagée entre drop et sélecteur fichier).
- Suppression de `@ViewChild('photoInput')` — la zone utilise un `<label>` avec `<input hidden>`.

### Notifications de vote — diffusion à tous les membres (2026-06-28)

- **Défi** : à la clôture des inscriptions pour le vote, notification envoyée à **tous les membres** (via `broadcast()`) au lieu des seuls inscrits (`sendToUser()` en boucle).
- **OneShot** : `updateStatut()` utilisait déjà `broadcast()` — comportement confirmé correct.
- **Thème du mois** : pas de notification possible (statut calculé automatiquement côté client, pas de trigger serveur).

### Visibilité Public/Membres pour Sorties et OneShots (2026-06-28)

- La visibilité (Public / Membres seulement) s'applique désormais à tous les types d'événements : Sortie Photo, Sortie Club, Atelier et OneShot (le Défi Photo l'avait déjà).
- Formulaire de création : le sélecteur Visibilité est sorti du bloc "Défi uniquement" pour s'afficher pour tous les types d'événement.
- Formulaire d'édition sortie (inline dans sortie-detail) : champ Visibilité ajouté.
- Page de gestion OneShot (`oneshot-gerer`) : sélecteur Visibilité ajouté, enregistrement via `updateVisibilite()`.
- Liste des activités (`/galeries/sorties`) : les événements "Membres seulement" sont masqués pour les visiteurs non connectés (filtrage client-side, aucun index Firestore supplémentaire).
- Pages détail (`/galeries/sorties/:id`, `/galeries/oneshots/:id`) : bandeau "Réservé aux membres connectés" si l'utilisateur n'est pas connecté.

### Miniatures 600 px pour grilles de cartes (2026-06-28)

- À l'upload (portfolio, sorties, oneshots, défis, thèmes), génération automatique côté client d'une miniature WebP 600 px en plus de la photo pleine résolution.
- La miniature est stockée dans Firebase Storage (`*_thumb.webp`) et son URL sauvegardée dans le document Firestore (`thumbnailUrl`, `thumbnailPath`).
- Toutes les grilles de cartes utilisent désormais `thumbnailUrl ?? url` : chargement 5×–10× plus rapide, bande passante réduite.
- Les suppressions nettoient aussi la miniature en Storage (`.catch(() => {})` pour la rétrocompatibilité avec les anciennes photos sans miniature).
- Nouveau preset `COMPRESS_THUMB` (600 px max).

### Consentement GPS par lot — OneShot (2026-06-28)

- Upload multiple photos dans OneShot : tous les EXIF sont lus en parallèle avant la boucle d'upload, le popup GPS n'apparaît plus qu'une seule fois si au moins une photo du lot contient des coordonnées, la réponse s'applique à l'ensemble du lot.

### Optimisation photos — resize par catégorie + WebP (2026-06-28)

- Refactorisation de `image-compress.ts` : fonction `compressImage(file, opts)` avec 8 presets nommés (`COMPRESS_PORTFOLIO`, `COMPRESS_EVENT`, `COMPRESS_THEME`, `COMPRESS_COUVERTURE`, `COMPRESS_ACTUALITE`, `COMPRESS_AVATAR`, `COMPRESS_BANDEAU`, `COMPRESS_HERO`).
- Sortie **WebP** pour tous les nouveaux uploads (−30 à 40 % de poids vs JPEG).
- Dimensions cibles : portfolio 3840 px, événements 2048 px, couvertures 1280×720, avatar 512×512, bandeau 1920×480, actualité 1200 px, hero 1920 px.
- 12 call sites mis à jour dans les pages et services.
- Chemins Storage mis à jour en `.webp` pour les nouveaux fichiers.
- Hints UI mis à jour sur toutes les zones d'upload : "Envoyez votre photo en pleine résolution · compressé automatiquement pour le site" pour les photos, dimensions recommandées pour les couvertures/avatars.

### Vote ouvert à tous les membres (2026-06-28)

- **Défi** : vote accessible à tous les membres connectés (plus uniquement aux inscrits) ; message "Seuls les participants inscrits peuvent voter" supprimé.
- **OneShot** : barre de progression admin corrigée — dénominateur = membres non suspendus (au lieu des inscrits seulement).

### Hero événement partagé — composant `event-hero` (2026-06-28)

- Nouveau composant standalone `app-event-hero` branché sur les 3 pages détail : `sortie-detail`, `defi-detail`, `oneshot-detail`.
- **Structure du hero** : haut-gauche lien retour, haut-droite boutons Modifier/Supprimer, bas : badge type + badge statut, titre, organisateur, date + lieu (lien Maps pour membres).
- **Badges frosted glass** : sur une photo de couverture sombre, les badges s'affichent en fond blanc semi-transparent + `backdrop-filter: blur`.
- **Description hors hero** : chaque page gère sa description dans son corps (encart `event-description` avec bordure gauche).
- **Défi** : thème (`d.theme`) affiché en italique dans `.defi-main` ; boutons modifier/supprimer retirés du panneau `.defi-aside`.
- **OneShot** : le bouton Modifier navigue vers `/membre/oneshots/{id}/gerer` via `goToGestion()`.
- Typo `claud` (artefact de code) supprimée dans `defi-detail.html`.

### Carte événement universelle — composant `activite-card` (2026-06-28)

- Nouveau composant standalone `app-activite-card` qui remplace les 6 blocs de carte répétés dans `sorties-liste` (3 types × 2 sections).
- Prend un `ActiviteItem` (`sortie | oneshot | defi`) + `loggedIn` + `isPast` en inputs.
- **Corrections OneShot** : lieu affiché avec lien Google Maps (comme Sortie), `nomCreateur` affiché (masqué invités).
- **Cover** : passage de `object-fit: contain` à `object-fit: cover` (fini les bandes noires).
- **Badges type** : vrais badges encadrés pour les 3 types — bleu ardoise (Sortie), vert (OneShot), orange (Défi).
- **Layout carte** : titre + organisateur sur la même ligne (space-between), date/lieu à gauche + badges inscrits/thèmes à droite alignés en bas, auto-wrap si manque de place.

### Alignement visuel des événements — héros, couvertures, formulaires (2026-06-27)

#### Héros photo de couverture — Sortie, OneShot, Défi

- **`galeries/sortie-detail`** — mode vue restructuré en héro pleine largeur : photo de couverture (`imageEvenementUrl`) en fond avec overlay sombre dégradé, titre/statut/meta/actions en surimpression. Sans photo : zone gris clair neutre. `object-fit: contain` pour afficher l'image entière sans rogner.
- **`galeries/oneshots/:id` (OneShotDetail)** — même héro pleine largeur avec `photoCouvertureUrl`. Héro sorti du conteneur `max-width: 860px` pour occuper toute la fenêtre, le contenu (gestion, inscriptions, thèmes, photos) reste centré à 860px.
- **`galeries/defi-detail`** — même correction `object-fit: contain`.
- **Badges de statut sur photo sombre** : fond blanc/verre dépoli (`backdrop-filter`) pour lisibilité maximale.

#### Photo de couverture dans les formulaires

- Renommé partout "Image de la carte" → **"Photo de couverture"** + conseil de format _16/9 — 1280×720 px (JPG ou PNG)_.
- **Formulaire "Organiser un événement"** (`sortie-creer`) — section couverture déplacée **en haut** du formulaire (avant Type/Titre), cohérent avec Défi.
- **Formulaire "Modifier l'événement"** (`sortie-detail` mode édition) — couverture déplacée en premier dans le formulaire.
- **Formulaire "Modifier le OneShot"** (`oneshot-gerer`) — couverture déplacée en premier (avant Date/Lieu/Thèmes).

#### Corrections UX formulaires admin

- **Alignement date-picker / mat-form-field** (`sortie-creer`, `sortie-detail`, `reunions`, `themes`) — `align-items: flex-end` sur les `.form-row` + `subscriptSizing="dynamic"` sur les mat-form-field côte à côte ; corrige le décalage vertical entre le champ date custom et les champs Material.
- **Admin Réunions & Thèmes du mois** — bouton "Annuler" rendu visible (bordure légère, couleur neutre). Clic sur l'en-tête d'une card en mode édition → annule l'édition (au lieu de ne rien faire) ; clic sur une autre card → flash rouge de la card en cours d'édition.

### Thèmes optionnels à la création d'un OneShot

- La section "Thèmes" apparaît dans le formulaire de création quand le type sélectionné est OneShot.
- L'utilisateur peut ajouter / supprimer des thèmes avant de valider ; ils sont écrits en Firestore juste après la création du doc OneShot.
- Entièrement optionnel : si aucun thème n'est saisi, le comportement existant est inchangé (ajout via "Modifier" après coup).

### Composant partagé `<app-vote-ranking>` — classement unifié (Défi, Thème du mois, OneShot)

- **Nouveau composant** `src/app/components/vote-ranking/` — carte de résultat unifiée : médaille 🥇🥈🥉 centrée au-dessus de la photo (rank ≤ 3), cercle numéroté `(N)` pour rank > 3, cadre coloré or/argent/bronze, photo carrée, nom + nombre de votes en dessous.
- **Classement dense** — ex-aequo gérés : 1-1-1-4, 1-1-3-3-5, etc. sur les 3 systèmes de vote.
- **Toggle "Voir la suite"** — photos rank > 3 cachées derrière un bouton ; les images ne sont pas dans le DOM avant le clic (économie de bande passante Firebase Storage).
- **`defi-detail`** — section résultats remplacée par `<app-vote-ranking>`.
- **`theme-detail`** — section résultats (membres et visiteurs) remplacée par `<app-vote-ranking>` ; likes retirés des cartes de résultats (accessibles via la lightbox).
- **`oneshot-detail`** — section résultats remplacée par `<app-vote-ranking>` par thème, état du toggle indépendant par thème ; visiteurs voient désormais toutes les photos (avec suite) sans les décomptes de votes.

### Optimisation lectures Firestore — pages publiques (visiteurs anonymes)

- **`home.ts`** — page d'accueil : 6 listeners temps-réel supprimés (articles, sorties, thèmes, photos, config hero, membres ×2) ; remplacés par des lectures ponctuelles `Once`. La liste membres est mutualisée via `shareReplay(1)` pour éviter deux lectures Firestore (`recentPhotos` et la section "Photographes" lisent le même snapshot sans double appel).
- **`membres-galerie.ts`** — galerie des membres publics : `getAllMembers()` (WebSocket persistant sur toute la collection `users`) → `getAllMembersOnce()`.
- **Services** — ajout des méthodes ponctuelles : `ArticleService.getPublicArticlesOnce()`, `ThemeService.getThemesOnce()` / `getSoumissionsOnce()` / `getTousVotesOnce()`, `PhotoService.getRecentPublicPhotosOnce()`, `ConfigService.getSiteConfigOnce()`.

### Optimisation lectures Firestore — passage aux lectures ponctuelles

- **Pattern « fetch + refresh »** — remplacement des abonnements temps-réel (`collectionData` / `docData`) par des lectures ponctuelles (`getDocs` / `getDoc`) sur toutes les pages événements et galeries, afin de limiter la consommation de quota Firestore (était à 26 % avec 2 testeurs).
- **`sortie-detail`** — `sortie`, `photos`, `inscriptions` convertis en `Once` + signal `refreshTick` ; `refresh()` appelé après chaque mutation (save, inscription, upload, like, couverture). Liste des membres (`allMembres`) chargée en une seule fois uniquement si l'utilisateur est organisateur ou admin.
- **`oneshot-detail`** — même traitement : `event`, `themes`, `photos`, `inscriptions`, `myVotes`, `allVotes` convertis en lectures ponctuelles avec `refreshTick`. `allVotes` ne charge les votes que si `statut === resultats` ou si créateur/admin. `allMembres` gardé derrière `canManage`.
- **Services** — ajout de `getSortieOnce`, `getPhotosOnce`, `getInscriptionsOnce` dans `SortieService` ; `getOneShotOnce`, `getThemesOnce`, `getPhotosOnce`, `getInscriptionsOnce`, `getMyVotesOnce`, `getAllVotesOnce` dans `OneShotService` ; `getAllMembersOnce` dans `AuthService`.
- **`sorties-liste`** — déjà converti lors de la session précédente ; `defi-detail` idem.

### Défi photo — visibilité soumissions phase de soumission

- **Organisateur traité comme un membre** — durant la phase de soumission, l'organisateur ne voit que ses propres photos (plus la vue « toutes les soumissions » réservée à l'admin).
- **Compteur total visible par tous** — le nombre total de soumissions s'affiche dans le sous-titre de phase pour tout le monde, pas seulement l'admin.
- **Accès zone upload** — l'organisateur doit s'inscrire au défi (comme n'importe quel membre) pour accéder à la zone d'upload ; l'admin conserve un accès direct.

### Sélecteur de date unifié

- **Composant `app-date-picker`** — composant standalone implémentant `ControlValueAccessor` ; remplace tous les `<input type="date">` et datepickers Angular Material dans l'application.
- **Semaine débutant le lundi** — colonnes Lun–Dim ; colonnes Sam/Dim en rouge pour distinction visuelle des week-ends.
- **Navigation 3 niveaux** — vue jours (grille 6×7) → clic sur le mois → vue mois (grille 4×3) → clic sur l'année → vue années (grille 4×3, 12 ans) ; flèches ‹ / › pour naviguer dans chaque vue.
- **Compatibilité double** — `formControlName` (ReactiveFormsModule), `[(ngModel)]` (NgModel), ou `[value]`/`(valueChange)` pour les filtres à signal.
- **Mise en page compacte** — classe CSS sur l'hôte (ex. `.filter-date-picker`) permet de surcharger la hauteur pour une barre de filtres compacte (38px).
- **Pages mises à jour** — `admin-dashboard/reunions`, `sortie-creer`, `sortie-detail`, `defi-creer`, `defi-detail`, `oneshot-gerer`, `sorties-liste`.

### Défi Photo dans le flux de création d'événement

- **Type "Défi Photo" intégré à `sortie-creer`** — plus besoin d'un bouton séparé ; le formulaire unique "Organiser un événement" propose Sortie Photo, Sortie Club, Défi Photo, Atelier et OneShot. Les champs spécifiques au défi (thème, 3 dates, quotas, visibilité) s'affichent dynamiquement.
- **Bouton "Créer un défi" supprimé** — retiré du header (desktop + mobile) et de la page Événements.
- **Guide du site mis à jour** — nouvelle section "Défi Photo" avec les 4 phases et les étapes de création/participation.

### Défi Photo — nouveau type d'événement

- **Modèle `Defi`** — statut calculé à la volée (`getDefiStatut()`) en 4 phases : `a_venir` → `soumission` → `vote` → `resultats`. Pas de statut stocké en Firestore.
- **Page détail `/galeries/defis/:id`** — 4 affichages selon la phase : à venir (dates + inscription), soumissions (upload photo, quota par membre), vote (photos anonymes, compteur de votes restants), résultats (classement + podium top 3).
- **Règles de confidentialité soumission** — pendant la phase de soumission, chaque inscrit ne voit que ses propres photos. L'organisateur et l'admin voient toutes les soumissions.
- **Création `/membre/defis/creer`** — formulaire avec titre, thème (sujet à photographier), description, 3 dates (début/fin soumission, clôture votes), quota photos/votes, visibilité (public/membres). Validation croisée des dates.
- **Inscription obligatoire** — seuls les inscrits peuvent soumettre et voter.
- **Extension des votes** — l'organisateur peut prolonger la date de clôture des votes depuis la page détail.
- **Intégration sorties-liste** — les défis apparaissent dans la page Événements avec filtre "Défi Photo" dans le dropdown type. Cartes en orange/ambre.
- **Bouton "Créer un défi"** — ajouté dans la page Événements et dans le menu Activités du header (desktop + mobile).
- **Préférences notifications** — nouvelle préférence "Défis photo" pour recevoir les annonces de nouveaux défis.
- **Règles Firestore** — accès lecture selon visibilité (`public`/`membre`), écriture organisateur/admin, votes strictement par l'auteur du vote.



### RGPD — CGU, Confidentialité, Mentions légales

- **3 nouvelles pages éditables** — `/cgv` (Conditions Générales d'Utilisation), `/confidentialite` (Politique de confidentialité), `/mentions-legales` — même pattern Markdown que Histoire/Bureau, éditables dans Admin → Pages du site.
- **Templates par défaut** — bouton "Charger le modèle" dans l'admin pour CGU, Confidentialité et Mentions légales ; modèles pré-rédigés adaptés au contexte d'un club photo (association loi 1901, Firebase, données membres, droits RGPD).
- **Modale d'acceptation unifiée** — remplace l'ancienne modale charte-seule. Affiche 1 ou 2 sections selon ce qui doit être accepté : section "Documents légaux" (liens vers CGU + Confidentialité, checkbox) et/ou section "Charte du club" (texte scrollable, checkbox). Bouton "Continuer" activé uniquement quand toutes les cases requises sont cochées.
- **Gestion des versions** — `cguVersion` dans `pages/cgv` (analogue à `charteVersion`), stockée sur le profil membre via `cguAccepteeVersion`. L'admin peut forcer une re-acceptation depuis Admin → Pages pour CGU ou Confidentialité.
- **Footer** — liens "CGU" et "Confidentialité" ajoutés au footer (en plus du lien "Mentions légales" existant).

### OneShot — flux complet vote

- **Gestion — section compacte** — la boîte "Gestion" dans la page OneShot est redessinée en deux colonnes côte à côte : avancement à gauche, lien vers les photos à droite (visible uniquement pendant les phases inscription/fermeture). "Fermer les inscriptions" devient le bouton rouge principal ; "Passer directement au vote" passe en fantôme à droite.
- **Droits d'inscription** — les membres peuvent s'inscrire/se désinscrire uniquement pendant la phase `inscription`. L'organisateur et l'admin gardent la main sur la liste jusqu'à l'ouverture des votes (`fermeture_inscriptions` inclus).
- **Page gestion des photos (`membre/oneshots/:id/photos`) — refonte complète** — photos regroupées par thème (non-assignées en tête), drag & drop entre sections pour changer le thème, selects membre/thème directement sur chaque carte (sauvegarde immédiate), nom de fichier affiché sous la vignette. En statut `vote` ou `resultats`, toutes les opérations sont bloquées (drag, selects, suppression).
- **Barre de progression des soumissions** — objectif 1 photo par membre par thème, visible dans la gestion et sur la page photos. Couleurs : vert = complet, orange = partiel, gris = vide, rouge = dépassement (un membre a plusieurs photos dans le même thème).
- **Détection des doublons membre/thème** — si un membre a plusieurs photos dans un même thème : avertissement ⚠ orange sur chaque carte concernée + bannière en haut de la page photos + message dans la gestion.
- **Blocage passage au vote** — les boutons "Passer directement au vote" et "Ouvrir les votes" sont désactivés si des photos ne sont pas entièrement assignées (membre + thème manquants). Message 🚫 rouge bloquant + ⚠ orange pour les doublons (informatif, non bloquant).
- **Barre de progression des votes** — pendant la phase `vote`, la barre de soumissions est remplacée par une barre de votes (X/Y votes par thème), visible par l'organisateur et l'admin. Aide à décider quand publier les résultats.
- **Organisateur inscrit — peut voter** — si l'organisateur est inscrit à son propre OneShot, il vote comme un membre (vue anonyme, boutons Voter). S'il n'est pas inscrit, il garde la vue admin (compteurs, noms visibles).
- **Vote — zone cliquable élargie** — toute la box blanche du bas de chaque carte est cliquable pour voter ou retirer un vote (plus seulement le texte du bouton).
- **Vote — retirer un vote** — cliquer sur une carte déjà votée retire le vote (`deleteDoc` Firestore). Règle Firestore `allow delete` ajoutée pour `oneshots/{id}/votes`.
- **Top 3 visiteurs — gestion des égalités** — en cas d'ex-æquo, tous les concernés sont affichés (ex : 1er-1er-3e-3e-3e = 5 photos affichées, pas de 2e place).
- **Liste des participants — toujours visible** — en phase vote et résultats, la liste des membres inscrits reste affichée pour les connectés (auparavant masquée).
- **Informations visiteurs — lieu et description masqués** — le lieu et la description des OneShots, événements et sorties ne sont plus visibles par les visiteurs non connectés (pages liste, détail, calendrier). Le bouton "Connexion pour s'inscrire" sur les OneShots du calendrier est supprimé.
- **Gestion — masquée en résultats** — la boîte Gestion disparaît une fois les résultats publiés (plus d'actions possibles à ce stade).
- **Guide du site — section OneShot mise à jour** — nouvelles cartes "Voter dans un OneShot" et "Gérer les photos", précisions sur les droits par phase, barre de progression et messages de blocage documentés.
- **Build — budgets Angular ajustés** — seuils JS (3 MB) et CSS (20 kB) mis à jour dans `angular.json` pour refléter la réalité de la stack (Angular + Material + PrimeNG + AngularFire). Zéro warning en build.

### Améliorations
- **Types d'événements mis à jour** — la liste passe à : Sortie Photo, Sortie Club, Atelier (suppression de "Repas"). Le filtre, les formulaires création/édition et le guide membre sont mis à jour en conséquence.
- **Photo de couverture — proportions respectées** — sur les cartes événements et OneShots, la photo s'affiche désormais en entier (`object-fit: contain`) avec fond sombre, sans recadrage.
- **Galerie accueil — sélection aléatoire** — les photos affichées sur la page d'accueil sont tirées aléatoirement parmi les photos publiques de membres à profil public (double condition membre public + photo publique), avec un pool de 60 photos renouvelé à chaque visite.
- **Galerie accueil — proportions respectées** — la mosaïque passe en colonnes CSS : chaque photo s'affiche à son ratio naturel, sans recadrage. 4 colonnes desktop, 2 sur mobile.
- **Nav dots accueil — stabilisée** — la section Galerie n'est plus pincée par GSAP (hauteur variable selon les photos). Les positions des dots sont recalculées depuis le DOM après chargement des photos pour rester précises.
- **CI/CD — faux échec déploiement corrigé** — le workflow GitHub Actions traite désormais l'erreur Firebase "already current active version" comme un succès, évitant le pipeline rouge quand aucun fichier n'a changé depuis le dernier déploiement.
- **Pages du site éditables (Markdown)** — Histoire, Le Bureau, Adhésion, Charte du site et Contact sont désormais éditables par les admins via Admin → Pages du site. Chaque page est rédigée en Markdown (titres, listes, liens, tableaux) et rendue automatiquement sur le site. Un lien "Aide Markdown ↗" est disponible dans l'éditeur.
- **Charte du site — validation obligatoire** — après connexion, si un membre n'a pas encore accepté la version courante de la charte, un modal plein écran non-dismissable lui présente le texte et l'oblige à accepter ou à se déconnecter. En refusant, il est déconnecté immédiatement. L'admin peut cocher "Obliger tous les membres à accepter la nouvelle version" lors de la sauvegarde de la charte pour déclencher une nouvelle vague d'acceptation.
- **Page Contact éditable** — la page `/contact` utilise le même système Markdown que les autres pages du site ; le comité peut y mettre à jour coordonnées, adresse et horaires sans intervention technique.
- **Image hero — source configurable** — dans Admin → Configuration du site, l'admin peut choisir entre une image uploadée manuellement (drag & drop) ou utiliser automatiquement la photo gagnante du dernier Thème du mois comme fond de la page d'accueil.
- **Admin → Pages du site** — renommage de "Pages du club" en "Pages du site" dans le menu admin (desktop + mobile) et dans le titre de la page, maintenant que la section inclut aussi Contact.

### Améliorations
- **Lightbox — fullscreen direct en mode vote** — dans les contextes à votation (OneShot en phase vote, Thème du mois en phase soumission/vote), cliquer sur une photo déclenche directement le fullscreen natif du navigateur (barre du browser masquée, plein écran OS) sans passer par le panneau lightbox. Un bouton × ferme la lightbox depuis le fullscreen. Le système `anonyme`/`hideLikes` reste actif si l'utilisateur revient au panneau via ESC.
- **Notifications — documents** — les membres abonnés reçoivent une notification `📁` lors du dépôt d'un nouveau document et lors du remplacement d'un fichier existant (pas lors d'un simple renommage). Une nouvelle préférence "Documents" est disponible dans `/membre/preferences` ; activée par défaut.
- **Suspension en temps réel** — un membre suspendu par un admin est déconnecté automatiquement sans attendre sa prochaine reconnexion. Un watcher Firestore sur le profil détecte le passage `isSuspended: false → true` et appelle `logout()` immédiatement.
- **Image de la carte (événements et OneShots)** — les organisateurs peuvent uploader une image illustrative pour chaque événement ou OneShot, visible sur la carte dans la liste `/galeries/sorties`. Upload via drag & drop ou "parcourir" dans le formulaire "Organiser un événement" (à la création), dans le formulaire "Modifier l'événement" (inline dans la page détail) et dans la page "Modifier le OneShot" (`/membre/oneshots/:id/gerer`). Les images se stockent dans Firebase Storage (`sorties/{id}/evenement-cover` et `oneshots/{id}/couverture`) et sont supprimées automatiquement à la suppression de l'événement. Pour les sorties passées, la logique de couverture automatique (photo avec le plus de likes) est conservée.
- **Notifications — suppression d'événement/OneShot** — quand un organisateur ou un admin supprime un événement ou un OneShot, tous les membres inscrits reçoivent une notification `sendToUser` (ignores les préférences d'abonnement) les informant de la suppression.
- **Suppression des messages "Connectez-vous"** — les invitations à se connecter visibles par les visiteurs non connectés sont supprimées (9 occurrences dans 6 fichiers : `photo-lightbox`, `calendrier`, `sortie-detail`, `theme-detail`, `oneshot-detail`). Les fonctionnalités restent simplement masquées.
- **Thème clair — login modal et pages galeries** — `login-modal`, `sortie-detail`, `oneshot-detail` passent entièrement en thème clair (fond blanc, bordures légères, bouton rouge `#cc0000`).
- **Articles — images non recadrées** — les images des articles utilisent `object-fit: contain` dans les cards (pas de rognage) et s'affichent à leur hauteur naturelle dans la lightbox (plus de ratio 16/9 forcé).

- **Bug fix — Boutons créateur invisibles sur `/galeries/oneshots/:id`** — le créateur (non admin) ne voyait pas les boutons ✏ Modifier, 🗑 Supprimer ni les contrôles de participants. Cause : la règle Firestore exige un token pour lire un OneShot en `preparation`, mais l'observable se créait avant que l'auth soit initialisée, échouait silencieusement et `event()` restait `undefined` → `isCreator()` = false. Correction : `event` est maintenant réactif sur `profile` via `toObservable + map(uid) + distinctUntilChanged + switchMap`, ce qui resoumet la lecture Firestore dès que l'UID est disponible.
- **Bug fix — Règles Firestore OneShot** — ajout de `allow delete` (créateur ou admin), ajout d'admin dans `allow update` (statut, titre, lieu…), règle étroite `hasOnly(['nbInscrits','nbThemes'])` pour les membres lors des inscriptions, admin autorisé sur la sous-collection `themes`.
- **Bug fix — Bouton d'avancement bloqué** — `avancer()` et `fermerInscriptions()` entourent l'`await` d'un `try/finally` : `transitioning` est toujours remis à false même en cas d'erreur Firestore, évitant que le bouton reste figé à "En cours…".
- **Bug fix — OneShot en préparation invisible dans Événements** — dans `/galeries/sorties`, le créateur d'un OneShot en statut `preparation` (brouillon) ne le voyait pas dans la liste. Correction : `sorties-liste` charge maintenant en parallèle les OneSHots publics et les OneSHots du membre connecté, et fusionne les brouillons sans doublons. Les autres membres ne voient toujours pas les brouillons des autres créateurs.
- **Participants OneShot — pouvoirs admin** — dans `/galeries/oneshots/:id`, l'admin peut désormais ajouter ou désinscrire des participants (bouton ×  sur les chips, zone "+ Inscrire un membre") au même titre que le créateur, pendant que les inscriptions sont ouvertes. Les notifications de désinscription mentionnent le rôle (`L'admin` ou `Le créateur`).
- **Création OneShot unifiée** — le bouton "+ Organiser un OneShot" disparaît de la liste Événements. La création passe désormais par le formulaire "+ Organiser un événement" avec un nouveau type "🏆 OneShot". Quand ce type est sélectionné, la date devient optionnelle, les champs "Inscription obligatoire" et "Max participants" sont masqués, et la soumission appelle `OneShotService.create()` puis redirige vers `/galeries/oneshots/:id`. Le formulaire supporte aussi le query param `?type=oneshot` pour un preselect direct. Le guide membre est mis à jour en conséquence (création, participation et gestion via Activités → Événements, plus de référence à `/galeries/oneshots`).
- **Notifications — suppression de photo par un privilégié** — quand un admin, un organisateur ou le créateur d'un OneShot supprime la photo d'un autre membre, ce membre reçoit automatiquement une notification de type `admin` (icône 🛡️) indiquant le rôle de l'auteur de l'action (`L'admin`, `L'organisateur` ou `Le créateur`), le titre de la photo quand il existe, et le contexte (portfolio, nom de l'événement, thème, ou OneShot). Couvre : portfolio (`galeries/membres`), événements (`galeries/sorties`), thème du mois (`galeries/themesdumois`), et OneShots (`galeries/oneshots`). Cliquer sur ce type de notification la marque comme lue sans déclencher de redirection.
- **Filtre Événements global** — dans `/galeries/sorties`, le filtre (texte, type, dates) s'applique désormais simultanément aux sections "À venir" et "Passés". Le compteur `X / Y` n'apparaît que si le filtre réduit effectivement le nombre de résultats.
- **Alignement OneShot ↔ Événement** — les pages OneShot sont harmonisées avec les pages Événement : boutons Modifier/Supprimer visibles au créateur et à l'admin, affichage de la date et du lieu, section Gestion (Avancement + Photos) intégrée directement dans la vue détail (`galeries/oneshots/:id`) plutôt que sur une page séparée. La page de modification OneShot (`membre/oneshots/:id/gerer`) est redessinée en formulaire épuré (même style que la modification d'événement). Nouveau champ `lieu` sur les OneShotS.
- **Événements — likes photos** — les ♥ sont restaurés sur les photos d'événements (`galeries/sorties/:id`), à la fois en overlay sur les cartes photos et dans la lightbox. Ces événements n'ayant pas de système de vote, les likes n'y sont pas ambigus.
- **OneShots dans la liste Événements** — les OneShots publics (statuts `inscription`, `fermeture_inscriptions`, `vote`) apparaissent désormais dans la section "À venir" de `/galeries/sorties`, et les OneShots en `resultats` dans "Passés". Carte distincte avec fond violet foncé, badge type "🏆 OneShot", badge statut coloré (vert=inscriptions, ambre=fermées, violet=vote, gris=résultats), nombre de thèmes et d'inscrits. Clic → `/galeries/oneshots/:id`. `nbInscrits` et `nbThemes` sont désormais dénormalisés sur le doc OneShot (incrémentés atomiquement à chaque inscription/désinscription et ajout/suppression de thème). Suppression du ternissage `opacity: 0.8` sur les événements passés.
- **Visibilité du portfolio membre** — chaque membre peut choisir dans son profil si son portfolio est `Public` (visible par tous, y compris visiteurs non connectés) ou `Membres` (connectés uniquement). Nouveau champ `visibilite` sur le doc user, sauvegardé depuis la page Profil (section avec deux cartes radio). La grille galerie membres masque les profils `membre` aux visiteurs non connectés, et masque les membres sans photo (`photoCount = 0`). La page portfolio public bloque l'affichage si le profil est `membre` et le visiteur non connecté. `photoCount` est incrémenté/décrémenté atomiquement à chaque upload/suppression photo portfolio, et recalculé par `recalculateStorage()` dans AuthService (à lancer une fois en admin pour les membres existants).
- **Thèmes du mois — dates calculées automatiquement** — les champs `Ouverture`, `Clôture` et `Fin du vote` sont supprimés du formulaire admin. Remplacés par un seul champ `Jours de vote` (défaut 15). Les dates sont calculées à la volée depuis le mois/année : ouverture = 1er du mois, clôture = dernier jour du mois, fin vote = clôture + N jours. L'affichage (cartes admin, galerie publique, page détail thème) reste identique. Le champ `mois/année` reste verrouillé dès que le thème est `ouvert` ; `jours de vote` est éditable jusqu'au début du vote. `getThemeDates()` centralisé dans `theme.model.ts`. Compatibilité ascendante : anciens docs sans `joursVotation` reçoivent un fallback de 15 jours.
- **Admin — Réunions : blocage flash édition** — même comportement que les thèmes : cliquer sur une autre réunion pendant qu'une édition est en cours bloque l'ouverture et fait clignoter le formulaire en rouge au lieu de fermer silencieusement la carte éditée.
- **Bug fix — Réunions : champs optionnels non effaçables** — modifier une réunion en vidant le champ `lieu` ou `description` ne supprimait pas la valeur Firestore (updateDoc ignorait les champs absents). Correction via `deleteField()` dans `ReunionService.modifier()` pour les champs vides.
- **Admin — Thèmes du mois (liste style calendrier)** — refonte complète de la page admin/thèmes : vue liste groupée par année avec cards dépliables (colonne colorée par statut — gris=à venir, vert=ouvert, bleu=vote en cours, gris pâle=terminé, badge statut, titre, flèche). Sélection du mois via deux `mat-select` (Mois + Année) avec remplissage automatique des dates (1er du mois → dernier jour → 15 du mois suivant). Logique de verrouillage : thème `en_attente` = tous les champs éditables ; thème `ouvert` = titre/description/maxPhotos/maxVotes éditables, mois et dates verrouillés ; thème `vote` ou `resultats` = lecture seule (pas de bouton Modifier). Avertissement orange si dateCloture est dans le passé ou aujourd'hui. Blocage des doublons mois/année à la création et à l'édition avec message d'erreur. Toggle "Afficher les terminés" pour les thèmes en résultats. Formulaire de création en panneau au-dessus de la liste. Ajout de `modifierTheme()` dans `ThemeService`.
- **Notifications — changement de date** — quand un organisateur modifie la date d'un événement (Sortie/Événement, Réunion, OneShot), tous les membres abonnés reçoivent une notification "La date de X a changé : lundi 15 juillet 2026". Implémenté via un `notifCtx` optionnel sur `updateSortie`, `modifier` (réunion) et `updateDate` (oneshot) ; la notification n'est envoyée que si la date a effectivement changé.
- **Événements (ex-Sorties Photo)** — renommage complet "Sortie Photo" → "Événement" dans le header desktop et mobile, le sous-titre des listes, et la page de création. Sélecteur de type `mat-select` compact (📸 Sortie Photo / 🎨 Atelier / 🍽️ Repas) dans les formulaires création et gestion. Badge type dynamique (emoji + label) sur chaque carte. Compteur d'inscrits `nbInscrits` affiché sur les cartes liste et dans les cards du calendrier quand `inscriptionObligatoire`. Fix Firestore : `updateSortie` filtre les `undefined` avant l'envoi pour éviter l'erreur "Unsupported field value: undefined".
- **Admin — Réunions (liste style calendrier)** — refonte de la page admin/réunions en vue liste groupée par mois, identique à la page Calendrier membre : cards dépliables (date col bleue, badge "Réunion", titre, flèche), formulaire d'édition inline dans la card, boutons Modifier/Supprimer, toggle "Afficher les passées", pagination "Voir plus". Formulaire de création en panneau au-dessus de la liste.
- **Calendrier** — les cards Événement affichent maintenant le vrai type de sortie (emoji + label dynamique) au lieu du texte fixe "Sortie photo". Informations d'inscription (`N inscrit(s) / max`) visibles dans le panneau déroulant.
- **Page d'accueil — animations d'entrée de section** — les cartes (À la une, Activités, Photographes) et les cellules (Galerie) arrivent toutes simultanément depuis des directions différentes (gauche, droite, haut) pendant que la section scrolle naturellement dans le viewport (`top 80%` → `top top`, scrub 0.8 sans pin). Chaque section se verrouille brièvement à l'écran une fois installée (`+=30%`). Navigation via les dots ou la flèche bas : vitesse proportionnelle à la distance (500 px/s, ease linéaire) pour que toutes les sections défilent au même rythme quel que soit le saut.
- **Page d'accueil — navigation verticale & flèche de scroll** — pilule de dots cliquables sur le côté droit (masquée sur mobile) : chaque dot correspond à une section, s'active en rouge avec la position de scroll, et un clic saute directement à la fin des animations de la section ciblée. "Accueil" remonte en haut de page ; "Rejoignez-nous" descend jusqu'au CTA. Les positions sont lues dans un `requestAnimationFrame` post-`ScrollTrigger.refresh()` pour tenir compte des spacers GSAP. Flèche rebondissante `position: fixed` en bas de l'écran : progresse de section en section selon la position courante, disparaît sur la dernière section.
- **Page d'accueil — séparateurs pellicule cinéma** — bande noire 56px avec perforations (repeating-linear-gradient) et ligne rouge centrale entre chaque section GSAP, renforçant l'identité photo du club.
- **Header — cloche de notifications sur mobile** — la cloche apparaît à gauche du burger ; elle ouvre/ferme le même panneau de notifications que le desktop (badge rouge si non-lus), avec largeur adaptée à l'écran.
- **Page d'accueil — animations GSAP pin+scrub** — les sections À la une, Activités, Galerie et Photographes utilisent désormais GSAP ScrollTrigger avec effet pin : chaque section se fige et les cartes/photos glissent en place une par une au rythme exact du scroll (scrub 0.8). Les photos de la galerie arrivent en grand depuis un côté alterné (gauche/droite), se réduisent et s'ajustent dans leur cellule de mosaïque. Les CSS Scroll-Driven Animations remplacent l'IntersectionObserver pour les éléments non-GSAP (directive `RevealDirective`).
- **Header fixe sur tous les écrans** — le header passe de `position: sticky` (desktop) à `position: fixed` partout, comme il l'était déjà sur mobile. Le layout public ajoute `padding-top: 122px` globalement ; la home compense avec `margin-top: -122px` pour que le hero reste plein écran derrière le header.
- **Documents — filtre texte** — champ de recherche par nom de fichier (case-insensitive, combinable avec les filtres dossier, "Mes documents" et tri date). Bouton ✕ pour effacer rapidement.
- **Header fixe — pages membres** — `MemberLayout` reçoit aussi `padding-top: 122px` global (idem `PublicLayout`) suite au passage du header en `position: fixed` sur tous les écrans.
- **Accueil — accès anonyme corrigé** — `getPublicArticles()` filtre explicitement `statut = publié` et `portee = public` pour respecter les règles Firestore qui bloquaient la requête sans `WHERE` pour les visiteurs non connectés (observable sur Edge). Index composite `statut + portee + dateCreation` ajouté dans `firestore.indexes.json`. ⚠️ Déployer les index : `firebase deploy --only firestore:indexes`.

- **Notifications — réunions** — la création d'une réunion envoie maintenant une notification broadcast à tous les membres abonnés (lien direct vers le calendrier avec la réunion déjà ouverte). Toggle "Réunions" ajouté dans `/membre/preferences`.
- **Notifications — like/commentaire** — le message indique désormais le titre de la photo (ex : "X a commenté votre photo «Coucher de soleil»"). Le lien ouvre le portfolio du membre ET déclenche automatiquement la lightbox de la photo concernée.
- **Notifications — lien avec deep-link** — clic sur une notification navigue avec `navigateByUrl` pour préserver les query params (`?photo=id`, `?reunion=id`). Le calendrier et le portfolio détectent ces paramètres au chargement et ouvrent automatiquement l'élément ciblé.
- **OneShot & Sorties photo — suppression des likes photos** — le bouton ♥ est retiré des cartes et de la lightbox dans ces deux sections pour éviter la confusion avec le système de vote. Nouveau input `hideLikes` sur `app-photo-lightbox` (distinct de `anonyme` qui masque aussi auteur et commentaires).
- **Documents — filtre "Mes documents"** — chip toggle pour n'afficher que les documents uploadés par le membre connecté, combinable avec le filtre dossier.
- **Documents — tri date** — bouton ↑/↓ pour basculer entre date croissante et décroissante (tri par date effective : date de mise à jour si elle existe, sinon date de création).
- **Documents — date effective** — la date affichée est celle du dernier upload du fichier (`dateMiseAJour` si présente, sinon `dateCreation`). Un ✎ orange indique les documents mis à jour.
- **Documents — ordre des actions** — réordonné : Modifier → Supprimer → Télécharger.
- **Documents — nom de fichier au téléchargement** — le fichier téléchargé porte maintenant le vrai nom (ex : `Statuts 2024.pdf`) grâce au header `Content-Disposition` injecté dans les métadonnées Firebase Storage à l'upload. Un renommage sans re-upload met aussi à jour les métadonnées.
- **EXIF — Définition** — ajout de la résolution originale de la photo (ex : `6 000 × 4 000 px · 24 Mpx`) dans les infos EXIF de la lightbox. La valeur est lue sur le fichier brut avant compression, ce qui reflète la définition exploitable pour l'impression ou le magazine.
- **Portfolio membre — "Thèmes de prédilection"** — renommage de "Styles photographiques" sur la page de profil et sur le portfolio public. Libellés explicites ajoutés dans la section méta (Matériel · … et Thèmes de prédilection).
- **Page d'accueil — refonte complète** — hero plein écran parallaxe (CSS `background-attachment: fixed`, image configurable dans admin/config), sections reveal au scroll (IntersectionObserver via directive `RevealDirective`), enchaînement : À la une (articles épinglés/récents) → Activités (dernière sortie + thème du mois en alternance gauche/droite) → Galerie récente (photos publiques) → Les photographes (cartes membres en slide alterné) → CTA "Rejoindre". Suppression des anciens boutons hero (Rejoindre, Voir galeries).
- **Admin / Config — image hero** — nouvelle section "Apparence" : upload/prévisualisation/suppression de l'image de fond de la page d'accueil. Stockée dans Firebase Storage `config/hero.jpg`, URL dans Firestore `config/siteConfig`.
- **Page d'accueil — scroll-snap & animations renforcées** — chaque section fait 100vh avec `scroll-snap-type: y proximity` (actif uniquement sur la home, retiré sur les autres pages via ngOnDestroy). Les éléments entrent en scène avec un éasing expo (`cubic-bezier(0.16, 1, 0.3, 1)`) et des amplitudes augmentées (±100px horizontal, 64px vertical) pour un effet "qui s'installe" plus marqué. Pattern 3 directions : 1er élément depuis la gauche, 2e depuis la droite, 3e par le bas — avec décalage 350 ms entre cartes.
- **Portfolio membre — filtres photos** — barre de filtres sur la page portfolio public : chips par catégorie, menus multi-sélection Appareil/Objectif (visibles uniquement si ≥ 2 valeurs distinctes), chips de filtres actifs avec suppression individuelle et bouton "Tout effacer". La lightbox reste synchronisée sur les photos filtrées.
- **PhotoService — `getRecentPublicPhotos`** — nouvelle méthode pour requêter les N dernières photos publiques toutes sections confondues (index Firestore `visibilite + dateUpload` ajouté dans `firestore.indexes.json`).
- **Portfolio membre — filtres photos** — barre de filtres conditionnelle (n'apparaît que si ≥ 2 valeurs distinctes pour une catégorie) : chips de catégorie, dropdowns multi-sélection avec chips pour Appareil et Objectif. La lightbox suit l'index des photos filtrées. Titre de section passé de "Photos publiques" à "Photos".

### Améliorations
- **Système de notifications** — infrastructure complète in-app (pas d'email pour l'instant) :
  - **Cloche 🔔** dans la barre de navigation (desktop) à gauche de "Mon espace", avec badge rouge pour les non-lus. Panel dropdown avec les 8 dernières notifications, bouton "Tout marquer lu", lien vers la page complète.
  - **`/membre/notifications`** — liste complète, tri par date, suppression unitaire ou globale, lien direct vers l'élément concerné, marquage lu au clic.
  - **`/membre/preferences`** — page de gestion des abonnements avec toggles individuels (oneshots, sorties, actualités, likes, commentaires). Sauvegarde immédiate sur le profil Firestore.
  - **Broadcasts** (un événement → tous les membres abonnés) :
    - OneShot : ouverture des inscriptions, passage au vote, publication des résultats
    - Nouvelle sortie photo créée
    - Nouvel article publié
  - **Notifications personnelles** :
    - Like sur une photo de portfolio
    - Commentaire sur une photo de portfolio
  - Firestore : collection `notifications/{uid}/items/{notifId}`. Règle : lecture/màj/suppression par le propriétaire, création par tout membre connecté (pour le broadcast client-side).
  - Les abonnements sont stockés sur le profil utilisateur (`subscriptions: { oneshots, sorties, articles, likes, comments }`). Tout activé par défaut.

### Corrections
- **OneShot — visibilité selon connexion** — mêmes règles que les Thèmes du mois appliquées aux pages OneShot :
  - `vote` : les visiteurs non connectés voient uniquement un message d'invitation à se connecter, sans accès aux photos. Les membres voient la grille de vote en mode anonyme.
  - `resultats` : les visiteurs voient uniquement le top 3 par thème (rang + photo + nom), sans décompte de votes ni likes, avec invitation à se connecter pour le classement complet. Les membres voient le classement intégral avec votes et likes.
  - `inscription` / `fermeture_inscriptions` : organisateur et participants masqués pour les visiteurs.
  - `oneshots-liste` : nom du créateur masqué pour les visiteurs.
  - La lightbox est restreinte selon le même principe que les thèmes du mois.
- **Thèmes du mois — visibilité selon connexion** — règles par phase :
  - `ouvert` / `vote` : les photos sont invisibles pour les visiteurs non connectés (uniquement les infos générales + invitation à se connecter). Les membres voient les photos en mode anonyme et peuvent soumettre / voter.
  - `resultats` : les visiteurs voient uniquement le podium (top 3, rang + photo + nom du photographe) avec invitation à se connecter pour le classement complet. Les membres voient le classement intégral avec le décompte des votes.
  - La lightbox est restreinte en conséquence (public : top 3 seulement en phase résultats, aucune photo en phases ouvert/vote).
- **Standard public/membre — convergence visibilité** — règle appliquée sur tout le site : les visiteurs non connectés ne voient pas les informations de lieu/localisation, ni l'organisateur des activités, ni les participants des sorties, ni les commentaires sur les photos. Détail des changements :
  - **Lieu** masqué pour public : sorties-liste, sortie-detail, calendrier (sorties + oneshots), article-lightbox
  - **Organisateur** masqué pour public : sorties-liste, sortie-detail, calendrier (sorties + oneshots)
  - **Participants** masqués pour public : sortie-detail (comptage + liste). Le chargement Firestore est aussi conditionnel (pas de requête si non connecté)
  - **Commentaires** masqués pour public : photo-lightbox — section commentaires conditionnée à `userUid()` au lieu de seulement `!anonyme()`
  - **Firestore rules** : `inscriptions` (sorties + oneshots) et tous les `commentaires` photo passés de `read: if true` à `read: if isLoggedIn()` ⚠️ Déployer : `firebase deploy --only firestore:rules`
- **Calendrier — réunions visibles membres seulement** — les réunions du club n'apparaissent dans le calendrier que pour les membres connectés. Pour les visiteurs : liste vide, filtre "Réunion" masqué, message "Connectez-vous pour voir les réunions". Règle Firestore `reunions` passée de `read: if true` à `read: if isLoggedIn()`. ⚠️ Déployer les règles : `firebase deploy --only firestore:rules`.
- **Suppression de couverture article — suppression différée** — cliquer sur la poubelle de la photo de couverture dans le formulaire d'édition ne supprimait immédiatement le fichier Storage et Firestore sans possibilité d'annulation. Désormais, le clic efface uniquement l'affichage local (soft-delete) ; la suppression réelle n'a lieu qu'à l'enregistrement. Si l'utilisateur annule ou navigue en arrière, la couverture est intacte. Si l'utilisateur avait juste sélectionné un nouveau fichier local (pas encore uploadé), cliquer retire la sélection locale et restaure l'image existante.
- **Suppression de photo OneShot — icône distincte** — le bouton de suppression utilisait `×`, identique au bouton d'annulation d'édition affiché au même endroit de la carte. Remplacé par 🗑 pour éviter toute confusion ; la confirmation `ConfirmService` est déjà en place pour toutes les suppressions de photos (OneShot et Sorties).
- **Menu desktop — refonte des dropdowns** — les menus déroulants utilisaient `MatMenu` (overlay CDK avec backdrop) qui bloquait toute interaction avec le reste de la nav tant qu'un menu était ouvert : impossible de naviguer vers un lien direct ou d'ouvrir un autre dropdown en un seul clic. Remplacement par des panels custom Angular (signal `openMenu` + `@HostListener('document:click')`), sans backdrop. Un clic sur n'importe quel élément de la nav ferme le menu ouvert et agit immédiatement. La nav mobile (accordion) est inchangée.
- **Carte Actualités — icône épinglé supprimée** — l'icône push_pin (en haut à droite) se superposait au bouton crayon d'édition. La fonctionnalité "épingler" étant encore en réflexion, l'icône est retirée provisoirement.
- **Documents — ordre du formulaire d'upload inversé** — la zone de dépôt est maintenant en premier. Déposer un fichier remplit automatiquement le nom (base sans extension) ; l'extension est extraite du fichier, affichée en suffixe verrouillé et non modifiable. Si le champ nom est déjà rempli, il n'est pas écrasé au drop.
- **Documents — changement de dossier sans re-upload** — le panneau "Modifier" permet maintenant de changer le nom et/ou le dossier d'un document sans avoir à re-déposer le fichier. Un nouveau fichier reste optionnel.
- **Calendrier déplacé dans "Activités"** — le lien Calendrier quitte le menu "Membres" (connectés uniquement) et rejoint le menu "Activités" (desktop + mobile). La route n'est plus protégée par `memberGuard` : tout visiteur peut consulter le calendrier. Les boutons d'inscription aux OneShots restent conditionnés à la connexion.
- **Actualités invisibles pour les membres** — la requête Firestore `/actualites` utilisait `getAllArticles()` sans filtre `where`, ce que les règles de sécurité Firestore rejettent pour les non-rédacteurs. Deux nouvelles méthodes (`getPublishedArticles` / `getPublicArticles`) avec les `where` appropriés, et deux index composites (`statut+dateCreation`, `statut+portee+dateCreation`) dans `firestore.indexes.json`. ⚠️ Déployer les index : `firebase deploy --only firestore:indexes`.
- **Boutons de cartes invisibles sur mobile** — les overlays et boutons d'action (crayon article, recalcul stockage, overlay photos portfolio/galerie/oneshot) étaient masqués par `opacity: 0` visible uniquement au survol. Ajout de `@media (hover: none)` sur les 5 fichiers concernés pour les afficher en permanence sur appareils tactiles.

### Améliorations
- **Guide du site mis à jour** — terminologie homogénéisée : "lightbox" remplacé par "fiche info" partout, références au "bouton ⓘ" supprimées, nouvelle carte "Vocabulaire du site" (Carte → Fiche info → Plein écran), note sur le crayon d'édition d'article mise à jour.
- **Guide du site mis à jour** — 3 nouvelles sections (Actualités, Calendrier, Documents) ; navigation rapide enrichie ; références au bouton ⓘ corrigées (clic sur la carte) ; "Galeries →" remplacé par "Activités →" dans tous les liens.
- **Refonte navigation** — "Galeries" renommé "Activités". "Portfolios des membres" déplacé en tête du menu "Le Club". "Config site" renommé "Catégories photos" dans le menu admin. Modifications appliquées desktop et mobile.
- **Partage de documents** — espace `/membre/documents` accessible à tous les membres connectés. Les dossiers sont définis par l'admin depuis `/admin/dossiers` (ordonnés, renommables, déplaçables). Les membres uploadent n'importe quel type de fichier (PDF, Word, Excel, images, archives…) avec glisser-déposer ; le fichier va directement en Firebase Storage. L'uploader peut remplacer son document (re-upload inline avec mise à jour du nom et du stockage) ; admin et uploader peuvent supprimer. Icônes et badges colorés par type d'extension. Filtre par dossier (chips). `storageUsed.documents` tracké sur le profil et visible dans le tooltip admin/membres. La suppression d'un membre efface aussi ses documents. Le bouton "Recalculer" en admin intègre les documents dans le total.

- **Système d'actualités complet** — nouveau modèle `Article` enrichi (type, couverture Storage, description, lien externe, date, lieu, portée public/membre, statut brouillon/publié/expiré, date d'expiration, épinglé, auteur). Page `/actualites` redessinée en grille responsive avec filtres par type (chips colorées), articles épinglés remontés en tête, ouverture au clic dans une lightbox. Rôle **rédacteur** ajouté : crée, modifie et supprime des articles. L'admin hérite des droits rédacteur. Règles Firestore et Storage mises à jour.
- **UX articles** — bouton "+ Nouvel article" visible uniquement pour admin/rédacteur sur la page `/actualites`. Icône crayon (survol de la carte) pour accès direct à l'édition. Retour intelligent après édition/suppression (`Location.back()`). Lieu cliquable → Google Maps (carte et lightbox). Datepicker Material pour les champs date. Zone couverture avec glisser-déposer. Cartes sans image affichent le badge type sans zone image cassée. `undefined` → `deleteField()` dans Firestore pour supprimer proprement les champs. Locale française (`registerLocaleData`) enregistrée globalement dans `app.config.ts`.
- **Suivi du stockage par membre** — à chaque upload (portfolio, thème du mois, OneShot), la taille du fichier compressé est enregistrée sur le doc photo (`fileSize`) et accumulée sur le profil Firestore (`storageUsed.portfolio / .themes / .oneshots`). Les suppressions décrément atomiquement ces compteurs. La colonne "Stockage" de la page admin/membres affiche le total avec un tooltip détaillant la répartition par catégorie au survol.
- **Dernière connexion** — la date de connexion est écrite dans Firestore à chaque login via le modal. Visible dans la colonne "Dernière co." de la page admin/membres.
- **Tableau membres triable** — toutes les colonnes sont triables (clic sur l'en-tête, bascule asc/desc) via MatSort. Table resserrée (police 12px, padding réduit, email tronqué).
- **Mot de passe oublié** — lien "Mot de passe oublié ?" sur la page de connexion `/login` et dans le modal de connexion. Déclenche l'email de réinitialisation Firebase. Si l'email n'est pas renseigné, un message guide l'utilisateur. Fonctionne dans les deux contextes (page et modal thème sombre).
- **Compte suspendu — modal** — la vérification de suspension était absente du modal de connexion. Désormais, si un membre suspendu se connecte via le modal, il est immédiatement déconnecté et voit le dialogue "Votre compte a été suspendu" (identique à la page `/login`).
- **Gestion des membres (admin)** — page refaite : liste avec rôle et statut, filtre texte en temps réel (nom ou email), invitation par email (lien magique Firebase), suspension de compte (accès bloqué au login avec message), suppression complète d'un membre (photos portfolio, soumissions thèmes, photos et inscriptions OneShots/Sorties, profil). Le compte Firebase Auth est conservé.
- **Invitation membre** — un admin peut inviter un nouvel utilisateur par email. L'invité reçoit un lien pour compléter son profil (nom, prénom, mot de passe) sans passer par la page d'inscription publique.
- **Consentement GPS à l'upload** — si une photo contient des coordonnées GPS dans ses EXIF, une fenêtre demande "Garder l'info GPS ?" (défaut : Oui). En cas de refus, les coordonnées ne sont pas enregistrées. Fonctionne dans tous les contextes : portfolio, sortie photo, thème du mois, OneShot.
- **Liste des sorties compacte** — les cartes sans photo de couverture n'affichent plus le placeholder 📷 (zone 16:9 vide). Le badge "À venir" / "Terminée" se place directement à côté du titre. Les cartes avec photo conservent leur mise en page actuelle.
- **Page "Gérer une sortie" lisible** — le formulaire de modification utilisait des couleurs sombres (`#1a1a2e`) incompatibles avec le fond blanc du layout membre. Refonte en thème clair cohérent avec les autres pages de l'espace membre.
- **Affichage participants unifié** — les sections inscription/participants de OneShot et Sortie photo utilisent maintenant le même layout et le même visuel : boîte sombre `#1a1a2e`, header "Participants N" + bouton sur la même ligne, chips noms complets, couleurs et boutons identiques entre les deux pages.
- **Auto-inscription à la création** — l'organisateur d'une sortie photo (si inscription obligatoire) et le créateur d'un OneShot sont automatiquement inscrits lors de la création. Ils peuvent se désinscrire depuis la page de l'événement comme n'importe quel participant.
- **Section "Réunions" (ex-Événements)** — modèle, service, page admin, route et collection Firestore tous renommés de `evenements` → `reunions`. Formulaire simplifié (sélecteur de type supprimé). Nav admin et header mis à jour.
- **Calendrier accordéon** — les événements s'affichent en vue compacte (chiffre du jour + badge type + titre). Un clic ouvre les détails (lieu, description, date complète, actions). Un seul item ouvert à la fois.

### Corrections
- **Stockage négatif dans admin/membres** — le compteur `storageUsed` pouvait devenir négatif si l'incrémentation échouait silencieusement à l'upload (réseau, permissions) mais que la décrémentation à la suppression réussissait. Le total est maintenant clampé à 0 dans l'affichage, et `formatStorage` traite les valeurs négatives comme zéro.
- **Crash suppression photo OneShot sans membre assigné** — `deletePhoto` tentait un `updateDoc(users/'')` avec un chemin vide quand `membreUid` était absent, provoquant une erreur Firestore. La mise à jour du stockage est maintenant conditionnée à `photo.membreUid` non vide.
- **Votes OneShot limités aux inscrits** — le vote était réservé aux membres ayant cliqué "Je participe". Tous les membres connectés peuvent maintenant voter. Un membre ayant une photo assignée à son nom reste bloqué sur cette photo (ne peut pas voter pour soi-même).
- **Création de sortie** — le champ Lieu est maintenant obligatoire (formulaire bloquant + indicateur `*`). Le champ "Nombre max de participants" n'apparaît que lorsque l'inscription est obligatoire. Correction d'une erreur Firebase qui rejetait les valeurs `undefined` pour les champs optionnels.

### Ajouts
- **Recalcul du stockage par membre (admin)** — un bouton ⟳ apparaît au survol de la colonne "Stockage" dans admin/membres. Il recalcule le stockage réel en parcourant toutes les photos portfolio, soumissions thèmes et photos OneShot assignées au membre, puis écrase le compteur Firestore. Utile pour corriger des données décalées (photos uploadées avant l'ajout du suivi, ou reassignations dans les OneShots).
- **Assignation photos OneShot et suivi stockage** — quand le créateur assigne une photo à un membre dans la page de gestion, la photo est liée au membre dans Firestore (`membreUid`). Le stockage du membre se met à jour via le bouton Recalculer en admin (les règles Firestore bloquent les mises à jour cross-user directes depuis le client).
- **Bordure rouge sur photos non assignées (OneShot)** — dans la page de gestion des photos d'un OneShot, les photos sans membre assigné affichent un contour rouge pour alerter le créateur.
- **Coordonnées GPS dans les EXIF** — si la photo contient des données GPS, un lien "Voir sur la carte" apparaît dans la fiche info (ouvre Google Maps au lieu de la prise de vue).
- **Description des photos** — les membres peuvent ajouter une description libre lors de l'upload ou de la modification d'une photo du portfolio. Elle s'affiche dans la fiche info.
- **Vue plein écran native** — dans la fiche info, cliquer sur la photo active le plein écran natif du navigateur (Fullscreen API : barre d'adresse et onglets disparaissent). Navigation entre photos avec ←→, clic pour revenir à la fiche info. Un message guide s'affiche brièvement à l'ouverture.
- **Clic sur carte = ouverture fiche info** — le bouton ⓘ est supprimé des cartes. Un simple clic sur n'importe quelle carte photo ouvre directement la fiche info. Dans les phases de vote (Thème du mois, OneShot), le vote se fait maintenant via un bouton explicite dans le bas de la carte.

### Améliorations
- **Expérience mobile** — le menu de navigation est maintenant toujours visible en haut de l'écran (fixe) et peut défiler verticalement si les entrées dépassent la hauteur de l'écran. Le bandeau des portfolios membres conserve son ratio 4:1 sur toutes les tailles d'écran.
- **Fiche info : scroll intelligent** — le titre reste fixe en haut, tout le reste (auteur, EXIF, commentaires) défile dans la colonne. Le champ de saisie reste ancré en bas pour rester accessible. Cliquer "Répondre" fait défiler automatiquement jusqu'au champ de réponse.
- **Navigation par swipe** — dans la fiche info et en plein écran, glisser horizontalement sur la photo passe à la photo suivante ou précédente (pratique sur mobile).
- **Anonymat des concours** — les boutons ♥ sont masqués sur les cartes photo pendant les phases *Ouvert* et *Vote* des Thèmes du mois et des OneShots, en plus des infos auteur déjà masquées.
- **Refonte de la fiche info (lightbox)** — nouvelle mise en page en deux colonnes : photo à gauche, informations à droite (titre centré, auteur, description, likes, EXIF, commentaires). Les actions de suppression (admin) sont intégrées à la colonne infos.
- **Icône ⓘ** — l'ancien bouton ⤢ devient ⓘ sur toutes les pages ; terminologie "infobox" adoptée dans le guide des membres.
- **Boutons de suppression dans les grilles** — les admins peuvent supprimer une photo directement depuis la grille sans ouvrir la fiche info (Thèmes du mois toutes phases, Sorties Photo). Guide des membres mis à jour.
- **Mode anonyme dans les phases de vote** — en phases *Ouvert* et *Vote* des Thèmes du mois, la fiche info masque l'auteur, les likes et les commentaires pour préserver l'anonymat du concours.


- **Système de cartes universel** — toutes les pages de photos (portfolios membres, sorties, thèmes du mois, OneShots) utilisent désormais un système unifié : bouton cœur ♥ toujours visible sur la carte pour liker directement, bouton ⤢ pour ouvrir en plein écran, lightbox complète avec likes, commentaires et réponses. Le mode édition du portfolio garde son interface originale.
- **EXIF dans la lightbox** — la lightbox affiche les infos EXIF de la photo (appareil, objectif, focale, ouverture, vitesse, ISO, date de prise de vue) au-dessus des commentaires, quand ces données sont disponibles.
- **Photo de couverture des sorties** — la couverture affichée sur la carte d'une sortie est désormais la photo qui a reçu le plus de ♥ (ex-æquo : la plus ancienne). Elle se met à jour automatiquement à chaque like.
- **Réunions (admin)** — la section admin « Événements » est renommée en « Réunions ». Le sélecteur de type est retiré des formulaires de création/modification (type unique : réunion).
- **Sorties photo dans le calendrier** — les sorties photo apparaissent maintenant dans le calendrier aux côtés des réunions et des OneShots. Un filtre « Sortie photo » permet de les afficher seules.
- **Informations EXIF** — les photos uploadées conservent automatiquement les métadonnées de la prise de vue (appareil, objectif, focale, ouverture, vitesse, ISO, date). Ces infos sont affichées dans la lightbox au-dessus des commentaires.
- **Sorties Photo** — nouvelle section communautaire pour organiser des sorties avec les membres. Les organisateurs créent une sortie (date, lieu, description, options d'inscription), les membres peuvent s'inscrire et uploader leurs photos. Chaque photo peut recevoir des likes et des commentaires avec réponses. Lightbox dédiée avec navigation clavier.
- **Modal de confirmation** — tous les boutons "Supprimer" du site affichent désormais une fenêtre de confirmation avant d'effacer définitivement un élément.
- **Visibilité des photos en 2 niveaux** — chaque photo du portfolio peut être réglée sur *Public* (visible par tout le monde) ou *Membres* (visible uniquement par les membres connectés). Réglable photo par photo depuis le portfolio.
- **Connexion via modal** — le bouton "Connexion" ouvre une fenêtre modale sur toutes les pages, sans quitter la page en cours.

### Améliorations
- **EXIF préservé à l'upload** — les métadonnées EXIF sont maintenant correctement lues avant la compression JPEG (qui les supprime via canvas). Corrige les uploads dans Thème du mois, Sortie photo et OneShot où les EXIF n'étaient pas enregistrés.
- **Bouton ⓘ supprimé des cartes photo** — les infos EXIF étant désormais visibles directement dans la lightbox, le bouton ⓘ sur les cartes photo est retiré.
- **Règles Firestore** — correction des permissions : le propriétaire peut toujours lire ses propres photos (fix du portfolio sans filtre de visibilité) ; règles manquantes ajoutées pour les sous-collections de commentaires (photos, soumissions de thème, photos OneShot).
- Menu mobile : bouton de connexion repositionné et stylisé de façon cohérente avec le menu desktop.
- Portfolio : suppression du bouton étoile (photo de couverture de carte) — simplification de l'interface.

---
claudes
## Précédent

- **Photo de profil et bandeau** — les membres peuvent uploader une photo de profil et une photo de bandeau visible sur leur page publique.
- **Portfolios publics** — galerie publique listant tous les membres avec accès à leurs photos publiques.
- **Section Membre** — espace personnel accessible après connexion (portfolio, gestion des OneShots, sorties).
- **OneShot** — événements photo communautaires avec inscriptions, thèmes, upload de photos, système de votes et publication des résultats.
- **Thèmes du mois** — soumission de photos sur un thème mensuel, votes entre membres, publication du palmarès.
- **Calendrier** — vue calendrier des événements du club (réunions, etc.).
- **Catégories de photos** — l'admin peut gérer les catégories disponibles à l'upload.
- **Compression automatique** — les photos sont compressées côté client avant upload.
- **Déploiement Firebase** — hébergement, Firestore, Storage et règles de sécurité configurés.
