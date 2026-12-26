# Clap Server

Votre serveur de films et de séries, à la maison. Ce dépôt contient le fichier d'installation ; les images Docker sont publiques et se téléchargent toutes seules, sans compte.

Site : [clapserver.com](https://clapserver.com)

## Il vous faut

- une machine 64 bits Intel ou AMD (`amd64`) : NAS, mini-PC, serveur ;
- Docker avec Compose, ou Podman ;
- vos vidéos dans des dossiers lisibles par l'utilisateur `1000:1000` (sinon, changez la ligne `user` de `compose.yaml`).

## Installer

1. Téléchargez [compose.yaml](compose.yaml) dans un dossier vide.
2. À côté, créez un fichier `.env` avec les chemins de vos dossiers :

   ```
   FILMS_DIR=/srv/films
   SERIES_DIR=/srv/series
   ```

3. Lancez Clap :

   ```
   docker compose up -d
   ```

4. Ouvrez `http://<adresse-de-la-machine>:8080`.

Le conteneur `clap-droits` s'arrête tout de suite après avoir préparé les dossiers : « Exited (0) » est normal. Vos vidéos sont montées en lecture seule.

Pour convertir avec une carte graphique (conseillé pour la 4K), retirez le « # » des lignes de la vôtre dans `compose.yaml`.

## Mettre à jour

```
docker compose pull
docker compose up -d
```

Vos comptes et vos réglages restent dans le volume `clap-data`. Ne le supprimez pas (`docker compose down -v` l'efface).

## Images

| Image | Rôle |
| --- | --- |
| `ghcr.io/clapserver/clap-rust` | le serveur et le site |
| `ghcr.io/clapserver/clap-rust-ffmpeg` | la conversion des vidéos |

`latest` est la dernière version. Pour rester sur une version précise, mettez son numéro à la place de `latest`, le même pour les deux images.

## Applis Android

Les APK sont dans [clapserver/APK](https://github.com/clapserver/APK/releases).
