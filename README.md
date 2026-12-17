# Mapa de cuadrícula para SEO local

Una herramienta gratis de [DUPAVI](https://dupavi.es/recursos/mapa-cuadricula-seo-local/), hecha por Eduard Pampalona, consultor SEO.

Te dice en qué posición sale un negocio en Google Maps desde cada punto de una zona. Google Maps ordena los negocios según desde dónde se busca: a un kilómetro, la lista puede ser otra. Aquí ves la posición punto a punto en un mapa de colores, quién le gana en cada sitio y un Excel con todo. Es un cuaderno de Google Colab que usa los datos de DataForSEO: no instalas nada.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eeduuu/mapa-cuadricula-seo-local/blob/main/mapa-cuadricula-seo-local.ipynb)

![Mapa de 7 × 7 puntos sobre Lleida con la posición de una ficha en Google Maps para «consultor seo» en cada punto](img/mapa.png)

Todo sobre la herramienta, en su página: [dupavi.es/recursos/mapa-cuadricula-seo-local](https://dupavi.es/recursos/mapa-cuadricula-seo-local/).

## Para qué sirve

- **Ver la posición de verdad, no la de tu móvil.** Si te buscas desde tu sitio, ves un solo punto, y Google lo personaliza. Aquí ves la posición en toda la zona, de 9 a 225 puntos.
- **Saber quién te gana en cada zona.** Al pulsar un punto salen los 3 primeros. La tabla «Quién le gana» trae la categoría de cada uno, su nota, sus reseñas, sus fotos y si la ficha está reclamada. Y te dice qué categorías usan los que te ganan y tu ficha no: es una pista, no una prueba.
- **Ver la zona y el coste antes de gastar.** El paso 2 dibuja la cuadrícula sobre el mapa y te dice lo que costará.
- **Comparar con el tiempo.** Repite con la misma cuadrícula, la misma búsqueda y el mismo zoom, y compara.
- **Descargarlo:** la imagen del mapa y un Excel con el resumen, la posición en cada punto con los 3 primeros, quién le gana y todos los resultados de cada punto.

## Qué necesitas

- Una cuenta de [DataForSEO](https://try.dataforseo.com/2blapm8fgnbf) con saldo. Cada punto cuesta 0,0006 $ con la velocidad normal (la prioritaria, el doble): una cuadrícula de 7 × 7 (49 puntos) sale por unos 3 céntimos de dólar (tarifa de diciembre de 2026). Antes de buscar, el cuaderno te dice lo que va a costar, y al acabar, el saldo que te queda. El enlace a DataForSEO es de afiliado: si te das de alta desde él, me llevo una comisión y a ti no te cuesta nada más.
- Las claves de la API: el login y la contraseña que salen en tu panel de DataForSEO, en «API Access». Ojo: no son tu correo ni la contraseña con la que entras en la web.

## Cómo se usa

1. Pulsa **Abrir en Colab** y guarda una copia en tu Drive: *Archivo > Guardar una copia en Drive*.
2. En tu copia, pulsa el icono de la llave (Secretos) y crea dos: `DATAFORSEO_LOGIN` y `DATAFORSEO_PASSWORD`, con «Acceso desde el cuaderno». Así tus claves no quedan escritas en el cuaderno.
3. Ejecuta el **paso 1**: te dice que estás conectado y el saldo que te queda.
4. Rellena el **paso 2** y ejecútalo: el negocio (su nombre tal como sale en Google Maps), la búsqueda (lo que escribiría un cliente), el centro (en Google Maps, clic derecho en el sitio y pulsa los números: se copian las coordenadas), el tamaño, la distancia entre puntos y el zoom. Dibuja la cuadrícula y te dice el coste, sin gastar nada.
5. Ejecuta el **paso 3**: busca en cada punto (aquí sí gasta) y te da el mapa. Pulsa un punto para ver quién sale primero ahí.
6. Descarga el Excel en el **paso 4**. La imagen del mapa, con el botón que hay debajo.

## Lo que no hace

- **No decide por ti.** Te dice dónde sale el negocio y quién le gana. Por qué le ganan (la categoría, las reseñas, la distancia, la web) y qué conviene cambiar primero depende de cada caso.
- **Es la foto de un momento.** Los resultados de Google Maps cambian con los días.
- **El zoom cambia el mapa.** Con uno alto, Google Maps solo enseña los negocios que están muy cerca de cada punto, y el mapa puede parecer peor de lo que es. Para una ciudad va bien el 13. Si en muchos puntos salen pocos negocios, el cuaderno te avisa.
- **Los resultados son de DataForSEO**, que los saca de Google Maps. El mapa de fondo es de OpenStreetMap y lo carga tu navegador. Lo que buscas va de tu Colab a DataForSEO; a mí no me llega nada.

Es una primera versión pública. Si echas algo en falta, abre una *issue*.

## ¿Lo quieres adaptado a tu empresa?

Si necesitas decidir qué cambiar en tu ficha o en tu web, o una herramienta pensada para tu caso, [cuéntamelo en dupavi.es](https://dupavi.es/recursos/mapa-cuadricula-seo-local/#formulario).

## Autor

Creado por:

- 🌐 Web: [https://dupavi.es](https://dupavi.es)  
- 💼 LinkedIn: [Eduard Pampalona Viladot](https://www.linkedin.com/in/eeduuu/)  
- ▶️ YouTube: [@dupavi](https://www.youtube.com/@dupavi)

<p align="left">
  <a href="https://dupavi.es" target="_blank"><img src="https://img.shields.io/badge/DUPAVI.ES-f97316?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Web dupavi.es" /></a> &nbsp; <a href="https://www.linkedin.com/in/eeduuu/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn - Eduard Pampalona Viladot" /></a> &nbsp; <a href="https://www.youtube.com/@dupavi" target="_blank"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube - DUPAVI" /></a>
</p>

## Licencia

MIT. Puedes usarlo, copiarlo y cambiarlo; solo tienes que mantener el aviso de autoría (archivo `LICENSE`).

Se ofrece tal cual, sin garantías. Cada uno responde del uso de su cuenta y de los datos.
