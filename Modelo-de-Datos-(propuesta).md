# Propuesta Modelo Senda

### Primera iteracion: jugadores

Está claro que nuestra aplicación tendrá que tener jugadores: 

![image](https://user-images.githubusercontent.com/1688931/174493500-335bd9d2-4dcc-45d5-9572-8c78e7c842d1.png)

Estos jugadores pertenecerán a uno o varios equipos: 

![image](https://user-images.githubusercontent.com/1688931/174493657-1e516dba-7d5f-403a-a6c8-65826ceb138e.png)

A su vez, los equipos pertenecerán a un club: 

![image](https://user-images.githubusercontent.com/1688931/174493702-6a6f5142-18c2-46be-b641-add6275f37c3.png)

Los jugadores son en realidad miembros del club. Hay miembros que son jugadores, y hay miembros que tienen otros roles: 

![image](https://user-images.githubusercontent.com/1688931/174493800-9c6ed785-2611-40e7-a136-4b6ae0148f96.png)

Claro, ahora vienen los partidos.... los partidos es el encuentro entre al menos dos equipos,
que pueden ser del mismo club o de diferentes clubes: 

![image](https://user-images.githubusercontent.com/1688931/174493925-6cff14ae-d190-4097-b355-8d1ffb40234f.png)

**Parece que algo no encaja**, pero yo creo que sí. Por un lado tendríamos el club ``Balonmano Laguna`` que estaría completamente 
informado con equipos, jugadores, etc, y por otro tendríamos clubes como el ``Aula`` de los que sólo tendríamos informados sus 
equipos. De esta forma, imagimemos que más adelante el ``Aula`` se descargara nuestra aplicación: resulta que ya tendría 
automágicamente, registrados todos los partidos que ha jugado contra el ``Balonmano Laguna``... sin tener que hacer nada. 

**Los eventos**

Los eventos -salvo que luego definamos otra cosa- debería ser algo que ocurre en un partido, a un jugador o no (tiempo muerto). 
 
![image](https://user-images.githubusercontent.com/1688931/174494249-2300d291-d6d0-43d4-9ce4-238f8c9e7e8f.png)









