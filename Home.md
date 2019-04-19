<!DOCTYPE html>
<html lang="es">
<meta charset="utf-8">
<head>
	
	<title>Comprension & Exposicion</title>

<link rel="stylesheet" type="text/css" href="css/import.css">
<script src="js/i.js"></script>
<script src="https://code.jquery.com/jquery-3.4.0.min.js"></script>

<script>
var peticionHTTP;

function inicializar_XHR() {
	// body... 
	if (window.XMLHttpRequest)
		peticionHTTP = new XMLHttpRequest();
	else peticionHTTP = new ActiveXObject("Microsoft.XMLHTTP");
}

	function realizarPeticion(url, metodo, funcion) {
		// Definir una funcion de cómo actuar:
		peticionHTTP.onreadystatechange = funcion;
		// Realizar peticion:
		peticionHTTP.open(metodo, url, true)
		peticionHTTP.send(null)
	}

	function descargarArchivo() {
		inicializar_XHR();
		realizarPeticion('texto.html', 'GET', funcActuadora)
	}

	function funcActuadora(){
		if (peticionHTTP.readyState == 4)
			if (peticionHTTP.status == 200)
				document.write(peticionHTTP.responseText );
	}
	


</script>

</head>
<body>

<header>
	<h1>Comprension & Exposicion</h1>
</header>


<div class="p-menu">
<nav class="menu">
	<ul>
		<li><a href="texto.html">Texto</a></li>
		<li><a href="#">Prueba 2</a></li>
		<li><a href="#">Prueba 3</a></li>
		<li><a href="#">Prueba 4</a></li>
	</ul>
</nav>
</div>

<input type="button" value="BOTOOOON :D" onclick="descargarArchivo()">
</body>
</html>