## Wat zijn Linters?

Een linter is een middel dat ervoor zorgt dat syntax errors gemakkelijker gedetecteerd worden om de gebruiker te helpen. Naast het detecteren kunnen linters ook de betreffende syntax errors oplossen zodat de gebruiker dit niet hoeft te doen. Kortom linters zorgen ervoor dat je code weer werkend wordt.

## De verschillende Linters

1. ESLint: Eslint is een linter die ervoor zorgt dat syntax errors in de Javascript file(s) gedetecteerd worden en opgelost worden. Wat deze linter beter maakt dan de meeste andere is dat hij kan scannen op alle verschillende vormen van Javascript, denk hierbij aan JSX, ECMA Script 5, ECMA Script 6, ECMA Script 7. De gebruiker heeft zelf de mogelijkheid om 1 van deze vormen van JS van te voren te selecteren en vervolgens de scan te laten beginnen. 

2. Markdownlint: Markdownlint is een linter voor de markdown language. Met de Markdownlinter kunnen fouten uit de markdown gehaald worden, de fouten worden weergeven door een golfvormige groene lijn onder de regel. Vervolgens kunnen warnings en errors bekeken worden in de Errors and Warnings dialog, hier zullen ook de oplossingen voor het probleem weergeven worden. Echter moet de oplossing nog wel zelf door de gebruiker worden doorgevoerd en wordt dit niet automatisch gedaan door de linter.

3. Stylelint: Stylelint is een linter voor de css file. Met deze linter kunnen fouten uit het css bestand gedectecteerd worden, denk hierbij aan fout geschreven hex colors en dubbele (overbodige) selectoren. Maar naast het detecteren van fouten denkt de linter ook na over consequente styling, wanneer de gebruiker bijvoorbeeld bij elke font-size pt als maat gebruikt zal er een warning komen wanneer de gebruiker opeens px gebruikt als maat voor de font-size.

   | Kenmerken:                   	| ESLint 	| Markdownlint 	| Stylelint 	|
   |------------------------------	|--------	|--------------	|-----------	|
   | JS                           	| Ja     	| Nee          	| Nee       	|
   | Markdown                     	| Nee    	| Ja           	| Nee       	|
   | CSS                          	| Nee    	| Nee          	| Ja        	|
   | Fouten detecteren            	| Ja     	| Ja           	| Ja        	|
   | Fouten oplossen              	| Ja     	| Nee          	| Ja        	|
   | Consequente  code doorvoeren 	| Nee    	| Nee          	| Ja        	|


## Gekozen Linters

Na uitgebreid onderzoek te hebben gedaan heb ik ervoor gekozen om alle drie de bovenstaande editors te installeren. Hoewel Stylelint het beste uit de test komt met alle pluspunten in vergelijking met bijvoorbeeld Markdownlint heeft elke linter een eigen code taal waarop gefocussed wordt en daarom kan ik ze alle drie gebruiken. ESLint voor de JS, Markdownlint voor de Markdown in de wiki en Stylelint voor de css van het project.
***


## Wat zijn Formatters?

