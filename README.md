# Yomikage — 読み影

Portafolio personal de manga y fanmanga. Sitio estático, sin backend, listo para Vercel.

---

## Estructura del proyecto

```
yomikage/
├── index.html          → Entrada única (SPA)
├── obras.json          → Tus datos: obras, capítulos, autor
├── vercel.json         → Config de rutas para Vercel
├── css/
│   └── style.css       → Todos los estilos
├── js/
│   └── app.js          → Router + lógica del sitio
└── imagenes/
    ├── portadas/       → Una imagen por obra (ej: sombras-del-vacio.jpg)
    └── obras/
        └── nombre-obra/
            ├── cap01/
            │   ├── p001.jpg
            │   ├── p002.jpg
            │   └── ...
            └── cap02/
                └── ...
```

---

## Cómo publicar en Vercel

1. Crea una cuenta en [vercel.com](https://vercel.com) (gratis)
2. Instala Vercel CLI: `npm i -g vercel`
3. Desde la carpeta del proyecto: `vercel`
4. Sigue los pasos del asistente. Al preguntar por "framework", elige **Other**
5. Tu sitio queda publicado con una URL tipo `yomikage.vercel.app`

También puedes conectar Vercel directamente con un repositorio de GitHub:
- Sube la carpeta a GitHub
- En Vercel → "New Project" → importa el repo
- Cada `git push` actualiza el sitio automáticamente

---

## Cómo agregar una obra nueva

Edita `obras.json` y añade un objeto al array `obras`:

```json
{
  "id": "mi-nueva-obra",
  "titulo": "Mi Nueva Obra",
  "tipo": "original",
  "estado": "en curso",
  "portada": "imagenes/portadas/mi-nueva-obra.jpg",
  "banner": "imagenes/portadas/mi-nueva-obra.jpg",
  "sinopsis": "Descripción de la obra...",
  "generos": ["Acción", "Drama"],
  "capitulos": []
}
```

Luego sube la imagen de portada a `imagenes/portadas/`.

---

## Cómo agregar un capítulo

1. Crea la carpeta `imagenes/obras/nombre-obra/cap01/`
2. Sube las páginas como `p001.jpg`, `p002.jpg`, etc.
3. En `obras.json`, dentro del array `capitulos` de la obra, agrega:

```json
{
  "numero": 1,
  "titulo": "El primer capítulo",
  "fecha": "2025-04-01",
  "paginas": [
    "imagenes/obras/mi-nueva-obra/cap01/p001.jpg",
    "imagenes/obras/mi-nueva-obra/cap01/p002.jpg"
  ]
}
```

---

## Personalizar

- **Nombre del autor y bio** → `obras.json`, sección `autor`
- **Redes sociales** → `obras.json`, sección `autor.redes`
- **Colores** → `css/style.css`, variables en `:root`
- **Acento dorado** → variable `--accent: #c8a97e`

---

## Notas del lector

- **Modo página**: navega con las flechas del teclado o clicando en los bordes
- **Modo scroll**: desplazamiento continuo vertical
- **Clic en el centro**: oculta/muestra la interfaz (modo inmersivo)
- **Tecla F**: toggle de UI

---

Hecho con tinta y silencio.
