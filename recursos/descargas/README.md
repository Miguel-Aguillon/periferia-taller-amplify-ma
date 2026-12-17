# Tarjeta digital · Proyecto práctico del taller AWS Amplify

Página web estática de ejemplo para el taller práctico de AWS Amplify de Periferia IT Group. Todos los datos son ficticios.

## Estructura

```text
Proyecto_Practico_AWS_Amplify/
├── index.html   Contenido de la tarjeta: nombre, cargo, empresa, descripción, contacto y enlaces
├── styles.css   Apariencia: colores, tipografía, tamaños y distribución
└── README.md    Este archivo (no hace falta subirlo al repositorio)
```

El proyecto no usa imágenes, fuentes externas, JavaScript ni dependencias. Solo necesita esos dos archivos, uno al lado del otro.

## Verlo en tu equipo

Haz doble clic en `index.html`. Se abre en el navegador con su diseño, sin instalar nada.

## Usarlo en el taller

1. Sube `index.html` y `styles.css` a la raíz de un repositorio de GitHub, en la rama `main`, no dentro de una carpeta.
2. Conecta ese repositorio con AWS Amplify, según la etapa 3 de la guía interactiva, con esta configuración de publicación:

   | Campo | Valor |
   |---|---|
   | Framework | Other |
   | Root directory | `./` |
   | Install command | `echo "no build"` |
   | Build command | `echo "Sitio estatico: no requiere compilacion"` |
   | Output directory | `.` |

   Esta configuración vale para esta página de dos archivos. No es una configuración general para otros proyectos.

3. Para probar la publicación automática, cambia el cargo en la **línea 16** de `index.html`:

   ```html
   <p class="cargo">Consultora de Transformación Digital</p>
   ```

   por:

   ```html
   <p class="cargo">Líder de Innovación Cloud</p>
   ```

## Qué se puede cambiar

| Línea de `index.html` | Contenido |
|---|---|
| 14 | Iniciales del círculo |
| 15 | Nombre |
| 16 | Cargo |
| 17 | Empresa |
| 20 | Descripción |
| 28, 32, 36 | Correo, teléfono y ciudad: usa solo datos de ejemplo |

No pongas datos personales reales: la página publicada la puede ver cualquier persona que tenga el enlace.

## Versión

Es la versión del primer commit del repositorio de ejemplo `tarjeta-digital-amplify` (16/12/2026), con el cargo «Consultora de Transformación Digital».
