# TallerNLP_Sesion25

**Valentina Muñoz Palma**

En este taller realice un analisis estadistico de procesamiento de lenguaje natural sobre el informe
*Estudios Economicos de la OCDE: Colombia 2024*, utilizando PySpark en Google Colab. Extraje y limpie
el texto del PDF, calcule metricas como el TTR y las frecuencias de palabras, compare dos tokenizadores
(Tokenizer y RegexTokenizer), analice los hapax legomena y verifique empiricamente la Ley de Zipf
mediante regresion lineal en escala log-log. Aprendi que las decisiones metodologicas en cada etapa
del pipeline (extraccion, limpieza, tokenizacióon y filtrado) afectan significativamente los resultados
estadisticos, y que un corpus tecnico como este presenta patrones de distribucion zipf con un
exponente α ligeramente superior a 1, lo que refleja la alta repeticion de vocabulario como palabras vacias.

## Cinco hallazgos principales

**Hallazgo 1 — TTR y diversidad léxica:**
El corpus presenta un TTR de 0.0973 calculado con el método RegexTokenizer sobre 60.946 tokens y un
vocabulario de 5.930 tipos. Este valor cae en el rango de conversaciones cotidianas (0.05–0.10), lo
que sugiere un vocabulario poco amplio y bastante repetitivo para tratarse de un informe técnico.

**Hallazgo 2 — Cobertura del vocabulario:**
El 90% del corpus puede representarse con apenas 1.795 tokens únicos, equivalente al 30.27% del
vocabulario total. Esto confirma la distribución asimétrica característica del lenguaje natural,
donde una fracción pequeña del vocabulario concentra la mayor parte del contenido.

**Hallazgo 3 — Exponente de Zipf:**
El exponente α = 1.1539 es superior al valor clásico de Zipf (α = 1), lo que indica una mayor
concentración en palabras de alta frecuencia (principalmente vacías) y una presencia relativamente
menor de hapax, reforzando la idea de un vocabulario repetitivo en el documento.

**Hallazgo 4 — Ajuste a la Ley de Zipf:**
El R² obtenido en la regresión log-log demuestra un ajuste casi perfecto del modelo lineal,
validando que el comportamiento del corpus se acopla con gran precisión a la Ley de Zipf y
confirmando que la extracción del PDF no introdujo ruido estadístico grave.

**Hallazgo 5 — Contenido temático:**
A partir del top 20 de palabras más frecuentes tras el filtrado de stop words, se puede identificar
que el corpus trata sobre la OCDE y específicamente sobre Colombia, su economía e ingresos, con un
enfoque en propuestas de mejora sustentadas en estudios comparativos internacionales.

---

## Limitaciones del análisis

**Limitación 1 — Tokenización y acentos:**
Luego de filtrar las stop words persistían fragmentos de palabras generados por el RegexTokenizer al
no reconocer acentos correctamente. Esto puede eliminar palabras importantes y otorgarle peso
artificial a fragmentos sin significado como "n", "s" o "m".

**Limitación 2 — Stop words genéricas y siglas no unificadas:**
La lista de palabras vacías proviene de una librería de propósito general y no considera el contexto
específico del documento. Además, no se unificaron términos equivalentes como "ocde" y "oecd" (siglas
en español e inglés respectivamente), lo que puede distorsionar el TTR y alterar el orden de los
rangos de frecuencia.
