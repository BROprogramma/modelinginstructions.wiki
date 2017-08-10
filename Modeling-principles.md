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

## 3. Define conceptual and logical models
BRO information models are created on two abstraction levels: conceptual (also known as 'domain models') and logical (also known as 'product models'). 

For each registration object a conceptual information model is created first. This model must be complete in terms of classes, properties, (attributes and associations including their cardinalities) and definitions and other metadata of all these modeling components. The conceptual model uses Dutch language for all components, but also contains English translations. It describes the registration object independent of software implementation. 

When the conceptual model is complete (or near completion) a logical model is derived from it. In this model, the English translations of Dutch terms are used as names of components. The logical model describes the registration object in terms of its implementation in software systems. 

## 4.	Use Metamodel 
A general metamodel, the [Metamodel voor informatiemodellen][2] has been created by KING, Kadaster and Geonovum, with the goal of using the same meta model in information models created by these organizations and to be used for the DSO (Digital system for the environmental act, i.e. Digitaal stelsel omgevingswet). The BRO information models are based on this meta model (versie 1.0). More specifically:
* Conceptual BRO models are compliant to the Metamodel voor informatiemodellen (KKG).
* Logical BRO models are compliant to a profile of this metamodel (KKG-ISO), which is explicitly aligned with ISO19109. 

## 5.	For logical models: Be NEN3610  compliant
NEN3610 is one of the geo-standards on the Dutch Comply or Explain list (pas-toe-of-leg-uit lijst). The scope of NEN3610 is information modeling. It supplies terms, definitions, and rules for the exchange of information about spatial objects that are related to the Earth. 

The general modeling rules and guidelines from NEN3610 are followed in BRO logical information models, and BRO classes in these models are related to the conceptual (abstract) model of geographic reality from NEN3610. 

NEN3610 compliance also means that 
-	ISO 19107 and ISO 19109 are used.
-	UML is used as modeling language.

BRO conceptual models do not have to be NEN3610 compliant. 

## 6.	Model driven approach 
Documentation and XML schema’s for exchange of BRO information are generated from the information models. 

## 7.	Serve the BRO users 
The BRO models must support the goals of the BRO key register. When it comes down to it, it's about the BRO users (more than the BRO data providers). 

## 8.	Domain models vs product models
For tranche 1, both domain models and product models were developed. Each domain model is described in a BRO catalog. Domain models are implementation independent. BRO product models are based on a certain implementation such as O&M. 

For later tranches, the idea is to create NEN3610 conformant information models directly and using O&M directly when it applies. The reason is that users recognize this and the number of modeling steps is reduced. 

So we only create information models in the sense of what was called 'product models' in tranche 1. 'domain models' are no longer created. 

'product models' in a different sense may be created. For one BRO information model, different product models may be created, for example for different messages for uploading BRO information and for requesting BRO information.  

## 9.	Agile development of information models 
BRO information models are created in an Agile way. See programmaplan actielijn standaarden for further description of the way of working. 

## 10.	Excellent maintenance 
_Uncertain if this will be a principle. This is about maintenance, not development of the standards. Maintenance might be responsibility of another organization and therefore out of scope for this list of principles._

The BRO models must comply with a previously defined minimum quality. Maintenance of BRO standards is organized in compliance with BOMOS and Geonovum’s "Beheer Geo-standaarden". BRO standards are open. They are published under the following license: http://creativecommons.org/licenses/by-nd/3.0/nl/

## 11. Naming conventions
Conceptual models: 
* We use Dutch language terms for the names of elements in the model i.e. classes, properties, definitions, etc. 
* We use natural language words or word combinations with spaces between them, for names of elements in the model i.e. class names, attribute names and target role name of relationships. 
 * As documentation, we add English names and definitions in the model. 

Logical models: 
* We use English language terms for the names of elements in the model i.e. classes, properties, definitions, etc. English names from documentation of the corresponding conceptual model are used as input.
* We use CamelCase concatenated words for names of elements in the model i.e. class names, attribute names and target role name of relationships.

## 11.	Comply to these principles or explain
Comply to these principles or explain why you can't. If a BRO information model does not comply with these principles, this must be stated and arguments must be given of the reasons why, in its catalog. 

[1]: https://github.com/BROprogramma/modelinginstructions/wiki/Foundation-schemas
[2]: https://github.com/BROprogramma/modelinginstructions/wiki/Metamodel