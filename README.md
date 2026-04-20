# Sistema Experto de Aprendizaje Activo: Chatbot Culé 🔵🔴

Un agente conversacional ligero desarrollado en Python que simula un sistema experto básico con capacidades de aprendizaje activo. El chatbot está tematizado alrededor del equipo de fútbol FC Barcelona, pero su motor de conocimiento es adaptable a cualquier dominio.

## Características Principales

* **Aprendizaje Activo:** Si el chatbot no conoce la respuesta a una pregunta, le pide al usuario que le enseñe la respuesta correcta y actualiza su base de conocimientos en tiempo real.
* **Persistencia de Datos:** Utiliza operaciones de entrada/salida (I/O) para guardar y cargar el conocimiento aprendido en un archivo `base_datos.json`, permitiendo que el bot retenga información entre sesiones.
* **Búsqueda por Similitud (Fuzzy Matching):** Implementa la librería estándar `difflib` de Python para encontrar coincidencias cercanas. Esto permite que el bot entienda variaciones de una misma pregunta (incluso si hay ligeros errores de ortografía).

## 📂 Estructura del Proyecto

* `main.py`: Contiene la lógica central del chatbot, las funciones de procesamiento de texto y el manejo del archivo JSON.
* `base_datos.json`: (Generado automáticamente) Funciona como el "cerebro" o la base de conocimientos del sistema experto. Almacena los pares de pregunta-respuesta.

## Tecnologías y Librerías Utilizadas

* **Python 3.x**
* `json`: Para la serialización y almacenamiento estructurado de la base de datos.
* `os`: Para la validación de la existencia de archivos locales.
* `difflib`: Para comparar y calcular el ratio de similitud entre cadenas de texto.

## Cómo ejecutar el proyecto

1. Clona el repositorio en tu máquina local.
2. Asegúrate de tener Python instalado.
3. Ejecuta el script principal desde tu terminal:

```bash
python main.py
