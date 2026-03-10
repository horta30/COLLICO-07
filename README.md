# COLLICO 06 — Mapa Oficial Parque Collico

Versión optimizada del mapa interactivo de Parque Collico para navegación territorial, activación vía QR y uso en terreno.

## Mejoras incorporadas

- Header actualizado para producción: **Mapa Oficial Parque Collico**
- Botón **Ver parque completo**
- Control de **GPS / geolocalización** en tiempo real
- **Resaltado de sendero seleccionado**
- Popups más simples y enfocados en uso real
- Soporte para parámetros URL:
  - `?trail=<trail_id>`
  - `?zone=<zone_id>`
  - `?poi=<poi_id>`
- Etiquetas visuales para zonas y POIs
- Base preparada para conexión con QR físicos en accesos, tótems y senderos

## Estructura

```text
COLLICO 05/
├── index.html
└── data/parks/collico-valdivia/
    ├── trails.geojson
    ├── poi.geojson
    └── zones.geojson
```

## Ejemplos de uso con QR

```text
.../index.html?trail=cascada
.../index.html?zone=parking_01
.../index.html?poi=plano_predio_con_rutas
```

## Siguiente fase sugerida

- Integrar shell / landing con opt-in y aceptación legal
- Agregar analítica de accesos por QR
- Conectar reportes comunitarios
