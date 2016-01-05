size(200,200);
background(255);

/**************************************************
// Méthode 1: je répète l'appel à la fonction line

    line(50,60,50,80);  
    line(60,60,60,80);  
    line(70,60,70,80);  
    line(80,60,80,80);  
    line(90,60,90,80);  
    line(100,60,100,80);  
    line(110,60,110,80);  
    line(120,60,120,80);  
    line(130,60,130,80);  
    line(140,60,140,80);  
    line(150,60,150,80);

/**************************************************
// Méthode 2: je fais appel à une boucle for

    int y = 60;        // position verticale de chaque ligne
    int espace = 10;   // espacement de chaque ligne
    int longueur = 20; // longueur de chaque ligne

// On incrémente la postion en x de la valeur 'espace' pour créer une translation

    for (int x = 50; x <= 150; x += espace) { 
      line(x,y,x,y + longueur);
    }

/**************************************************
// Methode 3: avec while

    int x=50;
    while(x<160) {
      line(x,y,x,y + longueur);
      x+=espace;
    }