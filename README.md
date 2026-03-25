# Alerte-Scolaire
Logiciel de détection des élèves en difficulté 

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Détection des élèves en difficulté</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
body {font-family: Arial; margin:0; background:#eef2f7}
header {background:#1e3a5f; color:white; padding:15px; text-align:center}
.container {padding:15px}
.card {background:white; padding:15px; margin-bottom:15px; border-radius:10px}
input, select, button {padding:10px; margin:5px 0; width:100%}
button {background:#2563eb; color:white; border:none}
table {width:100%; border-collapse:collapse}
th, td {border:1px solid #ccc; padding:8px; text-align:center}
th {background:#2563eb; color:white}
.red {background:#f8d7da}
.yellow {background:#fff3cd}
.green {background:#d4edda}
</style>

</head>
<body>

<header>
<h2>Outil de détection des élèves en difficulté</h2>
</header>

<div class="container">

<div class="card">
<h3>Classe et Matière</h3>
<select id="classeSelect" onchange="afficher()"></select>
<select id="classeSelect" onchange="afficher()">
<option>6e1</option>
<option>6e2</option>
<option>6e3</option>
<option>6e4</option>
<option>6e5</option>
<option>6e6</option>
<option>5e1</option>
<option>5e2</option>
<option>5e3</option>
<option>5e4</option>
<option>5e5</option>
<option>5e6</option>
<option>4e1</option>
<option>4e2</option>
<option>4e3</option>
<option>4e4</option>
<option>4e5</option>
<option>4e6</option>
<option>3e1</option>
<option>3e2</option>
<option>3e3</option>
<option>3e4</option>
<option>3e5</option>
<option>3e6</option>
<option>3e7</option>
<option>3e8</option>
<option>2ndeA1</option>
<option>2ndeA2</option>
<option>2ndeC1</option>
<option>2ndeC2</option>
<option>2ndeC3</option>
<option>2ndeC4</option>
<option>2ndeC5</option>
<option>1èreA</option>
<option>1èreC</option>
<option>1èreD1</option>
<option>1èreD2</option>
<option>1èreD3</option>
<option>1èreD4</option>
<option>1èreD5</option>
<option>TleA</option>
<option>TleC</option>
<option>TleD1</option>
<option>TleD2</option>
<option>TleD3</option>
<option>TleD4</option>
<option>TleD5</option>
</select>
<h4>Classe et Matière</h4>
<select id="classeSelect" onchange="afficher()"></select>
<select id="matiereSelect" onchange="afficher()">
<option>Mathématiques</option>
<option>Français</option>
<option>Anglais</option>
<option>Philosophie</option>
<option>Physique Chimie</option>
<option>SVT</option>
<option>Histoire/Géographie </option>
<option>Allemand/Espagnol</option>
</select>
</div>

<div class="card">
<h4>Ajouter Élève</h4>
<input type="text" id="nom" placeholder="Nom">
<select id="classeAjout"></select>
<button onclick="ajouterEleve()">Ajouter</button>
</div>

<div class="card">
<h3>Saisie (Professeur)</h3>
<select id="eleveSelect"></select>
<input type="number" id="note" placeholder="Note /20">
<select id="presence">
<option value="present">Présent</option>
<option value="absent">Absent</option>
</select>
<button onclick="ajouterDonnees()">Valider</button>
</div>

<div class="card">
<h3>Statistiques</h3>
<p id="stats"></p>
</div>

<div class="card">
<h3>Tableau</h3>
<table>
<thead>
<tr>
<th>Nom</th>
<th>Moyenne</th>
<th>Absences</th>
<th>Statut</th>
</tr>
</thead>
<tbody id="table"></tbody>
</table>
</div>

<div class="card">
<button onclick="genererPDF()">📄 Générer PDF</button>
</div>

</div>

<script>
let classes = ['6e1','TleD5'];
let eleves = [];

function init(){
  let cs = document.getElementById('classeSelect');
  let ca = document.getElementById('classeAjout');

  classes.forEach(c=>{
    cs.innerHTML += `<option>${c}</option>`;
    ca.innerHTML += `<option>${c}</option>`;
  });
}

function ajouterEleve(){
  let nom = document.getElementById('nom').value;
  let classe = document.getElementById('classeAjout').value;

  if(!nom){alert('Nom requis'); return;}

  eleves.push({nom, classe, notes:[], absences:0});
  document.getElementById('nom').value='';
  afficher();
}

function ajouterDonnees(){
  let classe = document.getElementById('classeSelect').value;
  let index = document.getElementById('eleveSelect').value;
  let liste = eleves.filter(e=>e.classe===classe);
  let e = liste[index];

  let note = document.getElementById('note').value;
  let presence = document.getElementById('presence').value;

  if(note !== '') e.notes.push(parseFloat(note));
  if(presence === 'absent') e.absences++;

  document.getElementById('note').value='';
  afficher();
}

function moyenne(notes){
  if(notes.length === 0) return null;
  return notes.reduce((a,b)=>a+b,0)/notes.length;
}

function afficher(){
  let classe = document.getElementById('classeSelect').value;
  let matiere = document.getElementById('matiereSelect').value;

  let table = document.getElementById('table');
  let stats = document.getElementById('stats');
  let select = document.getElementById('eleveSelect');

  let liste = eleves.filter(e=>e.classe===classe);

  select.innerHTML = liste.map((e,i)=>`<option value="${i}">${e.nom}</option>`).join('');

  let total=0, count=0, faibles=0;

  table.innerHTML='';

  liste.forEach(e=>{
    let moy = moyenne(e.notes);
    let stat = 'Non évalué';

    if(moy !== null){
      total += moy;
      count++;

      if(moy < 10){
        stat = 'Danger';
        envoyerAlerte(e, classe);
      }
      else if(moy < 12) stat = 'Moyen';
      else stat = 'Bon';
    }

    table.innerHTML += `
    <tr>
      <td>${e.nom}</td>
      <td>${moy === null ? '-' : moy.toFixed(2)}</td>
      <td>${e.absences}</td>
      <td>${stat}</td>
    </tr>`;
  });

  let moyenneClasse = count ? (total/count).toFixed(2) : 0;

  stats.innerHTML = `
  Classe : ${classe} <br>
  Matière : ${matiere} <br>
  Moyenne : ${moyenneClasse}
  `;
}

function envoyerAlerte(eleve, classe){
  console.log(`ALERTE envoyée : ${eleve.nom} (${classe})`);
}

function genererPDF(){
  const { jsPDF } = window.jspdf;
  let doc = new jsPDF();

  doc.text(\"Rapport SmartClasse\", 10, 10);

  doc.save(\"rapport.pdf\");
}

init();
afficher();
</script>

</body>
</html>
