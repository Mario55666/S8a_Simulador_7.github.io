# El Sabio — Análisis Arquetípico Visual

Este proyecto consiste en una **interfaz educativa interactiva** diseñada para estudiantes de marketing, diseño o branding. El objetivo es analizar cómo la marca *Samuel Hubbard* utiliza el arquetipo de **El Sabio** en sus piezas gráficas de la revista *Harper's*.

## 🧠 Concepto de Diseño
La interfaz ha sido diseñada bajo los principios del propio arquetipo: **Orden, Claridad y Autoridad**. 
- **Estética:** Inspirada en bibliotecas clásicas y manuscritos antiguos, pero con un toque moderno y técnico (uso de fuentes *Mono*).
- **Paleta de Colores:** - `Ámbar (#e8a020)`: Simboliza la iluminación y la chispa del intelecto.
  - `Negro Carbón (#070604)`: Representa la profundidad del conocimiento y la sobriedad.
  - `Crema (#f4f0e8)`: Evoca el papel de alta calidad o pergamino.

## 🛠️ Tecnologías Utilizadas
* **HTML5:** Estructura semántica para una experiencia de aprendizaje accesible.
* **CSS3 (Custom Properties & Keyframes):** - Sistema de variables para gestión de color.
  - Animaciones sutiles (`fadeUp`, `ring`, `floatH`) para guiar la atención del usuario sin distraer.
  - Diseño responsivo mediante *Grid* y *Flexbox*.
* **Google Fonts:** Combinación de *Libre Baskerville* (tradición) y *Space Mono* (precisión).

## 🕹️ Funcionalidades Clave
1.  **Sistema de Registro:** Un modal obligatorio para capturar los datos del estudiante antes de iniciar la sesión de análisis.
2.  **Hotspots Interactivos:** Puntos de interés sobre la imagen del anuncio que revelan análisis detallados mediante *tooltips* al pasar el cursor (Hover).
3.  **Cuestionario de Evaluación:** Un quiz interactivo que valida la comprensión del estudiante sobre el arquetipo, proporcionando feedback inmediato.
4.  **Barra de Progreso Dinámica:** Visualización en tiempo real del puntaje obtenido durante el ejercicio.
5.  **Panel de Decodificación:** Tarjetas informativas que desglosan los valores de la marca: Maestría, Razón y Tradición.

## 📂 Estructura del Archivo
* `header`: Título y contexto de la actividad.
* `.student-bar`: Módulo de identidad del usuario.
* `.image-zone`: Área de exploración visual con la imagen técnica.
* `.analysis-panel`: Bloque de contenido teórico y evaluación.
* `.send-section`: Formulario final para enviar los resultados al tutor.

## 🚀 Próximos Pasos
Para que la funcionalidad sea completa, se requiere integrar un archivo `script.js` que maneje la lógica de:
- Validación de formularios de registro.
- Cálculo de respuestas correctas en el quiz.
- Envío de datos vía API o Email.

---
**Desarrollado para la Semana 8 - Análisis de Marca.**