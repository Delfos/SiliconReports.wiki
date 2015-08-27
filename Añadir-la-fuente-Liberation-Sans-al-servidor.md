Para evitar que se produzca el siguiente error al cargar los informes:

    `java.awt.FontFormatException:java.lang.NullPointerException`

Error debido a que no se encuentra la fuente **Liberation Sans**, hay que incluir esta fuente en el servidor y hacerla accesible para la JVM.

Para esto se añaden las fuentes **ttf** al directorio **`/usr/share/fonts/TTF`** del servidor y se incluyen en la JVM a través de la variable del sistema **JAVA_FONTS**.


