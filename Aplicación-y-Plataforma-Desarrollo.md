# GISRED Android Wiki

## Índice - Summary 

[[Plataforma de desarrollo|https://github.com/CHQGIT/android_gisred/wiki/Aplicación-y-Plataforma-Desarrollo#plataforma-de-desarrollo]] 

[[Aplicacion GISRED|https://github.com/CHQGIT/android_gisred/wiki/Aplicación-y-Plataforma-Desarrollo#aplicacion-gisred]] 



## Plataforma de desarrollo 
***

_En ésta sección se listan las versiones y las librerías usadas en la plataforma de desarrollo que se utilizaron para la creación y codificación del proyecto._

+ __Android Studio__
  - version: 2.2.1
  - sdk version: 24
  - tools version: 24.0.3
  
+ __Package Information__
  - package name: cl.gisred.android
  - minimun sdk: 18
  - version code: 24
  - version name: 1.2.0

+ __Libraries and Dependencies__
  - com.android.support:appcompat-v7:24.2.1
  - com.android.support:cardview-v7:24.2.1
  - com.android.support:design:24.2.1
  - com.esri.arcgis.android:arcgis-android:10.2.8-1
  - com.android.support:support-v4:24.2.1
  - com.getbase:floatingactionbutton:1.10.1
  - /libs/customviews.jar
  - https://esri.bintray.com/arcgis
  
## Aplicacion GISRED
***

_En ésta sección se listan los permisos necesarios para ejecución en android, y se describen los módulos disponibles en el aplicativo._

+ __Permisos del dispositivo__
  - android.permission.INTERNET
  - android.permission.ACCESS_FINE_LOCATION
  - android.permission.ACCESS_COARSE_LOCATION
  - android.permission.CHANGE_NETWORK_STATE
  - android.permission.ACCESS_NETWORK_STATE
  - android.permission.ACCESS_LOCATION_EXTRA_COMMANDS
  - android.permission.CAMERA
  - android.permission.CHANGE_WIFI_STATE
  - android.permission.ACCESS_WIFI_STATE
  - android.permission.READ_EXTERNAL_STORAGE
  - android.permission.WRITE_EXTERNAL_STORAGE
  - android.permission.READ_PHONE_STATE
  
+ __Módulos (Activities)__
  - SplashActivity
    - Pantalla de inicio del aplicativo GISRED, recupera las credenciales guardadas en el dispositivo, y carga los permisos y accesos para usar módulos y widgets del sistema.
  - LoginActivity
    - Pantalla de inicio de sesión, pide y guarda las credenciales de usuario del dispositivo, además carga los permisos y accesos para usar módulos y widgets del sistema.
  - EmpActivity
    - Pantalla de menú de selección de empresa, la cual dependiendo los permisos y accesos cargados, muestra las diferentes opciones del usuario para operar sobre una empresa o filial.
  - MainActivity
    - Pantalla de menú de módulos disponibles para el usuario, los cuales dependen de la empresa seleccionada, los permisos y accesos cargados. Los módulos disponibles son:
      - Standard
      - Ingreso Clientes
      - Protocolo Inspeccion
      - Lectores
      - Interrupciones
      - Telemedida
      - Alumbrado Publico
  - StandardActivity
    - Pantalla de uso del módulo Standard, en el cuál el usuario puede ver y consultar las capas de información en un mapa dinámico, puede ver datos clientes, postes, direcciones, alimentadores, redes, subestaciones, etc. Cuenta con una opción de búsqueda, de visualización de mapas, y de capas. Opcionalmente, permite la localización mediante GPS, ver datos en pantalla flotante y una opción de enrutamiento para saber donde y como dirigirse de acuerdo al punto consultado. Éste módulo es la base de los otros módulos mas avanzados.
  - MapsActivity
    - Pantalla de uso del módulo Ingreso Clientes, en el cuál el usuario puede agregar nuevos clientes, postes y direcciones al sistema, dependiendo de los privilegios de acceso dados por la administración del sistema. el módulo también cuenta con el módulo Standard y es base de otros módulos mas complejos.
  - 

