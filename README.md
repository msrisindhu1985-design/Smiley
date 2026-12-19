# Ex07 Smiley Drawing using HTML5 Canvas
## Date:18.11.2026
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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smiley Face using HTML5 Canvas</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #e0f2fe, #bae6fd);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: #ffffff;
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            text-align: center;
        }

        h2 {
            color: #1e293b;
            margin-bottom: 20px;
            font-size: 22px;
        }

        canvas {
            border: 2px solid #cbd5e1;
            border-radius: 12px;
            background-color: #f8fafc;
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>Smiley Face - HTML5 Canvas</h2>
        <canvas id="smileyCanvas" width="350" height="350"></canvas>
    </div>

    <script>
        const canvas = document.getElementById("smileyCanvas");
        const ctx = canvas.getContext("2d");

        // 1. Draw the main circular yellow face
        ctx.beginPath();
        ctx.arc(175, 175, 120, 0, Math.PI * 2, true);
        ctx.fillStyle = "#fde047";
        ctx.fill();
        ctx.lineWidth = 4;
        ctx.strokeStyle = "#1e293b";
        ctx.stroke();

        // 2. Draw rosy cheeks
        ctx.beginPath();
        ctx.arc(110, 195, 16, 0, Math.PI * 2, true);
        ctx.arc(240, 195, 16, 0, Math.PI * 2, true);
        ctx.fillStyle = "rgba(244, 63, 94, 0.45)";
        ctx.fill();

        // 3. Draw Left Eye
        ctx.beginPath();
        ctx.arc(130, 140, 15, 0, Math.PI * 2, true);
        ctx.fillStyle = "#1e293b";
        ctx.fill();

        // Left Eye highlight
        ctx.beginPath();
        ctx.arc(125, 135, 4, 0, Math.PI * 2, true);
        ctx.fillStyle = "#ffffff";
        ctx.fill();

        // 4. Draw Right Eye
        ctx.beginPath();
        ctx.arc(220, 140, 15, 0, Math.PI * 2, true);
        ctx.fillStyle = "#1e293b";
        ctx.fill();

        // Right Eye highlight
        ctx.beginPath();
        ctx.arc(215, 135, 4, 0, Math.PI * 2, true);
        ctx.fillStyle = "#ffffff";
        ctx.fill();

        // 5. Draw Nose
        ctx.beginPath();
        ctx.arc(175, 175, 8, 0, Math.PI * 2, true);
        ctx.fillStyle = "#f97316";
        ctx.fill();

        // 6. Draw Smiling Mouth
        ctx.beginPath();
        ctx.arc(175, 185, 65, 0.15 * Math.PI, 0.85 * Math.PI, false);
        ctx.lineWidth = 6;
        ctx.lineCap = "round";
        ctx.strokeStyle = "#1e293b";
        ctx.stroke();
    </script>

</body>
</html>
```



## OUTPUT
<img width="1344" height="756" alt="image_92c034ea" src="https://github.com/user-attachments/assets/b96c008a-f92d-49d3-ac82-be72e1956a98" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
