<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Jeu What If Comics</title>
<style>
  body {
    background: #121212;
    color: #fff;
    font-family: 'Arial', sans-serif;
    display: flex;
    gap: 50px;
    padding: 50px;
    justify-content: center;
  }
  .tree {
    background: #1a1a1a;
    padding: 20px;
    border-radius: 10px;
    width: 350px;
  }
  h2 {
    text-align: center;
    color: #e62429;
  }
  .choices button {
    margin: 5px 0;
    padding: 10px;
    width: 100%;
    border: none;
    border-radius: 5px;
    background: #e62429;
    color: white;
    cursor: pointer;
    font-size: 14px;
  }
  .choices button:hover {
    background: #ff3b42;
  }
</style>
</head>
<body>

<div class="tree">
  <h2>Marvel : Thanos a gagné</h2>
  <p id="marvelText">Et si Thanos avait gagné sur Terre ?</p>
  <div id="marvelChoices" class="choices"></div>
</div>

<div class="tree">
  <h2>DC : Multivers en péril</h2>
  <p id="dcText">Et si le multivers de DC s’effondrait ?</p>
  <div id="dcChoices" class="choices"></div>
</div>

<script>
// --- Arbre Marvel ---
const marvelTree = {
  0: { 
    text: "Et si Thanos avait gagné sur Terre ?", 
    choices: [
      { text: "Les héros se regroupent", next: 1 },
      { text: "L’univers s’effondre", next: 2 }
    ]
  },
  1: { 
    text: "Iron Man et Captain America forment un plan.",
    choices: [
      { text: "Appeler Doctor Strange", next: 3 },
      { text: "Chercher de nouvelles alliances", next: 4 }
    ]
  },
  2: { 
    text: "La réalité est en chaos.",
    choices: [
      { text: "Créer un refuge secret", next: 5 },
      { text: "Tenter de réparer le temps", next: 6 }
    ]
  },
  3: { text: "Doctor Strange ouvre un portail vers une autre dimension.", choices: [] },
  4: { text: "Les héros trouvent de nouveaux alliés intergalactiques.", choices: [] },
  5: { text: "Le refuge protège quelques survivants.", choices: [] },
  6: { text: "Le temps est réparé mais à un coût terrible.", choices: [] }
};

// --- Arbre DC ---
const dcTree = {
  0: { 
    text: "Et si le multivers de DC s’effondrait ?", 
    choices: [
      { text: "Superman rassemble les héros", next: 1 },
      { text: "Batman enquête sur l’origine du chaos", next: 2 }
    ]
  },
  1: { 
    text: "Wonder Woman et Flash rejoignent Superman.", 
    choices: [
      { text: "Créer une armée de héros", next: 3 },
      { text: "Tenter un voyage temporel", next: 4 }
    ]
  },
  2: { 
    text: "Batman découvre une faille interdimensionnelle.", 
    choices: [
      { text: "Utiliser la technologie de la Justice League", next: 5 },
      { text: "Chercher des artefacts anciens", next: 6 }
    ]
  },
  3: { text: "L’armée de héros stabilise certaines réalités.", choices: [] },
  4: { text: "Le voyage temporel échoue partiellement.", choices: [] },
  5: { text: "La Justice League sauve le multivers.", choices: [] },
  6: { text: "Les artefacts permettent de sceller les failles.", choices: [] }
};

// --- Fonction pour afficher un arbre ---
function renderTree(tree, textId, choicesId, nodeId=0) {
  const node = tree[nodeId];
  document.getElementById(textId).innerText = node.text;
  const choicesDiv = document.getElementById(choicesId);
  choicesDiv.innerHTML = "";
  if(node.choices.length === 0) return;
  node.choices.forEach(choice => {
    const btn = document.createElement("button");
    btn.innerText = choice.text;
    btn.onclick = () => renderTree(tree, textId, choicesId, choice.next);
    choicesDiv.appendChild(btn);
  });
}

// Initialisation
renderTree(marvelTree, "marvelText", "marvelChoices");
renderTree(dcTree, "dcText", "dcChoices");
</script>

</body>
</html>
