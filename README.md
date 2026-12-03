# Building Sales Viewer

Visor web para vender un edificio por plantas: giras el edificio, tocas una planta, ves sus unidades con su estado (disponible, reservado o vendido) y el comprador elige su plaza de parking y envía la solicitud por correo.

**Demo:** https://agrosssss.github.io/building-sales-viewer/

![Captura del visor](captura.png)

## Qué hace

- **Edificio en giro:** se arrastra con el dedo o el ratón. Sin renders, dibuja una maqueta simple con las medidas que le indiques. Con renders, usa tus imágenes (por ejemplo 72 vistas exportadas desde Twinmotion, Lumion o SketchUp).
- **Plantas:** al pasar el cursor se ilumina la planta y muestra cuántas unidades quedan libres.
- **Unidades:** ficha con precio, superficie, dormitorios, baños, terraza, orientación e imágenes.
- **Parking:** el comprador elige una plaza libre.
- **Solicitud:** genera el mensaje y lo envía por correo o lo copia.

Es un único archivo `index.html`, sin instalación ni servidor.

## Usarlo con tu proyecto

1. Copia `index.html` a una carpeta.
2. Duplica `proyecto.ejemplo.json`, llámalo `proyecto.json` y edítalo con los datos de tu edificio.
3. Publica la carpeta, por ejemplo con GitHub Pages. Si no hay `proyecto.json`, el visor muestra el edificio de ejemplo.

### Campos de `proyecto.json`

| Campo | Qué es |
|---|---|
| `nombre`, `subtitulo`, `nota` | Textos del encabezado y del panel lateral |
| `moneda` | Código de moneda para los precios (`EUR`, `CLP`, `USD`…) |
| `contacto.email` | Correo al que llegan las solicitudes |
| `volver` | Botón opcional para salir del visor: `{ "texto": "← Volver a la web", "url": "https://…" }` |
| `edificio` | `ancho`, `fondo` y `alturaPlanta` en metros, para la maqueta dibujada |
| `renders` | `null` para usar la maqueta, o `{ "cantidad": 72, "ruta": "renders/o{n}.jpg", "plantas": "renders/floors.json" }` |
| `plantas` | Lista de abajo hacia arriba: `id`, `nombre`, `descripcion` y `plano` opcional (imagen) |
| `unidades` | `id`, `planta`, `tipo`, `estado`, `precio`, `m2`, `dormitorios`, `banos`, `terraza`, `orientacion`, `imagenes` |
| `parking` | `{ "plazas": 24, "ocupadas": [2, 5] }` o `null` si no hay |

### Renders propios

Exporta una vuelta completa del edificio en imágenes numeradas desde `00` (`o00.jpg`, `o01.jpg`…). El archivo opcional `floors.json` marca dónde está cada planta en cada imagen, para poder tocarla:

```json
{ "w": 1920, "h": 1080, "frames": { "0": { "1": "M100,800L900,780L900,700L100,720Z" } } }
```

Cada imagen tiene un trazado SVG por planta, numeradas desde 0 (planta baja).

## Licencia

MIT. Ver [LICENSE](LICENSE).
