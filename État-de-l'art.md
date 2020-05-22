## La norme Bluetooth

Le **Bluetooth** est une norme de communication permettant un échange entre plusieurs appareils à très courte portée en utilisant une bande de fréquence de 2.4 Ghz. L'environnement qui entoure l'appareil peut faire drastiquement faire varier la distance maximale d'émission.

### 1. La couche physique

La couche physique (PHY) définit le schéma de modulation et les autres techniques qu'elle utilise pour envoyer des données sur une bande de fréquences radio (RF) spécifique. 

### 2. Les récepteurs

Un récepteur possède une sensibilité, celle-ci définie la mesure du plus bas signal qui peut être réceptionner. Tant que ce signal est détecté, la connexion peut-être maintenue. Si elle le signal est trop faible, alors la connexion sera interrompue.

Selon la norme Bluetooth, les appareils doivent atteindre une sensibilité minimale de -70 dBm à -82 dBm, selon la couche physique utilisée par l'appareil. Cependant, il est parfois possible d'atteindre une sensibilité de réception beaucoup plus haute et avoir une sensibilité minimale d'environ -100 dBm.

### 3. La puissance

Les appareils peuvent avoir une puissance différentes qui influe directement sur la qualité du signal et sa portée maximale. Cependant, augmenter la puissance augmente la consommation d’énergie de l'appareil en question.

La puissance utilisée par la norme bluetooth peut varier de 0.01 mW à 100 mW, faisant ainsi varier le signal de + / - 20 dBm.

### 4. L'environnement

Comme nous l'avons précédemment dit, la qualité du signal varie énormément en fonction de l'environnement dans lequel l'appareil se situe. Cela se justifie par le phénomène de propagation.

De nombreux facteurs peuvent influer sur la qualité de ce signal comme les murs, l'humidité, béton, objets en tout genre, ect ...

Il est tout de même possible d'estimer une portée maximale en fonction de l'environnement comme le propose l'estimateur de portée bluetooth présent sur leur site officiel [disponible ici][https://www.bluetooth.com/learn-about-bluetooth/bluetooth-technology/range/#estimator]


## Calcul théorique de la portée

Selon la norme Bluetooth nous sommes capable de calculer la distance avec la formule suivante :

<img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;d&space;\approx&space;10^{\frac{txPower&space;-&space;RSSI}{10*N}}" title="d \approx 10^{\frac{txPower - RSSI}{10*N}}" />

Pour ce calcul on considère les variables suivantes :
> TxPower : Puissance de transmission en dBI

> RSSI : Puissance du signal en dBm

> N : Facteur d'affaiblissement lié à l'environnement

Dans ce cadre là, en mettant une distance minimal de 2 mètres, nous aurons :

* <img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;2&space;\approx&space;10^{\frac{1&space;-&space;RSSI}{10*2}}" title="2 \approx 10^{\frac{1 - RSSI}{10*2}}" />
* <img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;RSSI&space;\approx&space;-(((\frac{log2}{log10})&space;*&space;20)&space;-&space;1)" title="RSSI \approx -(((\frac{log2}{log10}) * 20) - 1)" />
* <img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;RSSI&space;\approx&space;-19" title="RSSI \approx -19" />