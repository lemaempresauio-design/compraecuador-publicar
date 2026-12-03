# CompraEcuador · videos para publicar con Metricool

Repositorio SOLO del cliente **CompraEcuador** (Instagram `@compraecuador.com.ec`). No subir aquí videos de otros clientes.

## Para qué sirve
Metricool necesita una URL pública del video para programarlo. Cada video se sube a `videos/` y se programa con su URL raw:

```
https://raw.githubusercontent.com/lemaempresauio-design/compraecuador-publicar/main/videos/<archivo>
```

El repositorio tiene que ser **público** para que esa URL funcione (el usuario lo pidió público, 2026-12-03).

## Reglas
- Video final 1080x1920 H.264 + AAC, **menos de 100 MB** (límite de GitHub), `+faststart`.
- ANTES de programar: lámina de portadas numeradas + copy propuesto + horarios sugeridos, y esperar su elección.
- Nada se programa ni se publica sin un «publícalo» explícito del usuario.
- Se programa en TODAS las redes de CompraEcuador conectadas en Metricool.

## Pasos por video
1. Copiar el video final a `videos/` (`AAAA-MM-DD-tema.mp4`) y la portada elegida a `_portadas/`.
2. `git add`, commit y push a `main`; comprobar que la URL raw responde (HTTP 200).
3. Programar en Metricool con el copy y la hora aprobados.
4. Avisar con una tabla: red, fecha, hora.

Los copys aprobados se guardan en `copys.md` (el más nuevo arriba).
