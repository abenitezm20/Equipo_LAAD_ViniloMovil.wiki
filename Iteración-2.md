## Actas Reuniones:

Acta Reunión W5 [02/05/2023](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11415716/Acta.Reunion.-.2023-05-02.pdf)

Acta Reunión W6 [08/05/2023](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/EQZoy8lbBgJMqdHecFipscwBhNksAtyqk6FPhCfWXx2sWg?e=98dWin)

***

## Aplicación (APK)

_**Nota:**_ _Si ya cuenta con la aplicación instalada por favor desinstalarla, esto para evitar errores en la nueva instalación._
[APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_ochoas_uniandes_edu_co/EbeuSSHAkJlDrc7eRorhOCoB8T-aUhJwnFxx_Skwde_LyQ?e=wgVoSv)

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
La estrategia de pruebas se plantea en el siguiente [enlace](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/files/11473790/Estrategia.de.pruebas.-.Segundo.Sprint.pdf)



Los resultados de las pruebas con Expresso fueron los siguientes:

Pruebas en Dispositivo Emulado

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/52771e73-7955-4686-9641-9c6ebfb172a0)

Pruebas en Dispositivo Fisico Android

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/6985a4c9-d273-4953-b272-ce022cfaf123)


### Pruebas de reconocimiento con Firebase Testlab
Tambien se ejecutaron las pruebas de reconocimiento de la interfaz grafica de la aplicación movil
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/d0a0a42c-9cac-44d7-9157-38906f083405)

Registro de Reconocimiento
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/36f55de8-d1ce-4ff1-8902-e2548abec345)

Rendimiento del dispositivo durante la prueba
![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/a617913b-bf54-4f7b-a11b-c2cea014e0e1)

Por ultimo, se deja rastro de la prueba realizada en el siguiente [Video](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/f56203bf-7abf-4638-b534-de689449d3d7)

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
Una vez realizadas las micro optimizaciones se procede a realizar un perfilamiento de la aplicacion, para verificar el comportamiento a nivel de CPU, Memoria y Energia en diferentes dispositivos. El resultado en el presente [Informe](https://uniandes-my.sharepoint.com/:b:/g/personal/a_benitezm_uniandes_edu_co/EZ3CMdsA8uBPqtaKofwn77sBuwdJj41BfeD0o0JP-iGPkg?e=CaFzta)

***
## Burn Down Chart
A continuación podemos observar que el cierra de las tres HU planeadas para la iteración 2 se realizo el día domingo de la cuarta semana, esto debido a la dependencia que existia entre las HU, por lo que el desarrollo de las actividades eran secuenciales segun cada integrante iba culminando. Adicional a esto, en la semana 3 se incorporaron items adicionales para las pruebas y el perfilamiento que no estaban en las actividades adicionales pero que hacian parte de las historias como tal. A pesar de dicha dependencia se logro la realización de cada una de las actividades y por ende el cierre de las HU planeadas para el Spring.

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/5446d0c5-4231-46a7-b0a0-b306227eed75)




## Reflexión de la estimación
La iteración 2 estaba compuesta por el desarrollo de las siguientes historias:
* HU002 - Consultar Información Detallada de un Album 
* HU005 - Consultar listado de Coleccionistas
* HU006 - Consultar Información Detallada de Coleccionista
 

Para el desarrollo de estas HU se definieron de manera general 13 actividades las cuales desarrollaton el avance de producto, se corrigieron issues y se mejoro el consumo de memoria segun los test realizados. Respecto a la estimación, se desarrollo la HU Base que es Hu002, la estimación de 5PHU fue la correcta ya que implicaba un esfuerzo adicional aun cuando ya la base del producto estaba construida, de la misma manera la HU006 que tenia los mismos 5PHU fue correcta por que tenia una dificultad similar. Por ultimo la Hu005 de 3PHU su desarrollo fue menos complejo que la HUBase por lo que tambien su estimacion fue correcta. En general las estimacion fueron acertadas e incluso permitio adicionar actividades productos de las pruebas y del afinamiento realizado.


### Retrospectiva Iteración 2

Enlace [Miro](https://miro.com/app/board/uXjVMH4pVRY=/?share_link_id=95353937779)

![image](https://github.com/abenitezm20/Equipo_LAAD_ViniloMovil/assets/111475768/2ab1e171-7bd3-4639-abf1-472ddc0ff0a8)

