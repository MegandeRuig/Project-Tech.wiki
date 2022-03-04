## Github Workflow

Om de GitHub georganiseerd te houden heb ik een Github workflow opgezet. Door gebruik te maken van deze workflow worden alle versies van de code up to date gehouden op Github en zijn oudere versies gemakkelijk terug te vinden. Om de nieuwere versies van de code te uploaden zal er gebruik gemaakt worden van de functies uit Visual Studio Code om het proces gemakkelijker te maken in vergelijking met het gebruik van de terminal.

### Branch

De eerste stap uit de workflow is het aanmaken van een extra branch waarin de nieuwste versies van de code geupload kunnen worden zodat niet meteen alles in de main branch staat en het door de war raakt. De extra branch kan bijvoorbeeld de naam ``Development branch`` krijgen. (Deze stap is alleen van belang voor de teamopdracht).

### Add commit

De tweede stap uit de Workflow is het maken van een commit nadat er changes gemaakt zijn in de code. Hiervoor zal ik gebruik maken van de Source Control in VSC. In de Source Control zullen eerst de files geadd worden die geupload moeten worden naar Github en vervolgens zal er een ``commit message`` aan toegevoegd worden. De layout van deze message bestaat uit:


***


Titel: ....


Body met uitleg: ....


Datum van changes : ....


Change gemaakt door: ....

***


In de ``commit message`` wordt duidelijk aangegeven wat er veranderd is, door wie dit is gedaan en wanneer het is gedaan zodat het ook voor andere mensen die aan de code moeten werken te volgen is. Daarnaast biedt het ook voor de editor zelf een goede manier om oudere versies van de code gemakkelijk terug te vinden.

### Pull Request

Vervolgens wordt er een ``pull request`` aangemaakt zodat er ook door andere gekeken kan worden naar de code die toegevoegd gaat worden aan de feature. Hierdoor blijft er iedereen up to date met wat er veranderd/toegevoegd wordt en kan er gediscussieerd worden over de kwaliteit van de code en of deze wel of niet toegevoegd mag worden aan de ``main branch``. Wanneer de code is goed gekeurd door iedereen kan deze worden toegevoegd aan de ``development branch``. 

### Merge

De laatste stap is het mergen van de code, wanneer alles voor de applicatie klaar is kan alles uit de ``development branch`` gehaald worden en in de ``main branch`` gezet worden zodat in deze branch nette en werkende code staat waar het hele development team achter staat.
