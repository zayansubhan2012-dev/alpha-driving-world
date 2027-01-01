<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ALPHA DRIVING WORLD</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    html, body { width: 100%; height: 100%; overflow: hidden; background: #050811; font-family: system-ui, -apple-system, sans-serif; color: #f8fafc; }
    #c { width: 100%; height: 100%; display: block; touch-action: none; }
    #speedLines {
      position: fixed; inset: 0; pointer-events: none; z-index: 5; opacity: 0;
      background: radial-gradient(circle at center, transparent 46%, rgba(56, 189, 248, 0.22) 82%, rgba(2, 132, 199, 0.45) 100%);
      transition: opacity 0.12s ease;
    }
    #hud { position: fixed; inset: 0; pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; padding: 14px; z-index: 10; }
    .row { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
    .pill { pointer-events: auto; background: rgba(7, 12, 24, 0.8); border: 1px solid rgba(56, 189, 248, 0.32); backdrop-filter: blur(10px); border-radius: 12px; padding: 8px 12px; font-size: 12px; }
    .title { font-weight: 900; letter-spacing: 0.08em; color: #38bdf8; }
    .speed { font-size: 32px; font-weight: 900; line-height: 1; }
    .unit { font-size: 10px; color: #94a3b8; }
    .btns { display: flex; gap: 8px; flex-wrap: wrap; }
    button { pointer-events: auto; cursor: pointer; border: 1px solid rgba(56, 189, 248, 0.45); background: rgba(15, 23, 42, 0.9); color: #f8fafc; border-radius: 10px; padding: 8px 12px; font-size: 12px; font-weight: 700; }
    button.active { background: #0284c7; border-color: #7dd3fc; }
    #garage { position: fixed; right: 14px; top: 72px; width: 256px; background: rgba(7, 12, 24, 0.95); border: 1px solid rgba(148, 163, 184, 0.32); border-radius: 14px; padding: 12px; display: none; flex-direction: column; gap: 10px; z-index: 20; }
    #garage.open { display: flex; }
    #garage label { font-size: 11px; color: #cbd5e1; display: flex; justify-content: space-between; margin-bottom: 4px; }
    #garage input[type="range"], #garage input[type="color"], #garage select { width: 100%; }
    #touch { position: fixed; inset: auto 14px 14px 14px; display: none; justify-content: space-between; align-items: flex-end; pointer-events: none; z-index: 15; }
    .pad { display: flex; gap: 8px; pointer-events: auto; }
    .tbtn { width: 56px; height: 56px; border-radius: 14px; font-size: 13px; display: grid; place-items: center; user-select: none; }
    @media (hover: none) and (pointer: coarse) { #touch { display: flex; } }
  </style>
</head>
<body>
  <canvas id="c"></canvas>
  <div id="speedLines"></div>

  <div id="hud">
    <div class="row">
      <div class="pill">
        <div class="title">ALPHA DRIVING WORLD</div>
        <div id="zone">Zone: Highway Ring</div>
      </div>
      <div class="btns">
        <button id="btnGarage">Garage (G)</button>
        <button id="btnTime">Mood: Neon</button>
        <button id="btnCam">Cam (C)</button>
        <button id="btnQuality" class="active">Qual: Med</button>
      </div>
    </div>

    <div class="row">
      <div class="pill">
        <div>Score: <strong id="score">0</strong></div>
        <div>Nitro: <strong id="nitro">100</strong>%</div>
        <div>Near Miss: <strong id="near">0</strong></div>
      </div>
      <div class="pill" style="text-align:right;">
        <div class="speed" id="speed">0</div>
        <div class="unit">KM/H</div>
      </div>
    </div>
  </div>

  <div id="garage">
    <div style="font-weight:800;font-size:13px;color:#38bdf8;">Garage & Tuning</div>
    <div>
      <label>Car Model</label>
      <select id="carModel">
        <option value="hyper">Apex Hyper GT</option>
        <option value="drift">Drift Spec R</option>
        <option value="suv">Titan Rally SUV</option>
      </select>
    </div>
    <div>
      <label>Paint Color</label>
      <input id="carColor" type="color" value="#38bdf8" />
    </div>
    <div>
      <label>Underglow</label>
      <input id="glowColor" type="color" value="#22d3ee" />
    </div>
    <div>
      <label>Top Speed <span id="vSpeed">1.00</span></label>
      <input id="tuneSpeed" type="range" min="0.8" max="1.4" step="0.05" value="1" />
    </div>
    <div>
      <label>Grip / Drift <span id="vGrip">1.00</span></label>
      <input id="tuneGrip" type="range" min="0.7" max="1.3" step="0.05" value="1" />
    </div>
  </div>

  <div id="touch">
    <div class="pad">
      <button class="tbtn" data-k="left">◀</button>
      <button class="tbtn" data-k="right">▶</button>
    </div>
    <div class="pad">
      <button class="tbtn" data-k="nitro">N2O</button>
      <button class="tbtn" data-k="brake">BRK</button>
      <button class="tbtn" data-k="gas">GAS</button>
    </div>
  </div>

  <script type="module">
    import * as THREE from "https://unpkg.com/three@0.160.0/build/three.module.js";

    const STORAGE_KEY = "alpha_driving_world_single_v1";

    const canvas = document.getElementById("c");
    const speedLines = document.getElementById("speedLines");
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: "high-performance" });
    renderer.setSize(innerWidth, innerHeight);
    renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
    renderer.shadowMap.enabled = true;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.24;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x050a16);
    scene.fog = new THREE.FogExp2(0x050a16, 0.0017);

    const camera = new THREE.PerspectiveCamera(65, innerWidth / innerHeight, 0.5, 2400);

    // Environment reflections
    const pmrem = new THREE.PMREMGenerator(renderer);
    const envScene = new THREE.Scene();
    envScene.background = new THREE.Color(0x0d172a);
    const envA = new THREE.Mesh(new THREE.PlaneGeometry(40, 10), new THREE.MeshBasicMaterial({ color: 0x38bdf8 }));
    envA.position.set(0, 15, -22);
    envA.lookAt(0, 0, 0);
    const envB = new THREE.Mesh(new THREE.PlaneGeometry(40, 10), new THREE.MeshBasicMaterial({ color: 0xf472b6 }));
    envB.position.set(24, 12, 14);
    envB.lookAt(0, 0, 0);
    envScene.add(envA, envB);
    scene.environment = pmrem.fromScene(envScene, 0.04).texture;

    // Lighting
    const hemi = new THREE.HemisphereLight(0x93c5fd, 0x1e1b4b, 1.2);
    scene.add(hemi);
    const sun = new THREE.DirectionalLight(0xfff1d6, 2.4);
    sun.position.set(200, 270, 140);
    sun.castShadow = true;
    sun.shadow.mapSize.set(1024, 1024);
    scene.add(sun);

    function makeRoadTexture() {
      const c = document.createElement("canvas");
      c.width = 512;
      c.height = 256;
      const ctx = c.getContext("2d");
      ctx.fillStyle = "#151e2e";
      ctx.fillRect(0, 0, 512, 256);
      ctx.fillStyle = "rgba(255,255,255,0.06)";
      for (let i = 0; i < 1200; i++) ctx.fillRect(Math.random() * 512, Math.random() * 256, 2, 2);
      ctx.fillStyle = "#e2e8f0";
      ctx.fillRect(0, 14, 512, 6);
      ctx.fillRect(0, 236, 512, 6);
      ctx.fillStyle = "#38bdf8";
      for (let x = 20; x < 512; x += 64) ctx.fillRect(x, 124, 34, 8);
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(48, 2);
      return tex;
    }

    function makeBuildingTexture() {
      const c = document.createElement("canvas");
      c.width = 128;
      c.height = 256;
      const ctx = c.getContext("2d");
      ctx.fillStyle = "#1a2538";
      ctx.fillRect(0, 0, 128, 256);
      for (let y = 12; y < 244; y += 16) {
        for (let x = 10; x < 118; x += 20) {
          const lit = Math.random() > 0.35;
          ctx.fillStyle = lit ? (Math.random() > 0.85 ? "#38bdf8" : "#fef08a") : "#0b1220";
          ctx.fillRect(x, y, 12, 9);
        }
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(2, 4);
      return tex;
    }

    // Terrain + Mountain Rim
    const worldLimit = 780;
    const groundGeo = new THREE.PlaneGeometry(2600, 2600, 84, 84);
    groundGeo.rotateX(-Math.PI / 2);
    const gPos = groundGeo.attributes.position;
    for (let i = 0; i < gPos.count; i++) {
      const x = gPos.getX(i);
      const z = gPos.getZ(i);
      const r = Math.hypot(x, z);
      const peak = r > 420
        ? Math.max(0, (r - 420) * 0.24) * (0.55 + 0.45 * Math.sin(x * 0.014) * Math.cos(z * 0.014))
        : 0;
      gPos.setY(i, peak);
    }
    groundGeo.computeVertexNormals();
    const ground = new THREE.Mesh(groundGeo, new THREE.MeshStandardMaterial({ color: 0x152624, roughness: 0.92 }));
    ground.receiveShadow = true;
    scene.add(ground);

    // Ring Highway
    const ringRadius = 240;
    const road = new THREE.Mesh(
      new THREE.RingGeometry(ringRadius - 30, ringRadius + 30, 172),
      new THREE.MeshStandardMaterial({ map: makeRoadTexture(), roughness: 0.32, metalness: 0.25, side: THREE.DoubleSide })
    );
    road.rotation.x = -Math.PI / 2;
    road.position.y = 0.25;
    road.receiveShadow = true;
    scene.add(road);

    // Solid City Buildings + Collision Boxes
    const boxGeo = new THREE.BoxGeometry(1, 1, 1);
    const cityMat = new THREE.MeshStandardMaterial({
      map: makeBuildingTexture(),
      emissiveMap: makeBuildingTexture(),
      emissive: new THREE.Color(0x38bdf8),
      emissiveIntensity: 0.24,
      roughness: 0.35,
      metalness: 0.55
    });
    const buildings = [];
    const buildingCount = 110;
    const cityMesh = new THREE.InstancedMesh(boxGeo, cityMat, buildingCount);
    const dummy = new THREE.Object3D();

    for (let i = 0; i < buildingCount; i++) {
      const angle = (i / buildingCount) * Math.PI * 2;
      const dist = i % 3 === 0 ? 45 + (i % 5) * 22 : ringRadius + 72 + (i % 4) * 32;
      const h = i % 3 === 0 ? 40 + (i % 7) * 18 : 14 + (i % 4) * 10;
      const size = 20;
      const x = Math.cos(angle) * dist;
      const z = Math.sin(angle) * dist;

      dummy.position.set(x, h * 0.5, z);
      dummy.scale.set(size, h, size);
      dummy.rotation.y = 0;
      dummy.updateMatrix();
      cityMesh.setMatrixAt(i, dummy.matrix);

      buildings.push({ x, z, half: size * 0.5 });
    }
    cityMesh.instanceMatrix.needsUpdate = true;
    scene.add(cityMesh);

    // Player Car
    const carGroup = new THREE.Group();
    const bodyMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, metalness: 0.9, roughness: 0.12 });
    const bodyMesh = new THREE.Mesh(new THREE.BoxGeometry(2.25, 0.85, 4.9), bodyMat);
    bodyMesh.position.y = 0.85;
    bodyMesh.castShadow = true;

    const cabinMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.75, 0.62, 2.3),
      new THREE.MeshStandardMaterial({ color: 0x090d16, metalness: 0.95, roughness: 0.06 })
    );
    cabinMesh.position.set(0, 1.52, -0.2);

    const glowMat = new THREE.MeshBasicMaterial({ color: 0x22d3ee });
    const glowMesh = new THREE.Mesh(new THREE.BoxGeometry(2.42, 0.12, 4.6), glowMat);
    glowMesh.position.y = 0.35;

    const tailLightMat = new THREE.MeshBasicMaterial({ color: 0x991b1b });
    const tlL = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.18, 0.1), tailLightMat);
    tlL.position.set(-0.72, 0.92, -2.48);
    const tlR = tlL.clone();
    tlR.position.x = 0.72;

    const flameMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8 });
    const flameL = new THREE.Mesh(new THREE.ConeGeometry(0.25, 2.1, 8), flameMat);
    flameL.rotation.x = -Math.PI / 2;
    flameL.position.set(-0.62, 0.85, -3.3);
    flameL.visible = false;
    const flameR = flameL.clone();
    flameR.position.x = 0.62;

    carGroup.add(bodyMesh, cabinMesh, glowMesh, tlL, tlR, flameL, flameR);
    carGroup.position.set(ringRadius, 0, 0);
    scene.add(carGroup);

    // Traffic
    const traffic = [];
    const trafficColors = [0xf43f5e, 0xf59e0b, 0x10b981, 0xe2e8f0, 0xa855f7];
    for (let i = 0; i < 22; i++) {
      const m = new THREE.Mesh(
        new THREE.BoxGeometry(2.15, 1.18, 4.5),
        new THREE.MeshStandardMaterial({ color: trafficColors[i % trafficColors.length], roughness: 0.28, metalness: 0.58 })
      );
      m.position.y = 0.82;
      scene.add(m);
      traffic.push({ mesh: m, angle: (i / 22) * Math.PI * 2, lane: i % 2 === 0 ? -9 : 9, speed: 0.085 + (i % 4) * 0.02, hitCooldown: 0 });
    }

    // Saved Garage State
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
    const state = {
      model: saved.model || "hyper",
      color: saved.color || "#38bdf8",
      glow: saved.glow || "#22d3ee",
      tuneSpeed: saved.tuneSpeed || 1,
      tuneGrip: saved.tuneGrip || 1,
      speed: 0,
      nitro: 100,
      score: 0,
      nearMiss: 0,
      camMode: 0,
      mood: 0,
      quality: "Med"
    };

    function applyCarModel(model) {
      state.model = model;
      if (model === "hyper") bodyMesh.scale.set(1, 0.85, 1.08);
      if (model === "drift") bodyMesh.scale.set(1.04, 0.94, 0.96);
      if (model === "suv")   bodyMesh.scale.set(1.12, 1.35, 1.02);
    }

    function saveTune() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify({
        model: state.model,
        color: state.color,
        glow: state.glow,
        tuneSpeed: state.tuneSpeed,
        tuneGrip: state.tuneGrip
      }));
    }

    // UI Bindings
    const garageEl = document.getElementById("garage");
    const elModel = document.getElementById("carModel");
    const elColor = document.getElementById("carColor");
    const elGlow = document.getElementById("glowColor");
    const elTuneSpeed = document.getElementById("tuneSpeed");
    const elTuneGrip = document.getElementById("tuneGrip");
    const elVSpeed = document.getElementById("vSpeed");
    const elVGrip = document.getElementById("vGrip");

    elModel.value = state.model;
    elColor.value = state.color;
    elGlow.value = state.glow;
    elTuneSpeed.value = state.tuneSpeed;
    elTuneGrip.value = state.tuneGrip;
    elVSpeed.textContent = state.tuneSpeed.toFixed(2);
    elVGrip.textContent = state.tuneGrip.toFixed(2);
    bodyMat.color.set(state.color);
    glowMat.color.set(state.glow);
    applyCarModel(state.model);

    elModel.onchange = (e) =>
