# Ex08 CAMU Schedule using Bootstrap
## Date: 8-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
code8.html
```
<html>
    <head>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    
    <body>
        <img src="image.png" width="200">
        <h3>TIME TABLE - CSE DEEPAK SREEMAN S (26003612)</h3>
        <table class="table" border="2" cellpadding="10" cellspacing="2" width="85%">

            <tr class="danger">
                <th align="left">Time</th>
                <th align="left">Monday</th>
                <th align="left">Tuesday</th>
                <th align="left">Wednesday</th>
                <th align="left">Thursday</th>
                <th align="left">Friday</th>
                <th align="left">Saturday</th>
            </tr>

            <tr class="success">
                <th>8-10</th>
                <td>MAT</td>
                <td>PYTHON</td>
                <td>MAT</td>
                <td>PUBLIC</td>
                <td>FREE</td>
                <td>FREE</td>
            </tr>

            <tr class="warning">
                <th>10-12</th>
                <td>ENG DESIGN</td>
                <td>WEB DEV</td>
                <td>FREE</td>
                <td>ENG DESIGN</td>
                <td>WEB DEV</td>
                <td>FREE</td>
            </tr>

            <tr class="success">
                <th>12-1</th>
                <th colspan="6" align="left">LUNCH</th>
            </tr>

            <tr class="danger">
                <th>1-3</th>
                <td>WEB DEV</td>
                <td>CRYPTO</td>
                <td>PYTHON</td>
                <td>CRYPTO</td>
                <td>FREE</td>
                <td>PUBLIC</td>
            </tr>

            <tr class="warning">
                <th>3-5</th>
                <td>PYTHON</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
            </tr>

        </table>

        <br><br>

        <table class="table" border="1" cellpadding="8" cellspacing="2" width="85%">

            <tr class="danger">
                <th align="left">S.No</th>
                <th align="left">Subject Code</th>
                <th align="left">Subject Name</th>
            </tr>

            <tr class="success">
                <td>1</td>
                <td>19AI301</td>
                <td>Python Programming</td>
            </tr>

            <tr class="warning">
                <td>2</td>
                <td>19EN105</td>
                <td>Public Speaking</td>
            </tr>

            <tr class="success">
                <td>3</td>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra</td>
            </tr>

            <tr class="danger">
                <td>4</td>
                <td>19CS547</td>
                <td>Fundamentals of Cryptocurrency</td>
            </tr>

            <tr class="warning">
                <td>5</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling</td>
            </tr>

            <tr class="success">
                <td>6</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application and Development</td>
            </tr>
        </table>
    </body>
</html>

```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
