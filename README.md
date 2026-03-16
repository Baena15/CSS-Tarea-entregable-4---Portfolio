# Adam Keyes - Frontend Developer Portfolio

Portfolio personal de Adam Keyes, desarrollador frontend especializado en crear aplicaciones web accesibles.

---

## 📋 Descripción del Proyecto

Este proyecto es un portfolio responsive desarrollado como parte de la formación en CSS avanzado. El diseño sigue un enfoque **mobile-first** con tres breakpoints principales.

### Características principales

- **Diseño Responsive**: Adaptado para móvil (375px), tablet (768px) y desktop (1024px+)
- **Efectos Hover**: Overlay en tarjetas de proyectos (solo desktop)
- **Animaciones CSS**: Transiciones suaves en botones e iconos
- **Decoraciones SVG**: Óvalos y círculos decorativos posicionados con precisión
- **Accesibilidad**: Contraste de colores, etiquetas ARIA, estructura semántica

---

## 🎨 Tecnologías Utilizadas

| Tecnología | Uso |
|------------|-----|
| **HTML5** | Estructura semántica |
| **SCSS (Sass)** | Preprocesador CSS con variables, mixins y anidamiento |
| **CSS3** | Grid, Flexbox, animaciones y media queries |
| **Google Fonts** | Tipografía Space Grotesk |

---

## 🚀 Estructura del Proyecto

```
.
├── index.html              # Página principal
├── scss/                   # Archivos fuente SCSS
│   ├── main.scss          # Punto de entrada
│   ├── _variables.scss    # Variables y design tokens
│   ├── _mixins.scss       # Mixins reutilizables
│   ├── _base.scss         # Estilos base y reset
│   ├── _components.scss   # Componentes UI
│   └── _layout.scss       # Layouts de secciones
├── css/                    # CSS compilado (no editar)
│   └── main.css
└── assets/
    ├── images/            # Imágenes del portfolio
    └── icons/             # Iconos SVG
```

---

## 📐 Responsive Breakpoints

| Breakpoint | Ancho | Características |
|------------|-------|-----------------|
| **Mobile** | 375px | Layout vertical, contenido apilado |
| **Tablet** | 768px | Layout en 2 columnas, ajustes de tamaño |
| **Desktop** | 1024px+ | Layout expandido, efectos hover activos |

---

## 🎯 Decisiones de Diseño

### Colores
- **Negro**: `#151515` - Fondo principal
- **Gris oscuro**: `#242424` - Sección contacto
- **Verde menta**: `#4ee1a0` - Acentos y estados hover
- **Blanco**: `#ffffff` - Texto principal

### Tipografía
- **Fuente**: Space Grotesk (Google Fonts)
- **Pesos**: 300, 400, 500, 600, 700
- **Tamaños**: Escala tipográfica responsive

### Decoraciones
- Óvalos SVG posicionados absolutamente
- Efecto de curva mediante transformaciones
- Opacidad reducida (25%) para no competir con el contenido

---

## 🛠️ Compilación SCSS

### Requisitos
- Dart Sass instalado globalmente

### Comandos

```bash
# Compilación única
sass scss/main.scss css/main.css

# Modo watch (desarrollo)
sass scss/main.scss css/main.css --watch

# Con sourcemap (recomendado)
sass scss/main.scss css/main.css --source-map
```

---

## ✨ Funcionalidades Destacadas

### 1. Hero Section
- Título grande con subrayado verde
- Foto de perfil con fondo gradiente
- Círculo decorativo cortado por el borde
- Óvalos decorativos con efecto de curva

### 2. Skills
- Grid de 3 columnas en desktop
- 2 columnas en tablet
- 1 columna en móvil
- Bordes superior e inferior

### 3. Projects
- Grid responsive (1-2 columnas)
- Overlay con links al hacer hover (desktop)
- Efecto scale en imágenes
- Tags de tecnologías

### 4. Contact
- Formulario con validación visual
- Estados de error (borde rojo)
- Óvalos decorativos posicionados
- Layout en 2 columnas en desktop

### 5. Footer
- Logo + iconos sociales
- Iconos cambian a verde en hover

---

## 📱 Vista Previa

El portfolio incluye:

- **Sección Hero**: Presentación con foto y CTA
- **Skills**: HTML, CSS, JavaScript, Accessibility, React, Sass
- **Projects**: 6 proyectos destacados con preview
- **Contact**: Formulario funcional
- **Footer**: Links sociales

---

## 📝 Notas de Desarrollo

- Proyecto desarrollado con enfoque mobile-first
- Uso extensivo de CSS Grid y Flexbox
- Implementación de BEM para nomenclatura de clases
- Variables SCSS para mantenimiento sencillo
- Efectos visuales optimizados para rendimiento

---

## 🎓 Contexto del Proyecto

Este portfolio fue desarrollado como parte de la formación en desarrollo frontend, aplicando conocimientos de:

- Maquetación responsive
- Preprocesadores CSS (Sass/SCSS)
- Arquitectura CSS modular
- Diseño accesible (a11y)
- Optimización de imágenes y assets

---

**Proyecto completado y listo para entrega** ✅
