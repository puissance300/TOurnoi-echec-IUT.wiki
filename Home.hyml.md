Welcome to the TOurnoi-echec-IUT wiki!
<!DOCTYPE html><html lang="fr">
<head >
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tournoi d’Échecs – IUT de Douala</title>

  <link rel="stylesheet" href="échec.css">
</head>
<body><header id="inscriptionHeader">
  <div class="chess">♟️</div>
  <h1>Tournoi d’Échecs – IUT de Douala</h1>
  <p>Semaine de la Jeunesse • Inscription officielle</p>
</header><div class="container" id="inscription">
  <h2>Inscription</h2>
  <form id="form">
    <input id="nom" type="text" placeholder="Nom" required>
    <input id="prenom" type="text" placeholder="Prénom" required>
    <select id="filiere" required>
      <option value="">Filière</option>
      <option>Génie Informatique</option><option>Génie Logiciel</option><option>Génie Réseaux & Télécoms</option>
      <option>Génie Civil</option><option>Génie Électrique</option><option>Génie Mécanique</option>
      <option>Maintenance Industrielle</option><option>Gestion des Entreprises</option>
      <option>Comptabilité & Finance</option><option>Marketing</option><option>Logistique & Transport</option>
    </select>
    <select id="niveau" required>
      <option value="">Niveau</option>
      <option>Niveau I</option><option>Niveau II</option><option>Licence Professionnelle</option>
    </select>
    <div class="full">
      <label><input type="radio" name="type" value="FI" required> FI</label>
      <label style="margin-left:15px"><input type="radio" name="type" value="FA"> FA</label>
    </div>
    <input class="full" id="password" type="password" placeholder="Créer un mot de passe" required>
    <button type="submit">Valider l'inscription</button>
  </form>
</div><section id="welcome">
  <div class="dialogue">
    <div class="man">🤵‍♂️♟️</div>
    <p id="msg"></p>
    <p><strong>Souhaitez-vous consulter votre classement ?</strong></p>
    <button onclick="showRankBox()">Oui</button>
    <div class="rank-box" id="rankBox">
      <input id="checkPass" type="password" placeholder="Entrez votre mot de passe">
      <button onclick="checkRank()">Valider</button>
      <div class="rank-result" id="rankResult"></div>
    </div>
  </div>
</section><script>
  let joueurs=[];

  // Création de bulles animées supplémentaires
  for(let i=0;i<15;i++){
    const b=document.createElement('div');b.className='bubble';
    b.style.left=Math.random()*100+'%';b.style.width=b.style.height=10+Math.random()*20+'px';
    b.style.animationDuration=8+Math.random()*6+'s';
    document.body.appendChild(b);
  }

  document.getElementById('form').addEventListener('submit',e=>{
    e.preventDefault();
    joueurs.push(password.value);
    inscription.style.display='none';
    inscriptionHeader.style.display='none';
    welcome.style.display='block';
    msg.textContent=`🎉 Félicitations ${prenom.value} ! Ton inscription est validée. Je suis ton guide du tournoi 😄♟️.`;
  });

  function showRankBox(){rankBox.style.display='block'}

  function checkRank(){
    const i=joueurs.indexOf(checkPass.value);
    if(i===-1){rankResult.textContent='❌ Mot de passe incorrect';rankResult.style.color='#dc2626';return}
    const r=i+1;
    let emoji='🙂';
    if(r===1) emoji='🥇👑🔥';
    else if(r===2) emoji='🥈💪';
    else if(r===3) emoji='🥉✨';
    else if(r<=10) emoji='🚀😎';
    rankResult.style.color='#16a34a';
    rankResult.textContent=`${emoji} Vous êtes ${r}ᵉ du classement provisoire !`;
  }
</script></body>
</html>