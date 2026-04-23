<!DOCTYPE html>
<html>
<head>
  <title>CEED BORGOU - Adhésion</title>
  <style>
    body { font-family: Arial; background:#f4f4f4; text-align:center; padding:20px; }
    .box { background:white; padding:20px; border-radius:10px; max-width:500px; margin:auto; }
    input, textarea { width:90%; padding:10px; margin:8px 0; }
    button { background:green; color:white; padding:12px; border:none; border-radius:5px; width:95%; }
  </style>
</head>
<body>

<div class="box">
  <h2>CEED BORGOU</h2>
  <p>Plateforme officielle d’adhésion</p>

  <input id="nom" placeholder="Nom complet">
  <input id="tel" placeholder="Téléphone">
  <input id="localite" placeholder="Localité">
  <textarea id="motivation" placeholder="Motivation"></textarea>

  <button onclick="send()">S’inscrire</button>

  <hr>

  <h3>💳 Paiement</h3>
  <p>Montant : <b>5000 FCFA</b></p>
  <p>MTN / Moov : <b>01 XX XX XX XX</b></p>
</div>

<script>
function send() {
  let nom = document.getElementById('nom').value;
  let tel = document.getElementById('tel').value;
  let localite = document.getElementById('localite').value;
  let motivation = document.getElementById('motivation').value;

  let message =
  "ADHESION CEED BORGOU%0A" +
  "Nom: " + nom + "%0A" +
  "Tel: " + tel + "%0A" +
  "Localité: " + localite + "%0A" +
  "Motivation: " + motivation;

  window.open("https://wa.me/229XXXXXXXX?text=" + message);
}
</script>

</body>
</html>
