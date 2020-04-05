El projecte consta de diferents fitxers que permeten la seva execució.

**1. Dockerfile**: és el fitxer que conté totes les comandes que l'usuari hauria d'executar per CLI (command-line interface) per construir la imatge. Utilitzar aquest fitxer permet a l'usuari automatitzar aquesta construcció del contenidor.

**2. Main**: és l'arxiu principal i el punt d'entrada a l'execució. Aquest necessita d'importar l'arxiu de configuració per utilitzar les variables d'entorn i s'encarrega d'orquestrar l'execució cridant en cada punt del script a la classe que sigui necessària.

**3. Houses**: és la classe del projecte encarregada d'executar el Selenium, és a dir, hem abstraït la lògica de negoci en aquesta classe.

**4. Sendmail**: és la classe encarregada d'enviar per correu mitjançant un servidor SMTP el *dataframe* generat a la bústia de correu desitjada.

**5. config.py**: Aquest fitxer conté totes les variables d'entorn i permet parametritzar l'execució perquè s'executi d'un mode o un altre.
| Atribut   |      Valor per defecte      |  Descripció |
|----------|:-------------:|------:|
| URL_PISOS |  https://www.pisos.com | Url de la web que es vol fer webscrapping (No s'hauria de modificar) |
| URL_PLACE |    /venta/pisos-esparreguera/   |   Zona de la qual es vol fer l'estudi |
| URL_LOG_IN | https://www.pisos.com/Login |   Url de la pàgina per fer log in |
| USER_PISOS |  informe.casas@gmail.com | Nom de l'usuari amb el que es vol fer log in a pisos.com |
| PW_PISOS |    XXXXXX   |   Contrassenya de l'usuari amb el que es vol fer log in a pisos.com |
| USER_MAIL |  informe.casas@gmail.com | Nom de l'usuari amb el que es vol fer log al compte de correu |
| PW_MAIL |    XXXXXX   |   Contrassenya de l'usuari amb el que es vol fer log al compte de correu |
| SMTP_SERVER | smtp.gmail.com |    Servidor per enviar el correu |
| SMTP_PORT |  587 | Port del servidor per enviar el correu |
| MAIL_TO_SEND |    informe.casas@gmail.com   |   Correu on es vol enviar el fitxer CSV |
| TEST_MODE | False |  Atribut per fer tests. En el cas de que nomes es vulgui es fer l'estudi d'un sol pis, posar valor a True  |
| MAX_WORKERS |  1 | Número de workers per fer el webscrapping dels pisos. Ho fa de manera paral·lela |
