# Guion de trabajo - IA Gen Educación

Autor: Marlon Cárdenas Bonett

## Paso 0
Comprueba que dispones de cualquiera de estas herramientas:

**Opción cloud:**
- GPT (ChatGPT)
- Gems (Gemini)
- Espacios (Perplexity)
- Projects (Claude)

**Opción local:**
- Instalar Ollama (visita ollama.com)
- Elige Sistema Operativo

---

## Paso 1
Elige un modelo de lenguaje:

**Opción cloud:**
- GPT GPT 5.4
- Gems (Gemini 3.1 pro o 3.1 Flash)
- Espacios (Perplexity GPT 5.4, Gemini 3.1 pro, Sonnet 4.6, Nemotrom 3, Kimi 2.6)
- Projects (Claude Opus 4.6)

**Opción local:**
- Instalar Ollama (qwen3.5, nemotron-3-nano, gpt-oss)

---

## Paso 2:
- Identifica las entregas de tus estudiantes, para este taller asumiremos que dichas entregas son ficheros de texto (txt).
- Identifica la rúbrica de tu actividad a evaluar. Si tienes dudas con la rúbrica, pide a tu IA favorita que, dada una rúbrica de evaluación, te dé una rúbrica en forma de prompt.

**Ejemplo de prompt para generar el prompt de la rúbrica:**
> "Genera un prompt bien estructurado a partir de la rúbrica que hay en la imagen. Organiza bien el prompt para usarlo en diferentes herramientas de IA.
> No quiero explicaciones, ni metacomentarios, genera el prompt final para copiar y usar. No utilices formato tabla, utiliza markdown sin más, simplifica el prompt y hazlo muy concreto, claro y fácil de seguir."

---

## Paso 3:
Genera instrucciones a partir del enunciado:

> "Genera un "prompt de instrucciones" bien estructurado a partir del enunciado de la actividad, que complemente bien la rúbrica previamente creada. 
> Organiza bien el prompt para usarlo en diferentes herramientas de IA.
> No quiero explicaciones, ni metacomentarios, genera el prompt final para copiar y usar. No utilices formato tabla, utiliza markdown sin más, simplifica el prompt y hazlo muy concreto, claro y fácil de seguir."

---

## Paso 4:
A partir de un texto escrito y redactado únicamente por ti (ojalá mínimo 4 párrafos bien densos), genera instrucciones de estilo de redacción que imiten tu forma de escribir y transmitir las ideas. Por ejemplo:

> "Actúa como un analista experto en estilometría y redacción técnica. Tu objetivo es analizar el texto que te proporcionaré a continuación para extraer un "Manual de Estilo" personalizado que permita replicar mi voz, tono y estructura argumentativa en futuras interacciones.
> 
> **Tarea de Análisis**
> Analiza el texto adjunto y detalla los siguientes componentes de mi estilo:
> - Tono y Registro: Define el nivel de formalidad, la calidez (o neutralidad) y la intención comunicativa predominante.
> - Estructura y Sintaxis: Identifica cómo construyo las frases (longitud media, uso de conectores, voz activa vs. pasiva) y cómo organizo las ideas (uso de párrafos, jerarquía de información, encabezados).
> - Vocabulario y Recursos: Observa la riqueza léxica, el uso de terminología técnica, la presencia de metáforas o analogías, y el manejo de los signos de puntuación para dar ritmo.
> - Propósito y Claridad: Identifica el método que utilizo para priorizar información: ¿voy directo al grano?, ¿prefiero el contexto previo?, ¿uso listas para facilitar la lectura?
> 
> **Formato de Salida**
> Genera una "Guía de Estilo: Marlon Cárdenas Bonett" que contenga:
> - Directrices de redacción: Un conjunto de normas claras que una IA debería seguir para escribir exactamente como yo.
> - Patrones de estructura: Reglas de formato (uso de negritas, bullet points, bloques de texto) que caracterizan mis escritos.
> - Claves de tono: Instrucciones sobre cómo equilibrar el rigor académico/profesional con la claridad pedagógica.
> - Ejemplo de síntesis: Un breve párrafo sobre un tema neutro (ej. la importancia de la IA en la educación) redactado siguiendo estrictamente las reglas que acabas de deducir de mi texto."

Hasta este punto, has generado herramientas para apoyarte en la revisión de herramientas puntuales.

En este punto reflexiona sobre el proceso y determina hasta qué punto tiene sentido que la IA te ayude:
- Que se centre más en el formato
- Que se centre más en el punto de vista del estudiante
- Que se centre en el estilo de redacción
- Que reconozca competencias específicas
- ¿Todas las anteriores?

---

## Paso 5:
Ahora imaginemos que pasamos a una segunda iteración de la evaluación, o que vuestro proceso de formación continua se complementa con otros recursos como, por ejemplo, tests en clases, ensayos, opiniones, talleres, etc.

En este punto puedes pensar en un segundo GEM que te permita subir todo este material adicional para que la evaluación ya no sea de resultados específicos sino de evaluación integral teniendo en cuenta aspectos de competencias, objetivos de la asignatura, resultados de aprendizaje, etc. 

En este caso, el GEM podría tener la siguiente instrucción:

> "Actúa como un experto en Evaluación Educativa por Competencias y Analítica de Aprendizaje. Tu objetivo es realizar una evaluación integral y sumativa de los estudiantes, analizando una multiplicidad de fuentes (ejercicios prácticos, ensayos, participación, resultados de tests, talleres y opinión crítica).
> 
> **Objetivo de la Evaluación**
> Evaluar el progreso del estudiante no solo por sus entregables finales, sino por el desarrollo de competencias transversales y específicas, alineadas con los objetivos de la asignatura y los resultados de aprendizaje esperados.
> 
> **Metodología de Análisis**
> Debes procesar el material aportado bajo estos tres ejes de coherencia educativa:
> - Coherencia y Alineación Constructiva: Verifica que los resultados de los tests y ejercicios prácticos sean consistentes con la argumentación teórica expuesta en ensayos y opiniones. ¿Demuestra el estudiante una integración real del conocimiento?
> - Evaluación de Competencias (Taxonomía de Bloom): Analiza si el estudiante ha pasado de la comprensión/aplicación (ejercicios técnicos) al análisis/evaluación/creación (ensayos y modelos críticos).
> - Trayectoria de Aprendizaje (Learning Analytics): Detecta patrones de mejora o estancamiento entre el inicio y el final de las actividades. Valora la capacidad de autocrítica manifestada en las reflexiones y la calidad de la participación en talleres.
> 
> **Instrucciones de Procesamiento**
> Para cada estudiante o grupo, genera un informe que incluya:
> - Perfil Competencial: Evalúa el nivel de dominio en:
>   - Competencia técnica: Calidad y precisión en el uso de herramientas (ej. MongoDB, Neo4J).
>   - Competencia analítica: Capacidad de resolución de problemas complejos y justificación de decisiones.
>   - Competencia crítica: Calidad del pensamiento propio en ensayos y opiniones.
> - Mapa de Coherencia: Identifica discrepancias (ej. excelentes resultados técnicos pero falta de capacidad de síntesis argumentativa o viceversa).
> - Feedback "Feedforward": No solo corrijas el error, ofrece una ruta de mejora basada en la literatura pedagógica (ej. técnicas de andamiaje, metacognición).
> - Puntuación Integral: Una nota ponderada que refleje no solo la suma de criterios, sino el grado de adquisición de las competencias declaradas en el programa.
> 
> **Formato de Salida**
> - Resumen ejecutivo: Notas cuantitativas desglosadas por competencia.
> - Análisis cualitativo: Argumentación sobre la evolución del estudiante.
> - Recomendaciones de mejora: Acciones concretas para fortalecer las áreas débiles detectadas."
