Welcome to the first-real-state- wiki!
<!DOCTYPE html>
<html>
<head>
<title>Real Estate Portal</title>

<style>

body{
margin:0;
font-family:Arial;
background:url("https://images.unsplash.com/photo-1560518883-ce09059eeffa");
background-size:cover;
display:flex;
align-items:center;
justify-content:center;
height:100vh;
}

.login{
background:white;
padding:40px;
width:320px;
border-radius:10px;
text-align:center;
box-shadow:0 10px 30px rgba(0,0,0,0.3);
}

.login h2{
margin-bottom:20px;
}

input{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:5px;
}

button{
width:100%;
padding:12px;
background:#2c3e50;
color:white;
border:none;
border-radius:5px;
font-size:16px;
cursor:pointer;
}

button:hover{
background:#34495e;
}

</style>
</head>

<body>

<div class="login">

<h2>Real Estate Login</h2>

<input id="user" placeholder="Username">
<input id="pass" type="password" placeholder="Password">

<button onclick="login()">Login</button>

</div>

<script>

function login(){

let u=document.getElementById("user").value;
let p=document.getElementById("pass").value;

if(u=="admin" && p=="1234")
window.location="dashboard.html";
else
alert("Invalid Login");

}

</script>

</body>
</html>