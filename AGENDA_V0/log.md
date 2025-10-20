# Résultats des tests de grammaire — OptimTalk

**Fichier testé :** `C:\Users\ocram\TP1_Dialogue\AGENDA_V0\grammaire_horaire.grxml`
**Outil :** `ot_grammar_tester.exe` (OptimTalk Grammar Tester v1.10)

---

##  Résultats valides

| Entrée utilisateur                         | Heure | Minute | Total (min) | Texte interprété                    |
| ------------------------------------------ | ----- | ------ | ----------- | ----------------------------------- |
| une heure                                  | 1     | 0      | 60          | une heures                          |
| une heure dix                              | 1     | 10     | 70          | une dix                             |
| deux heures et quart                       | 2     | 15     | 135         | deux quart                          |
| trois heures vingt-cinq                    | 3     | 25     | 205         | trois vingt cinq                    |
| quatre heures trente                       | 4     | 30     | 270         | quatre trente                       |
| cinq heures moins vingt-cinq               | 4     | 35     | 275         | cinq heures moins vingt cinq        |
| six heures moins le quart                  | 5     | 45     | 345         | six heures moins quart              |
| sept heures quarante-cinq                  | 7     | 45     | 465         | sept quarante cinq                  |
| huit heures moins douze                    | 7     | 48     | 468         | huit heures moins douze             |
| neuf heures moins cinq                     | 8     | 55     | 535         | neuf heures moins cinq              |
| midi                                       | 12    | 0      | 720         | midi                                |
| midi et quart                              | 12    | 15     | 735         | midi quart                          |
| midi et demi                               | 12    | 30     | 750         | midi demi                           |
| midi moins le quart                        | 11    | 45     | 705         | midi heures moins quart             |
| dix heures trente                          | 10    | 30     | 630         | dix trente                          |
| onze heures cinq                           | 11    | 5      | 665         | onze cinq                           |
| douze heures cinquante-cinq                | 12    | 55     | 775         | douze cinquante cinq                |
| treize heures trente                       | 13    | 30     | 810         | treize trente                       |
| quatorze heures                            | 14    | 0      | 840         | quatorze heures                     |
| quinze heures quarante                     | 15    | 40     | 940         | quinze quarante                     |
| seize heures cinq                          | 16    | 5      | 965         | seize cinq                          |
| dix-sept heures dix-sept                   | 17    | 17     | 1037        | dix sept dix sept                   |
| dix-huit heures                            | 18    | 0      | 1080        | dix huit heures                     |
| vingt heures vingt-deux                    | 20    | 22     | 1222        | vingt vingt deux                    |
| vingt-deux heures seize                    | 22    | 16     | 1336        | vingt deux seize                    |
| vingt-trois heures moins dix               | 22    | 50     | 1370        | vingt trois heures moins dix        |
| vingt-quatre heures dix                    | 24    | 10     | 1450        | vingt quatre dix                    |
| minuit                                     | 0     | 0      | 0           | minuit                              |
| minuit et quart                            | 0     | 15     | 15          | minuit quart                        |
| minuit moins trois                         | 23    | 57     | 1437        | minuit heures moins trois           |
| minuit vingt-cinq                          | 0     | 25     | 25          | minuit vingt cinq                   |
| trente heures dix                          | 30    | 10     | 1810        | trente dix                          |
| soixante-quinze heures cent cinquante-huit | 75    | 158    | 4658        | soixante quinze cent cinquante huit |
| dans une heure                             | 1     | 0      | 60          | une heures                          |
| trente heures quarante                     | 30    | 40     | 1840        | trente quarante                     |

---

##  Entrées non reconnues

| Entrée utilisateur                     | Erreur         |
| -------------------------------------- | -------------- |
| vingt et une heures onze               | DOES NOT MATCH |
| trente heures et quarante minutes      | DOES NOT MATCH |
| trente heures et quarante minute       | DOES NOT MATCH |
| trente heures  quarante minute         | DOES NOT MATCH |
| à dix-neuf heures moins cinquante-deux | DOES NOT MATCH |
| à dix-neuf heures cinquante-deux       | DOES NOT MATCH |

---

## Observations

* Les formes avec **"vingt et une"** ne sont pas reconnues → problème de gestion du féminin.
* Les constructions explicites avec **"et X minutes"** échouent (ex. “trente heures et quarante minutes”).
* Les expressions avec **"à"** ne sont pas couvertes (“à dix-neuf heures ...”).

---
logs brut:
```bash
C:\Users\ocram\TP1_Dialogue\Optimtalk>.\ot_grammar_tester.exe C:\Users\ocram\TP1_Dialogue\AGENDA_V0\grammaire_horaire.grxml

OptimTalk Grammar Tester (version 1.10)
========================
Copyright (c) 2004-2010 OptimSys, s.r.o., Czech Republic
  http://www.optimsys.cz

Testing grammar file:/C:/Users/ocram/TP1_Dialogue/AGENDA_V0/grammaire_horaire.grxml
Enter an utternace or press Enter to finish:
une heure
Semantic result: {
  heure: 1,
  minute: 0,
  total_minutes: 60,
  text: "une heures"
}
Enter an utternace or press Enter to finish:
une heure dix
Semantic result: {
  heure: 1,
  minute: 10,
  total_minutes: 70,
  text: "une dix"
}
Enter an utternace or press Enter to finish:
deux heures et quart
Semantic result: {
  heure: 2,
  minute: 15,
  total_minutes: 135,
  text: "deux quart"
}
Enter an utternace or press Enter to finish:
trois heures vingt cinq
Semantic result: {
  heure: 3,
  minute: 25,
  total_minutes: 205,
  text: "trois vingt cinq"
}
Enter an utternace or press Enter to finish:
quatre heures trente
Semantic result: {
  heure: 4,
  minute: 30,
  total_minutes: 270,
  text: "quatre trente"
}
Enter an utternace or press Enter to finish:
cinq heures moins vingt cinq
Semantic result: {
  heure: 4,
  minute: 35,
  total_minutes: 275,
  text: "cinq heures moins vingt cinq"
}
Enter an utternace or press Enter to finish:
six heures moins le quart
Semantic result: {
  heure: 5,
  minute: 45,
  total_minutes: 345,
  text: "six heures moins quart"
}
Enter an utternace or press Enter to finish:
sept heures quarante cinq
Semantic result: {
  heure: 7,
  minute: 45,
  total_minutes: 465,
  text: "sept quarante cinq"
}
Enter an utternace or press Enter to finish:
huit heures moins douze
Semantic result: {
  heure: 7,
  minute: 48,
  total_minutes: 468,
  text: "huit heures moins douze"
}
Enter an utternace or press Enter to finish:
neuf heures moins cinq
Semantic result: {
  heure: 8,
  minute: 55,
  total_minutes: 535,
  text: "neuf heures moins cinq"
}
Enter an utternace or press Enter to finish:
midi
Semantic result: {
  heure: 12,
  minute: 0,
  total_minutes: 720,
  text: "midi"
}
Enter an utternace or press Enter to finish:
midi et quart
Semantic result: {
  heure: 12,
  minute: 15,
  total_minutes: 735,
  text: "midi quart"
}
Enter an utternace or press Enter to finish:
midi et demi
Semantic result: {
  heure: 12,
  minute: 30,
  total_minutes: 750,
  text: "midi demi"
}
Enter an utternace or press Enter to finish:
midi moins le quart
Semantic result: {
  heure: 11,
  minute: 45,
  total_minutes: 705,
  text: "midi heures moins quart"
}
Enter an utternace or press Enter to finish:
dix heure trente
Semantic result: {
  heure: 10,
  minute: 30,
  total_minutes: 630,
  text: "dix trente"
}
Enter an utternace or press Enter to finish:
onze heures cinq
Semantic result: {
  heure: 11,
  minute: 5,
  total_minutes: 665,
  text: "onze cinq"
}
Enter an utternace or press Enter to finish:
douze heures cinquante cinq
Semantic result: {
  heure: 12,
  minute: 55,
  total_minutes: 775,
  text: "douze cinquante cinq"
}
Enter an utternace or press Enter to finish:
treize heures trente
Semantic result: {
  heure: 13,
  minute: 30,
  total_minutes: 810,
  text: "treize trente"
}
Enter an utternace or press Enter to finish:
quatorze heures
Semantic result: {
  heure: 14,
  minute: 0,
  total_minutes: 840,
  text: "quatorze heures"
}
Enter an utternace or press Enter to finish:
quinze heures quarante
Semantic result: {
  heure: 15,
  minute: 40,
  total_minutes: 940,
  text: "quinze quarante"
}
Enter an utternace or press Enter to finish:
seize heures cinq
Semantic result: {
  heure: 16,
  minute: 5,
  total_minutes: 965,
  text: "seize cinq"
}
Enter an utternace or press Enter to finish:
dix sept heures dix sept
Semantic result: {
  heure: 17,
  minute: 17,
  total_minutes: 1037,
  text: "dix sept dix sept"
}
Enter an utternace or press Enter to finish:
dix huit heure
Semantic result: {
  heure: 18,
  minute: 0,
  total_minutes: 1080,
  text: "dix huit heures"
}
Enter an utternace or press Enter to finish:
vingt heures vingt deux
Semantic result: {
  heure: 20,
  minute: 22,
  total_minutes: 1222,
  text: "vingt vingt deux"
}
Enter an utternace or press Enter to finish:
vingt et une heures onze
DOES NOT MATCH
Enter an utternace or press Enter to finish:
vingt et une heures onze
DOES NOT MATCH
Enter an utternace or press Enter to finish:
vingt deux heures seize
Semantic result: {
  heure: 22,
  minute: 16,
  total_minutes: 1336,
  text: "vingt deux seize"
}
Enter an utternace or press Enter to finish:
vingt trois heures moins dix
Semantic result: {
  heure: 22,
  minute: 50,
  total_minutes: 1370,
  text: "vingt trois heures moins dix"
}
Enter an utternace or press Enter to finish:
vingt quatre heures dix
Semantic result: {
  heure: 24,
  minute: 10,
  total_minutes: 1450,
  text: "vingt quatre dix"
}
Enter an utternace or press Enter to finish:
minuit
Semantic result: {
  heure: 0,
  minute: 0,
  total_minutes: 0,
  text: "minuit"
}
Enter an utternace or press Enter to finish:
minuit et quart
Semantic result: {
  heure: 0,
  minute: 15,
  total_minutes: 15,
  text: "minuit quart"
}
Enter an utternace or press Enter to finish:
minuit moins trois
Semantic result: {
  heure: 23,
  minute: 57,
  total_minutes: 1437,
  text: "minuit heures moins trois"
}
Enter an utternace or press Enter to finish:
minuit vingt cinq
Semantic result: {
  heure: 0,
  minute: 25,
  total_minutes: 25,
  text: "minuit vingt cinq"
}
Enter an utternace or press Enter to finish:
trente heures dix
Semantic result: {
  heure: 30,
  minute: 10,
  total_minutes: 1810,
  text: "trente dix"
}
Enter an utternace or press Enter to finish:
soixante quinze heures cent cinquante huit
Semantic result: {
  heure: 75,
  minute: 158,
  total_minutes: 4658,
  text: "soixante quinze cent cinquante huit"
}
Enter an utternace or press Enter to finish:
dans une heure
Semantic result: {
  heure: 1,
  minute: 0,
  total_minutes: 60,
  text: "une heures"
}
Enter an utternace or press Enter to finish:
trente heures et quarante minutes
DOES NOT MATCH
Enter an utternace or press Enter to finish:
trente heures et quarante minute
DOES NOT MATCH
Enter an utternace or press Enter to finish:
trente heures  quarante minute
DOES NOT MATCH
Enter an utternace or press Enter to finish:
trente heures  quarante
Semantic result: {
  heure: 30,
  minute: 40,
  total_minutes: 1840,
  text: "trente quarante"
}
Enter an utternace or press Enter to finish:
a dix neuf heures moins cinquante-deux
DOES NOT MATCH
Enter an utternace or press Enter to finish:
a dix neuf heures cinquante-deux
DOES NOT MATCH
Enter an utternace or press Enter to finish:

