# BRO modelleer-uitgangspunten 
_This is a draft!_

## 1.	Do not reinvent
Base information models as much as possible on international or national standards. For example ISO / OGC standards like Obsevations & Measurements, INSPIRE themes, or information models of Dutch key registers. It is also possible to just reuse some elements from a standard.   

Preferably, reuse standards in the order in which they are named above. So: international standards first, European ones second, and national standards last. While this is a preference it is not a requirement. In a specific case it may be desirable to choose a national standard over an international one. 

A set of international standards to reuse components from is available in Enterprise Architect. See [Foundation schemas][1].

Sometimes reuse of an information model is problematic because, for example, the structure (associations between classes, properties of classes) is too far removed from the requirements of the BRO domain. In that case, at least try to reuse the concepts and definitions i.e. the semantics of the standard.

## 2.	Define concepts before modeling
_Uncertain if this will be a principle_

First define the concepts in your universe of discourse, then create information models in which these concepts are used and the relations between them are modelled. BRO concepts are published in the geoconceptenregister. Each concept has a persistent URI.

## 3.	Be NEN3610  compliant
_To be updated. NEN3610 and KKG relationship must be made clear and this principle updated accordingly._

NEN3610 is one of the geo-standards on the Dutch Comply or Explain list (pas-toe-of-leg-uit lijst). The scope of NEN3610 is information modeling. It supplies terms, definitions, and rules for the exchange of information about spatial objects that are related to the Earth. The general modeling rules and guidelines from NEN3610 are followed in BRO information models, and BRO classes are related to the conceptual (abstract) model of geographic reality from NEN3610. 

NEN3610 compliance also means that 
-	ISO 19107 and ISO 19109 are used.
-	UML is used as modeling language.

## 4.	Use Metamodel 
A general metamodel is being created by KING, Kadaster and Geonovum, with the goal of using the same meta model in information models created by these organizations and to be used for the DSO (Digital system for the environmental act, i.e. Digitaal stelsel omgevingswet). The BRO information models are based on this metamodel (versie 0.9). More specifically, a profile of this metamodel, which is explicitly aligned with ISO19109, is used. We call this KKG-ISO.

## 5.	Model driven approach 
Documentation and XML schema’s for exchange of BRO information are generated from the information models. 

## 6.	Serve the BRO users 
The BRO models must support the goals of the BRO key register. When it comes down to it, it's about the BRO users (more than the BRO data providers). 

## 7.	Domain models vs product models
For tranche 1, both domain models and product models were developed. Each domain model is described in a BRO catalog. Domain models are implementation independent. BRO product models are based on a certain implementation such as O&M. 

For later tranches, the idea is to create NEN3610 conformant information models directly and using O&M directly when it applies. The reason is that users recognize this and the number of modeling steps is reduced. 

So we only create information models in the sense of what was called 'product models' in tranche 1. 'domain models' are no longer created. 

'product models' in a different sense may be created. For one BRO information model, different product models may be created, for example for different messages for uploading BRO information and for requesting BRO information.  

## 8.	Agile development of information models 
BRO information models are created in an Agile way. See programmaplan actielijn standaarden for further description of the way of working. 

## 9.	Excellent maintenance 
_Uncertain if this will be a principle. This is about maintenance, not development of the standards. Maintenance might be responsibility of another organization and therefore out of scope for this list of principles._

The BRO models must comply with a previously defined minimum quality. Maintenance of BRO standards is organized in compliance with BOMOS and Geonovum’s "Beheer Geo-standaarden". BRO standards are open. They are published under the following license: http://creativecommons.org/licenses/by-nd/3.0/nl/

## 10. Naming conventions

* We use English language terms for the names of elements in the model i.e. classes, properties, definitions, etc. 

* We use CamelCase concatenated words for names of elements in the model i.e. class names, attribute names and target role name of relationships. 

* As documentation, we add both English and Dutch names and definitions in the model. 

## 11.	Comply to these principles or explain
Comply to these principles or explain why you can't. If a BRO information model does not comply with these principles, this must be stated and arguments must be given of the reasons why, in its catalog. 

[1]: https://github.com/BROprogramma/modelinginstructions/wiki/Foundation-schemas