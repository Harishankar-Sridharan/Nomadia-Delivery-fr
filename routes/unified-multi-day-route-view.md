# Vue unifiée des tournées sur plusieurs jours

**La vue unifiée des tournées sur plusieurs jours** affiche chaque tournée avec nuitée sur une seule ligne continue dans la vue Gantt. Jusqu’à présent, une tournée qui s’étend sur plusieurs jours apparaissait sur une ligne distincte pour chaque jour, dispersée entre les autres tournées, et les planificateurs devaient reconstituer la tournée à la main. Avec l’option **Fusionner les tournées sur plusieurs jours**, vous voyez d’un coup d’œil la durée complète de chaque tournée avec nuitée et ses périodes de repos, ce qui réduit les erreurs de planification.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur ayant accès à la page **Simulation** ou à la page **Missions**.
* Disposez de tournées qui s’étendent sur plus d’un jour, par exemple des tournées planifiées avec des nuitées. Pour plus d’informations, consultez [Simulation](../simulation/simulation.md).

## Présentation de la fonctionnalité

* **Fusionner les tournées sur plusieurs jours** : l’option de la barre d’outils Gantt de la page **Simulation** et de la page **Missions**. Elle est désactivée par défaut, et votre choix est conservé d’une session à l’autre.
* **Une seule ligne continue** : lorsque l’option est activée, chaque tournée avec nuitée devient une seule ligne qui s’étend sur les colonnes des jours, côte à côte. Chaque visite, chaque marqueur de début et de fin reste à sa position exacte.
* **Pont de nuit** : la période de repos entre deux jours est affichée sous forme de barre hachurée avec une icône de lit, tracée à l’échelle réelle du temps. Survolez-la pour voir l’heure exacte de fin d’un jour et l’heure de début du jour suivant.
* **Période et nombre de jours** : les lignes sur plusieurs jours affichent leur période complète et un badge avec le nombre de jours, pour se distinguer des tournées d’une seule journée.
* **Détail par jour** : cliquez sur le chevron d’une tournée sur plusieurs jours pour ouvrir une sous-ligne par jour, avec le numéro du jour, le jour de la semaine, la date, les heures de travail et le nombre de visites. Les tournées d’une seule journée n’ont pas de chevron.
* **Pages Simulation et Missions** : la même option et la même vue unifiée sont disponibles dans les deux vues Gantt, pour vérifier la continuité des nuitées sans revenir à la simulation.

## Afficher les tournées sur plusieurs jours sur une seule ligne

1. Accédez à la page **Simulation** ou à la page **Missions**.
2. Dans le panneau des tournées, cliquez sur la vue **Gantt**.

![La vue Gantt du panneau des tournées](../.gitbook/assets/UnifiedMultiDayRoute_FR_001.jpg)

3. Dans la barre d’outils Gantt, activez **Fusionner les tournées sur plusieurs jours**.

### Résultat

Chaque tournée avec nuitée est affichée sur une seule ligne continue à travers les colonnes des jours, avec sa période, un badge du nombre de jours et un pont de nuit hachuré pour chaque période de repos. Les tournées d’une seule journée ne changent pas. L’option reste activée la prochaine fois que vous ouvrez la vue Gantt.

## Consulter le détail de chaque jour

1. Survolez un pont de nuit pour voir quand le jour précédent se termine et quand le jour suivant commence.
2. Cliquez sur le chevron d’une tournée sur plusieurs jours.

### Résultat

Une sous-ligne s’ouvre pour chaque jour de la tournée, avec le numéro du jour, le jour de la semaine, la date, les heures de travail et le nombre de visites. Cliquez de nouveau sur le chevron pour fermer les sous-lignes.

## Conseils

{% hint style="info" %}
**Vérifiez les périodes de repos** : comme le pont de nuit est tracé à l’échelle réelle du temps, un pont court montre d’un coup d’œil qu’une période de repos est peut-être trop courte.
{% endhint %}

{% hint style="info" %}
**Désactivez l’option pour comparer les jours** : désactivez **Fusionner les tournées sur plusieurs jours** pour revenir à une ligne par jour, par exemple pour comparer toutes les tournées d’une même journée.
{% endhint %}

{% hint style="warning" %}
**Disponibilité** : si vous ne voyez pas l’option **Fusionner les tournées sur plusieurs jours** dans la barre d’outils Gantt, la fonctionnalité n’est pas encore disponible sur votre environnement.
{% endhint %}

## Rubriques connexes

* [Vue Gantt](ganttview.md)
* [Itinéraires](README.md)
* [Simulation](../simulation/simulation.md)
* [Consulter les détails d’un itinéraire](../simulation/simulation-details.md)
