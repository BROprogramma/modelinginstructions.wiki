# BRO modelleer-uitgangspunten 
__Dit is nog een voorstel__

## 1.	Niet het wiel opnieuw uitvinden
Ontwikkel zoveel mogelijk op basis van internationale (of nationale) informatiemodellen. Bv ISO, OGC, INSPIRE, informatiemodellen van andere basisregistraties of het IMMetingen. Het kan ook gaan om onderdelen uit die standaarden.  

Het liefst ook hergebruik in bovenstaande volgorde. Eerst internationaal, dan Europees, dan nationale wettelijke standaarden en als laatste nationaal gebruikte standaarden.  De volgorde is niet op voorhand bindend. Het kan om redenen juist gewenst zijn om bijvoorbeeld een nationale standaard te verkiezen boven een internationale.

Het kan zijn dat hergebruik van een compleet informatiemodel niet goed past omdat bijvoorbeeld de structuur (onderlinge relaties tussen klassen, eigenschappen van klassen) te ver afwijkt van wat binnen de BRO nodig is. In dat geval proberen we wel zo veel mogelijk de begrippen, de semantiek uit die modellen te hergebruiken. 

## 2.	Eerst begrippen definiëren, daarna modelleren
Eerst worden begrippen gedefinieerd, dan pas informatiemodellen gemaakt waarin de begrippen in samenhang tot elkaar gebracht worden. De begrippen uit de BRO modellen worden gepubliceerd in het geoconceptenregister. Ze hebben allemaal een persistente URI.

## 3.	NEN3610  volgen 
NEN3610 is één van de geo-standaarden op de pas-toe-of-leg-uit lijst en heeft als scope informatiemodellering. Het geeft termen, definities, relaties en algemene regels voor de uitwisseling van informatie over aan de aarde gerelateerde ruimtelijke objecten. De basismodelleerregels uit NEN3610 worden in BRO modellen gevolgd, en er wordt aangesloten bij het conceptuele (abstracte) model van de geografische werkelijkheid uit NEN3610.
NEN3610 volgen betekent ook dat 
-	ISO 19107 en ISO 19109 gevolgd worden.
-	UML als modelleertaal gebruikt wordt.

## 4.	Metamodel toepassen
Ten behoeve van de nieuwe Omgevingswet ontwikkelen KING, Kadaster en Geonovum een metamodel. De BRO informatiemodellen worden met dit metamodel (versie x) als uitgangspunt opgesteld. 

## 5.	Model driven approach hanteren
Documentatie en XML schema’s voor uitwisseling worden gegenereerd uit het informatiemodel.

## 6.	BRO gebruikers bedienen
De BRO modellen moeten de doelen van de BRO basisregistratie ondersteunen. Uiteindelijk gaat het om de gebruikers van de BRO. 

## 7.	Alleen productmodellen
Voor tranche 1 zijn domeinmodellen en productmodellen ontwikkeld. Het domeinmodel komt terug in de catalogus en is vrij van een bepaalde implementatie. Het productmodel is gebaseerd op een bepaalde implementatie zoals O&M. Voorstel is om direct NEN3610 conforme informatiemodellen te ontwikkelen omdat dit direct aansluit bij de implementatie (de gebruikers herkennen dit) en een stap uit het proces wordt gehaald. Dit laatste komt ten goede aan de planning.
Deze informatiemodellen zijn gelijk van opzet aan wat in tranche 1 een ‘productmodel’ heet. Het ‘domeinmodel’ komt te vervallen.

Onder een BRO informatiemodel komen indien nodig afgeleide productmodellen, bijvoorbeeld voor verschillende berichtsoorten voor inname en uitgifte. 

## 8.	Agile informatiemodellen ontwikkelen
BRO informatiemodellen worden op een Agile manier ontwikkeld. Zie programmaplan actielijn standaarden voor verdere uitwerking van dit punt.

## 9.	Uitstekend beheren
De BRO modellen moeten voldoen aan een vooraf gedefinieerde minimum kwaliteit. Beheer van de BRO standaarden wordt ingericht naar voorbeeld van BOMOS en Geonovum’s Beheer Geo-standaarden. BRO standaarden zijn open. Ze worden uitgegeven onder de volgende licentie: http://creativecommons.org/licenses/by-nd/3.0/nl/

## 10.	Deze uitgangspunten toepassen
Pas deze uitgangspunten toe of leg uit waarom niet. Waar een model NIET voldoet aan deze uitgangspunten moet dat verantwoord zijn in de gegevenscatalogus. 
