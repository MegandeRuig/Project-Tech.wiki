## Progressive Enhancement

De feature bestaat uit een registreer form en een login form. Beide deze forms zijn opgebouwd uit html en vervolgens verbeterd met extra gebruikersfeedback aan de hand van css en js. Hierdoor maakt de feature gebruik van Progressive Enhancement, de feature werkt namelijk nog steeds wanneer css en js niet beschikbaar zijn. Wanneer er door de browser van de gebruiker wel gebruik gemaakt kan worden van de css en js kan het form vervolgens extra feedback geven en voegt de css/js dus een verbetering toe aan het al werkende form.

Met de css wordt er namelijk aangegeven of de input valid is door een groene of rode border om de input te displayen:


![Screenshot (215)](https://user-images.githubusercontent.com/90252280/159026552-8b825ef5-95ac-47b1-b488-618a64809c47.png)

En met de js wordt na afloop van het registreren extra feedback gegeven door de value van de submit te veranderen: 


![Screenshot (217)](https://user-images.githubusercontent.com/90252280/159027053-8de14b9b-b5e9-43d5-a0c8-54e93e790455.png)

Kortom de progressive enhancement binnen deze feature zorgt ervoor dat het form steeds gebruiksvriendelijker wordt door extra hints te geven over de validatie. Terwijl zonder deze extra feedback de feature ook nog steeds bruikbaar is. 

## Web API

In deze feature wordt gebruik gemaakt van de Clipboard API (bron: https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API). Deze API zorgt ervoor dat tekst gekopieerd kan worden naar het clipboard van de gebruiker. Vaak willen gebruikers na het aanmaken van account hun username snel kunnen doorsturen naar een bekende zodat zij elkaar kunnen toevoegen. Daarom is ervoor gekozen om meteen bij het registratie formulier de gebruiker de optie te geven de ingevoerde username te kopiëren door middel van 1 simpele klik, zodat deze meteen naar een bekende doorgestuurd kan worden.        


