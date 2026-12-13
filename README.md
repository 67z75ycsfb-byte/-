<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>CS 3D: Zhiguli Edition</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #111;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            touch-action: none;
        }
        #game-container {
            position: relative;
            width: 100%;
            height: 100%;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        #hud {
            position: absolute;
            top: 15px;
            left: 15px;
            right: 15px;
            display: flex;
            justify-content: space-between;
            color: #fff;
            font-weight: bold;
            font-size: 15px;
            text-shadow: 1px 1px 2px #000;
            pointer-events: none;
            z-index: 10;
        }
        .hud-box {
            background: rgba(0, 0, 0, 0.55);
            padding: 6px 12px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.25);
        }
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 16px;
            height: 16px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 10;
        }
        #crosshair::before, #crosshair::after {
            content: '';
            position: absolute;
            background: #00ff00;
        }
        #crosshair::before { top: 7px; left: 0; width: 16px; height: 2px; }
        #crosshair::after { top: 0; left: 7px; width: 2px; height: 16px; }

        /* Прицел AWP */
        #sniper-scope {
            display: none;
            position: absolute;
            inset: 0;
            background: radial-gradient(circle, transparent 28%, rgba(0, 0, 0, 0.96) 32%);
            pointer-events: none;
            z-index: 9;
        }
        #sniper-scope::before, #sniper-scope::after {
            content: '';
            position: absolute;
            background: rgba(0, 0, 0, 0.85);
        }
        #sniper-scope::before { top: 50%; left: 0; width: 100%; height: 2px; }
        #sniper-scope::after { left: 50%; top: 0; width: 2px; height: 100%; }

        /* Сенсорное управление */
        #joystick-zone {
            position: absolute;
            bottom: 30px;
            left: 30px;
            width: 120px;
            height: 120px;
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            z-index: 20;
        }
        #joystick-knob {
            position: absolute;
            top: 35px;
            left: 35px;
            width: 50px;
            height: 50px;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 50%;
            pointer-events: none;
        }
        #look-zone {
            position: absolute;
            top: 0;
            right: 0;
            width: 55%;
            height: 100%;
            z-index: 15;
        }
        .action-btn {
            position: absolute;
            background: rgba(255, 255, 255, 0.2);
            border: 2px solid rgba(255, 255, 255, 0.4);
            color: white;
            font-weight: bold;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 25;
            cursor: pointer;
        }
        .action-btn:active {
            background: rgba(255, 255, 255, 0.5);
        }
        #btn-fire {
            bottom: 40px;
            right: 35px;
            width: 80px;
            height: 80px;
            background: rgba(220, 50, 50, 0.55);
            border-color: rgba(255, 100, 100, 0.85);
            font-size: 15px;
        }
        #btn-jump {
            bottom: 135px;
            right: 45px;
            width: 55px;
            height: 55px;
            font-size: 11px;
        }
        #btn-weapon {
            bottom: 50px;
            right: 130px;
            width: 60px;
            height: 60px;
            font-size: 11px;
        }
        #btn-scope {
            bottom: 125px;
            right: 125px;
            width: 52px;
            height: 52px;
            font-size: 11px;
            display: none;
            background: rgba(46, 134, 193, 0.55);
        }
        #start-overlay {
            position: absolute;
            inset: 0;
            background: rgba(0, 0, 0, 0.88);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
            z-index: 100;
            text-align: center;
            padding: 20px;
        }
        #start-btn {
            margin-top: 20px;
            padding: 15px 40px;
            font-size: 20px;
            font-weight: bold;
            background: #e67e22;
            color: white;
            border: none;
            border-radius: 12px;
            cursor: pointer;
        }
        #damage-flash {
            position: absolute;
            inset: 0;
            background: rgba(255, 0, 0, 0.4);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.15s;
            z-index: 5;
        }
    </style>
    <script src="https://cloudflare.com"></script>
</head>
<body>

<div id="game-container">
    <div id="damage-flash"></div>
    <div id="sniper-scope"></div>
    <div id="hud">
        <div class="hud-box">HP: <span id="hp-val">100</span></div>
        <div class="hud-box">Оружие: <span id="weapon-val">AK-47</span></div>
        <div class="hud-box">Счёт: <span id="score-val">0</span></div>
    </div>
    <div id="crosshair"></div>

    <div id="look-zone"></div>
    <div id="joystick-zone"><div id="joystick-knob"></div></div>
    
    <button type="button" id="btn-fire" class="action-btn">ОГОНЬ</button>
    <button type="button" id="btn-jump" class="action-btn">ПРЫЖОК</button>
    <button type="button" id="btn-weapon" class="action-btn">СМЕНА</button>
    <button type="button" id="btn-scope" class="action-btn">ЗУМ</button>

    <div id="start-overlay">
        <h1>CS 3D: ЖИГУЛИ (Mirage)</h1>
        <p>Слева — движение, справа — обзор.<br>Оружие: AK-47, AWP (с зумом) и Glock-18.</p>
        <button type="button" id="start-btn">ИГРАТЬ</button>
    </div>
</div>

<script>
    // --- АУДИО ---
    let audioCtx = null;
    function initAudio() {
        if (!audioCtx) {
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
            audioCtx.resume();
        }
    }

    function playShootSound(weapon) {
        if (!audioCtx) return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        
        if (weapon === 'AWP') {
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(110, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(18, audioCtx.currentTime + 0.35);
            gain.gain.setValueAtTime(0.5, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.35);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + 0.35);
        } else {
            const isAK = weapon === 'AK-47';
            osc.type = isAK ? 'sawtooth' : 'square';
            osc.frequency.setValueAtTime(isAK ? 160 : 280, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.12);
            gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.12);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + 0.12);
        }
    }

    // --- THREE.JS ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xd2b48c);
    scene.fog = new THREE.FogExp2(0xd2b48c, 0.025);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 100);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    document.getElementById('game-container').appendChild(renderer.domElement);

    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xfff0dd, 0.8);
    dirLight.position.set(20, 40, 20);
    scene.add(dirLight);

    // Пол
    const floorGeo = new THREE.PlaneGeometry(100, 100);
    const floorMat = new THREE.MeshLambertMaterial({ color: 0xc2a378 });
    const floor = new THREE.Mesh(floorGeo, floorMat);
    floor.rotation.x = -Math.PI / 2;
    scene.add(floor);

    // Препятствия и стены
    const obstacles = [];
    const wallMat = new THREE.MeshLambertMaterial({ color: 0xdfb98a });
    const crateMat = new THREE.MeshLambertMaterial({ color: 0x8b5a2b });

    function addBox(x, y, z, w, h, d, mat) {
Используйте код с осторожностью.
const geo = new THREE.BoxGeometry(w, h, d);
const mesh = new THREE.Mesh(geo, mat);
mesh.position.set(x, y, z);
scene.add(mesh);
obstacles.push({
minX: x - w / 2, maxX: x + w / 2,
minZ: z - d / 2, maxZ: z + d / 2,
mesh: mesh
});
return mesh;
}
addBox(0, 3, -45, 90, 6, 2, wallMat);
addBox(0, 3, 45, 90, 6, 2, wallMat);
addBox(-45, 3, 0, 2, 6, 90, wallMat);
addBox(45, 3, 0, 2, 6, 90, wallMat);
addBox(-12, 2.5, -10, 14, 5, 2, wallMat);
addBox(12, 2.5, 8, 2, 5, 16, wallMat);
addBox(0, 2.5, 20, 18, 5, 2, wallMat);
addBox(-20, 2.5, 12, 2, 5, 14, wallMat);
addBox(-5, 1, -4, 2, 2, 2, crateMat);
addBox(6, 1, -15, 2.5, 2, 2.5, crateMat);
// --- 3D МОДЕЛЬ ЖИГУЛИ ---
function createZhiguli(x, z, rotY, colorHex) {
const car = new THREE.Group();
const bodyMat = new THREE.MeshLambertMaterial({ color: colorHex });
const glassMat = new THREE.MeshLambertMaterial({ color: 0x223344 });
const wheelMat = new THREE.MeshLambertMaterial({ color: 0x1a1a1a });
const chromeMat = new THREE.MeshLambertMaterial({ color: 0xcccccc });
const chassis = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.65, 4.1), bodyMat);
chassis.position.y = 0.55;
car.add(chassis);
const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.55, 2.1), bodyMat);
cabin.position.set(0, 1.15, -0.1);
car.add(cabin);
const glass = new THREE.Mesh(new THREE.BoxGeometry(1.62, 0.45, 2.14), glassMat);
glass.position.set(0, 1.15, -0.1);
car.add(glass);
const frontBumper = new THREE.Mesh(new THREE.BoxGeometry(1.88, 0.15, 0.2), chromeMat);
frontBumper.position.set(0, 0.45, 2.1);
car.add(frontBumper);
const rearBumper = new THREE.Mesh(new THREE.BoxGeometry(1.88, 0.15, 0.2), chromeMat);
rearBumper.position.set(0, 0.45, -2.1);
car.add(rearBumper);
const wheelGeo = new THREE.CylinderGeometry(0.32, 0.32, 0.22, 12);
wheelGeo.rotateZ(Math.PI / 2);
const wheelPositions = [
[-0.85, 0.32, 1.3],
[0.85, 0.32, 1.3],
[-0.85, 0.32, -1.3],
[0.85, 0.32, -1.3]
];
wheelPositions.forEach(pos => {
const w = new THREE.Mesh(wheelGeo, wheelMat);
w.position.set(pos[0], pos[1], pos[2]);
car.add(w);
});
car.position.set(x, 0, z);
car.rotation.y = rotY;
scene.add(car);
const sizeX = Math.abs(Math.cos(rotY)) * 1.9 + Math.abs(Math.sin(rotY)) * 4.2;
const sizeZ = Math.abs(Math.sin(rotY)) * 1.9 + Math.abs(Math.cos(rotY)) * 4.2;
obstacles.push({
minX: x - sizeX / 2, maxX: x + sizeX / 2,
minZ: z - sizeZ / 2, maxZ: z + sizeZ / 2,
mesh: car
});
}
createZhiguli(4, -2, 0.4, 0xb22222);
createZhiguli(-14, 4, -0.8, 0xf5f5dc);
createZhiguli(18, -18, 1.2, 0x2e5a88);
// --- ОРУЖИЕ ---
const weaponGroup = new THREE.Group();
const gunBody = new THREE.Mesh(
new THREE.BoxGeometry(0.08, 0.1, 0.55),
new THREE.MeshLambertMaterial({ color: 0x2b2b2b })
);
const gunWood = new THREE.Mesh(
new THREE.BoxGeometry(0.07, 0.08, 0.25),
new THREE.MeshLambertMaterial({ color: 0x8b4513 })
);
gunWood.position.set(0, -0.02, 0.15);
weaponGroup.add(gunBody, gunWood);
weaponGroup.position.set(0.25, -0.22, -0.45);
camera.add(weaponGroup);
scene.add(camera);
const weapons = ['AK-47', 'AWP', 'Glock-18'];
let weaponIndex = 0;
let currentWeapon = weapons[0];
let isScoped = false;
// --- БОТЫ ---
const bots = [];
const botMat = new THREE.MeshLambertMaterial({ color: 0x3b4d3b });
const headMat = new THREE.MeshLambertMaterial({ color: 0xd9a077 });
function spawnBot(x, z) {
const botGroup = new THREE.Group();
const body = new THREE.Mesh(new THREE.BoxGeometry(0.7, 1.3, 0.4), botMat);
body.position.y = 0.65;
const head = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.35, 0.35), headMat);
head.position.y = 1.5;
botGroup.add(body, head);
botGroup.position.set(x, 0, z);
scene.add(botGroup);
bots.push({
mesh: botGroup,
hp: 100,
dir: Math.random() * Math.PI * 2,
moveTimer: 0,
shootCooldown: 1.5 + Math.random() * 2
});
}
for (let i = 0; i < 6; i++) {
spawnBot((Math.random() - 0.5) * 60, (Math.random() - 0.5) * 60);
}
// --- ИГРОК ---
const player = {
pos: new THREE.Vector3(0, 1.7, 12),
velY: 0,
yaw: 0,
pitch: 0,
hp: 100,
score: 0,
grounded: true
};
function checkCollision(x, z, radius = 0.6) {
for (let obs of obstacles) {
if (x + radius > obs.minX && x - radius < obs.maxX &&
z + radius > obs.minZ && z - radius < obs.maxZ) {
return true;
}
}
return false;
}
const raycaster = new THREE.Raycaster();
function hasLineOfSight(fromPos, toPos) {
const dir = new THREE.Vector3().subVectors(toPos, fromPos);
const dist = dir.length();
dir.normalize();
raycaster.set(fromPos, dir);
const wallMeshes = obstacles.map(o => o.mesh);
const intersects = raycaster.intersectObjects(wallMeshes, true);
if (intersects.length > 0 && intersects[0].distance < dist) {
return false;
}
return true;
}
// --- СЕНСОРНОЕ УПРАВЛЕНИЕ ---
let joyX = 0, joyY = 0;
let joyTouchId = null;
const joyZone = document.getElementById('joystick-zone');
const joyKnob = document.getElementById('joystick-knob');
joyZone.addEventListener('touchstart', e => {
e.preventDefault();
const t = e.changedTouches[0];
joyTouchId = t.identifier;
updateJoystick(t);
}, { passive: false });
joyZone.addEventListener('touchmove', e => {
e.preventDefault();
for (let t of e.changedTouches) {
if (t.identifier === joyTouchId) updateJoystick(t);
}
}, { passive: false });
function resetJoystick(e) {
for (let t of e.changedTouches) {
if (t.identifier === joyTouchId) {
joyTouchId = null;
joyX = 0; joyY = 0;
joyKnob.style.transform = translate(0px, 0px);
}
}
}
joyZone.addEventListener('touchend', resetJoystick);
joyZone.addEventListener('touchcancel', resetJoystick);
function updateJoystick(touch) {
const rect = joyZone.getBoundingClientRect();
const cx = rect.left + rect.width / 2;
const cy = rect.top + rect.height / 2;
let dx = touch.clientX - cx;
let dy = touch.clientY - cy;
const maxDist = 40;
const dist = Math.hypot(dx, dy);
if (dist > maxDist) {
dx = (dx / dist) * maxDist;
dy = (dy / dist) * maxDist;
}
joyKnob.style.transform = translate(${dx}px, ${dy}px);
joyX = dx / maxDist;
joyY = dy / maxDist;
}
let lookTouchId = null;
let lastLookX = 0, lastLookY = 0;
const lookZone = document.getElementById('look-zone');
lookZone.addEventListener('touchstart', e => {
const t = e.changedTouches[0];
lookTouchId = t.identifier;
lastLookX = t.clientX;
lastLookY = t.clientY;
}, { passive: true });
lookZone.addEventListener('touchmove', e => {
for (let t of e.changedTouches) {
if (t.identifier === lookTouchId) {
const sens = isScoped ? 0.002 : 0.005;
const dx = t.clientX - lastLookX;
const dy = t.clientY - lastLookY;
player.yaw -= dx * sens;
player.pitch -= dy * sens;
player.pitch = Math.max(-Math.PI / 2.2, Math.min(Math.PI / 2.2, player.pitch));
lastLookX = t.clientX;
lastLookY = t.clientY;
}
}
}, { passive: true });
lookZone.addEventListener('touchend', e => {
for (let t of e.changedTouches) {
if (t.identifier === lookTouchId) lookTouchId = null;
}
});
function bindButton(id, action) {
const btn = document.getElementById(id);
let handledByTouch = false;
btn.addEventListener('touchstart', e => {
e.preventDefault();
e.stopPropagation();
handledByTouch = true;
action();
}, { passive: false });
btn.addEventListener('click', e => {
e.preventDefault();
if (!handledByTouch) action();
handledByTouch = false;
});
}
function toggleScope(forceOff = false) {
if (forceOff) {
isScoped = false;
} else if (currentWeapon === 'AWP') {
isScoped = !isScoped;
}
camera.fov = isScoped ? 25 : 75;
camera.updateProjectionMatrix();
document.getElementById('sniper-scope').style.display = isScoped ? 'block' : 'none';
weaponGroup.visible = !isScoped;
}
function fireWeapon() {
initAudio();
playShootSound(currentWeapon);
weaponGroup.position.z = -0.35;
setTimeout(() => { weaponGroup.position.z = -0.45; }, 80);
raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
const botMeshes = bots.map(b => b.mesh);
const wallMeshes = obstacles.map(o => o.mesh);
const wallHits = raycaster.intersectObjects(wallMeshes, true);
const wallDist = wallHits.length > 0 ? wallHits[0].distance : Infinity;
const botHits = raycaster.intersectObjects(botMeshes, true);
if (botHits.length > 0 && botHits[0].distance < wallDist) {
let hitObj = botHits[0].object;
while (hitObj.parent && !bots.find(b => b.mesh === hitObj)) {
hitObj = hitObj.parent;
}
const bot = bots.find(b => b.mesh === hitObj);
if (bot) {
let dmg = 22;
if (currentWeapon === 'AK-47') dmg = 35;
if (currentWeapon === 'AWP') dmg = 100;
bot.hp -= dmg;
if (bot.hp <= 0) {
scene.remove(bot.mesh);
bots.splice(bots.indexOf(bot), 1);
player.score += 1;
document.getElementById('score-val').innerText = player.score;
spawnBot((Math.random() - 0.5) * 60, (Math.random() - 0.5) * 60);
}
}
}
if (currentWeapon === 'AWP' && isScoped) {
toggleScope(true);
}
}
bindButton('btn-fire', fireWeapon);
bindButton('btn-jump', () => {
if (player.grounded) {
player.velY = 6.5;
player.grounded = false;
}
});
bindButton('btn-scope', () => {
toggleScope();
});
bindButton('btn-weapon', () => {
toggleScope(true);
weaponIndex = (weaponIndex + 1) % weapons.length;
currentWeapon = weapons[weaponIndex];
document.getElementById('weapon-val').innerText = currentWeapon;
const scopeBtn = document.getElementById('btn-scope');
if (currentWeapon === 'AK-47') {
gunWood.visible = true;
gunBody.scale.z = 1;
gunBody.material.color.setHex(0x2b2b2b);
scopeBtn.style.display = 'none';
} else if (currentWeapon === 'AWP') {
gunWood.visible = false;
gunBody.scale.z = 1.45;
gunBody.material.color.setHex(0x2e4d2e);
scopeBtn.style.display = 'flex';
} else {
gunWood.visible = false;
gunBody.scale.z = 0.45;
gunBody.material.color.setHex(0x1a1a1a);
scopeBtn.style.display = 'none';
}
});
bindButton('start-btn', () => {
initAudio();
document.getElementById('start-overlay').style.display = 'none';
});
// --- ИГРОВОЙ ЦИКЛ ---
let lastTime = performance.now();
function animate() {
requestAnimationFrame(animate);
const now = performance.now();
const dt = Math.min((now - lastTime) / 1000, 0.1);
lastTime = now;
camera.rotation.order = 'YXZ';
camera.rotation.y = player.yaw;
camera.rotation.x = player.pitch;
const speed = 7.5;
const forward = new THREE.Vector3(-Math.sin(player.yaw), 0, -Math.cos(player.yaw));
const right = new THREE.Vector3(Math.cos(player.yaw), 0, -Math.sin(player.yaw));
const moveX = (forward.x * (-joyY) + right.x * joyX) * speed * dt;
const moveZ = (forward.z * (-joyY) + right.z * joyX) * speed * dt;
if (!checkCollision(player.pos.x + moveX, player.pos.z)) player.pos.x += moveX;
if (!checkCollision(player.pos.x, player.pos.z + moveZ)) player.pos.z += moveZ;
player.velY -= 18 * dt;
player.pos.y += player.velY * dt;
if (player.pos.y <= 1.7) {
player.pos.y = 1.7;
player.velY = 0;
player.grounded = true;
}
camera.position.copy(player.pos);
bots.forEach(bot => {
const botEye = bot.mesh.position.clone().add(new THREE.Vector3(0, 1.4, 0));
const canSee = hasLineOfSight(player.pos, botEye);
bot.mesh.visible = canSee;
bot.moveTimer -= dt;
if (bot.moveTimer <= 0) {
bot.dir = Math.random() * Math.PI * 2;
bot.moveTimer = 1.5 + Math.random() * 2;
}
if (canSee) {
bot.mesh.lookAt(player.pos.x, 0, player.pos.z);
bot.shootCooldown -= dt;
if (bot.shootCooldown <= 0) {
bot.shootCooldown = 1.8;
player.hp -= 10;
document.getElementById('hp-val').innerText = Math.max(0, player.hp);
const flash = document.getElementById('damage-flash');
flash.style.opacity = '1';
setTimeout(() => flash.style.opacity = '0', 150);
if (player.hp <= 0) {
toggleScope(true);
player.hp = 100;
player.score = 0;
player.pos.set(0, 1.7, 12);
document.getElementById('hp-val').innerText = 100;
document.getElementById('score-val').innerText = 0;
}
}
} else {
const bx = bot.mesh.position.x + Math.sin(bot.dir) * 3 * dt;
const bz = bot.mesh.position.z + Math.cos(bot.dir) * 3 * dt;
if (!checkCollision(bx, bz, 0.5)) {
bot.mesh.position.x = bx;
bot.mesh.position.z = bz;
bot.mesh.rotation.y = bot.dir;
} else {
bot.dir += Math.PI / 2;
}
}
});
renderer.render(scene, camera);
}
window.addEventListener('resize', () => {
camera.aspect = window.innerWidth / window.innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(window.innerWidth, window.innerHeight);
});
animate();

