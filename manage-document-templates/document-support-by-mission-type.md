# Prise en charge des documents par type de mission

Les documents générés par **Nomadia Delivery** n’incluent pas tous les types de mission. Par exemple, une feuille de chargement ne liste que les missions de livraison d’une tournée, et aucune lettre de voiture (eCMR) n’est générée pour les missions de visite. Utilisez la matrice de cette page pour savoir quels types de mission chaque document inclut, avant d’imprimer des documents pour vos chauffeurs ou de créer un modèle personnalisé.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès aux onglets **Missions** et **Configuration**.
* Connaissez les six types de mission : **Livraison**, **Collecte**, **Livraison et collecte chainée**, **Cross-docking**, **Visite** et **Course** (drop shipping).
* Pour les documents d’une tournée, les missions doivent être affectées à une tournée. La lettre de voiture (eCMR) nécessite aussi une tournée publiée sur l’application mobile.

## Présentation de la fonctionnalité

* **Documents au niveau de la mission** : Les documents que vous générez pour une ou plusieurs missions :
  * **Étiquettes** : Depuis **Missions** > **Actions** > **Générer des étiquettes**, depuis le bouton **Générer des étiquettes** d’une mission, ou avec **Ajouter et imprimer** lors de la création d’une mission.
  * **Extrait de mission** : Depuis le bouton **Télécharger** d’une mission.
* **Documents au niveau de la tournée** : Les documents que vous générez pour une tournée, depuis le menu **Actions** de la liste des tournées :
  * **Feuille de route**, **Feuille de chargement** et **Lettre de voiture (eCMR)**.
* **Documents mobiles** : Le **compte-rendu de visite**, le **rapport de réception** et le **bon d’enlèvement** sont produits par des actions dans l’application mobile, par exemple terminer une visite, réceptionner des colis ou collecter.
* **Utilisé comme...** : La colonne de la page **Modèles de documents** qui indique le type de document de chaque modèle.
* **Type de mission** : Un réglage des **Modèles d’étiquette** uniquement. Il liste les types de mission pour lesquels le modèle d’étiquette peut être utilisé. Les autres types de modèles n’ont pas ce réglage.

![Les colonnes Utilisé comme et Type de mission de la page Modèles de documents](../.gitbook/assets/DocumentMissionTypes_FR_001.jpg)

## Matrice des documents et des types de mission

**Oui** : le document inclut les missions de ce type. **Non** : les missions de ce type sont exclues du document. **Non confirmé** : non vérifié pour ce type de mission.

| Document | Généré depuis | Livraison | Collecte | Livraison et collecte chainée | Cross-docking | Visite | Course |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Étiquettes | Missions | Oui | Oui | Oui | Oui | Oui | Oui |
| Extrait de mission | Missions | Oui | Oui | Oui | Oui | Oui | Oui |
| Feuille de route | Tournées | Oui | Oui | Non confirmé | Oui | Oui | Non confirmé |
| Feuille de chargement | Tournées | Oui | Non | Non confirmé | Non | Non | Non confirmé |
| Lettre de voiture (eCMR) | Tournées publiées | Oui | Oui | Non confirmé | Oui | Non | Non confirmé |
| Compte-rendu de visite | Application mobile | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé |
| Rapport de réception | Application mobile | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé |
| Bon d’enlèvement | Application mobile | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé | Non confirmé |

{% hint style="info" %}
**Livraison et collecte chainée et Course dans les tournées** : Ces missions ne peuvent pas être ajoutées à une tournée avec **Affecter**. Vous les affectez à un chauffeur avec **Affecter mission livraison et collecte**. Leur ligne dans les documents de tournée n’est donc pas confirmée.
{% endhint %}

## Ce que la matrice signifie pour chaque document

* **Étiquettes** : Tous les types de mission sont pris en charge. Les modèles d’étiquette par défaut listent les six types de mission. Un modèle d’étiquette personnalisé n’est utilisé que pour les types de mission sélectionnés dans son réglage **Type de mission**.
* **Extrait de mission** : Tous les types de mission sont pris en charge. L’extrait porte le nom de la mission, par exemple **mission\_DEL-0042.pdf**.
* **Feuille de route** : Liste toutes les missions de la tournée dans l’ordre de passage, y compris les collectes, les visites et les missions de cross-docking.
* **Feuille de chargement** : Liste uniquement les missions de livraison de la tournée. Les missions de collecte, de cross-docking et de visite n’apparaissent pas sur la feuille de chargement.
* **Lettre de voiture (eCMR)** : Génère une lettre de voiture pour chaque mission de livraison, de collecte et de cross-docking de la tournée. Les missions de visite n’ont pas de lettre de voiture. La tournée doit être publiée sur l’application mobile. Sinon, un message indique qu’il est impossible de générer l’eCMR parce que la tournée n’est pas publiée.

## Choisir les types de mission d’un modèle d’étiquette

1. Allez dans l’onglet **Configuration**. Sous **Documents**, cliquez sur **Modèles de documents**.
2. Cliquez sur l’icône **Modifier** d’un modèle dont la colonne **Utilisé comme...** indique **Modèle d’étiquette**.
3. Dans **Type de mission**, sélectionnez les types de mission qui peuvent utiliser ce modèle. Retirez les types de mission qui ne doivent pas l’utiliser.

![Le réglage Type de mission d’un modèle d’étiquette](../.gitbook/assets/DocumentMissionTypes_FR_002.jpg)

4. Cliquez sur **Enregistrer**.

### Résultat

Lorsque vous générez des étiquettes, la fenêtre **Générer des étiquettes** affiche les types de mission du format sélectionné sous **Type de mission**.

## Conseils

{% hint style="info" %}
**Imprimez le bon document** : Pour donner à un chauffeur la liste complète de ses arrêts, imprimez la feuille de route. La feuille de chargement ne montre que ce qu’il faut charger pour les livraisons.
{% endhint %}

{% hint style="warning" %}
**Publiez avant l’eCMR** : Publiez la tournée sur l’application mobile avant de générer la lettre de voiture. Si vous publiez uniquement pour un test, désactivez l’envoi des avis de livraison dans la fenêtre **Publier sur l’app mobile**.
{% endhint %}

{% hint style="info" %}
**Seuls les modèles d’étiquette ont un Type de mission** : Vous ne pouvez pas limiter les autres types de modèles à certains types de mission. Ils incluent les types de mission indiqués dans la matrice.
{% endhint %}

## Rubriques connexes

* [Gérer les modèles de documents](README.md)
* [Personnalisation des modèles Word](customizing-word-templates.md)
* [Accès à eCMR](accessing-ecmr.md)
* [QR codes sur les extraits de mission](qr-codes-on-mission-extracts.md)
* [Agrégation des articles dans les feuilles de chargement](article-aggregation-in-loading-sheets.md)
* [Missions de drop shipping](../missions/drop-shipping-missions.md)
* [Visite – Un nouveau type de mission](../missions/visit-a-new-mission-type.md)
