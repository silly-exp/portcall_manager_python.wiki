## Avertissement
Pour le moment ce document se présente surtout comme un ensemble de notes probablement assez disparates qui ont pour objet de fixer mes idées sur la définition du logiciel. La cible de ce document lorsque les étapes d'explorations seront terminées est bien de fournir une spécification des outils développés. Cependant, si vous constaté un incohérence, un imprécision ou une erreur concernant le métier n'hésitez pas à le signaler par un ticket dans l'onglet "issues".

## Gestion des escales (stopover)
### Qu'est-ce qu'une escale?
* Une escale concerne un unique navire (vessel) dans un unique port (port) et est associée à un identifiant unique (callShipId).
* L'escale est prévisionnelle et peut être annulée tant que le navire n'est pas entré dans le port.
* Lorsque le navire entre dans le port l'escale est "en cours" et il n'est plus possible de l'annuler.
* L'escale se terminera lorsque le navire quittera le port.
* Un navire entre dans le port le plus souvent en arrivant de la mer et en passant la digue du port. Il peut cependant sortir d'un chantier naval ou d'un abri d'hivernage
* Un navire quitte le port le plus souvent en reprenant la mer, mais aussi en rejoignant un abri d'hivernage, une cale sèche pour maintenance ou en étant détruit.
* Si le navire ou le port change avant la concrétisation de l'escale celle-ci est annulée et une nouvelle doit être créée à sa place.
* Au cours de l'escale le navire va effectuer plusieurs mouvements: au moins un mouvement d'entrée et un mouvement de sortie, mais il peut aussi effectuer autant de mouvements internes au port (déhalage) que nécessaire, par exemple pour changer de terminal lorsque la cargaison de sortie n'est pas disponible sur le quai de déchargement de la cargaison d'entrée.

### Les états d'une escale
* prévisionnelle: le consignataire a indiqué au port qu'il souhaite faire escale à une date donnée. Les détails de l'escale peuvent être modifiés pendant la négociation avec les services portuaires et la capitainerie.
* annulée: L'escale peut être annulée à tout moment à partir de l'état prévisionnelle.
* en cours: de l'entrée dans le port jusqu'à la sortie du port
* terminée: à partir de la sortie du port
* consolidée: les informations de cette escale sont archivées par la capitainerie et il n'est définitivement plus possible de la modifier.

L'état prévisionnelle est décomposé en sous état correspondant à des étapes de la négociation des ressources portuaires avec les acteurs du port:
* information
* confirmée
* validée pour mouvement

### Les acteurs intervenant dans la négociation de l'escale.
* le consignataire
* la capitainerie
* la vigie
* le pilote
* le lamaneur
* le manutentionnaire
* ...

### les fonctions de l'application




