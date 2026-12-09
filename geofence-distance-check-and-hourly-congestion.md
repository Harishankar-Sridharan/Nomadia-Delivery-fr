# Contrôle de distance par géorepérage et congestion horaire

Deux réglages rendent vos données de terrain plus fiables. Le **contrôle de distance par géorepérage** compare la position du chauffeur au moment où il valide une livraison avec l’adresse de livraison, et envoie une alerte quand les deux sont trop éloignées. Par exemple, un arrêt validé deux rues plus loin que l’adresse, ou avec une mauvaise position GPS, est signalé au planificateur. La **congestion horaire** calcule la durée de chaque tournée selon l’heure à laquelle elle a lieu : avec les vitesses variables, une route à 8 h ne se parcourt pas à la même vitesse que la même route à minuit.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à l’onglet **Configuration**.
* Pour le contrôle de distance par géorepérage, les chauffeurs doivent utiliser l’application mobile **Nomadia Delivery**, avec la géolocalisation activée.
* Pour la congestion horaire, vous avez besoin de l’édition **Premium** de **Nomadia Delivery**.

## Présentation de la fonctionnalité

* **Vérifier la proximité du livreur au point de livraison** : Un réglage de l’application mobile. Quand il est activé, l’application enregistre la position GPS du chauffeur au moment où il valide une livraison, et la compare avec le point géocodé de l’adresse de livraison.
* **Géolocalisation** : Le réglage de géolocalisation de l’application mobile. Il doit rester activé pour que le contrôle de proximité fonctionne.
* **Validation trop loin de l’adresse** : Une alerte déclenchée quand la distance entre la position de validation et l’adresse de livraison dépasse le seuil. Le seuil est en kilomètres.
* **Profils cibles** : Les profils utilisateurs qui reçoivent l’alerte.
* **Escalade d’agence** : Envoie aussi l’alerte à l’agence.
* **Vitesses variables selon l’heure** : Un réglage du moyen de transport. Quand il est activé, la journée est découpée en créneaux, et chaque créneau utilise un profil de vitesses.
* **Profils de vitesses** : **Heures creuses**, **Heures standard**, **Heures de pointe**, **Heures de pointe en agglomération** et **Embouteillages**. Chaque profil a ses propres vitesses.
* **Modèle de vitesses** : Les créneaux d’une journée avec leurs profils de vitesses. **Profil par défaut** est le modèle fourni par Nomadia. Dupliquez-le pour créer votre propre modèle.
* **Vitesse variable selon l’heure** : Un réglage des paramètres d’optimisation de la simulation qui active ou désactive les vitesses variables pour une seule optimisation.

## Activer le contrôle de distance par géorepérage

1. Allez dans l’onglet **Configuration**. Sous **Réalisation et expérience client**, cliquez sur **Configurer l’app mobile**.
2. Dans le bloc **Géolocalisation**, vérifiez que **Géolocalisation** est **Activé**.

![Le réglage Géolocalisation du bloc Géolocalisation](.gitbook/assets/GeofenceCongestion_FR_001.jpg)

3. Dans le bloc **Réalisation**, activez **Vérifier la proximité du livreur au point de livraison**.

![Le réglage Vérifier la proximité du livreur au point de livraison](.gitbook/assets/GeofenceCongestion_FR_002.jpg)

### Résultat

Quand un chauffeur valide une livraison, l’application mobile enregistre sa position et la compare avec l’adresse de livraison.

## Définir le seuil d’alerte

1. Allez dans l’onglet **Configuration**. Sous **Itinéraire**, cliquez sur **Gestion des seuils d’alerte**.
2. Si l’alerte **Validation trop loin de l’adresse** n’est pas dans la liste, cliquez sur **Ajouter une alerte**. Tapez **trop loin** dans la zone de recherche, sélectionnez **Validation trop loin de l’adresse**, puis cliquez sur **Enregistrer**.

![La fenêtre Créer une alerte avec l’alerte Validation trop loin de l’adresse](.gitbook/assets/GeofenceCongestion_FR_003.jpg)

3. Dans l’alerte **Validation trop loin de l’adresse**, saisissez le **Seuil** en kilomètres, par exemple **0,5** pour des livraisons en ville.
4. Dans **Condition**, sélectionnez **>**.
5. Dans **Profils cibles**, sélectionnez les profils utilisateurs qui reçoivent l’alerte.
6. Activez **Escalade d’agence** si l’agence doit aussi recevoir l’alerte.

![L’alerte Validation trop loin de l’adresse](.gitbook/assets/GeofenceCongestion_FR_004.jpg)

### Résultat

Quand un chauffeur valide une livraison plus loin de l’adresse que le seuil, les profils sélectionnés reçoivent l’alerte **Validation trop loin de l’adresse**. Pour en savoir plus sur les alertes, consultez [Gestion des alertes](alertmanagement.md).

## Activer la congestion horaire

1. Allez dans l’onglet **Configuration**. Sous **Véhicules et optimisation**, cliquez sur **Moyen de transport**.
2. Dans **Moyen de transport**, sélectionnez le type de véhicule, par exemple **Voiture**.
3. Activez **Vitesses variables selon l’heure**. La liste **Profils de vitesses selon l’heure** s’affiche.
4. Dans la colonne **Profil de vitesse actif**, sélectionnez le modèle utilisé par les tournées, par exemple **Profil par défaut**.
5. Cliquez sur **Enregistrer**.

![Vitesses variables selon l’heure activé pour un moyen de transport](.gitbook/assets/GeofenceCongestion_FR_005.jpg)

### Résultat

Chaque tournée de ce type de véhicule est calculée à partir de sa propre heure de départ, avec les vitesses des créneaux qu’elle traverse.

## Afficher ou modifier un modèle de vitesses

1. Dans la liste **Profils de vitesses selon l’heure**, cliquez sur l’icône en forme d’œil d’un modèle pour voir ses créneaux.
2. Cliquez sur un créneau pour voir son **Profil**, son heure de début dans **De** et son heure de fin dans **À**.

![Les créneaux du modèle de vitesses Profil par défaut](.gitbook/assets/GeofenceCongestion_FR_006.jpg)

3. Pour changer les heures, revenez à la liste et cliquez sur l’icône **Dupliquer** du modèle.
4. Saisissez un **Nom du profil**.
5. Cliquez sur un créneau, puis sélectionnez son profil de vitesses dans la liste **Profil**. Pour décaler les heures, cliquez entre deux créneaux.

![La liste Profil d’un modèle de vitesses dupliqué](.gitbook/assets/GeofenceCongestion_FR_007.jpg)

6. Cliquez sur **Enregistrer le profil**.

### Résultat

Le nouveau modèle est ajouté à la liste. Sélectionnez-le dans la colonne **Profil de vitesse actif** pour l’utiliser, puis cliquez sur **Enregistrer**.

## Modifier le réglage pour une seule optimisation

1. Dans une simulation, ouvrez la fenêtre **Paramètres d’optimisation**. Pour en savoir plus, consultez [Configurer les paramètres d’optimisation](simulation/simulation-optimization-settings.md).
2. Cliquez sur l’onglet **Véhicule**.
3. Dans la section **Vitesse**, définissez **Vitesse variable selon l’heure** pour cette optimisation.

![La section Vitesse de l’onglet Véhicule de la fenêtre Paramètres d’optimisation](.gitbook/assets/GeofenceCongestion_FR_008.jpg)

4. Cliquez sur **Enregistrer**, ou cliquez sur **Tout optimiser** pour lancer l’optimisation.

### Résultat

L’optimisation utilise ou ignore les vitesses variables, sans changer le réglage du moyen de transport.

## Conseils

{% hint style="info" %}
**Choisissez un seuil serré** : Un seuil de 100 km est très large et ne déclenche presque jamais l’alerte. Environ 0,5 km convient aux livraisons en ville.
{% endhint %}

{% hint style="warning" %}
**Gardez la géolocalisation activée** : Le contrôle de proximité a besoin de la position GPS du chauffeur. Si **Géolocalisation** est désactivé dans le bloc **Géolocalisation**, l’application ne peut pas comparer les positions.
{% endhint %}

{% hint style="info" %}
**Vitesses historiques, pas trafic en temps réel** : Les profils de vitesses sont des vitesses habituelles pour chaque moment de la journée. Les temps de trajet planifiés peuvent différer du trafic en temps réel affiché par les applications de cartographie.
{% endhint %}

## Rubriques connexes

* [Gestion des alertes](alertmanagement.md)
* [Configurer les paramètres d’optimisation](simulation/simulation-optimization-settings.md)
* [Gérer les flottes de véhicules](manage-vehicle-fleets/README.md)
* [Rechargements et dépôt avancé](manage-vehicle-fleets/reloads-and-forward-depot.md)
