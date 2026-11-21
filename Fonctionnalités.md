# Fonctionnalités

## Coffre chiffré

- Chiffrement **AES-256-GCM**. La clé maître est aléatoire.
- Déverrouillage par mot de passe (PBKDF2-SHA256, 210 000 itérations), par biométrie forte (Android Keystore), ou les deux.

## Ajouter un compte

- QR code avec la caméra
- image ou capture d'écran
- saisie manuelle
- liens `otpauth://`
- import des exports Google Authenticator

Une bibliothèque d'environ 3 500 icônes (Simple Icons, CC0) choisit automatiquement l'icône de l'émetteur.

## Import

Aegis, 2FAS, andOTP, Bitwarden / Bitwarden Authenticator, FreeOTP+, Raivo, Ente Auth / Proton (liens `otpauth://`) et sauvegardes Kerbos. Les formats chiffrés et non chiffrés sont détectés automatiquement. Les doublons sont ignorés.

## Export

- sauvegarde Kerbos chiffrée
- Aegis chiffré ou non, réimportable dans Aegis
- liste `otpauth://`
- QR codes Google Authenticator

## Personnalisation

Thème clair, sombre ou AMOLED, couleurs Material You, taille des codes, liste compacte, tri, code suivant, codes masqués, effacement du presse-papier après copie, vibrations, verrouillage automatique, blocage des captures d'écran.

## Synchronisation Nextcloud

Un seul fichier, `kerbos-vault.json`, est stocké dans un dossier de votre Nextcloud. Il est **chiffré de bout en bout** avec une phrase de synchronisation commune à vos appareils. Nextcloud ne voit jamais vos secrets.

La fusion ne perd rien :
- chaque compte a un identifiant unique et un horodatage ; la modification la plus récente l'emporte ;
- les suppressions se propagent, et les pierres tombales sont conservées 180 jours ;
- l'envoi est conditionné à l'ETag : si un autre appareil a écrit entre-temps, le cycle recommence et rien n'est écrasé.

La synchronisation se déclenche au déverrouillage, après chaque modification, périodiquement (de 30 s à 15 min) et au retour dans l'application. L'option « Wi-Fi uniquement » est disponible.
