# SuperV6TplinkCalculator

Calculateur réseau portable (**Windows & Linux**) conçu sur le terrain pour préparer rapidement ses plans d'adressage **IPv4**, le **routage inter-sous-réseaux** et la génération de blocs **IPv6 /64 par VLAN** (pratique pour préparer ses configurations **TP-Link / Omada** : routeurs ER707-M2, switches L2+/L3 TL-SG3428, bornes EAP, etc.).

**100 % gratuit** — aucune installation ni ligne de commande requise.

> **À propos de la version Linux :** Je débute dans le développement et la distribution d'applications : la version **Linux** est encore en cours de développement (tout est contenu dans l'archive `.zip`). Si tout ne fonctionne pas parfaitement chez vous, ne m'en veuillez pas ! Vos retours et coups de main sont les bienvenus.

## Fonctionnalités principales

- **Calculateur IPv4 / CIDR** : adresse réseau, masque, passerelle, broadcast, nombre d'hôtes utilisables et plage `1er PC -> dernier PC`.
- **Routage IPv4 (`A <-> B`)** : détection d'un lien direct ou d'une passerelle, et affichage des routes statiques `A -> B` et `B -> A`.
- **Générateur IPv6 & VLAN** : préfixe `/64`, plage hôtes et passerelle `::254` à partir d'un préfixe `2001:...` et d'un numéro de VLAN (1 à 4094).
- **Copie en 1 clic** sur chaque ligne de résultat.

## Téléchargement et lancement

Rendez-vous dans la section **[Releases](../../releases)** (dans la colonne de droite) pour récupérer la dernière archive :

1. **Windows :**
   - Téléchargez `SuperV6TplinkCalculator-Windows.zip` et extrayez tout le contenu dans un dossier.
   - Double-cliquez sur `SuperV6TplinkCalculator.exe` *(si Windows SmartScreen s'affiche : **Informations complémentaires** -> **Exécuter quand même**)*.
   - **Sécurité / Antivirus :** L'application a été conçue et testée sous Windows protégé par **ESET**, sans aucune alerte déclenchée à l'exécution. Elle n'a toutefois pas été testée sous d'autres antivirus (un faux positif reste toujours possible avec les exécutables PyInstaller non signés).

2. **Linux *(en développement)*** :
   - Téléchargez `SuperV6TplinkCalculator-Linux.zip` et extrayez **tout le contenu** de l'archive dans un même dossier.
   - Rendez l'exécutable lançable (`chmod +x SuperV6TplinkCalculator` ou via *Propriétés -> Permissions*), puis lancez-le.

## Gratuit, partageable et améliorable — mais pas à vendre

Cet outil est **gratuit pour tout le monde**, aussi bien pour les particuliers et amateurs que pour les techniciens et professionnels sur le terrain.

- **Vous pouvez :** l'utiliser librement, le partager autour de vous, et proposer des corrections ou améliorations (notamment pour la compatibilité Linux).
- **La seule règle :** il est interdit de le vendre ou de le faire payer *(esprit Creative Commons CC BY-NC-SA 4.0 — Attribution, Pas d'Utilisation Commerciale, Partage dans les Mêmes Conditions)*.

## Auteur

Créé par **Gérard Dépannage Informatique – Saint-Laurs**.
