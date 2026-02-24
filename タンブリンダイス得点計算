<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>タンブリンダイス 得点管理Pro</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
body { font-family:sans-serif; text-align:center; margin:20px; }
button { padding:8px 12px; margin:5px; border:none; border-radius:6px; }
input { padding:6px; margin:5px; }
.colorBtn { color:#fff; }
.red{background:#e74c3c;}
.blue{background:#3498db;}
.yellow{background:#f1c40f; color:#000;}
.green{background:#2ecc71;}
.rank1{background:#ffd700;}
.rank2{background:#c0c0c0;}
.rank3{background:#cd7f32;}
table{margin:auto;border-collapse:collapse;}
td,th{border:1px solid #ccc;padding:6px 10px;}
</style>
</head>
<body>

<h2>タンブリンダイス 得点管理Pro</h2>

<h3>プレイヤー追加</h3>
<input id="newPlayer" placeholder="名前">
<button onclick="addPlayer()">追加</button>

<h3 id="roundDisplay">ラウンド: 1</h3>

<div id="playerButtons"></div>

<h3>色選択</h3>
<button class="colorBtn red" onclick="selectColor('red')">赤</button>
<button class="colorBtn blue" onclick="selectColor('blue')">青</button>
<button class="colorBtn yellow" onclick="selectColor('yellow')">黄</button>
<button class="colorBtn green" onclick="selectColor('green')">緑</button>

<h3>位置</h3>
<select id="position">
<option value="0">1</option>
<option value="1">2</option>
<option value="2">3</option>
<option value="3">4</option>
<option value="4">5</option>
<option value="5">6</option>
</select>

<br>
<button onclick="addScore()">得点追加</button>
<button onclick="nextRound()">次ラウンド</button>
<button onclick="resetGame()">リセット</button>
<button onclick="exportCSV()">CSV出力</button>

<h3>順位</h3>
<table id="ranking"></table>

<h3>得点推移</h3>
<canvas id="chart"></canvas>

<script>
let players = JSON.parse(localStorage.getItem("players")) || [];
let scores = JSON.parse(localStorage.getItem("scores")) || {};
let history = JSON.parse(localStorage.getItem("history")) || {};
let round = parseInt(localStorage.getItem("round")) || 1;
let selectedPlayer = null;
let selectedColor = null;

const scoreTable = {
red:[1,2,3,4,5,6],
blue:[2,3,4,5,6,7],
yellow:[3,4,5,6,7,8],
green:[4,5,6,7,8,9]
};

function save(){
localStorage.setItem("players",JSON.stringify(players));
localStorage.setItem("scores",JSON.stringify(scores));
localStorage.setItem("history",JSON.stringify(history));
localStorage.setItem("round",round);
}

function addPlayer(){
let name=document.getElementById("newPlayer").value;
if(!name) return;
players.push(name);
scores[name]=0;
history[name]=[];
save();
renderPlayers();
updateRanking();
}

function renderPlayers(){
let area=document.getElementById("playerButtons");
area.innerHTML="";
players.forEach(p=>{
let btn=document.createElement("button");
btn.innerText=p;
btn.onclick=()=>selectedPlayer=p;
area.appendChild(btn);
});
}

function selectColor(color){ selectedColor=color; }

function addScore(){
if(!selectedPlayer||!selectedColor) return;
let pos=document.getElementById("position").value;
let point=scoreTable[selectedColor][pos];
scores[selectedPlayer]+=point;
history[selectedPlayer].push(scores[selectedPlayer]);
save();
updateRanking();
updateChart();
}

function nextRound(){
round++;
document.getElementById("roundDisplay").innerText="ラウンド: "+round;
save();
}

function updateRanking(){
let table=document.getElementById("ranking");
table.innerHTML="<tr><th>順位</th><th>名前</th><th>得点</th></tr>";
let sorted=Object.entries(scores).sort((a,b)=>b[1]-a[1]);
sorted.forEach((p,i)=>{
let row=table.insertRow();
if(i==0)row.classList.add("rank1");
if(i==1)row.classList.add("rank2");
if(i==2)row.classList.add("rank3");
row.insertCell(0).innerText=i+1;
row.insertCell(1).innerText=p[0];
row.insertCell(2).innerText=p[1];
});
}

let chart;
function updateChart(){
let labels=[];
for(let i=1;i<=round;i++)labels.push(i);
let datasets=players.map(p=>({
label:p,
data:history[p],
fill:false
}));
if(chart)chart.destroy();
chart=new Chart(document.getElementById("chart"),{
type:'line',
data:{labels:labels,datasets:datasets}
});
}

function resetGame(){
if(!confirm("本当にリセットしますか？"))return;
localStorage.clear();
location.reload();
}

function exportCSV(){
let csv="名前,得点\n";
players.forEach(p=>{
csv+=p+","+scores[p]+"\n";
});
let blob=new Blob([csv],{type:"text/csv"});
let url=URL.createObjectURL(blob);
let a=document.createElement("a");
a.href=url;
a.download="tumble_score.csv";
a.click();
}

document.getElementById("roundDisplay").innerText="ラウンド: "+round;
renderPlayers();
updateRanking();
updateChart();
</script>

</body>
</html>
