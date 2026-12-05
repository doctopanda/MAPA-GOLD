# MAPA-GOLD · GOLD GEO 2.5

## Abrir aplicación

Escritorio y móvil: https://doctopanda.github.io/MAPA-GOLD/ . La publicación anterior fue comprobada mediante captura del usuario; el despliegue de 2.2 requiere comprobación visual.

## Vista cartográfica 2.2–2.3

Mapa a toda la superficie disponible, cabecera de 49 px, panel plegable de 300 px en escritorio, panel superpuesto inicialmente cerrado en móvil y modo Solo mapa con botón de salida (o Escape). OpenStreetMap por defecto, ajuste de opacidad, encuadre dinámico de Sonora, desplazamiento y zoom. Se conservan los filtros, el importador local y la reproducción semanal.

## Activación única (ya realizada por el usuario)
Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.

## Privacidad
Este repositorio público contiene únicamente código del visor y cartografía municipal de referencia (72 municipios). No contiene resultados LESP ni agregados reales. El usuario puede cargar el JSON agregado autorizado desde su dispositivo; se procesa en memoria del navegador y no se envía a GitHub. OpenStreetMap solicita teselas públicas de la zona visible. No publicar archivos clínicos ni agregados sensibles; celdas pequeñas pueden permitir reidentificación. No existe autenticación: la aplicación pública no es un repositorio seguro de datos. Revisar cambios del código antes de cargar información real.

## Cartografía
Fuente secundaria basada en INEGI 2025: https://github.com/MacWilliXD/INEGI-geojson/blob/main/geojson_descargas/AGEM_26.geojson (blob 526e180444cecda76b773562d09858d7b329e4bd). Solo geometría, clave y nombre municipal; simplificación 0.0012 grados. No apta para deslindes. Validación topológica pendiente. © OpenStreetMap contributors para el fondo de calles: https://www.openstreetmap.org/copyright.

## Uso
Abre el sitio y selecciona el archivo local GOLD_GEO_AGREGADOS_LOCAL.json. Filtra agente, variante, año, semana y estado textual. Los registros no equivalen a casos ni pacientes únicos. Sin datos importados el mapa muestra N/D.

## GOLD GEO 2.3 · análisis territorial

Regionalización de los seis distritos obtenida del catálogo de AURA-GEO (`index.html`, blob `d53e56d67ea362c9da20577f08f4abe8fee2fadb`), conciliada con las 72 claves municipales de MAPA-GOLD. Los conteos del catálogo son DS01=32, DS02=7, DS03=17, DS04=8, DS05=5, DS06=3. Regionalización de referencia, pendiente de validación institucional. El filtro distrital limita las estadísticas y el ranking; el selector municipal enfoca y muestra el perfil temporal sin alterar el total distrital. La participación (%) usa únicamente registros homologados de la selección territorial y temporal; no es incidencia ni positividad. El perfil semanal abarca el periodo filtrado completo. Se conserva la vista v2.2 en `checkpoint/geo-v2.2-map-first`. Pruebas de lógica con datos sintéticos: 72 polígonos, filtrado DS04, denominador, serie semanal y restauración territorial; prueba visual del nuevo despliegue pendiente. No se publicó información LESP.

## GOLD GEO 2.4 · CHRONOS + CLUSTER

CHRONOS compara años distintos por ordinal del domingo dentro de cada año (primer domingo = semana 1; no equivale necesariamente a SE oficial). Solo incluye ordinales con al menos un registro global en ambos años, excluyendo primera y última semana global del archivo. Se muestran conteos base, objetivo, diferencia absoluta y porcentaje cuando el basal no es cero. Cero representa ausencia de registros, no ausencia de circulación ni garantía de muestreo.

CLUSTER es una señal temporal municipal exploratoria: observado >= mínimo (5 por defecto) y observado/promedio de cuatro semanas anteriores >= razón (2 por defecto), o basal cero. Se requieren cuatro domingos previos consecutivos con registros globales, fuera de la primera semana global; se excluye la última semana global. No hay prueba de significación, ajuste por volumen de pruebas, vecindad espacial ni confirmación de brote. Los umbrales son configurables y no están validados clínicamente. Los filtros de agente, variante, estado, fecha de referencia y distrito se mantienen; los análisis usan años y semanas propios, independientes del año general y reproductor. El panel de registros generales conserva su significado separado. Datos en memoria del navegador, sin publicaciones LESP.

Checkpoint previo: `checkpoint/geo-v2.3-territorial`. Pruebas lógicas sintéticas: 72 polígonos, comparación 12→22, delta +10, municipio estable, señal 12/2=6, exclusión última semana, recuperación de volumen original. No se ha verificado el despliegue visual de Pages 2.4. Pendiente: vecindad y escaneo espacial formal, denominadores, conciliación TAXON, validación institucional.

## GOLD GEO 2.5 · NEXUS

Comparación de dos agentes distintos o dos variantes explícitas distintas del mismo agente. A usa los filtros generales de agente y variante; B tiene sus propios selectores. Se conservan año general, distrito, estado textual y fecha de referencia. El análisis abarca todo el periodo seleccionado, no la semana activa del reproductor. Las variantes solo se atribuyen en filas con un agente, por el contrato v1 de agregados. Se cuentan registros por agente, pares municipio-semana con ambos agentes y registros con ambas menciones; estos últimos pueden pertenecer a ambos totales, no sumarlos como personas únicas. No demuestra coinfección. Dorado=A, azul=B, violeta=coexistencia en la misma semana, verde=ambos en semanas distintas sin coincidencia semanal, gris=sin registros o N/D (según estado de carga). Curvas por territorio seleccionado sobre semanas observadas globalmente; semanas sin observación se omiten y ceros locales no prueban ausencia de circulación. Correlación de Pearson descriptiva solo si hay al menos ocho semanas y varianza no nula en ambas series; sin p-valores, control de estacionalidad ni inferencia causal. Pruebas sintéticas: coincidencia semanal, comención, coexistencia asincrónica, dos variantes, bloqueo de selección idéntica, 72 polígonos y filtro DS04. Checkpoint: `checkpoint/geo-v2.4-chronos-cluster`. Sin datos LESP publicados. Pendiente de comprobación visual del despliegue.
