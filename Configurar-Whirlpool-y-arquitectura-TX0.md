Consulta el [Whirlpool Github](https://github.com/Samourai-Wallet/Whirlpool) de Samourai Wallet para un análisis más profundo.

## Tabla de contenidos

1. Configuración de CLI
2. Configuración de la GUI
3. Proceso Tx0
4. Otros enlaces de Whirlpool

***

### 1. Configuración y ejecución de la CLI de Whirlpool

1. Ir a [Whirlpool Releases](https://github.com/Samourai-Wallet/whirlpool-client-cli/releases)

2. Descarga la última versión de CLI y colóquela en la carpeta designada desde la que desea ejecutar el programa.

3.Asegúrate de tener Java 8 (JDK) descargado e instalado en tu dispositivo ([click aquí](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
   * Verifica abriendo la Terminal / Línea de Comando y escribe "java --version"

4 Abre la Terminal y cd (Cambiar directorio) en el lugar donde colocas el archivo CLI (.jar)

5. Ejecuta java -jar <name_of_current_whirlpool_client_file> .jar --init para iniciar la CLI y la cartera. Aquí se te pedirá que cargues el código de enlace de Whirlpool desde tu cartera Samourai.

6. Una vez que se ejecute --init, se te pedirá que reinicies la CLI.

7. Con la CLI hay varios comandos que puedes proporcionar, que indicarán a Whirlpool qué hacer. Algunos ejemplos a continuación:
   * java -jar <name_of_current_whirlpool_client_clile_file> .jar --server = mainnet --tor --auto-mix --authenticate --debug --debug-client --mixs-target = 0
   * Más comandos:
      * --init (Iniciar la cartera)
      * --listen (conectar la GUI de forma remota)
      * --clients = 3 (número de clientes en ejecución, es decir, varios pools)
      * --client-delay = 5 (retraso entre mezclas)
      * --pool = 0.5btc, 0.05btc, 0.01btc (prioridad de los pools para mezclar)
      * --auto-tx0 = 0.05btc (CLI auto Tx0 cualquier UTXO disponible que ingrese a tu depósito de cartera)
      * --proxy = (socks|http): // host:port
      * --scode = (código especial proporcionado por Samourai, es decir, descuentos)
      * --tx0-max-outputs = (max outputs para una transacción Tx0)
   * Cerrar CLI - "killall java"

[Información del CLI](https://github.com/Samourai-Wallet/whirlpool-client-cli)

***

### 2. Configuración y ejecución de la GUI de Whirlpool

1. Ir a [Whirlpool Releases](https://github.com/Samourai-Wallet/whirlpool-gui/releases)

2. Descarga la última versión de la GUI de Whirlpool e instálala en tu dispositivo.

3.Asegúrate de tener Java 8 (JDK) descargado e instalado en tu dispositivo ([click aquí](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
   * Verifica abriendo la Terminal / Línea de Comando y escriba "java --version"

4. Ejecuta el programa y sigue las instrucciones.

[Información de la GUI](https://github.com/Samourai-Wallet/whirlpool-gui)

***

### **3. Tx0 y el proceso**
EN que caso de que consolides UTXOs antes de Tx0: consulta la explicación de consolidación en la página de mejores prácticas.

Premezcla UTXO's, Tasas, Cambio y OP_Return

Premezcla UTXO: los UTXO de igual tamaño ingresarán a la premezcla según el tamaño del grupo.
Tarifas: hay tarifas de Samourai y tarifas de minero
Tarifa de Samourai: 5% del tamaño de la piscina pagado una vez con mezcla ilimitada (los tamaños de las piscinas son .01, .05 y .5)
Tarifa de minero: hay una tarifa de minero para componer la Transacción Tx0 inicial y también habrá una pequeña tarifa de minero adjunta a cada UTXO de premezcla. Para que comience una mezcla, hay 3 premezcladores (hasta 4) y 2 posmezcladores (hasta 1). Los premezcladores pagarán la tarifa de minería por la mezcla y los posmezcladores se consideran "freeriders".
Cambio: el Bitcoin restante no se puede mezclar. Esto se separa y se mantiene en la cuenta 0.
OP_Return: se utiliza para transmitir datos al coordinador, como información de códigos
4. Otros enlaces de Whirlpool
Lea el TLDR en Github - https://github.com/Samourai-Wallet/Whirlpool
Guías para usar Whirlpool Deskop - https://support.samourai.io/section/38-whirlpool
Lista de reproducción de video: https://www.youtube.com/watch?v=0FiIGhi3_R0&list=PLIBmWVGQhizIWHyDkY-AzYc-Rn_3zGRct
Últimos binarios de la GUI (todas las plataformas): https://github.com/Samourai-Wallet/whirlpool-gui/releases/latest
Requiere Java en su PC de escritorio: https://m.wikihow.com/Check-Your-Java-Version-in-the-Windows-Command-Line
Más del equipo de Samourai: comprensión de piscinas y tarifas
Descripción general de Whirlpool por @ 6102bitcoin - Descripción general
Cómo usar Whirlpool traducido al español aquí por @Multicripto