# GTA VI · Bienvenidos a Leonida

Web animada sobre **Grand Theft Auto VI** hecha con **HTML y CSS puro**: tarjetas que giran en 3D, una radio con música, estrellas de búsqueda policial y apariciones al hacer scroll. Prácticamente sin JavaScript: el único es una línea para dar al play y a la pausa de la radio.

**🔗 Web en directo: [raulo9.github.io/web-animada-gta-vi](https://raulo9.github.io/web-animada-gta-vi/)**

Proyecto de clase de 2.º DAW (entregable del tema 7: animaciones y transformaciones con CSS).

## Páginas

| Página | Qué hay |
|---|---|
| **[Vice City](https://raulo9.github.io/web-animada-gta-vi/)** (`index.html`) | Portada de Vice City, las regiones del estado de Leonida y su fauna, en tarjetas que se elevan y hacen zoom al pasar por encima. |
| **[Protagonistas](https://raulo9.github.io/web-animada-gta-vi/personajes.html)** (`personajes.html`) | Lucía y Jason: vídeos de cada uno y sus fichas policiales, que giran en 3D y llenan sus barras de habilidad mientras giran. |
| **[Guía de movimiento](https://raulo9.github.io/web-animada-gta-vi/movimiento.html)** (`movimiento.html`) | Documentación de todas las animaciones: el carácter del movimiento, los tokens de duración y curvas, una tabla con cada animación y su propósito, y las decisiones de rendimiento y accesibilidad. |

## Lo técnico

- **Tres capas separadas:** la maquetación está en `estilos/estilos.css` y todo el movimiento en `estilos/animaciones.css`. Si se quita `animaciones.css`, la web sigue funcionando entera, con su diseño y su menú.
- **Tokens de movimiento** en `:root`: tres duraciones (`--dur-fast` 180 ms, `--dur-base` 380 ms y `--dur-slow` 750 ms) y dos curvas `cubic-bezier` (`--ease-out-expo` y `--ease-spring`, con un pequeño rebote) que usan todas las animaciones.
- **Interacción solo con CSS:** el menú móvil y el giro de las tarjetas en pantallas táctiles funcionan con checkboxes ocultos y `:checked`. Las estrellas de búsqueda usan `:hover`, `:focus-within` y el selector de hermanos `~`. Las apariciones al hacer scroll usan `animation-timeline: view()` dentro de `@supports`.
- **Rendimiento:** solo se animan `transform` y `opacity`. Por ejemplo, las barras de habilidad y el ecualizador de la radio usan `scaleX()` y `scaleY()` en vez de cambiar el ancho o el alto, para que no haya tirones.
- **Táctil y escritorio:** en ordenador las fichas giran al pasar el ratón y en móvil al tocarlas, cada una por separado, gracias a las media queries `hover` y `pointer`.
- **Accesibilidad:** con «reducir movimiento» activado en el sistema, se quitan los giros 3D y los bucles, y la parte trasera de las fichas aparece directamente con las barras ya llenas.
- **Responsive, mobile first:** pensada para 360, 768 y 1280 px.

## Estructura

```
├── index.html            Vice City y las regiones de Leonida
├── personajes.html       Lucía y Jason
├── movimiento.html       Guía de movimiento
├── estilos/
│   ├── estilos.css       Maquetación y diseño
│   └── animaciones.css   Transiciones, transformaciones y animaciones
├── audio/                Música de la radio
├── video/                Vídeos de los protagonistas
└── img/                  Imágenes del juego
```

## Verlo en local

No hace falta instalar nada: abre `index.html` en el navegador o usa la extensión Live Server de VS Code.

> Las apariciones al hacer scroll usan `animation-timeline`, que aún no funciona en todos los navegadores. Donde no está disponible, los bloques aparecen con la misma animación al cargar la página.

## Aviso

- Grand Theft Auto, sus personajes, imágenes y vídeos son propiedad de Rockstar Games y Take-Two Interactive.
- **Proyecto de clase sin ánimo de lucro y sin relación con Rockstar Games.** El material del juego se usa solo con fines educativos.

## Autor

**Raúl Oliva García** · [LinkedIn](https://www.linkedin.com/in/raul-oliva-garc%C3%ADa/) · [Portfolio](https://raulo9.github.io/) · [GitHub](https://github.com/raulo9)
