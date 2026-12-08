# MAPA-GOLD · GOLD GEO 3.0 BRIDGE

## Abrir aplicación

Escritorio y móvil: https://doctopanda.github.io/MAPA-GOLD/ . La publicación anterior fue comprobada mediante captura del usuario; el despliegue de 2.2 requiere comprobación visual.

## Vista cartográfica 2.2–2.3

Mapa a toda la superficie disponible, cabecera de 49 px, panel plegable de 300 px en escritorio, panel superpuesto inicialmente cerrado en móvil y modo Solo mapa con botón de salida (o Escape). OpenStreetMap por defecto, ajuste de opacidad, encuadre dinámico de Sonora, desplazamiento y zoom. Se conservan los filtros, el importador local y la reproducción semanal.

## Activación única (ya realizada por el usuario)
Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.

## Privacidad
Este repositorio público contiene únicamente código del visor y cartografía municipal de referencia (72 municipios). No contiene resultados LESP ni agregados reales. El usuario puede cargar el JSON agregado autorizado desde su dispositivo; se procesa en memoria del navegador y no se envía a GitHub. OpenStreetMap solicita teselas públicas de la zona visible. No publicar archivos clínicos ni agregados sensibles; celdas pequeñas pueden permitir reidentificación. Desde 3.0 existe acceso autenticado a la capa central OMNIS con membresía explícita y MFA. El sitio público sigue sin ser un repositorio seguro de datos; el acceso se controla en Supabase. Revisar cambios del código antes de cargar información real.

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


## GOLD GEO 2.6 · BIOME

Capa ambiental exploratoria. Cargar agregados LESP autorizados y un JSON climático local con esquema `gold.biome.weekly.v1`, campo `source` (fuente, versión, método de agregación, cobertura) y `rows` con [cvegeo, domingo ISO YYYY-MM-DD, temperatura media °C, temperatura máxima °C, temperatura mínima °C, precipitación acumulada mm, humedad relativa media %]. Claves municipales de cinco caracteres. Una fila por municipio-semana; null para valores faltantes; cero solo si observado. Descargar `biome-template.json`. No se incorpora ningún dato meteorológico real en esta versión. Rangos de validación: temperaturas -60 a 65 °C, precipitación 0–3000 mm, humedad 0–100%; son controles de calidad preliminares, no límites climáticos certificados. Se rechazan duplicados, fechas no dominicales o inválidas y temperaturas incoherentes.

Se empareja cada semana de registros LESP con clima del mismo municipio, exactamente L semanas anteriores (L=0..8), incluyendo cruces de año cuando la fuente cubre ambas fechas. Se excluyen primera y última semana global del archivo como precaución de corte parcial. Se incluyen únicamente semanas con algún registro local de cualquier agente antes del filtro, sin asumir cobertura de pruebas del agente seleccionado. Ceros en la serie de registros indican ausencia de menciones en el archivo, no ausencia de infección. No se imputan datos climáticos faltantes. Pearson descriptivo requiere 8 pares como mínimo y varianza no nula en ambas series; se informa n y cobertura por municipio y por rezago. No hay ajuste por autocorrelación, tendencia, estacionalidad, intensidad de muestreo, confusores ni comparaciones múltiples. No se estima riesgo ni causalidad. La correlación se calcula por municipio, no se mezclan poblaciones. Los filtros generales de agente, variante, estado, fecha, año y distrito se conservan; se ignora la semana del reproductor.

Mapa: escala fija de correlación -1 a +1 (azul negativa, dorado positiva, claro cerca de cero, gris N/D), dispersión y perfil de nueve rezagos al elegir municipio. Ranking exploratorio por magnitud absoluta de r. Altitud y características territoriales estáticas, series meteorológicas reales y modelos multivariables pendientes. Mantener fuera del repositorio agregados LESP y resultados derivados de datos sensibles. No se agregaron servicios externos ni scripts de terceros; solo se conserva OSM para teselas visibles.

Checkpoint: `checkpoint/geo-v2.5-nexus`. Prueba sintética: 12 semanas locales elegibles, 10 pares válidos a rezago 2, r=1, clima faltante N/D, duplicados y fechas inválidas rechazados, 72 polígonos conservados y regreso a volumen normal (105 registros). Pruebas lógicas con DOM simulado, no comprobación visual en Pages.

## GOLD GEO 3.0 · BRIDGE

Acceso privado a los agregados OMNIS de GOLD VAULT. Abrir Centro de capas, iniciar sesión con el usuario autorizado y configurar/verificar TOTP. El navegador verifica cambios de versión cada 120 segundos mientras la sesión está activa. El JSON local sigue disponible como respaldo. La capa central cuenta menciones por agente, no informes únicos ni pacientes. NEXUS no calcula comenciones en el mismo informe con el formato por agente. Semanas dominicales, no SE oficial. No se publican datos epidemiológicos ni credenciales privadas en GitHub. Pruebas de RLS simuladas: usuario autorizado AAL1 bloqueado, usuario no miembro AAL2 bloqueado, miembro AAL2 permitido; 6,351 filas, 14,629 menciones, cero filas incompatibles. Pendiente prueba de inicio de sesión y MFA reales por el usuario. Checkpoint: checkpoint/geo-v2.6-before-bridge-2026-12-08.
