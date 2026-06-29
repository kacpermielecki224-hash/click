<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>Licznik</title>
</head>
<body>

<h1>Licznik kliknięć</h1>

<p>Liczba kliknięć: <span id="licznik">0</span></p>

<button onclick="dodaj()">Kliknij mnie</button>
<button onclick="resetuj()">Reset</button>

<script>
let liczba = localStorage.getItem("licznik");

if (liczba === null) {
    liczba = 0;
}

document.getElementById("licznik").textContent = liczba;

function dodaj() {
    liczba++;
    document.getElementById("licznik").textContent = liczba;
    localStorage.setItem("licznik", liczba);
}

function resetuj() {
    liczba = 0;
    document.getElementById("licznik").textContent = liczba;
    localStorage.setItem("licznik", liczba);
}
</script>

</body>
</html>
