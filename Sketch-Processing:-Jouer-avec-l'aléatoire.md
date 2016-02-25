`float posx=0; float vx=0;`
`float posy=0; float vy=0;`
`int compteur=0;`
`void setup() {`
  `size(500,500);`
  `background(200);`
  `// Augmenter le trait de bordure (par défaut = 1)`
  `strokeWeight(2);`
  `// Diminuer la cadence de l'animation`
  `//frameRate(5);`
  
  `posx=width/2;`
  `posy=height/2;`
`}`

`void draw() {`
  `// Couleur de fond: gris`
  `//background(100); // commenter ici pour tester!`
  `// Couleur de remplissage: bleu`
  `fill(0+compteur*10, 121, 184);`
  `// Couleur de bordure: blanc`
  `stroke(255); `
  
  `ellipse(posx,posy,width/100,width/100);`
  `vx=random(-width/50,width/50); vy=random(-width/50,width/50);`
  `posx=posx+vx; posy=posy+vy;`
  
  `//Si le tracé sort de l'espace de dessin`
  `if(posx<0) {`
    `compteur++;`
    `posx=width/2;`
  `}`
  `if(posx>width) {`
    `compteur++;`
    `posx=width/2;`
  `}`
  `if(posy<0) {`
    `compteur++;`
    `posy=height/2;`
  `}`
  `if(posy>height) {`
    `compteur++;`
    `posy=height/2;`
  `}`
  
  `// export`
  `if(mousePressed) {`
    `println("sauvé!");`
    `saveFrame("img-####.jpg"); `
  `}`
  
`}`