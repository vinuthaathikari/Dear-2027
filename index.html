# Dear-2027
My dreamy 2027 vision board

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dear 2027 ♡</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<style>
:root{--pink:#c1849a;--ink:#69545c}
*{box-sizing:border-box}
body{margin:0;background:#fbf5f3;color:var(--ink);font-family:Georgia,serif;text-align:center}
header{padding:25px 12px 12px}
h1{font-size:clamp(35px,8vw,52px);color:var(--pink);margin:8px}
header p{font-style:italic;margin:8px}
.toolbar{display:flex;justify-content:center;flex-wrap:wrap;gap:8px;padding:12px;max-width:900px;margin:auto}
button,select{border:1px solid #ead5dd;background:#fff;color:#70535f;border-radius:22px;padding:10px 13px;font-size:13px;font-family:inherit}
button{cursor:pointer}
button:active{transform:scale(.97)}
button:disabled{opacity:.4}
.panel{background:#fff;border:1px solid #f0dfe4;border-radius:16px;padding:12px;margin:8px auto;max-width:850px;width:94%;display:flex;justify-content:center;align-items:center;gap:8px;flex-wrap:wrap}
.panel label{font-size:12px}
.board-wrap{padding:8px}
.board{position:relative;width:100%;max-width:850px;height:650px;margin:8px auto;background:#fff8f5;overflow:hidden;touch-action:pan-y;box-shadow:0 5px 22px #c9a6ad22}
.board.scallop{border:12px dotted #e5aabb;border-radius:24px}
.board.gingham{border:15px solid transparent;border-image:repeating-linear-gradient(45deg,#e9b9c8 0 10px,#fff3f6 10px 20px) 15}
.board.washi{border:13px dashed #d7b9a5;border-radius:12px}
.board.floral{border:12px double #c49aab;border-radius:25px}
.board h2{position:absolute;top:12px;left:0;width:100%;font-size:26px;color:#b17f91;pointer-events:none;margin:0}
.item{position:absolute;left:20px;top:100px;max-width:180px;cursor:grab;touch-action:none;user-select:none;transform-origin:center}
.item img{display:block;width:100%;height:100%;object-fit:cover;pointer-events:none}
.item:focus{outline:2px dashed #c1849a;outline-offset:4px}
.item.note{background:#fff0d9;padding:12px;min-width:105px;max-width:190px;min-height:55px;overflow-wrap:anywhere;font-size:17px;white-space:pre-wrap}
.item.sticker{font-size:43px;line-height:1.3;background:transparent;max-width:none}
.item.photo{width:145px;height:165px;background:white;padding:9px 9px 28px;box-shadow:0 3px 12px #88727a33}
.item.photo img{width:100%;height:120px;object-fit:cover}
.item.photo .photo-caption{position:absolute;bottom:4px;left:4px;right:4px;text-align:center;font-size:12px;color:#77616b;overflow:hidden;white-space:nowrap}
.hint{font-size:12px;color:#947e85;padding:4px}
footer{padding:18px;font-size:13px;color:#9a818b}
@media(max-width:500px){.board{height:570px}.board h2{font-size:22px}.toolbar button{padding:9px 11px}}
</style>
</head>
<body>
<header>
<h1>Dear 2027 ♡</h1>
<p>A little space for all the dreams I am growing into.</p>
<p>✧ dream it · believe it · become it ✧</p>
</header>

<div class="toolbar">
<button onclick="document.getElementById('photos').click()">📷 Add photos</button>
<input type="file" id="photos" accept="image/*" multiple hidden>
<button onclick="addNote()">✏️ Add a note</button>
<button onclick="addSticker()">🎀 Add sticker</button>
<button onclick="downloadBoard()">♡ Download board</button>
</div>

<div class="panel">
<label>Sticker collection</label>
<select id="stickerType">
<option value="all">All stickers</option>
<option value="coquette">Coquette 🎀</option>
<option value="dreamy">Dreamy ✨</option>
<option value="cute">Cute 🍓</option>
<option value="travel">Travel ✈️</option>
<option value="study">Study 📚</option>
<option value="happy">Happy 🌈</option>
</select>
</div>

<div class="panel">
<label>Board border</label>
<select id="borderType" onchange="setBorder(this.value)">
<option value="">Classic</option>
<option value="scallop">Scalloped</option>
<option value="gingham">Gingham</option>
<option value="washi">Washi tape</option>
<option value="floral">Floral frame</option>
</select>
<label>Background</label>
<select id="backgroundType" onchange="setBackground(this.value)">
<option value="#fff8f5">Vanilla pink</option>
<option value="#f5f0ff">Lavender</option>
<option value="#fff8e7">Buttercream</option>
<option value="#eef6f0">Sage</option>
<option value="#fceaf1">Blush</option>
<option value="#ffffff">White</option>
</select>
</div>

<div class="panel">
<label>Font</label>
<select id="fontType" onchange="setFont(this.value)">
<option value="Georgia,serif">Classic journal</option>
<option value="'Trebuchet MS',sans-serif">Playful</option>
<option value="cursive">Handwritten</option>
<option value="'Courier New',monospace">Typewriter</option>
<option value="Arial,sans-serif">Simple</option>
</select>
</div>

<div class="panel">
<strong style="font-size:13px">Selected item tools</strong>
<button onclick="rotate(-15)">↶ Rotate</button>
<button onclick="rotate(15)">↷ Rotate</button>
<button onclick="resizeItem(10)">＋ Bigger</button>
<button onclick="resizeItem(-10)">－ Smaller</button>
<button onclick="deleteItem()">🗑 Delete</button>
</div>

<div class="panel">
<button id="undoBtn" onclick="undo()">↶ Undo</button>
<button id="redoBtn" onclick="redo()">↷ Redo</button>
<button onclick="clearBoard()">Clear board</button>
</div>

<div class="board-wrap">
<div class="board" id="board">
<h2>My 2027 dreams ✨</h2>
</div>
<p class="hint">Tap an item to select it. Drag it to move, then use the tools above to decorate. ♡</p>
</div>

<footer>made with dreams, love & a little bit of magic ♡</footer>

<script>
const board=document.getElementById('board');
let selected=null;
let history=[];
let future=[];
let moving=null;
let stickerSets={
coquette:['🎀','💗','💕','🩰','🌷','💌','🪞','👛','🦢','♡'],
dreamy:['✨','⭐','🌙','☁️','🌟','🪐','💫','🌠','🪽','☀️'],
cute:['🍓','🍒','🐻','🐰','🌸','🍰','🧸','🍡','🐱','🌼'],
travel:['✈️','🗺️','🧳','📍','🏝️','🚞','🌍','📮','🏕️','🌅'],
study:['📚','📖','✏️','☕','📝','🖊️','🎓','📓','🍵','🕯️'],
happy:['🌈','😊','🌻','🦋','💛','🍀','🌞','🎉','🫶','🌺']
};
function saveState(){
history.push(board.innerHTML);
if(history.length>40)history.shift();
future=[];
updateHistory();
}
function updateHistory(){
document.getElementById('undoBtn').disabled=history.length===0;
document.getElementById('redoBtn').disabled=future.length===0;
}
function undo(){
if(!history.length)return;
future.push(board.innerHTML);
board.innerHTML=history.pop();
selected=null;
restoreItems();
updateHistory();
}
function redo(){
if(!future.length)return;
history.push(board.innerHTML);
board.innerHTML=future.pop();
selected=null;
restoreItems();
updateHistory();
}
function restoreItems(){
board.querySelectorAll('.item').forEach(el=>makeDraggable(el));
}
function selectItem(el){
if(selected)selected.style.outline='';
selected=el;
if(selected)selected.style.outline='2px dashed #c1849a';
}
function makeDraggable(el){
el.addEventListener('click',e=>{
e.stopPropagation();
selectItem(el);
});
el.addEventListener('pointerdown',e=>{
if(e.target.isContentEditable)return;
e.preventDefault();
selectItem(el);
const rect=board.getBoundingClientRect();
moving={
el:el,x:e.clientX,y:e.clientY,
left:el.offsetLeft,top:el.offsetTop,
moved:false
};
el.setPointerCapture(e.pointerId);
});
el.addEventListener('pointermove',e=>{
if(!moving||moving.el!==el)return;
if(Math.abs(e.clientX-moving.x)+Math.abs(e.clientY-moving.y)>3)moving.moved=true;
if(moving.moved){
el.style.left=(moving.left+e.clientX-moving.x)+'px';
el.style.top=(moving.top+e.clientY-moving.y)+'px';
}
});
el.addEventListener('pointerup',()=>{
if(moving&&moving.el===el){
if(moving.moved){
const old=moving;
history.push(board.innerHTML.replace(
`left: ${old.left+0}px`,''
));
if(history.length>40)history.shift();
future=[];
updateHistory();
}
moving=null;
}
});
}
board.addEventListener('click',e=>{
if(e.target===board||e.target.tagName==='H2')selectItem(null);
});
function addItem(el){
saveState();
el.classList.add('item');
el.style.left=(20+(board.querySelectorAll('.item').length%4)*65)+'px';
el.style.top=(100+(board.querySelectorAll('.item').length%5)*65)+'px';
board.appendChild(el);
makeDraggable(el);
selectItem(el);
}
function addSticker(){
const type=document.getElementById('stickerType').value;
let choices=type==='all'?Object.values(stickerSets).flat():stickerSets[type];
const el=document.createElement('div');
el.className='item sticker';
el.textContent=choices[Math.floor(Math.random()*choices.length)];
addItem(el);
}
function addNote(){
const el=document.createElement('div');
el.className='item note';
el.contentEditable='true';
el.innerText='Write a dream here ♡';
addItem(el);
el.focus();
}
document.getElementById('photos').addEventListener('change',function(){
[...this.files].forEach(file=>{
const reader=new FileReader();
reader.onload=e=>{
const el=document.createElement('div');
el.className='item photo';
const img=document.createElement('img');
img.src=e.target.result;
const caption=document.createElement('div');
caption.className='photo-caption';
caption.contentEditable='true';
caption.textContent='a little dream ♡';
el.append(img,caption);
addItem(el);
};
reader.readAsDataURL(file);
});
this.value='';
});
function rotate(amount){
if(!selected)return;
saveState();
let angle=Number(selected.dataset.angle||0)+amount;
selected.dataset.angle=angle;
selected.style.transform=`rotate(${angle}deg)`;
}
function resizeItem(amount){
if(!selected)return;
saveState();
let size=Number(selected.dataset.size||100)+amount;
size=Math.max(40,Math.min(220,size));
selected.dataset.size=size;
selected.style.width=selected.classList.contains('sticker')?'auto':size+'px';
if(selected.classList.contains('sticker'))selected.style.fontSize=(size*.43)+'px';
if(selected.classList.contains('photo'))selected.style.height=(size*1.14)+'px';
}
function deleteItem(){
if(!selected)return;
saveState();
selected.remove();
selected=null;
}
function setBorder(value){
saveState();
board.className='board '+value;
}
function setBackground(value){
saveState();
board.style.background=value;
}
function setFont(value){
saveState();
board.style.fontFamily=value;
board.querySelectorAll('.item.note').forEach(el=>el.style.fontFamily=value);
}
function clearBoard(){
if(!confirm('Clear all your decorations and start fresh?'))return;
saveState();
board.querySelectorAll('.item').forEach(el=>el.remove());
selectItem(null);
}
async function downloadBoard(){
selectItem(null);
if(!window.html2canvas){
alert('Please check your internet connection and try again.');
return;
}
try{
const canvas=await html2canvas(board,{scale:2,useCORS:true});
const link=document.createElement('a');
link.download='Dear-2027-Vision-Board.png';
link.href=canvas.toDataURL('image/png');
link.click();
}catch(e){
alert('Could not download. Please try again.');
}
}
updateHistory();
</script>
</body>
</html>
