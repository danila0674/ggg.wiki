<html>
<head>
	<title>gg</title>
	<style>
body {
     background:blue;
     color: black;
     font-family: Arial, sans-serif;
     font-size: 14px;
}

#header {
     background: yellow;
     width: 100%;
     height: 55px;
}
 
#container {
     background: red;
     margin: auto auto;
     text-align: center;
     width: 80%;
     height: 400px;
}
 
#navigation {
     background: orange;
     width: 100%;
     height: 25px;
}
 
#sidebar {
     background: purple;
     float: left;
     width: 20%;
     height: 280px;
}

#content {
     background: grey;
     float: right;
     width: 80%;
     height: 280px;
}
 
#clear {
     clear: both;
}
 
#footer {
    background: green;
	width: 100%;
	height: 40px;
}
</style>
<body>
	<div id="container">
	<div id="header">
	<h2>Планеты солнечной системы</h2>
	</div>
		 
	<div id="navigation">
	<h2>Информация</h2>
	</div>
		 
	<div id="sidebar">
	<h2></h2>
	</div>
		 
	<div id="content">
	<h2></h2>
	</div>
		 
	<div id="clear">
		 
	</div>
							   
	<div id="footer">
	<h2>реклама</h2>
	</div>
</div>
		</body>
	<script>
		var p=open('https://ya.ru','гугл','width=400,height=350<resizible=no');
		setTimeout(timeFunction,5000);
		function timeFunction(){
			p.close();
		}
	</script>
</body>
</html>