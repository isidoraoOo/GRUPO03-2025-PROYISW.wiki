La sección se compone de tres partes: las dos primeras describen 3 casos de prueba por cada endpoint, mientras que la tercera presenta el registro de su ejecución utilizando el framework _unittest_. <br> 

## Traducción Manual
Endpoint: “https://api.cognitive.microsofttranslator.com/translate”

**Casos de prueba positivos:** <br>
_Traducción básica_

> Input:
> + body = [{"text": "Hello, world!"}]
> + params =  {"from": "en", "to": ["es"]}

> Salida esperada:
> + HTTPS 200
> + translations[0] contiene “hola”

> Contexto de ejecución:
> + Clave API válida.
> + Servicio de Azure operativo.

_Cadena vacía_
> Input:
> + body = [{"text": ""}]
> + params =  {"from": "en", "to": ["es"]}

> Salida esperada:
> + HTTPS 200
> + translations[0] contiene “” (cadena vacía)

> Contexto de ejecución:
> + Clave válida
> + La API reconoce textos vacíos.


**Caso de prueba negativo:** <br>
_Idioma inválido_
> Input:
> + body = [{"text": "Hello"}]
> + params["to"] = ["invalid"]

> Salida esperada:
> + HTTPS 400
> + Se espera el mensaje “error”.

> Contexto de ejecución:
> + Clave válida
> + API no soporta el idioma dado en el parámetro

***

## Traducción de Documentos 
Endpoint: “https://api.cognitive.microsofttranslator.com/doctranslation”

**Caso de prueba positivo:** <br>
_Documento PDF exitoso_
> Input:
> + Archivo binario PDF (ej: doc.pdf) con texto en inglés)

> Salida Esperada
> + HTTPS 202 (Aceptado)
> + URL para acceder al documento traducido

> Contexto de ejecución
> + Clave API válida
> + El documento no excede el tamaño aceptado por la API

**Casos de prueba negativo:** <br>
_Archivo no cargado_
> Input:
> + No se adjunta archivo.

> Salida Esperada
> + HTTPS 400 (Bad Request)
> + Mensaje de error que indica que no se ha cargado ningún documento.

> Contexto de ejecución
> + El servidor valida la ausencia del campo _document_ en la solicitud multipart.


_Archivo no reconocido_
> Input:
> + Archivo binario no soportado por la API (.exe, .zip)

> Salida Esperada
> + HTTPS 415 (Unsupported Media Type)
> + Mensaje que indica que no se soporta el tipo de texto

> Contexto de ejecución
> + El servicio valida el tipo de archivo antes de procesarlo.

***

## Capturas de Pantalla

_**Translate**_ <br>
![](https://i.postimg.cc/cJWSjVZc/Whats-App-Image-2025-05-20-at-17-54-56.jpg)

_**Document Translate**_ <br>
![](https://i.postimg.cc/KvLLDMYg/Screenshot-from-2025-05-20-21-59-44.png)