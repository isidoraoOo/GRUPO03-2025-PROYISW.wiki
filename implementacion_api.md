# Implementacion de API´s en el proyecto: 
El siguiente documento describe los servicios implementados en la aplicación: las interfaces web "City Air Quality" y "Mapa Interactivo de Ocurrencias - GBIF". Se abordan las funcionalidades, métodos HTTP, entradas, y salidas para asegurar la comprensión y coherencia de lo desarrollado.


## Servicios

###  Servicio de Consulta de Calidad del Aire por Ciudad
Este servicio permite visualizar la calidad del aire de varias ciudades en una tabla

#### Detalles:
- *Archivo/Componente*: city_list.html
- *Método HTTP*: GET
- *Entradas*:
  - Contexto de Plantilla (Backend): 
    - cities (array de objetos): Cada objeto debe tener las propiedades:
      - name (string): Nombre de la ciudad.
      - air_quality (string): Calidad del aire de la ciudad (por ejemplo, "Buena", "Moderada", etc.).
- *Salidas*:
  - Una tabla HTML que muestra el nombre de cada ciudad y su calidad del aire.
  - Código HTML dinámico renderizado.

---

### Servicio de Mapa Interactivo de Ocurrencias de Especies - GBIF
Este servicio ofrece un mapa interactivo donde los usuarios pueden buscar especies por su nombre científico. Utiliza la API de GBIF para obtener las ocurrencias y visualizarlas en un mapa mediante la librería Leaflet.

#### Detalles:
- *Archivo/Componente*: mapa_interactivo.html
- *Método HTTP*: GET
- *Entradas*:
  - speciesInput (string): Nombre científico de la especie introducido por el usuario.
- *Procesamiento*:
  - La búsqueda se activa al hacer clic en el botón "Buscar", ejecutando una llamada a la API de GBIF.
  - El mapa se limpia de marcadores anteriores y se actualiza con los nuevos resultados.
- *Salidas*:
  - Un mapa interactivo que muestra los marcadores de las ocurrencias encontradas.
  - Información detallada de cada registro (especie, país, fecha) cuando se hace clic en los marcadores.

#### Ejemplo de Interacción:
1. El usuario introduce el nombre de una especie, como "Homo sapiens", y hace clic en "Buscar".
2. El servicio hace una petición GET a https://api.gbif.org/v1/occurrence/search.
3. Se muestran los marcadores en el mapa, centrados en la ubicación de las ocurrencias.

#### Ejemplo de Código de Solicitud:
javascript <br>
fetch(`https://api.gbif.org/v1/occurrence/search?scientificName=Homo+sapiens&limit=20`)


#### Ejemplo de Salida:
- *Marcadores*: Localizaciones en el mapa con información de la especie.
- *Popups de Detalle*:
  html
  <strong>Especie:</strong> Homo sapiens<br>
  <strong>País:</strong> España<br>
  <strong>Fecha:</strong> 2024-01-01

***

### Valor para VIGIFIA 

Las APIs serán útiles para la plataforma en la recuperación de información, ya que optimizarán el acceso a datos relevantes en diversos sectores.

Por un lado, los boletines sobre agricultura, biodiversidad o sostenibilidad se beneficiarían de un contexto geográfico actualizado al incluir la distribución de especies importantes, lo que apoyará el análisis de información relacionada con cultivos, control de plantas invasoras o biocontrol. En cuanto a tecnología verde y conservación, la información de la API sobre la ocurrencia de determinadas especies ayudará a evaluar cómo tecnologías o patentes orientadas a la preservación de especies pueden impactar diferentes regiones, identificando áreas de interés o riesgo ambiental relevantes para FIA.

Además, al centralizar la obtención de información desde varias fuentes, incluyendo una API de información climática, VIGIFIA reducirá el tiempo y esfuerzo necesarios para consultar cada fuente por separado, alineándose con el objetivo de optimizar y agilizar el proceso de preparación de información para los boletines.
