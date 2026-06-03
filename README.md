# Portfolio Personal — Laura Therisod

Sitio web personal de una sola página (_single-page_) desarrollado como portfolio profesional de **Frontend Developer**. Presenta una sección de inicio, sobre mí, habilidades, proyectos y contacto, con un diseño moderno, responsive y animaciones suaves.

🎨 Paleta de colores basada en el tema **[Dracula](https://draculatheme.com/)**.

## ✨ Características

- **Diseño responsive** — se adapta a móvil, tablet y escritorio mediante Flexbox y CSS Grid.
- **Tema oscuro Dracula** — paleta definida con variables CSS (`:root`) para un cambio de colores centralizado.
- **Animaciones de aparición** — los elementos se revelan al hacer scroll usando `IntersectionObserver`.
- **Header sticky** — la barra de navegación se mantiene fija y muestra una sombra al desplazarse.
- **Navegación activa** — el enlace de la sección actual se resalta automáticamente al hacer scroll.
- **Cero dependencias** — HTML, CSS y JavaScript puro (_vanilla_), sin frameworks ni librerías.

## 🛠️ Tecnologías

- **HTML5** — estructura semántica.
- **CSS3** — variables personalizadas, Flexbox, Grid, `clamp()`, gradientes y animaciones `@keyframes`.
- **JavaScript (Vanilla)** — `IntersectionObserver`, manejo de eventos de scroll y actualización dinámica del año.
- **Google Fonts** — tipografía [Inter](https://fonts.google.com/specimen/Inter).

## 📂 Estructura

```
.
├── index.html   # Página completa (estructura, estilos y scripts en un solo archivo)
└── README.md    # Este archivo
```

> Todo el sitio está contenido en `index.html`: los estilos viven en una etiqueta `<style>` y la lógica en una etiqueta `<script>`, lo que facilita su despliegue sin pasos de build.

## 🚀 Uso

No requiere instalación ni proceso de compilación. Para verlo localmente:

```bash
# Cloná el repositorio
git clone https://github.com/ltherisod/Workshop-Portfolio.git
cd Workshop-Portfolio
```

Luego abrí `index.html` en el navegador (doble clic) o serví el directorio con cualquier servidor estático, por ejemplo:

```bash
# Con Python
python -m http.server 8000
# Visitá http://localhost:8000
```

## 📬 Contacto

- **Email:** lauratherisod@gmail.com
- **GitHub:** [github.com/ltherisod](https://github.com/ltherisod)
- **LinkedIn:** [linkedin.com/in/lauramelisatherisod](https://www.linkedin.com/in/lauramelisatherisod/)

---

Hecho con ❤️ y mucho café por **Laura Therisod**.
