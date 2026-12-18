[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments dispose désormais d'un composant Framer dédié[/postlink]

{{#unless isPost}}
FastComments est désormais un composant gratuit sur le Framer Marketplace. Déposez‑le sur une page ou un modèle CMS, définissez votre ID de locataire dans le panneau des propriétés, puis publiez. Le composant s’ajuste à la discussion de commentaires, et aucun code n’est à coller.
{{/unless}}

{{#isPost}}

### Nouveautés

FastComments dispose désormais d’un composant natif Framer pour ajouter des commentaires à un site Framer. Il s’appelle `FastComments` et il est répertorié comme composant gratuit sur le <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Vous l’ajoutez à votre projet, le déposez sur une page et le configurez depuis le panneau des propriétés. Aucun code n’est nécessaire.

Avant cela, installer FastComments sur un site Framer consistait à coller un extrait HTML dans un bloc Embed. Le bloc Embed de Framer a une hauteur fixe et ne se redimensionne pas automatiquement, ce qui explique pourquoi notre ancien guide recommandait le widget Streaming Chat, qui a également une hauteur fixe. Le composant s’ajuste désormais à la discussion de commentaires.

### Commencer

1. Ouvrez <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments sur le Framer Marketplace</a> et ajoutez‑le à votre projet. Vous pouvez également copier son URL de composant et le coller sur le canevas.
2. Déposez le composant sur une page, ou sur un modèle de page de collection CMS afin que chaque article ou élément CMS obtienne automatiquement son propre fil de discussion.
3. Définissez **Tenant ID** dans le panneau des propriétés. Vous pouvez trouver le vôtre <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">ici</a>.
4. Ajoutez le domaine de votre site à votre compte <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">ici</a>.
5. Publiez.

Le canevas dans l’éditeur Framer affiche un espace réservé statique. Le widget en direct s’exécute en aperçu et sur le site publié, c’est donc là que vous devez vérifier votre travail.

### Le panneau des propriétés

Tout est configuré depuis le panneau des propriétés :

- **Tenant ID** : votre ID de locataire FastComments.
- **Widget** : Comments ou Streaming Chat.
- **Thread** : Per Page, qui utilise le chemin de la page, ou Custom ID, qui ajoute un champ **Thread ID**.
- **Region** : US ou EU. EU stocke vos données dans l’UE.
- **Dark BG** : passe le widget à du texte clair, pour les sections sombres.
- **Locale** : par exemple `de_de`.

### Ce que vous obtenez

Les commentaires se mettent à jour en temps réel, sans rafraîchissement de page. La modération initiale par IA retient le spam et les abus dans une courte file d’attente de révision. Il n’y a aucune publicité, et nous ne vendons pas les données d’audience. Les forfaits commencent à $0.99/month.

### Documentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Le guide d'installation Framer</a>
couvre la configuration. Le code source du composant est ouvert sous licence MIT sur
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Essayez-le

Il y a un <a href="https://sociable-yucca-405238.framer.app/" target="_blank">exemple en direct</a> sur un site Framer publié, si vous souhaitez le voir fonctionner avant d’installer quoi que ce soit.

### En conclusion

Si votre site est construit avec Framer, ajoutez le composant depuis le Marketplace, définissez votre Tenant ID, puis publiez. Comme toujours, faites‑nous savoir ci‑dessous si vous rencontrez le moindre problème.

Santé!

{{/isPost}}

---