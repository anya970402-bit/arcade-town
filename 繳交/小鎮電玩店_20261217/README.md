---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://anya970402-bit.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://anya970402-bit.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/anya970402-bit/20261217
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:05:10

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、多棟顏色不同的房子（方塊加圓錐屋頂）、多棵樹；電玩店是黑   色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子,帶著一隻棕色博美犬；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>小鎮電玩店</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;font-family:"Microsoft JhengHei",sans-serif;background:#8bd4ff}
#town{position:fixed;inset:0}
#game{display:none;position:fixed;inset:0;width:100%;height:100%;border:0;z-index:10;background:#000}
#hint{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);z-index:5;color:white;background:#18202bd9;padding:12px 22px;border-radius:14px;font-size:18px;text-align:center;pointer-events:none}
#banner{display:none;position:fixed;top:22px;left:50%;transform:translateX(-50%);z-index:6;background:#ffdf55;color:#27202b;padding:15px 25px;border-radius:16px;font-size:24px;font-weight:bold;box-shadow:0 4px 20px #0005}
#fade{display:none;position:fixed;inset:0;background:#000;z-index:8}
#mobile{display:none;position:fixed;inset:0;z-index:7;pointer-events:none}
.pad{position:absolute;bottom:20px;left:18px;display:grid;grid-template:repeat(3,52px)/repeat(3,52px);gap:5px;pointer-events:auto}
.pad button,.openbtn{border:0;border-radius:13px;background:#ffffffb8;color:#172033;font-size:24px;font-weight:bold;touch-action:none}
.pad .up{grid-area:1/2}
.pad .left{grid-area:2/1}
.pad .down{grid-area:2/2}
.pad .right{grid-area:2/3}
.openbtn{position:absolute;right:24px;bottom:35px;width:68px;height:68px;border-radius:50%;font-size:28px;pointer-events:auto}
@media(max-width:700px){
 #hint{top:14px;bottom:auto;font-size:15px;width:85%;padding:10px}
 #banner{font-size:18px;top:65px}
 #mobile{display:block}
}
</style>
</head>
<body>

<div id="town"></div>
<div id="hint">方向鍵／WASD 移動，走到店門口按 E 進入</div>
<div id="banner"></div>
<div id="fade"></div>

<iframe id="game" src="game/index.html" title="角色闖關測驗"></iframe>

<div id="mobile">
  <div class="pad">
    <button class="up" data-key="ArrowUp">↑</button>
    <button class="left" data-key="ArrowLeft">←</button>
    <button class="down" data-key="ArrowDown">↓</button>
    <button class="right" data-key="ArrowRight">→</button>
  </div>
  <button class="openbtn" id="openTouch">E</button>
</div>

<script type="importmap">
{"imports":{"three":"./lib/three.module.js"}}
</script>

<script type="module">
import * as THREE from 'three';

// ==================== 場景設定 ====================

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb);
scene.fog = new THREE.Fog(0x87ceeb, 40, 85);

const camera = new THREE.PerspectiveCamera(
  60, innerWidth / innerHeight, 0.1, 200
);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;

document.querySelector('#town').appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff, 0x53734b, 2));

const sun = new THREE.DirectionalLight(0xffffff, 2);
sun.position.set(-15, 30, 20);
sun.castShadow = true;
scene.add(sun);

// ==================== 共用工具 ====================

const box = new THREE.BoxGeometry(1,1,1);
const sphere = new THREE.SphereGeometry(.5,16,12);
const cylinder = new THREE.CylinderGeometry(.16,.2,.7,10);

function mat(color){
  return new THREE.MeshStandardMaterial({color,roughness:.8});
}

function cube(x,y,z,sx,sy,sz,color,parent=scene){
  const m = new THREE.Mesh(box,mat(color));
  m.position.set(x,y,z);
  m.scale.set(sx,sy,sz);
  m.castShadow = true;
  m.receiveShadow = true;
  parent.add(m);
  return m;
}

function cone(x,y,z,r,h,color){
  const m = new THREE.Mesh(
    new THREE.ConeGeometry(r,h,4),
    mat(color)
  );
  m.rotation.y = Math.PI/4;
  m.position.set(x,y,z);
  m.castShadow = true;
  scene.add(m);
  return m;
}

// ==================== 小鎮地面與道路 ====================

cube(0,-.3,0,40,.5,40,0x69b85b);
cube(0,-.02,0,7,.08,40,0x55565a);
cube(0,-.01,0,40,.08,7,0x55565a);

for(let i=-18;i<=18;i+=4){
  cube(0,.04,i,.18,.02,1.8,0xf5e8a6);
  cube(i,.04,0,1.8,.02,.18,0xf5e8a6);
}

// ==================== 房屋與店鋪 ====================

const houses = [];

function house(x,z,color,name,isShop=false){
  const w = isShop ? 7 : 4.4;
  const d = isShop ? 5.5 : 4.2;
  const h = isShop ? 4.2 : 3.2;

  cube(x,h/2,z,w,h,d,color);
  cone(x,h+.9,z,isShop?5:3.2,isShop?2:1.8,
       isShop?0x22212a:0x9b493a);

  cube(x,h*.25,z+d/2+.035,isShop?1.25:.8,h*.5,.08,0x573326);
  cube(x-w*.25,h*.58,z+d/2+.04,.8,.75,.08,0x9ee6ff);
  cube(x+w*.25,h*.58,z+d/2+.04,.8,.75,.08,0x9ee6ff);

  if(isShop){
    const c = document.createElement('canvas');
    c.width = 512;
    c.height = 128;
    const ctx = c.getContext('2d');
    ctx.fillStyle = '#111018';
    ctx.fillRect(0,0,512,128);
    ctx.font = 'bold 58px sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.shadowColor = '#ff22bb';
    ctx.shadowBlur = 20;
    ctx.fillStyle = '#ff54d6';
    ctx.fillText('GAME 電玩店',256,65);

    const tex = new THREE.CanvasTexture(c);
    const sign = new THREE.Mesh(
      new THREE.BoxGeometry(5.8,1.35,.18),
      new THREE.MeshBasicMaterial({map:tex})
    );
    sign.position.set(x,h+2.2,z+d/2+.15);
    scene.add(sign);
  }

  const data = {x,z,w,d,shop:isShop,door:null};
  houses.push(data);
  return data;
}

const flowerStore = house(-12,-12,0xffc2d5,'花店');
const cafeStore = house(12,-12,0xd7b18a,'咖啡廳');
const petStore = house(-12,12,0xc4e5a2,'寵物店');
house(12,12,0x8bc8e5,'住宅');

const shop = house(0,-12,0x171722,'電玩店',true);

const doorPivot = new THREE.Group();
doorPivot.position.set(shop.x-.65,1.15,shop.z+shop.d/2+.08);
scene.add(doorPivot);

const door = cube(0,0,.04,1.3,2.3,.12,0x75432c,doorPivot);
door.position.set(.65,0,0);
shop.door = doorPivot;

// ==================== 三間商店招牌與門 ====================

const stores = [];

function makeStoreFacade(data,title,signColor,doorColor){
  const {x,z,w,d} = data;

  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 128;

  const ctx = canvas.getContext('2d');
  ctx.fillStyle = signColor;
  ctx.fillRect(0,0,512,128);
  ctx.fillStyle = '#fffaf0';
  ctx.font = 'bold 58px sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(title,256,65);

  const sign = new THREE.Mesh(
    new THREE.PlaneGeometry(3.9,.95),
    new THREE.MeshBasicMaterial({
      map:new THREE.CanvasTexture(canvas),
      side:THREE.DoubleSide
    })
  );

  sign.position.set(x,3.75,z+d/2+.12);
  scene.add(sign);

  const pivot = new THREE.Group();
  pivot.position.set(x-.48,1.05,z+d/2+.09);
  scene.add(pivot);

  const panel = new THREE.Mesh(
    new THREE.BoxGeometry(.96,2.1,.12),
    mat(doorColor)
  );
  panel.position.set(.48,0,0);
  pivot.add(panel);

  stores.push({
    data,title,x,z,w,d,pivot,doorOpen:false
  });
}

makeStoreFacade(flowerStore,'FLOWER 花店','#bd527d',0x9b4969);
makeStoreFacade(cafeStore,'CAFE 咖啡廳','#8a6047',0x65432f);
makeStoreFacade(petStore,'PET 寵物店','#648d58',0x76502c);

// ==================== 室內空間 ====================

const interior = new THREE.Group();
interior.visible = false;
scene.add(interior);

let displayGroup = interior;

function roomBox(x,y,z,sx,sy,sz,color){
  return cube(x,y,z,sx,sy,sz,color,displayGroup);
}

// 地板與牆壁
roomBox(100,-.15,100,10,.3,10,0xc99b68);
roomBox(100,2.5,95,10,5,.25,0xf4e9d9);
roomBox(95,2.5,100,.25,5,10,0xf4e9d9);
roomBox(105,2.5,100,.25,5,10,0xf4e9d9);
roomBox(100,5,100,10,.2,10,0xf0dfc9);

// 室內燈光
const roomLight = new THREE.PointLight(0xffe0a8,2.2,18);
roomLight.position.set(100,4,100);
interior.add(roomLight);

// 三間店的展示物件分開管理
const flowerDisplay = new THREE.Group();
const cafeDisplay = new THREE.Group();
const petDisplay = new THREE.Group();

interior.add(flowerDisplay,cafeDisplay,petDisplay);

// ==================== 花店商品 ====================

displayGroup = flowerDisplay;

function makeFlower(x,z,color){
  const stem = new THREE.Mesh(
    new THREE.CylinderGeometry(.025,.035,.65,6),
    mat(0x3d8b48)
  );
  stem.position.set(x,.45,z);
  displayGroup.add(stem);

  const center = new THREE.Mesh(
    new THREE.SphereGeometry(.11,10,8),
    mat(0xffdf68)
  );
  center.position.set(x,.82,z);
  displayGroup.add(center);

  for(let i=0;i<5;i++){
    const a = i*Math.PI*2/5;
    const petal = new THREE.Mesh(
      new THREE.SphereGeometry(.12,10,8),
      mat(color)
    );
    petal.scale.set(1,.7,1);
    petal.position.set(
      x+Math.cos(a)*.14,
      .82,
      z+Math.sin(a)*.14
    );
    displayGroup.add(petal);
  }
}

roomBox(98.2,.55,98,2.2,.25,1.2,0x95623e);
roomBox(101.8,.55,98,2.2,.25,1.2,0x95623e);

const flowerColors = [
  0xff8eb5,0xffd45e,0xffffff,0xb69cff,0xff7777
];

for(let i=0;i<5;i++){
  makeFlower(97.5+i*.42,98,flowerColors[i]);
}

for(let i=0;i<4;i++){
  const x = 96.8+i*2.1;

  const pot = new THREE.Mesh(
    new THREE.CylinderGeometry(.18,.13,.32,12),
    mat([0xd58b72,0x8e9eaf,0xe2b76f,0xb18ab8][i])
  );
  pot.position.set(x,.25,102.8);
  flowerDisplay.add(pot);

  const leaves = new THREE.Mesh(
    new THREE.SphereGeometry(.28,12,10),
    mat(0x4b9b58)
  );
  leaves.scale.set(.8,1.4,.8);
  leaves.position.set(x,.62,102.8);
  flowerDisplay.add(leaves);
}

// ==================== 咖啡廳商品 ====================

displayGroup = cafeDisplay;

roomBox(100,.65,96.3,5,.3,.8,0x76503a);
roomBox(100,1.15,96.3,.65,.75,.55,0x4b403b);

roomBox(98.2,.65,101,1.4,.2,1.4,0x9b6847);
roomBox(102,.65,101,1.4,.2,1.4,0x9b6847);

for(const x of [97.7,98.7,101.5,102.5]){
  roomBox(x,.35,100.5,.12,.7,.12,0x65452f);
}

for(const x of [99.2,100.8]){
  const cup = new THREE.Mesh(
    new THREE.CylinderGeometry(.13,.1,.22,16),
    mat(0xfff3dc)
  );
  cup.position.set(x,.95,96.3);
  cafeDisplay.add(cup);

  const coffee = new THREE.Mesh(
    new THREE.CircleGeometry(.105,16),
    mat(0x5a3424)
  );
  coffee.rotation.x = -Math.PI/2;
  coffee.position.set(x,1.07,96.3);
  cafeDisplay.add(coffee);
}

// 甜點櫃
const dessertCounter = new THREE.Mesh(
  new THREE.BoxGeometry(3.4,1.4,.35),
  mat(0x8a6047)
);
dessertCounter.position.set(100,1.1,103.7);
cafeDisplay.add(dessertCounter);

const dessertTop = new THREE.Mesh(
  new THREE.BoxGeometry(3.2,.18,.18),
  mat(0xf3d6a0)
);
dessertTop.position.set(100,1.9,103.48);
cafeDisplay.add(dessertTop);

for(let i=0;i<3;i++){
  const cake = new THREE.Mesh(
    new THREE.CylinderGeometry(.22,.22,.18,16),
    mat([0xf2b6c6,0xe9d5a7,0xb88acb][i])
  );
  cake.position.set(99+i,1.05,96.8);
  cafeDisplay.add(cake);

  const cream = new THREE.Mesh(
    new THREE.SphereGeometry(.09,10,8),
    mat(0xfff4e5)
  );
  cream.position.set(99+i,1.18,96.8);
  cafeDisplay.add(cream);
}

// ==================== 寵物店商品與動物 ====================

displayGroup = petDisplay;

// 動物展示圍欄
roomBox(97.8,.45,101.5,2.6,.12,1.8,0xd7b98c);
roomBox(102.2,.45,101.5,2.6,.12,1.8,0xd7b98c);

for(const x of [96.5,99.1,100.9,103.5]){
  roomBox(x,.85,100.65,.1,.8,.1,0xb78b59);
}

// 食盆
for(const x of [97,99,101,103]){
  const bowl = new THREE.Mesh(
    new THREE.CylinderGeometry(.2,.14,.12,16),
    mat(0x82b8d6)
  );
  bowl.position.set(x,.58,102.2);
  petDisplay.add(bowl);
}

// 動物模型
function makePet(x,z,type,furColor){
  const g = new THREE.Group();
  const fur = mat(furColor);
  const cream = mat(0xf4dfc1);
  const dark = mat(0x292321);

  const body = new THREE.Mesh(
    new THREE.SphereGeometry(.42,18,14),
    fur
  );
  body.scale.set(1.25,.78,.9);
  body.position.y = .48;
  g.add(body);

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(.3,18,14),
    fur
  );
  head.position.set(.28,.72,.18);
  g.add(head);

  for(const side of [-1,1]){
    const ear = new THREE.Mesh(
      type==='兔兔'
        ? new THREE.ConeGeometry(.09,.48,10)
        : new THREE.ConeGeometry(.12,.25,10),
      fur
    );

    ear.position.set(
      .18+side*.2,
      type==='兔兔'?1.08:.91,
      .12
    );
    ear.rotation.z = side*-.16;
    g.add(ear);

    const eye = new THREE.Mesh(
      new THREE.SphereGeometry(.045,10,8),
      dark
    );
    eye.position.set(.48,.76,.42);
    g.add(eye);

    const leg = new THREE.Mesh(
      new THREE.CylinderGeometry(.07,.08,.28,8),
      fur
    );
    leg.position.set(side*.23,.18,.18);
    g.add(leg);
  }

  const nose = new THREE.Mesh(
    new THREE.SphereGeometry(.055,10,8),
    dark
  );
  nose.position.set(.53,.66,.43);
  g.add(nose);

  const belly = new THREE.Mesh(
    new THREE.SphereGeometry(.2,12,10),
    cream
  );
  belly.scale.set(1,.7,.6);
  belly.position.set(.05,.42,.39);
  g.add(belly);

  g.position.set(x,0,z);
  petDisplay.add(g);
  return g;
}

makePet(97.2,99.0,'狗狗',0xc58a4d);
makePet(102.7,99.0,'貓咪',0x8b8d99);
makePet(97.2,102.0,'兔兔',0xf0eee8);
makePet(102.7,102.0,'狗狗',0x80583b);

// 魚缸
const tank = new THREE.Mesh(
  new THREE.BoxGeometry(1.7,1.25,.8),
  new THREE.MeshStandardMaterial({
    color:0x8bd9ed,
    transparent:true,
    opacity:.42,
    roughness:.15
  })
);
tank.position.set(100,1.15,97.2);
petDisplay.add(tank);

for(let i=0;i<4;i++){
  const fish = new THREE.Mesh(
    new THREE.SphereGeometry(.12,12,8),
    mat([0xffa34d,0xffdf5c,0xff7c91,0x75a9ff][i])
  );
  fish.scale.set(1.35,.7,.65);
  fish.position.set(
    99.5+(i%2)*.55,
    .9+Math.floor(i/2)*.35,
    97.15
  );
  petDisplay.add(fish);

  const tailFin = new THREE.Mesh(
    new THREE.ConeGeometry(.09,.18,3),
    mat(0xffd46a)
  );
  tailFin.position.set(
    fish.position.x-.2,
    fish.position.y,
    fish.position.z
  );
  tailFin.rotation.z = Math.PI/2;
  petDisplay.add(tailFin);
}

// 寵物用品架
roomBox(96.2,1.2,98,.45,2.1,2.2,0x9a704d);
roomBox(103.8,1.2,98,.45,2.1,2.2,0x9a704d);

for(let i=0;i<3;i++){
  roomBox(96.48,.55+i*.55,97.25,.18,.12,1.5,0xd8bd91);
  roomBox(103.52,.55+i*.55,97.25,.18,.12,1.5,0xd8bd91);
}

// 玩具球
for(let i=0;i<5;i++){
  const ball = new THREE.Mesh(
    new THREE.SphereGeometry(.16,12,10),
    mat([0xff7d7d,0xffd45d,0x79b9e8,0x9ed58c,0xc6a0e8][i])
  );
  ball.position.set(98.3+i*.42,.22,103.4);
  petDisplay.add(ball);
}

roomBox(100,1,103.6,1.2,1.8,.35,0x9a704d);
roomBox(100,2,103.6,1.2,.18,.35,0x9a704d);

// ==================== 室內招牌 ====================

function interiorLabel(text,color){
  const c = document.createElement('canvas');
  c.width = 512;
  c.height = 128;

  const g = c.getContext('2d');
  g.fillStyle = color;
  g.fillRect(0,0,512,128);
  g.fillStyle = 'white';
  g.font = 'bold 52px sans-serif';
  g.textAlign = 'center';
  g.textBaseline = 'middle';
  g.fillText(text,256,65);

  const m = new THREE.Mesh(
    new THREE.PlaneGeometry(3.5,.85),
    new THREE.MeshBasicMaterial({map:new THREE.CanvasTexture(c)})
  );
  m.position.set(100,3.4,95.2);
  interior.add(m);
}

interiorLabel('WELCOME','#8b6953');

flowerDisplay.visible = false;
cafeDisplay.visible = false;
petDisplay.visible = false;

// ==================== 小鎮樹木 ====================

for(let i=0;i<22;i++){
  const x = Math.random()*34-17;
  const z = Math.random()*34-17;

  if(Math.abs(x)<5 || Math.abs(z)<5) continue;

  const trunk = new THREE.Mesh(
    new THREE.CylinderGeometry(.22,.3,1.5,8),
    mat(0x76502c)
  );
  trunk.position.set(x,.75,z);
  trunk.castShadow = true;
  scene.add(trunk);

  const crown = new THREE.Mesh(
    new THREE.SphereGeometry(1.15,12,10),
    mat(0x287d3b)
  );
  crown.position.set(x,2,z);
  crown.castShadow = true;
  scene.add(crown);
}

// ==================== 主角與博美犬 ====================

const hero = new THREE.Group();
scene.add(hero);

const body = new THREE.Mesh(box,mat(0x3479d1));
body.scale.set(.8,1.1,.45);
body.position.y = 1.15;
hero.add(body);

const head = new THREE.Mesh(sphere,mat(0xffd4ad));
head.scale.set(.65,.65,.65);
head.position.y = 2;
hero.add(head);

const hat = new THREE.Mesh(
  new THREE.CylinderGeometry(.55,.55,.18,16),
  mat(0xd92929)
);
hat.position.y = 2.48;
hero.add(hat);

const arms = [];
const legs = [];

for(const side of [-1,1]){
  const a = new THREE.Mesh(cylinder,mat(0xffd4ad));
  a.position.set(side*.58,1.25,0);
  hero.add(a);
  arms.push(a);

  const l = new THREE.Mesh(cylinder,mat(0x26334a));
  l.position.set(side*.25,.45,0);
  hero.add(l);
  legs.push(l);
}

// 博美犬
const dog = new THREE.Group();
hero.add(dog);
dog.position.set(-.85,.05,.55);

const furMat = mat(0xc58a4d);
const creamMat = mat(0xf0d4a7);
const darkMat = mat(0x35251c);

const dogBody = new THREE.Mesh(
  new THREE.SphereGeometry(.43,20,16),
  furMat
);
dogBody.scale.set(1.28,.82,1);
dogBody.position.set(0,.42,0);
dog.add(dogBody);

const chest = new THREE.Mesh(
  new THREE.SphereGeometry(.25,16,12),
  creamMat
);
chest.position.set(0,.38,.32);
dog.add(chest);

const dogHead = new THREE.Mesh(
  new THREE.SphereGeometry(.34,20,16),
  furMat
);
dogHead.position.set(.22,.72,.22);
dog.add(dogHead);

const muzzle = new THREE.Mesh(
  new THREE.SphereGeometry(.17,16,12),
  creamMat
);
muzzle.scale.set(1,.75,.8);
muzzle.position.set(.27,.63,.5);
dog.add(muzzle);

const nose = new THREE.Mesh(
  new THREE.SphereGeometry(.07,12,8),
  darkMat
);
nose.position.set(.28,.68,.64);
dog.add(nose);

for(const side of [-1,1]){
  const eye = new THREE.Mesh(
    new THREE.SphereGeometry(.055,12,10),
    darkMat
  );
  eye.position.set(.22+side*.13,.78,.49);
  dog.add(eye);

  const ear = new THREE.Mesh(
    new THREE.ConeGeometry(.14,.32,12),
    furMat
  );
  ear.position.set(.22+side*.23,1.02,.2);
  ear.rotation.z = side*-.22;
  dog.add(ear);

  const paw = new THREE.Mesh(
    new THREE.CylinderGeometry(.075,.09,.28,10),
    furMat
  );
  paw.position.set(side*.23,.13,.18);
  dog.add(paw);

  const hind = new THREE.Mesh(
    new THREE.CylinderGeometry(.075,.09,.28,10),
    furMat
  );
  hind.position.set(side*.23,.13,-.2);
  dog.add(hind);
}

const tail = new THREE.Mesh(
  new THREE.SphereGeometry(.18,16,12),
  creamMat
);
tail.position.set(-.42,.68,-.12);
tail.scale.set(1,1.25,1);
dog.add(tail);

// ==================== NPC 路人 ====================

const walkers = [];

function createWalker(x,z,color,skin,hatColor){
  const person = new THREE.Group();

  const shirt = new THREE.Mesh(
    new THREE.BoxGeometry(.62,.78,.38),
    mat(color)
  );
  shirt.position.y = 1.05;
  person.add(shirt);

  const face = new THREE.Mesh(
    new THREE.SphereGeometry(.28,16,12),
    mat(skin)
  );
  face.position.y = 1.62;
  person.add(face);

  const hair = new THREE.Mesh(
    new THREE.SphereGeometry(.29,12,8),
    mat(hatColor)
  );
  hair.scale.set(1,.45,1);
  hair.position.y = 1.78;
  person.add(hair);

  const personArms = [];
  const personLegs = [];

  for(const side of [-1,1]){
    const arm = new THREE.Mesh(
      new THREE.CylinderGeometry(.09,.1,.48,8),
      mat(skin)
    );
    arm.position.set(side*.4,1.05,0);
    person.add(arm);
    personArms.push(arm);

    const leg = new THREE.Mesh(
      new THREE.CylinderGeometry(.11,.12,.52,8),
      mat(0x33405a)
    );
    leg.position.set(side*.17,.36,0);
    person.add(leg);
    personLegs.push(leg);
  }

  person.position.set(x,0,z);
  scene.add(person);

  walkers.push({
    person,
    arms:personArms,
    legs:personLegs,
    phase:Math.random()*6.28,
    speed:.5+Math.random()*.35,
    axis:Math.random()<.5?'x':'z',
    dir:Math.random()<.5?1:-1,
    homeX:x,
    homeZ:z
  });
}

createWalker(-15,1,0xeda75b,0xffd0ad,0x5b3927);
createWalker(15,-1,0x8a9ee8,0xffd7b8,0x4b2d20);
createWalker(1,15,0xe58db5,0xeebf9c,0x75412b);
createWalker(-1,-17,0x78c5a1,0xffd1ad,0x302820);
createWalker(-8,2,0xf0e7d0,0xc98b65,0x38271d);

// ==================== 小鎮小動物 ====================

const critters = [];

function createCritter(x,z,type,color){
  const animal = new THREE.Group();

  const coat = mat(color);
  const light = mat(type==='rabbit'?0xf4eee4:0xe4c49b);
  const dark = mat(0x30251f);

  const bodyA = new THREE.Mesh(
    new THREE.SphereGeometry(.28,16,12),
    coat
  );
  bodyA.scale.set(1.25,.8,1);
  bodyA.position.y = .28;
  animal.add(bodyA);

  const headA = new THREE.Mesh(
    new THREE.SphereGeometry(.22,16,12),
    coat
  );
  headA.position.set(.25,.43,.12);
  animal.add(headA);

  for(const side of [-1,1]){
    const ear = new THREE.Mesh(
      type==='rabbit'
        ? new THREE.ConeGeometry(.09,.42,8)
        : new THREE.ConeGeometry(.1,.24,8),
      coat
    );
    ear.position.set(.2+side*.14,type==='rabbit'?.78:.62,.1);
    ear.rotation.z = side*-.18;
    animal.add(ear);

    const leg = new THREE.Mesh(
      new THREE.CylinderGeometry(.055,.065,.2,8),
      coat
    );
    leg.position.set(side*.16,.1,.12);
    animal.add(leg);

    const eye = new THREE.Mesh(
      new THREE.SphereGeometry(.035,8,8),
      dark
    );
    eye.position.set(.34,.48,.29);
    animal.add(eye);
  }

  const tailA = new THREE.Mesh(
    new THREE.SphereGeometry(.12,12,10),
    light
  );
  tailA.position.set(-.35,.4,-.05);
  animal.add(tailA);

  animal.position.set(x,0,z);
  scene.add(animal);

  critters.push({
    animal,
    phase:Math.random()*6.28,
    homeX:x,
    homeZ:z,
    range:1.5+Math.random()*2,
    speed:.35+Math.random()*.45
  });
}

createCritter(-8,8,'cat',0x8b8d99);
createCritter(8,8,'dog',0xc58a4d);
createCritter(-15,7,'rabbit',0xdedbd5);
createCritter(15,7,'cat',0xe5a76a);
createCritter(-7,-5,'rabbit',0xf2eee5);
createCritter(7,-5,'dog',0x80583b);

// ==================== NPC 與動物動畫 ====================

function updateTownLife(dt){
  walkers.forEach(w=>{
    w.phase += dt*w.speed;
    const step = Math.sin(w.phase)*.55;

    if(w.axis==='x'){
      w.person.position.x += dt*w.speed*w.dir;
      if(Math.abs(w.person.position.x-w.homeX)>4) w.dir *= -1;
      w.person.rotation.y = w.dir>0?Math.PI/2:-Math.PI/2;
    }else{
      w.person.position.z += dt*w.speed*w.dir;
      if(Math.abs(w.person.position.z-w.homeZ)>4) w.dir *= -1;
      w.person.rotation.y = w.dir>0?0:Math.PI;
    }

    w.arms.forEach((a,i)=>a.rotation.x=step*(i?1:-1));
    w.legs.forEach((l,i)=>l.rotation.x=step*(i?-1:1));
  });

  critters.forEach(a=>{
    a.phase += dt*a.speed;
    a.animal.position.x = a.homeX+Math.sin(a.phase)*a.range;
    a.animal.position.z = a.homeZ+Math.cos(a.phase*1.3)*a.range*.45;
    a.animal.rotation.y = Math.cos(a.phase)>=0?Math.PI/2:-Math.PI/2;
    a.animal.position.y = Math.abs(Math.sin(a.phase*2))*.04;
  });
}

// ==================== 操作與碰撞 ====================

const keys = new Set();

let phase = 'town';
let walkTime = 0;
let doorOpen = false;
let nearShop = false;
let score = 0;

const hint = document.querySelector('#hint');
const fade = document.querySelector('#fade');
const frame = document.querySelector('#game');
const banner = document.querySelector('#banner');

let activeStore = null;
let returnPosition = null;

function collides(x,z){
  return houses.some(h=>
    Math.abs(x-h.x)<h.w/2+.55 &&
    Math.abs(z-h.z)<h.d/2+.55
  );
}

function closestStore(){
  let best = null;
  let dist = Infinity;

  for(const st of stores){
    const d = Math.hypot(
      hero.position.x-st.x,
      hero.position.z-(st.z+st.d/2+1.2)
    );

    if(d<2.35 && d<dist){
      best = st;
      dist = d;
    }
  }
  return best;
}

// ==================== 進入商店 ====================

function enterStore(st){
  if(phase!=='town'||!st) return;

  activeStore = st;
  returnPosition = hero.position.clone();
  phase = 'interior';

  flowerDisplay.visible = st.title==='FLOWER 花店';
  cafeDisplay.visible = st.title==='CAFE 咖啡廳';
  petDisplay.visible = st.title==='PET 寵物店';

  st.pivot.rotation.y = -Math.PI/2;
  st.doorOpen = true;

  interior.visible = true;

  // 主角放在入口內側，避免一進入就碰到牆
  hero.position.set(100,0,101.6);
  hero.rotation.y = Math.PI;

  // 先將鏡頭放到室內正確位置
  camera.position.set(100,5.2,107.2);
  camera.lookAt(100,1.1,100.8);

  hint.style.display = 'block';

  const messages = {
    'FLOWER 花店':'歡迎來到花店！看看漂亮的花束，走到入口按 E 離開。',
    'CAFE 咖啡廳':'歡迎來到咖啡廳！看看甜點和咖啡，走到入口按 E 離開。',
    'PET 寵物店':'歡迎來到寵物店！有狗狗、貓咪、兔兔和魚缸喔！走到入口按 E 離開。'
  };

  hint.textContent = messages[st.title] || '歡迎光臨！走到入口按 E 離開。';
}

function openShop(){
  if(phase!=='town') return;

  if(nearShop){
    phase = 'enter';
    doorOpen = true;
    hint.textContent = '電玩店門開了！';
    doorPivot.rotation.y = -Math.PI/2;
    return;
  }

  const st = closestStore();
  if(st) enterStore(st);
}

// ==================== 室內互動與離開 ====================

function useInterior(){
  if(phase!=='interior') return;

  // 從室內入口附近離開
  if(hero.position.z>103.8){
    interior.visible = false;
    hero.position.copy(returnPosition);
    phase = 'town';

    activeStore.pivot.rotation.y = 0;
    activeStore.doorOpen = false;
    activeStore = null;

    hint.textContent = '回到小鎮了！繼續逛逛吧。';
    return;
  }

  const messages = {
    'FLOWER 花店':'你挑選了一束漂亮的鮮花！🌷',
    'CAFE 咖啡廳':'咖啡做好了！享受悠閒的午後時光 ☕',
    'PET 寵物店':'店裡的小動物開心地跑來和你玩！🐾'
  };

  hint.textContent = messages[activeStore.title]+' 走到入口按 E 離開。';
}

// ==================== 鍵盤與手機控制 ====================

addEventListener('keydown',e=>{
  const key = e.key.toLowerCase();
  keys.add(key);

  if(['arrowup','arrowdown','arrowleft','arrowright',' '].includes(key)){
    e.preventDefault();
  }

  if(key==='e'){
    if(phase==='interior') useInterior();
    else openShop();
  }
});

addEventListener('keyup',e=>{
  keys.delete(e.key.toLowerCase());
});

document.querySelectorAll('[data-key]').forEach(b=>{
  const k = b.dataset.key.toLowerCase();

  b.addEventListener('pointerdown',e=>{
    e.preventDefault();
    keys.add(k);
  });

  ['pointerup','pointercancel','pointerleave'].forEach(ev=>{
    b.addEventListener(ev,()=>keys.delete(k));
  });
});

document.querySelector('#openTouch').addEventListener('click',()=>{
  if(phase==='interior') useInterior();
  else openShop();
});

// ==================== 主角移動 ====================

function updateHero(dt){
  let dx = 0;
  let dz = 0;

  if(keys.has('arrowup')||keys.has('w')) dz -= 1;
  if(keys.has('arrowdown')||keys.has('s')) dz += 1;
  if(keys.has('arrowleft')||keys.has('a')) dx -= 1;
  if(keys.has('arrowright')||keys.has('d')) dx += 1;

  const moving = dx||dz;

  if(moving && (phase==='town'||phase==='interior')){
    const len = Math.hypot(dx,dz);
    dx /= len;
    dz /= len;

    hero.rotation.y = Math.atan2(dx,dz);
    walkTime += dt*9;

    const speed = 5.2*dt;
    const nx = hero.position.x+dx*speed;
    const nz = hero.position.z+dz*speed;

    if(phase==='interior'){
      hero.position.x = THREE.MathUtils.clamp(nx,96.2,103.8);
      hero.position.z = THREE.MathUtils.clamp(nz,96.2,104.35);
    }else{
      if(Math.abs(nx)<19.2&&!collides(nx,hero.position.z)){
        hero.position.x = nx;
      }
      if(Math.abs(nz)<19.2&&!collides(hero.position.x,nz)){
        hero.position.z = nz;
      }
    }

    arms.forEach((a,i)=>{
      a.rotation.x = Math.sin(walkTime+i*Math.PI)*.7;
    });

    legs.forEach((l,i)=>{
      l.rotation.x = Math.sin(walkTime+i*Math.PI)*.8;
    });

  }else{
    arms.forEach(a=>a.rotation.x=0);
    legs.forEach(l=>l.rotation.x=0);
  }

  if(phase==='interior'){
    hero.position.x = THREE.MathUtils.clamp(hero.position.x,96.2,103.8);
    hero.position.z = THREE.MathUtils.clamp(hero.position.z,96.2,104.35);
  }

  nearShop = Math.hypot(
    hero.position.x-shop.x,
    hero.position.z-(shop.z+shop.d/2+1.2)
  )<2.2;

  if(phase==='town'){
    const st = closestStore();

    hint.textContent = nearShop
      ? '按 E 開門進入電玩店'
      : st
        ? `靠近${st.title}，按 E 進入`
        : '方向鍵／WASD 移動，探索小鎮各間店鋪';
  }

  if(phase==='enter'){
    hero.position.z -= dt*2.7;

    if(hero.position.z<shop.z+shop.d/2-.4){
      phase = 'fade';
      fade.style.display = 'block';

      setTimeout(()=>{
        frame.style.display = 'block';
        phase = 'game';
        fade.style.display = 'none';
        frame.contentWindow.focus();
        hint.style.display = 'none';
      },500);
    }
  }

  if(phase==='exit'){
    hero.position.z += dt*3.5;

    if(hero.position.z>shop.z+shop.d/2+2){
      phase = 'town';
      doorPivot.rotation.y = 0;
      doorOpen = false;

      banner.style.display = 'block';
      banner.textContent = `闖關完成！得分 ${score} / 3`;

      setTimeout(()=>banner.style.display='none',5000);
      hint.style.display = 'block';
    }
  }
}

// ==================== 電玩店通關訊息 ====================

addEventListener('message',e=>{
  if(
    phase==='game' &&
    e.source===frame.contentWindow &&
    e.data &&
    e.data.type==='game-cleared'
  ){
    score = Number(e.data.score)||0;
    frame.style.display = 'none';
    hint.style.display = 'block';
    phase = 'exit';

    hero.position.set(
      shop.x,
      0,
      shop.z+shop.d/2-.6
    );

    hero.rotation.y = Math.PI;

    arms.forEach(a=>a.rotation.z=-.8);
    doorPivot.rotation.y = -Math.PI/2;

    hint.textContent = '主角正在從電玩店跑出來！';
  }
});

// ==================== 相機跟隨 ====================

function followCamera(){
  if(phase==='interior'){
    // 室內固定斜俯視鏡頭，確保不會跑到牆外
    const target = new THREE.Vector3(
      hero.position.x,
      hero.position.y+5.4,
      hero.position.z+5.8
    );

    camera.position.lerp(target,.16);

    camera.lookAt(
      hero.position.x,
      hero.position.y+1,
      hero.position.z-1
    );

  }else{
    const offset = new THREE.Vector3(0,7,10)
      .applyAxisAngle(new THREE.Vector3(0,1,0),hero.rotation.y);

    const target = hero.position.clone().add(offset);
    camera.position.lerp(target,.09);

    camera.lookAt(
      hero.position.x,
      hero.position.y+1.1,
      hero.position.z
    );
  }
}

// ==================== 遊戲主迴圈 ====================

const clock = new THREE.Clock();

function animate(){
  requestAnimationFrame(animate);

  const dt = Math.min(clock.getDelta(),.05);

  if(
    phase==='town'||
    phase==='enter'||
    phase==='interior'||
    phase==='exit'
  ){
    updateHero(dt);
  }

  updateTownLife(dt);
  followCamera();
  renderer.render(scene,camera);
}

hero.position.set(0,0,4);
animate();

// ==================== 視窗大小調整 ====================

addEventListener('resize',()=>{
  camera.aspect = innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
});

</script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:50:53）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
