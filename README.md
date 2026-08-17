# Hieu-logo-pro
hieupro.vn
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HIEU Logo Studio</title>

<style>
*{box-sizing:border-box}
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#0b0b0b;
    color:white;
    overflow:hidden;
}
.app{
    height:100vh;
    display:flex;
    flex-direction:column;
}
header{
    height:64px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 20px;
    border-bottom:1px solid #292929;
    background:#111;
}
.logo{
    font-size:24px;
    font-weight:900;
}
.logo span{color:#d9ff45}
button,select,input{
    font:inherit;
}
button{
    border:0;
    border-radius:8px;
    padding:9px 13px;
    cursor:pointer;
    background:#242424;
    color:white;
}
button:hover{background:#333}
.primary{
    background:#d9ff45;
    color:#000;
    font-weight:bold;
}
.workspace{
    flex:1;
    display:flex;
    min-height:0;
}
.sidebar{
    width:230px;
    padding:18px;
    background:#111;
    border-right:1px solid #292929;
}
.sidebar h3{
    font-size:12px;
    color:#888;
    text-transform:uppercase;
    letter-spacing:1px;
    margin:8px 0 12px;
}
.tools{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:8px;
}
.tools button{
    min-height:44px;
}
.control{
    margin-top:22px;
}
.control label{
    display:block;
    font-size:13px;
    color:#aaa;
    margin-bottom:7px;
}
.control input[type="color"]{
    width:100%;
    height:40px;
    padding:3px;
    background:#222;
    border:1px solid #333;
}
.control input[type="range"]{
    width:100%;
}
.canvas-area{
    flex:1;
    display:flex;
    align-items:center;
    justify-content:center;
    background:
        linear-gradient(45deg,#151515 25%,transparent 25%),
        linear-gradient(-45deg,#151515 25%,transparent 25%),
        linear-gradient(45deg,transparent 75%,#151515 75%),
        linear-gradient(-45deg,transparent 75%,#151515 75%);
    background-size:32px 32px;
    background-position:0 0,0 16px,16px -16px,-16px 0;
}
canvas{
    background:white;
    box-shadow:0 20px 60px #000;
    max-width:80%;
    max-height:80%;
}
.right{
    width:250px;
    padding:18px;
    background:#111;
    border-left:1px solid #292929;
}
.right h3{
    font-size:12px;
    color:#888;
    text-transform:uppercase;
}
.layer{
    background:#1b1b1b;
    border:1px solid #292929;
    padding:10px;
    border-radius:8px;
    margin-bottom:7px;
    cursor:pointer;
}
.layer.active{
    border-color:#d9ff45;
}
.group{
    display:flex;
    gap:7px;
}
.group button{flex:1}
</style>
</head>

<body>

<div class="app">

<header>
    <div class="logo">HIEU<span>.</span></div>

    <div class="group">
        <button onclick="undo()">↶</button>
        <button onclick="redo()">↷</button>
        <button onclick="clearCanvas()">Xóa hết</button>
        <button class="primary" onclick="downloadPNG()">Xuất PNG</button>
    </div>
</header>

<div class="workspace">

<aside class="sidebar">

<h3>Thêm đối tượng</h3>

<div class="tools">
    <button onclick="addText()">T</button>
    <button onclick="addCircle()">●</button>
    <button onclick="addRect()">■</button>
    <button onclick="addTriangle()">▲</button>
</div>

<div class="control">
    <label>Màu</label>
    <input type="color" id="color" value="#111111" onchange="changeColor(this.value)">
</div>

<div class="control">
    <label>Kích thước</label>
    <input type="range" id="size" min="20" max="250" value="80"
           oninput="changeSize(this.value)">
</div>

<div class="control">
    <label>Xoay</label>
    <input type="range" id="rotate" min="0" max="360" value="0"
           oninput="changeRotation(this.value)">
</div>

<div class="control group">
    <button onclick="moveSelected(-5,0)">←</button>
    <button onclick="moveSelected(5,0)">→</button>
    <button onclick="moveSelected(0,-5)">↑</button>
    <button onclick="moveSelected(0,5)">↓</button>
</div>

</aside>

<main class="canvas-area">
    <canvas id="canvas" width="900" height="600"></canvas>
</main>

<aside class="right">

<h3>Layers</h3>
<div id="layers"></div>

<div class="control group">
    <button onclick="deleteSelected()">Xóa</button>
    <button onclick="duplicateSelected()">Nhân đôi</button>
</div>

</aside>

</div>
</div>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let objects = [];
let selected = null;
let history = [];
let redoHistory = [];

let dragging = false;
let dragOffsetX = 0;
let dragOffsetY = 0;

function saveHistory(){
    history.push(JSON.stringify(objects));
    if(history.length > 50) history.shift();
    redoHistory = [];
}

function restore(data){
    objects = JSON.parse(data);
    selected = objects.length ? objects[objects.length-1] : null;
    render();
}

function undo(){
    if(!history.length)return;
    redoHistory.push(JSON.stringify(objects));
    restore(history.pop());
}

function redo(){
    if(!redoHistory.length)return;
    history.push(JSON.stringify(objects));
    restore(redoHistory.pop());
}

function addObject(obj){
    saveHistory();
    objects.push(obj);
    selected=obj;
    render();
}

function addText(){
    addObject({
        type:"text",
        text:"HIEU",
        x:450,
        y:300,
        size:80,
        color:"#111111",
        rotation:0
    });
}

function addCircle(){
    addObject({
        type:"circle",
        x:450,
        y:300,
        size:100,
        color:"#d9ff45",
        rotation:0
    });
}

function addRect(){
    addObject({
        type:"rect",
        x:450,
        y:300,
        size:120,
        color:"#111111",
        rotation:0
    });
}

function addTriangle(){
    addObject({
        type:"triangle",
        x:450,
        y:300,
        size:120,
        color:"#111111",
        rotation:0
    });
}

function drawObject(o){

    ctx.save();

    ctx.translate(o.x,o.y);
    ctx.rotate(o.rotation*Math.PI/180);
    ctx.fillStyle=o.color;

    if(o.type==="text"){
        ctx.font=`900 ${o.size}px Arial`;
        ctx.textAlign="center";
        ctx.textBaseline="middle";
        ctx.fillText(o.text,0,0);
    }

    if(o.type==="circle"){
        ctx.beginPath();
        ctx.arc(0,0,o.size/2,0,Math.PI*2);
        ctx.fill();
    }

    if(o.type==="rect"){
        ctx.fillRect(
            -o.size/2,
            -o.size/2,
            o.size,
            o.size
        );
    }

    if(o.type==="triangle"){
        ctx.beginPath();
        ctx.moveTo(0,-o.size/2);
        ctx.lineTo(o.size/2,o.size/2);
        ctx.lineTo(-o.size/2,o.size/2);
        ctx.closePath();
        ctx.fill();
    }

    ctx.restore();
}

function render(){

    ctx.clearRect(0,0,canvas.width,canvas.height);

    objects.forEach(drawObject);

    if(selected){
        ctx.save();
        ctx.strokeStyle="#d9ff45";
        ctx.lineWidth=2;
        ctx.setLineDash([6,5]);

        ctx.strokeRect(
            selected.x-selected.size/2-8,
            selected.y-selected.size/2-8,
            selected.size+16,
            selected.size+16
        );

        ctx.restore();
    }

    renderLayers();
}

function renderLayers(){

    const container=document.getElementById("layers");
    container.innerHTML="";

    objects.slice().reverse().forEach((o,index)=>{

        const div=document.createElement("div");
        div.className="layer"+(o===selected?" active":"");

        let name=o.type;

        if(o.type==="text") name=o.text;

        div.textContent=name;

        div.onclick=()=>{
            selected=o;
            updateControls();
            render();
        };

        container.appendChild(div);
    });
}

function getMouse(e){

    const rect=canvas.getBoundingClientRect();

    return {
        x:(e.clientX-rect.left)*(canvas.width/rect.width),
        y:(e.clientY-rect.top)*(canvas.height/rect.height)
    };
}

canvas.addEventListener("mousedown",e=>{

    const p=getMouse(e);

    for(let i=objects.length-1;i>=0;i--){

        const o=objects[i];

        if(
            p.x>=o.x-o.size/2 &&
            p.x<=o.x+o.size/2 &&
            p.y>=o.y-o.size/2 &&
            p.y<=o.y+o.size/2
        ){
            selected=o;
            dragging=true;
            dragOffsetX=p.x-o.x;
            dragOffsetY=p.y-o.y;
            saveHistory();
            render();
            return;
        }
    }

    selected=null;
    render();
});

canvas.addEventListener("mousemove",e=>{

    if(!dragging || !selected)return;

    const p=getMouse(e);

    selected.x=p.x-dragOffsetX;
    selected.y=p.y-dragOffsetY;

    render();
});

canvas.addEventListener("mouseup",()=>{
    dragging=false;
});

canvas.addEventListener("mouseleave",()=>{
    dragging=false;
});

function changeColor(color){

    if(!selected)return;

    saveHistory();
    selected.color=color;
    render();
}

function changeSize(size){

    if(!selected)return;

    selected.size=Number(size);
    render();
}

function changeRotation(value){

    if(!selected)return;

    selected.rotation=Number(value);
    render();
}

function updateControls(){

    if(!selected)return;

    document.getElementById("color").value=selected.color;
    document.getElementById("size").value=selected.size;
    document.getElementById("rotate").value=selected.rotation;
}

function moveSelected(x,y){

    if(!selected)return;

    saveHistory();

    selected.x+=x;
    selected.y+=y;

    render();
}

function deleteSelected(){

    if(!selected)return;

    saveHistory();

    objects=objects.filter(o=>o!==selected);
    selected=null;

    render();
}

function duplicateSelected(){

    if(!selected)return;

    saveHistory();

    const copy={
        ...selected,
        x:selected.x+30,
        y:selected.y+30
    };

    objects.push(copy);
    selected=copy;

    render();
}

function clearCanvas(){

    if(!objects.length)return;

    saveHistory();

    objects=[];
    selected=null;

    render();
}

function downloadPNG(){

    const link=document.createElement("a");

    link.download="hieu-logo.png";
    link.href=canvas.toDataURL("image/png");

    link.click();
}

render();

</script>

</body>
</html>
