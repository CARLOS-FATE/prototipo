# 🛒 Prototipo de tienda — Memory Kings

Prototipo **front-end** de una tienda de tecnología: página de detalle de producto con galería de imágenes, carrito de compras, catálogo y pantalla de inicio de sesión. Hecho con **HTML, SASS y JavaScript puro**, sin frameworks.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## ✨ Funcionalidades

- **Detalle de producto** (laptop ThinkBook 16) con precio, descuento y selector de cantidad.
- **Galería** con flechas para pasar las imágenes y vista ampliada en un modal.
- **Carrito de compras** en un modal: agregar, ver el total y eliminar productos.
- **Menú de navegación** adaptable a móvil.
- **Catálogo** de periféricos (cámara, disco duro, audífonos, laptop, micrófono, monitor, mouse, mousepad, parlante y teclado).
- **Inicio de sesión** (maqueta).

---

## 📂 Estructura

```text
├── prototipo.html          # Página de detalle de producto
├── log-ing.html            # Inicio de sesión
├── mian.js                 # Galería, carrito y menú
├── sass/                   # Estilos SASS por componente (header, galería, modales, carrito…)
├── styles.css              # CSS compilado que usa la página
├── images/                 # Íconos y logos
└── Interfaz de usuario/    # Catálogo de productos
```

---

## 🚀 Cómo verlo

Clona el repositorio y abre `prototipo.html` en el navegador:

```bash
git clone https://github.com/CARLOS-FATE/prototipo.git
```

Para editar los estilos, compila SASS:

```bash
npx sass sass/styles.scss styles.css --watch
```

---

## 👤 Autor

**Carlos Ramirez** — Full Stack Developer

[Portafolio](https://carlos-ramirez.vercel.app) · [LinkedIn](https://www.linkedin.com/in/carlos-ramirez-otiniano/) · [GitHub](https://github.com/CARLOS-FATE)
