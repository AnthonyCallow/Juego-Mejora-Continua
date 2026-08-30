# Kaizen Catapult

Juego web sencillo para un taller de mejora continua.

## Cómo probarlo localmente

Abre `index.html` directamente en tu navegador.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `kaizen-catapult`.
2. Sube estos archivos a la rama `main`.
3. En el repositorio, entra a `Settings`.
4. Ve a `Pages`.
5. En `Build and deployment`, selecciona `Deploy from a branch`.
6. Selecciona la rama `main` y la carpeta `/ (root)`.
7. Guarda los cambios.
8. GitHub te mostrará la dirección pública del juego.

Normalmente se verá así:

`https://TU-USUARIO.github.io/kaizen-catapult/`

## Archivos

- `index.html`: contiene todo el juego.
- `.nojekyll`: indica a GitHub Pages que publique los archivos directamente.
- `README.md`: estas instrucciones.

## Personalización rápida

Dentro de `index.html` puedes modificar:
- `targetDistance` para cambiar la distancia del objetivo.
- `attempts >= 6` para cambiar el número máximo de iteraciones.
- Los textos de las mejoras.
- Los colores en la sección `:root` del CSS.
