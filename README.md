# Reading Lab — IELTS Academic Advanced

Aplicación estática en español e inglés. No necesita servidor, Python, cuenta, API, pago ni instalación para funcionar. Abra `index.html` en un navegador moderno o publique el contenido de este ZIP en GitHub Pages.

## Publicación gratuita en GitHub Pages
1. Descomprima el ZIP. En github.com inicie sesión y cree un repositorio público llamado `ielts-reading-lab`.
2. En el repositorio, seleccione Add file > Upload files. Cargue **los archivos que contiene el ZIP**, sin una carpeta exterior. Confirme con Commit changes.
3. Abra Settings > Pages. En Build and deployment seleccione Deploy from a branch; elija `main` y `/ (root)`. Pulse Save.
4. GitHub mostrará la URL de la publicación cuando esté disponible. Suele adoptar la forma `https://TU-USUARIO.github.io/ielts-reading-lab/`.
5. Abra esa URL desde el móvil o PC. No es necesario mantener una computadora encendida. El alojamiento depende de GitHub y de que el repositorio y Pages sigan disponibles.

## Material
- 85 simulacros/desafíos: 28 base, 28 extensiones, 28 desafíos de relectura con nuevas preguntas sobre los mismos textos y 1 examen de tres textos independientes. 255 instancias de lecturas y 3,400 ítems puntuables, 40 por simulacro.
- Aproximadamente 2,300–2,570 palabras por simulacro. 60 minutos en modo examen.
- 15 formatos de pregunta, incluyendo selección múltiple con dos respuestas (un punto por conjunto en esta aplicación), completar diagramas, tablas, notas, resúmenes y flujo.
- Corrección bilingüe, evidencia, dos ejemplos, vocabulario, revisión de errores y exportación/importación de progreso.
- Los diagramas SVG son esquemas didácticos, no fotografías ni gráficos experimentales.
- El banco es original, construido con plantillas académicas y contenido temático específico; las estructuras y algunos ítems se repiten entre temas y extensiones. Los estudios narrados son hipotéticos. Los años son etiquetas de organización, no exámenes reales de esos años. No se reproduce Cambridge IELTS 15–21. La dificultad y la banda calculada son orientativas, no están calibradas psicométricamente. No garantiza alcanzar Band 9.
- El examen oficial puede repartir puntos de otra forma en preguntas de múltiples respuestas; este banco usa 40 ítems de un punto cada uno.
- Los datos de avance se guardan en localStorage del navegador, no en la nube. Exporte el JSON e impórtelo para trasladar sus resultados a otro dispositivo. No suba su JSON privado a un repositorio público.

## Archivos
`index.html`, `style.css`, `app.js`, `bank.js`: sitio listo para publicar. `build.py`, `topics.tsv`, `details.tsv`: fuente editable del banco. Para regenerarlo, ejecute `python build.py`, `python advanced.py` y `python mastery.py`, en ese orden. El sitio no necesita ejecutar Python.

## Referencias oficiales de formato
https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-reading/
https://www.ielts.org/take-a-test/preparation-resources/sample-test-questions/academic-test
https://www.ielts.org/take-a-test/your-results/ielts-scoring-in-detail

## V3 — interfaz adaptable
- Índice de preguntas plegable, pestañas de lectura y preguntas en móvil, bloques de corrección por idioma y color.
- Conserva la clave de progreso local y el banco V2 sin cambios.
- Reemplazar los archivos en la raíz de GitHub Pages.

## V4 — Learning & Memory
- `memory.js` es obligatorio. Carga todos los archivos en la raíz de GitHub Pages.
- Misiones de vocabulario contextual con recuperación activa, audio del navegador, ejemplos propios y repaso programado. XP no equivale a una nota IELTS.
- El botón de español usa la API Translator cuando está disponible; en otros navegadores ofrece Google Translate con la lectura o sus párrafos precargados. Necesita conexión para el servicio externo; no contiene traducciones humanas de todas las lecturas.
- La pronunciación y los ejemplos libres son de autoevaluación; no hay evaluación automática de voz o gramática. Los repasos se muestran al abrir la app; no se envían notificaciones.
- Fuentes pedagógicas: https://doi.org/10.1038/s44159-022-00089-1 ; https://doi.org/10.1186/s41235-017-0087-y ; https://doi.org/10.1111/mbe.12278


V5 adds passage illustrations and cleaner visual hierarchy for mobile and desktop.

## V6 — Deep Learning
Upload all files to the repository root, including the new deep.js. Cache-busting version 6 in index.html. The original bank.js is unchanged. Existing local progress uses the same storage key. New coach state is included in JSON export/import. The Entrenador tab offers automatic review of corrected questions, confidence marking, self-explanation, 19 independent transfer micro-challenges spanning 15 formats, and review intervals of 1, 3, 7, 14, 30, 60 and 90 days (failure schedules a retry in 10 minutes). Review counts depend on correct answers, no opened hints and self-reported understanding. Free text is not graded. Transfer challenges are practice, not official IELTS questions or band calibration. Native translation/audio availability remains browser-dependent. Research: https://doi.org/10.1038/s44159-022-00089-1 ; https://doi.org/10.1007/s10648-018-9434-x ; https://doi.org/10.1111/lang.12479 ; https://pubmed.ncbi.nlm.nih.gov/29733621/ . No retention or Band guarantee.
Validation: JS syntax and Node VM rendering/state smoke tests; browser navigation blocked by environment. No device-level visual validation.

## V7 — Audio reproducible sin voz del navegador
Los MP3 incluidos se generan con voz sintética británica (eSpeak), no son grabaciones humanas. El reproductor ofrece reproducción, pausa, repetición y velocidad 0.8×. Para clips cortos se usan segmentos de archivos MP3 compartidos. La voz del dispositivo queda como alternativa. El sitio necesita conexión para descargar los MP3 cuando se usa desde GitHub Pages.

Para publicar: descomprime el ZIP, copia todos los archivos y la carpeta `audio` al repositorio. Por la cantidad de archivos, se recomienda GitHub Desktop (clonar repositorio, copiar archivos a su carpeta, Commit to main, Push origin). Si usas la web, sube en lotes de menos de 100 archivos, conservando la carpeta `audio`. No subas el ZIP comprimido. Mantén Pages en main / root.
