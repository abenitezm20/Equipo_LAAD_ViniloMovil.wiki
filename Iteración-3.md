## Actas Reuniones:
Acta Reunión W7 [16/05/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/EdtjDTGxKfBBpGSVdG6gaqcBBGMel87CcLY8kYd9To25TQ?e=YxKcPu)

Acta Reunión W8 [23/05/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/Edim_D6PuNNNlfCxfgDwD00BerL4CkrjKQqObo7r0oGEAQ?e=7jfuXC)

***
## Aplicación (APK)
_**Nota:**_ _Si ya cuenta con la aplicación instalada por favor desinstalarla, esto para evitar errores en la nueva instalación._
[APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_ochoas_uniandes_edu_co/Ed0IyTmnl9pIi9sXG3C03IABxjC7DU3w26TKTSWJl2RHng?e=viHtWQ)

***

## Diseño arquitectónico
Continuando con el desarrollo de la aplicación móvil en esta tercera iteración, se agregan tres historias de usuario nuevas para un total de ocho:

* HU01 Consultar catálogo de álbumes
* HU02 Consultar la información detallada de un álbum
* HU03 Consultar listado de artistas
* HU04 Consultar la información detallada de un artista
* HU05 Consultar listado de coleccionistas
* HU06 Consultar la información detallada del coleccionista
* HU07 Crear un álbum
* HU09 Comentar un álbum

El siguiente diseño arquitectónico contiene las HU listadas anteriormente incluyendo el diagrama de componentes, paquetes y clases:

### Diagrama de componentes
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111399963/29c39196-b4f3-46e6-97c8-2b88fb790879)


### Diagrama de paquetes
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111399963/e6e7b7aa-cd4a-4bf7-a2d3-51bbb928eb5a)

### Diagrama de clases
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111399963/587413cf-78d0-4a6c-befd-c138cdbaf9e3)


***
## Estrategia de pruebas
La estrategia de pruebas se plantea en el siguiente [enlace](https://uniandes-my.sharepoint.com/:w:/r/personal/d_ochoas_uniandes_edu_co/Documents/M%C3%B3viles/Entrega%203/Estrategia%20pruebas.docx?d=wcd2f6cbca7cf40bd92095a98922abb5e&csf=1&web=1&e=b1Sypa)

Durante la ejecución de las pruebas se encontraron los siguientes errores:
* Botón sin ninguna acción [34](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/34)
* Fecha artistas sin formato [35](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/35)
* Descripción álbum no tiene scroll [39](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/39)
* Detalle coleccionista sin scroll [44](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/44)
* No se puede visualizar detalle de álbum creado [52](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/52)
* No se visualiza el botón crear álbum [54](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/issues/54)


Los resultados de las pruebas con Expresso fueron los siguientes:

Pruebas en Dispositivo Emulado

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/0a16c41a-6d32-415e-8ea1-3d9440242a0e)

Pruebas en Dispositivo Fisico Android

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/af262a26-6483-485f-9f32-7bba917e47a1)

### Pruebas de reconocimiento con Firebase Testlab
Tambien se ejecutaron las pruebas de reconocimiento de la interfaz grafica de la aplicación movil
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/701775ea-e62e-4253-9803-343de4072524)

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/a19ba353-53fb-4788-af22-3f8554c00fe2)

Registro de Reconocimiento

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/fb3de925-f95a-4c31-9878-e5859b8212a9)

Rendimiento del dispositivo durante la prueba
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/ae736651-3bad-4014-a0d0-8dac21cb3e20)

Revisión de accesibilidad durante la prueba
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/081fa78b-6aa9-4068-b704-f88d52b78282)


***
## Buenas prácticas y micro optimizaciones
Las micro optimizaciones realizadas en la aplicación móvil se pueden encontrar en la rama [feature/Optimizaciones2](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/tree/feature/Optimizaciones2)

Se realizó la inspección del código de la aplicación ajustando las siguientes observaciones para tener un mejor rendimiento y ser más eficientes con el consumo de los recursos de los dispositivos donde se instala la aplicación:

### Performance
* Overdraw: Painting regions more than once: Se ajusta la aplicación para utilizar un color de fondo como tema y no sobre pintar en cada actividad o fragmento.
* Unused resources make applications larger and slow down builds: Se eliminan recursos como strings, colores, dimensiones, layouts y objetos no utilizados por la aplicación.

### Internationalization
* Hardcoded text: Creación de strings como recursos.

### Usabilidad
* Missing inputType: Se agregan los tipos de entrada para mejorar la usabilidad y optimizar los teclados de entrada

### Buenas prácticas
Adicional a las optimizaciones realizadas y con el fin de continuar con el mejoramiento y el buen uso de los recursos se realizaron las siguientes practicas:
* Uso de la herramienta Glide para manejar cache con las imágenes utilizadas por la aplicación. Esto evita el uso de red, baja el consumo de energía y aprovecha de mejor forma la memoria.
* La aplicación utiliza el patrón repositorio y el uso de Room para reducir el consumo de los servicios REST expuestos por el backend creando tablas que almacenan la información obtenida.
* Se implementa Service Adpater para encapsular los consumos del API Rest del backend
* Para evitar ANRs se utilizaron corutine para manejar de forma asíncrona la comunicación con el backend.


***
## Reporte accesibilidad

Mediante la aplicación “Prueba de accesibilidad” desarrollada por Google, se escanea la aplicación con el fin de analizar la interfaz de usuario y ajustar las características que recomiendan para mejorar la accesibilidad.

Para realizar el análisis solo basta con instalar la [aplicación](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor&hl=es_CO&gl=US) directamente desde la tienda, habilitar los permisos requeridos y navegar por la aplicación. Durante esto la aplicación tomará capturas y realizará el reporte con las recomendaciones. Dentro de las recomendaciones se ajustó el nivel de contraste y tamaños en los elementos de la aplicación.

Los reportes realizados los puedes ubicar aquí:
* [Pruebas Accesibilidad álbumes](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11560416/pruebas.accesibilidad.albumes.zip)
* [Pruebas Accesibilidad Globales](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11585059/pruebas.accesibilidad.globales.zip)



Los ajustes realizados se pueden observar en la rama [feature/AccesibilidadAlbumes](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/tree/feature/AccesibilidadAlbumes)

## Perfilamiento
Una vez realizadas las micro optimizaciones se procede a realizar un perfilamiento de la aplicacion, para verificar el comportamiento a nivel de CPU, Memoria y Energia en diferentes dispositivos. El resultado lo podemos visualizar en el siguiente [Reporte Perfilamiento Vinilo App.pdf](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11585010/Reporte.Perfilamiento.Vinilo.App.pdf)


