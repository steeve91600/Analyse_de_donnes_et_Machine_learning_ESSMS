# **Analyse_de_donnes_et_Machine_learning_ESSMS**
L'objectif est de faire une analyse de données et un system de machine learning sur le theme des ESSMS ( Structure médico-sociale française ) 

**Définition d'un ESSMS** = Un ESSMS est un Établissement ou Service Social / Médico‑Social, c’est‑à‑dire une structure autorisée par les pouvoirs publics pour accompagner des personnes vulnérables (personnes âgées, handicapées, mineurs en danger, personnes en situation d’exclusion), en établissement ou à domicile.


**Presentation des données**: il y a 19458 évaluations d'ESSMS

 **Source :** data.gouv
 
**lien :** https://www.data.gouv.fr/datasets/resultats-devaluation-des-etablissements-et-services-sociaux-et-medico-sociaux-essms

## **Index du gitHub :**

     -  Médicale_ESSMS.ipynb = > Code detaillé de l'analyse en python

     - open_data_par_eval.xlsx = > Les données

     - dictionnaire_variables.xlsx = > Guide des colonnes

     - Résumé de l'analyse .docx => Résumé littéraire de l'analyse


## **Sommaire**

A. Analyse univariée (test)

B. Analyse bivariée

C. Machine Learning

## **Contenue**


**A. Analyse univariée**

Pour tirer nos conclusions sur les ESSMS nous avons utilisé un tableau de  19 458 lignes, où chaque ligne représente une évaluation . Chaque évaluation comprend des caractéristiques et des notes ( de 0 à 4 ) . A noter qu’une ESSMS peut avoir été noté plusieurs fois ( jusqu’à 16 fois )  .Les évaluations commencent en 2022 et finissent en 2026 .
 Dans les tendances, 41 % des ESSMS aident les personnes âgées ( exemple : EHPAD ) , 36 % aident les handicapés adultes, 20 % accompagnent les handicapés enfants, 6 % aident à la vie social ( exemple : réinsertion ) . 
.  
Un organisme évaluateur est chargé de faire l’évaluation et de donner des notes ( on pourra faire la moyenne des notes de chaque ligne  ) . Il réunit un groupe de 3 à 6 personnes pour faire l’évaluation . Ce groupe de personne va ainsi donner sont avis sur l’ESSMS et attribuer des notes  entre 0 et 4  .

Les ESSMS sont à 67 % « Privé à but non lucratif »  à 21 %  « Public »  et à 12 % « privé commercial » .

Niveau répartition géographique des ESSMS, les chiffres sont simplements relatifs au nombre d’habitants .Donc l’île France a beaucoup d’ESSMS et Mayotte très peu .

Chaque établissement possède un numéro Finess relatif à sa catégorie . Exemple 500 pour les EHPAD, 177 pour les maisons d’enfants à caractère social et 202 pour les résidences autonomes .

Du coté des notes. Catégorie « Bien traitance et ethique » il y a 15 % de mauvaise note, catégorie « information en matière de droit » il y a 6 % de mauvaises notes, catégorie « Construction du projet d’accompagnement » il y a 20 % de mauvaises notes, catégorie « Expression et participation » il y a 6 % de mauvaises notes, catégorie « Accompagnement à l’autonomie » il y a 9 % de mauvaises notes, catégorie « Prévention à la santé » il y a 23 % de mauvaises notes, catégorie « Fluidité du parcours » il y a 13 % de mauvaise notes,catégorie « Ressources humaines » il y a 15 % de mauvaises notes, catégorie « Prévention des risques de violence ou de maltraitance » il y a 30 % de mauvaises notes.
