# MINF-TP1-PWM-
## Formule et calcule des valeur de configurations des Timers : 
Pour obtenir le temps de cycle désirer pour les différent Timer. Le presceler et le nombre de pas peuvent être modifier. Sachant que le timer fonctionne en 16bit, le nombre de pas ne dois pas dépasser la valeur de 65535 : 
### Timer 1


Nombre de pas = (tcycle * fmicro / presceler) - 1 = (20ms * 80MHz / 64) - 1 = 24999

### Timer 2


Nombre de pas = (tcycle * fmicro / presceler) - 1 = (20ms * 80MHz / 64) - 1 = 24999
### Timer 3


Nombre de pas = (tcycle * fmicro / presceler) - 1 = (20ms * 80MHz / 64) - 1 = 24999
### Timer 4

Nombre de pas = (tcycle * fmicro / presceler) - 1 = (20ms * 80MHz / 64) - 1 = 24999





## Formule et calcule des valeur de configurations des OC : 

## Formule et calcule des valeur l'établissement des rapports cycliques : 

## Analyse de l'effet sur les marqueurs d'interruptions lorsque les deux interruptions sont au même niveau de priorité :

## Analyse de l'effet sur les marqueurs d'interruptions lorsque les deux interruptions ont des priorités réglées différemment :

## Analyse de la durée des réponses des 2 interruptions dans les 2 situations de réglage des priorités. 

## Pour le moteur DC : 
### Mesure du signal PWM avec un rapport cyclique de 5% : 

### Mesure du signal PWM avec un rapport cyclique de 50% :

### Mesure du signal PWM avec un rapport cyclique de 95% :

## Pour le servomoteur : 
### Mesure du signal PWM avec un angles de -90° :

### Mesure du signal PWM avec un angles de 0° :
 
### Mesure du signal PWM avec un angles de +90° :
