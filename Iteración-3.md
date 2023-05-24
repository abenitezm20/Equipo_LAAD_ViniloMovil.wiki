## Actas Reuniones:
Acta Reunión W7 [16/05/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/EdtjDTGxKfBBpGSVdG6gaqcBBGMel87CcLY8kYd9To25TQ?e=YxKcPu)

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
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/206248fe-9f89-48ac-976a-8f61a0ba6e60)

### Diagrama de paquetes
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/3110fb40-7125-425c-9afc-0d4174470f1b)

### Diagrama de clases
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/4ac729b4-3088-4cd5-8cc3-1437d5c06f7e)

***
## Estrategia de pruebas
La estrategia de pruebas se plantea en el siguiente enlace


***
## Micro Optimizaciones
Las micro optimizaciones realizadas en la aplicación móvil se pueden encontrar en la rama [feature/Optimizaciones2](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/tree/feature/Optimizaciones2)

Se realizó la inspección del código de la aplicación ajustando las siguientes observaciones para tener un mejor rendimiento y ser más eficientes con el consumo de los recursos de los dispositivos donde se instala la aplicación:

### Performance
* Overdraw: Painting regions more than once: Se ajusta la aplicación para utilizar un color de fondo como tema y no sobre pintar en cada actividad o fragmento.
* Unused resources make applications larger and slow down builds: Se eliminan recursos como strings, colores, dimensiones, layouts y objetos no utilizados por la aplicación.

### Internationalization
* Hardcoded text: Creación de strings como recursos.

### Usabilidad
* Missing inputType: Se agregan los tipos de entrada para mejorar la usabilidad y optimizar los teclados de entrada

