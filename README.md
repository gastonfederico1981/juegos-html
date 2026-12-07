# Mis juegos HTML

Colección de juegos que corren en el navegador. Cada juego es un solo archivo HTML, sin dependencias.

## Estructura

```
juegos-html/
├── index.html              ← menú principal con links a todos los juegos
├── README.md
├── .gitignore
├── .vscode/
│   └── settings.json
└── games/
    ├── futbol.html
    ├── tejedor-urbano.html
    ├── turbo-ruta.html
    ├── francotirador.html
    └── nave-asteroides.html
```

## Abrir en Visual Studio Code

1. Abrí VS Code → **Archivo → Abrir carpeta** → elegí `juegos-html`.
2. Instalá la extensión **Live Server** (Ritwick Dey).
3. Clic derecho en `index.html` → **Open with Live Server**.

También funciona abriendo `index.html` con doble clic.

## Subir a GitHub (y publicar gratis)

```powershell
git init
git add .
git commit -m "Mis juegos"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/juegos-html.git
git push -u origin main
```

Después: **Settings → Pages → Branch: main → Save**. El link queda en `https://TU_USUARIO.github.io/juegos-html/`.

## Importante

No subas archivos con claves (por ejemplo scripts con tu `GEMINI_API_KEY`): el repositorio es público. El `.gitignore` ya excluye `.env` y similares.
