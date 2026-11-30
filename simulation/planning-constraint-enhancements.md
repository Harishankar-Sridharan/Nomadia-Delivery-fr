# Améliorations des contraintes de planification

Les **améliorations des contraintes de planification** vous donnent un contrôle plus fin sur la façon dont l’optimisation planifie les tournées, pour que les résultats correspondent au travail réel de vos chauffeurs et de vos tournées de nuit. Les ressources et les équipes peuvent démarrer à leur première visite, chaque mission peut être planifiée pour se terminer avant l’heure de fermeture du client, le profil d’optimisation peut remplacer ce réglage pour tout un calcul, et les horaires d’ouverture et les créneaux réservés qui passent minuit sont conservés en une seule fenêtre.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur ayant accès à l’onglet **Configuration**, à la page **Missions** et à la page **Simulation**.
* Disposez de ressources (véhicules) et d’équipes configurées. Pour plus d’informations, consultez [Gérer les flottes de véhicules](../manage-vehicle-fleets/README.md).
* Sachez lancer une optimisation. Pour plus d’informations, consultez [Optimiser les livraisons](simulation-deliveries-optimize.md).

## Présentation de la fonctionnalité

* **Démarrer à la première visite** : une option de la ressource, également disponible au niveau de l’équipe. Lorsqu’elle est activée, la tournée démarre à la première visite au lieu de l’adresse de départ, si bien que les chauffeurs qui partent de chez eux directement vers leur premier client sont planifiés sans trajet inutile depuis le dépôt. La distance planifiée et l’heure de la première visite sont calculées à partir de la première visite.
* **Terminer la visite avant l’heure de fermeture** : un réglage de chaque mission, réglé sur **Oui** par défaut. La visite planifiée, temps de service compris, se termine alors avant la fermeture du client ou du point relais, et non après. Réglez-le sur **Non** pour autoriser la visite à dépasser l’heure de fermeture.
* **Remplacement par le profil d’optimisation** : au lancement d’une optimisation, l’option **Terminer la visite avant l’heure de fermeture** du profil d’optimisation peut remplacer le réglage des missions pour tout le calcul :
  * **Oui** oblige chaque mission du calcul à se terminer avant l’heure de fermeture.
  * **Non** autorise chaque mission à dépasser l’heure de fermeture.
  * **Vide - utiliser le réglage de la mission** respecte le réglage de chaque mission.
* **Horaires d’ouverture passant minuit** : les horaires d’ouverture qui touchent minuit, par exemple lundi 18:00 à 23:59 et mardi 00:00 à 06:00, sont envoyés au moteur de planification sous la forme d’une seule fenêtre fusionnée, lundi 18:00 à 30:00. La mission peut alors être servie sur une tournée de nuit qui s’étend sur deux jours.
* **Créneaux réservés passant minuit** : les créneaux de livraison réservés qui passent minuit, par exemple lundi 22:00 à mardi 02:00, sont envoyés sous la forme d’une seule fenêtre de 22:00 à 26:00, pour que les créneaux de nuit soient respectés.

## Démarrer les tournées à la première visite

1. Accédez à l’onglet **Configuration**. Sous **Véhicules et optimisation**, cliquez sur **Gérer les véhicules**.
2. Cliquez sur l’icône **Modifier** de la flotte ou de la ressource.

![Les réglages de départ et d’arrivée d’une flotte](../.gitbook/assets/PlanningConstraints_FR_001.jpg)

3. Activez **Démarrer à la première visite**. Vous pouvez aussi l’activer pour une équipe.
4. Cliquez sur **Enregistrer**.

### Résultat

La prochaine optimisation démarre la tournée à la première visite. Le trajet de l’adresse de départ jusqu’à la première visite n’est plus planifié, et la distance planifiée et l’heure de la première visite changent en conséquence.

## Régler la règle d’heure de fermeture d’une mission

1. Accédez à la page **Missions** et cliquez sur l’icône **Modifier** de la mission.
2. Cliquez sur **Horaires d’ouvertures** pour vérifier les horaires d’ouverture du client ou du point relais.

![Les horaires d’ouverture d’une mission](../.gitbook/assets/PlanningConstraints_FR_003.jpg)

3. Réglez **Terminer la visite avant l’heure de fermeture** sur **Oui** ou **Non**.
4. Cliquez sur **Enregistrer**.

### Résultat

Avec **Oui**, la visite et son temps de service sont planifiés pour se terminer avant l’heure de fermeture : par exemple, une visite de 30 minutes se termine à 11:50 pour une fermeture à 12:00. Avec **Non**, la visite peut se terminer après l’heure de fermeture, par exemple à 12:15.

## Remplacer la règle d’heure de fermeture pour une optimisation

1. Accédez à la page **Simulation** et cliquez sur **Optimiser**.
2. Dans **Lancer l’optimisation**, vérifiez le **Profil d’optimisation**. Les autres options d’optimisation de votre compte se trouvent dans **Configuration** > **Véhicules et optimisation** > **Options de calcul**.

![La page Options de calcul](../.gitbook/assets/PlanningConstraints_FR_002.jpg)

3. Sous **Terminer la visite avant l’heure de fermeture**, cliquez sur **Oui**, **Non** ou **Vide - utiliser le réglage de la mission**.
4. Cliquez sur **Lancer**.

### Résultat

La liste **Missions de ce calcul** affiche, pour chaque mission, son propre réglage et le réglage appliqué dans le calcul : **remplacement par le profil** si vous avez choisi **Oui** ou **Non**, ou **depuis la mission** si vous avez laissé l’option vide.

## Planifier les horaires et les créneaux de nuit

1. Saisissez les horaires d’ouverture de la mission comme d’habitude, par exemple **Lundi 18:00 - 23:59** et **Mardi 00:00 - 06:00**, ou réservez un créneau de livraison qui passe minuit, par exemple **Lundi 22:00 - Mardi 02:00**.
2. Lancez l’optimisation.

### Résultat

Les horaires d’ouverture sont envoyés au moteur de planification sous la forme d’une seule fenêtre, **Lundi 18:00 - 30:00**, et le créneau réservé sous la forme d’une seule fenêtre, **22:00 - 26:00**. La mission peut être planifiée sur une tournée de nuit qui s’étend sur les deux jours, dans ses horaires d’ouverture ou son créneau réservé.

## Conseils

{% hint style="info" %}
**Chauffeurs qui partent de chez eux** : activez **Démarrer à la première visite** au niveau de l’équipe lorsque tous les chauffeurs d’une équipe partent de chez eux vers leur premier client, plutôt que de l’activer pour chaque ressource.
{% endhint %}

{% hint style="info" %}
**Gardez le réglage de la mission par défaut** : laissez l’option du profil d’optimisation vide pour les calculs quotidiens, afin de respecter le réglage **Terminer la visite avant l’heure de fermeture** de chaque mission. Utilisez **Oui** ou **Non** seulement pour un calcul précis.
{% endhint %}

{% hint style="warning" %}
**Disponibilité** : si vous ne voyez pas **Démarrer à la première visite** ou **Terminer la visite avant l’heure de fermeture**, la fonctionnalité n’est pas encore disponible sur votre environnement.
{% endhint %}

## Rubriques connexes

* [Configurer les paramètres d’optimisation](simulation-optimization-settings.md)
* [Optimiser les livraisons](simulation-deliveries-optimize.md)
* [Gérer les flottes de véhicules](../manage-vehicle-fleets/README.md)
* [Lieu de pause déjeuner du chauffeur](../manage-vehicle-fleets/driver-lunch-location.md)
* [Créneaux de réservation](../booking-portal/booking-slots/README.md)
