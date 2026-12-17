# anomaly-releases

Installateurs Windows publiés du navigateur **Anomaly** — site officiel : https://navigateuranomaly.netlify.app. Ce dépôt ne contient pas de code : les fichiers sont attachés aux [releases](https://github.com/Lucas66555/anomaly-releases/releases).

## Télécharger

Dernière version : **1.0.0** (17 novembre 2026)

- Fichier : [`Anomaly-Setup-1.0.0.exe`](https://github.com/Lucas66555/anomaly-releases/releases/download/v1.0.0/Anomaly-Setup-1.0.0.exe) — 115 Mo, Windows 10 / 11
- SHA-256 : `592ef8b89e01ce9d0c48ec77ae268dfea2c4b6691dddceac90bcbbc0fdeba610`

Vérification sous Windows, dans le dossier du fichier :

```
certutil -hashfile Anomaly-Setup-1.0.0.exe SHA256
```

L'installateur n'est pas signé numériquement : Windows SmartScreen peut afficher « Windows a protégé votre ordinateur ». Clique sur *Informations complémentaires*, puis *Exécuter quand même*.

## Publier une nouvelle version

1. Dans le dépôt du navigateur, augmente `version` dans `package.json` puis lance `creer-installateur.bat` : le fichier `dist/Anomaly-Setup-X.Y.Z.exe` est créé.
2. Ici : *Releases → Draft a new release*, tag `vX.Y.Z`, attache le `.exe`, *Publish release*.
3. Dans le dépôt [site-web-Anomaly](https://github.com/Lucas66555/site-web-Anomaly), mets à jour `config.js` (`version`, `downloadUrl`, `sha256`, `taille`, `dateSortie`), puis mets cette page à jour.

## Dépôts du projet

| Dépôt | Contenu |
|---|---|
| `proget-anomaly-pour-terminal` | Code source du navigateur (privé) |
| `anomaly-releases` (celui-ci) | Installateurs publiés |
| [`site-web-Anomaly`](https://github.com/Lucas66555/site-web-Anomaly) | Site de téléchargement, en ligne sur https://navigateuranomaly.netlify.app |
