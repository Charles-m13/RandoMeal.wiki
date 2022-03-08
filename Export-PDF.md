Possibilité d'extraire le menu généré, au format PDF.
Utilisation de la gem **[wicked_pdf](https://github.com/mileszs/wicked_pdf)**

**// class PlansController < ApplicationController //**

Création d'une méthode def/export
Voir le fichier dans app/controllers/plans_controllers.rb

// app/views/plans/pdf.hmtl.erb //

Ajout d'un layout html pour la génération du PDF

**// config/routes.rb //**

Ajout de la route
`get :export # Routes pour bouton Export PDF (ne pas supprimer)`