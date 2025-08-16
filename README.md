<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login & Register</title>
</head>
<body>
    <div class="login-button">
        <h1>Login</h1>
        <input type="text" id="username" placeholder="username">
        <input type="password" id="password" placeholder="password">
        <button id="Loginbut">Login</button>
        <div id="errorbtn" class="error"></div>
    </div>
    <script>
        const Loginbut = document.getElementById("Loginbut")
        const errorbtn = document.getElementById("errorbtn")

        const validusername = {
            username: "somjit",
            password: "1234"
        };

        Loginbut.addEventListener("click", () => {
            const username = document.getElementById("username").value.trim();
            const password = document.getElementById("password").value.trim();
        

            if (username === "" || password === "") {
            errorbtn.innerText = "กรุณากรอก Username และ Password";

            return;
            }


            if (username === validusername.username && password === validusername.password) {
                window.location.href = "fristpage.html";
            }
            else {
                errorbtn.innerText = "Username หรือ Password ไม่ถูกต้อง";
            }
        });
        
    </script>
</body>
</html>
