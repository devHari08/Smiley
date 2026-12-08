# Ex07 Smiley Drawing using HTML5 Canvas
## Date:4.12.26
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
home.html

<html>
    <title>Smiley</title>
    
    <body>
        <canvas style="border: 10px solid black; background-color: rgb(209, 146, 146);" id="smiley" height="600" width="900" ></canvas>
        <script>
            var c = document.getElementById('smiley');
            var ctx = c.getContext('2d')
            ctx.beginPath();
            ctx.arc(400,250,150,0,2*Math.PI);
            ctx.fillStyle='red';
            ctx.strokeStyle='black';
            ctx.lineWidth=7;
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(470,200,20,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.strokeStyle='black';
            ctx.lineWidth=7;
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(330,200,20,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.strokeStyle='black';
            ctx.lineWidth=7;
            ctx.stroke();
            ctx.fill();

            ctx.beginPath();
            ctx.arc(400,260,100,0,Math.PI);
            ctx.fillStyle='green';
            ctx.strokeStyle='black';
            ctx.lineWidth=7;
            ctx.stroke();
            ctx.fill();

            ctx.font = '30px gillsans';
            ctx.fillStyle='white';
            ctx.fillText('Hari Haran R - 26018618', 250, 550);

        </script>
    </body>

</html> 

```


## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
