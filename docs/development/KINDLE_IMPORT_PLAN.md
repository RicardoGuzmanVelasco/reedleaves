# Plan: importar notas de Kindle

Estado: borrador para revisión. Nada implementado.

## Objetivo

Pasar de los subrayados de un libro a una baraja en curso en un minuto, sin copiar y pegar. Recorrido completo:

1. En la app de Kindle, exportar el cuaderno del libro (archivo HTML).
2. En Reedleaves, «Importar de Kindle» y elegir el archivo.
3. Confirmar el libro, marcar las notas y guardar.
4. Se abre «Editar baraja», donde ya se puede ordenar, corregir y terminar.

La importación copia citas y notas; no las resume ni las reescribe.

## Qué sabemos del archivo

Comprobado con dos exportaciones reales en español (68 y 63 anotaciones):

- Clases estables: `bookTitle`, `authors`, `sectionHeading`, `noteHeading`, `noteText`.
- Un subrayado lleva `<span class="annotation_…">` en su `noteHeading`; una nota propia, no. Así se distinguen sin depender del idioma.
- La posición es el último número de `noteHeading`. Una nota propia va justo después de su subrayado, con posición igual o muy cercana.
- El atributo `lang` del archivo dice `en` aunque el texto esté en español: no usarlo.
- Solo 1 texto por archivo supera los 300 caracteres de una tarjeta. Los dos archivos superan con mucho las 25 tarjetas por baraja: elegir es obligatorio.
- Título: `findBookTitleMatches` falla con el título completo de Kindle (0,62 y sin resultado). Cortándolo en el primer `:` o `(`, los dos libros dan 1,00.

Sin comprobar: exportaciones en inglés, marcadores, CSV del dispositivo y `My Clippings.txt`.

## Decisiones propuestas

- **Formato:** solo el HTML de la app en la primera versión. Otros, cuando haya un archivo real de muestra.
- **Lectura en el navegador** con `DOMParser`, leyendo solo texto y sin insertar nunca el HTML en la página. El archivo no se sube; al servidor llegan solo las notas elegidas.
- **Subrayado → Cita**, literal. **Nota propia → Idea** debajo de su cita; el título sale del comienzo del texto y se corrige en el editor. Si su cita no se importa, la idea va a la raíz.
- **Nada marcado de entrada.** Contador `n/25` que descuenta las tarjetas que ya tenga la baraja.
- **Textos de más de 300 caracteres:** se ven, pero no se pueden marcar hasta recortarlos en la misma fila. Nunca se cortan solos.
- **Destino:** la baraja personal en curso de ese libro; si no hay, nace «Notas de lectura» al guardar, igual que en «Tomar nota». Si hay varias, se elige.
- **Repetir la importación:** las notas cuyo texto ya está en una baraja propia del libro salen como ya importadas y no se pueden marcar. Se compara el texto normalizado, sin cambios en la base de datos. Límite conocido: una nota editada o borrada después vuelve a aparecer como nueva.
- **Libro:** se propone la mejor coincidencia y la persona siempre la confirma o la cambia. Si no está en la librería, se abre «Catalogar nuevo libro» con título y autor rellenos.
- **Un solo punto de entrada:** la Estantería. El archivo ya dice qué libro es, así que no hace falta abrirlo antes.

## Fase 1 — Lector del archivo

- `app/kindle-notebook.mjs`: recibe el documento y devuelve `{title, author, notes:[{kind, text, section, location, parentIndex}]}`. Colapsa espacios y descarta vacíos y duplicados exactos.
- Archivo no reconocido, vacío o demasiado grande: error claro, sin resultado parcial.
- Función para el título corto y uso de `findBookTitleMatches`.
- Pruebas con archivos sintéticos en `app/fixtures/`, con la estructura real y texto inventado. No versionar exportaciones reales: contienen texto del libro y notas personales. Decidir cómo probar `DOMParser` en Node sin añadir dependencias innecesarias.

## Fase 2 — Guardado en bloque

- `POST /api/author/notes/import` en `server/reader-api.mjs`, con `importNotes` en `server/author-repository.mjs`.
- Entrada: `deckId`, o `bookId` y `language`; y de 1 a 25 notas con `requestId`, `isQuote`, `title`, `body` y `parentIndex`.
- Una transacción: o entran todas o ninguna. Reutiliza `writeCard` y la creación de baraja de `takeNoteInNewDeck`, que ya resuelven permisos, límite, posiciones `1..N`, bloqueos y reintentos.
- Solo barajas personales propias en curso. Las colectivas quedan fuera.
- Comprobar que 25 notas al máximo caben en el límite de petición de `/api/author/` (32 KB) y ajustarlo solo para esta ruta si hace falta.
- Sin migración de esquema.
- Pruebas en SQLite y PostgreSQL: baraja nueva y existente, jerarquía, límite superado, reintento idéntico, reintento distinto, baraja terminada o ajena y reversión completa.

## Fase 3 — Interfaz

- Mockup y aprobación antes de implementar, según `docs/frontend/DESIGN.md`.
- Una sola pantalla a tamaño completo: libro y baraja de destino arriba, notas agrupadas por sección, contador y botón de guardar fijos abajo.
- Cada fila: casilla, icono de cita o idea y texto completo. Zona táctil ≥ 44 px, teclado y lector de pantalla.
- Estados: archivo no válido, libro sin coincidencia, baraja llena, todo ya importado, guardando y error de red sin perder la selección.
- Al guardar, ir a `#edit/<baraja>`.
- Icono nuevo solo si ninguno del catálogo sirve.
- Copy por aprobar, en español e inglés: «Importar de Kindle / Import from Kindle» y los avisos de los estados anteriores.

## Fuera de la primera versión

- **Resumir con IA:** agrupar subrayados y redactar ideas, como en las barajas de equipo del 28-12-2026. Es lo que más valor añadiría después, pero tiene coste por uso y exige revisar cada texto.
- **CSV y `My Clippings.txt`**, a la espera de muestras.
- **Compartir directamente desde la app de Kindle** a Reedleaves: depende de lo que permita cada sistema con una web instalada; investigar aparte.
- **Sincronización automática** con Amazon.

## Riesgos

- Amazon puede cambiar el HTML sin aviso: el lector debe fallar con claridad, no importar a medias.
- Una baraja en curso es visible para quien accede al catálogo. Las notas propias pueden ser personales («wtf», «no entiendo»); por eso nada va marcado de entrada.
- Las citas son texto del libro y se publican en el catálogo. Los límites de 300 caracteres y 25 tarjetas acotan cada baraja, no el total por libro.

## Pendiente de decidir

1. ¿Entrada solo en la Estantería, o también en la ficha del libro? Propuesta: solo la Estantería.
2. ¿Las notas propias entran como ideas debajo de la cita? Propuesta: sí.
3. ¿Basta con comparar el texto para detectar lo ya importado? Propuesta: sí; guardar el origen de cada nota solo si molesta en el uso real.

## Hecho cuando

- Los dos archivos reales se importan de principio a fin en móvil y escritorio, y repetir la importación no ofrece lo ya guardado.
- `npm test` y las pruebas con PostgreSQL pasan, si se pide ejecutarlas o en la CI de `Staging`.
- Al cerrar, borrar este plan y su línea en `README.md`.
