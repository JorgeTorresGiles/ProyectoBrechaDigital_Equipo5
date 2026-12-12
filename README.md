# Brecha digital en las instituciones educativas del Perú

Proyecto integrador de Fundamentos de Ciencia de Datos – UPRIT (2026-II). Grupo 5. Avance de las entregas 1 y 2.

## Integrantes

- Monica Karin Mitma Ramirez
- Jesus Martin Espejo Cuellar
- Jorge Antonio Torres Giles

## Descripción

El proyecto analiza el acceso a internet en los servicios educativos de primaria y secundaria del Perú y las diferencias entre zonas urbanas y rurales, utilizando datos del Censo Educativo 2025 del MINEDU.

## Archivos

- `reports/E1_Propuesta_Equipo5.pdf`: propuesta del proyecto.
- `notebooks/E2_Limpieza_Equipo5.ipynb`: carga, diagnóstico, limpieza e integración de datos.
- `data/processed/datos_limpios.csv`: conjunto de datos integrado.
- `data/processed/bitacora_limpieza.csv`: registro de decisiones de limpieza.

## Fuentes de datos

- [Padrón de servicios educativos 2025 (MINEDU)](https://escale.minedu.gob.pe/documents/10156/10632985/00_Padron.zip)
- [Censo de locales educativos 2025 (MINEDU)](https://escale.minedu.gob.pe/documents/10156/10632985/51_Loc_lineal_1.zip)

Las fuentes son de acceso público; no se ha localizado una licencia explícita de estos dos archivos. No se publican los ZIP originales con campos personales.

## Ejecución

1. Abrir `E2_Limpieza_Equipo5.ipynb` en Google Colab.
2. Descargar los dos ZIP de las fuentes oficiales y subirlos al panel de archivos de Colab, sin descomprimirlos.
3. Seleccionar **Entorno de ejecución > Reiniciar y ejecutar todo**.
4. Revisar los resultados y descargar `datos_limpios.csv` y `bitacora_limpieza.csv` de `data/processed/`.

El dataset integrado contiene 54 038 filas y 22 columnas, con 97,02 % de coincidencia entre las fuentes.

## Uso de IA

Se utilizó IA para la identificación de fuentes, estructura y corrección de errores de ejecución del código.
