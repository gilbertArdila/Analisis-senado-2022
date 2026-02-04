# 📊 Elecciones Senado Colombia 2022 – Power BI

Proyecto de análisis electoral desarrollado en **Power BI**, enfocado en las **Elecciones al Senado de la República de Colombia (2022)**. El objetivo es explorar, analizar y explicar el comportamiento del voto a nivel **nacional, regional, partidista y por candidato**, utilizando buenas prácticas de **modelado de datos, DAX avanzado y storytelling analítico**.

---

## 🎯 Objetivos del proyecto

* Analizar la votación del Senado 2022 desde múltiples niveles:

  * Nacional
  * Regional (departamentos y municipios)
  * Partidos políticos
  * Candidatos
* Aplicar correctamente conceptos electorales reales:

  * Votos válidos, nulos, en blanco y no marcados
  * Umbral electoral (3%)
  * Participación nacional
* Construir un dashboard claro, coherente y defendible analíticamente.

---

## 🧱 Estructura del informe

El informe está organizado en **4 páginas principales**:

### 1️⃣ Página General

* **KPI’s**:

  * Total votos
  * Votos válidos
  * Votos nulos
  * Votos en blanco
  * Votos no marcados
  * Votos exterior
  * Número de candidatos
  * Número de partidos
* **Visualizaciones**:

  * Top 10 candidatos por votación
  * Votación por partido (con línea de promedio)
  * Mapa por departamento con tooltip enriquecido

---

### 2️⃣ Página Regiones

* **Segmentadores**:

  * Departamento
  * Municipio
* **KPI’s regionales**:

  * Total votos
  * Votos válidos
  * % votos válidos
  * Votos nulos
  * Votos en blanco
  * Votos no marcados
  * % participación del departamento
* **Visualizaciones**:

  * Top candidatos por departamento
  * Distribución de votos (dona)

---

### 3️⃣ Página Partidos

* **KPI’s**:

  * Total votos del partido
  * Participación nacional (%)
  * Número de candidatos
  * Votos promedio por candidato
  * Departamentos con presencia
* **Visualizaciones**:

  * Ranking de partidos por votación
  * Participación nacional del partido
  * Votación por departamento
  * Comparación: votos del partido vs promedio por candidato
* **Análisis avanzado**:

  * Cálculo del **umbral electoral (3%)**
  * Identificación de partidos que superan o no el umbral

---

### 4️⃣ Página Candidatos

* **Segmentadores**:

  * Partido
  * Candidato
  * Departamento
* **KPI’s**:

  * Votos del candidato
  * Partido político
  * Departamentos con votos
  * Ranking nacional
  * Participación nacional
  * Votos exterior
* **Visualizaciones**:

  * Nacional vs exterior (dona)
  * Top departamentos por votación del candidato
  * Comparación candidato vs promedio del partido

---

## 🧮 Modelado y DAX

El proyecto hace uso intensivo de **DAX intermedio y avanzado**, incluyendo:

* Control de contexto con:

  * `ALL(tabla)`
  * `REMOVEFILTERS()`
  * Variables (`VAR`)
* Medidas clave:

  * Votos válidos nacionales
  * Participación nacional (partidos y candidatos)
  * Ranking dinámico
  * Umbral electoral (3%)
* **Simulación del método D’Hondt**:

  * Tabla de divisores
  * Cálculo de cocientes
  * Ranking global
  * Estimación de curules por partido

> ⚠️ Nota: la simulación de curules es **analítica**, no un resultado oficial.

---

## 🎨 Diseño y visual

* Paleta de colores consistente (neutros + color principal de énfasis)
* Máximo **6 visualizaciones por página**
* Uso de KPI’s claros y comparables
* Tooltips personalizados para enriquecer el análisis sin sobrecargar la vista

---

## 🗂️ Fuente de datos

* Datos oficiales de votación del Senado 2022 (Registraduría Nacional)
* Dataset enriquecido con medidas calculadas en Power BI

---


## 🧑‍💻 Autor

**Gilbert Ardila**
Estudiante de Ingeniería de Sistemas
Interesado en Análisis de Datos y Power BI

---

📌 *Este proyecto fue desarrollado como ejercicio de análisis electoral y Business Intelligence, aplicando criterios reales y buenas prácticas de modelado de datos.*
