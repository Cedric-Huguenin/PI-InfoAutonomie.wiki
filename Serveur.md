# Installation serveur

1. Cloner le dépôt
2. Ouvrir un terminal
3. Exécuter `activator` puis `run -Dhttp.port=80 -Dhttps.port=443`

Il faut noter que le premier lancement peut-être long étant donné qu'Activator télécharge les dépendances.

# Utilisation serveur

## Capteur

Lorsque que la passerelle est appareillée à un nouveau capteur, les informations de ce dernier sont remontées au serveur via l'API. Il est alors possible d'éditer le nom, l'emplacement et la description du capteur.

Les données issues des capteurs sont automatiquement réceptionnées et stockées par le serveur pendant un délai donné. De base, l'intervalle de temps (accessible dans les paramètres) est positionné à `-1` : les données brutes ne sont jamais effacées. Le nombre correspond au délai de rétention des données en jour.

## BasicEvent

Les BasicEvents peuvent être définis dans l'interface. Il s'agit d'évènements de bas niveau associé à un capteur donné. Les trois méthodes de détections sont : 
- `delta` : une occurrence est enregistrée lorsque deux valeurs consécutives issues du capteur dépassent une certaine valeur ;
- `seuil` : une occurrence est enregistrée lorsque la valeur issue du capteur dépasse une valeur donnée ;
- `intervalle` : une occurrence est enregistrée lorsque la valeur issue du capteur n'appartient pas à l'intervalle défini par l'admin.

**Note** : les contacts de porte envoient la valeur `1` quand ils sont fermés et `0` quand ils sont ouverts. Les capteurs de présence envoient la valeur 1 en présence de mouvement, 0 sinon.

## Event

Les Event sont des évènements de haut niveau. Ils sont composés de plusieurs BasicEvents ainsi que d'une plage horaire. Une expression permet de définir les BasicEvents concernés. Cette expression peut contenir les opérateurs logique OU ( `||`), ET (`&&`) et NON (`!`).

## Alerte

Les alertes sont composées d'un évènement déclencheur, d'une expression et d'un délai. À partir de chaque occurrence de l'évènement déclencheur, l'expression sera évaluée en se basant sur les occurrences de BasicEvent et d'Event contenues dans l'intervalle de temps donné pour savoir si l'occurrence de l'alerte doit être créée ou non.

## API et Token

Certaines actions de l'[API](http://docs.iot3.apiary.io/) sont protégées par l'utilisation d'un token révocable. La liste des tokens est présente dans la base de données. Les modifications et ajouts se font à la main dans la base. (Voir [Accéder à la base de données](../Acc%C3%A9der-%C3%A0-la-base-de-donn%C3%A9es))

## Utilisateur

Le serveur dispose de deux types de comptes : admin et invité.
Le premier peut effectuer le paramétrage des évènements, des capteurs, des alertes.
Le second ne peut que consulter les données.
Les mots de passes sont hashés avec SHA-1.
Il faut insérer les utilisateurs à la main dans la base de données. (Voir [Accéder à la base de données](../Acc%C3%A9der-%C3%A0-la-base-de-donn%C3%A9es))