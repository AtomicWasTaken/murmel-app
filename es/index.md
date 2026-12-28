# Murmel

> Murmel es la app de dictado gratuita para Mac y Linux. Escribe contigo en cualquier app, sin muletillas y con las comas en su sitio.

Gratis. Para macOS 26 con Apple Silicon, también para Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/es/

## Descargar

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## Qué pasa con tus datos

- **Grabación:** Se borra después de cada dictado, salvo que la guardes para volver a escucharla. Si Murmel se cierra de golpe, recupera tu texto con ella.
- **Ventana:** Murmel lee lo que hay alrededor mientras dictas para acertar con los nombres. No guarda nada de eso y no toca los campos de contraseña.
- **Historial:** Está en tu carpeta de usuario. Puedes borrarlo cuando quieras.
- **Internet:** Solo para descargar una vez los modelos de voz y de IA, para buscar actualizaciones y cuando dictas una búsqueda web. La búsqueda de actualizaciones se puede desactivar.

## Teclas

- **Dictar:** Mantén pulsado, habla y suelta. El texto aparece donde está el cursor. Mac: fn. Linux: Ctrl derecha.
- **Manos libres:** Suelta y sigue hablando. Pulsa otra vez la tecla de dictado para terminar. Mac: fn + Espacio. Linux: Ctrl derecha + Espacio.
- **Dar una orden:** Mantén pulsado y di qué debe pasar. «Hazlo más corto» cambia tu último dictado. Mac: fn + ⌃. Linux: Ctrl derecha + Ctrl izquierda.
- **Reescribir:** Selecciona un texto, pulsa y elige: más corto, más formal o como lista. Mac: ⌃ + ⌘ + U. Linux: Ctrl + Super + U.
- **Pegar otra vez:** Pone tu último dictado en otro sitio. Mac: ⌃ + ⌘ + V. Linux: Ctrl + Super + V.
- **Nota:** Abre una ventanita para todo lo que aún no tiene sitio. Mac: ⌃ + ⌘ + M. Linux: Ctrl + Super + M.

## Preguntas y respuestas

### ¿Qué ordenador necesito?

Un Mac con Apple Silicon y macOS 26 o posterior. O Linux con glibc 2.39 o posterior, por ejemplo Arch, Fedora o Ubuntu desde 24.04. Las dos versiones hacen lo mismo.

### ¿Para qué sirve la IA?

Resuelve las correcciones que haces al hablar, acierta con el tono y cambia el texto cuando se lo pides. En el Mac, Murmel usa Apple Intelligence o un modelo descargado; en Linux, uno descargado. Funciona solo en tu ordenador. Sin ella, Murmel sigue quitando muletillas y respetando tu diccionario.

### ¿Funciona sin internet?

Sí, en cuanto se han descargado los modelos. El reconocimiento de voz ocupa hasta 574 MB. Si quieres la IA, se suman 3,4 o 5,2 GB.

### ¿Qué idiomas entiende?

Murmel está afinado para español, inglés, alemán, francés, italiano y portugués de Brasil, también en las órdenes por voz y en la propia app. Eliges hasta tres idiomas y Murmel detecta cuál estás hablando. También escribe otros, como el neerlandés o el polaco, pero los limpia menos a fondo.

### ¿De verdad funciona en todas las apps?

Murmel puede insertar texto casi en cualquier sitio, menos en los campos de contraseña. Tomar nombres de la ventana y aprender palabras nuevas funciona en las apps que comparten su texto con las funciones de accesibilidad. En Linux, Murmel también aprende en otras apps como Discord, siguiendo tus teclas hasta dos minutos después de insertar. Cambiar el último dictado no funciona en los terminales.

### ¿Por qué necesita permisos?

El micrófono para escuchar, y la accesibilidad para insertar el texto y detectar la tecla. Si quieres, puedes añadir el portapapeles para conservar lo que habías copiado. En Linux, Murmel te añade al grupo input para detectar la tecla de dictado. Eso vale entonces para todos los programas que inicies: también podrían leer tu teclado.
