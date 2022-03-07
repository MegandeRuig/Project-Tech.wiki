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

Formatters zijn middelen die ervoor zorgen dat de code overal hetzelfde format aan houd. Zo zorgen bepaalde formatters er bijvoorbeeld voor dat in de html over hetzelfde aantal tabjes zitten bij het nesten van de code. Hierdoor hoeven gebruikers niet meer moeilijk te doen wanneer er een keer per ongeluk een extra tab of spatie tussen de code staat, de formatter zorgt er namelijk voor dat dit weer opgelost wordt. Daarnaast zijn formatters ook handig voor projecten waarbij er met een groep wordt gewerkt, je stelt de vereisten van de code in in de formatter en vervolgens haalt elk teamlid zijn/haar code door de formatter waardoor het allemaal in dezelfde style is. Dit voorkomt dat elk teamlid met verschillende code komt aan zetten (de 1 gebruikt bijvoorbeeld 2 tabjes bij het nesten en de ander 1). Dit maakt de code overzichtelijker voor iedereen!

## De verschillende Formatters

1. Prettier: Prettier is een formatter die beschikbaar is voor verschillende code talen, denk hierbij aan JS, HTML, CSS, Markdown. Daarnaast kan de formatter ook in verschillende code editors gebruikt worden waaronder Visual Studio Code en dit is de code editor die voor mij persoonlijk van belang is. Ook zijn veel instellingen van Prettier customisable , zo kan er ingesteld worden dat Prettier de formatting doet en linters dit moeten negeren. En bepaalde documenten kunnen worden ignored door Prettier zodat deze bestanden niet worden aangeraakt door de formatter.

2. Beautify: Beautify is een formatter die ook gebruik maakt van verschillende code talen namelijk, JS, JSON, CSS, Sass en HTML. Ook is deze formatter beschikbaar voor beschikbaar voor Visual Studio Code. Verder kunnen met Beautify files geignored worden wanneer deze geen formatter nodig hebben en kan de indet_size per taal gemakkelijk worden aangepast in de config. Daarnaast is de gebruiksaanwijzing meer gebruikersvriendelijk waardoor alle functies van Beautify gemakkelijker te gebruiken zijn (naar mijn mening). 

3. Editorconfig: Editorconfig is een formatter die beschikbaar is voor zowel Python, Js, HTML, CSS en Markdown. De formatter is beschikbaar voor Visual Studio Code en de formatter is erg gebruiksvriendelijk mede doordat er op de site van Editorconfig al een voorbeeld config te zien is met de bijbehorende uitleg over hoe deze config gebruikt kan worden. Daarom staat editorconfig qua gebruiksvriendelijkheid boven beautify (naar mijn mening).

    | Kenmerken:                    	| Prettier 	| Beautify 	| Editorconfig 	|
    |-------------------------------	|----------	|----------	|--------------	|
    | JS                            	| Ja       	| Ja       	| Ja           	|
    | HTML                          	| Ja       	| Ja       	| Ja           	|
    | CSS                           	| Ja       	| Ja       	| Ja           	|
    | Markdown                      	| Ja       	| Nee      	| Ja           	|
    | Visual Studio Code compatible 	| Ja       	| Ja       	| Ja           	|
    | Gebruiksvriendelijk           	| Matig    	| Oke      	| Ja           	|

## Gekozen Formatter
Na de research heb ik ervoor gekozen om gebruik te gaan maken van Editorconfig omdat voor mij persoonlijk deze formatter de duidelijkste beschrijving heeft en daarom voor mij het beste te begrijpen is. Ook zijn alle talen die ik gebruik beschikbaar voor deze formatter en is hij ook te downloaden voor Visual Studio Code.


***


