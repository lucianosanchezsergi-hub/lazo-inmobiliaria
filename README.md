# LAZO Inmobiliaria — Río Cuarto, Córdoba

Sitio web de LAZO Inmobiliaria: compra, venta, alquileres y tasaciones de departamentos,
casas y campos en Río Cuarto y el sur de Córdoba.

**Sitio en vivo:** https://lucianosanchezsergi-hub.github.io/lazo-inmobiliaria/

---

## Qué incluye

- Buscador con filtros por operación, tipo, barrio, dormitorios y palabra clave
- Fichas de propiedad con galería y consulta por WhatsApp con mensaje precargado
- Favoritos guardados en el navegador del visitante
- Tasador online con estimación orientativa en dólares
- Formulario de contacto que arma el mensaje de WhatsApp
- Fondo animado de portada: ciudad, campo agrícola y barrio de casas
- Ilustraciones originales (sin derechos de terceros)
- Datos estructurados SEO (schema.org RealEstateAgent)

Todo está en un único archivo: **`index.html`**. No necesita servidor ni compilación.

---

## Cómo cargar o editar propiedades

Abrí `index.html` y buscá `var PROPIEDADES = [`. Cada propiedad es un bloque como este:

```js
{id:"LZ-1001", op:"venta", tipo:"departamento", titulo:"Departamento 2 dormitorios a estrenar",
 zona:"Centro", precio:97000, mon:"USD", dorm:2, banos:1, cub:68, tot:68, coch:1, dest:true,
 estado:"A estrenar",
 desc:"Texto descriptivo de la propiedad.",
 carac:["Balcón al frente","Cochera cubierta"]},
```

| Campo | Valores |
|---|---|
| `op` | `"venta"` o `"alquiler"` |
| `tipo` | `"departamento"`, `"casa"`, `"campo"`, `"terreno"`, `"local"` |
| `mon` | `"USD"` o `"ARS"` |
| `cub` / `tot` | m² cubiertos / m² totales (en campos, `tot` va en m²: 112 ha = 1120000) |
| `dest` | `true` la muestra como destacada |

---

## Cómo poner fotos reales

Buscá `var FOTOS = {` y completá las URLs. Lo que cargues reemplaza automáticamente a la ilustración.

```js
var FOTOS = {
  panorama:"fotos/ciudad.jpg",
  centro:"", costanera:"", region:"", oficina:"",
  propiedades:{
    "LZ-1001":["fotos/1001-frente.jpg","fotos/1001-living.jpg","fotos/1001-cocina.jpg"]
  }
};
```

Subí las imágenes a una carpeta `fotos/` del repositorio y usá esa ruta.

## Cómo poner un video de fondo

```js
var VIDEO_HERO = "fotos/portada.mp4";
```

Reemplaza la animación de portada. Queda en loop, silenciado y compatible con iPhone.

---

## Datos de contacto en el sitio

- Facundo Lazo — 358 432-1684 — CPI 8574
- Federico Ellena — 358 483-5593 — CPI 6937
- WhatsApp principal: +54 9 3584 32-1684
- Horarios: lunes a viernes, 9:00 a 13:00 y 15:00 a 19:00 hs

Para cambiar el WhatsApp, editá `var WA = {facundo:"5493584321684", federico:"5493584835593"};`

---

## Dominio propio

El sitio se publica solo con GitHub Pages. Para usar un dominio propio
(por ejemplo `lazoinmobiliaria.com.ar`, que se registra en https://nic.ar):

1. Creá un archivo `CNAME` en la raíz del repositorio con el dominio adentro.
2. En el panel DNS del dominio, apuntá los registros A a:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. En *Settings → Pages* del repositorio, cargá el dominio y activá *Enforce HTTPS*.

---

## Pendientes

- [ ] Confirmar la dirección exacta de la oficina (figura *Santo Domingo 969*)
- [ ] Reemplazar las 15 propiedades de ejemplo por las reales
- [ ] Cargar los links de Instagram y Facebook
- [ ] Subir fotos propias de las propiedades y de la ciudad
