## Python 3
Per la realització d'aquesta pràctica hem utilitzat Python 3.

## Selenium

Per tal de poder extreure informació del navegador, i simular el comportament que desitjavem en la pàgina web, hem utilitzat Selenium, una llibreria per automatizar crides en navegadors web.

## Docker

Per tal de simplificar el proces d'instal·lació de l'entorn, hem creat un *Dockerfile* amb el que es pot generar una imatge Docker llesta per poder executar el nostre programa. Amb això aconseguim que no faci falta tenir instalat Python 3 ni tampoc Selenium per tal de que es pugui executar el nostre programa.

## Pandas

Pandas és una llibreria de Python per la manipulació i anàlisi de dades que ofereix estructures de dades i operacions per manipular taules. En aquest cas, s'ha emprat per emmagatzemar les dades que s'han scrapejat mitjançant *Selenium* en una estructura de dades anomenada *dataframe*. Aquesta és molt fàcil de manipular i exportar a fitxers com *csv*.


En particular, ofrece estructuras de datos y operaciones para manipular tablas numéricas y series temporales.