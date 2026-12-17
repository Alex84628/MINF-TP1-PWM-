# MINF-TP1-PWM-
## Formule et calcule des valeur de configurations des Timers : 
Pour obtenir le temps de cycle désirer pour les différent Timer. Le presceler et le nombre de pas peuvent être modifier. Sachant que le timer fonctionne en 16bit, le nombre de pas ne dois pas dépasser la valeur de 65535 : 
### Timer 1
 **Parametre :**
  tcycle : 20ms
 / fmicro : 80MHz
 / presceler : 64

Nombre de pas = (tcycle * fmicro / presceler) - 1 = (20ms * 80MHz / 64) - 1 = 24999
### Timer 2
**Parametre :**
  fPWM : 40kHz
 / fmicro : 80MHz
 / presceler : 1

tcycle = 1/fPWM = 1/40kHz = 25us

Nombre de pas = (tcycle * fmicro / presceler) - 1 = (25us * 80MHz / 1) - 1 = 1999
### Timer 3
**Parametre :**
  tcycle : 7ms
 / fmicro : 80MHz
 / presceler : 16

Nombre de pas = (tcycle * fmicro / presceler) - 1 = (7ms * 80MHz / 16) - 1 = 34999
### Timer 4
**Parametre :**
  tcycle : 35us
 / fmicro : 80MHz
 / presceler : 1

Nombre de pas = (tcycle * fmicro / presceler) - 1 = (35us * 80MHz / 1) - 1 = 2799
## Formule et calcule des valeur de configurations des OC : 
Parametre utilisé :

<img width="578" height="444" alt="image" src="https://github.com/user-attachments/assets/db63d5c8-27cb-4334-bf77-a41e4fe4de53" />

OC2 pulse width :
**Parametre :**
  Timer 2 Nombre de pas : 1999

pulse width = (Timer 2 Nombre de pas/2) - 1 = 1999/2 = 999

OC3 pulse width :
**Parametre :**
  fmicro : 80MHz
 / presceler : 1
 / impulsionMin : 600ms
 / presceler : 1
 
1tick = prescaler/Fmicro = 16/80MHz=200ns

Avec 2.4->0.6 => tmillieu = 1.5ms

pulse width = (tmillieu/1ticks) - 1 = (1.5ms/200ns) - 1 = 7500

## Formule et calcule des valeur l'établissement des rapports cycliques :
### Pour le moteur DC :
**Parametre :**

 
PWM_Moteur = (pData->absSpeed * nombredepastimer2) / 100%;= (pData->absSpeed * 2000) / 100;

### Pour le servomoteur :
**Parametre :**

 
PWM_Servo = impulsionsmin + (pData->absAngle * deltaimpulsions) / anglemax = 600 + (pData->absAngle * 1800) / 180 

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
