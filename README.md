# Análisis automático de partidos de fútbol con herramientas de IA de código abierto

Este repositorio contiene el artículo (en LaTeX) *Análisis automático de partidos de
fútbol con herramientas de inteligencia artificial de código abierto*, junto con sus
figuras y la bibliografía.

## Sobre el artículo

El trabajo presenta un sistema de análisis de retransmisiones de fútbol construido
íntegramente sobre componentes de código abierto y datos públicos. El sistema resuelve,
de forma encadenada, tres tareas:

1. **Detección de entidades**: localización de jugadores, árbitros y balón en cada
   fotograma mediante YOLOv8m.
2. **Clasificación por equipos**: agrupación no supervisada de los jugadores según su
   equipación (DINOv2 + UMAP + K-Means), sin conocer de antemano los colores.
3. **Mapa táctico 2D**: proyección de las posiciones de los jugadores a una vista
   cenital del campo mediante la detección de 57 puntos clave (YOLO-Pose) y una
   homografía calculada con OpenCV.

Para mitigar la escasez de datos anotados se emplea una metodología de **aprendizaje
activo**, etiquetando solo las imágenes más informativas. Como contribución adicional se
publica *Football-Image-Dataset* (FID), un conjunto de imágenes de fútbol etiquetadas
manualmente: https://github.com/skaczylo/Football-Image-Dataset

Más allá del caso concreto, el artículo ilustra cómo la madurez de los modelos
fundacionales y del software libre ha puesto al alcance de cualquier desarrollador tareas
que hace pocos años requerían infraestructuras y conocimientos especializados.

## Publicación

Artículo preparado para **CEV'26: V Congreso Español de Videojuegos** (Madrid, 3 y 4 de
septiembre de 2026): https://secivi.org/cev/

## Autores

- Adrian C. Skaczylo Sawicka — Facultad de Informática, Universidad Complutense de Madrid.
- Antonio A. Sánchez-Ruiz — Facultad de Informática e Instituto de Tecnología del
  Conocimiento, Universidad Complutense de Madrid.

## Compilación

El artículo usa la plantilla `ceurart` (CEUR-WS). Para generar el PDF:

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

## Estructura

- `main.tex` — fuente principal del artículo.
- `bibliography.bib` — referencias bibliográficas.
- `imagenes/`, `figuras/` — figuras del artículo.
- `ceurart.cls`, `elsarticle-num-names.bst` — plantilla y estilo de CEUR-WS.

## Licencia

El contenido se distribuye bajo licencia Creative Commons Attribution 4.0 International
(CC BY 4.0).
