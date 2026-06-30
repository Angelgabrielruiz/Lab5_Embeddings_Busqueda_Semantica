# AI_USAGE.md — Lab 5: Embeddings y Búsqueda Semántica

## Herramienta utilizada

**Claude (claude-sonnet-4-6)** — asistente de IA de Anthropic, usado como apoyo para la escritura del código del notebook.

---

## Rol de la IA en este laboratorio

La IA actuó como **apoyo en la implementación del código**. Su función fue traducir la lógica descrita en el enunciado a código Python funcional: estructuras de bucles, llamadas a la API de FastText, fórmulas matemáticas de similitud coseno, TF-IDF, BM25 y nDCG.

El análisis, la comprensión y las decisiones de fondo fueron propias:

- Entendí **por qué** FastText genera vectores incluso para palabras fuera de vocabulario (OOV) usando n-gramas de caracteres, y cómo eso lo hace superior al Word2Vec clásico para el español.
- Analicé los **vecinos más cercanos** de cada palabra y razoné sobre los casos sorprendentes (p. ej. `cafe` mezcla el grano y la bebida porque ambos conceptos coexisten en el corpus de entrenamiento).
- Comprendí la **aritmética vectorial** detrás de las analogías: la resta/suma funciona cuando la relación es sistemática en el corpus de entrenamiento, y falla en la "cola larga" de relaciones poco frecuentes.
- Razoné sobre **la falla de los métodos léxicos**: TF-IDF y BM25 no pueden recuperar d02 ("crisis hídrica") con la consulta "problemas de agua" porque la palabra *agua* no aparece en ese documento; el espacio vectorial sí captura que `agua` e `hídrico` son semánticamente cercanos (cos = 0.44 vs 0.24 con `jirafa`).
- Definí los **qrels** yo mismo, revisando documento por documento cuáles eran relevantes para cada consulta y con qué grado (2 = muy relevante, 1 = algo relevante).
- Interpreté los **resultados del nDCG** (semántico = 0.991 vs TF-IDF/BM25 = 0.827) y expliqué en qué tipo de consultas mejora el buscador semántico y por qué.
- Leí y entendí cada función generada (`cos_vec`, `vector_documento`, `buscar_semantico`, `dcg`, `ndcg`) antes de incluirla en el notebook, y pude explicar línea por línea lo que hace.

---

## Detalle por celda

| Celda | Qué generó la IA | Qué analicé y verifiqué yo |
|-------|-----------------|---------------------------|
| A.1 `vec()` | Implementación con `ft.get_word_vector()` y prints de dimensión/vocab | Verifiqué que FastText devuelve vector OOV por n-gramas; comprendí por qué el vocab es 2 millones |
| A.2 vecinos | Bucle con `ft.get_nearest_neighbors()` | Analicé los vecinos de 'sequia', 'cafe', 'chiapas' y razoné sobre cada resultado |
| A.3 `cos_vec()` | Fórmula `dot(a,b)/(norm(a)*norm(b))` con numpy | Entendí la geometría: cos=1 vectores idénticos, cos=0 ortogonales; verifiqué agua/hidrico vs agua/jirafa |
| A.4 analogías | Llamadas a `ft.get_analogies()` | Elegí las dos analogías y expliqué por qué `rey−hombre+mujer=reina` funciona mejor que la de capitales |
| B.1 `vector_documento()` | Promedio con `np.mean` y manejo de lista vacía | Entendí la limitación del promedio: diluye el significado cuando el documento es largo; motivación para Sentence-BERT |
| B.2 `buscar_semantico()` | Pipeline `preprocesar → vector_documento → coseno → top-k` | Verifiqué que d02 aparece en top-2 sin que "agua" esté en el texto; comprendí el flujo completo |
| B.3 comparación | TF-IDF y BM25 inline + tabla comparativa con ★ | Revisé las fórmulas de TF-IDF y BM25; analicé qué documentos recupera únicamente el semántico y por qué |
| B.4 nDCG | Funciones `dcg()` y `ndcg()` | Definí los qrels revisando el corpus; verifiqué la fórmula DCG/IDCG e interpreté la mejora de 0.827 a 0.991 |
| Respuestas MD | Borradores de análisis | Revisé, ajusté y complementé cada respuesta para que refleje mi razonamiento propio |
