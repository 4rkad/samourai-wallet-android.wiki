## Tabla de Contenidos
* General
* Dojo
* cartera móvil
* Herramientas de Post-Mix
* Sentinel
* Whirlpool

### 1. General

* **P: ¿Es Samourai wallet de código abierto?**
* R: Sí, Samourai Wallet es de código abierto. Todo el código fuente para todos los proyectos de Samourai Wallet se puede encontrar en la página [Github de Samourai wallet](https://github.com/Samourai-Wallet)

***

* **P: Es Samourai Wallet Privado?**
* R: Samourai Wallet tiene muchas herramientas y características que permiten a los usuarios realizar transacciones con una privacidad mejorada en la cadena. De manera predeterminada, Samourai Wallet se conecta al servidor de Samourai para monitorear los saldos de direcciones, por lo que los usuarios pueden considerar ejecutar su propio back-end (DOJO) para ser autónomo con la máxima privacidad. Esto se puede hacer fácilmente usando un nodo propio o comprar un [Samourai Nodl](https://shop.nodl.it/en/home/38-nodl-samourai-edition.html).

***

* **P: ¿Dónde puedo encontrar documentación general sobre Samourai wallet?**
* R: Puedes acceder [desde aquí](https://support.samourai.io/)

***

* **P: ¿Qué BIPs admite Samourai Wallet?**
* R: Puedes encontrar la lista de BIPs compatibles [aquí](https://samouraiwallet.com/bips)

***

* **P: ¿Dónde puedo encontrar merchandising de Samourai wallet?**
* R: Por ahora hay dos sitios;
[Lightning Hood](https://lightninghood.com/shop/): Camisetas, gorras y otros accesorios
[Edición Samourai Nodl](https://shop.nodl.it/en/home/38-nodl-samourai-edition.html): Hardware con Nodo completo y Dojo

***

* **P: ¿Proporcionaría Samourai Wallet información a Estados o Gobiernos si fuera necesario?**
* R: El objetivo de Samourai Wallet es crear la cartera de bitcoin mas privada. Cumplir con ciertos requerimientos legales crearía un perjuicio para nuestros usuarios. En el sitio web de Samourai Wallet, hemos proporcionado un [warrant Canary](https://samouraiwallet.com/canary) que se renueva cada 365 días. Si esto no se muestra renovado en la fecha estipulada, debe suponer lo peor.

***

* **P: ¿Samourai Wallet está disponible como app de escritorio?**
* R: No, Samourai Wallet es una cartera solo para móviles. Hay una aplicación de escritorio llamada Whirlpool para mezclas (coinjoin), pero no es una billetera completa, ya que requiere de la aplicación móvil para funcionar.

***

* **P: ¿El wiki de Samourai Wallet está traducido a otros idiomas?**
* R: Sí, los miembros de la comunidad están ayudando con esto mientras hablamos. A continuación se detalla lo que está disponible y se actualizará:
Wiki Samourai en inglés [aquí](https://github.com/PuraVlda/samourai-wallet-android/wiki)

### 2. Dojo

* **P: ¿Cuáles son mis opciones para montar un Dojo?**
* R: Puede comprar un nodo Dojo preconfigurado o usar el software de código abierto de Samourai para montarlo con varios dispositivos. Ve a la página de [Dojo](https://github.com/4rkad/samourai-wallet-android/wiki/Nodo-Dojo) para más información.

***

* **P: Si Dojo no funciona correctamente, ¿dónde puedo revisar?**
* R: Dojo es una pieza de software autosuficiente, si no está funcionando correctamente, lo más probable es que los registros te lo indiquen. Para ejecutar estos registros debe abrir Command, Terminal (Mac) o PowerShell (Windows) y Cambiar Directorios (cd) a donde está su script dojo.sh; es decir, **Documents> dojo_dir> docker> my-dojo**. Una vez allí, puede ejecutar los siguientes comandos para abrir registros:

     *  dojo.sh logs - muestra los registros de todos los contenedores
     *  dojo.sh logs bitcoind - muestra los registros de bitcoind
     *  dojo.sh logs db: muestra los registros de la base de datos MySQL
     *  dojo.sh logs tor - muestra los registros de tor
     *  dojo.sh logs api - muestra los registros de la API REST (nodejs)
     *  dojo.sh logs tracker - muestra los registros del rastreador (nodejs)
     *  dojo.sh logs pushtx - muestra los registros de la API pushTx (nodejs)
     *  dojo.sh logs pushtx-orchest - muestra los registros del Orchestrator (nodejs)