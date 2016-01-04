/***********************************************************************

Transformations
  
***********************************************************************/

color monJaune_clair = color(210,250,50,50);
color monJaune_fonce = #F8FF39;

color monRouge_clair = color(252,20, 15,100);
color monRouge_fonce = color(252,20, 15);


size(600,600);
background(255);

// Définition de la variable de côté du carré

int c= min(width/2,height/2);

//l'usage de pushMatrix et PopMatrix permet de retrouver le repère orginel de l'espace de dessin

pushMatrix();
strokeWeight(1);
fill(255);
translate(c/4,c/4);
rect(0,0,c,c);

fill(monJaune_fonce);
translate(c/2,c/4);
rect(0,0,c,c);

fill(monRouge_clair);
noStroke();
translate(-c/4,c/4);
rect(0,0,c,c);
popMatrix();

rectMode(CENTER);
fill(0);
rect(width/2,height/2,c/2,c/2);