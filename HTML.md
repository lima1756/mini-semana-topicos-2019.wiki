# HTML

Para referencia rápida de las étiquetas de HTML ver esta [cheat sheet](https://websitesetup.org/wp-content/uploads/2014/02/HTML-CHEAT-SHEET.png)

## Indice

* [Acerca del lenguaje](#Acerca-Del-Lenguaje)
* [Head](#Head)
* [Body](#Body)
* [Titulos](#Titulos)
* [Parrafos](#Parrafos)
* [Divs](#Divs)
* [Imagenes](#Imagenes)
* [Videos](#Videos)
* [Figure](#Figure)
* [Script](#Script)
* [Hipervinculos](#Hipervinculo)
* [Clases](#Clases)
* [Ids](#Ids)

## Acerca del lenguaje

HTML es un lenguaje de marcado que se utiliza para el desarrollo de páginas de Internet. Se trata de la sigla que corresponde a HyperText Markup Language, es decir, Lenguaje de Marcas de Hipertexto, que podría ser traducido como Lenguaje de Formato de Documentos para Hipertexto. [Obtenido de: Definicion.de](https://definicion.de/html/)

## Head

La étiqueta head en javascript es una etiqueta que contiene toda la información de la página que describen su contenido y hace referencia a otros archivos como el de diseño o de programación.

Una página web que tiene un head bien definido suele ser preferenciada por los buscadores.

```html
<Head>Aqui va toda la información de la página web</Head>
```

La información que contiene esta etiqueta puede ser:

```html
<Title>Aqui va el título de tu página</Title>
<Meta Propiedad_que_se_cambia=los_valores_que_toma>
<Link rel="tipo_de_cosa" href="ubicacion_del_archivo.css|ico"> <!--Este se usa para hojas de estilo -->
<script>Aqui se puede escribir codigo javascript<script>
<script src="aqui_va_la_direccion_de_la_ubicacion_del_archivo.js"></script>
```


## Body

La étiqueta body es la que contiene toda el contenido de la página web. Es con lo que interactua el usuario directamente. Las etiquetas son:

```html
<Body></Body>
```

## Titulos

Se usan para definir titulos, las etiquetas son:

```html
<h#><h#>
```

Donde esta el simbolo # se establece el nivel del titulo, donde 1 es el de mayor importancia.

## Parrafos

Se usa para la definición de parrafos, las etiquetas son:

```html
</p><p>
```

Separan parrafos unos de otros, si se usa enter para intentar separarlos no funciona. Se puede usar la etiqueta:

```html
</br>
```

Para hacer el salto de linea pero no es lo más recomendado.

## Divs

Los divs se usan para agrupar contenidos de una misma naturaleza, se pueden anidar, se usan mucho para el diseño donde cada agrupación tiene diseño asignado.

Su etiqueta es:

```html
<div></div>
```

## Imagenes

Las imagenes se incluyen dentro de las páginas web con las etiquetas:

```html
<img src="ubicacion_del_archivo.png"/>
```

## Videos

Esta étiqueta se usa para inserta videos en la página web:

```html
<video src="ubicación_archivo.mp4" autoplay></video>
```

## Figure

Este tag representa que lo que contenga es una unidad (una figura total).

```html
<figure></figure>
```

## Script

Los scripts son bloques limitados por etiquetas que permiten escribir codigo JS dentro del mismo codigo HTML.

```html
<script>Aqui se puede escribir codigo javascript</script>
```

## Hipervinculos

Los hipervinculos se representan mediante la etiqueta:

```html
<a href="hipervinculo a donde direcciona"></a>
```

Esto permite cambiar la página web actual.

## Clases

Las clases no son étiquetas en html, si no propiedades de las étiquetas que nos permite catalogar las mismas etiquetas. Estas agrupaciones se usan principalmente para manejar el diseño de todos los elementos que contengan esa etiqueta.

```html
<tag class="nombre_de_la_clase"></tag>
```

## Ids

El Id es una propiedad que se usa para identificar etiquetas de manera única dentro de todo nuestro documento html. Esto se puede usar también para el diseño, pero su principal uso es para alterar el HTML desde JS.

```html
<tag id="nombre_de_la_clase"></tag>
```