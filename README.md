# Ex07 Smiley Drawing using HTML5 Canvas
## Date:12-12-2026
## REG NO:26017329
## NAME: M RAMYA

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
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face</title>
    <style>
        body {
            text-align: center;
            background-color: #f0f4f8;
            font-family: Arial, sans-serif;
            margin-top: 40px;
        }
        canvas {
            border: 2px solid black;
            background-color: white;
        }
    </style>
</head>
<body>

    <h2>Smiley Drawing using HTML5 Canvas</h2>
    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        // Face
        ctx.beginPath();
        ctx.arc(150, 150, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Left Eye
        ctx.beginPath();
        ctx.arc(115, 120, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right Eye
        ctx.beginPath();
        ctx.arc(185, 120, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Nose
        ctx.beginPath();
        ctx.arc(150, 155, 8, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();

        // Smile
        ctx.beginPath();
        ctx.arc(150, 165, 55, 0, Math.PI);
        ctx.lineWidth = 4;
        ctx.stroke();
    </script>

</body>
</html>
~~~


## OUTPUT
<img width="1252" height="623" alt="image" src="https://github.com/user-attachments/assets/838420a1-5a5b-4cda-b97b-d978e87d0a4d" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
