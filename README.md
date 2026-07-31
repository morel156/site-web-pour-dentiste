# Site web pour dentiste

Site vitrine statique pour un cabinet dentaire (« Dentist »), présentant les services proposés et un formulaire de contact.

## Contenu du site

- **En-tête** : logo « Dentist » et menu de navigation (Consultation, Mes clients, Contacts, Spécialistes).
- **Section d'accueil** : accroche « Patient Services » avec une image de présentation et un bouton d'appel à l'action.
- **Services médicaux** : six cartes présentant les prestations du cabinet (soins familiaux, urgences, spécialités, pédiatrie, dentisterie).
- **Nos services** : bloc mettant en avant un objectif thérapeutique et un bouton de prise de rendez-vous.
- **Contact** : formulaire (nom, prénom, message) accompagné d'une image, sous le titre « Let's Contact ».

## Stack technique

- HTML5 (`index.html`)
- CSS3 pur, sans framework (`style.css`)
- Aucun JavaScript, aucun back-end

Le site n'est pas responsive : la mise en page est pensée pour un affichage bureau.

## Voir le site en local

Aucune installation n'est nécessaire.

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/morel156/site-web-pour-dentiste.git
   ```
2. Ouvrir le fichier `index.html` directement dans un navigateur, ou servir le dossier avec un petit serveur local, par exemple :
   ```bash
   npx serve .
   ```
   puis ouvrir l'URL affichée dans le terminal.
