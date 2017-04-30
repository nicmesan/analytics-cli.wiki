# Acciones:

Los nombres de las acciones, en lo posible, deben ser de la forma

`[identificación de la accion]-[verbo]`

El verbo debe ser lo mas explicativo posible con respecto a la acción. 
Sin embargo, las convenciones para el verbo son:

*- filter*  
La acción realiza principalmente un filtro de keywords.

*-remove*  
La acción realiza remueve keywords dentro de las ksets.

*-save*  
La acción descarga y guarda ksets de un endpoint remoto.


## Ejemplos:

business-filter  
product-filter  
negative-ksets-filter  
stopwords-filter  
pages-save  
all-ksets-save  

# Rutas:

Las rutas serán de la forma

`'[modulo/]accion/:clientId'`

donde módulo hace referencia a si la ruta utiliza en su mayor parte un módulo en particular.

Ej:
product-filter/:clientId  
google-api/pages-save/:clientId  

# Terminos generales:

ksetString ---> String con multiples keywords.  Ej 'el perro bien'  
keywordString ---> String con una keyword. Ej. 'perro'  
pageUrl ---> String con una url que representa una pagina del cliente.  

kset ---> Objeto que representa un kset y sus propiedades.  Ej.  {kset: 'el perro bien', ...}  
keyword ---> Objeto que representa un keyword y sus propiedades. Ej. {keyword: 'perro', ...}  
page ---> Objeto que representa una page del cliente y sus propiedades. Ej. {pageUrl: 'abc.com/x', ...}  

Para vectores de estos elementos, se realizara el append de List al final del a variable:  

Ej: keywordStringList ---> ['el','perro','bien'];  
Ej: pageList [page1, page2, page3, ...] donde pageN es una page.  

**NOTA**: Si las keywords tienen un atributo especial, es igual pero con el atributo detras, ejemplo, un vector de negative keywords seria negativeKeywordList.  
**NOTA**: Las listas siempre deben tener el elemento en singular (ej. ksetList, nunca ksetsList).

