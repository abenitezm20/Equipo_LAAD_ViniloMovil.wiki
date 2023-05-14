## Actas Reuniones:

Acta Reunión W5 [02/05/2023](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11415716/Acta.Reunion.-.2023-05-02.pdf)

Acta Reunión W6 [08/05/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/EQZoy8lbBgJMqdHecFipscwBhNksAtyqk6FPhCfWXx2sWg?e=98dWin)

***

## Avance aplicación (APK)
El APK generado es a partir de la rama dev mientras termina la iteración y se genera la entrega completa con release.
[APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_ochoas_uniandes_edu_co/ETBJZWHl1hdLjcfPIEti30YBO_81qy1pp2qS-ovkox9htQ?e=uh8h0n)

***

## Diseño arquitectónico
Continuando con el desarrollo de la aplicación móvil en esta segunda iteración, se agregan tres historias de usuario nuevas para un total de cinco:

* HU01 Consultar catálogo de álbumes
* HU02 Consultar la información detallada de un álbum
* HU03 Consultar listado de artistas
* HU05 Consultar listado de coleccionistas
* HU06 Consultar la información detallada del coleccionista

El siguiente diseño arquitectónico contiene las HU listadas anteriormente incluyendo el diagrama de componentes, paquetes y clases:

### Diagrama de componentes
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/0e99b67e-d7e4-4d4d-8260-8085dfaa0955)

### Diagrama de paquetes
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/85497f46-5f2c-4295-bb13-973ef5cfa3ba)

### Diagrama de clases
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111323164/93df5165-0428-4e3b-b1f7-f65a13840c51)

***

## Estrategia de pruebas automatizadas
La estrategia de pruebas se plantea en el siguiente [enlace](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11415759/Estrategia.de.pruebas.-.Segundo.Spring.pdf)

Los resultados de las pruebas con Expresso fueron los siguientes:

Pruebas en Dispositivo Emulado

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/81becbf2-ca78-4f24-be73-83b9c2e14664)

Pruebas en Dispositivo Fisico Android

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/54aef254-44ab-4b50-8b31-e8cbc2baa927)

***

## Micro Optimizaciones
Las micro optimizaciones realizadas en la aplicación móvil se pueden encontrar en la rama [feature/Optimizaciones](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/tree/feature/Optimizaciones)

Se realizó la inspección del código de la aplicación ajustando las siguientes observaciones para tener un mejor rendimiento y ser más eficientes con el consumo de los recursos de los dispositivos donde se instala la aplicación:

### Performance
* Overdraw: Painting regions more than once: Se ajusta la aplicación para utilizar un color de fondo como tema y no sobre pintar en cada actividad o fragmento.
* Unused resources make applications larger and slow down builds: Se eliminan recursos como strings, colores, dimensiones, layouts y objetos no utilizados por la aplicación.

### Internationalization
* Padding and margin symmetry: Ajustes de textos que tienen margen para tener simetría al imprimir en las listas de información.
* Hardcoded text: Creación de strings como recursos.

### Accessibilidad
* contentDescription: Agregar el tag android:contentDescription en las imagenes para favorecer la accesibilidad de la aplicación

***

## Perfilamiento
Una vez realizadas las micro optimizaciones se procede a realizar un perfilamiento de la aplicacion, para verificar el comportamiento a nivel de CPU, Memoria y Energia.

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/7cd5c52f-c086-40ef-88f3-6a408035d0d9)
