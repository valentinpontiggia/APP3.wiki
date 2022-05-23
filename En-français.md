Bienvenue sur notre Wiki de projet d'application électronique

## 11/03

* On a commencé à travailler avec le matériel électronique : la thermistance, la résistance, les câbles à brancher et la carte Arduino Yun.
* En trouvant la datasheet de la thermistance, on a rassemblé de nombreux informations utiles afin d'effectuer les calculs pour trouver la température.
* On a commencé à regarder comment brancher la carte Arduino, quel circuit électronique il fallait faire. On a aussi fait nos premiers essais pour connecter la carte Arduino en WiFi.

## 25/03

* On a travaillé sur le code pour retrouver la température : la température que nous pouvons lire sur le terminal n'est pas pertinente et varie très vite.
* Après quelques modifications sur ce code, nous observons une amélioration notable, mais on a toujours environ 3 degrés de différence avec la température réelle. 
* Quentin est donc maintenant en train de travailler sur l'équation donnant la température afin de résoudre ce problème.
* Valentin a commencé à coder le code en HTML et CSS pour effectuer l'affichage sur le site. nous devrons aussi comprendre comment récupérer les données de la cartes et les envoyer au site.

## 01/04

* On a réussi à résoudre le problème de température sur le code et nous avons maintenant une température mesurée très précise.
* Nous avons été confrontés à plusieurs problèmes : le mot de passe pour configurer la carte Arduino sur l'ordinateur avait été modifié et nous ne pouvions pas nous connecter à la page pour configurer la carte.
* L'ordinateur de Valentin a pris l'eau et a crash. Ceci nous a beaucoup ralenti pour les deux semaines suivantes.

## 15/04

* Valentin a rencontré différents problèmes pour se connecter aux ordinateurs de l'école (il n'était pas connecté au réseau) nous sommes restés bloqués face à un nouveau problème : le port Arduino n'était pas reconnu par l'ordinateur.
* Nous avons lu la documentation pour créer le bridge et commencé à réfléchir à comment l'implémenter mais on a pas vraiment pu avancer à cause de difficultés à amitriser la connexion WiFi de la carte Arduino Yun.
* Pour conclure cette session, on a pas été très efficaces et malheureusement sans l'équipement électronique nous ne pouvons pas vraiment avancer à la maison.
Cette session nous a rendus plus motivés pour avancer encore plus les prochaines fois.

## 06/05

* Cette session était plus efficace que les précédentes car nous avons compris tout ce que nous devions faire pour aller plus loin dans notre projet.
* Nous avons aussi résolu le problème avec le port arduino qui n'était pas reconnu.
* Nous avons commencé à implémenter le Bridge et à le tester avec le WiFi et la carte Arduino.
* Maintenat si nous réussissons à effectuer toutes les tâches de la notice Arduino Yun la seule chose qu'il nous restera à faire sera de récupérer nos données de notre thermistance et de les voir sur notre ordinateur.

## 07/05

* Analog input  
http://myArduinoYun.local/arduino/analog/2 : analogRead(2);

* Nous avons réussi à implémenter le Bridge et nous avons écrit notre code Arduino pour essayer d'avoir notre température écrite sur notre page Internet.

Trouver la température : http://arduino.local/arduino/analog/0

* Notre dernier problème est que le code ne s'upload pas and donc la température ne peut pas être lue en temps réel.

* Reprendre le code de analogCommand avec "if command == "analog" lancer boucle pour afficher la température.

## 23/05

* Commandes différentes pour effectuer les requêtes Arduino : http://arduino.local/sketch_apr15a/   ou    
* Si jamais ça détecte pas en WiFi : réinitialiser la carte en branchant en Ethernet et en appuyant 1min sur le bouton WLAN reset.
* Les cartes Arduino de l'école ne fonctionnent pas (pas détectables en Wifi)
* Si jamais ça upload pas : changer d'ordi.