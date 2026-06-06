# Corpus Lingüístico del Otomí de San Andrés Cuexcontitlán

Este repositorio contiene un corpus alineado bilingüe (otomí - español) desarrollado a partir de los datos recopilados en la investigación de campo de la **Dra. Yolanda Lastra**, publicados originalmente por **El Colegio de México (1989)** en la obra *"El otomí de San Andrés Cuexcontitlán, Estado de México"*.

El objetivo de este proyecto es proporcionar un recurso estructurado, normalizado y público en formato CSV para la investigación lingüística, la preservación digital de la lengua y el entrenamiento o ajuste de modelos de lenguaje (LLM).

## 📊 Estructura del Dataset

El corpus está organizado en archivos estructurados en formato CSV que contienen las siguientes columnas:

* `id`: Identificador único de cada oración o enunciado.
* `espanol`: Traducción o equivalente en español.
* `otomi_original`: Transcripción de la variante otomí respetando meticulosamente las grafías y símbolos del estudio original de la Dra. Lastra.
* `glosa_morfologica`: Segmentación morfema a morfema y análisis morfológico (en proceso de desarrollo).
* `pagina`: Referencia a la página del libro fuente para facilitar la verificación académica.

## 🛠️ Procesamiento y Digitalización

El trabajo presentado en este repositorio incluye:
1. La extracción y transcripción digital de los bloques de texto originales.
2. La limpieza de datos y normalización de estructuras sintácticas en formato de texto plano.
3. La alineación par a par (oración en otomí con su respectiva traducción al español).
4. La estructuración en archivos CSV indexados para su lectura inmediata mediante scripts de análisis de datos (como Python/Pandas) o su integración en plataformas de desarrollo como GitHub.

## 📝 Licencia y Derechos de Autor

* **Datos Lingüísticos Originales:** Las oraciones, textos, léxico y transcripciones en otomí pertenecen a la propiedad intelectual y de investigación de la **Dra. Yolanda Lastra** y a **El Colegio de México**. Su uso en este repositorio se realiza estrictamente bajo el principio de *Uso Justo* (Fair Use) con fines académicos, de investigación científica y de preservación cultural sin fines de lucro.
* **Digitalización y Estructuración del Dataset:** El esfuerzo técnico de procesamiento, limpieza, alineación bilingüe y estructuración en formato de datos abiertos (CSV) realizado en este repositorio se distribuye bajo la licencia **Creative Commons Atribución 4.0 Internacional (CC-BY-4.0)**.

Si utilizas este corpus en tus investigaciones, publicaciones, herramientas de software o modelos de Inteligencia Artificial, debes otorgar el crédito correspondiente a los autores de la fuente original (Dra. Yolanda Lastra / El Colegio de México) y enlazar a este repositorio por el trabajo de digitalización.
