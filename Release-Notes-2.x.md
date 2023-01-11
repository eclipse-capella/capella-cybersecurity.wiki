
## Describe Threats through Functional Chains and Scenarios

* Threats can be further described using Functional Chains and Scenarios, as it is done for Capabilities.
* This is the analog expected behavior: FC and Scenarios can describe desired usage contexts (Capabilities) but also undesired ones (Threats)

![image](https://user-images.githubusercontent.com/34767327/211793795-cd6337a0-5c93-45d0-97a1-d76f709bbcb7.png)

## Primary Assets of a "Enterprise" type

Currently in DARC the user can create Primary Assets of two types:

* Functional (regarding services provided by the system and to be protected)

* Information (regarding data manipulated by the system and to be protected).

However, other kinds of Primary Assets exist that do not map to this typology. Examples are "brand image", "technology superiority".

![image](https://user-images.githubusercontent.com/34767327/211793920-8320787a-6709-41f7-bbb4-c61aff7138ad.png)

## Association of security parameters CIAT to Threats

* Threats are now associated to security parameters
* Added confidentiality, integrity, availability, traceability, as for Primary Assets, Functions, Exchange Items)
![image](https://user-images.githubusercontent.com/34767327/211794072-0a74578c-9937-4a3c-925f-4f5624b018e2.png)

## Modelling of Threat Sources using other Actors

* Threat sources may pass through other Actors to attack the system.
* The user shall be able to identify how a Threat Source can use another Actor of the system to attack the system.
* This "use" relation shall be validated by the existence of functional exchanges, component exchanges or physical exchanges between them.

![image](https://user-images.githubusercontent.com/34767327/211794178-5c6c68cd-68eb-4328-8c76-cbac181dc90d.png)

## Define user-defined cybersecurity properties

PVMT VP is compatible with Cybersecurity Addon
Property applicable on cyber elements, and its possible to define rules for cyber classes

![image](https://user-images.githubusercontent.com/34767327/211794259-7de91ece-caae-4e8d-9102-e1ea9946da0f.png)

## Cybersecurity modelling available to OA, SA, LA, PA levels

* Activity Explorer support to create Diagrams with Cybersecurity decoration
* TDB diagrams support to OA, SA, LA, PA levels
* xAB diagrams support to to OA, SA, LA, PA levels
* Semanitc Browser, Properties,  Validation Rules, Bussines Queries extended to to OA, SA, LA, PA levels

## Top-Down Transition of Cybersecurity Elements and references

* Transition of Threats
* Transition of Primary Assets
* Transition of related elements

## Updated icons of FunctionalPrimaryAssets and InformationPrimaryAssets

![image](https://user-images.githubusercontent.com/34767327/211793426-be701fc3-1ae2-4c7a-9e4c-ad4e5e2cc1f5.png)

## Xhtml-docgen contribution for Cybersecurity Projects

XHTML docgen addon is now extended with DARC viewpoint
