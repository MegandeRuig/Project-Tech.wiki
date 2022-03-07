## Inleiding

Om een goed overzichtelijk bestand te maken voor de code van de feature is het handig om de code aan bepaalde voorwaarden te laten voldoen. Op deze pagina staan deze voorwaarden beschreven zodat deze makkelijk gevolgd kunnen worden. 

## De algemene code standaarden

### 1. Herhaal geen code:

Om de code zo overzichtelijk mogelijk te houden is het nodig om dubbele code te verwijderen uit de bestanden, want de code is gemakkelijker te volgen wanneer dingen er niet dubbel instaan.

### 2. Gebruik comments:

Jouw geschreven code kan voor andere personen soms lastig te volgen zijn wanneer zij het voor de eerste keer zien en wanneer jijzelf een tijdje niet aan de code hebt gewerkt is het gemakkelijk om de draad kwijt te raken. Om dit te voorkomen is het handig om overal comments te gebruiken. Deze comments geven bij bijvoorbeeld JS weer waar de code voor is ``vb: // Open menu function`` en bij css kunnen de comments aangeven welke styling bij welke section van de pagina hoort ``vb: // Nav van de header styling // ``. 

Om de code dus zo overzichtelijk mogelijk te maken zal bij elke functie in JS worden genoteerd waar deze voor dient en zal bij elke styling die behoord tot een gedeelte van een bepaalde pagina worden benoemt bij welk gedeelte deze styling behoort. Hierdoor kan alles gemakkelijk worden begrepen en hoef je niet eindeloos door de css heen te scrollen om een gedeelte van je styling te vinden.

### 3. Benoem de maker

Vaak loop je tijdens het schrijven van code aan tegen problemen en zijn hier op het internet veel oplossingen voor te vinden. Wanneer deze oplossing gevonden is en er een stuk code gekopieerd word is het echter wel de bedoeling dat de maker van deze code erbij benoemt wordt. (Het gebruiken van al bestaande code mag zolang er wel bij wordt benoemd wie de geniale oplossing bedacht heeft).

***

## HTML Code standaarden

### Nesten

Om mooie html te schrijven worden elementen vaak genest. Echter doet iedereen dit op een andere manier, de 1 doet het met 1 tabje en de ander met 2 tabjes. Voor dit project worden elementen genest met maar 1 tab zodat alle html er hetzelfde uitziet en het overzichtelijk is.

### Semantische HTML

Html kan heel onoverzichtelijk worden wanneer er veel classes en id's gebruikt worden daarom is er voor gekozen om voor deze feature zo min mogelijk gebruik te maken van deze twee functies. Daarnaast is moeten er ook zo min mogelijk div's en span's worden gebruikt in de html om het zo semantisch mogelijk te houden.


***


## CSS Code standaarden

### CSS Format

Om de css overzichtelijk te houden wordt er gebruik gemaakt van een layout wanneer er een element geselecteerd wordt en gestyled wordt. Dit is een voorbeeld van de layout die wordt aan gehouden:

h2 {
   font-size: 15pt;
   font-weight: 800;
} 

Deze layout zorgt ervoor dat de css niet op 1 regel komt te staan en het onoverzichtelijk wordt.

### CSS Colors

In een project worden vaak maar een aantal kleuren gebruikt. Om deze kleuren door het hele project hetzelfde te houden kunnen deze boven aan de css in de ``:root`` worden genoteerd en kunnen ze vervolgens overal verwerkt worden door:

h2 {
   color: var(--primary-color);
}

Dit zorgt er ook voor dat wanneer er besloten wordt een kleur in het project te veranderen deze simpel alleen in de root veranderd hoeft te worden en verder overal automatisch aangepast wordt in plaats van dat er handmatig door de gehele code de color code veranderd moet worden.

### Geen inline style

De css en de html worden gescheiden gehouden in dit project. Kortom er mag geen inline styling gebruikt worden in de html omdat het bestand anders erg onoverzichtelijk wordt.


***


## JS Code Standards

### Variabele

De variabele in de JS moeten altijd een betekenis volle naam hebben, zo moet er bijvoorbeeld geen gebruik worden gemaakt van section1 maar bijvoorbeeld navbar. Daarnaast wordt er gebruik gemaakt van 1 versie van JS in dit geval is dit ES6 dit betekend dat de variabele worden opgeslagen met ``const`` in plaats van ``var``. 

***
