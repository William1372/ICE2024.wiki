Use cases for CPH Fitness
UC1 login:
Brugeren skal ved programmets start blive mødt med valget om enten at logge ind eller oprette en ny bruger. Her skal systemet spørge om brugernavn og password.
Hvis en bruger oprettes, gemmes den i databasen; hvis en bruger logger ind, skal brugerens data hentes. 
 
UC2 setGoals:
Brugeren indtaster sine data (herunder alder, højde, vægt og niveau beginner, intermediate, advanced)
Brugeren skal kunne sætte mål inden for løb, kropsvægt, kaloriemål, macromål.
Brugeren skal kunne se hvor langt de er nået i forhold til deres daglige kaloriemål
Målene skal gemmes hos den repræsentative bruger.
 
UC3 addRun:
Brugeren skal kunne logge sine løb med antal km løbet og tiden for løbet. 
// Løb gemmes i brugerens data.
 
UC4 showLog:
Log-system. Brugeren skal kunne se tidligere indtastede løb. Brugeren skal kunne slette og redigere i tidligere løb
 
UC5 weeklyUpdate:
Brugeren skal ved ugens slutning modtage en opgørelse for ugens forløb - samt en motiverende besked. Fx hvor mange km, der i alt er løbet, hurtigste km/t opnået, hvor meget de evt. skal træne i den kommende uge for fortsat at forbedre sig osv.
 
UC6 updateWeight:
Brugeren skal kunne opdatere sin vægt. 

UC7 editGoals:
Brugeren skal kunne rette i sine mål over tid i takt med at de får mere erfaring.

UC8 showLeaderboard:
Brugeren skal kunne få vist et scoreboard over fx ugens hurtigste løb, se hvilken bruger der har løbet flest km sammenlagt, etc.

UC9 deleteUser:
Brugeren skal kunne slette sine brugere og hermed også sine data

UC10 chooseChallenge:
Brugeren skal kunne vælge en challenge og skal kunne se sine fremskridt imod det mål 
 
UC11 chooseTrainingplan:
Brugeren skal kunne vælge en af programmets træningsplaner ud fra deres niveau (eventuelt foreslået ud fra en benchmark-test brugeren skal løbe) . Brugeren skal ved login kunne se dagens træning. 









Funktionelle krav for CPH Fitness
Brugeroprettelse:
Brugeren skal kunne oprette en konto med deres højde, vægt og alder.
Brugeren skal kunne vælge et mål (fx vægttab, muskelopbygning, eller vægtvedligeholdelse) fra en foruddefineret liste.
Træningsregistrering:
Brugeren skal kunne indtaste detaljer om deres træning, som f.eks.:
Distance
Tid
Puls (valgfrit)
Forbrændte kalorier (valgfrit)
Hvis brugeren ikke kender til puls og kalorier, skal systemet automatisk beregne et skøn baseret på distance, tid og brugerens vægt.
Uge- og månedsrapport:
Systemet skal give en ugentlig/månedlig opdatering om brugerens træning.
Brugeren skal få information om, hvor meget de har trænet, samt forslag til fremtidige træningsmål for at forbedre sig.
Hvis systemet opdager, at brugeren har trænet meget, skal der vises en besked om at hvile for at undgå overtræning.
Konkurrenceelement:
Brugeren skal kunne sammenligne sin træningsindsats med andre brugere i systemet.
Systemet skal vise ranglister for de brugere, der har trænet mest og overholdt deres mål.
Brugeren skal modtage badges ift. opnåede præstationer (fx. løbe et halv-/maraton på én session eller når man har løbet et vist antal kilometer).
Brugeren skal kunne vælge en challenge (eventuelt ud fra deres niveau: beginner, intermediate, advanced)


Kalorieindtag for vægttabsmål:
Hvis brugeren har et vægttabsmål, skal systemet give et forslag til, hvor mange kalorier de bør spise dagligt for at:
Tabe sig
Opbygge muskelmasse
Holde vægten
Hvis brugeren opnår et af sine mål, skal brugeren modtage et badge til sin bruger.
Fremskridts-grafik:
Systemet skal vise grafer, der illustrerer brugerens fremskridt over tid, baseret på mål og aktivitet.
Træningsplan forslag:
Systemet skal kunne give brugeren forslag til træningsplaner baseret på deres mål og nuværende fitnessniveau.
Ugentlige "Check-ins":
Brugeren skal kunne vælge deres motivationsniveau via et "check-in"-system.
Systemet skal give motiverende beskeder baseret på brugerens valgte motivationsniveau.

 
 
 

