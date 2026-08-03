# Clasificación NDVI - Sentinel-2

Cálculo del índice de vegetación NDVI sobre la zona de O Barco de
Valdeorras, a partir de una escena Sentinel-2 L2A (01/08/2026).

## Qué hace
- Lee las bandas B04 (rojo) y B08 (infrarrojo cercano) con rasterio
- Calcula NDVI = (NIR - Rojo) / (NIR + Rojo)
- Visualiza el resultado con matplotlib

## Librerías usadas
rasterio, numpy, matplotlib

## Resultado


![NDVI](ndvi_resultado.png)



## Cómo ejecutar
Abrir `ndvi_analisis.ipynb` en Jupyter y ejecutar las celdas en orden.
Requiere las bandas B04 y B08 de Sentinel-2 en la misma carpeta.
