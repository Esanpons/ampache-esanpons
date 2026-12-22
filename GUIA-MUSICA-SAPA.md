# Música Sapa · Guia d’Ampache

## Sincronitzar el catàleg després de canviar fitxers

1. A [Ampache](https://musica-sapa.aesva.es/), obre **Catalogs → Show Catalogs** amb el compte d’administració.
2. A la fila del catàleg que conté **Musica Gravada**, prem **Add** per incorporar els fitxers nous. Quan acabi, comprova a **Songs** que hi surt alguna de les cançons afegides.
3. Si has esborrat fitxers, prem **Clean** al mateix catàleg perquè Ampache retiri les entrades dels fitxers que ja no hi són.
4. Si **Songs** ja mostra els canvis però **Folders** encara mostra el contingut anterior, executa **Scan Folders** al catàleg, si l’acció està disponible.

Aquests passos es fan a Ampache i no requereixen cap desplegament a Dokploy. Si **Add** no troba les cançons noves, comprova la ruta del catàleg i la carpeta on les has copiat. A Dokploy, la configuració de `docker-compose.dokploy.yml` munta la carpeta del servidor indicada per `MEDIA_PATH` a `/media` dins del contenidor.

## Veure les últimes cançons afegides

Obre [Últimes cançons afegides](https://musica-sapa.aesva.es/stats.php?action=newest_song) amb la sessió iniciada. Aquesta pàgina mostra les cançons de la biblioteca de més noves a més antigues segons la data en què Ampache les va incorporar al catàleg.
