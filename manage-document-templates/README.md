# Gérer les modèles de documents

**Gérer les modèles pour les documents de mission**

La fonctionnalité Gérer les modèles de documents permet aux administrateurs et aux utilisateurs du Backoffice de créer, configurer et maintenir des modèles réutilisables pour des documents tels que les bordereaux de livraison, les factures, les preuves de livraison et les rapports de tâche. Ces modèles standardisent la documentation dans l’ensemble des opérations et garantissent la cohérence de l’image de marque, de la structure et des informations requises. Vous pouvez concevoir vos propres modèles pour remplacer le modèle par défaut.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur ayant accès à la page **Configuration**.
* Ouvrez **Configuration**, cliquez sur **Menu Configuration**, puis sous **Personnalisation**, cliquez sur **Modèles de documents**.
* Pour importer un modèle, disposez d’un fichier valide sur votre système local.

## Présentation de la fonctionnalité

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Modèles</td><td valign="top">Variables associées</td></tr><tr><td valign="top">Feuille de route</td><td valign="top">Mission, Itinéraire</td></tr><tr><td valign="top">Feuille de chargement</td><td valign="top">Mission, Itinéraire</td></tr><tr><td valign="top">Feuille de mission</td><td valign="top">Mission</td></tr><tr><td valign="top">Feuille d’étiquettes</td><td valign="top">Mission</td></tr><tr><td valign="top">Bons de transport</td><td valign="top">Mission, Agence, Sous-traitant, Société, Véhicule, Livreur, Données personnalisées, Documents, Changements de statut</td></tr><tr><td valign="top">Rapport de visite</td><td valign="top">Commande ouverte de mission</td></tr><tr><td valign="top">Feuille de petites étiquettes</td><td valign="top">Mission</td></tr></tbody></table>

## Types de mission pris en charge

Les documents n’incluent pas tous les types de mission. Par exemple, la feuille de chargement ne liste que les missions de livraison d’une tournée, et aucune lettre de voiture (eCMR) n’est générée pour les missions de visite.

| Document | Livraison | Collecte | Livraison et collecte chainée | Cross-docking | Visite | Course |
| --- | --- | --- | --- | --- | --- | --- |
| Étiquettes | Oui | Oui | Oui | Oui | Oui | Oui |
| Extrait de mission | Oui | Oui | Oui | Oui | Oui | Oui |
| Feuille de route | Oui | Oui | Non confirmé | Oui | Oui | Non confirmé |
| Feuille de chargement | Oui | Non | Non confirmé | Non | Non | Non confirmé |
| Lettre de voiture (eCMR) | Oui | Oui | Non confirmé | Oui | Non | Non confirmé |

Seuls les **Modèles d’étiquette** ont un réglage **Type de mission**, qui limite un modèle à certains types de mission. Pour la matrice complète, y compris le compte-rendu de visite, le rapport de réception et le bon d’enlèvement, consultez [Prise en charge des documents par type de mission](document-support-by-mission-type.md).

## Télécharger un modèle de document

1. Allez dans **Configuration**.
2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.
4. Sélectionnez le document souhaité dans la liste.

<figure><img src="../.gitbook/assets/image (45) (1) (1)_fr.png" alt=""><figcaption></figcaption></figure>

5. Cliquez sur le menu déroulant **Actions**.
6. Cliquez sur **Télécharger**.

<figure><img src="../.gitbook/assets/image (46) (1) (1)_fr.png" alt=""><figcaption></figcaption></figure>

### Résultat

Les modèles de documents sont téléchargés avec succès.

<figure><img src="../.gitbook/assets/image (121) (1).png" alt=""><figcaption></figcaption></figure>

## Modifier un modèle de document

1. Allez dans **Configuration**.
2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.
4. Sélectionnez le document souhaité dans la liste.
5. Cliquez sur le menu déroulant **Actions**.
6. Cliquez sur **Modifier**.

<figure><img src="../.gitbook/assets/image (48) (1) (1)_fr.png" alt=""><figcaption></figcaption></figure>

7. Modifiez les informations selon les besoins.

<figure><img src="../.gitbook/assets/image (56) (1).png" alt=""><figcaption></figcaption></figure>

8. Cliquez sur **Enregistrer**.

<figure><img src="../.gitbook/assets/image (57) (1).png" alt=""><figcaption></figcaption></figure>

## Importer un modèle de document

1. Allez dans **Configuration**.

<figure><img src="../.gitbook/assets/image (58) (1)_fr.png" alt=""><figcaption></figcaption></figure>

2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.

<figure><img src="../.gitbook/assets/image (59) (1).png" alt=""><figcaption></figcaption></figure>

4. Cliquez sur le menu déroulant **Actions**.
5. Cliquez sur **Importer**.

<figure><img src="../.gitbook/assets/image (60) (1)_fr.png" alt=""><figcaption></figcaption></figure>

6. Cliquez sur **Parcourir l’ordinateur** pour téléverser le fichier.
7. Sélectionnez un fichier valide depuis un système local.

<figure><img src="../.gitbook/assets/image (62) (1).png" alt=""><figcaption></figcaption></figure>

### Résultat

Les modèles de documents sont importés avec succès.

<figure><img src="../.gitbook/assets/image (63) (1).png" alt=""><figcaption></figcaption></figure>

## Activer/Désactiver un modèle de document

1. Allez dans **Configuration**.
2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.
4. Sélectionnez le document souhaité dans la liste.
5. Cliquez sur le menu déroulant **Actions**.
6. Cliquez sur **Activer/Désactiver**.

<figure><img src="../.gitbook/assets/image (64) (1)_fr.png" alt=""><figcaption></figcaption></figure>

### Résultat

Les modèles de documents sont activés ou désactivés avec succès.

## Supprimer un modèle de document

1. Allez dans **Configuration**.
2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.
4. Sélectionnez le document souhaité dans la liste.
5. Cliquez sur le menu déroulant **Actions**.
6. Cliquez sur **Supprimer**.

<figure><img src="../.gitbook/assets/image (65) (1)_fr.png" alt=""><figcaption></figcaption></figure>

### Résultat

Les modèles de documents sont supprimés avec succès.

<figure><img src="../.gitbook/assets/image (66) (1).png" alt=""><figcaption></figcaption></figure>

## Afficher/Masquer les modèles par défaut

1. Allez dans **Configuration**.
2. Cliquez sur **Menu Configuration**.
3. Sous **Personnalisation**, cliquez sur **Modèles de documents**.
4. Sélectionnez le document souhaité dans la liste.
5. Cliquez sur le menu déroulant **Actions**.
6. Cliquez sur **Afficher/Masquer le modèle par défaut**.

<figure><img src="../.gitbook/assets/image (67) (1)_fr.png" alt=""><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Remplacer le modèle par défaut** : vous pouvez concevoir vos propres modèles pour remplacer le modèle par défaut, ce qui garantit la cohérence de l’image de marque, de la structure et des informations requises dans l’ensemble des opérations.
{% endhint %}

{% hint style="warning" %}
**Modèles par défaut** : les modèles par défaut sont activés par défaut et ne peuvent ni être désactivés, ni modifiés, ni supprimés. Pour en personnaliser un, téléchargez-le et modifiez la copie, comme décrit dans [Personnalisation des modèles Word](customizing-word-templates.md).
{% endhint %}

## Rubriques connexes

* [Personnalisation des modèles Word](customizing-word-templates.md)
* [Accès à eCMR](accessing-ecmr.md)
* [QR codes sur les extraits de mission](qr-codes-on-mission-extracts.md)
* [Prise en charge des documents par type de mission](document-support-by-mission-type.md)
