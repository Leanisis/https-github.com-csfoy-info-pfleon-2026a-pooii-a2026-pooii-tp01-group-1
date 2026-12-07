```mermaid
classDiagram
class FormPrincipale
class FormSaisie
class FormSuivi
class IVueLot
class ControleurLot
class ModeleLot
class IServiceLot
class ServiceLot
class IDepotLot
class DepotMemoire
class DepotJson
class LecteurJson
class RequeteLot
class IStrategieTri
class TriParNumero
class TriSecondaire

FormPrincipale ..|> IVueLot
FormPrincipale --> ControleurLot : clics
FormPrincipale --> FormSaisie : ouvre (modale)
FormPrincipale --> FormSuivi : ouvre (non modale)
FormSaisie ..> ControleurLot : enregistrer
ControleurLot --> IVueLot : affiche
ControleurLot --> IServiceLot : appelle
ControleurLot --> ModeleLot : publie apres succes
ModeleLot ..> FormPrincipale : notifie
ModeleLot ..> FormSuivi : notifie
ServiceLot ..|> IServiceLot
ServiceLot --> IDepotLot : utilise
DepotMemoire ..|> IDepotLot
DepotJson ..|> IDepotLot
DepotMemoire --> RequeteLot : filtre / tri / page
DepotJson --> RequeteLot : filtre / tri / page
DepotJson --> LecteurJson : lit et valide
RequeteLot --> IStrategieTri
TriParNumero ..|> IStrategieTri
TriSecondaire ..|> IStrategieTri
```
