# AI_USAGE.md — Declaración de uso de IA

## Herramienta utilizada
Claude (Anthropic) — chat en claude.ai

---

## Descripción general

Durante el desarrollo de este laboratorio usé IA principalmente para resolver
dudas puntuales y para entender errores que me aparecían al ejecutar el código.
El desarrollo de la lógica y las decisiones justificadas las tomé yo.

---

## Detalle por celda

### Celda 0 — Entorno
Tuve un error al ejecutar el notebook porque faltaba el paquete `ipykernel`.
Le pregunté a la IA cómo instalarlo correctamente desde la terminal con el
entorno virtual activado. Me explicó que debía usar `python -m pip install
ipykernel` y que el problema era que PowerShell no aceptaba las comillas del
comando original. Lo ejecuté y funcionó.

### Celda 1.a — Estadísticas de longitud
Tenía duda de cómo calcular la longitud en palabras usando pandas. Le pregunté
y me indicó que podía usar `str.split().str.len()` sobre la columna de texto.
Entendí la lógica y lo apliqué yo mismo.

### Celda 1.b — Detección de ruido
Sabía hacer la regex de URLs porque venía de ejemplo, pero no tenía claro cómo
detectar emojis con `unicodedata`. Le pregunté cómo funciona la categoría
Unicode para emojis y me explicó que se puede filtrar por `unicodedata.category(c)`
buscando las categorías `'So'` y `'Cs'`. Yo escribí la función basándome en esa
explicación.

### Celda 2.b — Función normalizar
Le pregunté en qué orden debería aplicar los pasos de normalización (primero
minúsculas, luego NFC, luego limpiar HTML, etc.) porque no estaba seguro si
el orden importaba. Me explicó por qué conviene normalizar Unicode antes de
aplicar regex. Yo implementé la función con ese criterio.

### Celda 3.a — Stopwords
Tenía dudas sobre qué palabras conservar. Le pregunté si "no" debería ser
stopword en un corpus de noticias. Me dio el ejemplo de "no se reportaron
víctimas" vs "se reportaron víctimas" para ilustrar por qué la negación
importa. Con eso decidí el conjunto `CONSERVAR` yo mismo.

### Celda 4 — Stemming vs Lemmatización
Me apareció un `NameError: name 'stopwords_es' is not defined` porque había
saltado una celda sin ejecutarla. Le pregunté qué significaba ese error y me
explicó que debía ejecutar las celdas en orden. Lo corregí yo.

### Celda 5 — Pipeline final y persistencia
Los archivos JSON no se generaban. Le pregunté por qué y me sugirió primero
verificar el directorio actual con `os.getcwd()`. Una vez confirmado que era
el correcto, ejecuté la celda de guardado por separado y funcionó.

---

## Qué no usé IA para hacer

- Las decisiones justificadas (acentos, stopwords, stemming vs lema) las razoné
  yo a partir de lo visto en clase y de los resultados que obtuve.
- La elección de qué palabras conservar en `CONSERVAR` fue decisión propia.
- Las respuestas a las preguntas de defensa las redacté yo.