# LeParc Livecoder

## Ejemplos / Examples

`function draw(){`

~~~js

fade(10)
noFill()
stroke(255)
beginRot(freq(0.01))
rectMode(CENTER)
rect(width/2,height/2,200,100)
endRot()

~~~

`}`

![ej1](http://andressenn.com/leparc-lc/ej1.jpg)

----

`function draw(){`

~~~js

// ------------
blendMode(DIFFERENCE)
zoom(0.05)
displace(-30, -40)
noFill()
stroke(255)
rectMode(CENTER)
beginRot(freq(0.08))
rect(width / 2, height / 2, osc(40) * 800, 100)
endRot()

// ------------
colorMode(HSB, 255)
fill(random(255), 255, 255, 100)
noStroke()
if (frameCount % 100 == 0) circle(width / 2, height / 2, 400)
if (frameCount % 50 == 0) rect(width / 2, height / 2, 800, 60)
blendMode(NORMAL)
mirrorY()

~~~

`}`

![ej1](http://andressenn.com/leparc-lc/ej2.jpg)
