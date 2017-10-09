# Navigation

Sur cette page vous apprendrez comment intégrer la barre de navigation incluse dans easy.css à votre page web.

1. Vérifiez tout d'abord que la construction de votre page respecte ce schéma là : 
```html
<!DOCTYPE html> <!-- on déclare le type de document -->
<html>
<head>
	<title>easy.css - modules</title> <!-- titre de votre page -->
	<link rel="stylesheet" href="easy.css"> <!-- on relie easy.css à votre page web -->
	<meta charset="UTF-8"> <!-- on encode la page web en UTF-8 pour éviter les erreurs d'encodage -->
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script> <!-- on connecte la page à la librairie Javascript jQuery, hébergée en ligne, chez Google (pour notre barre de navigation -->
	<script>
		function myFunction() {
    			var x = document.getElementById("links");
    			var y = document.getElementById("resp"); 
    			if (x.style.display === "none") {
    			    x.style.display = "block";   
    			} else {
        		x.style.display = "none";
    			}
		} 
	</script>
</head>
<body>
	<!-- Votre contenu ici -->
</body>
</html>

```
2. Ensuite, ajouter ces lignes de code, qui feront apparaître la barre de navigation
```html
	<nav>
		<ul class="nav-left">
			<li>Page d'exemple</li>
		</ul>
		<ul class="nav-right" id="links">
			<li><a href="#">Accueil</a></li>
			<li><a href="#">Ma première page</a></li>
			<li><a href="#">Ma seconde page</a></li>
		</ul>
                <!-- pour la partie responsive du css, càd, qui s'adapte à la taille de d'écran -->
		<ul class="resp" id="resp"> 
		<li class="pull" onclick="myFunction()">☰</li>
		</ul>
	</nav>

```
3. Vous pouvez à présent la personnaliser à votre convenance, en changeant le nom des pages ! 