---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:27

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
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
【內容】40×40 草地、十字道路、多棟顏色不同的房子(方塊加四角錐屋頂,多邊形方塊與圓形屋頂)、多棵不同顏色的樹;電玩店是深紫色大房子,屋頂招牌用Canvas Texture 寫「GAME 電玩店」(霓虹粉紅字);主角用方塊身體、球形頭、圓柱手腳組成, 戴紅色帽子,帶著一隻狗遊戲在 game/index.html,數學題目內容寫在 math/index.html
【版面】網頁全螢幕;相機在主角後上方跟隨;提示文字在畫面下方中央;遊戲用全螢幕 iframe 蓋在3D畫面上;過關橫幅在畫面上方中央;手機時左下角放 11-→按鈕、右下角放圓形「E」按鈕,提示文字改放畫面上方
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
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以使用本地的 three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定，隱藏捲軸並避免手機誤觸選取 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "Noto Sans TC", sans-serif;
    }

    /* 3D 畫布填滿整個畫面 */
    #scene-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 畫面下方中央的提示文字（例如：按 E 開門） */
    #prompt-text {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      padding: 10px 22px;
      background: rgba(20, 20, 35, 0.85);
      color: #ffdd57;
      border: 2px solid #ff4da6;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 20;
      display: none;
      pointer-events: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
    }

    /* 過關後在畫面上方中央顯示的橫幅 */
    #clear-banner {
      position: fixed;
      top: 22px;
      left: 50%;
      transform: translateX(-50%);
      padding: 14px 28px;
      background: linear-gradient(135deg, #2b1055, #d4145a);
      color: #ffffff;
      border: 3px solid #ffe066;
      border-radius: 14px;
      font-size: 22px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 30;
      display: none;
      pointer-events: none;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
      white-space: nowrap;
    }

    /* 轉場黑幕：進門時淡入變黑，出來時淡出 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 40;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕蓋在 3D 畫面上的 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 50;
      display: none;
      background: #000000;
    }

    /* 手機觸控控制區：預設在電腦隱藏，小螢幕時顯示 */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    /* 左下角方向鍵容器 */
    #dpad {
      position: fixed;
      bottom: 24px;
      left: 20px;
      width: 150px;
      height: 150px;
      pointer-events: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
    }

    .dpad-btn {
      background: rgba(255, 255, 255, 0.28);
      border: 2px solid rgba(255, 255, 255, 0.75);
      border-radius: 12px;
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      backdrop-filter: blur(4px);
    }

    .dpad-btn:active,
    .dpad-btn.pressed {
      background: rgba(255, 77, 166, 0.75);
      border-color: #ffffff;
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }
    #btn-right { grid-column: 3; grid-row: 2; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: 42px;
      right: 28px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: rgba(255, 77, 166, 0.8);
      border: 3px solid #ffffff;
      color: #ffffff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
    }

    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 221, 87, 0.9);
      color: #2b1055;
    }

    /* 手機尺寸或觸控裝置版面調整 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      /* 手機版將提示文字移到畫面上方，避免被按鈕擋住 */
      #prompt-text {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 72px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="scene-container"></div>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="clear-banner"></div>

  <!-- 黑幕轉場 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 電動玩具遊戲 iframe -->
  <iframe id="game-frame" title="電玩店遊戲"></iframe>

  <!-- 手機虛擬按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button id="btn-up" class="dpad-btn" aria-label="前進">↑</button>
      <button id="btn-left" class="dpad-btn" aria-label="左轉">←</button>
      <button id="btn-down" class="dpad-btn" aria-label="後退">↓</button>
      <button id="btn-right" class="dpad-btn" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================
    // 1. 基本場景、相機與渲染器設定
    // =========================================================
    const container = document.getElementById('scene-container');
    const promptEl = document.getElementById('prompt-text');
    const clearBannerEl = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 建立 3D 場景，並設定天空背景色與柔和霧氣
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 35, 85);

    // 建立透視相機
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    // 建立 WebGL 渲染器並開啟陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 太陽光）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x558855, 0.85);
    hemiLight.position.set(0, 30, 0);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfff5e0, 1.1);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 5;
    sunLight.shadow.camera.far = 70;
    const shadowBound = 24;
    sunLight.shadow.camera.left = -shadowBound;
    sunLight.shadow.camera.right = shadowBound;
    sunLight.shadow.camera.top = shadowBound;
    sunLight.shadow.camera.bottom = -shadowBound;
    scene.add(sunLight);

    // =========================================================
    // 3. 建立 40×40 草地與十字道路
    // =========================================================
    const WORLD_SIZE = 40;
    const HALF_WORLD = WORLD_SIZE / 2 - 0.8; // 保留一點邊界避免主角半身走出草地

    // 40×40 草地
    const grassGeo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE);
    const grassMat = new THREE.MeshStandardMaterial({ color: 0x5cb85c, roughness: 0.95 });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路（南北向 + 東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x44484e, roughness: 0.9 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, WORLD_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(WORLD_SIZE, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.021;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線標記
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xf5f5f5 });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.25, 2), dashMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.25), dashMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // 儲存所有不可穿越的碰撞盒（房子與樹幹）
    const colliders = [];
    function addBoxCollider(x, z, width, depth) {
      colliders.push({
        minX: x - width / 2,
        maxX: x + width / 2,
        minZ: z - depth / 2,
        maxZ: z + depth / 2
      });
    }

    // =========================================================
    // 4. 建立小鎮房子（一般民宅 + 深紫色電玩店）
    // =========================================================

    // 工具函式：建立「方塊 + 四角錐屋頂」房子
    function createPyramidHouse(x, z, w, h, d, wallColor, roofColor, rotY = 0) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 牆壁主體
      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 四角錐屋頂
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, h * 0.65, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.6 })
      );
      roof.position.y = h + (h * 0.65) / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x6e473b })
      );
      door.position.set(0, 1, d / 2 + 0.04);
      group.add(door);

      // 兩扇亮色窗戶
      const winMat = new THREE.MeshStandardMaterial({ color: 0xaee6ff, emissive: 0x224466, emissiveIntensity: 0.35 });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.12), winMat);
      winL.position.set(-w * 0.28, h * 0.62, d / 2 + 0.04);
      group.add(winL);
      const winR = winL.clone();
      winR.position.x = w * 0.28;
      group.add(winR);

      scene.add(group);
      // 記錄碰撞區域（預留一點寬容度）
      addBoxCollider(x, z, w + 0.6, d + 0.6);
    }

    // 工具函式：建立「多邊形主體 + 圓形屋頂」房子
    function createRoundRoofHouse(x, z, radius, h, sides, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 多邊形柱狀主體
      const wall = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, h, sides),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 圓頂（半球體）
      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(radius * 1.05, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.55 })
      );
      roof.position.y = h;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.15),
        new THREE.MeshStandardMaterial({ color: 0x5d4037 })
      );
      door.position.set(0, 1, radius * 0.92);
      group.add(door);

      scene.add(group);
      addBoxCollider(x, z, radius * 2 + 0.5, radius * 2 + 0.5);
    }

    // 擺放多棟不同顏色與造型的房子
    createPyramidHouse(-10, -10, 5.5, 4.2, 5.2, 0xffd166, 0xd65a31, 0);        // 黃牆橘頂
    createPyramidHouse(11, 10, 5.2, 4.0, 5.0, 0x90e0ef, 0x1d3557, Math.PI);   // 藍牆深藍頂
    createRoundRoofHouse(-10.5, 10.5, 3.0, 4.0, 6, 0xf8c8dc, 0xc8553d);       // 粉紅六角形圓頂屋

    // ---- 重點建築：深紫色「GAME 電玩店」 ----
    const arcadePos = new THREE.Vector3(10, 0, -9);
    const arcadeW = 7.4;
    const arcadeH = 5.4;
    const arcadeD = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.copy(arcadePos);
    scene.add(arcadeGroup);

    // 電玩店深紫色主體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
      new THREE.MeshStandardMaterial({ color: 0x3b185f, roughness: 0.55, metalness: 0.15 })
    );
    arcadeBody.position.y = arcadeH / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 屋頂裝飾邊條（霓虹粉紅）
    const roofTrim = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW + 0.4, 0.35, arcadeD + 0.4),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, emissive: 0xff2e93, emissiveIntensity: 0.65 })
    );
    roofTrim.position.y = arcadeH + 0.17;
    arcadeGroup.add(roofTrim);

    // 使用 Canvas Texture 製作屋頂招牌「GAME 電玩店」（霓虹粉紅字）
    const signCanvas = document.createElement('canvas');
    signCanvas.width = 512;
    signCanvas.height = 160;
    const sctx = signCanvas.getContext('2d');
    sctx.fillStyle = '#18082b';
    sctx.fillRect(0, 0, 512, 160);
    sctx.strokeStyle = '#ff2e93';
    sctx.lineWidth = 10;
    sctx.strokeRect(8, 8, 496, 144);
    sctx.font = 'bold 68px "Microsoft JhengHei", sans-serif';
    sctx.textAlign = 'center';
    sctx.textBaseline = 'middle';
    sctx.shadowColor = '#ff2e93';
    sctx.shadowBlur = 22;
    sctx.fillStyle = '#ff5db1';
    sctx.fillText('GAME 電玩店', 256, 82);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(5.8, 1.8, 0.35),
      [
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshBasicMaterial({ map: signTexture }), // 正面貼招牌圖
        new THREE.MeshStandardMaterial({ color: 0x240b36 })
      ]
    );
    signBoard.position.set(0, arcadeH + 1.25, arcadeD / 2 - 0.15);
    arcadeGroup.add(signBoard);

    // 門口深色內襯（門打開後看起來有店內空間）
    const doorwayBack = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.7),
      new THREE.MeshBasicMaterial({ color: 0x0d0418 })
    );
    doorwayBack.position.set(0, 1.35, arcadeD / 2 + 0.02);
    arcadeGroup.add(doorwayBack);

    // 門的旋轉軸心（放在門的左邊，讓門能「繞著門邊轉開」）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-0.95, 0, arcadeD / 2 + 0.06);
    arcadeGroup.add(doorPivot);

    const arcadeDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.9, 2.7, 0.16),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, roughness: 0.4, metalness: 0.3 })
    );
    arcadeDoorMesh.position.set(0.95, 1.35, 0);
    arcadeDoorMesh.castShadow = true;
    doorPivot.add(arcadeDoorMesh);

    // 金色門把
    const doorKnob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffdd57, metalness: 0.7, roughness: 0.2 })
    );
    doorKnob.position.set(1.65, 1.3, 0.12);
    doorPivot.add(doorKnob);

    // 電玩店兩側的霓虹裝飾窗
    const arcadeWinMat = new THREE.MeshStandardMaterial({
      color: 0x00f5d4,
      emissive: 0x00c2a8,
      emissiveIntensity: 0.6
    });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.3, 1.3, 0.12), arcadeWinMat);
    aWinL.position.set(-2.3, 2.6, arcadeD / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.3;
    arcadeGroup.add(aWinR);

    // 電玩店門口的世界座標（用來判斷 2 公尺內與進出門動畫）
    const doorWorldPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 + 0.6
    );
    const insideDoorPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 - 0.8
    );

    // 電玩店碰撞盒
    addBoxCollider(arcadePos.x, arcadePos.z, arcadeW + 0.5, arcadeD + 0.4);

    // =========================================================
    // 5. 建立多棵不同顏色的樹
    // =========================================================
    function createTree(x, z, foliageColor, scale = 1) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.setScalar(scale);

      // 樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.22, 0.3, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x6f4e37, roughness: 0.9 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      // 樹冠（圓錐 + 圓球混搭更豐富）
      const leaves = new THREE.Mesh(
        new THREE.DodecahedronGeometry(1.25, 0),
        new THREE.MeshStandardMaterial({ color: foliageColor, roughness: 0.8 })
      );
      leaves.position.y = 2.5;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      addBoxCollider(x, z, 0.8 * scale, 0.8 * scale);
    }

    createTree(-16, -4, 0x2e8b57, 1.1);
    createTree(-15, -16, 0x3cb371, 0.95);
    createTree(-4, -15, 0xff9f1c, 1.0);   // 秋天橘色樹
    createTree(16, -15, 0x228b22, 1.15);
    createTree(16, -4, 0x66bb6a, 0.9);
    createTree(16, 15, 0xff70a6, 1.05);   // 粉色櫻花樹
    createTree(-16, 15, 0x2b9348, 1.1);
    createTree(-4, 15, 0x80b918, 0.95);

    // =========================================================
    // 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽子）與小狗
    // =========================================================
    const player = new THREE.Group();
    player.position.set(0, 0, 8); // 初始位置在十字路口南邊
    player.rotation.y = Math.PI;  // 面向北方（-Z 方向）
    scene.add(player);

    // 身體（方塊）
    const body = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.9, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3a86ff })
    );
    body.position.y = 1.15;
    body.castShadow = true;
    player.add(body);

    // 頭部（球形）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdcb0 })
    );
    head.position.y = 1.92;
    head.castShadow = true;
    player.add(head);

    // 眼睛（幫助看出正面方向）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x222222 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeL.position.set(-0.12, 1.95, 0.31);
    player.add(eyeL);
    const eyeR = eyeL.clone();
    eyeR.position.x = 0.12;
    player.add(eyeR);

    // 紅色帽子（帽冠 + 帽沿）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.6 });
    const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.33, 0.37, 0.28, 16), hatMat);
    hatCrown.position.y = 2.24;
    hatCrown.castShadow = true;
    player.add(hatCrown);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.46, 0.06, 16), hatMat);
    hatBrim.position.set(0, 2.13, 0.08);
    player.add(hatBrim);

    // 建立手腳旋轉軸心，方便走路時前後擺動
    const limbGeo = new THREE.CylinderGeometry(0.11, 0.1, 0.72, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0x3a86ff });
    const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.52, 0);
    const leftArm = new THREE.Mesh(limbGeo, armMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.52, 0);
    const rightArm = new THREE.Mesh(limbGeo, armMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.72, 0);
    const leftLeg = new THREE.Mesh(limbGeo, legMat);
    leftLeg.position.y = -0.36;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.72, 0);
    const rightLeg = new THREE.Mesh(limbGeo, legMat);
    rightLeg.position.y = -0.36;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    // ---- 跟著主角的小狗 ----
    const dog = new THREE.Group();
    dog.position.set(1.2, 0, 8.6);
    scene.add(dog);

    const dogFur = new THREE.MeshStandardMaterial({ color: 0xd4a373, roughness: 0.85 });
    const dogBody = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.34, 0.7), dogFur);
    dogBody.position.y = 0.35;
    dogBody.castShadow = true;
    dog.add(dogBody);

    const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.3, 0.32), dogFur);
    dogHead.position.set(0, 0.56, 0.32);
    dogHead.castShadow = true;
    dog.add(dogHead);

    const dogNose = new THREE.Mesh(
      new THREE.SphereGeometry(0.05, 8, 8),
      new THREE.MeshBasicMaterial({ color: 0x111111 })
    );
    dogNose.position.set(0, 0.53, 0.5);
    dog.add(dogNose);

    const dogEarMat = new THREE.MeshStandardMaterial({ color: 0x7f5539 });
    const earL = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.16, 0.08), dogEarMat);
    earL.position.set(-0.14, 0.72, 0.28);
    dog.add(earL);
    const earR = earL.clone();
    earR.position.x = 0.14;
    dog.add(earR);

    const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.04, 0.28, 6), dogFur);
    dogTail.position.set(0, 0.48, -0.4);
    dogTail.rotation.x = -0.6;
    dog.add(dogTail);

    const dogLegGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.22, 6);
    const legOffsets = [
      [-0.14, 0.11, 0.22],
      [0.14, 0.11, 0.22],
      [-0.14, 0.11, -0.22],
      [0.14, 0.11, -0.22]
    ];
    legOffsets.forEach(([lx, ly, lz]) => {
      const dLeg = new THREE.Mesh(dogLegGeo, dogFur);
      dLeg.position.set(lx, ly, lz);
      dog.add(dLeg);
    });

    // =========================================================
    // 6.5 建立小鎮路人與小動物（增加街道熱鬧感）
    // =========================================================
    const npcs = []; // 存放會走動的路人
    const animals = []; // 存放草地與路邊的小動物

    // 建立簡單路人角色（支援走路擺動）
    function createPedestrian(shirtColor, pantsColor, hairColor, waypoints, speed = 2.2) {
      const npcGroup = new THREE.Group();
      const start = waypoints[0];
      npcGroup.position.set(start.x, 0, start.z);
      scene.add(npcGroup);

      // 身體
      const npcBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.85, 0.42),
        new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.75 })
      );
      npcBody.position.y = 1.1;
      npcBody.castShadow = true;
      npcGroup.add(npcBody);

      // 頭與頭髮
      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.33, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffdcb0, roughness: 0.7 })
      );
      npcHead.position.y = 1.82;
      npcHead.castShadow = true;
      npcGroup.add(npcHead);

      const npcHair = new THREE.Mesh(
        new THREE.SphereGeometry(0.35, 14, 12, 0, Math.PI * 2, 0, Math.PI * 0.58),
        new THREE.MeshStandardMaterial({ color: hairColor, roughness: 0.8 })
      );
      npcHair.position.y = 1.85;
      npcHair.rotation.x = -0.2;
      npcGroup.add(npcHair);

      // 手腳軸心
      const pLimbGeo = new THREE.CylinderGeometry(0.1, 0.09, 0.68, 8);
      const pArmMat = new THREE.MeshStandardMaterial({ color: shirtColor });
      const pLegMat = new THREE.MeshStandardMaterial({ color: pantsColor });

      const lArmP = new THREE.Group();
      lArmP.position.set(-0.45, 1.45, 0);
      const lArm = new THREE.Mesh(pLimbGeo, pArmMat);
      lArm.position.y = -0.3;
      lArmP.add(lArm);
      npcGroup.add(lArmP);

      const rArmP = new THREE.Group();
      rArmP.position.set(0.45, 1.45, 0);
      const rArm = new THREE.Mesh(pLimbGeo, pArmMat);
      rArm.position.y = -0.3;
      rArmP.add(rArm);
      npcGroup.add(rArmP);

      const lLegP = new THREE.Group();
      lLegP.position.set(-0.18, 0.68, 0);
      const lLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      lLeg.position.y = -0.34;
      lLegP.add(lLeg);
      npcGroup.add(lLegP);

      const rLegP = new THREE.Group();
      rLegP.position.set(0.18, 0.68, 0);
      const rLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      rLeg.position.y = -0.34;
      rLegP.add(rLeg);
      npcGroup.add(rLegP);

      npcs.push({
        group: npcGroup,
        lArmP,
        rArmP,
        lLegP,
        rLegP,
        waypoints,
        targetIndex: 1,
        speed,
        walkPhase: Math.random() * Math.PI * 2,
        pauseTimer: 0
      });
    }

    // 路人 1：在東西向道路散步
    createPedestrian(
      0xffbe0b,
      0x3a5a40,
      0x2b2d42,
      [
        { x: -16, z: 1.3 },
        { x: 16, z: 1.3 }
      ],
      2.1
    );

    // 路人 2：在南北向道路散步
    createPedestrian(
      0x9b5de5,
      0x22223b,
      0x5c3c24,
      [
        { x: -1.3, z: -16 },
        { x: -1.3, z: 16 }
      ],
      1.9
    );

    // 路人 3：在電玩店附近逛街
    createPedestrian(
      0x00bbf9,
      0x1d3557,
      0x111111,
      [
        { x: 4, z: -4.2 },
        { x: 15, z: -4.2 },
        { x: 15, z: 3.5 },
        { x: 4, z: 3.5 }
      ],
      2.3
    );

    // 建立小貓（草地與路邊慢悠悠走動、甩尾巴）
    function createCat(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.2) {
      const catGroup = new THREE.Group();
      catGroup.position.set(startX, 0, startZ);
      scene.add(catGroup);

      const catMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.8 });
      const cBody = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.26, 0.54), catMat);
      cBody.position.y = 0.25;
      cBody.castShadow = true;
      catGroup.add(cBody);

      const cHead = new THREE.Mesh(new THREE.SphereGeometry(0.18, 12, 12), catMat);
      cHead.position.set(0, 0.42, 0.26);
      cHead.castShadow = true;
      catGroup.add(cHead);

      // 尖尖貓耳朵
      const earGeo = new THREE.ConeGeometry(0.06, 0.14, 4);
      const cEarL = new THREE.Mesh(earGeo, catMat);
      cEarL.position.set(-0.1, 0.6, 0.24);
      cEarL.rotation.z = 0.2;
      catGroup.add(cEarL);
      const cEarR = new THREE.Mesh(earGeo, catMat);
      cEarR.position.set(0.1, 0.6, 0.24);
      cEarR.rotation.z = -0.2;
      catGroup.add(cEarR);

      // 細長尾巴
      const cTail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.36, 6), catMat);
      cTail.position.set(0, 0.42, -0.34);
      cTail.rotation.x = -0.5;
      catGroup.add(cTail);

      const cLegGeo = new THREE.CylinderGeometry(0.038, 0.038, 0.15, 6);
      [
        [-0.1, 0.075, 0.18],
        [0.1, 0.075, 0.18],
        [-0.1, 0.075, -0.18],
        [0.1, 0.075, -0.18]
      ].forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(cLegGeo, catMat);
        leg.position.set(lx, ly, lz);
        catGroup.add(leg);
      });

      animals.push({
        type: 'cat',
        group: catGroup,
        tail: cTail,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed
      });
    }

    // 建立小兔子（草地上跳跳走動）
    function createRabbit(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.5) {
      const rabGroup = new THREE.Group();
      rabGroup.position.set(startX, 0, startZ);
      scene.add(rabGroup);

      const rabMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.85 });
      const rBody = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), rabMat);
      rBody.scale.set(0.9, 0.85, 1.2);
      rBody.position.y = 0.2;
      rBody.castShadow = true;
      rabGroup.add(rBody);

      const rHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 12), rabMat);
      rHead.position.set(0, 0.36, 0.22);
      rHead.castShadow = true;
      rabGroup.add(rHead);

      // 長兔耳
      const rEarGeo = new THREE.BoxGeometry(0.05, 0.24, 0.04);
      const rEarL = new THREE.Mesh(rEarGeo, rabMat);
      rEarL.position.set(-0.07, 0.56, 0.2);
      rEarL.rotation.x = -0.15;
      rabGroup.add(rEarL);
      const rEarR = rEarL.clone();
      rEarR.position.x = 0.07;
      rabGroup.add(rEarR);

      // 毛球小尾巴
      const rTail = new THREE.Mesh(new THREE.SphereGeometry(0.06, 8, 8), rabMat);
      rTail.position.set(0, 0.22, -0.26);
      rabGroup.add(rTail);

      animals.push({
        type: 'rabbit',
        group: rabGroup,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed,
        hopPhase: Math.random() * Math.PI * 2
      });
    }

    // 放兩隻小貓與兩隻小兔子到小鎮不同角落
    createCat(0xff9f1c, -6, 6, -6.5, 6.5, 2.2, 1.0);
    createCat(0xadb5bd, 6, 6, 6.5, 6.5, 2.0, 1.15);
    createRabbit(0xffffff, -6.5, -6.5, -6.5, -6.5, 2.4, 1.4);
    createRabbit(0xf4a261, 5.5, -13.5, 5.5, -13.5, 2.0, 1.25);

    // =========================================================
    // 7. 輸入控制（鍵盤 WASD / 方向鍵 / E 與手機虛擬按鈕）
    // =========================================================
    const keys = {
      forward: false,
      backward: false,
      left: false,
      right: false
    };

    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = true;
      if (k === 'arrowdown' || k === 's') keys.backward = true;
      if (k === 'arrowleft' || k === 'a') keys.left = true;
      if (k === 'arrowright' || k === 'd') keys.right = true;
      if (k === 'e') triggerOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = false;
      if (k === 'arrowdown' || k === 's') keys.backward = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    // 綁定手機方向鍵觸控與滑鼠事件
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => {
        e.preventDefault();
        keys[keyName] = true;
        btn.classList.add('pressed');
      };
      const end = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointercancel', end);
      btn.addEventListener('pointerleave', end);
    }
    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      triggerOpenDoor();
    });

    // =========================================================
    // 8. 遊戲狀態機：走路 / 開門進店 / 玩遊戲 / 過關跑出
    // =========================================================
    // 'explore' | 'entering' | 'inGame' | 'exiting'
    let gameState = 'explore';
    let doorTargetAngle = 0; // 0 = 關門, -Math.PI * 0.6 = 向外打開
    let stateTimer = 0;
    let walkTime = 0;
    let nearArcadeDoor = false;

    // 碰撞檢查函式：檢查 (nx, nz) 是否撞到房子或超出 40×40 草地
    function canMoveTo(nx, nz) {
      if (nx < -HALF_WORLD || nx > HALF_WORLD || nz < -HALF_WORLD || nz > HALF_WORLD) {
        return false;
      }
      const r = 0.48; // 主角碰撞半徑
      for (const box of colliders) {
        if (
          nx + r > box.minX &&
          nx - r < box.maxX &&
          nz + r > box.minZ &&
          nz - r < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 觸發開門進店流程
    function triggerOpenDoor() {
      if (gameState !== 'explore' || !nearArcadeDoor) return;
      gameState = 'entering';
      stateTimer = 0;
      doorTargetAngle = -Math.PI * 0.62;
      promptEl.style.display = 'none';
      // 主角轉向店門口準備走進去
      player.rotation.y = Math.PI;
    }

    // 載入並顯示 p5.js 遊戲 iframe
    function openArcadeGame() {
      gameState = 'inGame';
      gameFrame.style.display = 'block';
      gameFrame.src = './game/index.html';
      gameFrame.onload = () => {
        // 載入後讓遊戲取得鍵盤焦點，方便直接用方向鍵/空白鍵玩
        gameFrame.focus();
        if (gameFrame.contentWindow) {
          gameFrame.contentWindow.focus();
        }
      };
    }

    // 監聽來自 p5.js 遊戲的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      const score = data.score ?? 0;

      // 關閉遊戲 iframe 並淡出黑幕
      gameFrame.style.display = 'none';
      gameFrame.src = 'about:blank';
      fadeOverlay.classList.remove('active');

      // 顯示過關橫幅
      clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      clearBannerEl.style.display = 'block';

      // 主角從電玩店門內往外跑出來並跳起舉雙手
      player.position.copy(insideDoorPos);
      player.rotation.y = 0; // 面向南方（門外）
      doorTargetAngle = -Math.PI * 0.62;
      gameState = 'exiting';
      stateTimer = 0;
    });

    // =========================================================
    // 9. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 平滑旋轉電玩店的門（繞著門邊開關）
      doorPivot.rotation.y = THREE.MathUtils.lerp(
        doorPivot.rotation.y,
        doorTargetAngle,
        dt * 6
      );

      let isMoving = false;

      if (gameState === 'explore') {
        const turnSpeed = 2.6;
        const moveSpeed = 6.2;

        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        let moveDir = 0;
        if (keys.forward) moveDir += 1;
        if (keys.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const dx = Math.sin(player.rotation.y) * moveSpeed * moveDir * dt;
          const dz = Math.cos(player.rotation.y) * moveSpeed * moveDir * dt;

          // 分軸檢查碰撞，滑牆效果更自然
          if (canMoveTo(player.position.x + dx, player.position.z)) {
            player.position.x += dx;
            isMoving = true;
          }
          if (canMoveTo(player.position.x, player.position.z + dz)) {
            player.position.z += dz;
            isMoving = true;
          }
        }

        // 檢查主角距離電玩店門口是否小於 2 公尺
        const distToDoor = player.position.distanceTo(doorWorldPos);
        nearArcadeDoor = distToDoor <= 2.0;
        promptEl.style.display = nearArcadeDoor ? 'block' : 'none';
      } else if (gameState === 'entering') {
        // 開門後自動走進電玩店，然後黑幕淡入、開啟遊戲
        stateTimer += dt;
        isMoving = true;
        player.position.lerp(insideDoorPos, dt * 3.0);

        if (stateTimer > 0.7) {
          fadeOverlay.classList.add('active');
        }
        if (stateTimer > 1.35) {
          openArcadeGame();
        }
      } else if (gameState === 'exiting') {
        // 過關後從門內跑出、跳一下舉起雙手，最後關門恢復自由走動
        stateTimer += dt;
        const runTarget = new THREE.Vector3(doorWorldPos.x, 0, doorWorldPos.z + 2.2);

        if (stateTimer < 1.1) {
          isMoving = true;
          player.position.lerp(runTarget, dt * 3.8);
          player.position.y = 0;
        } else if (stateTimer < 2.0) {
          // 跳一下並高舉雙手慶祝
          const jumpPhase = (stateTimer - 1.1) / 0.9;
          player.position.y = Math.sin(jumpPhase * Math.PI) * 1.4;
          leftArmPivot.rotation.x = -Math.PI * 0.9;
          rightArmPivot.rotation.x = -Math.PI * 0.9;
          leftLegPivot.rotation.x = 0;
          rightLegPivot.rotation.x = 0;
        } else {
          player.position.y = 0;
          doorTargetAngle = 0; // 關上電玩店的門
          gameState = 'explore';
        }
      }

      // 走路時手腳自然前後擺動
      if (isMoving && gameState !== 'exiting') {
        walkTime += dt * 11;
        const swing = Math.sin(walkTime) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState === 'exiting' && stateTimer < 1.1) {
        walkTime += dt * 14;
        const swing = Math.sin(walkTime) * 0.8;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState !== 'exiting') {
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
      }

      // 更新小鎮路人沿路徑散步與手腳擺動
      for (const npc of npcs) {
        if (npc.pauseTimer > 0) {
          npc.pauseTimer -= dt;
          npc.lArmP.rotation.x = THREE.MathUtils.lerp(npc.lArmP.rotation.x, 0, dt * 8);
          npc.rArmP.rotation.x = THREE.MathUtils.lerp(npc.rArmP.rotation.x, 0, dt * 8);
          npc.lLegP.rotation.x = THREE.MathUtils.lerp(npc.lLegP.rotation.x, 0, dt * 8);
          npc.rLegP.rotation.x = THREE.MathUtils.lerp(npc.rLegP.rotation.x, 0, dt * 8);
          continue;
        }

        const target = npc.waypoints[npc.targetIndex];
        const dx = target.x - npc.group.position.x;
        const dz = target.z - npc.group.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist < 0.25) {
          npc.targetIndex = (npc.targetIndex + 1) % npc.waypoints.length;
          npc.pauseTimer = 0.6;
        } else {
          const step = Math.min(npc.speed * dt, dist);
          npc.group.position.x += (dx / dist) * step;
          npc.group.position.z += (dz / dist) * step;
          npc.group.rotation.y = Math.atan2(dx, dz);

          npc.walkPhase += dt * 9;
          const s = Math.sin(npc.walkPhase) * 0.55;
          npc.lArmP.rotation.x = s;
          npc.rArmP.rotation.x = -s;
          npc.lLegP.rotation.x = -s;
          npc.rLegP.rotation.x = s;
        }
      }

      // 更新草地與路邊的小貓、小兔子活動
      for (const animal of animals) {
        animal.angle += animal.speed * dt;
        const nextX = animal.centerX + Math.cos(animal.angle) * animal.radius;
        const nextZ = animal.centerZ + Math.sin(animal.angle) * animal.radius;

        const dx = nextX - animal.group.position.x;
        const dz = nextZ - animal.group.position.z;
        animal.group.position.x = nextX;
        animal.group.position.z = nextZ;
        animal.group.rotation.y = Math.atan2(dx, dz);

        if (animal.type === 'cat') {
          animal.tail.rotation.z = Math.sin(performance.now() * 0.01 + animal.angle) * 0.4;
        } else if (animal.type === 'rabbit') {
          animal.hopPhase += dt * 11;
          animal.group.position.y = Math.max(0, Math.sin(animal.hopPhase)) * 0.22;
        }
      }

      // 小狗柔和跟隨在主角側後方，尾巴搖擺
      const dogOffset = new THREE.Vector3(1.15, 0, -0.9).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const dogTarget = player.position.clone().add(dogOffset);
      dogTarget.y = 0;
      dog.position.lerp(dogTarget, dt * 4.2);
      dog.rotation.y = player.rotation.y;
      dogTail.rotation.z = Math.sin(performance.now() * 0.015) * 0.45;

      // 相機固定平滑跟隨在主角後上方
      const camOffset = new THREE.Vector3(0, 4.8, -7.2).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const desiredCamPos = player.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, dt * 6);
      camera.lookAt(
        player.position.x,
        player.position.y + 1.4,
        player.position.z
      );

      renderer.render(scene, camera);
    }

    // 視窗縮放時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 14:59:30

:::success
```tex!
也加上手機也能操作的按鈕

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以使用本地的 three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定，隱藏捲軸並避免手機誤觸選取與雙指縮放 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      touch-action: none;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "Noto Sans TC", sans-serif;
    }

    /* 3D 畫布填滿整個畫面 */
    #scene-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 畫面下方中央的提示文字（例如：按 E 開門） */
    #prompt-text {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      padding: 10px 22px;
      background: rgba(20, 20, 35, 0.85);
      color: #ffdd57;
      border: 2px solid #ff4da6;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 20;
      display: none;
      pointer-events: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
    }

    /* 過關後在畫面上方中央顯示的橫幅 */
    #clear-banner {
      position: fixed;
      top: 22px;
      left: 50%;
      transform: translateX(-50%);
      padding: 14px 28px;
      background: linear-gradient(135deg, #2b1055, #d4145a);
      color: #ffffff;
      border: 3px solid #ffe066;
      border-radius: 14px;
      font-size: 22px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 30;
      display: none;
      pointer-events: none;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
      white-space: nowrap;
    }

    /* 轉場黑幕：進門時淡入變黑，出來時淡出 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 40;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕蓋在 3D 畫面上的 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 50;
      display: none;
      background: #000000;
    }

    /* 手機/平板觸控控制區：可透過媒體查詢或切換按鈕顯示 */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    #mobile-controls.force-show {
      display: block;
    }

    /* 左下角方向鍵容器 */
    #dpad {
      position: fixed;
      bottom: max(20px, env(safe-area-inset-bottom));
      left: max(18px, env(safe-area-inset-left));
      width: 156px;
      height: 156px;
      pointer-events: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
    }

    .dpad-btn {
      background: rgba(25, 25, 45, 0.45);
      border: 2px solid rgba(255, 255, 255, 0.85);
      border-radius: 14px;
      color: #ffffff;
      font-size: 24px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      backdrop-filter: blur(4px);
      -webkit-tap-highlight-color: transparent;
      cursor: pointer;
    }

    .dpad-btn:active,
    .dpad-btn.pressed {
      background: rgba(255, 77, 166, 0.85);
      border-color: #ffe066;
      transform: scale(0.95);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }
    #btn-right { grid-column: 3; grid-row: 2; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: max(36px, env(safe-area-inset-bottom));
      right: max(24px, env(safe-area-inset-right));
      width: 82px;
      height: 82px;
      border-radius: 50%;
      background: rgba(255, 46, 147, 0.85);
      border: 3px solid #ffffff;
      color: #ffffff;
      font-size: 30px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
      -webkit-tap-highlight-color: transparent;
      cursor: pointer;
    }

    #btn-action:active,
    #btn-action.pressed {
      transform: scale(0.92);
      background: rgba(255, 221, 87, 0.95);
      color: #2b1055;
      border-color: #2b1055;
    }

    /* 電腦測試時可隨時切換顯示/隱藏手機觸控按鈕的小開關 */
    #toggle-mobile-btn {
      position: fixed;
      top: 14px;
      right: 14px;
      padding: 7px 13px;
      background: rgba(20, 20, 35, 0.72);
      color: #ffffff;
      border: 1.5px solid rgba(255, 255, 255, 0.65);
      border-radius: 999px;
      font-size: 13px;
      font-weight: bold;
      z-index: 35;
      cursor: pointer;
      touch-action: manipulation;
    }

    #toggle-mobile-btn:hover {
      background: rgba(255, 77, 166, 0.85);
    }

    /* 手機尺寸或觸控裝置版面調整 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      /* 手機版將提示文字移到畫面上方，避免被按鈕擋住 */
      #prompt-text {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 66px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="scene-container"></div>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="clear-banner"></div>

  <!-- 黑幕轉場 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 電動玩具遊戲 iframe -->
  <iframe id="game-frame" title="電玩店遊戲"></iframe>

  <!-- 電腦/手機皆可切換顯示觸控按鈕的開關 -->
  <button id="toggle-mobile-btn" type="button" aria-label="切換手機按鈕">📱 手機按鈕</button>

  <!-- 手機虛擬按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button id="btn-up" class="dpad-btn" type="button" aria-label="前進">↑</button>
      <button id="btn-left" class="dpad-btn" type="button" aria-label="左轉">←</button>
      <button id="btn-down" class="dpad-btn" type="button" aria-label="後退">↓</button>
      <button id="btn-right" class="dpad-btn" type="button" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" type="button" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================
    // 1. 基本場景、相機與渲染器設定
    // =========================================================
    const container = document.getElementById('scene-container');
    const promptEl = document.getElementById('prompt-text');
    const clearBannerEl = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');
    const mobileControlsEl = document.getElementById('mobile-controls');
    const toggleMobileBtn = document.getElementById('toggle-mobile-btn');

    // 建立 3D 場景，並設定天空背景色與柔和霧氣
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 35, 85);

    // 建立透視相機
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    // 建立 WebGL 渲染器並開啟陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 太陽光）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x558855, 0.85);
    hemiLight.position.set(0, 30, 0);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfff5e0, 1.1);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 5;
    sunLight.shadow.camera.far = 70;
    const shadowBound = 24;
    sunLight.shadow.camera.left = -shadowBound;
    sunLight.shadow.camera.right = shadowBound;
    sunLight.shadow.camera.top = shadowBound;
    sunLight.shadow.camera.bottom = -shadowBound;
    scene.add(sunLight);

    // =========================================================
    // 3. 建立 40×40 草地與十字道路
    // =========================================================
    const WORLD_SIZE = 40;
    const HALF_WORLD = WORLD_SIZE / 2 - 0.8; // 保留一點邊界避免主角半身走出草地

    // 40×40 草地
    const grassGeo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE);
    const grassMat = new THREE.MeshStandardMaterial({ color: 0x5cb85c, roughness: 0.95 });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路（南北向 + 東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x44484e, roughness: 0.9 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, WORLD_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(WORLD_SIZE, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.021;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線標記
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xf5f5f5 });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.25, 2), dashMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.25), dashMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // 儲存所有不可穿越的碰撞盒（房子與樹幹）
    const colliders = [];
    function addBoxCollider(x, z, width, depth) {
      colliders.push({
        minX: x - width / 2,
        maxX: x + width / 2,
        minZ: z - depth / 2,
        maxZ: z + depth / 2
      });
    }

    // =========================================================
    // 4. 建立小鎮房子（一般民宅 + 深紫色電玩店）
    // =========================================================

    // 工具函式：建立「方塊 + 四角錐屋頂」房子
    function createPyramidHouse(x, z, w, h, d, wallColor, roofColor, rotY = 0) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 牆壁主體
      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 四角錐屋頂
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, h * 0.65, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.6 })
      );
      roof.position.y = h + (h * 0.65) / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x6e473b })
      );
      door.position.set(0, 1, d / 2 + 0.04);
      group.add(door);

      // 兩扇亮色窗戶
      const winMat = new THREE.MeshStandardMaterial({ color: 0xaee6ff, emissive: 0x224466, emissiveIntensity: 0.35 });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.12), winMat);
      winL.position.set(-w * 0.28, h * 0.62, d / 2 + 0.04);
      group.add(winL);
      const winR = winL.clone();
      winR.position.x = w * 0.28;
      group.add(winR);

      scene.add(group);
      // 記錄碰撞區域（預留一點寬容度）
      addBoxCollider(x, z, w + 0.6, d + 0.6);
    }

    // 工具函式：建立「多邊形主體 + 圓形屋頂」房子
    function createRoundRoofHouse(x, z, radius, h, sides, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 多邊形柱狀主體
      const wall = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, h, sides),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 圓頂（半球體）
      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(radius * 1.05, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.55 })
      );
      roof.position.y = h;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.15),
        new THREE.MeshStandardMaterial({ color: 0x5d4037 })
      );
      door.position.set(0, 1, radius * 0.92);
      group.add(door);

      scene.add(group);
      addBoxCollider(x, z, radius * 2 + 0.5, radius * 2 + 0.5);
    }

    // 擺放多棟不同顏色與造型的房子
    createPyramidHouse(-10, -10, 5.5, 4.2, 5.2, 0xffd166, 0xd65a31, 0);        // 黃牆橘頂
    createPyramidHouse(11, 10, 5.2, 4.0, 5.0, 0x90e0ef, 0x1d3557, Math.PI);   // 藍牆深藍頂
    createRoundRoofHouse(-10.5, 10.5, 3.0, 4.0, 6, 0xf8c8dc, 0xc8553d);       // 粉紅六角形圓頂屋

    // ---- 重點建築：深紫色「GAME 電玩店」 ----
    const arcadePos = new THREE.Vector3(10, 0, -9);
    const arcadeW = 7.4;
    const arcadeH = 5.4;
    const arcadeD = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.copy(arcadePos);
    scene.add(arcadeGroup);

    // 電玩店深紫色主體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
      new THREE.MeshStandardMaterial({ color: 0x3b185f, roughness: 0.55, metalness: 0.15 })
    );
    arcadeBody.position.y = arcadeH / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 屋頂裝飾邊條（霓虹粉紅）
    const roofTrim = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW + 0.4, 0.35, arcadeD + 0.4),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, emissive: 0xff2e93, emissiveIntensity: 0.65 })
    );
    roofTrim.position.y = arcadeH + 0.17;
    arcadeGroup.add(roofTrim);

    // 使用 Canvas Texture 製作屋頂招牌「GAME 電玩店」（霓虹粉紅字）
    const signCanvas = document.createElement('canvas');
    signCanvas.width = 512;
    signCanvas.height = 160;
    const sctx = signCanvas.getContext('2d');
    sctx.fillStyle = '#18082b';
    sctx.fillRect(0, 0, 512, 160);
    sctx.strokeStyle = '#ff2e93';
    sctx.lineWidth = 10;
    sctx.strokeRect(8, 8, 496, 144);
    sctx.font = 'bold 68px "Microsoft JhengHei", sans-serif';
    sctx.textAlign = 'center';
    sctx.textBaseline = 'middle';
    sctx.shadowColor = '#ff2e93';
    sctx.shadowBlur = 22;
    sctx.fillStyle = '#ff5db1';
    sctx.fillText('GAME 電玩店', 256, 82);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(5.8, 1.8, 0.35),
      [
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshBasicMaterial({ map: signTexture }), // 正面貼招牌圖
        new THREE.MeshStandardMaterial({ color: 0x240b36 })
      ]
    );
    signBoard.position.set(0, arcadeH + 1.25, arcadeD / 2 - 0.15);
    arcadeGroup.add(signBoard);

    // 門口深色內襯（門打開後看起來有店內空間）
    const doorwayBack = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.7),
      new THREE.MeshBasicMaterial({ color: 0x0d0418 })
    );
    doorwayBack.position.set(0, 1.35, arcadeD / 2 + 0.02);
    arcadeGroup.add(doorwayBack);

    // 門的旋轉軸心（放在門的左邊，讓門能「繞著門邊轉開」）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-0.95, 0, arcadeD / 2 + 0.06);
    arcadeGroup.add(doorPivot);

    const arcadeDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.9, 2.7, 0.16),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, roughness: 0.4, metalness: 0.3 })
    );
    arcadeDoorMesh.position.set(0.95, 1.35, 0);
    arcadeDoorMesh.castShadow = true;
    doorPivot.add(arcadeDoorMesh);

    // 金色門把
    const doorKnob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffdd57, metalness: 0.7, roughness: 0.2 })
    );
    doorKnob.position.set(1.65, 1.3, 0.12);
    doorPivot.add(doorKnob);

    // 電玩店兩側的霓虹裝飾窗
    const arcadeWinMat = new THREE.MeshStandardMaterial({
      color: 0x00f5d4,
      emissive: 0x00c2a8,
      emissiveIntensity: 0.6
    });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.3, 1.3, 0.12), arcadeWinMat);
    aWinL.position.set(-2.3, 2.6, arcadeD / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.3;
    arcadeGroup.add(aWinR);

    // 電玩店門口的世界座標（用來判斷 2 公尺內與進出門動畫）
    const doorWorldPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 + 0.6
    );
    const insideDoorPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 - 0.8
    );

    // 電玩店碰撞盒
    addBoxCollider(arcadePos.x, arcadePos.z, arcadeW + 0.5, arcadeD + 0.4);

    // =========================================================
    // 5. 建立多棵不同顏色的樹
    // =========================================================
    function createTree(x, z, foliageColor, scale = 1) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.setScalar(scale);

      // 樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.22, 0.3, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x6f4e37, roughness: 0.9 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      // 樹冠（圓錐 + 圓球混搭更豐富）
      const leaves = new THREE.Mesh(
        new THREE.DodecahedronGeometry(1.25, 0),
        new THREE.MeshStandardMaterial({ color: foliageColor, roughness: 0.8 })
      );
      leaves.position.y = 2.5;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      addBoxCollider(x, z, 0.8 * scale, 0.8 * scale);
    }

    createTree(-16, -4, 0x2e8b57, 1.1);
    createTree(-15, -16, 0x3cb371, 0.95);
    createTree(-4, -15, 0xff9f1c, 1.0);   // 秋天橘色樹
    createTree(16, -15, 0x228b22, 1.15);
    createTree(16, -4, 0x66bb6a, 0.9);
    createTree(16, 15, 0xff70a6, 1.05);   // 粉色櫻花樹
    createTree(-16, 15, 0x2b9348, 1.1);
    createTree(-4, 15, 0x80b918, 0.95);

    // =========================================================
    // 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽子）與小狗
    // =========================================================
    const player = new THREE.Group();
    player.position.set(0, 0, 8); // 初始位置在十字路口南邊
    player.rotation.y = Math.PI;  // 面向北方（-Z 方向）
    scene.add(player);

    // 身體（方塊）
    const body = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.9, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3a86ff })
    );
    body.position.y = 1.15;
    body.castShadow = true;
    player.add(body);

    // 頭部（球形）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdcb0 })
    );
    head.position.y = 1.92;
    head.castShadow = true;
    player.add(head);

    // 眼睛（幫助看出正面方向）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x222222 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeL.position.set(-0.12, 1.95, 0.31);
    player.add(eyeL);
    const eyeR = eyeL.clone();
    eyeR.position.x = 0.12;
    player.add(eyeR);

    // 紅色帽子（帽冠 + 帽沿）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.6 });
    const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.33, 0.37, 0.28, 16), hatMat);
    hatCrown.position.y = 2.24;
    hatCrown.castShadow = true;
    player.add(hatCrown);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.46, 0.06, 16), hatMat);
    hatBrim.position.set(0, 2.13, 0.08);
    player.add(hatBrim);

    // 建立手腳旋轉軸心，方便走路時前後擺動
    const limbGeo = new THREE.CylinderGeometry(0.11, 0.1, 0.72, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0x3a86ff });
    const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.52, 0);
    const leftArm = new THREE.Mesh(limbGeo, armMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.52, 0);
    const rightArm = new THREE.Mesh(limbGeo, armMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.72, 0);
    const leftLeg = new THREE.Mesh(limbGeo, legMat);
    leftLeg.position.y = -0.36;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.72, 0);
    const rightLeg = new THREE.Mesh(limbGeo, legMat);
    rightLeg.position.y = -0.36;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    // ---- 跟著主角的小狗 ----
    const dog = new THREE.Group();
    dog.position.set(1.2, 0, 8.6);
    scene.add(dog);

    const dogFur = new THREE.MeshStandardMaterial({ color: 0xd4a373, roughness: 0.85 });
    const dogBody = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.34, 0.7), dogFur);
    dogBody.position.y = 0.35;
    dogBody.castShadow = true;
    dog.add(dogBody);

    const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.3, 0.32), dogFur);
    dogHead.position.set(0, 0.56, 0.32);
    dogHead.castShadow = true;
    dog.add(dogHead);

    const dogNose = new THREE.Mesh(
      new THREE.SphereGeometry(0.05, 8, 8),
      new THREE.MeshBasicMaterial({ color: 0x111111 })
    );
    dogNose.position.set(0, 0.53, 0.5);
    dog.add(dogNose);

    const dogEarMat = new THREE.MeshStandardMaterial({ color: 0x7f5539 });
    const earL = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.16, 0.08), dogEarMat);
    earL.position.set(-0.14, 0.72, 0.28);
    dog.add(earL);
    const earR = earL.clone();
    earR.position.x = 0.14;
    dog.add(earR);

    const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.04, 0.28, 6), dogFur);
    dogTail.position.set(0, 0.48, -0.4);
    dogTail.rotation.x = -0.6;
    dog.add(dogTail);

    const dogLegGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.22, 6);
    const legOffsets = [
      [-0.14, 0.11, 0.22],
      [0.14, 0.11, 0.22],
      [-0.14, 0.11, -0.22],
      [0.14, 0.11, -0.22]
    ];
    legOffsets.forEach(([lx, ly, lz]) => {
      const dLeg = new THREE.Mesh(dogLegGeo, dogFur);
      dLeg.position.set(lx, ly, lz);
      dog.add(dLeg);
    });

    // =========================================================
    // 6.5 建立小鎮路人與小動物（增加街道熱鬧感）
    // =========================================================
    const npcs = []; // 存放會走動的路人
    const animals = []; // 存放草地與路邊的小動物

    // 建立簡單路人角色（支援走路擺動）
    function createPedestrian(shirtColor, pantsColor, hairColor, waypoints, speed = 2.2) {
      const npcGroup = new THREE.Group();
      const start = waypoints[0];
      npcGroup.position.set(start.x, 0, start.z);
      scene.add(npcGroup);

      // 身體
      const npcBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.85, 0.42),
        new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.75 })
      );
      npcBody.position.y = 1.1;
      npcBody.castShadow = true;
      npcGroup.add(npcBody);

      // 頭與頭髮
      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.33, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffdcb0, roughness: 0.7 })
      );
      npcHead.position.y = 1.82;
      npcHead.castShadow = true;
      npcGroup.add(npcHead);

      const npcHair = new THREE.Mesh(
        new THREE.SphereGeometry(0.35, 14, 12, 0, Math.PI * 2, 0, Math.PI * 0.58),
        new THREE.MeshStandardMaterial({ color: hairColor, roughness: 0.8 })
      );
      npcHair.position.y = 1.85;
      npcHair.rotation.x = -0.2;
      npcGroup.add(npcHair);

      // 手腳軸心
      const pLimbGeo = new THREE.CylinderGeometry(0.1, 0.09, 0.68, 8);
      const pArmMat = new THREE.MeshStandardMaterial({ color: shirtColor });
      const pLegMat = new THREE.MeshStandardMaterial({ color: pantsColor });

      const lArmP = new THREE.Group();
      lArmP.position.set(-0.45, 1.45, 0);
      const lArm = new THREE.Mesh(pLimbGeo, pArmMat);
      lArm.position.y = -0.3;
      lArmP.add(lArm);
      npcGroup.add(lArmP);

      const rArmP = new THREE.Group();
      rArmP.position.set(0.45, 1.45, 0);
      const rArm = new THREE.Mesh(pLimbGeo, pArmMat);
      rArm.position.y = -0.3;
      rArmP.add(rArm);
      npcGroup.add(rArmP);

      const lLegP = new THREE.Group();
      lLegP.position.set(-0.18, 0.68, 0);
      const lLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      lLeg.position.y = -0.34;
      lLegP.add(lLeg);
      npcGroup.add(lLegP);

      const rLegP = new THREE.Group();
      rLegP.position.set(0.18, 0.68, 0);
      const rLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      rLeg.position.y = -0.34;
      rLegP.add(rLeg);
      npcGroup.add(rLegP);

      npcs.push({
        group: npcGroup,
        lArmP,
        rArmP,
        lLegP,
        rLegP,
        waypoints,
        targetIndex: 1,
        speed,
        walkPhase: Math.random() * Math.PI * 2,
        pauseTimer: 0
      });
    }

    // 路人 1：在東西向道路散步
    createPedestrian(
      0xffbe0b,
      0x3a5a40,
      0x2b2d42,
      [
        { x: -16, z: 1.3 },
        { x: 16, z: 1.3 }
      ],
      2.1
    );

    // 路人 2：在南北向道路散步
    createPedestrian(
      0x9b5de5,
      0x22223b,
      0x5c3c24,
      [
        { x: -1.3, z: -16 },
        { x: -1.3, z: 16 }
      ],
      1.9
    );

    // 路人 3：在電玩店附近逛街
    createPedestrian(
      0x00bbf9,
      0x1d3557,
      0x111111,
      [
        { x: 4, z: -4.2 },
        { x: 15, z: -4.2 },
        { x: 15, z: 3.5 },
        { x: 4, z: 3.5 }
      ],
      2.3
    );

    // 建立小貓（草地與路邊慢悠悠走動、甩尾巴）
    function createCat(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.2) {
      const catGroup = new THREE.Group();
      catGroup.position.set(startX, 0, startZ);
      scene.add(catGroup);

      const catMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.8 });
      const cBody = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.26, 0.54), catMat);
      cBody.position.y = 0.25;
      cBody.castShadow = true;
      catGroup.add(cBody);

      const cHead = new THREE.Mesh(new THREE.SphereGeometry(0.18, 12, 12), catMat);
      cHead.position.set(0, 0.42, 0.26);
      cHead.castShadow = true;
      catGroup.add(cHead);

      // 尖尖貓耳朵
      const earGeo = new THREE.ConeGeometry(0.06, 0.14, 4);
      const cEarL = new THREE.Mesh(earGeo, catMat);
      cEarL.position.set(-0.1, 0.6, 0.24);
      cEarL.rotation.z = 0.2;
      catGroup.add(cEarL);
      const cEarR = new THREE.Mesh(earGeo, catMat);
      cEarR.position.set(0.1, 0.6, 0.24);
      cEarR.rotation.z = -0.2;
      catGroup.add(cEarR);

      // 細長尾巴
      const cTail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.36, 6), catMat);
      cTail.position.set(0, 0.42, -0.34);
      cTail.rotation.x = -0.5;
      catGroup.add(cTail);

      const cLegGeo = new THREE.CylinderGeometry(0.038, 0.038, 0.15, 6);
      [
        [-0.1, 0.075, 0.18],
        [0.1, 0.075, 0.18],
        [-0.1, 0.075, -0.18],
        [0.1, 0.075, -0.18]
      ].forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(cLegGeo, catMat);
        leg.position.set(lx, ly, lz);
        catGroup.add(leg);
      });

      animals.push({
        type: 'cat',
        group: catGroup,
        tail: cTail,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed
      });
    }

    // 建立小兔子（草地上跳跳走動）
    function createRabbit(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.5) {
      const rabGroup = new THREE.Group();
      rabGroup.position.set(startX, 0, startZ);
      scene.add(rabGroup);

      const rabMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.85 });
      const rBody = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), rabMat);
      rBody.scale.set(0.9, 0.85, 1.2);
      rBody.position.y = 0.2;
      rBody.castShadow = true;
      rabGroup.add(rBody);

      const rHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 12), rabMat);
      rHead.position.set(0, 0.36, 0.22);
      rHead.castShadow = true;
      rabGroup.add(rHead);

      // 長兔耳
      const rEarGeo = new THREE.BoxGeometry(0.05, 0.24, 0.04);
      const rEarL = new THREE.Mesh(rEarGeo, rabMat);
      rEarL.position.set(-0.07, 0.56, 0.2);
      rEarL.rotation.x = -0.15;
      rabGroup.add(rEarL);
      const rEarR = rEarL.clone();
      rEarR.position.x = 0.07;
      rabGroup.add(rEarR);

      // 毛球小尾巴
      const rTail = new THREE.Mesh(new THREE.SphereGeometry(0.06, 8, 8), rabMat);
      rTail.position.set(0, 0.22, -0.26);
      rabGroup.add(rTail);

      animals.push({
        type: 'rabbit',
        group: rabGroup,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed,
        hopPhase: Math.random() * Math.PI * 2
      });
    }

    // 放兩隻小貓與兩隻小兔子到小鎮不同角落
    createCat(0xff9f1c, -6, 6, -6.5, 6.5, 2.2, 1.0);
    createCat(0xadb5bd, 6, 6, 6.5, 6.5, 2.0, 1.15);
    createRabbit(0xffffff, -6.5, -6.5, -6.5, -6.5, 2.4, 1.4);
    createRabbit(0xf4a261, 5.5, -13.5, 5.5, -13.5, 2.0, 1.25);

    // =========================================================
    // 7. 輸入控制（鍵盤 WASD / 方向鍵 / E 與手機虛擬按鈕）
    // =========================================================
    const keys = {
      forward: false,
      backward: false,
      left: false,
      right: false
    };

    // 清除所有按鍵狀態（避免視窗失焦或滑動離開按鈕時卡住）
    function clearAllKeys() {
      keys.forward = false;
      keys.backward = false;
      keys.left = false;
      keys.right = false;
      document.querySelectorAll('.dpad-btn, #btn-action').forEach((el) => {
        el.classList.remove('pressed');
      });
    }

    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = true;
      if (k === 'arrowdown' || k === 's') keys.backward = true;
      if (k === 'arrowleft' || k === 'a') keys.left = true;
      if (k === 'arrowright' || k === 'd') keys.right = true;
      if (k === 'e') triggerOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = false;
      if (k === 'arrowdown' || k === 's') keys.backward = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    window.addEventListener('blur', clearAllKeys);

    // 綁定手機方向鍵觸控與滑鼠事件
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => {
        e.preventDefault();
        keys[keyName] = true;
        btn.classList.add('pressed');
      };
      const end = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointercancel', end);
      btn.addEventListener('pointerleave', end);
    }
    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    // 綁定右下角圓形「E」按鈕
    const actionBtn = document.getElementById('btn-action');
    actionBtn.addEventListener('pointerdown', (e) => {
      e.preventDefault();
      actionBtn.classList.add('pressed');
      triggerOpenDoor();
    });
    const releaseActionBtn = (e) => {
      e.preventDefault();
      actionBtn.classList.remove('pressed');
    };
    actionBtn.addEventListener('pointerup', releaseActionBtn);
    actionBtn.addEventListener('pointercancel', releaseActionBtn);
    actionBtn.addEventListener('pointerleave', releaseActionBtn);

    // 切換顯示/隱藏手機觸控按鈕（方便電腦直接點選測試）
    toggleMobileBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      const isShown =
        mobileControlsEl.classList.contains('force-show') ||
        window.getComputedStyle(mobileControlsEl).display !== 'none';
      if (isShown) {
        mobileControlsEl.classList.remove('force-show');
        mobileControlsEl.style.display = 'none';
      } else {
        mobileControlsEl.classList.add('force-show');
        mobileControlsEl.style.display = 'block';
      }
      clearAllKeys();
    });

    // =========================================================
    // 8. 遊戲狀態機：走路 / 開門進店 / 玩遊戲 / 過關跑出
    // =========================================================
    // 'explore' | 'entering' | 'inGame' | 'exiting'
    let gameState = 'explore';
    let doorTargetAngle = 0; // 0 = 關門, -Math.PI * 0.6 = 向外打開
    let stateTimer = 0;
    let walkTime = 0;
    let nearArcadeDoor = false;

    // 碰撞檢查函式：檢查 (nx, nz) 是否撞到房子或超出 40×40 草地
    function canMoveTo(nx, nz) {
      if (nx < -HALF_WORLD || nx > HALF_WORLD || nz < -HALF_WORLD || nz > HALF_WORLD) {
        return false;
      }
      const r = 0.48; // 主角碰撞半徑
      for (const box of colliders) {
        if (
          nx + r > box.minX &&
          nx - r < box.maxX &&
          nz + r > box.minZ &&
          nz - r < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 觸發開門進店流程
    function triggerOpenDoor() {
      if (gameState !== 'explore' || !nearArcadeDoor) return;
      gameState = 'entering';
      stateTimer = 0;
      doorTargetAngle = -Math.PI * 0.62;
      promptEl.style.display = 'none';
      // 主角轉向店門口準備走進去
      player.rotation.y = Math.PI;
    }

    // 載入並顯示 p5.js 遊戲 iframe
    function openArcadeGame() {
      gameState = 'inGame';
      gameFrame.style.display = 'block';
      gameFrame.src = './game/index.html';
      gameFrame.onload = () => {
        // 載入後讓遊戲取得鍵盤焦點，方便直接用方向鍵/空白鍵玩
        gameFrame.focus();
        if (gameFrame.contentWindow) {
          gameFrame.contentWindow.focus();
        }
      };
    }

    // 監聽來自 p5.js 遊戲的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      const score = data.score ?? 0;

      // 關閉遊戲 iframe 並淡出黑幕
      gameFrame.style.display = 'none';
      gameFrame.src = 'about:blank';
      fadeOverlay.classList.remove('active');

      // 顯示過關橫幅
      clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      clearBannerEl.style.display = 'block';

      // 主角從電玩店門內往外跑出來並跳起舉雙手
      player.position.copy(insideDoorPos);
      player.rotation.y = 0; // 面向南方（門外）
      doorTargetAngle = -Math.PI * 0.62;
      gameState = 'exiting';
      stateTimer = 0;
    });

    // =========================================================
    // 9. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 平滑旋轉電玩店的門（繞著門邊開關）
      doorPivot.rotation.y = THREE.MathUtils.lerp(
        doorPivot.rotation.y,
        doorTargetAngle,
        dt * 6
      );

      let isMoving = false;

      if (gameState === 'explore') {
        const turnSpeed = 2.6;
        const moveSpeed = 6.2;

        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        let moveDir = 0;
        if (keys.forward) moveDir += 1;
        if (keys.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const dx = Math.sin(player.rotation.y) * moveSpeed * moveDir * dt;
          const dz = Math.cos(player.rotation.y) * moveSpeed * moveDir * dt;

          // 分軸檢查碰撞，滑牆效果更自然
          if (canMoveTo(player.position.x + dx, player.position.z)) {
            player.position.x += dx;
            isMoving = true;
          }
          if (canMoveTo(player.position.x, player.position.z + dz)) {
            player.position.z += dz;
            isMoving = true;
          }
        }

        // 檢查主角距離電玩店門口是否小於 2 公尺
        const distToDoor = player.position.distanceTo(doorWorldPos);
        nearArcadeDoor = distToDoor <= 2.0;
        promptEl.style.display = nearArcadeDoor ? 'block' : 'none';
      } else if (gameState === 'entering') {
        // 開門後自動走進電玩店，然後黑幕淡入、開啟遊戲
        stateTimer += dt;
        isMoving = true;
        player.position.lerp(insideDoorPos, dt * 3.0);

        if (stateTimer > 0.7) {
          fadeOverlay.classList.add('active');
        }
        if (stateTimer > 1.35) {
          openArcadeGame();
        }
      } else if (gameState === 'exiting') {
        // 過關後從門內跑出、跳一下舉起雙手，最後關門恢復自由走動
        stateTimer += dt;
        const runTarget = new THREE.Vector3(doorWorldPos.x, 0, doorWorldPos.z + 2.2);

        if (stateTimer < 1.1) {
          isMoving = true;
          player.position.lerp(runTarget, dt * 3.8);
          player.position.y = 0;
        } else if (stateTimer < 2.0) {
          // 跳一下並高舉雙手慶祝
          const jumpPhase = (stateTimer - 1.1) / 0.9;
          player.position.y = Math.sin(jumpPhase * Math.PI) * 1.4;
          leftArmPivot.rotation.x = -Math.PI * 0.9;
          rightArmPivot.rotation.x = -Math.PI * 0.9;
          leftLegPivot.rotation.x = 0;
          rightLegPivot.rotation.x = 0;
        } else {
          player.position.y = 0;
          doorTargetAngle = 0; // 關上電玩店的門
          gameState = 'explore';
        }
      }

      // 走路時手腳自然前後擺動
      if (isMoving && gameState !== 'exiting') {
        walkTime += dt * 11;
        const swing = Math.sin(walkTime) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState === 'exiting' && stateTimer < 1.1) {
        walkTime += dt * 14;
        const swing = Math.sin(walkTime) * 0.8;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState !== 'exiting') {
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
      }

      // 更新小鎮路人沿路徑散步與手腳擺動
      for (const npc of npcs) {
        if (npc.pauseTimer > 0) {
          npc.pauseTimer -= dt;
          npc.lArmP.rotation.x = THREE.MathUtils.lerp(npc.lArmP.rotation.x, 0, dt * 8);
          npc.rArmP.rotation.x = THREE.MathUtils.lerp(npc.rArmP.rotation.x, 0, dt * 8);
          npc.lLegP.rotation.x = THREE.MathUtils.lerp(npc.lLegP.rotation.x, 0, dt * 8);
          npc.rLegP.rotation.x = THREE.MathUtils.lerp(npc.rLegP.rotation.x, 0, dt * 8);
          continue;
        }

        const target = npc.waypoints[npc.targetIndex];
        const dx = target.x - npc.group.position.x;
        const dz = target.z - npc.group.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist < 0.25) {
          npc.targetIndex = (npc.targetIndex + 1) % npc.waypoints.length;
          npc.pauseTimer = 0.6;
        } else {
          const step = Math.min(npc.speed * dt, dist);
          npc.group.position.x += (dx / dist) * step;
          npc.group.position.z += (dz / dist) * step;
          npc.group.rotation.y = Math.atan2(dx, dz);

          npc.walkPhase += dt * 9;
          const s = Math.sin(npc.walkPhase) * 0.55;
          npc.lArmP.rotation.x = s;
          npc.rArmP.rotation.x = -s;
          npc.lLegP.rotation.x = -s;
          npc.rLegP.rotation.x = s;
        }
      }

      // 更新草地與路邊的小貓、小兔子活動
      for (const animal of animals) {
        animal.angle += animal.speed * dt;
        const nextX = animal.centerX + Math.cos(animal.angle) * animal.radius;
        const nextZ = animal.centerZ + Math.sin(animal.angle) * animal.radius;

        const dx = nextX - animal.group.position.x;
        const dz = nextZ - animal.group.position.z;
        animal.group.position.x = nextX;
        animal.group.position.z = nextZ;
        animal.group.rotation.y = Math.atan2(dx, dz);

        if (animal.type === 'cat') {
          animal.tail.rotation.z = Math.sin(performance.now() * 0.01 + animal.angle) * 0.4;
        } else if (animal.type === 'rabbit') {
          animal.hopPhase += dt * 11;
          animal.group.position.y = Math.max(0, Math.sin(animal.hopPhase)) * 0.22;
        }
      }

      // 小狗柔和跟隨在主角側後方，尾巴搖擺
      const dogOffset = new THREE.Vector3(1.15, 0, -0.9).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const dogTarget = player.position.clone().add(dogOffset);
      dogTarget.y = 0;
      dog.position.lerp(dogTarget, dt * 4.2);
      dog.rotation.y = player.rotation.y;
      dogTail.rotation.z = Math.sin(performance.now() * 0.015) * 0.45;

      // 相機固定平滑跟隨在主角後上方
      const camOffset = new THREE.Vector3(0, 4.8, -7.2).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const desiredCamPos = player.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, dt * 6);
      camera.lookAt(
        player.position.x,
        player.position.y + 1.4,
        player.position.z
      );

      renderer.render(scene, camera);
    }

    // 視窗縮放時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 需求卡｜結果：成功｜2026/12/17 15:00:47

:::success
```tex!
再加上會動的物品 風車蝴蝶等等 你自由發揮

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以使用本地的 three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定，隱藏捲軸並避免手機誤觸選取與雙指縮放 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      touch-action: none;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "Noto Sans TC", sans-serif;
    }

    /* 3D 畫布填滿整個畫面 */
    #scene-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 畫面下方中央的提示文字（例如：按 E 開門） */
    #prompt-text {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      padding: 10px 22px;
      background: rgba(20, 20, 35, 0.85);
      color: #ffdd57;
      border: 2px solid #ff4da6;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 20;
      display: none;
      pointer-events: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
    }

    /* 過關後在畫面上方中央顯示的橫幅 */
    #clear-banner {
      position: fixed;
      top: 22px;
      left: 50%;
      transform: translateX(-50%);
      padding: 14px 28px;
      background: linear-gradient(135deg, #2b1055, #d4145a);
      color: #ffffff;
      border: 3px solid #ffe066;
      border-radius: 14px;
      font-size: 22px;
      font-weight: bold;
      letter-spacing: 1px;
      z-index: 30;
      display: none;
      pointer-events: none;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
      white-space: nowrap;
    }

    /* 轉場黑幕：進門時淡入變黑，出來時淡出 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 40;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕蓋在 3D 畫面上的 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 50;
      display: none;
      background: #000000;
    }

    /* 手機/平板觸控控制區：可透過媒體查詢或切換按鈕顯示 */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    #mobile-controls.force-show {
      display: block;
    }

    /* 左下角方向鍵容器 */
    #dpad {
      position: fixed;
      bottom: max(20px, env(safe-area-inset-bottom));
      left: max(18px, env(safe-area-inset-left));
      width: 156px;
      height: 156px;
      pointer-events: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
    }

    .dpad-btn {
      background: rgba(25, 25, 45, 0.45);
      border: 2px solid rgba(255, 255, 255, 0.85);
      border-radius: 14px;
      color: #ffffff;
      font-size: 24px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      backdrop-filter: blur(4px);
      -webkit-tap-highlight-color: transparent;
      cursor: pointer;
    }

    .dpad-btn:active,
    .dpad-btn.pressed {
      background: rgba(255, 77, 166, 0.85);
      border-color: #ffe066;
      transform: scale(0.95);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }
    #btn-right { grid-column: 3; grid-row: 2; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: max(36px, env(safe-area-inset-bottom));
      right: max(24px, env(safe-area-inset-right));
      width: 82px;
      height: 82px;
      border-radius: 50%;
      background: rgba(255, 46, 147, 0.85);
      border: 3px solid #ffffff;
      color: #ffffff;
      font-size: 30px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
      -webkit-tap-highlight-color: transparent;
      cursor: pointer;
    }

    #btn-action:active,
    #btn-action.pressed {
      transform: scale(0.92);
      background: rgba(255, 221, 87, 0.95);
      color: #2b1055;
      border-color: #2b1055;
    }

    /* 電腦測試時可隨時切換顯示/隱藏手機觸控按鈕的小開關 */
    #toggle-mobile-btn {
      position: fixed;
      top: 14px;
      right: 14px;
      padding: 7px 13px;
      background: rgba(20, 20, 35, 0.72);
      color: #ffffff;
      border: 1.5px solid rgba(255, 255, 255, 0.65);
      border-radius: 999px;
      font-size: 13px;
      font-weight: bold;
      z-index: 35;
      cursor: pointer;
      touch-action: manipulation;
    }

    #toggle-mobile-btn:hover {
      background: rgba(255, 77, 166, 0.85);
    }

    /* 手機尺寸或觸控裝置版面調整 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }

      /* 手機版將提示文字移到畫面上方，避免被按鈕擋住 */
      #prompt-text {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 8px 18px;
      }

      #clear-banner {
        top: 66px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="scene-container"></div>

  <!-- 提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="clear-banner"></div>

  <!-- 黑幕轉場 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 電動玩具遊戲 iframe -->
  <iframe id="game-frame" title="電玩店遊戲"></iframe>

  <!-- 電腦/手機皆可切換顯示觸控按鈕的開關 -->
  <button id="toggle-mobile-btn" type="button" aria-label="切換手機按鈕">📱 手機按鈕</button>

  <!-- 手機虛擬按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button id="btn-up" class="dpad-btn" type="button" aria-label="前進">↑</button>
      <button id="btn-left" class="dpad-btn" type="button" aria-label="左轉">←</button>
      <button id="btn-down" class="dpad-btn" type="button" aria-label="後退">↓</button>
      <button id="btn-right" class="dpad-btn" type="button" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" type="button" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================
    // 1. 基本場景、相機與渲染器設定
    // =========================================================
    const container = document.getElementById('scene-container');
    const promptEl = document.getElementById('prompt-text');
    const clearBannerEl = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');
    const mobileControlsEl = document.getElementById('mobile-controls');
    const toggleMobileBtn = document.getElementById('toggle-mobile-btn');

    // 建立 3D 場景，並設定天空背景色與柔和霧氣
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 35, 85);

    // 建立透視相機
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    // 建立 WebGL 渲染器並開啟陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // =========================================================
    // 2. 燈光設定（環境光 + 太陽光）
    // =========================================================
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x558855, 0.85);
    hemiLight.position.set(0, 30, 0);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfff5e0, 1.1);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 5;
    sunLight.shadow.camera.far = 70;
    const shadowBound = 24;
    sunLight.shadow.camera.left = -shadowBound;
    sunLight.shadow.camera.right = shadowBound;
    sunLight.shadow.camera.top = shadowBound;
    sunLight.shadow.camera.bottom = -shadowBound;
    scene.add(sunLight);

    // =========================================================
    // 3. 建立 40×40 草地與十字道路
    // =========================================================
    const WORLD_SIZE = 40;
    const HALF_WORLD = WORLD_SIZE / 2 - 0.8; // 保留一點邊界避免主角半身走出草地

    // 40×40 草地
    const grassGeo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE);
    const grassMat = new THREE.MeshStandardMaterial({ color: 0x5cb85c, roughness: 0.95 });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路（南北向 + 東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x44484e, roughness: 0.9 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, WORLD_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(WORLD_SIZE, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.021;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線標記
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xf5f5f5 });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.25, 2), dashMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.25), dashMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // 儲存所有不可穿越的碰撞盒（房子與樹幹）
    const colliders = [];
    function addBoxCollider(x, z, width, depth) {
      colliders.push({
        minX: x - width / 2,
        maxX: x + width / 2,
        minZ: z - depth / 2,
        maxZ: z + depth / 2
      });
    }

    // =========================================================
    // 4. 建立小鎮房子（一般民宅 + 深紫色電玩店）
    // =========================================================

    // 工具函式：建立「方塊 + 四角錐屋頂」房子
    function createPyramidHouse(x, z, w, h, d, wallColor, roofColor, rotY = 0) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 牆壁主體
      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 四角錐屋頂
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, h * 0.65, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.6 })
      );
      roof.position.y = h + (h * 0.65) / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x6e473b })
      );
      door.position.set(0, 1, d / 2 + 0.04);
      group.add(door);

      // 兩扇亮色窗戶
      const winMat = new THREE.MeshStandardMaterial({ color: 0xaee6ff, emissive: 0x224466, emissiveIntensity: 0.35 });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.12), winMat);
      winL.position.set(-w * 0.28, h * 0.62, d / 2 + 0.04);
      group.add(winL);
      const winR = winL.clone();
      winR.position.x = w * 0.28;
      group.add(winR);

      scene.add(group);
      // 記錄碰撞區域（預留一點寬容度）
      addBoxCollider(x, z, w + 0.6, d + 0.6);
    }

    // 工具函式：建立「多邊形主體 + 圓形屋頂」房子
    function createRoundRoofHouse(x, z, radius, h, sides, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 多邊形柱狀主體
      const wall = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, h, sides),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 圓頂（半球體）
      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(radius * 1.05, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.55 })
      );
      roof.position.y = h;
      roof.castShadow = true;
      group.add(roof);

      // 小門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2, 0.15),
        new THREE.MeshStandardMaterial({ color: 0x5d4037 })
      );
      door.position.set(0, 1, radius * 0.92);
      group.add(door);

      scene.add(group);
      addBoxCollider(x, z, radius * 2 + 0.5, radius * 2 + 0.5);
    }

    // 擺放多棟不同顏色與造型的房子
    createPyramidHouse(-10, -10, 5.5, 4.2, 5.2, 0xffd166, 0xd65a31, 0);        // 黃牆橘頂
    createPyramidHouse(11, 10, 5.2, 4.0, 5.0, 0x90e0ef, 0x1d3557, Math.PI);   // 藍牆深藍頂
    createRoundRoofHouse(-10.5, 10.5, 3.0, 4.0, 6, 0xf8c8dc, 0xc8553d);       // 粉紅六角形圓頂屋

    // ---- 重點建築：深紫色「GAME 電玩店」 ----
    const arcadePos = new THREE.Vector3(10, 0, -9);
    const arcadeW = 7.4;
    const arcadeH = 5.4;
    const arcadeD = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.copy(arcadePos);
    scene.add(arcadeGroup);

    // 電玩店深紫色主體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
      new THREE.MeshStandardMaterial({ color: 0x3b185f, roughness: 0.55, metalness: 0.15 })
    );
    arcadeBody.position.y = arcadeH / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 屋頂裝飾邊條（霓虹粉紅）
    const roofTrim = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW + 0.4, 0.35, arcadeD + 0.4),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, emissive: 0xff2e93, emissiveIntensity: 0.65 })
    );
    roofTrim.position.y = arcadeH + 0.17;
    arcadeGroup.add(roofTrim);

    // 使用 Canvas Texture 製作屋頂招牌「GAME 電玩店」（霓虹粉紅字）
    const signCanvas = document.createElement('canvas');
    signCanvas.width = 512;
    signCanvas.height = 160;
    const sctx = signCanvas.getContext('2d');
    sctx.fillStyle = '#18082b';
    sctx.fillRect(0, 0, 512, 160);
    sctx.strokeStyle = '#ff2e93';
    sctx.lineWidth = 10;
    sctx.strokeRect(8, 8, 496, 144);
    sctx.font = 'bold 68px "Microsoft JhengHei", sans-serif';
    sctx.textAlign = 'center';
    sctx.textBaseline = 'middle';
    sctx.shadowColor = '#ff2e93';
    sctx.shadowBlur = 22;
    sctx.fillStyle = '#ff5db1';
    sctx.fillText('GAME 電玩店', 256, 82);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(5.8, 1.8, 0.35),
      [
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshStandardMaterial({ color: 0x240b36 }),
        new THREE.MeshBasicMaterial({ map: signTexture }), // 正面貼招牌圖
        new THREE.MeshStandardMaterial({ color: 0x240b36 })
      ]
    );
    signBoard.position.set(0, arcadeH + 1.25, arcadeD / 2 - 0.15);
    arcadeGroup.add(signBoard);

    // 門口深色內襯（門打開後看起來有店內空間）
    const doorwayBack = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.7),
      new THREE.MeshBasicMaterial({ color: 0x0d0418 })
    );
    doorwayBack.position.set(0, 1.35, arcadeD / 2 + 0.02);
    arcadeGroup.add(doorwayBack);

    // 門的旋轉軸心（放在門的左邊，讓門能「繞著門邊轉開」）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-0.95, 0, arcadeD / 2 + 0.06);
    arcadeGroup.add(doorPivot);

    const arcadeDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.9, 2.7, 0.16),
      new THREE.MeshStandardMaterial({ color: 0xff2e93, roughness: 0.4, metalness: 0.3 })
    );
    arcadeDoorMesh.position.set(0.95, 1.35, 0);
    arcadeDoorMesh.castShadow = true;
    doorPivot.add(arcadeDoorMesh);

    // 金色門把
    const doorKnob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffdd57, metalness: 0.7, roughness: 0.2 })
    );
    doorKnob.position.set(1.65, 1.3, 0.12);
    doorPivot.add(doorKnob);

    // 電玩店兩側的霓虹裝飾窗
    const arcadeWinMat = new THREE.MeshStandardMaterial({
      color: 0x00f5d4,
      emissive: 0x00c2a8,
      emissiveIntensity: 0.6
    });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.3, 1.3, 0.12), arcadeWinMat);
    aWinL.position.set(-2.3, 2.6, arcadeD / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.3;
    arcadeGroup.add(aWinR);

    // 電玩店門口的世界座標（用來判斷 2 公尺內與進出門動畫）
    const doorWorldPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 + 0.6
    );
    const insideDoorPos = new THREE.Vector3(
      arcadePos.x,
      0,
      arcadePos.z + arcadeD / 2 - 0.8
    );

    // 電玩店碰撞盒
    addBoxCollider(arcadePos.x, arcadePos.z, arcadeW + 0.5, arcadeD + 0.4);

    // =========================================================
    // 5. 建立多棵不同顏色的樹
    // =========================================================
    function createTree(x, z, foliageColor, scale = 1) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.setScalar(scale);

      // 樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.22, 0.3, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x6f4e37, roughness: 0.9 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      // 樹冠（圓錐 + 圓球混搭更豐富）
      const leaves = new THREE.Mesh(
        new THREE.DodecahedronGeometry(1.25, 0),
        new THREE.MeshStandardMaterial({ color: foliageColor, roughness: 0.8 })
      );
      leaves.position.y = 2.5;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      addBoxCollider(x, z, 0.8 * scale, 0.8 * scale);
    }

    createTree(-16, -4, 0x2e8b57, 1.1);
    createTree(-15, -16, 0x3cb371, 0.95);
    createTree(-4, -15, 0xff9f1c, 1.0);   // 秋天橘色樹
    createTree(16, -15, 0x228b22, 1.15);
    createTree(16, -4, 0x66bb6a, 0.9);
    createTree(16, 15, 0xff70a6, 1.05);   // 粉色櫻花樹
    createTree(-16, 15, 0x2b9348, 1.1);
    createTree(-4, 15, 0x80b918, 0.95);

    // =========================================================
    // 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽子）與小狗
    // =========================================================
    const player = new THREE.Group();
    player.position.set(0, 0, 8); // 初始位置在十字路口南邊
    player.rotation.y = Math.PI;  // 面向北方（-Z 方向）
    scene.add(player);

    // 身體（方塊）
    const body = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.9, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3a86ff })
    );
    body.position.y = 1.15;
    body.castShadow = true;
    player.add(body);

    // 頭部（球形）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdcb0 })
    );
    head.position.y = 1.92;
    head.castShadow = true;
    player.add(head);

    // 眼睛（幫助看出正面方向）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x222222 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeL.position.set(-0.12, 1.95, 0.31);
    player.add(eyeL);
    const eyeR = eyeL.clone();
    eyeR.position.x = 0.12;
    player.add(eyeR);

    // 紅色帽子（帽冠 + 帽沿）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.6 });
    const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.33, 0.37, 0.28, 16), hatMat);
    hatCrown.position.y = 2.24;
    hatCrown.castShadow = true;
    player.add(hatCrown);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.46, 0.06, 16), hatMat);
    hatBrim.position.set(0, 2.13, 0.08);
    player.add(hatBrim);

    // 建立手腳旋轉軸心，方便走路時前後擺動
    const limbGeo = new THREE.CylinderGeometry(0.11, 0.1, 0.72, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0x3a86ff });
    const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.52, 0);
    const leftArm = new THREE.Mesh(limbGeo, armMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.52, 0);
    const rightArm = new THREE.Mesh(limbGeo, armMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.72, 0);
    const leftLeg = new THREE.Mesh(limbGeo, legMat);
    leftLeg.position.y = -0.36;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.72, 0);
    const rightLeg = new THREE.Mesh(limbGeo, legMat);
    rightLeg.position.y = -0.36;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    // ---- 跟著主角的小狗 ----
    const dog = new THREE.Group();
    dog.position.set(1.2, 0, 8.6);
    scene.add(dog);

    const dogFur = new THREE.MeshStandardMaterial({ color: 0xd4a373, roughness: 0.85 });
    const dogBody = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.34, 0.7), dogFur);
    dogBody.position.y = 0.35;
    dogBody.castShadow = true;
    dog.add(dogBody);

    const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.3, 0.32), dogFur);
    dogHead.position.set(0, 0.56, 0.32);
    dogHead.castShadow = true;
    dog.add(dogHead);

    const dogNose = new THREE.Mesh(
      new THREE.SphereGeometry(0.05, 8, 8),
      new THREE.MeshBasicMaterial({ color: 0x111111 })
    );
    dogNose.position.set(0, 0.53, 0.5);
    dog.add(dogNose);

    const dogEarMat = new THREE.MeshStandardMaterial({ color: 0x7f5539 });
    const earL = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.16, 0.08), dogEarMat);
    earL.position.set(-0.14, 0.72, 0.28);
    dog.add(earL);
    const earR = earL.clone();
    earR.position.x = 0.14;
    dog.add(earR);

    const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.04, 0.28, 6), dogFur);
    dogTail.position.set(0, 0.48, -0.4);
    dogTail.rotation.x = -0.6;
    dog.add(dogTail);

    const dogLegGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.22, 6);
    const legOffsets = [
      [-0.14, 0.11, 0.22],
      [0.14, 0.11, 0.22],
      [-0.14, 0.11, -0.22],
      [0.14, 0.11, -0.22]
    ];
    legOffsets.forEach(([lx, ly, lz]) => {
      const dLeg = new THREE.Mesh(dogLegGeo, dogFur);
      dLeg.position.set(lx, ly, lz);
      dog.add(dLeg);
    });

    // =========================================================
    // 6.5 建立小鎮路人與小動物（增加街道熱鬧感）
    // =========================================================
    const npcs = []; // 存放會走動的路人
    const animals = []; // 存放草地與路邊的小動物

    // 建立簡單路人角色（支援走路擺動）
    function createPedestrian(shirtColor, pantsColor, hairColor, waypoints, speed = 2.2) {
      const npcGroup = new THREE.Group();
      const start = waypoints[0];
      npcGroup.position.set(start.x, 0, start.z);
      scene.add(npcGroup);

      // 身體
      const npcBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.85, 0.42),
        new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.75 })
      );
      npcBody.position.y = 1.1;
      npcBody.castShadow = true;
      npcGroup.add(npcBody);

      // 頭與頭髮
      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.33, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffdcb0, roughness: 0.7 })
      );
      npcHead.position.y = 1.82;
      npcHead.castShadow = true;
      npcGroup.add(npcHead);

      const npcHair = new THREE.Mesh(
        new THREE.SphereGeometry(0.35, 14, 12, 0, Math.PI * 2, 0, Math.PI * 0.58),
        new THREE.MeshStandardMaterial({ color: hairColor, roughness: 0.8 })
      );
      npcHair.position.y = 1.85;
      npcHair.rotation.x = -0.2;
      npcGroup.add(npcHair);

      // 手腳軸心
      const pLimbGeo = new THREE.CylinderGeometry(0.1, 0.09, 0.68, 8);
      const pArmMat = new THREE.MeshStandardMaterial({ color: shirtColor });
      const pLegMat = new THREE.MeshStandardMaterial({ color: pantsColor });

      const lArmP = new THREE.Group();
      lArmP.position.set(-0.45, 1.45, 0);
      const lArm = new THREE.Mesh(pLimbGeo, pArmMat);
      lArm.position.y = -0.3;
      lArmP.add(lArm);
      npcGroup.add(lArmP);

      const rArmP = new THREE.Group();
      rArmP.position.set(0.45, 1.45, 0);
      const rArm = new THREE.Mesh(pLimbGeo, pArmMat);
      rArm.position.y = -0.3;
      rArmP.add(rArm);
      npcGroup.add(rArmP);

      const lLegP = new THREE.Group();
      lLegP.position.set(-0.18, 0.68, 0);
      const lLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      lLeg.position.y = -0.34;
      lLegP.add(lLeg);
      npcGroup.add(lLegP);

      const rLegP = new THREE.Group();
      rLegP.position.set(0.18, 0.68, 0);
      const rLeg = new THREE.Mesh(pLimbGeo, pLegMat);
      rLeg.position.y = -0.34;
      rLegP.add(rLeg);
      npcGroup.add(rLegP);

      npcs.push({
        group: npcGroup,
        lArmP,
        rArmP,
        lLegP,
        rLegP,
        waypoints,
        targetIndex: 1,
        speed,
        walkPhase: Math.random() * Math.PI * 2,
        pauseTimer: 0
      });
    }

    // 路人 1：在東西向道路散步
    createPedestrian(
      0xffbe0b,
      0x3a5a40,
      0x2b2d42,
      [
        { x: -16, z: 1.3 },
        { x: 16, z: 1.3 }
      ],
      2.1
    );

    // 路人 2：在南北向道路散步
    createPedestrian(
      0x9b5de5,
      0x22223b,
      0x5c3c24,
      [
        { x: -1.3, z: -16 },
        { x: -1.3, z: 16 }
      ],
      1.9
    );

    // 路人 3：在電玩店附近逛街
    createPedestrian(
      0x00bbf9,
      0x1d3557,
      0x111111,
      [
        { x: 4, z: -4.2 },
        { x: 15, z: -4.2 },
        { x: 15, z: 3.5 },
        { x: 4, z: 3.5 }
      ],
      2.3
    );

    // 建立小貓（草地與路邊慢悠悠走動、甩尾巴）
    function createCat(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.2) {
      const catGroup = new THREE.Group();
      catGroup.position.set(startX, 0, startZ);
      scene.add(catGroup);

      const catMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.8 });
      const cBody = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.26, 0.54), catMat);
      cBody.position.y = 0.25;
      cBody.castShadow = true;
      catGroup.add(cBody);

      const cHead = new THREE.Mesh(new THREE.SphereGeometry(0.18, 12, 12), catMat);
      cHead.position.set(0, 0.42, 0.26);
      cHead.castShadow = true;
      catGroup.add(cHead);

      // 尖尖貓耳朵
      const earGeo = new THREE.ConeGeometry(0.06, 0.14, 4);
      const cEarL = new THREE.Mesh(earGeo, catMat);
      cEarL.position.set(-0.1, 0.6, 0.24);
      cEarL.rotation.z = 0.2;
      catGroup.add(cEarL);
      const cEarR = new THREE.Mesh(earGeo, catMat);
      cEarR.position.set(0.1, 0.6, 0.24);
      cEarR.rotation.z = -0.2;
      catGroup.add(cEarR);

      // 細長尾巴
      const cTail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.36, 6), catMat);
      cTail.position.set(0, 0.42, -0.34);
      cTail.rotation.x = -0.5;
      catGroup.add(cTail);

      const cLegGeo = new THREE.CylinderGeometry(0.038, 0.038, 0.15, 6);
      [
        [-0.1, 0.075, 0.18],
        [0.1, 0.075, 0.18],
        [-0.1, 0.075, -0.18],
        [0.1, 0.075, -0.18]
      ].forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(cLegGeo, catMat);
        leg.position.set(lx, ly, lz);
        catGroup.add(leg);
      });

      animals.push({
        type: 'cat',
        group: catGroup,
        tail: cTail,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed
      });
    }

    // 建立小兔子（草地上跳跳走動）
    function createRabbit(furColor, startX, startZ, centerX, centerZ, radius, speed = 1.5) {
      const rabGroup = new THREE.Group();
      rabGroup.position.set(startX, 0, startZ);
      scene.add(rabGroup);

      const rabMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.85 });
      const rBody = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), rabMat);
      rBody.scale.set(0.9, 0.85, 1.2);
      rBody.position.y = 0.2;
      rBody.castShadow = true;
      rabGroup.add(rBody);

      const rHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 12), rabMat);
      rHead.position.set(0, 0.36, 0.22);
      rHead.castShadow = true;
      rabGroup.add(rHead);

      // 長兔耳
      const rEarGeo = new THREE.BoxGeometry(0.05, 0.24, 0.04);
      const rEarL = new THREE.Mesh(rEarGeo, rabMat);
      rEarL.position.set(-0.07, 0.56, 0.2);
      rEarL.rotation.x = -0.15;
      rabGroup.add(rEarL);
      const rEarR = rEarL.clone();
      rEarR.position.x = 0.07;
      rabGroup.add(rEarR);

      // 毛球小尾巴
      const rTail = new THREE.Mesh(new THREE.SphereGeometry(0.06, 8, 8), rabMat);
      rTail.position.set(0, 0.22, -0.26);
      rabGroup.add(rTail);

      animals.push({
        type: 'rabbit',
        group: rabGroup,
        centerX,
        centerZ,
        radius,
        angle: Math.random() * Math.PI * 2,
        speed,
        hopPhase: Math.random() * Math.PI * 2
      });
    }

    // 放兩隻小貓與兩隻小兔子到小鎮不同角落
    createCat(0xff9f1c, -6, 6, -6.5, 6.5, 2.2, 1.0);
    createCat(0xadb5bd, 6, 6, 6.5, 6.5, 2.0, 1.15);
    createRabbit(0xffffff, -6.5, -6.5, -6.5, -6.5, 2.4, 1.4);
    createRabbit(0xf4a261, 5.5, -13.5, 5.5, -13.5, 2.0, 1.25);

    // =========================================================
    // 6.8 建立會動的物品（旋轉風車、飛舞蝴蝶、轉動街頭霓虹燈牌）
    // =========================================================
    const windmills = [];
    const butterflies = [];
    const spinners = [];

    // 建立會轉動葉片的風車（塔身加上碰撞盒，避免穿模）
    function createWindmill(x, z, towerColor, bladeColor, speed = 1.4, rotY = 0) {
      const mill = new THREE.Group();
      mill.position.set(x, 0, z);
      mill.rotation.y = rotY;
      scene.add(mill);

      // 圓錐塔身
      const tower = new THREE.Mesh(
        new THREE.CylinderGeometry(0.75, 1.35, 5.2, 12),
        new THREE.MeshStandardMaterial({ color: towerColor, roughness: 0.75 })
      );
      tower.position.y = 2.6;
      tower.castShadow = true;
      tower.receiveShadow = true;
      mill.add(tower);

      // 圓頂帽
      const cap = new THREE.Mesh(
        new THREE.SphereGeometry(0.8, 12, 10, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: 0xd62828, roughness: 0.6 })
      );
      cap.position.y = 5.2;
      cap.castShadow = true;
      mill.add(cap);

      // 風車葉片旋轉中心（放在塔身正面偏上）
      const rotor = new THREE.Group();
      rotor.position.set(0, 4.1, 0.95);
      mill.add(rotor);

      const hub = new THREE.Mesh(
        new THREE.CylinderGeometry(0.18, 0.18, 0.35, 10),
        new THREE.MeshStandardMaterial({ color: 0x333333 })
      );
      hub.rotation.x = Math.PI / 2;
      rotor.add(hub);

      const bladeMat = new THREE.MeshStandardMaterial({ color: bladeColor, roughness: 0.65 });
      const strutMat = new THREE.MeshStandardMaterial({ color: 0x6f4e37 });

      // 四支風車葉片
      for (let i = 0; i < 4; i++) {
        const armGroup = new THREE.Group();
        armGroup.rotation.z = (i * Math.PI) / 2;

        const strut = new THREE.Mesh(new THREE.BoxGeometry(0.12, 2.3, 0.08), strutMat);
        strut.position.set(0, 1.15, 0.05);
        armGroup.add(strut);

        const sail = new THREE.Mesh(new THREE.BoxGeometry(0.55, 1.65, 0.04), bladeMat);
        sail.position.set(0.26, 1.35, 0.07);
        sail.castShadow = true;
        armGroup.add(sail);

        rotor.add(armGroup);
      }

      addBoxCollider(x, z, 2.2, 2.2);
      windmills.push({ rotor, speed });
    }

    // 在草地角落擺放兩座風車
    createWindmill(-16.5, 8.5, 0xf8f9fa, 0xffbe0b, 1.35, Math.PI * 0.25);
    createWindmill(16.5, 4.5, 0xfff3b0, 0x00bbf9, -1.5, -Math.PI * 0.35);

    // 建立會拍翅膀飛舞的蝴蝶
    function createButterfly(wingColor, accentColor, centerX, centerY, centerZ, rx, rz, speed = 1.6) {
      const bfGroup = new THREE.Group();
      bfGroup.position.set(centerX, centerY, centerZ);
      scene.add(bfGroup);

      const wingGeo = new THREE.BoxGeometry(0.28, 0.02, 0.22);
      const leftWingMat = new THREE.MeshStandardMaterial({
        color: wingColor,
        emissive: wingColor,
        emissiveIntensity: 0.2,
        roughness: 0.5
      });
      const rightWingMat = new THREE.MeshStandardMaterial({
        color: accentColor,
        emissive: accentColor,
        emissiveIntensity: 0.2,
        roughness: 0.5
      });

      const leftWingPivot = new THREE.Group();
      const leftWing = new THREE.Mesh(wingGeo, leftWingMat);
      leftWing.position.x = -0.14;
      leftWingPivot.add(leftWing);
      bfGroup.add(leftWingPivot);

      const rightWingPivot = new THREE.Group();
      const rightWing = new THREE.Mesh(wingGeo, rightWingMat);
      rightWing.position.x = 0.14;
      rightWingPivot.add(rightWing);
      bfGroup.add(rightWingPivot);

      const bodyMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.025, 0.025, 0.2, 6),
        new THREE.MeshBasicMaterial({ color: 0x222222 })
      );
      bodyMesh.rotation.x = Math.PI / 2;
      bfGroup.add(bodyMesh);

      butterflies.push({
        group: bfGroup,
        leftWingPivot,
        rightWingPivot,
        centerX,
        centerY,
        centerZ,
        rx,
        rz,
        angle: Math.random() * Math.PI * 2,
        flapPhase: Math.random() * Math.PI * 2,
        speed
      });
    }

    // 在樹叢與花草間放幾隻彩蝶
    createButterfly(0xff70a6, 0xffd670, -14, 2.2, -6, 2.6, 2.2, 1.5);
    createButterfly(0x70d6ff, 0xe9ff70, 14, 2.5, -13, 2.4, 2.6, 1.7);
    createButterfly(0xff9770, 0xff70a6, 14, 2.0, 13, 2.5, 2.0, 1.4);
    createButterfly(0xcaffbf, 0x9bf6ff, -6, 2.3, 13, 2.2, 2.4, 1.6);

    // 建立電玩店旁會轉動的霓虹遊戲標誌柱
    const neonPost = new THREE.Group();
    neonPost.position.set(5.4, 0, -5.4);
    scene.add(neonPost);

    const pole = new THREE.Mesh(
      new THREE.CylinderGeometry(0.1, 0.12, 3.2, 8),
      new THREE.MeshStandardMaterial({ color: 0x2b2d42, metalness: 0.5, roughness: 0.4 })
    );
    pole.position.y = 1.6;
    pole.castShadow = true;
    neonPost.add(pole);

    const emblem = new THREE.Mesh(
      new THREE.OctahedronGeometry(0.65, 0),
      new THREE.MeshStandardMaterial({
        color: 0xffdd57,
        emissive: 0xff4da6,
        emissiveIntensity: 0.55,
        roughness: 0.3
      })
    );
    emblem.position.y = 3.55;
    emblem.castShadow = true;
    neonPost.add(emblem);
    addBoxCollider(5.4, -5.4, 0.5, 0.5);
    spinners.push({ mesh: emblem, speed: 1.8 });

    // =========================================================
    // 7. 輸入控制（鍵盤 WASD / 方向鍵 / E 與手機虛擬按鈕）
    // =========================================================
    const keys = {
      forward: false,
      backward: false,
      left: false,
      right: false
    };

    // 清除所有按鍵狀態（避免視窗失焦或滑動離開按鈕時卡住）
    function clearAllKeys() {
      keys.forward = false;
      keys.backward = false;
      keys.left = false;
      keys.right = false;
      document.querySelectorAll('.dpad-btn, #btn-action').forEach((el) => {
        el.classList.remove('pressed');
      });
    }

    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = true;
      if (k === 'arrowdown' || k === 's') keys.backward = true;
      if (k === 'arrowleft' || k === 'a') keys.left = true;
      if (k === 'arrowright' || k === 'd') keys.right = true;
      if (k === 'e') triggerOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.forward = false;
      if (k === 'arrowdown' || k === 's') keys.backward = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    window.addEventListener('blur', clearAllKeys);

    // 綁定手機方向鍵觸控與滑鼠事件
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => {
        e.preventDefault();
        keys[keyName] = true;
        btn.classList.add('pressed');
      };
      const end = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointercancel', end);
      btn.addEventListener('pointerleave', end);
    }
    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    // 綁定右下角圓形「E」按鈕
    const actionBtn = document.getElementById('btn-action');
    actionBtn.addEventListener('pointerdown', (e) => {
      e.preventDefault();
      actionBtn.classList.add('pressed');
      triggerOpenDoor();
    });
    const releaseActionBtn = (e) => {
      e.preventDefault();
      actionBtn.classList.remove('pressed');
    };
    actionBtn.addEventListener('pointerup', releaseActionBtn);
    actionBtn.addEventListener('pointercancel', releaseActionBtn);
    actionBtn.addEventListener('pointerleave', releaseActionBtn);

    // 切換顯示/隱藏手機觸控按鈕（方便電腦直接點選測試）
    toggleMobileBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      const isShown =
        mobileControlsEl.classList.contains('force-show') ||
        window.getComputedStyle(mobileControlsEl).display !== 'none';
      if (isShown) {
        mobileControlsEl.classList.remove('force-show');
        mobileControlsEl.style.display = 'none';
      } else {
        mobileControlsEl.classList.add('force-show');
        mobileControlsEl.style.display = 'block';
      }
      clearAllKeys();
    });

    // =========================================================
    // 8. 遊戲狀態機：走路 / 開門進店 / 玩遊戲 / 過關跑出
    // =========================================================
    // 'explore' | 'entering' | 'inGame' | 'exiting'
    let gameState = 'explore';
    let doorTargetAngle = 0; // 0 = 關門, -Math.PI * 0.6 = 向外打開
    let stateTimer = 0;
    let walkTime = 0;
    let nearArcadeDoor = false;

    // 碰撞檢查函式：檢查 (nx, nz) 是否撞到房子或超出 40×40 草地
    function canMoveTo(nx, nz) {
      if (nx < -HALF_WORLD || nx > HALF_WORLD || nz < -HALF_WORLD || nz > HALF_WORLD) {
        return false;
      }
      const r = 0.48; // 主角碰撞半徑
      for (const box of colliders) {
        if (
          nx + r > box.minX &&
          nx - r < box.maxX &&
          nz + r > box.minZ &&
          nz - r < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 觸發開門進店流程
    function triggerOpenDoor() {
      if (gameState !== 'explore' || !nearArcadeDoor) return;
      gameState = 'entering';
      stateTimer = 0;
      doorTargetAngle = -Math.PI * 0.62;
      promptEl.style.display = 'none';
      // 主角轉向店門口準備走進去
      player.rotation.y = Math.PI;
    }

    // 載入並顯示 p5.js 遊戲 iframe
    function openArcadeGame() {
      gameState = 'inGame';
      gameFrame.style.display = 'block';
      gameFrame.src = './game/index.html';
      gameFrame.onload = () => {
        // 載入後讓遊戲取得鍵盤焦點，方便直接用方向鍵/空白鍵玩
        gameFrame.focus();
        if (gameFrame.contentWindow) {
          gameFrame.contentWindow.focus();
        }
      };
    }

    // 監聽來自 p5.js 遊戲的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      const score = data.score ?? 0;

      // 關閉遊戲 iframe 並淡出黑幕
      gameFrame.style.display = 'none';
      gameFrame.src = 'about:blank';
      fadeOverlay.classList.remove('active');

      // 顯示過關橫幅
      clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      clearBannerEl.style.display = 'block';

      // 主角從電玩店門內往外跑出來並跳起舉雙手
      player.position.copy(insideDoorPos);
      player.rotation.y = 0; // 面向南方（門外）
      doorTargetAngle = -Math.PI * 0.62;
      gameState = 'exiting';
      stateTimer = 0;
    });

    // =========================================================
    // 9. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 平滑旋轉電玩店的門（繞著門邊開關）
      doorPivot.rotation.y = THREE.MathUtils.lerp(
        doorPivot.rotation.y,
        doorTargetAngle,
        dt * 6
      );

      let isMoving = false;

      if (gameState === 'explore') {
        const turnSpeed = 2.6;
        const moveSpeed = 6.2;

        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        let moveDir = 0;
        if (keys.forward) moveDir += 1;
        if (keys.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const dx = Math.sin(player.rotation.y) * moveSpeed * moveDir * dt;
          const dz = Math.cos(player.rotation.y) * moveSpeed * moveDir * dt;

          // 分軸檢查碰撞，滑牆效果更自然
          if (canMoveTo(player.position.x + dx, player.position.z)) {
            player.position.x += dx;
            isMoving = true;
          }
          if (canMoveTo(player.position.x, player.position.z + dz)) {
            player.position.z += dz;
            isMoving = true;
          }
        }

        // 檢查主角距離電玩店門口是否小於 2 公尺
        const distToDoor = player.position.distanceTo(doorWorldPos);
        nearArcadeDoor = distToDoor <= 2.0;
        promptEl.style.display = nearArcadeDoor ? 'block' : 'none';
      } else if (gameState === 'entering') {
        // 開門後自動走進電玩店，然後黑幕淡入、開啟遊戲
        stateTimer += dt;
        isMoving = true;
        player.position.lerp(insideDoorPos, dt * 3.0);

        if (stateTimer > 0.7) {
          fadeOverlay.classList.add('active');
        }
        if (stateTimer > 1.35) {
          openArcadeGame();
        }
      } else if (gameState === 'exiting') {
        // 過關後從門內跑出、跳一下舉起雙手，最後關門恢復自由走動
        stateTimer += dt;
        const runTarget = new THREE.Vector3(doorWorldPos.x, 0, doorWorldPos.z + 2.2);

        if (stateTimer < 1.1) {
          isMoving = true;
          player.position.lerp(runTarget, dt * 3.8);
          player.position.y = 0;
        } else if (stateTimer < 2.0) {
          // 跳一下並高舉雙手慶祝
          const jumpPhase = (stateTimer - 1.1) / 0.9;
          player.position.y = Math.sin(jumpPhase * Math.PI) * 1.4;
          leftArmPivot.rotation.x = -Math.PI * 0.9;
          rightArmPivot.rotation.x = -Math.PI * 0.9;
          leftLegPivot.rotation.x = 0;
          rightLegPivot.rotation.x = 0;
        } else {
          player.position.y = 0;
          doorTargetAngle = 0; // 關上電玩店的門
          gameState = 'explore';
        }
      }

      // 走路時手腳自然前後擺動
      if (isMoving && gameState !== 'exiting') {
        walkTime += dt * 11;
        const swing = Math.sin(walkTime) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState === 'exiting' && stateTimer < 1.1) {
        walkTime += dt * 14;
        const swing = Math.sin(walkTime) * 0.8;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (gameState !== 'exiting') {
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
      }

      // 更新小鎮路人沿路徑散步與手腳擺動
      for (const npc of npcs) {
        if (npc.pauseTimer > 0) {
          npc.pauseTimer -= dt;
          npc.lArmP.rotation.x = THREE.MathUtils.lerp(npc.lArmP.rotation.x, 0, dt * 8);
          npc.rArmP.rotation.x = THREE.MathUtils.lerp(npc.rArmP.rotation.x, 0, dt * 8);
          npc.lLegP.rotation.x = THREE.MathUtils.lerp(npc.lLegP.rotation.x, 0, dt * 8);
          npc.rLegP.rotation.x = THREE.MathUtils.lerp(npc.rLegP.rotation.x, 0, dt * 8);
          continue;
        }

        const target = npc.waypoints[npc.targetIndex];
        const dx = target.x - npc.group.position.x;
        const dz = target.z - npc.group.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist < 0.25) {
          npc.targetIndex = (npc.targetIndex + 1) % npc.waypoints.length;
          npc.pauseTimer = 0.6;
        } else {
          const step = Math.min(npc.speed * dt, dist);
          npc.group.position.x += (dx / dist) * step;
          npc.group.position.z += (dz / dist) * step;
          npc.group.rotation.y = Math.atan2(dx, dz);

          npc.walkPhase += dt * 9;
          const s = Math.sin(npc.walkPhase) * 0.55;
          npc.lArmP.rotation.x = s;
          npc.rArmP.rotation.x = -s;
          npc.lLegP.rotation.x = -s;
          npc.rLegP.rotation.x = s;
        }
      }

      // 更新草地與路邊的小貓、小兔子活動
      for (const animal of animals) {
        animal.angle += animal.speed * dt;
        const nextX = animal.centerX + Math.cos(animal.angle) * animal.radius;
        const nextZ = animal.centerZ + Math.sin(animal.angle) * animal.radius;

        const dx = nextX - animal.group.position.x;
        const dz = nextZ - animal.group.position.z;
        animal.group.position.x = nextX;
        animal.group.position.z = nextZ;
        animal.group.rotation.y = Math.atan2(dx, dz);

        if (animal.type === 'cat') {
          animal.tail.rotation.z = Math.sin(performance.now() * 0.01 + animal.angle) * 0.4;
        } else if (animal.type === 'rabbit') {
          animal.hopPhase += dt * 11;
          animal.group.position.y = Math.max(0, Math.sin(animal.hopPhase)) * 0.22;
        }
      }

      // 更新旋轉風車葉片
      for (const mill of windmills) {
        mill.rotor.rotation.z += mill.speed * dt;
      }

      // 更新飛舞蝴蝶（繞圈飛行 + 左右翅膀拍動 + 微微上下起伏）
      for (const bf of butterflies) {
        bf.angle += bf.speed * dt;
        const nx = bf.centerX + Math.cos(bf.angle) * bf.rx;
        const nz = bf.centerZ + Math.sin(bf.angle) * bf.rz;
        const dx = nx - bf.group.position.x;
        const dz = nz - bf.group.position.z;

        bf.group.position.x = nx;
        bf.group.position.z = nz;
        bf.group.position.y = bf.centerY + Math.sin(bf.angle * 2) * 0.28;
        bf.group.rotation.y = Math.atan2(dx, dz);

        bf.flapPhase += dt * 18;
        const flap = Math.sin(bf.flapPhase) * 0.85;
        bf.leftWingPivot.rotation.z = flap;
        bf.rightWingPivot.rotation.z = -flap;
      }

      // 更新電玩店旁旋轉的霓虹八面體標誌
      for (const sp of spinners) {
        sp.mesh.rotation.y += sp.speed * dt;
      }

      // 小狗柔和跟隨在主角側後方，尾巴搖擺
      const dogOffset = new THREE.Vector3(1.15, 0, -0.9).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const dogTarget = player.position.clone().add(dogOffset);
      dogTarget.y = 0;
      dog.position.lerp(dogTarget, dt * 4.2);
      dog.rotation.y = player.rotation.y;
      dogTail.rotation.z = Math.sin(performance.now() * 0.015) * 0.45;

      // 相機固定平滑跟隨在主角後上方
      const camOffset = new THREE.Vector3(0, 4.8, -7.2).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const desiredCamPos = player.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, dt * 6);
      camera.lookAt(
        player.position.x,
        player.position.y + 1.4,
        player.position.z
      );

      renderer.render(scene, camera);
    }

    // 視窗縮放時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_3]()

---

## 詢問AI_4

> 需求卡｜結果：成功｜2026/12/17 15:01:40

:::success
```tex!
我要有車子 且不要穿模

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_4
::::spoiler 按下顯示_程式碼_4
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_4]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:25:22）

- [x] 有詢問 AI 的筆記紀錄（4 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
