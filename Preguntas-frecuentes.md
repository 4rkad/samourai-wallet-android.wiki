## Tabla de Contenidos
* General
* Dojo
* cartera móvil
* Herramientas de Post-Mix
* Sentinel
* Whirlpool

### 1. General

* **P: ¿Es Samourai wallet de código abierto?**
* R: Sí, Samourai Wallet es de código abierto. Todo el código fuente de todos los proyectos de Samourai Wallet se puede encontrar en la página [Github de Samourai wallet](https://github.com/Samourai-Wallet)

***

* **P: Es Samourai Wallet Privado?**
* R: Samourai Wallet tiene muchas herramientas y características que permiten al usuario realizar transacciones con una privacidad mejorada en la cadena. De manera predeterminada, Samourai Wallet se conecta al servidor de Samourai para monitorear los saldos de direcciones, por lo que los usuarios pueden considerar ejecutar su propio back-end (DOJO) para una óptima privacidad. Esto se puede hacer fácilmente usando un nodo propio o comprando un [Samourai Nodl](https://shop.nodl.it/en/home/38-nodl-samourai-edition.html).

***

* **P: ¿Dónde puedo encontrar documentación general sobre Samourai wallet?**
* R: Puedes acceder [desde aquí](https://support.samourai.io/)

***

* **P: ¿Qué BIPs admite Samourai Wallet?**
* R: Puedes encontrar la lista de BIPs compatibles [aquí](https://samouraiwallet.com/bips)

***

* **P: ¿Dónde puedo encontrar merchandising de Samourai wallet?**
* R: Por ahora hay dos sitios;
[Lightning Hood](https://lightninghood.com/shop/): Camisetas, gorras y otros accesorios.
[Edición Samourai Nodl](https://shop.nodl.it/en/home/38-nodl-samourai-edition.html): Hardware con Nodo completo y Dojo

***

* **P: ¿Proporcionaría Samourai Wallet información a Estados o Gobiernos si fuera necesario?**
* R: El objetivo primordial de Samourai Wallet es crear la cartera de bitcoin mas privada. Cumplir con ciertos requerimientos legales crearía un perjuicio para nuestros usuarios. En el sitio web de Samourai Wallet, hemos proporcionado un [warrant Canary](https://samouraiwallet.com/canary) que se renueva cada 365 días. Si esto no se muestra renovado en la fecha estipulada, debe suponer lo peor.

***

* **P: ¿Está Samourai Wallet disponible como app de escritorio?**
* R: No, Samourai Wallet es una cartera solo para móviles. Hay una aplicación de escritorio llamada Whirlpool para mezclas (coinjoin), pero no es una billetera completa, ya que requiere de la aplicación móvil para funcionar.

***

* **P: ¿El wiki de Samourai Wallet está traducido a otros idiomas?**
* R: Sí, los miembros de la comunidad están ayudando con esto mientras hablamos. A continuación se detalla lo que está disponible (se irá actualizando):
Wiki Samourai en inglés [aquí](https://github.com/PuraVlda/samourai-wallet-android/wiki)

### 2. Dojo

* **P: ¿Cuáles son las opciones para montar un Dojo?**
* R: Puedes comprar un nodo dojo preconfigurado o usar el software de código abierto de Samourai para montarlo con algún dispositivo. Ve a la página de [Dojo](https://github.com/4rkad/samourai-wallet-android/wiki/Nodo-Dojo) para más información.

***

* **P: Si Dojo no funciona correctamente, ¿dónde puedo revisar?**
* R: Dojo es una pieza de software autosuficiente, si no está funcionando correctamente, lo más probable es que los registros te lo indiquen. Para ejecutar estos registros debes abrir Command, Terminal (Mac) o PowerShell (Windows) y Cambiar Directorios (cd) a donde está su script dojo.sh; es decir, **Documents> dojo_dir> docker> my-dojo**. Una vez allí, puedes ejecutar los siguientes comandos para abrir registros:

     *  dojo.sh logs - muestra los registros de todos los contenedores
     *  dojo.sh logs bitcoind - muestra los registros de bitcoind
     *  dojo.sh logs db: muestra los registros de la base de datos MySQL
     *  dojo.sh logs tor - muestra los registros de tor
     *  dojo.sh logs api - muestra los registros de la API REST (nodejs)
     *  dojo.sh logs tracker - muestra los registros del rastreador (nodejs)
     *  dojo.sh logs pushtx - muestra los registros de la API pushTx (nodejs)
     *  dojo.sh logs pushtx-orchest - muestra los registros del Orchestrator (nodejs)

***

### 3. Cartera móvil

* **P: ¿Cuáles son las funciones de Samourai Wallet?**
* R: Hay muchas características para enumerar, [aquí](https://github.com/Samourai-Wallet/samourai-wallet-android/blob/develop/Samourai-Wallet-features.md) hay una buena recopilación.

***

* **P: ¿Cuándo llegará Samourai Wallet a iOS?**
* R: "Es muy difícil encontrar desarrolladores en iOS con experiencia que entiendan Bitcoin, que estés dispuestos a trabajar como el resto de nosotros (por pasión, sin fines de lucro en este momento) y que sean lo suficientemente confiables como para quedarse. Está siendo todo un desafío. Sentinel iOS estará disponible pronto. Pero hay que escribir muchas cosas desde cero. Cada cartera iOS es solo un puente de JavaScript. Para nosotros eso no es aceptable. Por lo tanto, será liberado cuando esté listo, y no un día antes ". - SW

***

* **P: ¿Es Samourai Wallet compatible con hardware wallets?**
* R: En este momento, Samourai Wallet no es compatible con hardware wallets, pero sí con [Opendime](https://opendime.com/). Puedes encontrar más información sobre la compatibilidad con Opendime [aquí](https://samouraiwallet.com/opendime). Podría haber una futura integración de transacciones de Bitcoin parcialmente firmadas (PSBT) en el futuro.

***

* **P: ¿Qué hago si necesito ayuda?**
* R: Envía un correo electrónico a [support@samouraiwallet.com](support@samouraiwallet.com), allí te podrán ayudar y analizar tu situación particular. Para agilizar las cosas, puedes incluir una copia de seguridad de soporte en tu correo electrónico. Puedes encontrar esto en configuración> solución de problemas> enviar copia de seguridad al Soporte técnico.

***

* **P: ¿Cuál es la mejor manera de hacer una copia de seguridad de la semilla en Samourai Wallet?**
* R: Hay muchas opciones para hacer una copia de seguridad de una semilla. Estas son algunas pautas que seguimos:
    * Al hacer una copia de seguridad de tu semilla, debes hacerla offline como escribirla en un papel o disponer de una [Cryptosteel](https://cryptosteel.com/shop/)
    * ¡No hagas capturas de pantalla! No la envíes por correo electrónico. Escríbela y trátala como el precioso documento que realmente es
    * Consigue una [Cryptosteel](https://cryptosteel.com/shop/) si estás preocupado por daños por fuego y/o por la conservación a largo plazo de tu semilla en papel.

El espacio de la aplicación en Android está totalmente separado de cualquier otra aplicación. Aislado (a menos que estés ejecutando como root en una rom personalizada. No hagas eso.


***

* **P: ¿Qué es un PayNym?**
* R: Son códigos de pago (BIP47) excelentes para la privacidad. Actúan de manera muy similar a un canal de pago privado (similar a un canal Lightning) pero residen en la cadena de bloques. Imagina que compartes una dirección de forma pública y nadie puede saber el saldo de la misma desde la cadena de bloques.
***

* **P: ¿Qué es Ricochet? ¿mejora mi privacidad?**
* A: Ricochet no mejora tu privacidad. Los intercambios a veces pueden poner en la lista negra o "congelar" tus bitcoins cuando ven un coinjoin en tu historial de transacciones. Ricochet tiene como objetivo resolver estos problemas al poner distancia entre tu y el intercambio agregando saltos a tu transacción. También hay un ricochet escalonado que deja una mejor huella y se ve mas realista en la cadena de bloques (lleva más tiempo que el Ricochet normal). Se recomienda usar Ricochet cuando envíes bitcoin a un intercambio.

***

* **P: ¿Cómo restauro mi cartera Samourai en Electrum?**
* R: Sigue los siguientes pasos:
   * Descarga Electrum [aquí](https://electrum.org/#download) y no uses ninguna versión anterior a 3.3.4 (verifica siempre las firmas)
   * Abre Electrum y pon un nombre para tu cartera Electrum
   * Selecciona billetera estándar
   * Selecciona 'Ya tengo una semilla'
   * Haz clic en 'Opciones'
   * Marca 'Extender esta semilla con palabras personalizadas' y 'Semilla BIP39' (Ignora la advertencia BIP39)
   * Escribe tu semilla de 12 palabras                      
   * Escribe tu passphrase BIP39 en la pantalla 'Extensión de semilla'
   * Tipo de direcciones: 'segwit nativo (p2wpkh)'
   * Proporciona una contraseña. Necesitarás esta contraseña para abrir tu cartera cuando uses Electrum.

***

* **P: ¿Se puede usar Samourai Wallet via Testnet?**
* R: Sí, Samourai Wallet se puede usar en la red de pruebas de Bitcoin, pero debe construir la cartera desde el Source. La aplicación que aparece en Google Play Store no dará esta opción.

***

### 4. Herramientas Post-Mix

* **P: Hablas de post-mix y #cahoots, ¿Qué son?**
* R: Después de hacer transacciones coinjoin, es importante no consolidar bitcoins no mezclados con bitcoin mezclados, ahí es donde #cahoots ayudará, #cahoots es el nombre general de los métodos de post-mezcla disponibles de Samourai.

***

* **P: ¿Cuáles son esos métodos post-mix?**
* R: hay 3 métodos;
    * Stonewall: es una transacción básica que parece un minicoinjoin en la cadena de bloques
    * Stonewallx2: es un verdader mini-coinjoin donde tu amigo te proporciona entradas.
    * Stowaway: es una transacción especial que se parece a una transacción normal, pero en realidad es un mini-coinjoin conjunto entre tu y tu amigo donde el monto real de la transacción se ofusca en la cadena de bloques.
    * [Más información de Cahoots](https://github.com/PuraVlda/samourai-wallet-android/wiki/Post-Mix-Tools)

***

### 5. Sentinel

* **P: ¿Cuál es la diferencia entre Samourai Wallet y Sentinel?**
* R: Sentinel es una cartera de bitcoin "solo para ver" para Android e iOS. Esto quiere decir que nunca podrás gastar desde ella pero si podrás recibir. Para utilizarla, debes introducir, en Sentinel, tu XPub, YPub y / o ZPub para vincular tu cartera. Con Sentinel puedes disponer de cualquier cartera siempre que la vincules.

***

P: ¿Puede Sentinel transmitir una transacción de Bitcoin?
R: Sí, Sentinel puede transmitir una Transacción de Bitcoin parcialmente firmada (PSBT) a través de un código QR o un código Hex. Sentinel NO es una cartera de Bitcoin, por lo tanto, no puede firmar una transacción.