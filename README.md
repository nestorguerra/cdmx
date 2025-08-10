# Viaje a México — Web App (estática)

Pequeña web tipo app móvil para llevar **agenda**, **tips** y **direcciones** del viaje.

## Estructura
```
viaje-mexico-app/
├── index.html
├── assets/
│   ├── app.js
│   └── style.css
├── .gitignore
├── LICENSE
└── README.md
```

## Uso local
Abre `index.html` directamente o sirve la carpeta con un servidor estático:
```bash
# Opción Python
python3 -m http.server 8000
# Luego visita http://localhost:8000
```

## Publicación en GitHub Pages
1. Crea el repo y sube estos archivos.
2. En **Settings → Pages**, elige **Deploy from a branch** y selecciona `main` y la carpeta raíz (`/`).
3. Tu web quedará publicada en `https://<tu-usuario>.github.io/<tu-repo>`.

## Notas
- Usa Tailwind y Lucide por CDN; no hay dependencias ni build.
- El botón **“Cargar Foto de Fondo”** cambia el fondo de la pantalla inicial (se queda en memoria mientras dure la sesión del navegador).
