
    float t = 0;

    void setup(){
      background(0);
      size(500,300);
      noStroke();  smooth();// pas de trait de contour et pour lisser les contours
      frameRate(20); // On ralentit le mouvement pour mieux observer
  
 
    }

    void draw() {
      // Un aspect fondu en arrière plan
      fill(0,15);
      rect(0,0,width,height);
  
      float n = noise(t); //println(n);

      t += 0.01; //0.1; // un incrément plus important donne des transitions plus abruptes
      n = map(n,0,1,0,width);
      fill(255);
      ellipse(n, height/2, height/5, height/5); // on dessine l'ellipse
  
 
    }
