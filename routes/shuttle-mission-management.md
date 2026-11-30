# Gestion des missions navette

Les **missions navette** sont des missions qui circulent sur une tournée uniquement pour être transférées d’une agence à une autre, par exemple d’un hub transporteur vers une agence sous-traitante. Elles ne sont pas livrées sur cette tournée. Jusqu’à présent, les missions navette étaient invisibles pour le back-office pendant le transit et absentes des documents de tournée. Avec la **gestion des missions navette**, vous suivez une mission navette du scan de chargement jusqu’au transfert automatique d’agence et aux documents imprimés.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur ayant accès à la page **Missions** et à l’éditeur d’itinéraire.
* Disposez d’une tournée qui transporte des missions à transférer vers une autre agence, par exemple une agence sous-traitante. Pour plus d’informations, consultez [Gestion des sous-traitants](../subcontractor-management/README.md).
* Assurez-vous que les chauffeurs utilisent le **scan de chargement** et le **scan de déchargement** de l’application mobile.

## Présentation de la fonctionnalité

* **Marquage navette au scan de chargement** : pendant le scan de chargement dans l’application mobile, le chauffeur peut activer **Mission navette** pour une mission. La mission est alors marquée **Transfert uniquement - non livrée sur cette tournée**.
* **Lien navette dans l’éditeur d’itinéraire** : les répartiteurs peuvent ajouter ou retirer un lien navette directement depuis l’éditeur d’itinéraire du back-office.
* **Résumé de la tournée** : le résumé de la tournée compte séparément les missions de livraison et les missions navette, par exemple **18 missions de livraison + 3 missions navette**. La colonne **Type** indique **Livraison** ou **Navette** pour chaque mission.
* **Historique** : chaque marquage, conversion ou retrait navette est enregistré dans l’historique de la mission et dans l’historique de la tournée, avec la tournée, l’utilisateur, l’origine (**Mobile** ou **Back-office**) et l’horodatage.
* **Un seul scan de déchargement** : en fin de journée, à l’agence sous-traitante, le chauffeur décharge les missions navette et les missions non livrées en une seule session de scan. L’**agence de déchargement** est enregistrée pour chaque mission.
* **Transfert automatique d’agence** : une fois le scan de déchargement terminé, l’agence propriétaire de chaque mission déchargée passe automatiquement de l’agence transporteur à l’agence sous-traitante.
* **Documents de tournée** : les feuilles de route, les feuilles de chargement et les eCMR contiennent un tableau dédié **Missions navette**, avec l’identifiant de la mission, le code-barres, le destinataire, l’adresse, les colis, le poids et les agences d’origine et de destination.

## Marquer une mission comme navette dans l’application mobile

1. Dans l’application mobile, ouvrez la tournée et démarrez le **scan de chargement**.
2. Scannez la mission.
3. Activez **Mission navette** pour cette mission.

### Résultat

La mission est marquée **Navette**. Elle circule sur la tournée sans y être livrée, et la modification est enregistrée avec l’origine **Mobile**.

## Ajouter ou retirer un lien navette dans l’éditeur d’itinéraire

1. Accédez à la page **Missions**.
2. Dans le panneau des tournées, ouvrez la tournée dans l’éditeur d’itinéraire.

![Le panneau des tournées de la page Missions](../.gitbook/assets/ShuttleMissions_FR_001.jpg)

3. Dans la liste des missions de la tournée, cliquez sur l’icône **Plus** (**...**) de la mission, puis ajoutez ou retirez le lien navette.
4. Cliquez sur **Enregistrer**.

### Résultat

Le **Type** de la mission passe à **Navette** ou revient à **Livraison**, et le résumé de la tournée affiche le nouveau nombre de missions de livraison et de missions navette. La modification est enregistrée avec l’origine **Back-office**.

## Consulter l’historique navette

1. Ouvrez l’historique de la mission pour voir ses événements navette, par exemple **Lien navette ajouté** ou **Chargé**.
2. Ouvrez l’historique de la tournée pour voir tous les événements navette de la tournée, par exemple **Marquée comme navette**, **Convertie en navette** ou **Navette retirée**.

### Résultat

Chaque événement indique la mission, l’utilisateur, l’origine (**Mobile** ou **Back-office**) ainsi que la date et l’heure.

## Décharger les missions navette à l’agence sous-traitante

1. En fin de journée, à l’agence sous-traitante, le chauffeur ouvre le **scan de déchargement** dans l’application mobile. L’**agence de déchargement** s’affiche en haut de l’écran.
2. Le chauffeur scanne les missions listées sous **Missions navette** et **Missions non livrées**.
3. Le chauffeur appuie sur **Terminer le déchargement**.

### Résultat

Toutes les missions scannées sont déchargées en une seule session, et l’agence de déchargement est enregistrée pour chacune. L’agence propriétaire de chaque mission passe automatiquement de l’agence transporteur à l’agence sous-traitante, pour que chacun sache où se trouve réellement la mission.

## Imprimer les missions navette sur les documents de tournée

1. Accédez à l’onglet **Configuration**. Sous **Documents**, cliquez sur **Modèles de documents**.
2. Vérifiez les modèles utilisés comme **Modèle de feuille de route** et **Modèle de lettre de voiture** (eCMR).

![Les modèles de feuille de route et de lettre de voiture](../.gitbook/assets/ShuttleMissions_FR_002.jpg)

3. Imprimez la feuille de route, la feuille de chargement ou l’eCMR de la tournée depuis l’éditeur d’itinéraire.

### Résultat

Le document contient un tableau **Missions navette** après les missions de livraison, avec l’identifiant de la mission, le code-barres, le destinataire, l’adresse, les colis, le poids et les agences d’origine et de destination.

## Conseils

{% hint style="info" %}
**Vérifiez le résumé de la tournée** : les compteurs séparés des missions de livraison et des missions navette montrent d’un coup d’œil combien de missions le chauffeur doit livrer et combien circulent seulement sur la tournée.
{% endhint %}

{% hint style="info" %}
**Déchargez en une seule fois** : les missions navette et les missions non livrées sont déchargées dans la même session de scan, sans deux étapes distinctes à l’agence sous-traitante.
{% endhint %}

{% hint style="warning" %}
**Disponibilité** : si vous ne voyez pas l’option **Mission navette** dans le scan de chargement ou le lien navette dans l’éditeur d’itinéraire, la fonctionnalité n’est pas encore disponible sur votre environnement.
{% endhint %}

## Rubriques connexes

* [Éditeur d’itinéraire](routeeditor.md)
* [Itinéraires](README.md)
* [Gestion des sous-traitants](../subcontractor-management/README.md)
* [Gérer les modèles de documents](../manage-document-templates/README.md)
* [Champs personnalisés des tournées](route-custom-fields.md)
