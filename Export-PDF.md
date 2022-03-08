Possibilité d'extraire le menu généré, au format PDF.

Utilisation de la gem **[wicked_pdf](https://github.com/mileszs/wicked_pdf)**

**// class PlansController < ApplicationController //**

# Exporter le menu en PDF
  def export
    # Affiche le menu de la semaine (aléatoire avec une limite de 5)
    @recipes = Recipe.order('RANDOM()').limit(5)
    # Bouton export (gem WickedPdf)
    @recipe = Recipe.first
    respond_to do |format|
      format.html
      format.pdf do
        render pdf: "file_name", 
        template: "plans/pdf.html.erb",                     # Fichier de template
        title: 'RandoMeal, le menu de votre semaine',       # Titre de la page 
        page_size: "A4",                                    # Format de la page
        encoding: 'TEXT', 
        font_name: 'Arial',                                 # Police d'écritures
        margin: {top: 12, bottom: 12, left: 15, right: 12}  # Mise en page
      end
    end
  end

// app/views/plans/pdf.hmtl.erb //

Ajout d'un layout pour la génération du PDF

**// config/routes.rb //**

Rails.application.routes.draw do
  root to: 'pages#home'

  resources :plans, only: [:index] do
    collection do
      post :remove
      post :add
      get :refresh # Routes pour le bouton Randomiser (ne pas supprimer)
      get :export # Routes pour bouton Export PDF (ne pas supprimer)
    end
  end
end