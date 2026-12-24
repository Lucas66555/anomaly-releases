# anomaly-releases

Installateurs Windows publiés du navigateur **Anomaly** — site officiel : https://navigateuranomaly.netlify.app. Ce dépôt ne contient pas de code : les fichiers sont attachés aux [releases](https://github.com/Lucas66555/anomaly-releases/releases).

## Télécharger

Dernière version : **1.3.1** — [notes de version](notes/v1.3.1.md)

- Fichier : [`Anomaly-Setup-1.3.1.exe`](https://github.com/Lucas66555/anomaly-releases/releases/download/v1.3.1/Anomaly-Setup-1.3.1.exe) — 117 Mo, Windows 10 / 11
- SHA-256 : `275808a9ec7c69096f6ecd27d5f581012970d2478230e28d4e3ed048f65830a5`

Vérification sous Windows, dans le dossier du fichier :

```
certutil -hashfile Anomaly-Setup-1.3.1.exe SHA256
```

L'installateur n'est pas signé numériquement. Windows peut donc réagir de deux façons :

- **« Windows a protégé votre ordinateur » :** clique sur *Informations complémentaires*, puis *Exécuter quand même*.
- **« Le Contrôle intelligent des applications a bloqué… » (Windows 11) :** il n'y a pas de bouton pour continuer, l'installation est impossible. Ne désactive pas cette protection pour Anomaly : une version Microsoft Store, sans avertissement, est en préparation.

La version 1.3.1 s'installe par-dessus les précédentes : onglets, favoris, historique et réglages sont conservés. À partir de la 1.3, Anomaly se met à jour tout seul depuis ce dépôt.

### Versions précédentes

| Version | Date | Fichier | SHA-256 |
|---|---|---|---|
| 1.2.0 | 18 décembre 2026 | [`Anomaly-Setup-1.2.0.exe`](https://github.com/Lucas66555/anomaly-releases/releases/download/v1.2.0/Anomaly-Setup-1.2.0.exe) (115 Mo) | `b14db13b7fcd863be48c1f9de9c0afe1db42a1f0407561c5671b949b3214b911` |
| 1.1.1 | 18 décembre 2026 | [`Anomaly-Setup-1.1.1.exe`](https://github.com/Lucas66555/anomaly-releases/releases/download/v1.1.1/Anomaly-Setup-1.1.1.exe) (114 Mo) | `654e1657307e4fcb15f0ced414d17da8044c83eb44e4e87814bca0a55be769d8` |
| 1.0.0 | 17 novembre 2026 | [`Anomaly-Setup-1.0.0.exe`](https://github.com/Lucas66555/anomaly-releases/releases/download/v1.0.0/Anomaly-Setup-1.0.0.exe) (115 Mo) | `592ef8b89e01ce9d0c48ec77ae268dfea2c4b6691dddceac90bcbbc0fdeba610` |

## Publier une nouvelle version

1. Dans le dépôt du navigateur, augmente `version` dans `package.json`, puis lance **Actions › Installateur Windows › Run workflow**. Le workflow teste l'application sous Windows, construit l'installateur, l'installe et vérifie qu'il démarre. Il le dépose ensuite dans un **brouillon de version** du dépôt du navigateur (onglet *Releases*), avec son empreinte SHA-256 dans le journal.
2. Télécharge `Anomaly-Setup-X.Y.Z.exe` depuis ce brouillon.
3. Ici : *Releases › Draft a new release*, tag `vX.Y.Z`, titre `Version X.Y.Z`, colle les notes de version (dossier `notes/`), attache le `.exe` **sans changer son nom**, attends la fin de l'envoi, puis *Publish release*. Les Anomaly déjà installés (1.3 ou plus) se mettent à jour depuis cette page : ils comparent leur numéro au tag, puis téléchargent le fichier dont le nom commence par `Anomaly-Setup-`. Le tag doit donc porter le même numéro que le fichier.
4. Dans le dépôt [site-web-Anomaly](https://github.com/Lucas66555/site-web-Anomaly), mets à jour `config.js` (`version`, `downloadUrl`, `sha256`, `taille`, `dateSortie`), puis mets cette page à jour.

## Dépôts du projet

| Dépôt | Contenu |
|---|---|
| `proget-anomaly-pour-terminal` | Code source du navigateur (privé) |
| `anomaly-releases` (celui-ci) | Installateurs publiés |
| [`site-web-Anomaly`](https://github.com/Lucas66555/site-web-Anomaly) | Site de téléchargement, en ligne sur https://navigateuranomaly.netlify.app |
