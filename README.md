# NimaLang - Traducción al español para Am I Nima

## Descarga desde GitHub

1. En esta página, pulsa el botón verde **Code** (arriba a la derecha de la lista de archivos)
   y elige **Download ZIP**.
2. Descomprime el ZIP. Se crea una carpeta llamada `AmINima_Traduccion_Espanol-main`.
3. Lo que hay que copiar al juego es **el contenido de esa carpeta** (`winhttp.dll`,
   `doorstop_config.ini`, `.doorstop_version` y la carpeta `BepInEx`), no la carpeta en sí.
   El `README.md` no hace falta copiarlo.

> El archivo `.doorstop_version` empieza por un punto y puede estar oculto en el Explorador de
> Windows. Para verlo: pestaña **Vista** > **Mostrar** > **Elementos ocultos**.

## Instalación

1. Copia todo el contenido del archivo en la carpeta del juego, donde está `Am I Nima.exe`
   (en Steam: clic derecho en el juego > **Administrar** > **Ver archivos locales**).
2. Abre el juego. La primera vez tarda un poco más mientras BepInEx se prepara.
3. En el menú principal pulsa el icono del globo (esquina superior derecha) y elige **Español**.
   El juego recuerda el idioma elegido para las siguientes veces.

## Teclas

- **F8**: abre la lista de idiomas en cualquier momento.
- **F9**: recarga los archivos de idioma sin reiniciar el juego.

## Notas

- La historia se traduce al cargar la partida. Si cambias de idioma a mitad de partida,
  vuelve al menú principal o reinicia el juego para ver los diálogos en el nuevo idioma.
- Las opciones están en `BepInEx\config\nimalang.languages.cfg` (se crea al abrir el juego).

## Desinstalar

Borra `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` y la carpeta `BepInEx`
de la carpeta del juego.

Incluye BepInEx 5.4.23 (licencia LGPL-2.1): https://github.com/BepInEx/BepInEx

---

# NimaLang - Spanish translation for Am I Nima

**Download:** click the green **Code** button on this page and choose **Download ZIP**. Unzip it
and copy the *contents* of the `AmINima_Traduccion_Espanol-main` folder (not the folder itself).

**Install:** copy everything into the game folder (next to `Am I Nima.exe`), start the game,
click the globe icon in the title screen and pick **Español**. F8 opens the language list,
F9 reloads the language files.

**Uninstall:** delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and the
`BepInEx` folder.
