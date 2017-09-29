# _Linesmanager_ (Gestor de líneas), complemento para GLPI.

## Requisitos:
* GLPI. Si no conoces GLPI pasate por aquí: [http://glpi-project.org/](http://glpi-project.org/). O si prefieres puedes ir directamente al repositorio de _github_: [https://github.com/glpi-project/glpi](https://github.com/glpi-project/glpi)

## Pasos para instalar:
1. Descargue [Last Release](/jsamaniegog/linesmanager/releases/latest).
2. Descomprima la carpeta y súbala al servidor GLPI en la carpeta glpi/plugins/.
3. Vaya a la configuración de complementos(plugins) y presione **Instalar y Activar**.

## Configurar _linesmanager_:
Para poder asignar números a las líneas que asignemos a las fichas de inventario es necesario darlos de alta, para ello seguimos los siguientes pasos:
1. Ir a: Administración > Entidades, seleccionar la entidad deseada e ir a la pestaña «Gestor de líneas».
2. Introducir: «Nombre», «Rango desde», «Hasta» y la opción «Solo grupos de captura» dejarla en «No». Si además desea introducir un rango de números para los grupos de captura pondrá la opción «Solo grupos de captura» en «Sí». No olvide asignar la opción «Entidades hijas» según sus preferencias.
Una vez configurado esto ya puede asignar nuevas líneas a: teléfonos, ordenadores, dispositivos, equipos de red y software, en la pestaña «Líneas» de cada elemento. Además si dispone del plugin _Simcard_ también puede asignar líneas a las tarjetas SIM.

Además en Configuración > General, pestaña «Gestor de líneas» existen varias opciones para configurar ciertos aspectos del complemento. 

## Notas:
* Solo puede administrar líneas desde los elementos del inventario. Sin embargo el resto de elementos se pueden administrar desde Configuración > Desplegables como el resto de cosas.
* Si tiene la opción «Rellenar información de contacto de el activo (los campos usuario alternativo y número)» activada junto con el plugin Simcard la información de los campos será modificada al desasignar y asignar una SIM.
* Los registros de líneas tienen muchos campos y por ello si la pantalla no es lo suficientemente grande se ajustará apareciendo un _scroll _horizontal.
* Si establece el campo «V.I.P.» a «Sí» el registro aparecerá en color dorado.
* El histórico de los cambios sobre una línea se ve seleccionando la propia línea no en el histórico de la ficha.
* Si desea asignar el mismo número a dos líneas recuerde desactivar la opción «Filtrar valores usados».