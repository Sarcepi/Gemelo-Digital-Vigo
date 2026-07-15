# Gemelo Digital 3D de Vigo — Roadmap

Proyecto personal. Objetivo: un modelo 3D navegable de Vigo con edificios reales
del Catastro, sobre el que se puedan aplicar filtros e indicadores (altura, año
de construcción, uso, densidad de población, datos en tiempo real).

**Principio rector**: cada fase termina con algo que funciona y se puede ver en
pantalla. Nunca pasar a la siguiente fase con la anterior a medias.

---

## Fase 0 — Conseguir los datos del Catastro

**Objetivo**: tener los edificios de Vigo en tu disco duro.

El Catastro publica los datos por municipio a través de un servicio llamado ATOM
(básicamente, una lista de enlaces de descarga organizada por provincia). Vigo
tiene gerencia propia, así que aparece en la lista como una entrada separada, no
dentro de Pontevedra.

- Punto de entrada: `catastro.hacienda.gob.es/webinspire/` → servicios de descarga
  → conjunto de datos **BU (Buildings / Edificios)** → buscar **Vigo**.
- Lo que descargas es un ZIP que contiene, entre otros, dos archivos importantes:
  - `...building.GML` → el edificio como unidad
  - `...buildingpart.GML` → **este es el bueno**: cada volumen del edificio con su
    número de plantas. Es lo que permite representar edificios escalonados en vez
    de bloques planos.

**Alternativa más cómoda**: existe una herramienta de consola en Python llamada
`cidownloader` (CatastroInspireDownloader) que descarga y empaqueta todo en un
solo archivo GeoPackage, sin tener que navegar por la web.

**Terminas la fase cuando**: tienes el archivo en tu disco y puedes abrirlo en
QGIS y ver la silueta de Vigo dibujada.

---

## Fase 1 — Convertir a un formato que entienda el navegador

**Objetivo**: pasar de GML (formato pesado y técnico) a GeoJSON con la altura
calculada.

El GML no lo puede leer un navegador. Hay que transformarlo con Python
(usando `geopandas`, que sabe leer GML directamente).

Cálculo de la altura: el Catastro no te da metros, te da **número de plantas**
(`numberOfFloorsAboveGround`). La conversión estándar es:

```
altura_en_metros = numero_de_plantas * 3.0
```

Es una aproximación (3 metros por planta es la convención habitual), pero para un
LOD1 — el nivel de detalle de "cajas extruidas con altura correcta" — es más que
suficiente y ya es infinitamente mejor que OpenStreetMap.

**Atributos que conviene conservar** (son los que luego alimentan los filtros):

| Atributo | Para qué sirve después |
|---|---|
| número de plantas | filtro y color por altura |
| año de construcción | filtro por antigüedad, mapa de la evolución de la ciudad |
| uso (residencial, industrial, comercial...) | filtro temático |
| superficie | densidad, análisis |
| referencia catastral | identificador único, para cruzar con otros datos |

**Cuidado con el sistema de coordenadas**: el Catastro viene en ETRS89 / UTM
(EPSG:25829 para Galicia). MapLibre necesita coordenadas geográficas normales
(EPSG:4326, latitud/longitud). Hay que reproyectar; `geopandas` lo hace en una
línea. Si te sale el mapa en medio del océano cerca de África, es esto.

**Terminas la fase cuando**: tienes un `edificios_vigo.geojson` y al abrirlo ves
que cada edificio tiene su altura.

---

## Fase 2 — Mapa 3D con los edificios reales

**Objetivo**: sustituir la capa de OpenStreetMap por la del Catastro.

Partes del HTML que ya tienes funcionando. Los cambios:

- En vez de una fuente de tipo `vector` apuntando a OpenFreeMap, usas una fuente
  de tipo `geojson` apuntando a tu archivo.
- La capa sigue siendo `fill-extrusion`, pero `fill-extrusion-height` ahora lee tu
  atributo de altura en vez de `render_height`.

**Aviso importante de rendimiento**: Vigo entero son decenas de miles de edificios.
El GeoJSON completo puede pesar más de 100 MB, y el navegador se va a atragantar.
Dos opciones:

1. **Para empezar**: recorta solo una zona (el Casco Vello, o el centro). Un
   recuadro de coordenadas y listo. Rápido, y te permite validar que todo
   funciona antes de complicarte.
2. **Para la versión buena**: ver Fase 3.

**Terminas la fase cuando**: ves el centro de Vigo en 3D con las plantas exactas
de cada edificio.

---

## Fase 3 — Rendimiento: teselas vectoriales

**Objetivo**: que Vigo entero se mueva fluido.

La solución es convertir el GeoJSON a **PMTiles**: un formato que trocea el mapa
en pequeñas piezas y solo envía al navegador las de la zona que estás mirando. Es
exactamente lo que hace OpenFreeMap por debajo.

- Herramienta: `tippecanoe` (convierte GeoJSON → teselas) y luego a PMTiles.
- Ventaja para ti: PMTiles es **un solo archivo estático**. No necesita servidor
  de mapas ni base de datos: lo puedes servir desde cualquier sitio, incluso
  Supabase Storage (que ya usas).

**Terminas la fase cuando**: puedes navegar de Bouzas a Teis sin que se congele.

---

## Fase 4 — El terreno (importante en Vigo)

**Objetivo**: que la ciudad deje de estar plana.

Vigo es una ciudad vertical: el desnivel entre el puerto y O Castro, o la subida a
Coia, es parte de la identidad de la ciudad. Sin terreno, tu gemelo digital parece
Valladolid.

- Fuente: **Modelo Digital del Terreno (MDT)** del IGN (Instituto Geográfico
  Nacional), que da la elevación real del suelo.
- MapLibre soporta terreno 3D de forma nativa (`setTerrain`), pero necesita los
  datos en un formato específico de teselas de elevación (terrain-RGB), así que
  hay un paso de conversión.

**Detalle a tener en cuenta**: cuando añades terreno, los edificios hay que
"apoyarlos" sobre él, o flotarán o se hundirán. Se resuelve con la propiedad
`fill-extrusion-base` ajustada a la elevación del suelo en ese punto.

**Terminas la fase cuando**: al girar la cámara desde la ría se ve la ciudad
subiendo por la ladera.

---

## Fase 5 — Filtros interactivos

**Objetivo**: que deje de ser una maqueta y empiece a ser una herramienta.

Aquí está la parte que más se disfruta, y la buena noticia es que **no hace falta
recargar ni recalcular nada**: MapLibre filtra y colorea sobre los datos ya
cargados, al instante.

Filtros a implementar:

- **Por altura**: un deslizador que muestra solo edificios de X a Y plantas.
- **Por año de construcción**: un deslizador temporal. Arrastrarlo y ver aparecer
  la ciudad por épocas es visualmente muy potente — se ve el casco antiguo, luego
  el ensanche, luego el desarrollismo de los 60-70, luego la periferia.
- **Por uso**: residencial / comercial / industrial, cada uno de un color.

Técnicamente son dos mecanismos:
- `setFilter()` → esconde/muestra edificios según una condición.
- `setPaintProperty()` → cambia el color según un atributo.

**Consejo de diseño**: un solo panel lateral con los controles, y que el mapa
reaccione en vivo. Nada de botón "aplicar".

**Terminas la fase cuando**: puedes contestar preguntas como "¿dónde están los
edificios anteriores a 1900?" moviendo un deslizador.

---

## Fase 6 — Indicadores y datos abiertos

**Objetivo**: superponer información de ciudad sobre el modelo.

Ahora que la base es sólida, se le van colgando capas. Por orden de dificultad:

**Datos estáticos** (empieza por aquí):
- Población por sección censal (INE, o el portal de datos de Vigo) → color de los
  edificios por densidad.
- Equipamientos: colegios, centros de salud, instalaciones deportivas
  (`datos.vigo.org` tiene más de 140 conjuntos de datos).

**Datos en tiempo real** (el paso siguiente):
- Meteorología: Open-Meteo o AEMET OpenData, ambas gratuitas y sencillas.
- Tráfico: el portal de Vigo publica datos de tráfico en tiempo real.
- Transporte: paradas y líneas de Vitrasa.

**Arquitectura sugerida** (reutiliza lo que ya sabes hacer):
- **n8n** recoge los datos cada X minutos → los guarda en **PostgreSQL con
  PostGIS** (la extensión que sabe manejar coordenadas).
- **FastAPI** los expone como GeoJSON.
- El frontend los pide y los pinta encima del modelo.

Lo bueno de esta separación: el modelo 3D (que no cambia casi nunca) va por un
lado como archivo estático, y los datos vivos por otro. Ninguno estorba al otro.

---

## Fase 7 — Mejoras opcionales (cuando lo anterior funcione)

Por orden de "impresiona mucho / cuesta mucho":

- **Sombras y análisis solar**: calcular qué edificios reciben sol a cada hora.
  Con las alturas correctas ya lo tienes casi todo; es geometría.
- **LiDAR del PNOA**: alturas medidas de verdad, incluida la forma del tejado
  (pasar de LOD1 a LOD2). Es la mejora de fidelidad definitiva, pero es un
  proyecto en sí mismo: nubes de puntos de varios GB.
- **Zonas inundables**: subir un plano de agua virtual y ver qué se moja.
- **Edificios singulares**: modelar a mano (o traer de otra fuente) los 4-5
  edificios icónicos con detalle real.

---

## Orden de ataque recomendado

Fases 0 → 1 → 2 (con una zona recortada) es un fin de semana y ya tienes algo
enseñable. La fase 5 (filtros) es la que convierte el proyecto en algo que la
gente quiere trastear. El terreno (fase 4) es lo que le da el "wow" en Vigo
específicamente.

La trampa a evitar: intentar hacer la fase 7 antes de la 3. Un modelo precioso que
tarda 40 segundos en cargar no lo abre nadie dos veces.
