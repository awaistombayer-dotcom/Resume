<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Key Generator Dashboard</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #1e1e2f, #2a2a40);
            color: #fff;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .dashboard {
            background: #151522;
            padding: 30px;
            border-radius: 12px;
            width: 350px;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
            text-align: center;
        }

        h2 {
            margin-bottom: 20px;
            color: #00ffd5;
        }

        input {
            width: 100%;
            padding: 12px;
            font-size: 14px;
            border: none;
            border-radius: 8px;
            margin-bottom: 15px;
            text-align: center;
        }

        button {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 8px;
            font-size: 15px;
            cursor: pointer;
            margin-top: 10px;
        }

        .generate {
            background: #00ffd5;
            color: #000;
            font-weight: bold;
        }

        .copy {
            background: #3a3a5f;
            color: #fff;
        }

        button:hover {
            opacity: 0.85;
        }
    </style>
</head>
<body>

<div class="dashboard">
    <h2>🔑 Key Generator</h2>

    <input type="text" id="keyBox" placeholder="Your key will appear here" readonly>

    <button class="generate" onclick="generateKey()">Generate Key</button>
    <button class="copy" onclick="copyKey()">Copy Key</button>
</div>

<script>
    function generateKey() {
        const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
        let key = "";
        for (let i = 0; i < 20; i++) {
            key += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        document.getElementById("keyBox").value = key;
    }

    function copyKey() {
        const keyBox = document.getElementById("keyBox");
        keyBox.select();
        keyBox.setSelectionRange(0, 99999);
        document.execCommand("copy");
        alert("Key copied!");
    }
</script>

</body>
</html>
