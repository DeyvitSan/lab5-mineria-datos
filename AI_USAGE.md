# AI_USAGE.md — Lab 5: Embeddings y búsqueda semántica (FastText)

### Herramientas utilizadas
* **Claude (Anthropic):** Ayuda con del código base del laboratorio.
* **Gemini (Google):** Asistencia para la resolución de errores de entorno virtual (`ModuleNotFoundError`) y la correcta integración estructural de las funciones de los laboratorios previos (Hooks).

### ¿Qué generó la IA?
| Sección | Contenido generado |
| :--- | :--- |
| **A.1** | Carga del modelo `cc.es.300.bin` con `fasttext.util.download_model` + `load_model`, función `vec()`, impresión de dimensión y tamaño de vocabulario. |
| **A.2** | Script de vecinos más cercanos (`get_nearest_neighbors`) para 'sequia', 'cafe', 'chiapas'. |
| **A.3** | Función `cos_vec()` (similitud coseno con numpy) y comparación agua vs hidrico vs jirafa, más la respuesta analítica a la pregunta sobre la falla de TF-IDF/BM25. |
| **A.4** | Script de analogías (`get_analogies`) y respuesta analítica sobre cuándo acierta/falla la aritmética vectorial. |
| **B.1** | Función `vector_documento()` (promedio de embeddings, con manejo de caso vacío) y construcción de `EMB_DOCS`. |
| **B.2** | Función `buscar_semantico()` que rankea por coseno contra `EMB_DOCS`. |
| **B.3** | Función `comparar_sistemas()` para mostrar lado a lado el top-k de TF-IDF, BM25 y semántico. |
| **B.4** | Función `evaluar_ndcg_promedio()` y respuesta analítica sobre la mejora del nDCG. |

### Integración de código previo (Hooks)
Se integró código de laboratorios anteriores (autoría propia) en las secciones generadas por la IA:
* `preprocesar()` (Lab 1) — Pegado en la sección B.2. Se mantuvo el mismo pipeline (lematización spaCy, stopwords con 'no'/'sin'/'más'/'mas') usado para generar `corpus_procesado.json`.
* `tf_idf_search()` (Lab 2) — Integrado en la sección B.3, ajustado para devolver `[(id_doc, score, titulo), ...]`.
* `bm25_search()` (Lab 3) — Integrado en la sección B.3 con el mismo formato de salida.
* `qrels` y `nDCG()` (Lab 3) — Pegados en la sección B.4.

### Modificaciones manuales realizadas sobre el código generado
1.  **Ajuste de variables:** Se modificó la variable estática `CONSULTAS_PRUEBA` generada por la IA por `list(qrels.keys())` en la sección B.3, para garantizar que la iteración de la evaluación en B.4 no fallara al buscar llaves inexistentes en el diccionario de juicios de relevancia.
2.  **Documentación de resultados:** Tras ejecutar las secciones A.2 y A.4, se editaron manualmente las celdas Markdown para documentar los resultados **reales** obtenidos por el modelo (ej. el fallo de la analogía de "mexico" por ambigüedad geográfica).

### Notas técnicas para la defensa oral
* El modelo `cc.es.300.bin` es pesado (~7 GB en RAM), lo que requirió gestionar adecuadamente los recursos del entorno.
* FastText genera vectores incluso para palabras fuera de vocabulario (OOV) porque se basa en n-gramas de caracteres.
* El vector de documento se calcula como promedio simple de los vectores de sus tokens.