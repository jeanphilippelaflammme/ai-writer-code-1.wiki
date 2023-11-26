Welcome to the ai-writer-code-1 wiki!

[Le JavaScript Object Notation (JSON) est un format de données qui permet de stocker et de transmettre des données structurées de façon similaire aux objets JavaScript ](https://www.w3schools.com/whatis/whatis_json.asp)[1](https://www.w3schools.com/whatis/whatis_json.asp). [Pour afficher des données JSON dans un tableau HTML, vous pouvez utiliser la bibliothèque JavaScript DataTables ](https://www.w3schools.com/whatis/whatis_json.asp)[2](https://stackoverflow.com/questions/19607310/display-json-in-a-new-browser-tab-page). Voici un exemple de script qui utilise DataTables pour afficher des données JSON dans un tableau HTML:

<!DOCTYPE html>

<html>
<head>

	<title>Exemple de tableau JSON </title>

	<link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.10.25/css/jquery.dataTables.min.css">

	<script type="text/javascript" src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

	<script type="text/javascript" src="https://cdn.datatables.net/1.10.25/js/jquery.dataTables.min.js"></script>

	<script type="text/javascript">$(document).ready(function() {
			$('#example').DataTable({
				data: [
					{
						"name": "John Doe",
						"age": 30,
						"city": "New York"
					},
					{
						"name": "Jane Smith",
						"age": 25,
						"city": "Los Angeles"
					},
					{
						"name": "Bob Johnson",
						"age": 40,
						"city": "Chicago"
					}
				],
				columns: [
					{ data: "name", title: "Nom" },
					{ data: "age", title: "Âge" },
					{ data: "city", title: "Ville" }
				]
			});
		});
	</script>
</head>
<body>
	<table id="example">
		<thead>
			<tr>
				<th>Nom</th>
				<th>Âge</th>
				<th>Ville</th>
			</tr>
		</thead>
	</table>
</body>
</html>

Ce script utilise la bibliothèque DataTables pour créer un tableau HTML à partir de données JSON. Le tableau est créé en utilisant la fonction DataTable() de DataTables, qui prend deux arguments: les données JSON et les colonnes du tableau. Les données JSON sont stockées dans un tableau JavaScript, et les colonnes du tableau sont définies en utilisant l’objet columns.
