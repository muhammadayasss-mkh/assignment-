<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Assignment</title>
</head>
<body>

<h2>JavaScript Assignment Output</h2>

<button onclick="checkNumber()">1. Positive / Negative / Zero</button><br><br>
<button onclick="checkPass()">2. Check Pass (75)</button><br><br>
<button onclick="checkUser()">3. User Validation</button><br><br>
<button onclick="convertPrice()">4. Convert String to Float</button><br><br>

<p id="result"></p>

<script>

function checkNumber() {
    let num = -10;

    if (num > 0) {
        document.getElementById("result").innerHTML = "Positive Number";
    }
    else if (num < 0) {
        document.getElementById("result").innerHTML = "Negative Number";
    }
    else {
        document.getElementById("result").innerHTML = "Zero";
    }
}

function checkPass() {
    let marks = 75;

    if (marks >= 35) {
        document.getElementById("result").innerHTML = "Pass";
    }
    else {
        document.getElementById("result").innerHTML = "Fail";
    }
}

function checkUser() {
    let user = "admin";
    let pass = "1234";

    if (user == "admin" && pass == "1234") {
        document.getElementById("result").innerHTML = "Valid User";
    }
    else {
        document.getElementById("result").innerHTML = "Invalid User";
    }
}

function convertPrice() {
    let price = "99.99";
    let newPrice = parseFloat(price);

    document.getElementById("result").innerHTML =
        "Converted Value: " + newPrice + "<br>Datatype: " + typeof newPrice;
}

</script>

</body>
</html>
