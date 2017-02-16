# BRO modelleer-uitgangspunten 
__Dit is nog een voorstel__

## 1.	Do not reinvent
Base information models as much as possible on international or national standards. For example ISO / OGC standards like Obsevations & Measurements, INSPIRE themes, or information models of Dutch key registers. It is also possible to just reuse some elements from a standard.   

Preferably, reuse standards in the order in which they are named above. So: international standards first, European ones second, and national standards last. While this is a preference it is not a requirement. In a specific case it may be desirable to choose a national standard over an international one. 

Sometimes reuse of an information model is problematic because, for example, the structure (associations between classes, properties of classes) are too far removed from the requirements of the BRO domain. In that case, at least try to reuse the concepts and definitions i.e. the semantics of the standard.

## 2.	Define concepts before modeling
__THIS PRINCIPLE IS UNDER DISCUSSION__
First define the concepts in your universe of discourse, then create information models in which these concepts are used and the relations between them are modelled. BRO concepts are published in the geoconceptenregister. Each concept has a persistent URI.

__Rest needs translation __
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
