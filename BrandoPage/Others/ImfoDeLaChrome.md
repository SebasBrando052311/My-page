##### **Especificaciones:**



ASUS CX1100CNA/C223NA headless con placa BABYMEGA



Intel Apollo Lake



**BIOS:** SPI Flash Winbond W25Q64FW o W25Q64JW



##### **Factores a tener en cuenta:**



**CUIDADO1**: el chip TPM es un hincha huevos

**CUIDADO2**: Si el chip TPM detecta un cambio de BIOS. La pc se vuelve un brick

**CUIDADO3**: Si esta el TPM ORIGINAL con el que vino la chrome de fabrica... se vuelve un brick. . . . . . . . . . Nota: este se activa una vez se enciende la computadora

**CUIDADO4**: Además todo se debe hacer SIN BATERIA PUESTA...

**CUIDADO5**: La firma digital se emitirá a los servidores después de conectarse a internet y cancela todo el plan, hasta te pone en peligro (legal)

**CUIDADO6**:





**Recuerda1**: estas cambiando la BIOS por medio de hardware, eso significa que no se volverá brick por protección de software

**Recuerda2**: La placa Babymega es de 1.8V ten cuidado con eso, al momento de usar un programador (CH341A\_FLASH de preferencia) usa los adaptadores requeridos

**Recuerda3**:







**VULNERABILIDAD** ⚠️: Mientras no estés conectado a internet, la firma digital aun no se emite a los servidores



PERO: Ten cuidado porque sigue ahi la firma digital, así que alejarse de toda conexión a internet hasta que no haya Chrome OS



ENTONCES EL OBJETIVO ES: Sacar Chrome Os sin conexión a internet, a la fuerza





##### **Paso a paso:**



###### *fase 1: evadir la seguridad*



**Paso1:** Formatear la Chromebook.

**Paso2**: Arreglar el otro puerto USB para poder trabajar sin batería y usar el HDMI a la vez.

**Paso3**: Desconectar la batería, sacarla por completo.

**Paso4**: PASO DE PRECAUCION sacar la BIOS de la placa.



###### *fase 2: Firmware alternativo*



**Paso5**: Buscar en MrChromebox el binario UEFI (Full ROM) específico para Intel Apollo Lake y descargarlo.

**Paso6**: Conectar con un adaptador de voltaje y una pinza el componente nuevo al programador CH341A.

**Paso7**: Una vez esta conectado el programador con pinza al chip SPI abre el programa de acceso publico de su distribuidor chino.

**Paso8**: Haz una copia de seguridad del componente totalmente vacio.

**Paso9**: Flashea el UEFI de MrCrhomebox (el Full ROM).

**Paso10**: Identifica donde se encuentraba el chip SPI Flash  original de tu computadora.

**Paso11**: Suelda el nueva chip donde estaba el anterior Y CUIDATE MUCHO DE PONER EL PIN 1 EN EL PIN 1. Lo identificaras por marcas distintivas que tengan.



###### *fase 3 Meter Linux*



**Paso12**: Descargar la imagen ISO de la distribución Linux elegida y grabarla en una memoria USB usando Rufus o BalenaEtcher desde otra computadora.

**Paso13**: Reconectar la batería o alimentar la placa por el puerto USB preparado y conectar el monitor por HDMI junto con un teclado.

**Paso14**: Conectar la memoria USB booteable a la Chromebook y encenderla.

**Paso15**: Entrar al menú de arranque del UEFI de MrChromebox presionando ESC (o la tecla indicada en pantalla) y seleccionar el dispositivo USB.

**Paso16**: Completar el asistente de instalación de Linux borrando todo el almacenamiento interno eMMC.

**Paso17**: Apagar el equipo, retirar la memoria USB y encenderlo para verificar que el sistema arranque directo desde la eMMC.



*Nota antes de empezar: En esta última fase el objetivo específico será configurar este equipo como un servidor casero sin pantalla para respaldar y organizar fotos familiares mediante Immich. Sin embargo, al contar ya con Linux instalado y acceso completo al hardware, cualquier usuario puede optar por un procedimiento diferente y darle a su máquina un uso totalmente distinto (como estación de trabajo de escritorio, servidor multimedia de películas, nodo de domótica o consola retro).*



###### *fase 4: Servidor de fotos familiares (Headless)*



**Paso17**: Actualizar el sistema operativo e instalar el servidor SSH para poder administrar la máquina de forma remota desde otra computadora.

**Paso18**: Asignar una dirección IP local estática al equipo y desactivar la suspensión automática de Linux para que permanezca siempre encendido y accesible.

**Paso19**: Conectar un disco duro o SSD externo por USB, formatearlo en ext4 y configurarlo en el archivo /etc/fstab para que se monte automáticamente al iniciar el sistema.

**Paso20**: Desconectar el monitor HDMI y el teclado, verificando que ya puedes entrar al equipo por terminal mediante SSH.

**Paso21**: Instalar Docker y Docker Compose en el sistema Linux.

**Paso22**: Descargar los archivos oficiales de configuración de Immich (docker-compose.yml y .env) y editar la ruta de almacenamiento (UPLOAD\_LOCATION) para que apunte directamente al disco externo montado.

**Paso23**: Levantar los contenedores de Immich con Docker y entrar desde el navegador de otro dispositivo usando la IP local del servidor para crear las cuentas familiares y vincular los teléfonos.

