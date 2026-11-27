# Mapa congreso campesino

Mapa interactivo de organizaciones campesinas y de pueblos originarios, georreferenciadas a partir de un listado por localidad/departamento y provincia.

## Contenido

- `index.html`: el mapa (Leaflet + fondo Argenmap del IGN). Es un único archivo; los datos van incluidos adentro.
- `data/comunidades_georreferenciadas.geojson`: capa de puntos (EPSG:4326), una entidad por fila del listado.
- `data/Listado_organizaciones_georreferenciado.xlsx`: listado con lugar asignado, coordenadas, precisión y notas.

## Publicación

Con GitHub Pages: *Settings → Pages → Deploy from a branch → main / (root)*.

## Sobre las coordenadas

Las localidades se ubicaron en su casco urbano aproximado y se verificó que cada punto cae dentro del municipio o departamento correspondiente según las capas del IGN. Las filas sin localidad, las regiones ("Impenetrable") y los departamentos están marcados como ubicación no puntual; ver la columna `precision` y `nota`.

Fondo cartográfico: Argenmap, Instituto Geográfico Nacional. Límites: IGN.
