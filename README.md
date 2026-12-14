# Distrito Coatza · visor del diagnóstico territorial

Visor del diagnóstico territorial de Distrito Coatza (análisis: Distrito Geo). Versión de revisión: las cifras pueden ajustarse.

En línea: https://distrito-geo.github.io/demo-distrito-coatza/

Tres escalas: municipio de Coatzacoalcos, polígono Distrito Coatza y polígono de acción. Población en 3D de todo el municipio
y panel de capas con casillas: hoteles, restaurantes y bares, cultura, accesos al agua, terminales y vías, mercados y monumentos,
Polos del Corredor Interoceánico y límites.

Capas, manzana por manzana: población, vivienda deshabitada, cambio 2010–2020, marginación urbana (CONAPO),
comercio y servicios (DENUE), innovación y Polos del Corredor Interoceánico, servicios a 15 minutos a pie, parques,
calor de superficie (Landsat), susceptibilidad a inundación (HAND) y el índice de zonas de oportunidad con sus cinco subíndices.
Debajo del mapa: cinco ideas clave y la seguridad municipal (SESNSP).

Enlace directo a una capa: `index.html#cal`, `#inu`, `#opo`, etc.

Ver en local:

```
python -m http.server 8770
```

y abrir http://localhost:8770

## Mapas base

- **Satélite**: World Imagery de Esri. **Nombres de calles**: Reference/World_Transportation de Esri.
- Mientras `ESRI_KEY` esté vacía, los botones de satélite y nombres de calles solo aparecen en local (localhost); en línea el visor usa solo el fondo oscuro.
- Ambos usan la constante `ESRI_KEY` al inicio del `<script>` de `index.html`: una clave de ArcGIS Location Platform (plan gratis, uso comercial permitido). Sin clave se usa el servicio público de Esri, que es solo para pruebas locales.
- La clave queda visible en el navegador: en el panel de ArcGIS, restringirla a los dominios donde se publique el visor.
- La atribución aparece abajo al centro cuando una de las dos capas está encendida.
