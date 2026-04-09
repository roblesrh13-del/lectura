# 📚 Crónicas del Tiempo - Visor de Historia

Una aplicación web elegante, minimalista y responsiva diseñada para leer contenidos históricos dinámicos desde archivos JavaScript, con funciones de persistencia local.

![Versión](https://img.shields.io/badge/version-1.0.0-orange)
![Tecnologías](https://img.shields.io/badge/tech-HTML5%20|%20Tailwind%20|%20JS-blue)

## 🌟 Características

- **Diseño Ultra-Elegante**: Interfaz basada en *Glassmorphism* con fondos atmosféricos animados.
- **Lectura Adaptable**: Totalmente responsive, optimizada para móviles, tablets y escritorio.
- **Persistencia de Datos (`localStorage`)**:
  - **Memoria de Posición**: La app recuerda automáticamente en qué página te quedaste.
  - **Estado de Lectura**: Permite marcar capítulos como "leídos" y guarda este estado de forma permanente en el navegador.
- **Procesamiento de Contenido**: Renderizado inteligente de Markdown para textos enriquecidos.
- **Barra de Progreso**: Visualización en tiempo real del avance total de la lectura.

## 🛠️ Tecnologías Utilizadas

* **HTML5 / JavaScript (ES6+)**
* **Tailwind CSS**: Para el estilizado rápido y moderno.
* **Lucide Icons**: Iconografía minimalista.
* **Marked.js**: Librería para convertir contenido Markdown del archivo JS a HTML.

## 📂 Estructura del Proyecto

```text
├── index.html          # Estructura principal y contenedores de Tailwind
├── index.css           # Estilos personalizados (fondo atmosférico y scroll)
├── app.js              # Lógica de navegación y manejo de LocalStorage
└── generador_...js     # Archivo fuente que contiene el array de objetos 'posts'