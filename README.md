# Caudal

Reproductor de música ligero para tu biblioteca y para la música de Internet. Gratis, sin cuentas y sin recoger datos tuyos.

![Caudal con una canción sonando y su letra](caudal.png)

## Descargar

| Sistema | Archivo | |
|---|---|---|
| Windows 10 y 11 | [Instalador](https://github.com/Mordoofi/caudal/releases/latest/download/Caudal-Instalador-3.2.0.exe) | Recomendado. Avisa cuando hay una versión nueva y se actualiza desde la propia app. |
| Windows 10 y 11 | [Portátil](https://github.com/Mordoofi/caudal/releases/latest/download/Caudal-Portatil-3.2.0.exe) | Se abre sin instalar nada. Tarda más en arrancar y no se actualiza sola. |
| Linux de 64 bits | [Paquete .tar.gz](https://github.com/Mordoofi/caudal/releases/latest/download/Caudal-Linux-3.2.0.tar.gz) | En pruebas. |

**En Windows:** como el programa no está firmado, puede salir «Windows protegió su PC». Pulsa «Más información» y «Ejecutar de todas formas» solo si lo has descargado de esta página.

**En Linux:** abre una terminal en la carpeta de la descarga y ejecuta:

```sh
tar -xzf Caudal-Linux-3.2.0.tar.gz
cd caudal-3.2.0
./instalar.sh
```

Se instala solo para tu usuario y aparece en el menú de aplicaciones. En Ubuntu 24.04 y otras te pedirá la contraseña para que Caudal pueda aislar sus procesos. Para quitarlo, `./instalar.sh --quitar`.

La versión de Linux todavía no se ha probado en un equipo real. Si algo falla, cuéntalo en [Issues](https://github.com/Mordoofi/caudal/issues).

## Qué hace

- **Tu música:** MP3, FLAC, WAV, OGG, Opus, M4A y AAC. Pasa de una canción a otra sin silencio y nunca modifica tus archivos.
- **Música de Internet:** YouTube Music, Audius y miles de emisoras de radio, dentro de la misma interfaz. Está apagada hasta que la actives.
- **Ecualizador:** funciona con todo, también con YouTube Music. Compensa el volumen para que no baje ni distorsione, y puede recordar un ajuste para cada altavoz o auricular.
- **Letras y carátulas:** usa las que ya tengas y, si lo permites, busca las que falten.
- **Tus listas:** tráelas de Spotify, Apple Music, YouTube, Tidal o Deezer. Se importan los nombres de las canciones, no la música.
- **Tu aspecto:** temas, colores, visualizadores y minirreproductor.
- **Ligero:** al minimizarlo apaga los dibujos y devuelve memoria, para no estorbar a los juegos.

![Ecualizador de Caudal](ecualizador.png)

## Privacidad

Caudal no tiene servidores propios, ni publicidad propia, ni estadísticas. Solo se conecta para lo que actives:

- buscar letras en LRCLIB y carátulas en Deezer, enviando el título y el artista;
- la música de Internet, a YouTube Music, Audius o Radio Browser;
- preguntar a GitHub si hay una versión nueva, algo que puedes apagar en Ajustes.

YouTube Music suena en su reproductor oficial, con sus anuncios y sus propias condiciones. Caudal no descarga canciones.

## Comprobar la descarga

Las huellas SHA-256 están en `SHA256SUMS.txt`, junto a los archivos de cada [versión](https://github.com/Mordoofi/caudal/releases).

---

Caudal es un proyecto independiente. No está afiliado a YouTube, Spotify, Apple, Audius ni ninguna otra marca que se menciona aquí.
