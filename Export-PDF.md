Possibilité d'extraire le menu généré aléatoirement au format PDF. Utilisation de la gem **[wicked_pdf](https://github.com/mileszs/wicked_pdf)**
L'extraction permet d'avoir le **menu de la semaine des recettes (par jour)** & la liste de courses à effectué.

> Screenshots
![pdf-1](https://user-images.githubusercontent.com/16926444/157265528-5b2c63e2-e47a-4501-98b0-dc83279de82d.png)
![pdf-2](https://user-images.githubusercontent.com/16926444/157265703-7aa8c603-af31-4eb2-bf4e-d93dc3a2b792.png)

> Méthode

1. **config/routes.rb**

Ajout de la route `get :export`

2. **class PlansController < ApplicationController**

Création d'une méthode def/export dans le Controller
Voir le fichier dans app/controllers/plans_controllers.rb

3. **app/views/plans/pdf.hmtl.erb**

Ajout d'un layout html pour la génération du PDF

4. **app/assets/stylesheets/pdf.scss**

Ajout d'un stylesheet CSS pour le layout