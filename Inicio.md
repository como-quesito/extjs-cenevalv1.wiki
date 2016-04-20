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
        "charts",
        "ext-locale"
    ],

```

Una vez hecho esto vamos a construir el proyecto para que se descarguen

```bash
sencha app build
```

Después de esto puedes irte a la carpeta build y de allí buscar **production** y la carpeta **ApCeneval**, copia y pega esa carpeta en static de tu proyecto de spring-boot y verifica que tengas la pantalla de bienvenida.

Después puedes empezar a moitorear tu proyecto con
```bash
sencha app watch
```