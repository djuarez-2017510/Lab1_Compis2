# Laboratorio 1: Introducción a ANTLR

**Estudiante:** Daniel Oswaldo Juárez Herrera
**Carné:** 23709
**Curso:** Construcción de Compiladores 2026 - UVG

## Demostración en Video
Puedes ver la demostración del entorno compilando correctamente y reportando errores sintácticos aquí: https://youtu.be/oJKU3FLWQAk

## Análisis de la Gramática y el Driver

### Funcionamiento de la Gramática en ANTLR (`.g4`)

Básicamente, un archivo de gramática `.g4` se apoya en tres elementos clave: el nombre de la gramática, las reglas sintácticas y las reglas léxicas.

* **Reglas del Parser:** Siempre se escriben empezando con **minúscula**. Estas reglas son las encargadas de darle forma y estructura jerárquica a nuestro lenguaje.

* **Reglas del Lexer:** A diferencia de las anteriores, estas siempre inician con **MAYÚSCULA**. Su trabajo es definir los tokens o los bloques de construcción más básicos.

* **El uso de las etiquetas `#`:** Colocar un `#` al final de una alternativa sirve para ponerle nombre a esa rama específica del árbol. Esto es súper útil porque hace que ANTLR genere métodos separados en los Visitors o Listeners. A la larga, esto nos permite mantener el código mucho más ordenado y modular para el análisis semántico.

### Funcionamiento de `Driver.py`

Podemos ver al `Driver.py` como el director de orquesta que maneja todo el Front-end de nuestro analizador. Su flujo de trabajo es muy lógico y secuencial:

1. **FileStream:** Primero, lee todo el texto directamente de nuestro archivo fuente.
2. **Lexer:** Toma todos esos caracteres crudos y los transforma en una secuencia ordenada de tokens.
3. **Parser:** Agarra ese `TokenStream` y se encarga de verificar que los tokens encajen correctamente con las reglas sintácticas de nuestra gramática.
4. **Generación del Árbol:** Finalmente, el driver invoca nuestra regla inicial. Si todo está bien, ANTLR construye el Árbol de Sintaxis Abstracta de forma automática. Si hay algún error, nos avisa de inmediato lanzando un `mismatched input` en la consola.