# Ex09 Event Registration Web Application
## Date:11-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
~~~
1st page

<!DOCTYPE html>
<html>
<head>
    <title>Sports Event</title>

    <style>
        body {
            background-color: #fffafd;
            font-family: Arial;
        }

        .container {
            width: 300px;
            height: 660px;
            background-color: #f50062;
            margin: auto;
            padding: 20px;
            text-align: center;
        }

        .logo {
            width: 300px;
            height: 65px;
            background-color: white;
        }

        h1 {
            margin-top: 100px;
            background-color: #c90050;
            color: white;
            font-size: 25px;
        }

        .sports-img {
            width: 220px;
            height: 120px;
        }

        button {
            margin-top: 115px;
            padding: 17px 28px;
            background-color: #d90055;
            color: white;
            border: 1px solid #bd0049;
            font-size: 24px;
            font-weight: bold;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <div class="container">

        <img src="college-logo.png" class="logo"
             alt="College Logo">

        <h1>SPORTS EVENT</h1>

        <img src="sports.jpg" class="sports-img"
             alt="Sports Image">

        <br>

        <a href="sports.html">
            <button>REGISTER</button>
        </a>

    </div>

</body>
</html>

2nd page

<!DOCTYPE html>
<html>
<head>
    <title>Choose Sports</title>

    <style>
        body {
            background-color: #fffafd;
            font-family: Georgia;
        }

        .container {
            width: 300px;
            height: 660px;
            background-color: #64164f;
            margin: auto;
            padding: 20px;
            text-align: center;
        }

        h1 {
            background-color: #f2b5b5;
            color: black;
            font-size: 25px;
            margin-top: 40px;
            padding: 5px;
        }

        .sports {
            margin-top: 55px;
        }

        a {
            display: block;
            width: 178px;
            margin: 0 auto 51px;
            padding: 5px;
            background-color: #ed5057;
            color: white;
            font-size: 23px;
            text-decoration: none;
        }

        a:hover {
            background-color: #d83c45;
        }

    </style>
</head>

<body>

    <div class="container">

        <h1>Choose the sports</h1>

        <div class="sports">

            <a href="student-details.html?sport=Badminton">
                Badminton
            </a>

            <a href="student-details.html?sport=Tennis">
                Tennis
            </a>

            <a href="student-details.html?sport=Volleyball">
                Volleyball
            </a>

            <a href="student-details.html?sport=Cricket">
                Cricket
            </a>

            <a href="student-details.html?sport=Football">
                Football
            </a>

            <a href="student-details.html?sport=Basketball">
                Basketball
            </a>

        </div>

    </div>

</body>
</html>

3rd page

<!DOCTYPE html>
<html>
<head>
    <title>Student Details</title>

    <style>
        body {
            background-color: #fffafd;
            font-family: Georgia;
        }

        .container {
            width: 300px;
            height: 660px;
            background-color: #8c0e36;
            margin: auto;
            padding: 20px;
            color: white;
        }

        h1 {
            background-color: black;
            color: white;
            text-align: center;
            font-size: 25px;
            padding: 8px;
        }

        .details {
            margin-top: 40px;
        }

        .row {
            display: flex;
            align-items: center;
            margin-bottom: 30px;
            font-size: 23px;
        }

        label {
            width: 90px;
        }

        input {
            width: 155px;
            height: 25px;
            background-color: #e3b6b8;
            border: none;
        }

        .thankyou {
            background-color: black;
            color: white;
            text-align: center;
            font-size: 27px;
            font-weight: bold;
            padding: 20px 5px;
            margin-top: 115px;
        }

    </style>
</head>

<body>

    <div class="container">

        <h1>STUDENT DETAILS</h1>

        <div class="details">

            <div class="row">
                <label>Name:</label>
                <input type="text">
            </div>

            <div class="row">
                <label>Dept:</label>
                <input type="text">
            </div>

            <div class="row">
                <label>Year:</label>
                <input type="text">
            </div>

            <div class="row">
                <label>DOB:</label>
                <input type="date">
            </div>

            <div class="row">
                <label>Gender:</label>
                <input type="text">
            </div>

            <div class="row">
                <label>Age:</label>
                <input type="number">
            </div>

        </div>

        <div class="thankyou">
            THANKYOU
        </div>

    </div>

</body>
</html>
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-11 205047.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
