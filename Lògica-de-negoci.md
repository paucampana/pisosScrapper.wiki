Aquest programa es dedica a agafar habitatges de la pàgina web www.pisos.com, i desa les seves dades en un fitxer CSV. A continuació expliquem es fa aquesta extracció de les dades.

### 1. Accedir a la pàgina inicial: 

En un primer lloc es fa una consulta a la pàgina www.pisos.com/venta/pisos-LLOC/. Amb aquesta consulta accedim al lloc web on es apareixen tots els pisos de la zona.

![pisos-home](https://user-images.githubusercontent.com/18561579/78503382-8631c680-7766-11ea-925d-9607e74aba41.PNG)

En aquesta pàgina el que fem és utilitzar la llibreria Request (una libreria per HTTP) per tal de tenir tot el codi HTML de la pàgina, i així poder obtenir les diferents urls que  contenen el detall de cada habitatge.

### 2. Accedir a la pàgina de detall del pis: 

Igual que hem fet anteriorment, obtenim el codi HTML del lloc web. Aquest cop ho fem utilitzant Selenium (una llibreria per automatizar crides en navegadors web). Utilitzem aquesta llibreria i no Request perque alguna de la informacio que volem extreure de l'habitatge es genera amb javaScript, pel que la llibreria Request no ens serveix. 

![pisos-detall](https://user-images.githubusercontent.com/18561579/78503386-8631c680-7766-11ea-8ecc-5f5a976123b1.PNG)

Comentar que per fer el programa més eficient, hem implementat que aquesta extració d'informació es pugui fer de manera paral·lela per tal de que es pugui obtenir informació de diferents pisos en el mateix moment.

### 3. Donar like a un habitatge: 

Un cop hem obtingut la informació del pis, el que fem és mirar si aquell pis compleix unes determinades característiques (que l'habitatge tingui com a mínim 80 metres quadrats, un preu inferior o igual a 120.000€ i tres habitacions o més). En el cas de que es compleixin aquestes condicions, tornem a utilitzar Selenium per indicar que ens agrada el pis:

#### 3.1. Fer log in:

Accedim a la pàgina de log in de www.pisos.com, i amb Selenium simulem el comportament d'un usuari. Entrem el nom i la contrassenya de l'usuari, i a continuació fem log in.

![pisos-login](https://user-images.githubusercontent.com/18561579/78503384-8631c680-7766-11ea-92fb-a85463e51471.PNG)

#### 3.2. Indicar que ens agrada: 

Un cop ja em fet log in, utilitzem Selenium per apretar en el cas de que no ho haguem fet previament al botó de *m'agrada*. 

![pisos-favorit](https://user-images.githubusercontent.com/18561579/78503381-85009980-7766-11ea-9a58-57c96224fc84.PNG)

### 4. Creem el CSV

Utilitzant Pandas (una llibreria per l'anàlisis de dades) agrupem totes les dades que hem generat i generem el fitxer CSV, on tindrem una tupla per cada pis del que haguem extret informació

### 5. Enviem el fitxer CSV per correu

Per últim, un cop hem generat aquest fitxer CSV, l'enviem per correu electrònic utilitzant un compte de correu que hem creat per la realització d'aquesta pràctica. En aquest simplement adjuntem el fitxer CSV. 
