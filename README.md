Question 1:J'ai utilisé la boucle while parce que le nombre d'articles n'est pas connu à l'avance et que la saisie doit continuer jusqu'à ce que l'utilisateur entre un nom vide.
Question 2 :Si l'utilisateur valide un nom vide dès le premier article, la boucle s'arrête immédiatement grâce à l'instruction break.

Sans correction, le programme pourrait afficher un récapitulatif d'une vente inexistante.
Pour éviter cela, j'ai utilisé une condition :
if nombre_articles == 0:
    print("Aucune vente enregistrée.")
    net_a_payer = 0