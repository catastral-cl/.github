# Cómo contribuir

Gracias por mirar el código. Estas reglas valen para todos los repositorios de **catastral-cl**.

## Reportar un error en un dato o en una página

1. Abre un *issue* con la plantilla «Error en una ficha o en un dato».
2. Incluye la URL exacta (por ejemplo `lab.catastral.cl/ficha?c=15108&r=206-768`), qué esperabas ver y qué viste.
3. Si el error es de la fuente (SII, formulario 2890, plan regulador), dilo: igual nos interesa, porque la ficha debe
   declararlo en vez de esconderlo.

**Nunca pegues datos de personas** (nombres, RUT, teléfonos, correos) en un issue. Los proyectos del espacio abierto
no publican personas y no vamos a tratarlas en público.

## Proponer un cambio

- Para cambios pequeños (texto, estilo, un bug claro) manda un *pull request* directo contra `main`.
- Para cambios de fondo (una fuente nueva, una cifra nueva, otra forma de calcular algo) abre primero un issue con la
  plantilla «Idea de proyecto o mejora»: queremos acordar el método antes del código.
- Cada cifra que se publique debe tener su fuente y su límite declarados en la página. Si no se puede explicar de dónde
  sale, no se publica.

## Lo que no se acepta

- Código o datos que identifiquen al dueño de un predio, su RUT o sus contactos, aunque sean públicos en otra parte.
- Modelos de valoración o «precio estimado» sin método publicado.
- Dependencias que exijan registro o pago para que la página funcione.

## Estilo

- Castellano neutro, sin modismos.
- Páginas estáticas en `web/`, sin frameworks; el servidor de publicación se pasa por `DEPLOY_HOST`, nunca va en el repo.
- Código bajo licencia MIT.
