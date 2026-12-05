# MAPA-GOLD · GOLD GEO 2.0

## Abrir aplicación

Dirección prevista de escritorio y móvil: https://doctopanda.github.io/MAPA-GOLD/ (pendiente de activar y verificar GitHub Pages).

## Activación única
Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.

## Privacidad
Este repositorio público contiene únicamente código del visor y cartografía municipal de referencia (72 municipios). No contiene resultados LESP ni agregados reales. El usuario puede cargar el JSON agregado autorizado desde su dispositivo; se procesa en memoria del navegador y no se envía a GitHub. OpenStreetMap solicita teselas públicas de la zona visible. No publicar archivos clínicos ni agregados sensibles; celdas pequeñas pueden permitir reidentificación. No existe autenticación: la aplicación pública no es un repositorio seguro de datos. Revisar cambios del código antes de cargar información real.

## Cartografía
Fuente secundaria basada en INEGI 2025: https://github.com/MacWilliXD/INEGI-geojson/blob/main/geojson_descargas/AGEM_26.geojson (blob 526e180444cecda76b773562d09858d7b329e4bd). Solo geometría, clave y nombre municipal; simplificación 0.0012 grados. No apta para deslindes. Validación topológica pendiente. © OpenStreetMap contributors para el fondo de calles: https://www.openstreetmap.org/copyright.

## Uso
Abre el sitio y selecciona el archivo local GOLD_GEO_AGREGADOS_LOCAL.json. Filtra agente, variante, año, semana y estado textual. Los registros no equivalen a casos ni pacientes únicos. Sin datos importados el mapa muestra N/D.
