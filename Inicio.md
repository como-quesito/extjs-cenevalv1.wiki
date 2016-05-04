# Configuracion inicial

Primero vamos a crear el proyecto con:
```bash
sencha -sdk /home/campitos/ext-6.0.1/ generate app ApCeneval ./ApCeneval
```

Una vez creado debemos movernos  a **atom**, el cual es mi editor favorito, alli vamos a abrir la carpeta donde contenemos nuestro proyecto, y vamos primero a agregar las dependencias de charts y de ext-locale (esta para la internacionalización) en la opción de **require**, esto es en archivo **app.json**.
Deberá de quedar tu configuración como sigue:
```json
"requires": [
        "font-awesome",
        "ext-locale",
        "charts"
    ],
      "locale": "es",

```
También es importante que en la etiqueta **"classic** de tu archivo **ap.json** tambien agregues el requerimiento de que se usara el locale, tal como se muestra en el siguiente fragmento de código.
```javascript
  "classic": {
        "js": [
            // Remove this entry to individually load sources from the framework.
            {
                "path": "${framework.dir}/build/ext-all-rtl-debug.js"
            }
        ],
        "requires": [
       "ext-locale"
   ]
    },
```
Una vez hecho esto vamos a construir el proyecto para que se descarguen

```bash
sencha app build
```

Después de esto puedes irte a la carpeta build y de allí buscar **production** y la carpeta **ApCeneval**, copia y pega esa carpeta en static de tu proyecto de spring-boot y verifica que tengas la pantalla de bienvenida.

Después puedes empezar a **watchear** tu proyecto con
```bash
sencha app watch
```

##Arquitectura básica
La aplicación que se genero contiene tres carpetas donde trabajaremos el proyecto
* app: En esta carpeta se trabajan los modelos, entre ellos las definiciones de clases y stores, asi como los Controllers
* build: Cada que generemos una aplicación aquis e generan los archivos listos a poner en producción
* classic: Aquí se encuentran básicamente las vistas, en ella se enlazan por medio de sus respectivos **requires** las dependencias a los modelos de la carpeta **app**.

Adaptando el esquema de las entidades del proyectos de **spring** vamos a generar la entidad para los profesores:
Para ellos nos vamos a la carpeta raíz de nuestra aplicación, en este caso la carpeta **ApCeneval** y en ella vamos a poner la siguiente linea en la terminal

```bash
sencha generate model Profesor id,login,password,nombre,paterno
```

En la carpeta **app/model** quedera un nuevo archivo **Profesor.js** como el siguiente
```javascript
Ext.define('ApCeneval.model.Profesor', {
    extend: 'Ext.data.Model',
    
    fields: [
        { name: 'id', type: 'auto' },
        { name: 'login', type: 'auto' },
        { name: 'password', type: 'auto' },
        { name: 'nombre', type: 'auto' },
        { name: 'paterno', type: 'auto' }

    ]
});
```

Igualmente para generar una vista deberás emitir el siguiente comando
```bash
sencha generate view FormularioX
```

Muchas veces es necesario tener por ejemplo una clase base distinta a la generada por defecto, la cual es un panel normal, por ejemplo, en algunos casos prácticos será indispensable tener un **tab.Panel**, para ello la vista se generarra como:

```bash
sencha generate view -base Ext.tab.Panel PanelsilloTabs
```
En ambos casos se va a generar la vista para poder usarlo en  tu contenedor principal **Main.js**  deberas aseignarle un **xtype** para invocarlo en un arreglo de **items**

## Creación del modelo para **Opcion** y **Reactivo**
Primero debemos generar el modelo de **Opcion**, ya que los reactivos contienen un arreglo de opciones, teniendose entonces como dependencia directa de **Reactivo**
Dentro de la raiz del proyecto principal de nuestro proyecto **ApCeneval** generamos un modelo por medio de la línea

```bash
sencha generate model Opcion titulo,acierto
```

Vamos a tener un archivo **js** generado en el paquete model de nuestro proyecto, debemos agregar un **alias** al modelo para poder identificarlo dentro de nuestra arquitectura en **ExtJS**, en este momento todavía no es necesario adecuado agergar el tipo de dato ni el proxy, pues **Opcion** es una dependencia a **Reactivo**, el archivo queda así:
```javascript
Ext.define('ApCeneval.model.Opcion', {
    extend: 'Ext.data.Model',
    alias:'opcion',
    
    fields: [
        { name: 'titulo', type: 'string' },
        { name: 'acierto', type: 'boolean' }

    ]
});

```

Para la generacion de reactivo procedemos emitiendo la linea
```bash
sencha generate model Reactivo tema,pregunta,retroalimentacion,urlimagen,opciones
```

Vamos a modificar el archivo, ya que debemos poner la dependencia a opciones y agregar el tipo de dato que se va a manejar, en este caso **json** y tambien la arquitectura, en este caso **REST**. El archivo debe de quedar como sigue

```javascript
Ext.define('ApCeneval.model.Reactivo', {
    extend: 'Ext.data.Model',
    requires:[
      'ApCeneval.model.Opcion'
    ]

    fields: [
        { name: 'tema', type: 'auto' },
        { name: 'pregunta', type: 'auto' },
        { name: 'retroalimentacion', type: 'auto' },
        { name: 'urlimagen', type: 'auto' },
        { name: 'opciones', type: 'Opcion' },

    ],
    proxy:{
      tye:'rest',
      url:'http://localhost:9999/reactivo',
      reader:{
        type:'json'
      }
    }
});
```



