<html lang="es">
	<head>
		<title>Mi espacio web</title>
		<meta charset="UTF-8">
		<meta name="author" content="Jordi">
		<meta name="description" content="Mi espacio web">
        <meta name="keywords" content="Bienvenidos, formulario, sobre mi">
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<link rel="shortcut icon" type="image/x-icon" href="../../IMAGENES/ICON/my_logo_b.ico">
		<link rel="stylesheet" type="text/css" media="all" href="../../miespacioweb/CSS3/indexstyle.css">
	</head>
	
	<body>
		<header>
			<img class="header" src="../../IMAGENES/LOGOS/web.png" alt="Mi Logo">
			<h1>Mi espacio web</h1>
		</header>

		<div style="overflow:auto">
			<div class="left">
				<article class="nav">
					<h2>Bienvenidos</h2>
					<p>
					Esta es mi Web donde podrán encontran información sobre mi.
					Espero que les sirva de utilidad y si hay algo que es de su interés o duda pueden contactar y daré respuesta lo más breve 
					posible. Saludos y gracias por su visita.
					</p>
				</article>
				<nav>	
					<a href="../../miespacioweb/HTML5/mcv.html" target="_blank">Curriculum</a>
					<a href="mailto:jmt9671@gmail.com">E-Mail</a>
					<a href="https://www.facebook.com/" target="_blank">Facebook</a>
					<a href="https://www.linkedin.com/" target="_blank">Linkedin</a>
					<a href="https://twitter.com/" target="_blank">Twiter</a>
				</nav>
			</div>
			
			<section>
				<h2>Formulario</h2>
				<form method="post" action="../../PHP/form.php">
					<fieldset>
						<label for="nombre">Nombre:</label>
						<input id="nombre" name="nombre" placeholder="Nombre completo">
						<label for="email">Email:</label>
						<input id="email" name="email" type="email" placeholder="ejemplo@email.com">
						¿Cómo me conociste?:
						<select class="select" id="conocio" name="conocio">
						<option value="amigo">Un amigo</option>
						<option value="blog">Un Blog</option>
						<option value="buscador">Un buscador</option>
						<option value="otros">Otros</option>
						</select>
						   <label for="mensaje">Mensaje:</label>
						   <textarea id="mensaje" name="mensaje" placeholder="Escribe tu mensaje"></textarea>
						   <input id="submit" name="submit" type="submit" value="Enviar">
						   <input id="reset" name="reset" type="reset" value="Restablecer">
					</fieldset>	
				</form>
			</section>
				
			<article>
				<h2><img class="article" src="../../IMAGENES/LOGOS/my_logo.png" alt="Mi Logo"></h2>
			</article>
				
			<aside>
				<h2>Sobre mi</h2>
				<p>
				Me llamo Jordi y nací en el año 1971. Soy una persona de caracter un poco timida en la vida social. 
				En la vida laboral soy muy organizado y se trabajar en equipo. Mis aficiones son la música, los deportes, la 
				tecnología y la informática.
				</p>
			</aside>
		</div>
		
		<footer>
			<div id="counter">
			<div id="sfcbqaeld443cs9gb46qnrxcxn8qj8tjp31"></div>
			<script src="https://counter1.stat.ovh/private/counter.js?c=bqaeld443cs9gb46qnrxcxn8qj8tjp31&down=async" async></script>
			<br><a href="https://www.contadorvisitasgratis.com"></a><noscript><a href="https://www.contadorvisitasgratis.com" title="contador de visitas para web"><img src="https://counter1.stat.ovh/private/contadorvisitasgratis.php?c=bqaeld443cs9gb46qnrxcxn8qj8tjp31" title="contador de visitas para web" alt="contador de visitas para web"></a></noscript>
			</div>
			&copy; 2023 Mi espacio web
		</footer>
	</body>
</html>
