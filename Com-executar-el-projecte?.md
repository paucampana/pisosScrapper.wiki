## Com executar el programa
Tens dos opcions per executar el programa: 
### Executar-ho localment
Requisits: Cal tenir instal·lat python3, pip3, selenium y chromedriver.
Els passos per executar el programa són:
1. Per terminal, instal·lar els requirements: 
```
cd app
pip3 install -r requirements
```
2. Instal·lar pandas:
```
pip3 install pandas
```
3. Executar el programa:
```
cd src
python3 main.py
```

Els resultats de l'execució del programa estaran disponibles dins la carpeta `app/excels`

### Utilitzant Docker
Requisits: Cal tenir instal·lat docker.
Els passos per executar el programa són:
1. Construir la imatge:
```
docker image build . --tag pisos
```
2. Un cop està construïda, executar el contenidor:
```
docker run pisos
```
Els avantatges de conteneritzar el projecte és que pot ser executat en qualsevol entorn/SO per si mateix amb l'únic requisit de tenir instal·lat Docker. D'aquesta manera, es deslliga a l'usuari d'haver de configurar l'entorn per haver d'executar el programa. A més, això obre la porta a poder-se executar amb un orquestrador de contenidors com Kubernetes i executar-se al núvol en diferents servidors d'un mateix cluster, tot accelerant així el procés de scrapping a diferents endpoints que ens puguin interessar.