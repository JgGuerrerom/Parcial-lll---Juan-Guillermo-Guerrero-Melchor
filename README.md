# Invocador de Pokemones — README actualizado

Bienvenido al Invocador de Pokemones, una aplicación web ligera para explorar, filtrar e "invocar" Pokémon con modelos 3D interactivos y un fondo animado decorativo.

Este README mantiene el espíritu del proyecto original pero organiza la información de forma más práctica: instalación rápida, comandos útiles, notas sobre el nuevo fondo animado y consejos de rendimiento.

## Qué hace esta app

- Carga y muestra información básica de Pokémon (nombre, tipos, estadísticas).
- Visualiza modelos 3D interactivos mediante `model-viewer`.
- Filtrado por tipo y búsqueda básica.
- Invocación con efectos de sonido y animaciones.
- Fondo animado decorativo con sprites de Pokémon (se puede desactivar).
- Diseño responsive y optimizado para desarrollo local con Vite.

## Requisitos

- Node.js 14+ (recomendado 16+)
- npm (incluido con Node.js)

## Inicio rápido

1. Clona este repositorio y entra en la carpeta del proyecto:

```powershell
git clone <url-del-repositorio>
cd Pokemon
```

2. Instala dependencias:

```powershell
npm install
```

3. Levanta el servidor de desarrollo (Vite):

```powershell
npm run dev
```

Abre la URL que muestre Vite (por defecto http://localhost:5174).

### Producción

Genera la versión de producción y revisa con un servidor local:

```powershell
npm run build
npm run preview
```

## Notas sobre el fondo animado

Se agregó un fondo animado con sprites de Pokémon (`index.html` contiene un `div.bg-pokemons` con imágenes en `public/assets`). El movimiento usa `offset-path` para trayectorias curvas cuando el navegador lo soporta, y cae a un movimiento lineal como fallback.

Cómo desactivar el fondo animado:

- Temporalmente desde la UI (no implementado por defecto): puedes ocultarlo añadiendo el siguiente estilo al final de `src/styles.css`:

```css
.bg-pokemons { display: none !important; }
```

- O quitando/comentando el bloque `<div class="bg-pokemons" ...>` en `index.html`.

Rendimiento: si notas ralentizaciones, considera convertir las imágenes a WebP o reducir la cantidad de sprites.

## Estructura principal del proyecto

Contenido relevante:

```
public/
  ├─ assets/         # imágenes y sprites usados por el fondo
  ├─ models/         # modelos 3D (.glb/.gltf) opcionales
  └─ sounds/         # efectos de invocación

src/
  ├─ components/     # componentes React (Card, List, Detail, ModelViewer...)
  ├─ services/       # llamada a APIs (p. ej. PokéAPI)
  ├─ styles.css      # estilos globales (tema + fondo animado)
  ├─ main.jsx        # punto de entrada
  └─ app.jsx         # componente raíz
```

## Problemas comunes

- 404 en `/assets/*.png`: Vite sirve la carpeta `public/` en la raíz. Asegúrate que tus archivos están en `public/assets` y que las rutas en `index.html` apunten a `/assets/tuArchivo.png`.
- Errores al instalar en PowerShell: ejecuta `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` si necesitas permisos para scripts.
- `model-viewer` no carga modelos: revisa la consola por CORS o rutas incorrectas en `public/models`.

Si encuentras errores, copia la salida de la consola y abre un issue con el título y pasos para reproducir.

## Contribuir

Si quieres ayudar, sigue estos pasos cortos:

1. Fork del proyecto
2. Crea una rama descriptiva: `git checkout -b feat/mi-cambio`
3. Haz commits pequeños y claros
4. Push a tu fork y abre un Pull Request

Pautas rápidas:
- Ejecuta `npm run dev` y prueba localmente antes de abrir PR.
- Añade descripciones y capturas si modificas la UI o comportamiento visual.

## Licencia

Proyecto con licencia MIT. Consulta `LICENSE` para detalles.

## Créditos

- Datos: PokéAPI (https://pokeapi.co/)
- Visor 3D: model-viewer (https://modelviewer.dev/)
- Recursos gráficos: sprites en `public/assets` (propios/third-party según corresponda)

---

Si quieres, puedo también:

- Añadir un interruptor en la UI para activar/desactivar el fondo animado.
- Convertir las imágenes a WebP automáticamente y actualizar las rutas.
- Implementar curvas SVG en lugar de `offset-path` para compatibilidad más amplia.

Dime cuál prefieres y lo hago.