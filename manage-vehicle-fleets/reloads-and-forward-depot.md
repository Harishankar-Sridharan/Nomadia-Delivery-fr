# Rechargements et dépôt avancé

Un **dépôt avancé** est un dépôt proche de la zone de livraison, où les marchandises attendent le chauffeur pour que la tournée démarre à côté du premier arrêt. Par exemple, un chauffeur qui livre à Marseille n’a plus besoin de partir du dépôt principal pour charger : les marchandises sont acheminées vers un dépôt avancé à Marseille, et la tournée démarre de là. Vous créez le dépôt avancé, choisissez les véhicules qui peuvent l’utiliser et le définissez comme point de départ de l’équipe ou du véhicule, pour que l’optimisation planifie la tournée à partir du dépôt avancé.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à l’onglet **Configuration**.
* Configurez les équipes et les véhicules qui livrent la zone. Pour plus d’informations, consultez [Gérer les flottes de véhicules](README.md).
* Munissez-vous de l’adresse du dépôt avancé et de ses horaires d’ouverture.

## Présentation de la fonctionnalité

* **Dépôt avancé** : un dépôt que vous ajoutez dans **Configuration** > **Véhicules et optimisation** > **Gérer les dépôts**, avec son adresse, ses agences et ses horaires d’ouverture.
* **Affecter des ressources** : les véhicules qui peuvent utiliser le dépôt. Laissez ce champ vide pour que tous les véhicules puissent l’utiliser, ou sélectionnez les véhicules de la zone, par exemple **Truck 1**.
* **Disponibilité** : réglez-la sur **Oui** pour rendre le dépôt disponible pour les véhicules qui lui sont affectés. Avec **Non**, l’optimisation n’utilise pas le dépôt.
* **Durées de chargement** : **Durée de chargement fixe**, **Durée de déchargement fixe** et **Durée de chargement/déchargement unitaire** ajoutent le temps passé au dépôt à la tournée planifiée.
* **Jours et horaires d’ouverture** : dans l’onglet **Planning** du dépôt, les jours et les heures d’ouverture du dépôt, pour que le véhicule ne charge que lorsque le dépôt est ouvert.
* **Adresse de départ dédiée** : une option d’équipe qui donne à l’équipe sa propre adresse de départ au lieu de l’adresse de l’agence.
* **Point de départ** : l’adresse où le véhicule démarre sa tournée. Réglez-la sur l’adresse du dépôt avancé.
* **Première étape au dépôt** et **Dernière étape au dépôt** : des réglages du véhicule qui le font charger au dépôt avant sa première visite et revenir au dépôt après sa dernière visite.
* **Rechargement/Déchargement** : un réglage du véhicule qui autorise ou interdit au véhicule de recharger au dépôt pendant une tournée.

## Créer le dépôt avancé

1. Allez dans l’onglet **Configuration**. Sous **Véhicules et optimisation**, cliquez sur **Gérer les dépôts**.
2. Cliquez sur **Actions**, puis sur **Ajouter**.

![Le menu Actions de la page Gérer les dépôts](../.gitbook/assets/ForwardDepot_FR_001.jpg)

3. Dans l’onglet **Général**, saisissez le **Nom** du dépôt, par exemple **Dépôt avancé de Marseille**.
4. Dans **Adresse**, sélectionnez le pays, saisissez l’adresse du dépôt, puis sélectionnez-la dans la liste.
5. Dans **Agences**, sélectionnez l’agence du dépôt.
6. Dans **Affecter des ressources**, sélectionnez les véhicules qui chargent dans ce dépôt.
7. Réglez **Disponibilité** sur **Oui**.

![L’onglet Général d’un nouveau dépôt](../.gitbook/assets/ForwardDepot_FR_002.jpg)

8. Faites défiler la page et saisissez le temps nécessaire au chargement du véhicule dans **Durée de chargement fixe**, par exemple **00:20:00**. Vous pouvez aussi saisir une **Durée de déchargement fixe** et une **Durée de chargement/déchargement unitaire**.

![Les durées de chargement du dépôt](../.gitbook/assets/ForwardDepot_FR_003.jpg)

9. Cliquez sur l’onglet **Planning**, puis saisissez les **Jours d’ouverture** et les **Horaires d’ouverture** du dépôt.

![L’onglet Planning du dépôt](../.gitbook/assets/ForwardDepot_FR_004.jpg)

10. Cliquez sur **Ajouter**.

### Résultat

Le dépôt avancé est ajouté à la liste **Gérer les dépôts**, et son emplacement apparaît sur la carte.

![Le dépôt avancé dans la liste Gérer les dépôts](../.gitbook/assets/ForwardDepot_FR_005.jpg)

## Faire démarrer une équipe au dépôt avancé

Utilisez cette option lorsque tous les véhicules d’une équipe démarrent leurs tournées depuis le dépôt avancé.

1. Allez dans l’onglet **Configuration**. Sous **Véhicules et optimisation**, cliquez sur **Gérer les véhicules**.
2. Cliquez sur **Actions**, puis sur **Ajouter** pour créer une équipe. Pour modifier une équipe existante, cliquez plutôt sur son icône **Modifier**.
3. Saisissez le **Nom** de l’équipe et sélectionnez son **Agence**.
4. Activez **Adresse de départ dédiée**.

![La fenêtre Ajouter une équipe avec Adresse de départ dédiée](../.gitbook/assets/ForwardDepot_FR_006.jpg)

5. Cliquez sur **Ajouter**, ou sur **Enregistrer** pour une équipe existante.

### Résultat

L’équipe a sa propre adresse de départ au lieu de l’adresse de l’agence. Définissez l’adresse de départ sur les véhicules de l’équipe, comme expliqué ci-dessous.

## Faire démarrer un véhicule au dépôt avancé

1. Dans **Gérer les véhicules**, cliquez sur l’icône **Ouvrir** de l’équipe pour afficher ses véhicules.
2. Cliquez sur l’icône **Modifier** du véhicule. Pour créer un véhicule, cliquez sur **Actions**, puis sur **Ajouter**.
3. Dans l’onglet **Général**, cliquez sur l’icône **Modifier** de **Point de départ**.
4. Sélectionnez le pays, saisissez l’adresse du dépôt avancé, puis sélectionnez-la dans la liste.

![Le Point de départ d’un véhicule réglé sur le dépôt avancé](../.gitbook/assets/ForwardDepot_FR_007.jpg)

5. Cliquez sur l’onglet **Chargement Déchargement**.
6. Réglez **Première étape au dépôt** sur **Oui**, pour que le véhicule charge au dépôt avant sa première visite.
7. Réglez **Dernière étape au dépôt** sur **Oui** si le véhicule doit revenir au dépôt après sa dernière visite.
8. Laissez **Rechargement/Déchargement** sur **Non** si le véhicule ne doit pas recharger au dépôt pendant la tournée.

![L’onglet Chargement Déchargement d’un véhicule](../.gitbook/assets/ForwardDepot_FR_008.jpg)

9. Cliquez sur **Ajouter**, ou sur **Enregistrer** pour un véhicule existant.

### Résultat

Le véhicule démarre sa tournée au dépôt avancé. La colonne **Départ - Adresse** de l’équipe affiche l’adresse du dépôt avancé, et la prochaine optimisation planifie la tournée à partir de là, avec le temps de chargement au dépôt avant la première visite.

![Le véhicule avec son adresse de départ au dépôt avancé](../.gitbook/assets/ForwardDepot_FR_009.jpg)

## Conseils

{% hint style="info" %}
**Même adresse** : utilisez exactement la même adresse pour le dépôt et pour le **Point de départ** des véhicules, pour que la tournée démarre au dépôt.
{% endhint %}

{% hint style="info" %}
**Rechargements dans une simulation** : dans une simulation, l’onglet **Limites** des paramètres d’optimisation contient un réglage **Nombre maximal de rechargements/déchargements**. Pour plus d’informations, consultez [Configurer les paramètres d’optimisation](../simulation/simulation-optimization-settings.md).
{% endhint %}

{% hint style="warning" %}
**Dépôt non utilisé** : si l’optimisation n’utilise pas le dépôt avancé, vérifiez que sa **Disponibilité** est sur **Oui**, que le véhicule fait partie de **Affecter des ressources** et que le dépôt est ouvert le jour de la tournée.
{% endhint %}

## Rubriques connexes

* [Gérer les flottes de véhicules](README.md)
* [Gérer les véhicules d’une flotte](manage-vehicles-in-a-fleet.md)
* [Lieu de pause déjeuner du chauffeur](driver-lunch-location.md)
* [Améliorations des contraintes de planification](../simulation/planning-constraint-enhancements.md)
* [Configurer les paramètres d’optimisation](../simulation/simulation-optimization-settings.md)
