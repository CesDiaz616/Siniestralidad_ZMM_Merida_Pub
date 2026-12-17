# Geoportal de Siniestralidad Vial — Zona Metropolitana de Mérida (ZMM)

> **Geoportal interactivo en vivo:** [Abrir Geoportal de Siniestralidad Vial ZMM](https://siniestralidad-zmm-merida.vercel.app)

Proyecto de análisis espacial, modelado de riesgo vial, automatización de fichas técnicas y publicación web enfocado en la seguridad vial de la **Zona Metropolitana de Mérida, Yucatán**.

---

## 1. Objetivo y Alcance Territorial

Facilitar la consulta pública, territorial y estadística de los siniestros de tránsito ocurridos en la ZMM, integrando datos oficiales georreferenciados en un visor web interactivo y en **865 reportes técnicos individuales en formato PDF** (uno por cada colonia o asentamiento humano).

- **Cobertura territorial:** 9 municipios de la ZMM (Acanceh, Conkal, Kanasín, Mérida, Progreso, Samahil, Tecoh, Timucuy y Umán).
- **Unidades territoriales evaluadas:** 865 polígonos de colonias y asentamientos humanos.
- **Eventos analizados:** 3,675 siniestros viales georreferenciados (año 2024).
- **Red vial analizada:** 63,183 segmentos viales sin duplicación geométrica.

---

## 2. Fuentes de Información Oficial

| Insumo | Fuente | Descripción |
|---|---|---|
| **Siniestros viales** | INEGI (2024) — *Accidentes de Tránsito Terrestre en Zonas Urbanas y Suburbanas (ATUS)* | Base puntual georreferenciada con severidad, víctimas, vehículos involucrados, causa probable y horario. |
| **Asentamientos / Colonias** | INEGI (2025) — *Delimitación de Colonias y Asentamientos Humanos (DCAH)* | 865 polígonos con población total, densidad habitacional y superficie. |
| **Red Vial** | INEGI (2025) — *Red Nacional de Caminos (RNC)* | 63,183 tramos viales con jerarquía vial, tipo de vialidad y características físicas. |

*(Todos los procesos de medición espacial se ejecutaron en proyección métrica **EPSG:32616 — WGS 84 / UTM Zona 16N** y se estandarizaron a **EPSG:4326** para su publicación web).*

---

## 3. Sustento Metodológico de los Insumos Cartográficos

### 3.1. Índice de Siniestralidad Ponderado por Colonia (`IND_CORR` y `CAT_CORR`)

En la base original ATUS, la columna de severidad (`CLASE`) utiliza códigos ordinales donde `1 = Fatal`, `2 = No Fatal` y `3 = Solo Daños`. Sumar directamente estos códigos invertía la gravedad real del siniestro (otorgando mayor peso numérico a daños materiales que a fallecimientos).

Para corregir esta distorsión metodológica, se diseñó un **índice ponderado por severidad normalizado por superficie**:

1. **Ponderación directa por severidad (`PESO_SEV`):**
   - Accidente **Fatal** → peso **3**
   - Accidente **No Fatal** → peso **2**
   - Accidente **Solo Daños** → peso **1**
2. **Suma ponderada territorial (`CLASE_POND`):**
   $$\text{CLASE\_POND} = (3 \times N_{\text{Fatal}}) + (2 \times N_{\text{No Fatal}}) + (1 \times N_{\text{Solo Daños}})$$
3. **Índice de densidad de riesgo (`IND_CORR`):**
   $$\text{IND\_CORR} = \frac{\text{CLASE\_POND}}{\text{Superficie (km}^2\text{)}}$$
   *(Calculado con la superficie exacta en hectáreas dividida entre 100 para evitar sesgos por redondeo).*
4. **Categorización mediante Rupturas Naturales de Jenks (`CAT_CORR`):**
   - Polígonos sin accidentes registrados: **`SIN RIESGO`** (381 asentamientos).
   - Polígonos con incidencia positiva (484 asentamientos): clasificados en 5 niveles (**`MUY BAJO`**, **`BAJO`**, **`MODERADO`**, **`ALTO`** y **`MUY ALTO`**) optimizando la varianza intra-clase con el método de Jenks.

---

### 3.2. Riesgo Vial y Severidad en la Red de Calles (`RIESGO_VIA`)

Para trasladar la siniestralidad puntual a la red vial sin generar segmentos duplicados ni alterar la topología original de los 63,183 tramos:

1. **Asignación espacial 1:1:** cada uno de los 3,675 siniestros se vinculó al tramo vial más cercano en UTM 16N, agregando los conteos por severidad y asignando la clase máxima registrada bajo prioridad estricta (`FATAL > NO FATAL > SOLO DAÑOS > SIN ACCIDENTES`).
2. **Aglomeración espacial (KDE):** se calculó una superficie de densidad kernel (radio de búsqueda de **200 m**, celda de **25 m**, kernel cuártico) para capturar la concentración territorial de choques en intersecciones y corredores.
3. **Clasificación de riesgo por tramo:** se extrajo la densidad media a lo largo de cada segmento vial y se clasificó mediante cortes naturales de Jenks en **`SIN RIESGO`**, **`BAJO`**, **`MODERADO`** y **`ALTO`**.

---

## 4. Dashboard Estadístico y Atlas de Reportes PDF (865 Fichas)

Para acercar los resultados a la ciudadanía y a la toma de decisiones locales, se diseñó un **Atlas temático en QGIS** que genera automáticamente **865 reportes individuales en formato PDF**, identificados de forma unívoca mediante su clave geoestadística (`cvegeo`) para evitar colisiones entre asentamientos homónimos.

Cada reporte PDF integra:
- Mapa de localización del asentamiento con red vial y puntos de siniestralidad.
- Diagnóstico de nivel de riesgo (`CAT_CORR`), índice ponderado (`IND_CORR`) y riesgo vial predominante.
- Indicadores sociodemográficos (población total, densidad habitacional y superficie en hectáreas).
- Desglose gráfico de **víctimas involucradas** (conductores, pasajeros, peatones, ciclistas) y **tipos de vehículos** participantes.
- Perfil predominante del siniestro (causa probable, horario, día y presencia de aliento alcohólico).

---

## 5. Funcionamiento del Geoportal Web

El geoportal está diseñado para consulta pública tanto en **computadora** como en **teléfonos móviles**, conectado a una base espacial **PostgreSQL + PostGIS** que permite mantener la cartografía actualizada en tiempo real desde QGIS:

- **Mapas base:** OpenStreetMap y vista Satélite.
- **Control de capas y simbología desplegable** con un solo clic, respetando la paleta institucional de los reportes PDF.
- **Agrupación dinámica (Clustering) y filtro por severidad:** desglosa los 3,675 siniestros conforme se acerca el zoom y permite filtrar de forma independiente accidentes **Fatales**, **No Fatales** y **Solo Daños**.
- **Mapas de calor ponderados:** generación en vivo a tres radios reales de influencia (**200 m**, **500 m** y **1000 m**).
- **Buscador territorial:** localización instantánea por nombre de colonia/asentamiento o por calle y dirección.
- **Ficha emergente + Dashboard estadístico automático:** al seleccionar cualquier colonia, se despliega su resumen HTML con el **botón de consulta/descarga del reporte PDF** y un panel estadístico en vivo con el desglose de víctimas, vehículos, demografía y listado de siniestros individuales.
- **Trazabilidad de vigencia:** muestra automáticamente la fecha de última actualización registrada en la base de datos.

---

**Autor:** Cecilio Emmanuel Díaz Sánchez  
**Año:** 2026
