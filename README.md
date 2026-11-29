<p align="center">
  <img src=".github/assets/banner.jpg" alt="FUT.AI · Del video del partido a métricas por jugador" width="100%">
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=g3zd_ceGbEU"><img alt="Ver el video" src="https://img.shields.io/badge/video-ver_en_YouTube-c4302b?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://futai-diagramas.netlify.app"><img alt="Diagramas en vivo" src="https://img.shields.io/badge/diagramas-en_vivo-2e6b1f?style=for-the-badge&logo=netlify&logoColor=white"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-FastAPI-1a0e08?style=for-the-badge&logo=python&logoColor=8dc63f">
  <img alt="Visión por computador" src="https://img.shields.io/badge/YOLO-ByteTrack-1a0e08?style=for-the-badge&logo=opencv&logoColor=8dc63f">
  <img alt="Capstone" src="https://img.shields.io/badge/Capstone-APT122_Duoc_UC-4f9a2b?style=for-the-badge">
</p>

---

## Qué es FUT.AI

**FUT.AI** convierte el video de la cámara táctica de un partido de fútbol en métricas por **equipo, línea y jugador**, sin chalecos GPS ni cámaras propietarias. Está pensada para cuerpos técnicos de clubes formativos, regionales y de segunda división, que graban sus partidos pero no tienen cómo convertir ese video en datos.

- **Motor de visión:** detecta jugadores, árbitros y balón con YOLO, los sigue con ByteTrack y calibra la cancha con 32 puntos y una homografía para medir en metros.
- **Identidad:** separa los equipos por color de camiseta y asigna los 11 jugadores con nombre a partir de la ficha del partido.
- **Métricas:** distancia, velocidad máxima, sprints, zonas de intensidad, mapas de calor, posesión, pases, pérdidas, recuperaciones y tiros.
- **Plataforma web:** cada club tiene su espacio privado con sus colores, historial y dashboard; el registro incluye pago de prueba con Transbank Webpay Plus.

> **Diagramas interactivos, con recorrido guiado:** **[futai-diagramas.netlify.app](https://futai-diagramas.netlify.app)**

## Video de presentación

<p align="center">
  <a href="https://www.youtube.com/watch?v=g3zd_ceGbEU">
    <img src="https://img.youtube.com/vi/g3zd_ceGbEU/maxresdefault.jpg" alt="Ver el video de presentación de FUT.AI en YouTube" width="100%">
  </a>
  <br>
  <sub>▶ Clic en la imagen para ver el recorrido de FUT.AI en YouTube</sub>
</p>

## Cómo funciona

<p align="center"><img src=".github/assets/pipeline.png" alt="Motor de FUT.AI: del video a las métricas" width="100%"></p>

## Arquitectura

<p align="center"><img src=".github/assets/arquitectura.png" alt="Arquitectura de FUT.AI" width="100%"></p>

Tres piezas en un mismo computador: una **página web** sin compilación, un **servidor** en Python con FastAPI y el **motor de visión**, que el servidor lanza como proceso aparte (un análisis a la vez). Los datos se guardan en archivos JSON y CSV.

**Próximo paso:** la migración del proyecto a Azure, en la que trabaja Héctor Arriagada.

## Código fuente

El código del producto no está en este repositorio: el proyecto completo pesa cerca de 15 GB (videos de partidos, análisis generados, entorno de Python y pesos de los modelos) y GitHub solo acepta archivos de hasta 100 MB. El código fuente está en **[Google Drive](https://drive.google.com/drive/folders/1K-TxUYaVlZUUb87NbkhHmxeFMy5ESKp3?usp=drive_link)**, con:

- `motor/`, `servidor/` y `web/`: el código real de la plataforma.
- `Dockerfile`, `docker-compose.yml` y `.env.example`: cómo levantar el sistema con `docker compose up --build`.
- `tests/`: 33 pruebas automatizadas (unitarias, de integración, de seguridad y de rendimiento).
- `README.md`: qué incluye, qué se dejó fuera (videos, cuentas y pesos de los modelos) y cómo ejecutarlo.

## Resultados medidos

<p align="center"><img src=".github/assets/resultados.png" alt="Resultados medidos del motor" width="100%"></p>

Validado contra **SoccerTrack v2**, un dataset con posiciones reales de cada jugador: error de posición de **0,88 m** (mediana) y separación de equipos de **85,5 %**. La identidad exacta de cada jugador llega a **74 %** y sigue en mejora; los pases y los tiros todavía no son confiables, y lo declaramos así.

## Modelo de negocio

<p align="center"><img src=".github/assets/modelo-negocio.png" alt="Business Model Canvas de FUT.AI" width="100%"></p>

Tres planes de suscripción mensual, en dólares y sin impuestos: **Filiales US$300** (categoría juvenil), **Primera US$1.350** (primer equipo) y **Club completo US$2.550** (primer equipo y 4 categorías juveniles). La plataforma los cobra en línea con Webpay Plus, por el equivalente en pesos.

## Tecnologías

| Área | Tecnologías |
|---|---|
| Visión por computador | Ultralytics YOLO, Supervision (ByteTrack), OpenCV, PyTorch (MPS / CUDA / CPU) |
| Datos | NumPy, pandas, SciPy, scikit-learn · archivos JSON y CSV |
| Servidor | Python, FastAPI, Uvicorn |
| Web | HTML, CSS y JavaScript sin compilación |
| Pagos | Transbank Webpay Plus (ambiente de integración) |
| Diagramas | Archify |

## Estructura del repositorio

Las carpetas siguen la pauta de evidencias de la asignatura.

| Carpeta | Contenido |
|---|---|
| [`Fase 1`](Fase%201) | Definición del proyecto: evidencias individuales (1.1, 1.2, 1.3) y grupales (presentación, 1.4, 1.5, mockups). |
| [`Fase 2`](Fase%202) | Desarrollo: diarios 2.1, guías 2.4 y 2.6 y entregables ágiles, actualizados para que coincidan con lo que realmente se construyó, con diagramas nuevos. |
| [`Fase 3`](Fase%203) | Cierre: diarios de reflexión 3.1 y presentación final. |

### Por qué se actualizó la Fase 2

La primera versión de la Fase 2 describía un pipeline en Google Cloud (Cloud Run, Cloud SQL, Docker). Renato Palma lo probó con otro modelo y se descartó, porque el motor desarrollado en local dio mejores resultados. La versión actual describe el producto que se entrega.

## Equipo

| Integrante | Rol | Aporte |
|---|---|---|
| **Sebastián López** | Líder técnico y desarrollador principal | Arquitectura de la solución, motor de visión, servidor FastAPI, plataforma web, validación con SoccerTrack v2 y video de presentación |
| **Héctor Arriagada** | Motor de visión e infraestructura | Seguimiento e identidad de los jugadores (ByteTrack, unión de fragmentos y asignación de los 11 jugadores con nombre), investigación de modelos y migración del proyecto a Azure, en curso |
| **Renato Palma** | Investigación y nube | Investigación de modelos y alternativas junto a Héctor, y prueba del pipeline en Google Cloud que permitió compararlo con el motor local |
| **Cristóbal Sepúlveda** | Calidad de entregables | Documentación de los procesos del equipo y revisión de que cada evidencia estuviera completa y con el formato de la pauta |

**Metodología:** Scrum hasta el 18 de octubre de 2026 y luego Kanban, con minutas de las decisiones.

<p align="center"><sub>Capstone APT122 · Ingeniería en Informática · Duoc UC · 2026</sub></p>
