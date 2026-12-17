---
lang: fr
title: Politique de confidentialité d’Insusty Privacy Coach
---
# Politique de confidentialité d’Insusty Privacy Coach

**Date d’entrée en vigueur :** 14 décembre 2026. Cette politique s’applique à la version 0.2.0 de l’extension Chrome Insusty Privacy Coach (« Privacy Coach », « l’extension »). [English version](../).

Coucou, moi c’est Poka ! Mon travail, c’est d’attraper les secrets et les données personnelles avant qu’ils n’arrivent dans un chat d’IA. Je fais ce travail dans votre navigateur : Insusty n’a aucun serveur où j’enverrais vos prompts, et nous n’en voulons pas. Cette page dit ce que je lis, ce que je garde sur votre appareil, et les rares cas où quelque chose en sort.

## En bref

- Privacy Coach vérifie ce que vous envoyez, collez ou joignez sur ChatGPT, Claude et Gemini, dans votre navigateur.
- Ce qu’elle garde (une archive de vos prompts, caviardés par défaut, et vos paramètres) reste sur votre appareil, et vous pouvez l’effacer à tout moment.
- Insusty ne reçoit aucune de vos données : pas de serveur Insusty, pas de compte, pas de mesure d’audience, pas de publicité, et rien n’est vendu.
- Des données ne quittent votre appareil que vers le site de chat que vous utilisez, vers un modèle d’IA que vous connectez vous-même, et sous forme de simples demandes de téléchargement pour le modèle d’IA facultatif et les données de langue du lecteur de texte des images.

## Ce que l’extension lit

- **Sur chatgpt.com, claude.ai et gemini.google.com uniquement :** le prompt que vous envoyez, le texte que vous collez dans la zone de message et les fichiers que vous joignez (les 2 premiers Mo de chacun au plus ; les images seulement si **Lire le texte des images (OCR)** est activé). Elle y cherche des secrets et des données personnelles avec des règles intégrées et, si vous activez le Caviardage IA, avec un modèle d’IA. Elle ne recueille ni les réponses du chat ni l’historique de vos conversations, et elle ne fonctionne sur aucun autre site.
- **Sur n’importe quelle page, seulement à votre demande :** si vous sélectionnez du texte, faites un clic droit et choisissez « Ajouter comme exemple pour » l’une de vos étiquettes personnalisées, le texte sélectionné (200 caractères au plus) est enregistré comme exemple de cette étiquette.

## Ce qui est gardé sur votre appareil

| Quoi | Détails | Comment l’effacer |
| --- | --- | --- |
| Archive | Chaque prompt que vous envoyez, sous sa forme caviardée, avec le site, l’heure et le nombre d’éléments masqués de chaque type. Le prompt d’origine n’est gardé que si vous activez **Conserver les prompts d’origine** (désactivé par défaut). Pour les fichiers et collages vérifiés, elle garde le type, le format et le résultat, jamais le nom ni le contenu du fichier. 50 Mo au plus. | Supprimez une entrée, ou **Tout effacer**, dans la fenêtre de l’extension. Mettre l’enregistrement en pause arrête les nouvelles entrées. |
| Paramètres | Vos choix, et vos étiquettes personnalisées : leurs noms, descriptions et exemples, et les courts passages (200 caractères au plus chacun) qu’elles ont appris des vérifications que vous avez envoyées ou du menu du clic droit. Si vous connectez un modèle, son adresse et le nom du modèle. | Modifiez-les ou supprimez-les dans les Paramètres ; les exemples appris d’une étiquette s’effacent depuis sa carte. |
| Clé d’API du modèle connecté | Gardée à part de vos paramètres et jamais mise dans un fichier de paramètres exporté. | **Déconnecter** dans les Paramètres la supprime. |
| Modèle d’IA et données de langue | Le modèle d’IA local (quelques centaines de Mo) et les données de langue du lecteur de texte des images, gardés dans le cache du navigateur de l’extension. | Désactiver **Lire le texte des images (OCR)** supprime ses données de langue. Désinstaller l’extension supprime le modèle. |
| Rappel de notation | La date d’installation de l’extension, le nombre de prompts protégés (un simple nombre) et votre réponse à la demande de note, faite une seule fois. | Supprimé quand vous désinstallez l’extension. |
| Mémoire de courte durée | Le nom et le badge d’état d’un fichier joint (jusqu’à la fermeture du navigateur, un jour au plus), le prompt derrière « Vérifier ce qui a été caviardé » (dans la mémoire de la page, deux minutes au plus) et les brouillons de formulaires non enregistrés. | Effacés automatiquement. |
| Numéros mémorisés (désactivés par défaut) | Seulement quand **Espaces réservés numérotés** est activé : la valeur que représente chaque espace réservé numéroté (`[EMAIL_1]`, …) dans une conversation, pour qu’un rechargement de la page garde les numéros. Une page de chat ouverte garde ses numéros en mémoire jusqu’à sa fermeture, son rechargement ou leur effacement. La copie conservée d’un rechargement à l’autre est chiffrée, gardée avec sa clé dans la mémoire du navigateur et jamais sur le disque, et oubliée après 30 minutes sans utilisation et à la fermeture du navigateur. Seul un compteur par conversation et par type d’espace réservé (par exemple, que trois numéros `EMAIL` ont été attribués, jamais ce qu’ils représentaient) reste dans la mémoire du navigateur jusqu’à sa fermeture, même après cela ou après l’effacement, pour qu’un numéro ne soit jamais donné à une autre valeur. Ces compteurs et les noms de type sous lesquels ils sont classés ne sont pas chiffrés. Les valeurs ne sont jamais synchronisées ni envoyées, ni écrites dans la page du site de chat : survoler un espace réservé n’affiche sa valeur que dans une bulle de l’extension que le site ne peut pas lire, et **Copier la version restaurée** sous une réponse place la réponse avec ses valeurs dans votre presse-papiers, depuis un cadre de l’extension, seulement quand vous cliquez (votre presse-papiers vous appartient alors, comme pour tout texte copié). | **Effacer les numéros mémorisés** dans les Paramètres. |

Ces données sont stockées dans le stockage des extensions de Chrome, sur votre ordinateur. Les numéros mémorisés sont gardés uniquement en mémoire, leurs valeurs chiffrées et leurs compteurs non. Privacy Coach ne chiffre pas les autres données : toute personne ayant accès à votre profil Chrome peut les lire, comme les autres données du navigateur. Désinstaller l’extension efface tout ce qu’elle a stocké.

**Exporter les paramètres** enregistre un fichier de paramètres à l’endroit que vous choisissez. Il contient vos paramètres et vos étiquettes personnalisées avec leurs exemples appris, jamais l’archive ni une clé d’API. Traitez-le comme tout fichier qui contient vos étiquettes.

## Ce qui quitte votre appareil

1. **Le site de chat.** Le prompt, le collage ou le fichier que vous décidez d’envoyer va à ChatGPT, Claude ou Gemini, caviardé ou tel que vous l’avez choisi. Leurs propres politiques de confidentialité s’y appliquent. Privacy Coach n’envoie jamais rien à un site de chat de sa propre initiative.
2. **Un modèle d’IA que vous connectez vous-même (facultatif, désactivé par défaut).** Vous pouvez faire tourner le Caviardage IA sur un service compatible OpenAI ou sur Amazon Bedrock plutôt que sur votre appareil. Rien n’est envoyé tant que vous n’avez pas coché le consentement « Les prompts quitteront ce navigateur ». Ensuite, pour chaque étiquette personnalisée, l’extension envoie à ce service le texte vérifié (un prompt sans ses blocs de code délimités, un collage ou le texte d’un fichier joint) avec le nom, la description et les exemples de l’étiquette, y compris ceux appris. Votre clé d’API n’est envoyée qu’à l’adresse de ce service, et Chrome vous demande d’autoriser cette seule adresse. La politique de ce fournisseur s’applique. Revenir à **Sur cet appareil** arrête ces envois, et **Déconnecter** supprime aussi la clé et l’autorisation.
3. **Les téléchargements.** Si vous activez le Caviardage IA, son modèle est téléchargé une fois, dès qu’il a une étiquette personnalisée à rechercher (une nouvelle installation a l’étiquette Nom) : les modèles GLiNER2 depuis les fichiers de modèle publiés par Insusty sur Hugging Face (huggingface.co/Insusty), le modèle Petit (360M) depuis Hugging Face (huggingface.co). Si vous activez Lire le texte des images (OCR), ses données de langue sont téléchargées une fois par langue depuis jsDelivr (cdn.jsdelivr.net). Ce sont des téléchargements de fichiers ordinaires : comme toute requête web, ils montrent à ces services votre adresse IP et la version de votre navigateur, mais ils ne contiennent aucun de vos prompts, fichiers ou paramètres, ni aucun identifiant d’Insusty. Chaque fichier provient d’une version fixe, et les modèles GLiNER2 et les données de langue ne sont gardés que si leurs empreintes correspondent.

## Ce qui n’arrive jamais

- Vos prompts, fichiers, archive et paramètres ne sont jamais envoyés à Insusty. Cette version n’a ni serveur Insusty, ni compte, ni connexion, ni synchronisation dans le cloud.
- Pas de mesure d’audience, de télémétrie, de rapports de plantage ni de pistage.
- Pas de vente ni de location de données, pas de publicité, et aucune utilisation de vos données pour évaluer une solvabilité ou accorder un crédit.
- Personne chez Insusty ne lit vos données : nous ne les recevons jamais.
- Aucun code n’est téléchargé depuis internet pour être exécuté : tout le code de l’extension est livré dans son paquet.

## Utilisation limitée du Chrome Web Store

L’utilisation des informations reçues par Insusty Privacy Coach respecte le [règlement du Chrome Web Store sur les données des utilisateurs](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), y compris les exigences d’utilisation limitée (Limited Use) :

- l’extension n’utilise les données qu’elle lit que pour vérifier et caviarder ce que vous envoyez aux chats d’IA, son objectif unique ;
- les données ne sont transférées que comme décrit ci-dessus (au site de chat, à un modèle que vous connectez, et sous forme de demandes de téléchargement), pour servir cet objectif ;
- les données ne sont jamais utilisées ni transférées à des fins publicitaires, jamais vendues, et jamais utilisées pour évaluer une solvabilité ou accorder un crédit ;
- personne ne lit vos données.

## Modifications

Quand la façon dont l’extension traite les données change, cette politique est mise à jour et sa date d’entrée en vigueur change.

## Contact

Pour toute question sur cette politique ou sur vos données : contact@insusty.com.
