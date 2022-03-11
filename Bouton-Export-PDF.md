Possibilité d'extraire le menu généré aléatoirement au format PDF. 

Utilisation de la gem **[Wicked_PDF](https://github.com/mileszs/wicked_pdf)**
L'export permet d'avoir le **menu de la semaine des recettes (par jour)** & la liste de courses.

## Mis en place

1. Ajout de la route `get :export` (config/routes.rb)
2. Création d'une méthode def/export dans le PlansController (app/controllers/plans_controllers.rb) avec les différents paramètres.
3. Ajout d'un layout html pour la génération du PDF (app/views/plans/pdf.hmtl.erb)
4. Ajout d'un stylesheet CSS pour le layout (app/assets/stylesheets/pdf.scss)

## Screenshots

### Menu de la semaine
![pdf-1](https://user-images.githubusercontent.com/16926444/157265528-5b2c63e2-e47a-4501-98b0-dc83279de82d.png)
### Liste de courses
![pdf-2](https://user-images.githubusercontent.com/16926444/157265703-7aa8c603-af31-4eb2-bf4e-d93dc3a2b792.png)
