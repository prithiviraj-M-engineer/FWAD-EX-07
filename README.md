EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Drawing Application</title>

    <style>
        body {
            background-color: #f0f0f0;
            text-align: center;
            font-family: Arial;
        }

        h2 {
            color: blue;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h2>JavaScript Drawing Application</h2>
    <p>Different Shapes Using HTML5 Canvas</p>

    <canvas id="myCanvas" width="600" height="400">
    </canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        // Draw Rectangle
        ctx.fillStyle = "red";
        ctx.fillRect(30, 30, 120, 80);

        // Draw Circle
        ctx.beginPath();
        ctx.arc(250, 70, 50, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Draw Triangle
        ctx.beginPath();
        ctx.moveTo(400, 30);
        ctx.lineTo(350, 120);
        ctx.lineTo(450, 120);
        ctx.closePath();
        ctx.fillStyle = "green";
        ctx.fill();

        // Draw Line
        ctx.beginPath();
        ctx.moveTo(30, 180);
        ctx.lineTo(180, 180);
        ctx.strokeStyle = "blue";
        ctx.lineWidth = 5;
        ctx.stroke();

        // Draw Circular Face
        ctx.beginPath();
        ctx.arc(300, 250, 70, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();
        ctx.stroke();

        // Draw Left Eye
        ctx.beginPath();
        ctx.arc(275, 230, 7, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Draw Right Eye
        ctx.beginPath();
        ctx.arc(325, 230, 7, 0, 2 * Math.PI);
        ctx.fill();

        // Draw Smile
        ctx.beginPath();
        ctx.arc(300, 260, 35, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 3;
        ctx.stroke();

        // Draw Star-like Polygon
        ctx.beginPath();
        ctx.moveTo(500, 200);
        ctx.lineTo(515, 240);
        ctx.lineTo(560, 240);
        ctx.lineTo(525, 270);
        ctx.lineTo(540, 315);
        ctx.lineTo(500, 290);
        ctx.lineTo(460, 315);
        ctx.lineTo(475, 270);
        ctx.lineTo(440, 240);
        ctx.lineTo(485, 240);
        ctx.closePath();
        ctx.fillStyle = "purple";
        ctx.fill();

    </script>

</body>
</html>

```

OUTPUT
![output](image.png)

RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
