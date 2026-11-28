
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>YOUS CD - Admin Panel</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;
  background:#090711;
  color:white;
  font-family:Arial,sans-serif;
}
header{
  background:#171025;
  padding:22px;
  border-bottom:2px solid #873cff;
}
h1{color:#a76aff;margin:0}
header p{color:#aaa;margin-bottom:0}
main{padding:18px;max-width:850px;margin:auto}
.card{
  background:#191326;
  border:1px solid #492675;
  border-radius:12px;
  padding:17px;
  margin-bottom:15px;
}
h2{color:#bd8aff;font-size:19px}
.stat{
  font-size:28px;
  font-weight:bold;
  color:#b47aff;
}
button{
  background:#7836d9;
  color:white;
  border:0;
  padding:12px 16px;
  border-radius:8px;
  margin:5px 3px;
  cursor:pointer;
}
button:hover{background:#985cff}
footer{
  text-align:center;
  color:#777;
  padding:25px;
}
</style>
</head>
<body>

<header>
  <h1>💜 YOUS CD</h1>
  <p>CREATIVE DESTRUCTION - ADMIN PANEL</p>
</header>

<main>
  <div class="card">
    <h2>🎮 Tableau de bord</h2>
    <p>Bienvenue dans l'administration YOUS CD.</p>
    <p>Statut : Prototype</p>
  </div>

  <div class="card">
    <h2>👥 Gestion des joueurs</h2>
    <div class="stat">0</div>
    <p>Joueurs connectés (démonstration)</p>
  </div>

  <div class="card">
    <h2>🎯 Modes de jeu</h2>
    <button onclick="mode('Solo')">Solo</button>
    <button onclick="mode('Duo')">Duo</button>
    <button onclick="mode('Squad')">Squad</button>
    <p id="mode">Mode sélectionné : Aucun</p>
  </div>

  <div class="card">
    <h2>⚙️ Performances</h2>
    <p>Objectif : 120 FPS</p>
    <p>Qualité graphique : ULTRA</p>
    <p>Statut : À développer</p>
  </div>

  <div class="card">
    <h2>🏆 Tournois YOUS</h2>
    <p>Gestion des compétitions à venir.</p>
  </div>

  <div class="card">
    <h2>🛡️ Administration</h2>
    <p>Gestion des permissions et bannissements à développer.</p>
  </div>
</main>

<footer>
  YOUS CD SERVER © 2026
</footer>

<script>
function mode(name){
  document.getElementById("mode").textContent =
  "Mode sélectionné : " + name;
}
</script>

</body>
</html>
