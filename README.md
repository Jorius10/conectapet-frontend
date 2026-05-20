# ConectaPet — Frontend

Repositorio de activos estáticos del proyecto **ConectaPet**, plataforma de adopción y donaciones de mascotas.

## 📁 Estructura

```
conectapet-frontend/
├── style.css          # Estilos globales del sitio
├── script.js          # Lógica JavaScript del lado cliente
├── i18n.js            # Sistema de traducción ES / EN
├── logo.png           # Logotipo de ConectaPet
├── imagen-principal.jpg
├── mascotas/          # Fotos de mascotas en adopción
├── fotos noticias/    # Imágenes para artículos de noticias
├── qr/                # Códigos QR de pago (Yape, Plin)
├── albergues fotos/   # Logos e imágenes de albergues
└── public/            # Assets públicos (fotos de perfil, etc.)
```

## 🎨 Tecnologías

- **HTML5** — Estructura semántica embebida en PHP
- **CSS3 Vanilla** — Variables CSS, Grid, Flexbox, animaciones
- **JavaScript ES6+** — Sin frameworks, lógica pura
- **i18n propio** — Selector de idioma ES/EN con `localStorage`

## 🔗 Repositorio Backend

> El código PHP y la base de datos están en el repositorio **conectapet-backend**.

## 🚀 Uso

Estos archivos se sirven desde el servidor Apache/XAMPP junto con el backend PHP.
Coloca esta carpeta dentro de `C:\xampp\htdocs\pagina proyecto\` o configura
el servidor para que apunte a los assets correctamente.
