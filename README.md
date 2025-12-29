<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Loot Clicker Ultra</title>

<style>
body {
    background: radial-gradient(circle, #222, #000);
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
}

button {
    padding: 15px 25px;
    font-size: 18px;
    cursor: pointer;
    margin: 10px;
    border-radius: 10px;
    border: none;
}

#loot {
    font-size: 28px;
    margin: 20px;
}

.common { color: #aaa; }
.rare { color: #4fc3f7; }
.epic { color: #ba68c8; }
.legendary { color: gold; text-shadow: 0 0 10px gold; }
.mythic {
    color: red;
    text-shadow: 0 0 20px red;
    animation: flash 0.3s infinite alternate;
}

@keyframes flash {
    from { transform: scale(1); }
    to { transform: scale(1.2); }
}

#stats {
    margin: 15px;
    font-size: 18px;
}

ul {
    list-style: none;
    padding: 0;
}
</style>
</head>

<body>

<h1>🎁 Loot Clicker Ultra</h1>

<div id="stats">
Coffres ouverts : <span id="opened">0</span>
</div>

<button onclick="openChest()">Ouvrir un coffre</button>
<button onclick="shareLoot()">📤 Partager</button>

<div id="loot">Clique pour ouvrir un coffre</div>

<h2>📦 Collection</h2>
<ul id="collection"></ul>

<audio id="rareSound" src="https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg"></audio>
<audio id="mythicSound" src="https://actions.google.com/sounds/v1/cartoon/metal_twang.ogg"></audio>

<script>
const items = [
    { name: "Bâton cassé", rarity: "common", chance: 70 },
    { name: "Épée en fer", rarity: "rare", chance: 20 },
    { name: "Arc magique", rarity: "epic", chance: 9 },
    { name: "Épée légendaire", rarity: "legendary", chance: 0.9 },
    { name: "Couronne MYTHIQUE", rarity: "mythic", chance: 0.1 }
];

let collection = JSON.parse(localStorage.getItem("collection")) || {};
let opened = Number(localStorage.getItem("opened")) || 0;

document.getElementById("opened").textContent = opened;
updateCollection();

function openChest() {
    opened++;
    localStorage.setItem("opened", opened);
    document.getElementById("opened").textContent = opened;

    let roll = Math.random() * 100;
    let total = 0;

    for (let item of items) {
        total += item.chance;
        if (roll <= total) {
            showLoot(item);
            collection[item.name] = (collection[item.name] || 0) + 1;
            localStorage.setItem("collection", JSON.stringify(collection));
            updateCollection();
            break;
        }
    }
}

function showLoot(item) {
    const loot = document.getElementById("loot");
    loot.className = item.rarity;
    loot.textContent = item.name.toUpperCase();

    if (item.rarity === "rare" || item.rarity === "epic") {
        document.getElementById("rareSound").play();
    }

    if (item.rarity === "legendary") {
        loot.textContent += " ✨ (1 joueur sur 100)";
        document.getElementById("rareSound").play();
    }

    if (item.rarity === "mythic") {
        loot.textContent += " 🔥🔥🔥 (1 joueur sur 1000)";
        document.getElementById("mythicSound").play();
        alert("🔥 OBJET MYTHIQUE !!! 🔥");
    }
}

function updateCollection() {
    const list = document.getElementById("collection");
    list.innerHTML = "";
    for (let item in collection) {
        let li = document.createElement("li");
        li.textContent = `${item} x${collection[item]}`;
        list.appendChild(li);
    }
}

function shareLoot() {
    const text = `🎁 J'ai ouvert ${opened} coffres sur Loot Clicker Ultra !`;
    if (navigator.share) {
        navigator.share({
            title: "Loot Clicker Ultra",
            text: text,
            url: window.location.href
        });
    } else {
        alert("Copie ce texte et partage-le :\n\n" + text);
    }
}
</script>

</body>
</html>
