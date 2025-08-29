# ARCHIFACTEUR

Interface locale ou en ligne pour publier simultanément sur Mastodon, LinkedIn, Bluesky et X.

![](capture-01.png)

## ⚙️ Installation

### En local

Placer le [contenu du dépôt](https://forge.apps.education.fr/laurentabbal/archifacteur/-/archive/main/archifacteur-main.zip) dans un dossier.
* Windows : double-cliquer sur `win-serveur`
* Linux : utiliser un environnement PHP local
* Mac : utiliser un environnement PHP local

### En ligne

Télécharger le [dépôt](https://forge.apps.education.fr/laurentabbal/archifacteur/-/archive/main/archifacteur-main.zip) et placer le contenu du dossier `archifacteur` sur un serveur PHP.

## 🛠️ Paramètres

Éditer le fichier `parametres.ini` et compléter les informations.

### Mastodon
* Sur la page du compte Mastodon, cliquer sur "Preferences" puis sur "Development".
* Cliquer sur le bouton "New application".
* Compléter les informations demandées et valider.
  * "Application name": le nom de votre application ("Archifacteur" par exemple).
  * "Redirect URI"<br />Laisser la valeur par défaut ou indiquer l'adresse d'un site personnel. Si la valeur par défaut n'est pas modifiée, seul le nom de l'application apparaîtra en bas de l'article publié. Si une adresse est fournie, le nom de l'application sera un lien qui pointera vers cette adresse. 
  * "Scopes": cocher "write:media" et "write:statuses".
* Cliquer sur l'application créée et copier la valeur de "Your access token".
* Dans `parametres.ini`, indiquer le nom de l'instance (par exemple "mastodon.social") dans `MASTODON_INSTANCE` puis coller la valeur de "Your access token" dans `MASTODON_TOKEN`.

### LinkedIn
* Ouvrir [LinkedIn Developer Dashboard](https://www.linkedin.com/developers/)
* Cliquer sur le bouton "Create app".
* Compléter les informations demandées et valider.
  * "App Name": le nom de votre application ("Archifacteur" par exemple).
  * "LinkedIn Page"<br />Pour publier sur le profil personnel il est nécessaire de rattacher l'application à une "Page". C’est une exigence de LinkedIn. Une app ne peut pas être rattachée à un profil individuel; elle doit être rattachée à une "Page". Il faut donc choisir une Page existante ou créer une Page factice pour l'occasion.
  * "App Logo": un logo de votre choix (le [logo d'Archifacteur](https://forge.apps.education.fr/laurentabbal/archifacteur/-/raw/main/archifacteur/assets/favicon.png) par exemple).
* Dans l'onglet "Settings" de l'application, cliquer sur le bouton "Verify". Générer le lien et l’ouvrir dans le navigateur.
* Dans l'onglet "Products" de l'application, cliquer sur le bouton "Request access" des sections "Share on LinkedIn" et "Sign In with LinkedIn using OpenID Connect".
* Dans l'onglet "Auth" de l'application, à droite de la page, cliquer sur le lien "OAuth 2.0 tools". Cliquer sur le bouton "Create token". Sélectionner "openid", "profile" et "w_member_social" puis valider. Attention : "Access token" n'est valide que deux mois, penser à le recréer régulièrement.
* Copier la valeur de "Access token".
* Dans `parametres.ini`, coller la valeur de "Access token" dans `ACCESS_TOKEN`.

### Bluesky
* Sur la page du compte Bluesky, cliquer sur "Settings", puis sur "Privacy and security" et enfin sur "App passwords".
* Cliquer sur le bouton "+ Add App Password".
* Choisir un nom ("Archifacteur" par exemple).
* Copier la valeur du mot de passe généré.
* Dans `parametres.ini`, indiquer le nom du compte (de la forme "identifiant.bsky.social") dans `BLUESKY_HANDLE` puis coller la valeur du mot de passe dans `BLUESKY_APP_PASSWORD`.

### X/Twitter
* Ouvrir [Developer Portal](https://developer.x.com/portal/dashboard).
* Choisir "Sign up for Free Account" s'il n'existe pas de compte et compléter les informations demandées.
* Dans "Projects & Apps", cliquer sur le projet par défaut (qui peut être renommé) ou en créer un.
* Cliquer sur l'application par défaut du projet (qui peut être renommée) ou en créer une.
* Dans l'onglet "Settings", cliquer sur le bouton "Set up", compléter les informations demandées et valider (remarque: les valeurs de "Client ID" et "Client Secret" présentées après avoir cliqué sur "Save" ne sont pas utiles pour Archifacteur).
  * "App permissions": sélectionner "Read and write".
  * "Type of App": sélectionner "Web App, Automated App or Bot".
  * "App info"<br />Indiquer une adresse pour "Callback URI / Redirect URL" et "Website URL". Ces adresses ne sont pas utilisées par Archifacteur mais elles sont obligatoires. N'importe quelle adresse fera donc l'affaire. L'adresse d'un site personnel peut être utilisée. Par exemple: "https://www.monsite.net/callback" et "https://www.monsite.net".  
* Dans l'onglet "Keys and tokens".
  * Cliquer sur le bouton "Regenerate" de "API Key and Secret" et copier les valeurs de "Api Key" et "API Key Secret". Dans `parametres.ini`, coller la valeur de "Api Key" dans `X_CONSUMER_KEY` et la valeur de "API Key Secret" dans `X_CONSUMER_SECRET`.
  * Cliquer sur le bouton "Regenerate" de "Access Token and Secret" et copier les valeurs de "Access Token" et "Access Token Secret". Dans `parametres.ini`, coller la valeur de "Access Token" dans `X_ACCESS_TOKEN_OAUTH1` et la valeur de "Access Token Secret" dans `X_ACCESS_SECRET_OAUTH1`. 

## 📜 Auteur et licence

* Auteur du code source : copyright (c) 2025 [Laurent Abbal](https://laurentabbal.forge.apps.education.fr/)
* Licence du code source : **[AGPL 3.0](https://fr.wikipedia.org/wiki/GNU_Affero_General_Public_License)**


## ✒️ Modifications et contributeurs
Voir CHANGELOG.md

## 🖼️ Captures d'écran

**Étape 1: texte + image (optionnelle) + choix des comptes sur lesquels publier**<br />
![](capture-01.png)

**Étape 2: visualisation avant publication**<br />
![](capture-02.png)

**Étape 3: publication**<br />
![](capture-03.png)

**Résultat avec Mastodon**<br />
![](capture-04.png)

**Résultat avec LinkeIn**<br />
![](capture-05.png)

**Résultat avec Bluesky**<br />
![](capture-06.png)

**Résultat avec X/Twitter**<br />
![](capture-07.png)

