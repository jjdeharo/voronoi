# 1. La app se publica en GitHub Pages y bilateria.org redirige a ella

Fecha: 2026-12-07 · Estado: aceptado

## Contexto

La aplicación era una página HTML suelta en
`https://bilateria.org/app/mat/voronoi.html`, con una copia del código en
`jjdeharo/bilateria`, un repositorio sin GitHub Pages. Juanjo pidió pasarla a GitHub y
dejar en bilateria una redirección.

## Decisión

- El código vive en `github.com/jjdeharo/voronoi` y se publica con GitHub Pages
  desde la rama `main`, en `https://jjdeharo.github.io/voronoi/`.
- La dirección antigua devuelve una redirección permanente (301) a la nueva, con una
  regla en el `.htaccess` de `app/mat/`, y el archivo antiguo se sustituye por una
  página que también redirige, por si la regla dejara de aplicarse.
- El pie pasa al habitual, con el código en AGPL v3 y los textos en CC BY-SA 4.0.

## Alternativas descartadas

- Activar GitHub Pages en `jjdeharo/bilateria`: publicaría otra vez todas las
  aplicaciones antiguas que hay allí.
- Borrar el archivo de bilateria: rompería los enlaces que ya circulan.

## Consecuencias

- Los cambios se hacen en este repositorio. La copia de `jjdeharo/bilateria` queda
  como estaba, sin mantenimiento.

## Evidencia

- El primer commit de `index.html` es idéntico (SHA-256 `b880b028…`) al archivo que
  servía bilateria.org el 07-12-2026.
