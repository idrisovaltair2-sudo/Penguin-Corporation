<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Penguin Corp</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{
  --black:#0b0b0b;
  --gold:#d4af37;
  --white:#f5f5f5;
  --red:#ff0000;
}
*{box-sizing:border-box;font-family:'Cinzel', serif;}
body{margin:0;background:var(--black);color:var(--white);overflow-x:hidden;}
section{padding:80px 20px;max-width:1100px;margin:auto;position:relative;}
h1,h2{text-align:center;color:var(--gold);letter-spacing:2px;}
p{text-align:center;line-height:1.6;max-width:800px;margin:20px auto;}
.list{display:grid;gap:20px;max-width:900px;margin:40px auto;}
.item{position:relative;border:1px solid var(--gold);padding:20px;overflow:hidden;background:#111;border-radius:12px;transition:0.3s;}
.item:hover{box-shadow:0 0 30px var(--gold);}
.item::after{content:"";position:absolute;top:0;left:-60%;width:60%;height:100%;background:linear-gradient(120deg,transparent,rgba(255,215,120,.15),transparent);animation:shineItem 10s infinite;}
@keyframes shineItem{0%{left:-60%}70%{left:160%}100%{left:160%;}}
input,textarea,button{padding:10px;margin:5px;background:#111;color:var(--white);border:1px solid var(--gold);}
textarea{min-height:80px;}
button{cursor:pointer;}
.small{font-size:14px;opacity:.8;text-align:center;}
.admin{border-top:1px solid var(--gold);margin-top:60px;padding-top:40px;}
.hidden{display:none;}
.controls{display:flex;gap:8px;justify-content:flex-end;}
.del{border-color:#aa3333;color:#ffcccc;}
.news-img{max-width:100%;border:1px solid var(--gold);margin-top:10px;}

/* ===== HERO ===== */
.hero{height:450px;display:flex;justify-content:center;align-items:center;background:radial-gradient(circle at top,#1a1a1a,#000);position:relative;margin-bottom:60px;perspective:800px;}
.card{position:relative;width:340px;height:200px;background:#000;border:2px solid var(--gold);border-radius:14px;box-shadow:0 0 50px rgba(212,175,55,.25);text-align:center;overflow:hidden;padding-top:20px;transition:transform 0.5s;}
.card:hover{transform:translateY(-10px) scale(1.02);box-shadow:0 0 60px var(--gold);}
.card::after{content:"";position:absolute;top:-50%;left:-30%;width:40%;height:200%;background:linear-gradient(120deg,transparent,rgba(255,215,120,.35),transparent);animation:shine 6s infinite;}
@keyframes shine{0%{left:-40%}50%{left:120%}100%{left:120%;}}
.shirt{width:200px;height:50px;margin:0 auto;background:#fff;border-bottom:2px solid #ccc;border-radius:4px;position:relative;overflow:hidden;}
.shirt::after{content:"";position:absolute;top:0;left:-50%;width:50%;height:100%;background:linear-gradient(120deg,transparent,rgba(255,255,255,0.4),transparent);animation:shineShirt 3s infinite;}
@keyframes shineShirt{0%{left:-50%}50%{left:120%}100%{left:120%;}}
.tie{width:40px;height:110px;margin:0 auto;background:linear-gradient(#ff0000,#900000);clip-path:polygon(50% 0%,75% 15%,50% 100%,25% 15%);animation:tieMove 2s infinite alternate;}
@keyframes tieMove{0%{transform:rotate(-2deg)}100%{transform:rotate(2deg);}}
.welcome{color:var(--gold);margin-top:12px;font-size:20px;letter-spacing:1px;font-weight:700;}

/* ===== SIDE PATTERNS ===== */
.side-pattern{position:fixed;top:0;height:100vh;width:50px;background:repeating-linear-gradient(var(--gold),var(--gold) 2px,transparent 2px,transparent 6px);z-index:0;animation:patternGlow 3s infinite alternate;}
.side-pattern.left{left:0;}
.side-pattern.right{right:0;}
@keyframes patternGlow{0%{opacity:0.6}100%{opacity:1;}}
</style>
</head>
<body>
<div class="side-pattern left"></div>
<div class="side-pattern right"></div>

<div class="hero">
  <div class="card">
    <div class="shirt"></div>
    <div class="tie"></div>
    <h1>Penguin Corp</h1>
    <div class="welcome">Welcome</div>
  </div>
</div>
<section>
<h2>О корпорации</h2>
<p>
Мы — корпорация, которой можно и нужно доверять.<br><br>
Мы не играем в игрушки. Мы даём людям право на творчество и свободу.<br><br>
Мы отличаемся от других кланов:<br><b>Свободой. Уважением. Репутацией.</b>
</p>
</section>

<section>
<h2>Кодекс корпорации</h2>
<div class="list">
  <div class="item">1. За корпорацию стоять до конца. Отступления нет.</div>
  <div class="item">2. Иерархия — закон. Старших уважают по праву.</div>
  <div class="item">3. Законы сервера соблюдаются. Репутация важнее выгоды.</div>
  <div class="item">4. Приказы руководства исполняются без обсуждений.</div>
  <div class="item">5. Есть идея — действуй. Пассивность здесь не уважают.</div>
  <div class="item">6. Союзные кланы неприкосновенны. Конфликты запрещены.</div>
  <div class="item">7. Играй с удовольствием и честью.</div>
</div>
</section>

<section>
<h2>Состав</h2>
<div id="members" class="list"></div>
</section>

<section>
<h2>Отзывы</h2>
<div class="list">
  <input id="reviewAuthor" placeholder="Ник">
  <textarea id="reviewText" placeholder="Отзыв"></textarea>
  <button onclick="addReview()">Оставить отзыв</button>
</div>
<div id="reviews" class="list"></div>
</section>

<section>
<h2>Новости</h2>
<div id="news" class="list"></div>
</section>

<section>
<h2>Контакты</h2>
<div id="contacts" class="list"></div>
</section>

<section>
<h2>Где нас найти</h2>
<div class="list">
  <div class="item"><b>Сервер:</b> ArtMine.me</div>
  <div class="item"><b>Режим:</b> Дюп</div>
  <div class="item"><b>Варп:</b> pintown</div>
  <div class="item"><b>Тэг клана:</b> PINGUIN_CORP</div>
</div>
</section>

<section class="admin">
<h2>Админ-панель</h2>
<input type="password" id="pass" placeholder="Пароль">
<button onclick="login()">Войти</button>
<div id="panel" class="hidden">
<h3>Состав</h3>
<input id="role" placeholder="Роль">
<input id="nick" placeholder="Ник">
<button onclick="addMember()">Добавить</button>

<h3>Контакты</h3>
<input id="contact" placeholder="Контакт / информация">
<button onclick="addContact()">Добавить</button>

<h3>Новости</h3>
<input id="newsTitle" placeholder="Заголовок">
<textarea id="newsText" placeholder="Текст новости"></textarea>
<input type="file" id="newsImage" accept="image/*">
<button onclick="addNews()">Опубликовать</button>
</div>
</section>

<script>
const PASSWORD="BaymaxTheBest";
let isAdmin=false;

let members=JSON.parse(localStorage.getItem("members"))||[
"Baymax — Главный директор",
"KARIUS131 — Зам главного директора",
"Arkisss — Директор развлекательных и информационных сфер",
"Radion6774 — Главный бригадир",
"Mrviruuusi — Глава армии"
];
let contacts=JSON.parse(localStorage.getItem("contacts"))||["Telegram: @PingCraftGo"];
let reviews=JSON.parse(localStorage.getItem("reviews"))||[];
let news=JSON.parse(localStorage.getItem("news"))||[];

function render(){
membersBox();contactsBox();reviewsBox();newsBox();persist();
}
function membersBox(){document.getElementById("members").innerHTML=members.map((m,i)=>item(m,i,"member")).join("");}
function contactsBox(){document.getElementById("contacts").innerHTML=contacts.map((c,i)=>item(c,i,"contact")).join("");}
function reviewsBox(){document.getElementById("reviews").innerHTML=reviews.map((r,i)=><div class="item"><b>${r.author}</b><br>${r.text}${isAdmin?<div class="controls"><button class="del" onclick="delReview(${i})">Удалить</button></div>:""}</div>).join("");}
function newsBox(){document.getElementById("news").innerHTML=news.map((n,i)=><div class="item"><h3 style="margin:0;color:var(--gold)">${n.title}</h3><p style="text-align:left">${n.text}</p>${n.img?<img class="news-img" src="${n.img}">:''}${isAdmin?<div class="controls"><button class="del" onclick="delNews(${i})">Удалить</button></div>:''}</div>).join("");}
function item(text,i,type){return <div class="item">${text}${isAdmin?<div class="controls"><button class="del" onclick="delItem(${i},'${type}')">Удалить</button></div>:""}</div>;}
function login(){if(pass.value===PASSWORD){isAdmin=true;panel.classList.remove("hidden");render();}else alert("Неверный пароль");}
function addMember(){members.push(${nick.value} — ${role.value});render();}
function addContact(){contacts.push(contact.value);render();}
function addReview(){if(!reviewAuthor.value||!reviewText.value)return;reviews.push({author:reviewAuthor.value,text:reviewText.value});reviewAuthor.value="";reviewText.value="";render();}
function addNews(){const file=newsImage.files[0];if(file){const r=new FileReader();r.onload=()=>{news.unshift({title:newsTitle.value,text:newsText.value,img:r.result});render();};r.readAsDataURL(file);}else{news.unshift({title:newsTitle.value,text:newsText.value,img:null});render();}newsTitle.value="";newsText.value="";newsImage.value="";}
function delItem(i,t){if(t==="member")members.splice(i,1);if(t==="contact")contacts.splice(i,1);render();}
function delReview(i){reviews.splice(i,1);render();}
function delNews(i){news.splice(i,1);render();}
function persist(){localStorage.setItem("members",JSON.stringify(members));localStorage.setItem("contacts",JSON.stringify(contacts));localStorage.setItem("reviews",JSON.stringify(reviews));localStorage.setItem("news",JSON.stringify(news));}

render();
</script>
</body>
</html>
