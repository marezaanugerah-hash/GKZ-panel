<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>Admin Panel</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Admin Panel</h1>
  <button id="login-btn">Login</button>
  <script src="script.js"></script>
</body>
</html>
/* style.css */
body {
  font-family: Arial, sans-serif;
}

#login-btn {
  background-color: #4CAF50;
  color: #fff;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
// script.js
const loginBtn = document.getElementById('login-btn');

loginBtn.addEventListener('click', () => {
  // Logika login di sini
  alert('Login berhasil!');
});control+shift+m.tab
