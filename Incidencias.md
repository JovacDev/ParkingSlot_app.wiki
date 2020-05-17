#Incidencias

#### Google Maps API
- Posar un marcador en el mapa
    - Quan capturava l'esdeveniment del clic a la pantalla, l'hora de pintar el marcador em va costar una mica entendre. 
      Perquè l'API de google maps no és molt flexible i has de seguir les seves indicacions correctament. 
      Primerament un marcador es troba forma per diferents atributs dins seu, un d'ells és la seva posició que ocuparà en el 
      mapa. Aquesta posició ha de ser igual a latitud i longitud, però per a google maps has de declarar una variable nova 
      que és lanLng, doncs la latitud i longitud s'ajunten, i així poder definir el punt en el mapa.

- Capturar l'esdeveniment del clic en el marcador
    - El problema que vaig tenir amb això, va ser que quan jo feia un marcador nou o 
      m'emportava 
      tots els punts que hi tenia a la base de dades i anava creant marcadors en fer-li clic en el mapa al marcador no 
      feia res.
      Vaig investigar i vaig veure un mètode addListener. Que aquest és com el que utilitzava per veure si es feia clic en 
      el mapa a qualsevol lloc. Però es podia utilitzar també amb el marcador, únicament hauria de referenciar-lo en el 
      mètode, però ho             
      vaig referenciar i el marcador no feia res. Després d'estar estona i estona investigant vaig veure que aquest mètode 
      s'ha de posar just després del marcador. És a dir, una vegada poses el codi del marcador que anaves a crear 
      justament a sota li has d'assignar aquest esdeveniment. Si tu l'assignaves l'esdeveniment al marcador quan el 
      marcador ja s'havia creat, això feia que en donar-li clic no fes res.