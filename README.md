# PatitasSeguras · UI Kit

Biblioteca de componentes de interfaz hecha con **CSS3 puro** (sin frameworks) para el sistema
de control de rescate y adopción animal **PatitasSeguras**.

- **Autor:** Jean Pierre Contento Rosado
- **Materia:** Desarrollo de Sistemas Informáticos · Universidad Técnica de Manabí
- **Actividad 5:** Desarrollo de una Librería de Componentes UI (Design System)

## Estructura del proyecto

```text
ui-kit-patitas-seguras/
├── index.html   → demostración de los componentes
├── style.css    → hoja de estilos del Design System
└── README.md    → guía de uso
```

## Puesta en marcha

1. Copia `style.css` en tu proyecto.
2. Enlázalo dentro del `<head>`:

```html
<link rel="stylesheet" href="style.css">
```

3. Usa las clases descritas abajo. Abre `index.html` en el navegador para ver cada componente.

## Design System

### Variables en `:root`

| Variable | Descripción |
|---|---|
| `--c-primario` | Verde selva: color principal |
| `--c-secundario` | Naranja: acciones de apoyo |
| `--c-exito` | Resultados positivos |
| `--c-error` | Errores y acciones destructivas |
| `--c-advertencia` | Avisos y urgencia media |
| `--c-foco` | Azul del anillo de foco (teclado) |
| `--f-titulos` / `--f-texto` | Familias tipográficas |
| `--s1`…`--s5`, `--r-*`, `--sombra-*` | Espaciado, radios y sombras |

Regla general del modelo de cajas: `*, *::before, *::after { box-sizing: border-box; }`.

## Componentes

### Botones

`.boton` + variante. Estados `:hover`, `:focus` y `:disabled` incluidos.

```html
<button type="button" class="boton boton--primario">Registrar rescate</button>
<button type="button" class="boton boton--secundario">Solicitar adopción</button>
<button type="button" class="boton boton--peligro">Eliminar registro</button>
```

Extras: `.boton--contorno`, `.boton--chico`, `.boton--grande`.

### Formularios

Cada control va en un `.grupo` con su `<label class="grupo__rotulo">`. Input, select y textarea
usan `.campo-form`.

```html
<div class="grupo">
  <label class="grupo__rotulo grupo__rotulo--obligatorio" for="titulo">Título</label>
  <input class="campo-form" type="text" id="titulo" required>
</div>

<div class="grupo">
  <label class="grupo__rotulo" for="especie">Especie</label>
  <select class="campo-form" id="especie">
    <option>Perros</option>
    <option>Gatos</option>
  </select>
</div>
```

- `.grupo__rotulo--obligatorio` añade un asterisco con `::after`.
- Con `:focus` el campo cambia de borde, fondo y muestra un anillo azul.
- `:invalid` y `:valid` colorean el borde cuando ya hay texto escrito.

### Tarjetas

```html
<article class="tarjeta-animal">
  <div class="tarjeta-animal__cabecera">
    <span class="tarjeta-animal__avatar" aria-hidden="true">L</span>
    <div>
      <h3 class="tarjeta-animal__nombre">Luna</h3>
      <p class="tarjeta-animal__raza">Perra mestiza</p>
    </div>
  </div>
  <div class="tarjeta-animal__cuerpo">…</div>
  <div class="tarjeta-animal__acciones">…</div>
</article>
```

Agrúpalas dentro de `.columnas`: la rejilla se adapta sola al ancho disponible.

### Insignias (badges)

`.insignia` + variante.

| Tipo | Clases |
|---|---|
| Urgencia | `.insignia--alta`, `.insignia--media`, `.insignia--baja` |
| Estado | `.insignia--rescatado`, `.insignia--tratamiento`, `.insignia--adopcion`, `.insignia--adoptado` |

```html
<span class="insignia insignia--alta">Alta</span>
```

## Accesibilidad y diseño adaptable

- Colores con contraste suficiente y texto en cada insignia (no dependen solo del color).
- `:focus-visible` global y enlace "Ir al contenido principal".
- Etiquetas `<label>` asociadas, `aria-describedby` y `aria-current` en la navegación.
- Rejillas con `auto-fit`, `clamp()` y `@media (max-width: 680px)`.
- Se respeta `prefers-reduced-motion`.

## Flujo de ramas

```text
main ── develop ── feature/ui-kit
```

El desarrollo se hizo en `feature/ui-kit` y luego se fusionó en `develop`.
