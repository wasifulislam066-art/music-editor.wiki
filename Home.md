Welcome to the music-editor wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Chittagong 3D Drivable Demo</title>
<style>
  body { margin:0; overflow:hidden; background:#000; }
  #hud {
    position:absolute; top:10px; left:10px;
    color:#fff; font-family:Arial, sans-serif;
    background:rgba(0,0,0,0.5); padding:8px; border-radius:6px;
  }
  canvas { display:block; }
</style>
</head>
<body>
<div id="hud">
  🏙️ Chittagong City Demo <br>
  WASD = Move Player | Mouse = Look <br>
  Arrow Keys = Drive Vehicle | Click screen to lock mouse
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.157.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.157.0/examples/js/loaders/GLTFLoader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.157.0/examples/js/controls/PointerLockControls.js"></script>

<script>
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb);

// Camera
const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 2000);
camera.position.set(0,5,20);

// Renderer
const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Lights
scene.add(new THREE.HemisphereLight(0xffffff, 0x444444, 1));
const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
dirLight.position.set(50,100,50);
scene.add(dirLight);

// Controls
const controls = new THREE.PointerLockControls(camera, document.body);
document.body.addEventListener('click', ()=>controls.lock());

// Ground
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(2000,2000),
  new THREE.MeshPhongMaterial({color:0x228B22})
);
ground.rotation.x = -Math.PI/2;
scene.add(ground);

// Loader
const loader = new THREE.GLTFLoader();

// Load City Block
loader.load("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/City/glTF/City.gltf",
  gltf=>{
    const city = gltf.scene;
    city.scale.set(10,10,10);
    city.position.set(0,0,0);
    scene.add(city);
  });

// Mosque
loader.load("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Temple/glTF/Temple.gltf",
  gltf=>{
    const mosque = gltf.scene;
    mosque.scale.set(5,5,5);
    mosque.position.set(-50,0,0);
    scene.add(mosque);
  });

// Market
loader.load("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Market/glTF/Market.gltf",
  gltf=>{
    const bazar = gltf.scene;
    bazar.scale.set(10,10,10);
    bazar.position.set(50,0,50);
    scene.add(bazar);
  });

// School
loader.load("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/House/glTF/House.gltf",
  gltf=>{
    const school = gltf.scene;
    school.scale.set(10,10,10);
    school.position.set(0,0,-60);
    scene.add(school);
  });

// Vehicles
let vehicles = [];
function loadVehicle(url, scale, posX, posZ){
  loader.load(url, gltf=>{
    const vehicle = gltf.scene;
    vehicle.scale.set(scale,scale,scale);
    vehicle.position.set(posX,0,posZ);
    vehicle.userData = {velocity:0, turning:0};
    scene.add(vehicle);
    vehicles.push(vehicle);
  });
}

// Car
loadVehicle("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/CesiumMilkTruck/glTF/CesiumMilkTruck.gltf", 2, 20, 20);
// Auto / Rickshaw (reuse car placeholder)
loadVehicle("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/CesiumMilkTruck/glTF/CesiumMilkTruck.gltf", 1.5, -20, 30);
// Bus
loadVehicle("https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/CesiumMilkTruck/glTF/CesiumMilkTruck.gltf", 3, 40, -20);

// Player placeholder
const player = new THREE.Mesh(
  new THREE.CapsuleGeometry(1,2,4,8),
  new THREE.MeshPhongMaterial({color:0xff0000})
);
scene.add(player);

// Player Movement
const keys={};
document.addEventListener("keydown", e=>keys[e.key.toLowerCase()]=true);
document.addEventListener("keyup", e=>keys[e.key.toLowerCase()]=false);

// Vehicle Driving Controls
document.addEventListener("keydown", e=>{
  switch(e.key){
    case "ArrowUp": vehicles.forEach(v=>v.userData.velocity=0.5); break;
    case "ArrowDown": vehicles.forEach(v=>v.userData.velocity=-0.3); break;
    case "ArrowLeft": vehicles.forEach(v=>v.userData.turning=0.03); break;
    case "ArrowRight": vehicles.forEach(v=>v.userData.turning=-0.03); break;
  }
});
document.addEventListener("keyup", e=>{
  switch(e.key){
    case "ArrowUp":
    case "ArrowDown": vehicles.forEach(v=>v.userData.velocity=0); break;
    case "ArrowLeft":
    case "ArrowRight": vehicles.forEach(v=>v.userData.turning=0); break;
  }
});

function animate(){
  requestAnimationFrame(animate);

  if(controls.isLocked){
    const speed = 0.3;
    if(keys['w']) controls.moveForward(speed);
    if(keys['s']) controls.moveForward(-speed);
    if(keys['a']) controls.moveRight(-speed);
    if(keys['d']) controls.moveRight(speed);
  }

  // Update vehicles
  vehicles.forEach(v=>{
    v.rotation.y += v.userData.turning;
    v.translateZ(v.userData.velocity);
  });

  renderer.render(scene, camera);
}
animate();

window.addEventListener("resize", ()=>{
  camera.aspect=window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>
</body>
</html>`[text](url)`