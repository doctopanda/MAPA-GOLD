# MAPA-GOLD · GOLD GEO 2.3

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
