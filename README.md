<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tome GPS</title>

<link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<style>
body {
  margin: 0;
  background: #101820;
  color: white;
  font-family: Arial;
  text-align: center;
}

h1 { color: #35d0a0; }

#map {
  height: 65vh;
  width: 100%;
}

button {
  background: #35d0a0;
  border: 0;
  padding: 14px;
  margin: 12px;
  border-radius: 12px;
  font-size: 16px;
}

#info { padding: 12px; }
</style>
</head>

<body>

<h1>📍 Tome GPS</h1>
<div id="info">Čekám na GPS...</div>
<button onclick="startGPS()">Najít moji polohu</button>
<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
const map = L.map('map').setView([49.7, 17.1], 13);

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '© OpenStreetMap'
}).addTo(map);

let marker;

function startGPS() {
  if (!navigator.geolocation) {
    document.getElementById('info').innerText =
      'GPS není podporováno.';
    return;
  }

  navigator.geolocation.watchPosition(
    position => {
      const lat = position.coords.latitude;
      const lon = position.coords.longitude;

      document.getElementById('info').innerText =
        'Šířka: ' + lat.toFixed(6) +
        ' | Délka: ' + lon.toFixed(6);

      if (!marker) {
        marker = L.marker([lat, lon]).addTo(map);
      } else {
        marker.setLatLng([lat, lon]);
      }

      map.setView([lat, lon], 16);
    },
    error => {
      document.getElementById('info').innerText =
        'GPS chyba: ' + error.message;
    },
    { enableHighAccuracy: true }
  );
}
</script>

</body>
</html>
