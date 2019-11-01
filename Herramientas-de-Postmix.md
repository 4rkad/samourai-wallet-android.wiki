Samourai Wallet dispone del conjunto de herramientas más completo de gasto de Post-Mix en la actualidad. Las personas subestiman la importancia de las transacciones Post-Mix y son tan importantes, si no más, que el coinjoin (Mezcla) en sí.

## Tabla de contenidos

***

1. Importancia del post-mix
2. Stonewall
3. Stonewallx2
4. Stowaway

***

### **1. Importancia del post-mix**

[Anon-set es una métrica defectuosa](https://medium.com/samourai-wallet/diving-head-first-into-whirlpool-anonymity-sets-4156a54b0bc7)

* La degradación del anon-set importa
* Ten cuidado con el timing / comisión al enviar a tu almacenamiento en frío.
* El remix es esencial pero el diseño no lo incentiva excepto dentro de Whirlpool

***

### 2. Stonewall
Stonewall es un Mini Coinjoin que oculta el monto pagado.

* Trata de hacer que cada gasto Post-Mix active al menos Stonewall.

[Sitio web](https://samouraiwallet.com/stonewall)

[Configuración de transacción de Stonewall](https://gist.github.com/SamouraiDev/4ced85a29996dd56781e2bf319b93aaf)

***

### 3. Stonewallx2

Un Stonewallx2 crea una mini Coinjoin utilizando el conjunto UTXO de un amigo.

* Oculta el monto real pagado
* Puedes enviar esta transacción en cualquier cartera.
* Dado que no puede distinguir STONEWALL de STONEWALLx2, se crea una duda para todas las transacciones que los observadores de blockchain puedan observar como STONEWALL en cuanto al número de participantes verdaderos (1 o 2). Así es como derrotas a CA (ChainAnalysis): rompiendo sus suposiciones y heurísticas.

[Hilo sobre Stonewall](https://mamot.fr/@laurentmt/101411217125803868)

[Video ejemplo](https://www.youtube.com/watch?v=F-b9wWw_kQs)
***

### 4. Stowaway

Un Stowaway crea un PayJoin usando el conjunto UTXO de un amigo.

* Este es un Payjoin y no aparece así en la blockchain. Esta transacción se hace para ser enviada a otro usuario de Samourai Wallet.

[Sitio web](https://samouraiwallet.com/stowaway)

[Video ejemplo](https://www.youtube.com/watch?v=Pzp8zDCzMUY)