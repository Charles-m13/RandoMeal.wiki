Possibilité d'extraire le menu généré aléatoirement au format PDF.
Utilisation de la gem **[wicked_pdf](https://github.com/mileszs/wicked_pdf)**
L'extraction permet d'avoir le **menu de la semaine des recettes (par jour)** & la liste de courses à effectuer

1. **config/routes.rb**

Ajout de la route `get :export`

2. **class PlansController < ApplicationController**

Création d'une méthode def/export dans le Controller
Voir le fichier dans app/controllers/plans_controllers.rb

3. **app/views/plans/pdf.hmtl.erb**

Ajout d'un layout html pour la génération du PDF

4. **app/assets/stylesheets/pdf.scss**

Ajout d'un stylesheet CSS pour le layout