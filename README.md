Explications: 


Après avoir constaté tous les combiens de mètres je gagne de l'EXP (je fais une moyenne sur 13 visuels et j'obtiens 96,92 mètres.) 

Ensuite je regarde sur les 13 visuels de combien mon cheval prends d'EXP. 

Je vois qu'il prends en moyenne 1074,615 d'EXP. (Moyenne des 13 visuels)

Cette valeur ne change pas en fonction du niveau. 
Il ne me reste plus qu'à lire IN GAME combien d'EXP mon cheval a besoin avant de passer au prochain niveau. 

Je rentre la valeur dans le tableau puis je divise l'EXP requise de mon cheval pour son prochain niveau par la moyenne d'EXP gagnée (1074,615). 

Grâce à ça j'obtiens donc la valeur de combien de fois mon cheval devra faire 96,92m pour passer son prochain niveau. 

Pour avoir la distance qu'il devra parcourir je fais donc la somme de (combien de fois il devra faire 96m * 96m) 

et j'obtiens donc le chiffre en mètres de la distance que mon cheval devra parcourir afin de passer son prochain niveau. 

Ensuite si je bénéficie d'un multiplicateur en %, par exemple un parchemin buff de 20% d'exp supplémentaire, 

dans le calculateur j'insère 0,2. Je multiplie mon EXP moyenne gagnée (1074) par 0,2 et j'obtiens mon rajout d'EXP gagnée. 

J'aurai aussi pu faire 1074*1.2 et directement avoir le chiffre calculé avec le rajout. 
Donc ensuite sur le nouveau rate d'EXP avec buff, je fais ce que je n'ai pas fait avec la multiplication par 1.2, 
comme j'ai multiplié par (1+0,2) j'ajoute mon gain d'EXP win bonus à la somme d'EXP moyenne prise (1074+Exp Win Bonus) 
J'ai donc une nouvelle EXP Recquise / Moyenne d'EXP Gain mais buffé cette fois-ci donc j'obtiens cette fois-ci le nombre de fois que je devrais faire 96m avec le nouveau rate d'EXP Bonus
de 0,2. (Le chiffre doit être plus petit) et donc de nouveau, je multiplie mon nouveau chiffre de combien de fois il devra faire 96m par 96m et j'obtiens mes nouveaux mètres à parcourirs 
sous buff 0,2 donc 20%.


Formule mathématiques by Ninee9:
--------------------------------
Calculs:
____________________________________________
Si bonus % = 0 :

Nombre de ticks= 
EXP requise​/1074,615
____________________________________________
Distance= 
Nombre de ticks × 96,92
============================================
Si bonus > 0 :

EXP gagnée buff= 
1074,615×(1+bonus) (Par exemple 20% = 0.2%)
____________________________________________
Nombre de ticks buff=
EXP requise​/EXP gagnée buff
____________________________________________
Distance buff=
Nombre de ticks buff × 96,92


____________________________________________

Information de recherche des visuels:
-------------------------------------
Informations	Mètres	EXP	EXP WIN
Base :		93208	
	100	94265	1057
	50	95340	1075
	110	96394	1054
	100	97451	1057
	120	98555	1104
	100	99619	1064
	60	100694	1075
	90	101769	1075
	120	102826	1057
	130	103895	1069
	140	105017	1122
	40	106121	1104
	100	107178	1057
			
Moyenne	96,92307692		1074,615385


Les calculs sont fait avec les bonnes virgules, mais le calculateur arrondira les décimales pour plus de lisibilitée.
Comme c'est une moyenne donnée sur 13 visuels il est donc possible qu'en regardant mon calculateur, vous devriez faire + ou - 1k de distance.
C'est NORMAL! C'est une moyenne. Le calculateur est là pour vous donner une approximation (très proche de la réalitée). Puisque les mètres en prise d'EXP
ne sont pas fixes et que la prise d'exp elle même n'est pas fixe. D'où l'intérêt de créer une moyenne qui vous donne une belle approximation.

Ninee9
