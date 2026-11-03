# ⚽ Ghost Scout v2: Arquitectura, Decisiones de Diseño y Objetivos de Aprendizaje

Este documento sirve como **fuente de verdad técnica, bitácora de diseño y guía de aprendizaje** para el desarrollo de Ghost Scout v2. Su propósito es guiar la evolución del proyecto con estándares de producción de **Machine Learning Engineering (MLE)** y **MLOps**.

---

## 🎯 1. Filosofía y Objetivo de Aprendizaje

* **Objetivo principal:** Maximizar el aprendizaje práctico en el diseño de pipelines *end-to-end*, preparación de datos a escala, modelado de Machine Learning, observabilidad y despliegue automatizado.
* **Alineación profesional:** Servir como proyecto troncal de portfolio para la transición de **Data Analyst a Machine Learning Engineer**, con alineación directa a los dominios de la certificación **AWS Certified Machine Learning Engineer - Associate (MLA-C02)**:
  1. *Data Engineering para ML* (ingesta resiliente, particionado, caching, lakehouse local).
  2. *Feature Engineering & Data Validation* (tratamiento de nulos, métricas de dominio, sanitización de divisiones).
  3. *Model Development & Serving* (algoritmos no supervisados de similitud, serialización de artefactos).
  4. *Generative AI & LLMOps* (estructuración de contratos de datos, prompt engineering, automatización de publicación).
* **Principio de desarrollo:** Comprender el **porqué** de cada decisión técnica. Evitar soluciones frágiles de notebook y avanzar progresivamente hacia código modular, desacoplado y comprobable.

---

## 🏛️ 2. Arquitectura del Pipeline End-to-End

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   PIPELINE END-TO-END                                            │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘

   [ FotMob Internal REST API ]
                │
                ▼ (Peticiones con Session + Retry exponencial)
   [ Ingestión Semanal & Caché ] ──► Guarda snapshot: `data/raw/fotmob_raw_{YYYY_Www}.parquet`
                │
                ▼ (Lectura directa zero-copy desde disco)
   [ Motor Analítico DuckDB ] ─────► PIVOT nativo en SQL: estadísticos a columnas
                │
                ▼
   [ Feature Engineering ] ────────► Métricas avanzadas de dominio:
                │                    - xG Post-shot Added (xGOT - xG)
                │                    - Finishing Overperformance (Goles - xG)
                │                    - Shot Accuracy & xG/tiro (seguro con np.where)
                │                    - Defensive Actions Total
                │
                ▼
   [ Modelo de Similitud KNN ] ────► NearestNeighbors (Distancia Coseno + Escalado)
                │                    Identificación de "clones" tácticos por posición
                │
                ▼
   [ Contrato de Datos (JSON) ] ───► Payload estructurado con métricas y percentiles del jugador
                │
                ▼
   [ Prompt Engine & LLM ] ────────► Generación de informe táctico con tono periodístico/scouting
                │
                ▼
   [ Automatizador Substack ] ─────► Inyección como borrador listo para revisión y envío
```

---

## 🧠 3. Registro de Decisiones de Diseño (ADRs - Architecture Decision Records)

### ADR-01: Consumo de API Interna JSON vs Scraping HTML
* **Decisión:** Atacar directamente los endpoints JSON de FotMob (`leagueseasondeepstats`) en vez de parsear el DOM con BeautifulSoup o Selenium.
* **Justificación:** Reduce el consumo de red en más de un 90%, evita la fragilidad ante cambios de clases CSS en la web y permite procesar respuestas estructuradas en milisegundos.

### ADR-02: Resiliencia de Red con `requests.Session` y `Retry`
* **Decisión:** Configurar una sesión persistente con adaptador HTTP que implemente *Exponential Backoff* ante códigos `429 (Too Many Requests)` y `5xx`.
* **Justificación:** Realizar más de 100 peticiones secuenciales sin reutilización de socket TCP es ineficiente y susceptible a bloqueos de IP. La estrategia de reintentos garantiza que micro-cortes no aborten la extracción.

### ADR-03: Data Lakehouse Local y Caché Semanal (`.parquet`)
* **Decisión:** Almacenar cada extracción con nomenclatura temporal de semana: `data/raw/fotmob_raw_{YYYY_Www}.parquet`. Si el archivo existe, se activa un `[CACHE HIT]`.
* **Justificación:**
  1. Durante el desarrollo, permite iterar miles de veces en el modelo sin tocar la API de FotMob.
  2. En producción semanal, crea un historial inmutable para comparar tendencias de rendimiento de jugadores semana a semana.

### ADR-04: Adopción de DuckDB para Transformación y Pivoteo
* **Decisión:** Incorporar DuckDB como motor columnar OLAP embebido para realizar el `PIVOT` y transformaciones SQL.
* **Justificación:** DuckDB procesa datos con ejecución vectorizada en C++, puede consultar archivos Parquet directamente en disco sin cargarlos en memoria RAM y ofrece interoperabilidad zero-copy con Pandas/Arrow. Prepara el sistema para escalar a cientos de ligas.

### ADR-05: Feature Engineering Basado en Dominio Futbolístico
* **Decisión:** Construir métricas analíticas avanzadas y posponer el cálculo de pases hasta diseñar un modelo de creación más profundo.
* **Métricas adoptadas:**
  * `xg_post_shot_added` ($xGOT - xG$): Evalúa la colocación del disparo independientemente de la fortuna.
  * `finishing_overperformance` ($Goles - xG$): Eficacia de remate real frente a la probabilidad estadística.
  * `shot_accuracy` y `xg_per_shot`: Protegidas con umbrales de volumen mínimo mediante `np.where` para evitar anomalías con jugadores de baja muestra.
  * `defensive_actions_total`: Agrupación de recuperaciones, intercepciones y despejes.

### ADR-06: Desacoplamiento de Datos y Generación LLM (Data Contracts)
* **Decisión:** El LLM nunca consumirá tablas crudas; recibirá un objeto JSON/Pydantic validado con percentiles y distancias calculadas previamente por el KNN.
* **Justificación:** Previene alucinaciones numéricas en el LLM, garantiza consistencia táctica y abarata los costes de inferencia al enviar únicamente contexto de alto valor.

---

## 📍 4. Estado Actual del Proyecto

| Componente | Estado | Implementación |
| :--- | :--- | :--- |
| **Ingesta FotMob** | ✅ Robusta | Celda 6 de `02-GhostScout.ipynb` con `Session`, `Retry` y caché Parquet semanal. |
| **Pivot SQL** | ✅ Integrado | Celda 12 de `02-GhostScout.ipynb` utilizando `DuckDB.query("PIVOT ...")`. |
| **Feature Engineering** | ✅ Vectorizado | Celdas 16 y 17 con sanitización contra división por cero y features de finalización/defensa. |
| **Recomendador KNN** | ⏳ Pendiente | Normalización y ajuste de `NearestNeighbors(metric='cosine')`. |
| **Contrato LLM** | ⏳ Pendiente | Definición del payload JSON con percentiles y comparativas de clones. |
| **Generador Táctico LLM** | ⏳ Pendiente | Prompt template estructurado para redacción en Markdown. |
| **Publicación Substack** | ⏳ Pendiente | Automatización de subida como borrador. |
| **Modularización `src/`** | ⏳ Pendiente | Migración del código validado en notebooks a scripts `.py` organizados. |

---

## 🗺️ 5. Hoja de Ruta para las Próximas Sesiones

1. **Construir el recomendador KNN:** Ajustar el modelo de similitud por posición sobre las features generadas por DuckDB y probarlo con jugadores referencia (ej. Wirtz, De Bruyne, Simons).
2. **Diseñar el Payload del Jugador:** Crear la función que transforme los vecinos del KNN en un JSON analítico estructurado.
3. **Prompt Engineering para Scouting:** Probar prompts que generen el artículo táctico con estilo analítico riguroso.
4. **Modularizar a `src/`:** Pasar del notebook a un paquete Python con arquitectura limpia (`src/ingestion`, `src/features`, `src/models`, `src/llm`).
