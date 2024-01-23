# Testen

Je zit op een klanten portaal waarop je eenvoudig je wensen voor jou project kan uiten en de voortgang van je project kan volgen. 

## Taken die ik wil testen
* Responsive
* article:hover
* lees-meer klik element

## Scenario's
1. Als gebruiker wil ik mijn website ook op mijn mobiel kunnen gebruiken.
2. De verschillende fases die doorlopen worden in het project moeten duidelijk te zien zijn in het portaal.
* Opzet
* Design
* Development
* Testen
* Oplevering
3. Als je deze fase gevonden hebt kun je naar de pagina waar alle informatie hierover te zien is.

## Proef-test de scenario's

> 1. Als gebruiker wil ik mijn website ook op mijn mobiel kunnen gebruiken.
* Patrick: Dit lukt.
* Jesse: De website is helemaal responsive.

> 2. De verschillende fases die doorlopen worden in het project moeten duidelijk te zien zijn in het portaal.
* Patrick: Duidelijk te zien en door de icons die gebruikt zijn trekt het gelijk de aandacht.
* Jesse: Door de hover die erop zit is het duidelijk te zien dat dit om verschillende fases gaat.

> 3. Als je deze fase gevonden hebt kun je naar de pagina waar alle informatie hierover te zien is.
* Patrick: Lees meer tekst veranderen naar 'Ontdek de fases'.
* Jesse: Lees meer knop werkt nog niet maar is duidelijk te vinden. - De lijn boven het lees meer element bij alle fases gelijk maken met position absolute.

## HTML W3C Validator
Ik heb bij mijn eigen website de W3C Validator gebruikt om te controleren of mijn HTML voldoet aan de standaarden.

<img width="1470" alt="Scherm­afbeelding 2024-01-20 om 14 23 50" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/c14a4dcc-7ec3-4beb-b518-3af0bdcf7387">

Bij mij kwam als error naar boven dat er geen spaties in de naam van de afbeelding mogen staan.
Ik heb in plaats van spaties nu bij alle afbeeldingen streepjes (-) toegevoegd en is het probleem opgelost.

## Code review bij 3 andere studenten

Doormiddel van de W3C Validator heb ik bij 3 willekeurige studenten naar hun code gekeken en Issues ingeschoten.

### 1. Hadil | Project: Label A

**Issue**

<img width="1382" alt="Scherm­afbeelding 2024-01-20 om 15 04 09" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/74cf1590-886b-4657-a486-01a5749ab565">

**JS**

<img width="751" alt="Scherm­afbeelding 2024-01-21 om 10 29 41" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/06c57c5f-1be0-41e4-8cbe-683afb0a5fd1">

Hadil heeft als interactie een hamburger menu gemaakt die ook voor mobile responsive is. 
Ze heeft een event listener toegevoegd aan de hamburger knop. Wanneer er zo dus op de hamburger wordt geklikt, wordt in CSS de klasse 'active' aan/uit geschakeld door classList.toggle().
Ik vind dit slim gecodeerd en ik was zelf ook van plan om een hamburger menu toe te voegen als interactie, dus ik kan dit zeker gebruiken als voorbeeld.

### 2. Ilona | Project: Funda

<img width="1381" alt="Scherm­afbeelding 2024-01-21 om 10 08 27" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/1401d2dd-45d7-45c8-89c5-b8985308a910">

**JS**

<img width="845" alt="Scherm­afbeelding 2024-01-21 om 10 43 47" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/444d791c-1c2a-449c-b7d1-c42191a3a2eb">

Ilona heeft als interactie een 'Lees meer' link toegevoegd dat als er op 'Lees meer' wordt geklikt, de beschrijving wordt uitgeklapt of ingeklapt. 
De laatste regel 'return false;' kende ik nog niet. Door deze code kun je als je op de link klikt, je niet zomaar op een andere pagina terecht kan komen.


### 3. Damian | Project: Enrise

<img width="1381" alt="Scherm­afbeelding 2024-01-21 om 10 17 37" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/0807c593-45f7-4997-89f3-79b21aa9c011">

**JS**

<img width="805" alt="Scherm­afbeelding 2024-01-23 om 19 06 34" src="https://github.com/annelinderaadsheer/the-startup-responsive-interactieve-website/assets/144004885/4f8fc0c0-7d31-4c0e-9365-1f7f782de8e0">


Damain heeft als interactie een 'Download' knop toegevoegd dat als er op 'Download' wordt geklikt, er een soort formulier wordt uitgeklapt waar je een aantal gegevens kan invullen. Ik vind dit heel handig bedacht, omdat er zo niet ongevraagd onnodig veel informatie op de website staat, maar alleen zodra je hier op drukt.

Het stukje code 'style.display' is hier een handige manier voor om te bepalen of bepaalde dingen op de website te zien zijn of niet. Als je op de knop klikt, verandert de code de eigenschap display van bepaalde onderdelen. Zo worden sommige dingen zichtbaar en andere worden niet zichtbaar. 







