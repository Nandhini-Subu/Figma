# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Food Fest 2026</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: #eee9e1;
    padding: 20px;
    color: #31080c;
    overflow-x: hidden;
}

.main-title {
    text-align: center;
    margin-bottom: 25px;
}

.main-title h1 {
    font-size: 32px;
    color: #590b16;
}

.main-title p {
    margin-top: 7px;
    font-size: 13px;
}

.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
    max-width: 1200px;
    margin: auto;
}

.mobile {
    width: 100%;
    max-width: 270px;
    height: 560px;
    margin: auto;
    background: #faf8f1;
    border: 6px solid #292323;
    border-radius: 28px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 5px 15px #b8aaa0;
}

.top {
    text-align: center;
    padding: 17px 6px 12px;
    border-bottom: 2px solid #e3d7c5;
}

.top h2 {
    font-size: 21px;
    color: #610c18;
}

.top p {
    font-size: 8px;
    margin-top: 5px;
}

.content {
    padding: 12px 15px;
    text-align: center;
}

.content h2 {
    font-size: 23px;
    margin-bottom: 12px;
    color: #5a0b16;
}

.content h3 {
    font-size: 15px;
    margin: 12px 0;
}

.content p {
    font-size: 11px;
    line-height: 1.5;
    margin-bottom: 9px;
    color: #3b3030;
}

.decoration {
    text-align: center;
    font-size: 35px;
    margin: 13px 0;
}

input, select {
    width: 100%;
    padding: 8px;
    margin: 4px 0;
    background: #f9dfa9;
    border: 1px solid #e5c98d;
    outline: none;
    font-size: 10px;
    border-radius: 2px;
}

label {
    display: block;
    text-align: left;
    font-size: 10px;
    font-weight: bold;
    margin-top: 7px;
}

button {
    width: 100%;
    padding: 10px;
    margin-top: 9px;
    background: #4b080d;
    color: white;
    border: none;
    font-family: Georgia, serif;
    font-size: 12px;
    cursor: pointer;
    border-radius: 2px;
}

button:hover {
    background: #791c27;
}

.light-btn {
    background: transparent;
    color: #4b080d;
    border: 1px solid #4b080d;
}

.details {
    text-align: left;
    background: #f1e5d1;
    padding: 10px;
    margin-top: 12px;
}

.details p {
    margin: 5px 0;
}

.category {
    padding: 8px;
    margin: 6px 0;
    background: #f1e5d1;
    text-align: left;
    font-size: 11px;
}

.footer {
    position: absolute;
    bottom: 10px;
    width: 100%;
    text-align: center;
    font-size: 9px;
    color: #6b5550;
}

.success {
    background: #60956b;
    padding: 17px 6px;
    margin-top: 25px;
}

.success h2 {
    color: black;
    font-size: 21px;
}

.success h3 {
    color: #550b15;
    font-size: 15px;
    margin-top: 9px;
}

/* Hide scrollbar */

.mobile {
    scrollbar-width: none;
    -ms-overflow-style: none;
}

.mobile::-webkit-scrollbar {
    display: none;
}

/* Responsive layout */

@media(max-width: 1100px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 600px) {
    body {
        padding: 12px;
    }

    .main-title h1 {
        font-size: 25px;
    }

    .container {
        grid-template-columns: 1fr;
    }

    .mobile {
        max-width: 300px;
        height: 560px;
    }
}
</style>
</head>

<body>

<div class="main-title">
    <h1>FOOD FEST 2026</h1>
    <p>Taste the Joy, Celebrate the Flavours!</p>
</div>

<div class="container">

<!-- PAGE 1 : LOGIN -->

<section class="mobile" id="login">

    <div class="top">
        <h2>FOOD FEST EVENT</h2>
        <p>TASTE THE JOY, CELEBRATE THE FLAVOURS!</p>
    </div>

    <div class="decoration">🍴 🥕 🍪</div>

    <div class="content">

        <h2>LOGIN</h2>

        <p>Welcome! Login to continue to Food Fest 2026.</p>

        <form id="loginForm">

            <label>EMAIL ID</label>
            <input type="email" placeholder="Enter your email" required>

            <label>PASSWORD</label>
            <input type="password" placeholder="Enter password" required>

            <button type="submit">LOGIN</button>

        </form>

        <p style="margin-top:18px">Don't have an account?</p>

        <button class="light-btn" onclick="goTo('registration')">
            REGISTER NOW
        </button>

    </div>

    <div class="footer">FOOD FEST 2026</div>

</section>


<!-- PAGE 2 : WELCOME -->

<section class="mobile" id="welcome">

    <div class="top">
        <h2>FOOD FEST EVENT</h2>
        <p>TASTE THE JOY, CELEBRATE THE FLAVOURS!</p>
    </div>

    <div class="content">

        <p>EVENTIFY 2026</p>

        <h2>WELCOME!</h2>

        <div class="decoration">👨‍🍳 🍲 🍪</div>

        <h3>JOIN THE FOOD FEST 2026</h3>

        <div class="details">

            <p><b>DATE:</b> 20 December 2026</p>
            <p><b>TIME:</b> 10:00 AM - 4:00 PM</p>
            <p><b>VENUE:</b> Saveetha Engineering College</p>

        </div>

        <h3>FOOD CATEGORIES</h3>

        <div class="category">01. Italian Food</div>
        <div class="category">02. Desserts</div>
        <div class="category">03. Traditional Food</div>
        <div class="category">04. Street Food</div>

        <p>Enjoy the taste of love!</p>

        <button onclick="goTo('registration')">
            REGISTER NOW
        </button>

    </div>

    <div class="footer">FOOD FEST 2026</div>

</section>


<!-- PAGE 3 : REGISTRATION -->

<section class="mobile" id="registration">

    <div class="top">
        <h2>FOOD FEST EVENT</h2>
        <p>TASTE THE JOY, CELEBRATE THE FLAVOURS!</p>
    </div>

    <div class="content">

        <h2>EVENT REGISTRATION</h2>

        <p>Please fill in your details.</p>

        <form id="registerForm">

            <label>FULL NAME</label>
            <input type="text" placeholder="Enter your name" required>

            <label>REGISTER NUMBER</label>
            <input type="text" placeholder="Enter register number" required>

            <label>DEPARTMENT</label>
            <select required>
                <option value="">Select Department</option>
                <option>CSE</option>
                <option>IT</option>
                <option>ECE</option>
                <option>EEE</option>
                <option>Mechanical</option>
                <option>Other</option>
            </select>

            <label>EMAIL</label>
            <input type="email" placeholder="Enter email" required>

            <label>PHONE</label>
            <input type="tel" placeholder="Enter phone number"
                   pattern="[0-9]{10}" required>

            <label>FOOD CATEGORY</label>
            <select required>
                <option value="">Select Category</option>
                <option>Italian</option>
                <option>Desserts</option>
                <option>Traditional</option>
                <option>Street Food</option>
            </select>

            <label>WOULD YOU LIKE TO ATTEND?</label>
            <select required>
                <option value="">Select Answer</option>
                <option>Yes</option>
                <option>No</option>
            </select>

            <button type="submit">SUBMIT</button>

        </form>

    </div>

    <div class="footer">FOOD FEST 2026</div>

</section>


<!-- PAGE 4 : THANK YOU -->

<section class="mobile" id="thank">

    <div class="top">
        <h2>FOOD FEST EVENT</h2>
        <p>TASTE THE JOY, CELEBRATE THE FLAVOURS!</p>
    </div>

    <div class="decoration">🍪 🍴 🍲</div>

    <div class="content">

        <h2>THANK YOU!</h2>

        <div class="success">

            <h2>FOOD FEST 2026</h2>

            <h3>REGISTRATION SUCCESSFUL</h3>

        </div>

        <h3>YOUR RESPONSE HAS BEEN RECORDED</h3>

        <p>
            Thank you for registering.
            We are happy to have you as
            a part of Food Fest 2026.
        </p>

        <div class="decoration">👨‍🍳 ❤️ 🍪</div>

        <button onclick="goTo('welcome')">
            BACK TO HOME
        </button>

    </div>

    <div class="footer">SEE YOU AT FOOD FEST!</div>

</section>

</div>


<script>

// Navigate between pages

function goTo(id) {
    document.getElementById(id).scrollIntoView({
        behavior: "smooth",
        block: "center"
    });
}

// Login form

document.getElementById("loginForm").addEventListener(
    "submit", function(e) {

    e.preventDefault();
    goTo("welcome");

});

// Registration form

document.getElementById("registerForm").addEventListener(
    "submit", function(e) {

    e.preventDefault();
    goTo("thank");

});

</script>

</body>
</html>
```
# OUTPUT:
<img width="1917" height="966" alt="image" src="https://github.com/user-attachments/assets/d6dff8f3-8630-42c1-b9dc-c4d6e5502724" />
<img width="982" height="427" alt="Screenshot 2026-12-06 212116" src="https://github.com/user-attachments/assets/00c65937-a330-4a75-a3c0-f6f45a3e0486" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
