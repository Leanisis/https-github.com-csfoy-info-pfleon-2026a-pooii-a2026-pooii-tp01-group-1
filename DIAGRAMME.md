# Diagramme de responsabilitÃ©s de l'Ã©quipe â€” proposition Ã  valider

Les trois lots rÃ©pÃ¨tent les mÃªmes rÃ´les, chacun dans ses propres espaces de noms. Aucun projet d'un lot ne rÃ©fÃ©rence un projet d'un autre lot.

```mermaid
classDiagram
class FormPrincipale
class FormSaisie
class FormSuivi
class IVueLot
class ControleurLot
class ModeleLot
class AbonnementLot
class OperationDto
class IServiceLot
class ServiceLot
class IRepository~T~
class IDepotSpecifique
class IDepotReferences
class IStrategieTri
class TriParNumero
class TriSecondaire
class DepotMemoire
class DepotJson
class LecteurJson
class RequeteLot
class Entite
FormPrincipale ..|> IVueLot
FormPrincipale --> ControleurLot : clics et actualisation
FormPrincipale --> FormSaisie : modale DTO
FormPrincipale --> FormSuivi : ouverture non modale
FormSaisie ..> ControleurLot : delegate enregistrer
ControleurLot --> IVueLot : affichage
ControleurLot --> IServiceLot : appels
ControleurLot --> ModeleLot : publie apres succes
ModeleLot --> OperationDto : dernier instantane
ModeleLot --> AbonnementLot : subscribe
ModeleLot ..> FormPrincipale : OnNext
ModeleLot ..> FormSuivi : OnNext
ServiceLot ..|> IServiceLot
ServiceLot --> IDepotSpecifique
ServiceLot --> IDepotReferences : jointure
IDepotSpecifique --|> IRepository~T~
DepotMemoire ..|> IDepotSpecifique
DepotJson ..|> IDepotSpecifique
DepotMemoire --> RequeteLot : recherche commune
DepotJson --> RequeteLot : recherche commune
DepotJson --> LecteurJson : lecture validation conversion
DepotJson ..> Entite : ecriture
LecteurJson ..> Entite : conversion
RequeteLot --> IStrategieTri
TriParNumero ..|> IStrategieTri
TriSecondaire ..|> IStrategieTri
ServiceLot ..> Entite : action metier
```

| Lot | EntitÃ© | Port spÃ©cifique | Vue principale | Action |
|---|---|---|---|---|
| Commandes | Commande | IDepotCommandes | FormCommandes | Duplication / confirmation |
| Menu | ElementMenu | IDepotMenu | FormMenu | Retrait |
| RÃ©servations | Reservation | IDepotReservations | FormReservations | Annulation |

Avant : les deux dÃ©pÃ´ts rÃ©pÃ©taient le mÃªme filtre/tri/page et le dÃ©pÃ´t JSON lisait, validait et convertissait le fichier.
AprÃ¨s : RequeteLot concentre le filtre/tri/page; LecteurJson concentre la lecture, validation et conversion; DepotJson conserve l'orchestration de persistance et l'Ã©criture.

Contributions au diagramme : [chaque coÃ©quipier doit ajouter ce qu'il a rÃ©ellement vÃ©rifiÃ© et annotÃ©].
