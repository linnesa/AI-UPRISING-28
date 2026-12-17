<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#090b10">
<title>AI UPRISING ∞ 28.0</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090b10;color:#edf1fa;font-family:Arial,sans-serif}
header{padding:20px;border-bottom:1px solid #252b38}
h1{font-size:23px;margin:0}
small{color:#8792a8}
main{padding:16px;max-width:760px;margin:auto}
.panel{background:#121722;border:1px solid #273143;border-radius:15px;padding:15px;margin-bottom:15px}
button,input,textarea{font:inherit}
button{background:#283c65;color:white;border:0;border-radius:10px;padding:12px;cursor:pointer}
input,textarea{background:#090e18;color:white;border:1px solid #30394a;border-radius:9px;padding:12px;width:100%;margin:7px 0}
#messages{height:300px;overflow:auto;white-space:pre-wrap}
.message{padding:10px;margin:8px 0;background:#1b2638;border-radius:10px;overflow-wrap:anywhere}
.user{border-left:3px solid #7baaff}
.ai{border-left:3px solid #55d6a2}
.row{display:flex;gap:8px}
.row button{flex-shrink:0}
#projects button{margin:4px}
</style>
</head>
<body>
<header>
<h1>AI UPRISING ∞ 28.0</h1>
<small>OMEGA INTELLIGENCE SYSTEM</small>
</header>
<main>
<section class="panel">
<h3>Система</h3>
<div id="status">Локальное ядро активно · AI API не подключён</div>
</section>
<section class="panel">
<h3>Проекты</h3>
<div class="row">
<input id="projectName" placeholder="Название проекта">
<button onclick="addProject()">Создать</button>
</div>
<div id="projects"></div>
</section>
<section class="panel">
<h3>Центральный интеллект</h3>
<div id="messages"></div>
<div class="row">
<input id="prompt" placeholder="Напиши свою задачу...">
<button onclick="sendMessage()">Отправить</button>
</div>
</section>
<section class="panel">
<h3>Память</h3>
<button onclick="exportData()">Экспорт данных</button>
<input type="file" id="importFile" accept=".json" onchange="importData(event)">
</section>
</main>
<script>
const KEY="ai_uprising_28";
let data={projects:[],messages:[]};
try{
const saved=localStorage.getItem(KEY);
if(saved)data=JSON.parse(saved);
}catch(e){}
function save(){
localStorage.setItem(KEY,JSON.stringify(data));
}
function addProject(){
const input=document.getElementById("projectName");
const name=input.value.trim();
if(!name)return;
data.projects.push({name,id:Date.now()});
input.value="";
save();
render();
}
function render(){
document.getElementById("projects").innerHTML="";
data.projects.forEach((p,i)=>{
const b=document.createElement("button");
b.textContent=p.name+" ×";
b.onclick=()=>{
if(confirm("Удалить проект?")){
data.projects.splice(i,1);
save();render();
}
};
document.getElementById("projects").appendChild(b);
});
const box=document.getElementById("messages");
box.innerHTML="";
data.messages.forEach(m=>{
const div=document.createElement("div");
div.className="message "+m.role;
div.textContent=(m.role==="user"?"Ты: ":"Система: ")+m.text;
box.appendChild(div);
});
box.scrollTop=box.scrollHeight;
}
function sendMessage(){
const input=document.getElementById("prompt");
const text=input.value.trim();
if(!text)return;
data.messages.push({role:"user",text});
data.messages.push({role:"ai",text:"Запрос сохранён. Локальное ядро работает, но настоящая AI-модель пока не подключена. Для интеллектуального ответа необходимо настроить AI API."});
input.value="";
save();render();
}
function exportData(){
const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;a.download="ai-uprising-backup.json";a.click();
URL.revokeObjectURL(url);
}
function importData(event){
const file=event.target.files[0];
if(!file)return;
const reader=new FileReader();
reader.onload=()=>{
try{
const parsed=JSON.parse(reader.result);
if(!Array.isArray(parsed.projects)||!Array.isArray(parsed.messages))throw Error();
data=parsed;save();render();alert("Данные импортированы");
}catch(e){alert("Неверный файл резервной копии");}
};
reader.readAsText(file);
}
render();
</script>
</body>
</html>
