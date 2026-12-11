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

<title>Esports Registration - Saveetha</title>

<style>

/* GENERAL */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #111111;
    font-family: Arial, sans-serif;
    color: white;
}

/* BROWSER ADDRESS BAR */
.browser {
    width: 100%;
    height: 65px;
    background: #242424;
    display: flex;
    align-items: center;
    padding: 8px 20px;
    gap: 15px;
    border-bottom: 2px solid #444;
}

.figma-logo {
    display: flex;
    flex-direction: column;
    width: 24px;
    height: 45px;
}

.figma-logo span {
    width: 12px;
    height: 12px;
}

.red {
    background: #f24e1e;
    border-radius: 8px 0 0 8px;
}

.orange {
    background: #ff7262;
    border-radius: 0 8px 8px 0;
    margin-left: 12px;
    margin-top: -12px;
}

.purple {
    background: #a259ff;
    border-radius: 8px 0 0 8px;
}

.blue {
    background: #1abcfe;
    border-radius: 50%;
    margin-left: 12px;
    margin-top: -12px;
}

.green {
    background: #0acf83;
    border-radius: 8px 0 8px 8px;
}

.address {
    flex: 1;
    height: 43px;
    background: #171717;
    border: 1px solid #555;
    border-radius: 25px;
    padding: 11px 20px;
    color: #eeeeee;
    font-size: 16px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

/* MAIN CONTAINER */
.container {
    display: flex;
    justify-content: space-evenly;
    align-items: flex-start;
    gap: 30px;
    padding: 45px 25px;
    flex-wrap: wrap;
}

/* MOBILE SCREEN */
.screen {
    width: 390px;
}

.screen h3 {
    font-size: 17px;
    font-weight: normal;
    color: #cccccc;
    margin-bottom: 12px;
}

.mobile {
    width: 100%;
    min-height: 745px;
    background: white;
    color: black;
    padding: 30px 18px;
    text-align: center;
}

/* COLLEGE LOGO TEXT */
.college {
    color: #087a9e;
    font-size: 25px;
    font-weight: bold;
    line-height: 1.1;
    margin: 20px 0 65px;
}

.college small {
    display: block;
    color: #c48b3b;
    font-size: 11px;
    font-weight: normal;
}

/* GAMING LOGO */
.logo {
    width: 145px;
    height: 145px;
    border: 5px solid black;
    border-radius: 50%;
    margin: 35px auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: black;
    font-size: 17px;
    font-weight: bold;
}

.logo .controller {
    font-size: 53px;
}

/* SCREEN HEADINGS */
h2 {
    font-size: 27px;
    font-weight: normal;
    margin: 20px 0;
}

/* LOGIN AND REGISTER */
.main-btn {
    width: 200px;
    height: 58px;
    border: none;
    margin: 7px;
    font-size: 23px;
    cursor: pointer;
    color: black;
}

.login {
    background: #e32626;
}

.register {
    background: #5942d5;
}

/* GAME LIST */
.game {
    display: flex;
    align-items: center;
    gap: 15px;
    margin: 18px 0;
}

.dot {
    width: 25px;
    height: 25px;
    background: black;
    border-radius: 50%;
    flex-shrink: 0;
}

.game button {
    flex: 1;
    height: 52px;
    border: none;
    font-size: 22px;
    cursor: pointer;
}

.freefire {
    background: #55a6c2;
}

.pubg {
    background: #f13eae;
}

.mlbb {
    background: #91c85c;
}

.coc {
    background: #aa9be5;
}

/* SELECTED GAME */
.game input {
    width: 20px;
    height: 20px;
    accent-color: #111;
}

/* REGISTRATION */
.registration {
    color: #d52c82;
    font-size: 27px;
    margin: 20px 0 30px;
}

.form-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin: 22px 0;
}

.form-row label {
    font-size: 19px;
    color: #164e54;
    white-space: nowrap;
}

.form-row input {
    width: 48%;
    height: 40px;
    border: none;
    background: #dddddd;
    padding: 8px;
    outline: none;
}

.submit-btn {
    width: 100%;
    padding: 13px;
    background: #5942d5;
    color: white;
    font-size: 19px;
    border: none;
    margin-top: 15px;
    cursor: pointer;
}

/* RESPONSIVE DESIGN */
@media(max-width: 900px) {

    .container {
        flex-direction: column;
        align-items: center;
    }

    .screen {
        width: min(390px, 95%);
    }

}

@media(max-width: 450px) {

    .address {
        font-size: 11px;
    }

    .mobile {
        min-height: 700px;
    }

}

</style>
</head>

<body>

<!-- BROWSER ADDRESS BAR -->

<div class="browser">

    <div class="figma-logo">
        <span class="red"></span>
        <span class="orange"></span>
        <span class="purple"></span>
        <span class="blue"></span>
        <span class="green"></span>
    </div>

    <div class="address">
        https://www.figma.com/design/rRlmwCG8Tfv0ofZXpz9pFP/Untitled?node-id=1-5&m=draw
    </div>

</div>


<!-- MAIN CONTENT -->

<div class="container">


<!-- SCREEN 1 : ESPORTS EVENTS -->

<div class="screen">

    <h3>Android Compact - 1</h3>

    <div class="mobile">

        <div class="college">
            SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <small>Affiliated to Anna University Approved by AICTE</small>
        </div>

        <h2>ESPORTS EVENTS</h2>

        <div class="logo">
            GAMING
            <div class="controller">🎮</div>
            ZONE
        </div>

        <br><br><br>

        <button class="main-btn login"
        onclick="alert('Login Selected')">
            LOGIN
        </button>

        <button class="main-btn register"
        onclick="showRegistration()">
            REGISTER
        </button>

    </div>

</div>


<!-- SCREEN 2 : ESPORTS NAMES -->

<div class="screen">

    <h3>Android Compact - 2</h3>

    <div class="mobile">

        <div class="college">
            SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <small>Affiliated to Anna University Approved by AICTE</small>
        </div>

        <h2>ESPORTS NAMES</h2>

        <div class="logo">
            GAMING
            <div class="controller">🎮</div>
            ZONE
        </div>

        <div class="game">
            <input type="radio" name="game">
            <button class="freefire">FREE FIRE</button>
        </div>

        <div class="game">
            <input type="radio" name="game">
            <button class="pubg">PUBG</button>
        </div>

        <div class="game">
            <input type="radio" name="game">
            <button class="mlbb">MLBB</button>
        </div>

        <div class="game">
            <input type="radio" name="game">
            <button class="coc">COC</button>
        </div>

    </div>

</div>


<!-- SCREEN 3 : REGISTRATION FORM -->

<div class="screen">

    <h3>Android Compact - 3</h3>

    <div class="mobile">

        <div class="college">
            SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <small>Affiliated to Anna University Approved by AICTE</small>
        </div>

        <div class="logo">
            GAMING
            <div class="controller">🎮</div>
            ZONE
        </div>

        <div class="registration">
            REGISTRATION
        </div>

        <form id="registrationForm">

            <div class="form-row">
                <label>First Name:</label>
                <input type="text"
                placeholder=""
                required>
            </div>

            <div class="form-row">
                <label>Last Name:</label>
                <input type="text"
                placeholder=""
                required>
            </div>

            <div class="form-row">
                <label>Register No:</label>
                <input type="text"
                placeholder=""
                required>
            </div>

            <div class="form-row">
                <label>Email Id:</label>
                <input type="email"
                placeholder=""
                required>
            </div>

            <div class="form-row">
                <label>Game Id:</label>
                <input type="text"
                placeholder=""
                required>
            </div>

            <div class="form-row">
                <label>Phone No:</label>
                <input type="tel"
                placeholder=""
                required>
            </div>

            <button type="submit" class="submit-btn">
                SUBMIT
            </button>

        </form>

    </div>

</div>


</div>


<!-- JAVASCRIPT -->

<script>

function showRegistration() {

    document.getElementById("registrationForm")
    .scrollIntoView({behavior: "smooth"});

}

document.getElementById("registrationForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    alert("Registration Successful!");

});

</script>

</body>
</html>
```
       
    
# OUTPUT:
<img width="1559" height="1009" alt="Figma Browser Preview of Esports Screens (1)" src="https://github.com/user-attachments/assets/13b076ee-0829-41de-a3fa-9c6187c18d40" />


<img width="982" height="427" alt="Screenshot 2026-12-06 212116" src="https://github.com/user-attachments/assets/00c65937-a330-4a75-a3c0-f6f45a3e0486" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
