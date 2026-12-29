# 🌐 Ojo de Dios (God's Eye View)

\<p align="center">   \<strong>Una ventana interactiva para explorar nuestro planeta en tiempo real.\</strong>   \<br />   Visualiza satélites, aeronaves, embarcaciones, fenómenos naturales, cámaras públicas e infraestructura desde un globo terráqueo 3D. \</p>

\<p align="center">   \<a href="[https://github.com/isairey/OjodeDios](https://github.com/isairey/OjodeDios)">     \<img src="[https://img.shields.io/badge/Repositorio-GitHub-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/Repositorio-GitHub-181717?style=for-the-badge\&logo=github)" alt="GitHub" />   \</a>   \<a href="[https://github.com/isairey/OjodeDios/blob/main/LICENSE](https://github.com/isairey/OjodeDios/blob/main/LICENSE)">     \<img src="[https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge](https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge)" alt="Licencia MIT" />   \</a>   \<a href="[https://vuejs.org/](https://vuejs.org/)">     \<img src="[https://img.shields.io/badge/Vue.js-3-42b883?style=for-the-badge&logo=vuedotjs&logoColor=white](https://img.shields.io/badge/Vue.js-3-42b883?style=for-the-badge\&logo=vuedotjs\&logoColor=white)" alt="Vue 3" />   \</a>   \<a href="[https://vite.dev/](https://vite.dev/)">     \<img src="[https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)" alt="Vite" />   \</a>   \<a href="[https://cesium.com/](https://cesium.com/)">     \<img src="[https://img.shields.io/badge/CesiumJS-3D_Globe-6CADDF?style=for-the-badge](https://img.shields.io/badge/CesiumJS-3D_Globe-6CADDF?style=for-the-badge)" alt="CesiumJS" />   \</a> \</p>

---

## 🌍 ¿Qué es Ojo de Dios?

**Ojo de Dios** es una aplicación de visualización geoespacial que integra información pública de diferentes fuentes en un globo terráqueo tridimensional e interactivo.

Su objetivo es reunir múltiples señales del mundo real en un solo entorno visual, permitiendo explorar acontecimientos, infraestructura, transporte, condiciones meteorológicas y objetos en movimiento.

Desde una aeronave hasta un satélite, una embarcación o una cámara pública, puedes seleccionar elementos del mapa para consultar su información y seguir sus movimientos.

La aplicación funciona localmente desde el navegador y ofrece una arquitectura modular que permite incorporar nuevas fuentes de datos y funcionalidades.

> Una experiencia inspirada en los centros de monitoreo geoespacial, construida con tecnologías abiertas y fuentes de información públicas.

## ✨ Características principales

### 🌐 Globo terráqueo 3D

- Visualización interactiva del planeta.
- Imágenes satelitales y mapas geográficos.
- Ciudades y terrenos tridimensionales.
- Navegación, inclinación y orientación del globo.
- Búsqueda por coordenadas, ciudades y lugares.
- Enlaces para compartir escenas y ubicaciones.

### ✈️ Seguimiento de aeronaves

- Visualización de vuelos en tiempo real.
- Información y telemetría de aeronaves.
- Seguimiento de aeronaves militares.
- Trayectorias y rastros de movimiento.
- Vista de cabina para explorar vuelos seleccionados.
- Detección visual de objetos en pantalla.

### 🛰️ Satélites y exploración espacial

- Seguimiento de satélites en órbita.
- Visualización de estaciones espaciales.
- Clasificación de satélites por categorías.
- Órbitas y trayectorias.
- Información de lanzamientos y misiones espaciales.

### 🚢 Transporte y movilidad

- Seguimiento de embarcaciones.
- Transporte público y vehículos.
- Autobuses, tranvías, trenes y ferris.
- Disponibilidad de bicicletas compartidas.
- Visualización de tráfico y congestión.
- Cálculo de rutas para vehículos, peatones y bicicletas.

### 🌦️ Clima y fenómenos naturales

- Pronósticos de viento.
- Radar de lluvia.
- Imágenes satelitales de nubes.
- Detección de actividad eléctrica.
- Seguimiento de ciclones y tormentas.
- Información de terremotos.
- Incendios forestales.
- Calidad del aire.

### 📹 Cámaras y observación urbana

- Ubicaciones de cámaras públicas.
- Visualización de cámaras de tráfico compatibles.
- Fotografías a nivel de calle.
- Integración con Mapillary, Google Street View, KartaView y Panoramax.
- Representación geográfica de cámaras y áreas de cobertura.

### 📻 Radio y audio

- Exploración de estaciones de radio por ubicación.
- Sintonizador interactivo.
- Visualización de emisoras en el globo.

### 🤖 Inteligencia artificial y control por voz

- Interacción mediante lenguaje natural.
- Consultas sobre elementos visibles en el mapa.
- Navegación por comandos de voz.
- Activación y configuración de capas.
- Análisis de información geográfica.
- Anotaciones y trazado de elementos sobre el mapa.

### 🎨 Visualización avanzada

- Estilos FLIR y visión térmica.
- Visión nocturna (NVG).
- Efectos CRT.
- Interfaz HUD de inspiración táctica.
- Modelos 3D de vehículos y aeronaves.
- Herramientas para crear escenas y recorridos cinematográficos.

---

## 🧰 Tecnologías utilizadas

| Tecnología          | Función                                     |
| ------------------- | ------------------------------------------- |
| Vue 3               | Interfaz de usuario                         |
| Pinia               | Gestión del estado                          |
| CesiumJS            | Globo terráqueo y visualización geoespacial |
| Vite                | Servidor de desarrollo y compilación        |
| JavaScript          | Lógica de la aplicación                     |
| Node.js             | Entorno de ejecución                        |
| OpenAI Realtime API | Interacción por voz mediante IA             |
| Docker              | Ejecución mediante contenedores             |

## ⚡ Instalación rápida

Puedes ejecutar el proyecto mediante diferentes métodos.

### Requisitos previos

- Node.js 24.x.
- npm.
- Git.

### 1. Clonar el repositorio

```bash
git clone https://github.com/isairey/OjodeDios.git
```

### 2. Entrar al proyecto

```bash
cd OjodeDios
```

### 3. Instalar dependencias

```bash
npm ci
```

### 4. Comprobar la configuración

```bash
npm run doctor
```

### 5. Iniciar el servidor

```bash
npm run dev
```

### 6. Abrir la aplicación

Visita:

```text
http://localhost:4173
```

¡Listo! Ya puedes explorar el globo terráqueo y sus diferentes capas de información.

---

## 🐳 Ejecución con Docker

También puedes ejecutar la aplicación sin instalar Node.js directamente en tu equipo.

```bash
git clone https://github.com/isairey/OjodeDios.git
cd OjodeDios
docker compose up
```

Abre:

```text
http://localhost:4173
```

Para detener los contenedores:

```bash
docker compose down
```

Los datos locales se conservan en el directorio del proyecto, incluyendo:

- `.env`: configuración y credenciales locales.
- `.gev-cache/`: caché de mapas y datos geográficos.
- `.gev-logs/`: registros de ejecución.

Para reconstruir el entorno cuando cambien las dependencias:

```bash
docker compose down -v
docker compose up --build
```

> Algunas funciones, como el servidor MCP local y la autenticación de voz mediante OAuth de ChatGPT, no están disponibles en la ejecución con Docker.

---

## ☁️ Ejecución mediante GitHub Codespaces

Puedes utilizar GitHub Codespaces para trabajar con el proyecto desde un entorno en la nube.

1. Abre tu repositorio en GitHub.
2. Selecciona **Code**.
3. Entra en la pestaña **Codespaces**.
4. Selecciona **Create codespace on main**.
5. Ejecuta los siguientes comandos en la terminal:

```bash
nvm install 24 && nvm use 24
npm ci
npm run doctor
GEV_ALLOWED_HOSTS="$CODESPACE_NAME-4173.$GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN" npm run dev
```

6. Abre la pestaña **Ports**.
7. Localiza el puerto `4173` y abre la aplicación desde el navegador.

**Importante:** mantén el puerto privado. Un Codespace puede ser accesible desde Internet y exponer una instancia que utiliza tus credenciales configuradas.

---

## 🔑 Configuración de API y proveedores

La aplicación puede ejecutarse sin configurar credenciales adicionales. Sin embargo, algunas integraciones requieren claves o tokens para habilitar funcionalidades avanzadas.

La configuración se realiza desde el panel **POWER UP → Provider Settings** dentro de la aplicación.

| Proveedor        | Funcionalidad                               | Configuración                                |
| ---------------- | ------------------------------------------- | -------------------------------------------- |
| Cesium ion       | Terreno y ciudades 3D                       | Token gratuito sujeto a condiciones y cuotas |
| Google Maps      | Mapas 3D, búsqueda de lugares y Street View | API Key con facturación                      |
| OpenAI           | Asistente y control por voz                 | API Key                                      |
| NASA FIRMS       | Detección de incendios                      | API Key gratuita                             |
| TomTom           | Información de tráfico                      | API Key                                      |
| Mapillary        | Fotografías a nivel de calle                | Client Token                                 |
| World News API   | Noticias locales                            | API Key                                      |
| Liveuamap        | Información geográfica de conflictos        | API de pago                                  |
| OpenSky          | Créditos adicionales de consulta de vuelos  | Credenciales opcionales                      |
| Launch Library 2 | Mayor límite de consultas de lanzamientos   | Token opcional                               |
| AISStream        | Información de embarcaciones                | Clave existente                              |

Las condiciones, cuotas y precios dependen de cada proveedor.

### Configuración mediante `.env`

También puedes configurar las credenciales manualmente.

Crea un archivo `.env` en la raíz del proyecto tomando como referencia `.env.example`.

Ejemplo:

```env
OPENAI_API_KEY=
GOOGLE_MAPS_API_KEY=
CESIUM_ION_TOKEN=
NASA_FIRMS_API_KEY=
TOMTOM_API_KEY=
MAPILLARY_CLIENT_TOKEN=
WORLDNEWSAPI_API_KEY=
AISSTREAM_API_KEY=
```

Utiliza únicamente las variables que correspondan a los proveedores que deseas habilitar.

**Seguridad:**

- No compartas tus claves privadas.
- No publiques el archivo `.env`.
- No subas credenciales al repositorio.
- Restringe las claves de Google Maps y Cesium desde sus respectivos proveedores.
- Configura límites de uso y alertas de facturación cuando corresponda.

---

## 🎙️ Interacción mediante inteligencia artificial

Ojo de Dios incorpora un sistema de interacción que permite consultar y controlar el entorno geográfico utilizando lenguaje natural.

Algunos ejemplos de comandos:

```text
Llévame a Tokio.

Muéstrame los aviones que están sobre Texas.

Activa la capa de satélites.

Encuentra el aeropuerto más cercano.

Cambia a visión nocturna.

Sigue esa aeronave.

Dibuja una ruta entre dos ubicaciones.

Muéstrame los incendios activos.

¿Cuándo pasará la Estación Espacial Internacional?
```

El asistente utiliza el contexto de la escena para interpretar las consultas y ejecutar acciones compatibles con las herramientas disponibles.

La interacción por voz requiere configurar un proveedor de IA compatible.

---

## 🗺️ Fuentes de información y capas geográficas

El proyecto integra múltiples fuentes de información públicas y servicios externos.

| Categoría           | Fuentes principales                           |
| ------------------- | --------------------------------------------- |
| Vuelos              | OpenSky, adsb.lol                             |
| Satélites           | CelesTrak                                     |
| Terremotos          | USGS                                          |
| Incendios           | NASA FIRMS, WFIGS                             |
| Clima               | NOAA, ECMWF                                   |
| Tráfico             | OpenStreetMap, TomTom                         |
| Transporte público  | GTFS y GTFS-Realtime                          |
| Bicicletas          | GBFS                                          |
| Cámaras             | APIs públicas de diferentes ciudades          |
| Fotografías urbanas | Mapillary, KartaView, Panoramax               |
| Radio               | Radio Browser                                 |
| Noticias            | GDELT, World News API, Liveuamap              |
| Misiones espaciales | Launch Library 2                              |
| Infraestructura     | OpenStreetMap y conjuntos de datos integrados |

La disponibilidad depende de cada proveedor, su cobertura geográfica, sus condiciones de acceso y sus límites de consulta.

### Niveles de configuración

- 🟢 **Sin clave:** fuentes que pueden utilizarse directamente.
- 🟡 **Clave gratuita:** requieren registro y pueden tener límites.
- 🔴 **Servicio de pago:** necesitan una suscripción o facturación habilitada.

No todas las capas ofrecen información en tiempo real. Algunos datos pueden estar retrasados, estimados o incompletos.

---

## 🏗️ Estructura del proyecto

La aplicación utiliza una arquitectura modular que separa la interfaz, las capas geográficas, la gestión de datos y los servicios.

```text
OjodeDios/
├── .agents/
├── .github/
├── build/
├── changelog.d/
├── config/
├── dev/
├── docs/
├── pinokio/
├── public/
├── scripts/
├── server/
├── src/
│   ├── ui/
│   ├── voice/
│   ├── layers/
│   ├── data/
│   │   └── local_data/
│   ├── scenes/
│   ├── hud.js
│   ├── keySetup.js
│   └── mapStackController.js
├── tools/
├── .env.example
├── Dockerfile
├── compose.yaml
├── index.html
├── package.json
├── style.css
├── vite.config.js
├── LICENSE
├── README.md
└── SECURITY.md
```

### Componentes principales

- `src/ui/`: vistas, componentes, controladores y estilos.
- `src/voice/`: integración de voz y herramientas de IA.
- `src/layers/`: módulos de visualización geográfica.
- `src/data/`: obtención, procesamiento y administración de datos.
- `src/scenes/`: creación y administración de escenas.
- `server/`: servicios y funcionalidades del servidor.
- `scripts/`: automatización, desarrollo y herramientas auxiliares.
- `docs/`: documentación técnica.

---

## 🧪 Comandos disponibles

| Comando             | Descripción                             |
| ------------------- | --------------------------------------- |
| `npm ci`            | Instala las dependencias del proyecto   |
| `npm run dev`       | Inicia el servidor de desarrollo        |
| `npm run build`     | Genera la compilación de producción     |
| `npm run doctor`    | Comprueba el entorno y la configuración |
| `npm test`          | Ejecuta las pruebas                     |
| `docker compose up` | Inicia el entorno con Docker            |

---

## 🔒 Seguridad y uso responsable

Ojo de Dios utiliza fuentes públicas y servicios de terceros para representar información geográfica.

El proyecto está orientado a la exploración, visualización y aprendizaje. No está diseñado para:

- Identificar personas por nombre.
- Reconocimiento facial.
- Seguimiento individual de personas.
- Acceder a información privada.
- Sustituir sistemas profesionales de navegación o vigilancia.

Las credenciales privadas se gestionan desde el servidor y no deben exponerse directamente al navegador.

Consulta la documentación de seguridad antes de compartir una instancia con otros usuarios.

📄 [Política de seguridad](SECURITY.md)

---

## ⚠️ Aviso importante

La información presentada puede estar retrasada, incompleta, modelada, estimada o contener errores.

Esta aplicación es una herramienta experimental de visualización y exploración de datos. No debe utilizarse como fuente única para:

- Navegación aérea o marítima.
- Respuesta ante emergencias.
- Decisiones médicas.
- Decisiones financieras.
- Operaciones críticas de seguridad.

Verifica siempre la información importante mediante fuentes oficiales y autorizadas.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas.

Puedes colaborar mediante:

1. Reporte de errores.
2. Propuestas de nuevas funcionalidades.
3. Integración de fuentes de datos.
4. Mejoras en la interfaz.
5. Optimización del rendimiento.
6. Correcciones y mejoras de documentación.

Para contribuir:

1. Realiza un fork del repositorio.
2. Crea una rama para tus cambios.
3. Implementa y prueba tus modificaciones.
4. Envía un Pull Request.

Consulta las instrucciones de contribución:

[CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.

Consulta el archivo [LICENSE](LICENSE) para conocer los términos de uso, modificación y distribución.

Ten en cuenta que las fuentes de datos, servicios externos, imágenes y conjuntos de datos integrados pueden estar sujetos a licencias y condiciones independientes.

---

## 🔗 Enlaces

- **Repositorio:** [https://github.com/isairey/OjodeDios](https://github.com/isairey/OjodeDios)
- **Proyecto original:** [https://github.com/bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)
- **Sitio oficial:** [https://godseyeview.ai](https://godseyeview.ai)
- **Documentación:** [https://godseyeview.ai/guide](https://godseyeview.ai/guide)
- **Seguridad:** [SECURITY.md](SECURITY.md)
- **Licencia:** [LICENSE](LICENSE)

---

\<p align="center">
&#x20; \<strong>🌐 Ojo de Dios — No hay lugar que quede fuera de nuestra vista.\</strong>
&#x20; \<br />
&#x20; \<sub>Un proyecto de exploración geoespacial basado en tecnologías abiertas y datos públicos.\</sub>
\</p>
