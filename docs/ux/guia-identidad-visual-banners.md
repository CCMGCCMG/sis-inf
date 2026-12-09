# Guía de identidad visual para banners y badges

## 1. Objetivo

Establecer criterios visuales para mantener la coherencia de los banners institucionales y las insignias (*badges*) utilizadas en `README.md` y `README.en.md`.

La guía define recomendaciones para el uso de las variantes de los banners según el tema de GitHub, la selección de colores, el estilo de las insignias, los textos alternativos y la optimización de los archivos SVG.

## 2. Banners institucionales

El repositorio dispone de dos variantes del banner institucional:

| Archivo | Uso |
| --- | --- |
| `assets/banner-claro.svg` | Tema claro de GitHub. |
| `assets/banner-oscuro.svg` | Tema oscuro de GitHub. |

Ambas variantes conservan la identidad SIS-INF, pero utilizan fondos, textos y colores de acento diferentes para mantener la legibilidad en cada tema.

### 2.1. Paleta visual

Los colores de referencia se obtienen de los SVG existentes. No representan una paleta independiente que deba aplicarse obligatoriamente a todos los elementos del repositorio.

#### Variante clara

| Elemento | Color | Código HEX |
| --- | --- | --- |
| Fondo inicial | Gris muy claro | `#F6F8FA` |
| Fondo final | Gris claro | `#EAEEF2` |
| Texto principal | Gris oscuro | `#1F2328` |
| Texto secundario | Gris medio | `#57606A` |
| Acento institucional | Azul | `#0969DA` |
| Borde | Gris | `#D0D7DE` |

#### Variante oscura

| Elemento | Color | Código HEX |
| --- | --- | --- |
| Fondo inicial | Negro azulado | `#0D1117` |
| Fondo final | Gris azulado oscuro | `#161B22` |
| Texto principal | Blanco azulado | `#F0F6FC` |
| Texto secundario | Gris azulado | `#8B949E` |
| Acento principal | Azul claro | `#58A6FF` |
| Acento complementario | Azul | `#1F6FEB` |
| Azul de acento adicional | Azul | `#388BFD` |
| Borde | Gris oscuro | `#30363D` |

Los nuevos banners deben mantener una combinación de fondo y texto que permita distinguir claramente la información principal y secundaria.

### 2.2. Reglas de contraste

Para conservar la legibilidad en los temas claro y oscuro de GitHub, se deben considerar las siguientes recomendaciones:

- En el tema claro, utilizar fondos claros con textos oscuros y acentos suficientemente contrastantes.
- En el tema oscuro, utilizar fondos oscuros con textos claros y acentos visibles.
- Evitar utilizar texto oscuro sobre fondos oscuros o texto claro sobre fondos claros.
- No depender únicamente del color para transmitir información.
- Comprobar el contraste de los textos y elementos importantes antes de incorporar una nueva variante.

Como referencia de accesibilidad, se recomienda cumplir los criterios WCAG 2.2 nivel AA:

| Elemento | Contraste mínimo |
| --- | --- |
| Texto normal | 4.5:1 |
| Texto grande | 3:1 |
| Componentes gráficos e indicadores visuales relevantes | 3:1 |

Los valores deben comprobarse sobre los fondos reales del diseño. Las transparencias, los gradientes y las imágenes pueden modificar el contraste final.

### 2.3. Uso de variantes según el tema

Para mostrar automáticamente el banner correspondiente al tema seleccionado por el usuario en GitHub, se debe utilizar el elemento HTML `<picture>` con el atributo `media` y la característica `prefers-color-scheme`.

Ejemplo recomendado:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sis-inf/sis-inf/dev/assets/banner-oscuro.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sis-inf/sis-inf/dev/assets/banner-claro.svg">
  <img src="https://raw.githubusercontent.com/sis-inf/sis-inf/dev/assets/banner-claro.svg" alt="Banner institucional de la Carrera de Ingeniería de Sistemas e Informática - UTO" width="100%">
</picture>
```

Reglas de uso:

1. La variante oscura debe declararse para `prefers-color-scheme: dark`.
2. La variante clara debe declararse para `prefers-color-scheme: light`.
3. El elemento `<img>` debe incluir una imagen de respaldo para los casos en los que no se aplique ninguna de las condiciones anteriores.
4. El atributo `alt` debe describir el contenido y la finalidad del banner.
5. Las rutas deben apuntar a los archivos existentes dentro de `assets/`.
6. Se debe mantener el mismo patrón en `README.md` y `README.en.md`, adaptando el texto alternativo al idioma correspondiente.

GitHub puede limitar o sanitizar determinados elementos HTML. Por ello, se debe comprobar que el banner se muestre correctamente en la vista del repositorio y en ambos temas.

## 3. Identidad visual de los badges

Los badges de Shields.io permiten presentar cifras, tecnologías, estados y otros datos del proyecto de manera compacta.

Para mantener una apariencia uniforme, se recomienda utilizar criterios comunes en todas las insignias incorporadas al perfil institucional.

### 3.1. Estilo unificado

Se deben seguir estas recomendaciones:

- Utilizar preferentemente el estilo predeterminado de Shields.io para conservar una apariencia consistente.
- Mantener una paleta de colores coherente. El azul `blue` es el color de referencia utilizado actualmente en las insignias del README.
- Utilizar logotipos únicamente cuando ayuden a identificar una tecnología o servicio.
- Cuando se utilice un logotipo, mantener un color que permita distinguirlo del fondo de la insignia.
- Evitar combinar estilos, colores y tamaños diferentes sin una justificación visual.
- Mantener los textos breves para facilitar su lectura.
- No utilizar colores como único medio para comunicar un estado o resultado.

### 3.2. Ejemplo de implementación

Ejemplo ilustrativo de una insignia de tecnología utilizando Shields.io:

```html
<img
  src="https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white"
  alt="Python 3.12">
```

En este ejemplo se utiliza el color azul como referencia y un texto alternativo que permite identificar la información sin depender de la imagen.

Los parámetros deben adaptarse al contenido de cada insignia, manteniendo la coherencia visual del conjunto.

## 4. Accesibilidad de las imágenes

Todos los banners y badges que transmitan información deben disponer de un atributo `alt` descriptivo.

### 4.1. Textos alternativos

El texto alternativo debe:

- Describir brevemente la información representada.
- Identificar la tecnología, cifra o estado mostrado cuando corresponda.
- Evitar expresiones innecesarias como «imagen de» o «badge de».
- No repetir información que ya esté expresada de manera inmediata en el texto.
- Mantenerse actualizado cuando cambie el contenido de la imagen.

Ejemplos:

| Elemento | Texto alternativo recomendado |
| --- | --- |
| Banner claro u oscuro | `SIS-INF: Ingeniería de Sistemas e Ingeniería Informática, FNI - UTO` |
| Insignia de JavaScript | `JavaScript: 24.8%` |
| Insignia de Python | `Python: 23.6%` |
| Insignia de licencia | `Licencia MIT` |

Cuando una imagen sea exclusivamente decorativa y no aporte información adicional, se puede utilizar `alt=""` para evitar que los lectores de pantalla anuncien contenido innecesario.

### 4.2. Enlaces con imágenes

Cuando un badge o banner se utilice como enlace, su texto alternativo debe permitir comprender el propósito del enlace.

Se debe evitar que el lector de pantalla anuncie únicamente el nombre del archivo o una descripción genérica de la imagen.

## 5. Optimización y peso de los archivos SVG

Los banners deben mantenerse optimizados para reducir el tiempo de carga y evitar recursos innecesariamente pesados.

Se establece como recomendación un peso máximo de **100 KB por archivo SVG**.

Para cumplir esta recomendación:

1. Eliminar comentarios y elementos innecesarios cuando no afecten la comprensión o el mantenimiento del archivo.
2. Evitar metadatos y definiciones que no se utilicen.
3. Reutilizar gradientes y elementos gráficos cuando sea posible.
4. Evitar incorporar imágenes rasterizadas innecesarias dentro del SVG.
5. Mantener el código legible y válido.
6. Comprobar que la optimización no altere la apariencia del banner.

El límite de 100 KB es una referencia interna de optimización, no una restricción específica de GitHub.

Los archivos actuales `assets/banner-claro.svg` y `assets/banner-oscuro.svg` se encuentran por debajo de este límite.

## 6. Revisión antes de incorporar cambios

Antes de agregar o modificar banners y badges, se recomienda comprobar los siguientes aspectos:

- [ ] Se utiliza la variante de banner correspondiente al tema claro u oscuro.
- [ ] Los colores mantienen un contraste adecuado.
- [ ] El patrón `<picture>` conserva las condiciones de `prefers-color-scheme`.
- [ ] Los textos alternativos describen correctamente las imágenes.
- [ ] Los badges mantienen un estilo visual uniforme.
- [ ] Los archivos SVG se encuentran dentro del peso recomendado.
- [ ] Los recursos se visualizan correctamente en GitHub.
- [ ] La presentación se comprueba en los temas claro y oscuro.

## 7. Referencias

- [Banners institucionales: tema claro](../../assets/banner-claro.svg).
- [Banners institucionales: tema oscuro](../../assets/banner-oscuro.svg).
- [README del proyecto](../../README.md).
- [README en inglés](../../README.en.md).
- [Shields.io](https://shields.io/).
- [Documentación de MDN: elemento picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture).
- [Documentación de MDN: prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme).
- [Pautas de accesibilidad WCAG 2.2](https://www.w3.org/TR/WCAG22/).
