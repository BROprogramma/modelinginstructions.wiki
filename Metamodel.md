BRO information models are created using Unified Modeling Language (UML), more specifically class diagrams. The metamodel ([Metamodel voor informatiemodellen][1]) defines the model elements that are used to create information models. Some elements are standard UML, others are specific extensions of the UML metamodel. The Metamodel also gives some modeling rules and guidelines. 

The Metamodel is a product of collaboration between Kadaster, KING and Geonovum. It is not completely finished and therefore not publicly available yet. It is also known as the 'KKG' metamodel. 

The Metamodel is implemented in a UML profile that contains stereotypes and tagged values for use in our UML modeling tool of choice, Enterprise Architect. Imvertor also implements this UML profile and checks conformance of UML models against it.

BRO models information on two different levels, both supported by this metamodel: 
- Conceptual models. These are modeled in compliance with the Metamodel voor informatiemodellen. 
- Logical models. These are modeled in compliance with an extension of this metamodel, 'KKG-ISO', based on NEN 3610 and the ISO-TC211 modeling rules for geo-information. 

[1]: https://www.geonovum.nl/onderwerpen/informatiemodellen/nationaal-metamodel-voor-informatiemodellering



