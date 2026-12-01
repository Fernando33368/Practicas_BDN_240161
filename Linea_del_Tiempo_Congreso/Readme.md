## Actúa como desarrollador front-end y diseñador. Soy estudiante de Tecnologías de la Información (UTXJ) y asistí al 2º NEXT UTXJ 2026, Congreso Internacional, del 23 al 27 de noviembre de 2026. Me piden crear una línea de tiempo interactiva en HTML con el programa, mis evidencias, las fotos de los talleristas y mis notas de cada evento al que participé. El entregable va en la rama CongresoNEXT26 del repo de prácticas.

### ARCHIVOS QUE TE ADJUNTO
1. Programa_de_Actividades_Congreso_NEXT_UTXJ_2026.pdf (programa oficial, lunes a viernes)
2. Evidencias_del_congreso.pdf (capturas de Zoom, fotos y notas mías)
3. [Opcional] Fotos de talleristas y mis notas sueltas

## CONTENIDO
- Incluye TODOS los eventos del programa oficial (conferencias virtuales, magistrales, presenciales, talleres, demostración y clausura), agrupados por día, con hora, tipo, título, ponente y sede. Omite los recesos.
- Conserva los títulos y nombres tal como aparecen en el programa. Si hay un error evidente (por ejemplo "1:00 a.m." en vez de "1:00 p.m."), corrígelo y avísame.
- Marca como "asistí" solo los eventos que mis evidencias o mis indicaciones confirmen:
  * Lunes: las 8 conferencias virtuales.
  * Martes: solo la conferencia magistral asignada (los talleres eran para otros cuatrimestres).
  * Miércoles: las 6 conferencias presenciales (sin evidencia fotográfica).
  * Jueves: solo el taller "De los Datos a la Predicción… (parte II)". Me inscribí a "Conociendo BigQuery y SQL en la nube" pero NO asistí; indícalo en ese evento.
  * Viernes: las 8 conferencias magistrales (la primera no se realizó porque el ponente tuvo un problema familiar; no hay evidencia).
- Asocia cada captura o foto con su evento usando el orden, la hora visible en la imagen y el texto de la diapositiva. Avísame cuáles asociaciones son dudosas.
- Escribe las notas de cada evento en primera persona, breves (2 a 4 líneas) y basadas únicamente en lo que se ve en mis evidencias o en mis notas. No inventes contenido. Si no hay evidencia, di solo que asistí y que no cuento con captura.
- La sección "Mi cierre del congreso" (conclusiones, puntos de interés y meta personal) la redacto yo. Usa mi texto tal cual, sin reescribirlo: [PEGAR AQUÍ MIS CONCLUSIONES, PUNTOS DE INTERÉS Y META PERSONAL]. No incluyas la captura de esa sección.

## DISEÑO Y ANIMACIONES (estilo tecnológico)
- Tema oscuro futurista, con tipografías Orbitron (títulos), Rajdhani (texto) y Share Tech Mono (datos), con fuentes de respaldo.
- Fondo animado en canvas: red de nodos conectados que se mueven y reaccionan al mouse (líneas hacia el cursor), sobre una cuadrícula que se desplaza, resplandores de color y efecto sutil de líneas de monitor.
- Título que se escribe letra por letra con cursor parpadeante y un efecto glitch periódico. Línea de estado tipo terminal con un led parpadeante ("> sys.online // timeline.init // 23-27 nov 2026").
- Tres contadores animados (Días, Eventos, Asistí).
- Línea de tiempo vertical de neón con pulsos de luz que viajan por ella, que se "dibuja" al cargar. Rombos brillantes para cada día y diamantes para cada evento; los eventos a los que asistí pulsan en un color distinto.
- Tarjetas estilo HUD: cristal translúcido, esquinas marcadas, brillo que sigue al mouse y desplazamiento al pasar el cursor. Se despliegan con transición suave y un barrido de luz.
- Los elementos aparecen con animación al hacer scroll (desenfoque a nítido, deslizamiento). Las horas se "descifran" con caracteres aleatorios al aparecer.
- Barra de progreso de scroll con brillo en la parte superior.
- Botón "Cambiar color" que alterna tres paletas: cian y violeta, verde matrix, ámbar.
- Respeta prefers-reduced-motion desactivando animaciones, y que se vea bien en celular.

## FUNCIONALIDAD
- Un solo archivo HTML (CSS y JS dentro), sin librerías externas más allá de Google Fonts.
- Filtros por día (Todos, Lunes 23 … Viernes 27) y un botón "Solo los que asistí (N)".
- Tarjetas con notas, fotos y evidencias; las evidencias se muestran como miniaturas con pie de foto (tipo de captura y hora) y se abren en grande en un visor (lightbox) que se cierra con clic o con Esc.
- Si una imagen no existe, mostrar un recuadro que diga cuál falta.
- Todos los datos viven en un bloque editable al inicio del script (CFG y DIAS). Cada evento: [hora, tipo, título, ponente, lugar, asistí (1/0), extra {notas, fotos, evid}].
- Autor y grupo en el pie de página: [MI NOMBRE] · [MI GRUPO].

## ENTREGA
1. Extrae las imágenes del PDF de evidencias a una carpeta evidencias/ (JPG optimizados, con nombres como lunes-1.jpg, martes-1.jpg, viernes-2.jpg) y enlázalas con rutas relativas.
2. Entrega Linea_de_Tiempo_NEXT_2026.html y un ZIP con el HTML y la carpeta evidencias/ listo para subir.
3. Verifica que el JavaScript no tenga errores de sintaxis.