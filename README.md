# Selvalia

**Juegue aquí: <https://open-source-academic-initiative.github.io/selvalia/>**

Selvalia es una simulación de estrategia por turnos sobre decisiones de capacidad en inteligencia artificial frente a crisis y dependencias externas. Usted dirige las capacidades de Selvalia, una república ficticia, durante tres rondas de crisis. En cada ronda elige medidas, decide sus alianzas y ve el efecto en el tablero. Al final proyecta una cuarta crisis y redacta una minuta con sus conclusiones.

Es la simulación en vivo de la unidad 1.4 del Diplomado en IA aplicada a la investigación (CENAC Educación), producida por OpenSAI. **Todo el caso es ficticio:** países, normas, modelos y cifras son inventados y no contiene datos personales ni información reservada.

## Cómo jugar

1. Abra el enlace en Chrome, Edge o Firefox, en un computador. La primera carga descarga unos 34 MB; las siguientes salen de la caché del navegador.
2. Haga clic en la portada. La música arranca después del primer clic, porque el navegador no deja sonar audio antes.
3. El botón grande **▶** de la barra inferior siempre hace lo siguiente, y la línea «Ahora:» dice qué hacer. Enter o Espacio también lo activan.

Cada ronda tiene tres pasos:

1. **Carta:** revele la crisis y vea a qué capacidades golpeó.
2. **Decidir:** elija una capacidad y compare sus tres medidas. En **Alianzas**, comprometa un recurso con una potencia o absténgase.
3. **Resultado:** compare cada capacidad al inicio, tras la crisis y al cierre.

Después de tres rondas vienen la **Proyección**, con la cuarta carta, y la **Minuta**. No hay ganador: el índice se compara con el de la misma secuencia de cartas sin medidas.

En el **Menú ☰** están la consulta (tablero, cómo se juega, comité y potencias, ficha de modelos), la partida (nueva partida con código, guardar el registro) y el volumen.

- **Repetir una partida:** con **Nueva partida…** y el mismo código salen las mismas cartas en el mismo orden. Sirve para que un grupo juegue el mismo caso.
- **Entregar el trabajo:** **Guardar el registro** descarga un `.txt` con cada decisión. En la pantalla de la minuta, el botón **Copiar para pegar y entregar** copia el texto listo para entregar.
- **En clase:** proyéctelo en pantalla completa (F11) o compártalo en Google Meet. También sirve para jugarlo a solas.

## Contenido del repositorio

Es la exportación web de Godot 4.7.2, sin el código fuente del proyecto.

| Archivo | Qué es |
|---|---|
| `index.html` | Página de entrada |
| `index.wasm` | Motor Godot (un solo hilo, no necesita cabeceras especiales) |
| `index.pck` | El juego: escenas, datos, ilustraciones, sonido y fuente |
| `index.js`, `index.audio*.js` | Cargador del motor y audio |
| `MANIFIESTO.sha256` | Huellas SHA-256 para comprobar los archivos (`sha256sum -c MANIFIESTO.sha256`) |
| `LEEME.txt`, `LICENCIA_DejaVu.txt` | Notas y licencia de la fuente |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll |

El juego no funciona si se abre `index.html` con doble clic: el navegador bloquea la carga desde el disco. Hay que servirlo desde un servidor web; para probarlo en el computador, por ejemplo con `python3 -m http.server`.

## Licencia y créditos

- **Contenido de Selvalia:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es), con atribución a **OpenSAI**. Puede compartirlo y adaptarlo sin fines comerciales, citando la fuente y con la misma licencia.
- **Ilustraciones y sonido:** sus créditos están en el juego, en **Menú ☰ → Créditos**.
- **Tipografía de símbolos:** DejaVu Sans, con licencia Bitstream Vera; el texto está en `LICENCIA_DejaVu.txt`.
- **Motor:** [Godot Engine](https://godotengine.org/license), con licencia MIT.
