# Dental Sonrisa — Landing Page

> **Clínica dental en CDMX** — Limpieza, blanqueamiento, ortodoncia invisible, implantes y más. Agenda tu cita hoy y logra la sonrisa que siempre quisiste.

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://villaralan11.github.io/dental-sonrisa/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📸 Vista Previa

### Página Principal (Hero)
![Dental Sonrisa - Hero Section](preview-main.jpg)

### Servicios
![Dental Sonrisa - Servicios](preview-servicios.jpg)

### El Doctor
![Dental Sonrisa - Doctor](preview-doctor.jpg)

### Antes y Después (Carrusel)
![Dental Sonrisa - Resultados](preview-resultados.jpg)

### Testimonios
![Dental Sonrisa - Testimonios](preview-testimonios.jpg)

### Contacto y Formulario
![Dental Sonrisa - Contacto](preview-contacto.jpg)

## 🚀 Características

- **Diseño responsive** — Mobile-first, funciona en cualquier dispositivo
- **Carrusel interactivo** — Antes/Después con navegación por teclado y dots
- **Formulario validado** — Validación nativa en cliente + envío simulado
- **FAQ acordeón** — Preguntas frecuentes accesibles con ARIA
- **Animaciones suaves** — Scroll reveal con IntersectionObserver y CSS scroll-driven animations
- **Accesibilidad** — Semántica HTML5, ARIA labels, skip links, reduced motion support
- **Performance** — Sin dependencias externas, CSS y JS embebidos, carga instantánea
- **SEO Ready** — Meta tags Open Graph, descripción, estructura semántica

## 🛠️ Stack Tecnológico

- **HTML5** semántico
- **CSS3** con Custom Properties (CSS Variables)
- **Vanilla JavaScript** (ES6+)
- **Fuentes**: Poppins (títulos) + Roboto (texto) — Google Fonts
- **Iconos**: SVG inline

## 📁 Estructura del Proyecto

```
dental-sonrisa/
├── index.html            # Landing page completa (HTML + CSS + JS)
├── preview-main.jpg      # Vista previa - Hero
├── preview-servicios.jpg # Vista previa - Servicios (6 cards)
├── preview-doctor.jpg    # Vista previa - Sobre el doctor
├── preview-resultados.jpg # Vista previa - Carrusel antes/después
├── preview-testimonios.jpg # Vista previa - Testimonios
├── preview-contacto.jpg  # Vista previa - Formulario + info
├── preview-full.jpg      # Página completa
├── LICENSE               # MIT License
└── README.md
```

## 🌐 Deploy

### Vercel (Recomendado)
1. Arrastra la carpeta `dental-sonrisa` a [vercel.com/drop](https://vercel.com/drop)
2. ¡Listo! Obtienes URL tipo `https://dental-sonrisa-xxxx.vercel.app`

### GitHub Pages
1. Settings → Pages → Source: "Deploy from a branch"
2. Branch: `master` / `main`, folder: `/ (root)`
3. Tu sitio en `https://villaralan11.github.io/dental-sonrisa/`

### Netlify
1. Arrastra la carpeta a [app.netlify.com/drop](https://app.netlify.com/drop)

## 📝 Secciones Incluidas

| Sección | ID | Descripción |
|---------|-----|-------------|
| Hero | `#inicio` | Headline, CTA, stats, badge |
| Servicios | `#servicios` | 6 tarjetas + foto consultorio + sello |
| Doctor | `#doctor` | Perfil Dr. Molina, 2 fotos, 4 credenciales, chips |
| Resultados | `#resultados` | Carrusel 2 casos (blanqueamiento + ortodoncia) |
| Testimonios | `#testimonios` | 3 reseñas 5★ con avatares |
| Contacto | `#contacto` | Info + formulario validado (6 campos) |
| FAQ | `#faq` | 6 preguntas acordeón accesibles |

## 🎨 Paleta de Colores

```css
--celeste: #4FC3F7;      /* Celeste principal */
--turquesa: #26C6DA;     /* Turquesa (acento) */
--blanco: #FFFFFF;       /* Blanco */
--gris: #F5F7FA;         /* Gris claro (fondos) */
--tinta: #12333F;        /* Tinta oscura (texto) */
--tinta-suave: #546B77;  /* Texto secundario */
--grad: linear-gradient(135deg, var(--celeste), var(--turquesa));
--sombra: 0 12px 30px rgba(18,51,63,.10);
--radio: 18px;
--estrella: #FFB300;     /* Amarillo estrellas */
--ok: #2E9E5B;           /* Verde éxito */
--error: #C62828;        /* Rojo error */
```

## 📱 Responsive Breakpoints

- **Desktop**: ≥ 960px
- **Tablet**: 640px – 960px
- **Mobile**: < 640px

## 🔧 Personalización

### Cambiar colores
Edita las variables CSS en `:root` (líneas 19-32 en `index.html`)

### Cambiar textos/contenido
Modifica el HTML directamente en `index.html`

### Cambiar imágenes
Reemplaza las URLs de Unsplash por tus propias imágenes (usa `auto=format&fit=crop&w=800&q=80`)

### Añadir Google Analytics / Pixel
Inserta tu código antes del `</head>`

### Conectar formulario a backend
- Cambia `form#formContacto` action o usa `fetch()` en el listener `submit`
- Endpoints sugeridos: Formspree, Netlify Forms, EmailJS, tu propia API

## 📄 Licencia

MIT License — úsalo libremente para tu portafolio o proyectos comerciales.

---

**Hecho con 🦷 en CDMX** — [Dental Sonrisa](https://github.com/villaralan11/dental-sonrisa)