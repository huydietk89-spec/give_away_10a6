<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Christmas Tree 3D ASCII - Lớp 10A6</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      height: 100%;
      background-color: #000000;
      overflow: hidden;
      font-family: Consolas, "Courier New", monospace;
      user-select: none;
      -webkit-user-select: none;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: grab;
    }
    canvas:active {
      cursor: grabbing;
    }
    .controls {
      position: fixed;
      bottom: 12px;
      right: 16px;
      display: flex;
      gap: 8px;
      z-index: 10;
      opacity: 0.45;
      transition: opacity 0.25s ease;
    }
    .controls:hover {
      opacity: 0.95;
    }
    .controls button {
      background: rgba(255, 255, 255, 0.08);
      color: #d8e6f3;
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-radius: 6px;
      padding: 5px 11px;
      font-family: Consolas, "Courier New", monospace;
      font-size: 12px;
      cursor: pointer;
    }
    .controls button:hover {
      background: rgba(255, 255, 255, 0.18);
      color: #ffffff;
    }
  </style>
</head>
<body>
  <canvas id="scene"></canvas>
  <div class="controls">
    <button id="btnPause" title="Phím Space">Tạm dừng</button>
    <button id="btnReset" title="Phím R">Chạy lại</button>
  </div>

  <script>
    // ==========================================
    // CẤU HÌNH MÀN HÌNH & DANH SÁCH TÊN (47 TÊN)
    // ==========================================
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");
    const btnPause = document.getElementById("btnPause");
    const btnReset = document.getElementById("btnReset");

    const LEFT_NAMES = [
      "Đoàn Thị Lan Anh",
      "Ngô Vĩnh Thiên Ân",
      "Hồ Băng Băng",
      "Hoàng Thị Kim Châu",
      "Nguyễn Hoàng Diệu",
      "Trần Khánh Dinh",
      "Trương Tấn Dũng",
      "Lê Viết Tùng Dương",
      "Lê Thị Quỳnh Dương",
      "Phan Thanh Duy",
      "Ngô Hồng Hà",
      "Lê Quang Hải",
      "Ngô Gia Hân",
      "Đoàn Lê Thu Hiền",
      "Võ Văn Hiền",
      "Nguyễn Công Hưng",
      "Nguyễn Duy Hưng",
      "Lê Đức Nhật Huy",
      "Lương Khánh Huyền",
      "Nguyễn Đăng Khôi",
      "Nguyễn Đoàn Gia Kiệt",
      "Trần Ngọc Long",
      "Văn Tiến Long",
      "Nguyễn Thị Phương Mỹ"
    ];

    const RIGHT_NAMES = [
      "Lê Phước Nguyên",
      "Văn Thị Phong Nhã",
      "Văn Thị Tuyết Nhi",
      "Nguyễn Thị Tuyết Nhi",
      "Lê Hồng Quân",
      "Lê Tuấn Sang",
      "Hoàng Việt Anh Tài",
      "Văn Thành Tâm",
      "Đào Nguyễn Thiện Tâm",
      "Nguyễn Hữu Thành",
      "Lê Thị Thủy Tiên",
      "Phan Văn Trường Thiện",
      "Nguyễn Thiện",
      "Trịnh Đình Thông",
      "Trần Ngọc Anh Thư",
      "Hồ Xuân Tiến",
      "Nguyễn Thị Ngọc Trâm",
      "Lê Thanh Minh Triết",
      "Mai Đức Tú",
      "Mai Thanh Kiến Văn",
      "Trần Triệu Vy",
      "Nguyễn Thị Thảo Nhi",
      "Võ Tuần Kiệt"
    ];

    // Bảng màu Giáng Sinh nhẹ nhàng phát sáng cho các tên
    const NAME_COLORS = [
      { text: "#fff4d2", glow: "rgba(255, 215, 90, 0.75)" },
      { text: "#d9f7ff", glow: "rgba(95, 210, 255, 0.75)" },
      { text: "#ffdce5", glow: "rgba(255, 115, 160, 0.75)" },
      { text: "#dcffe8", glow: "rgba(95, 235, 150, 0.75)" }
    ];

    const NAMES_REVEAL_TIME = 6.2; // Thời điểm toàn bộ 47 tên cùng lúc xuất hiện (giây)

    const ASCII_RAMP = " .:-=+*#%@";
    const TAU = Math.PI * 2;
    const GROUND_Y = -1.32;
    const TREE_TOP_Y = 1.48;
    const TREE_BOT_Y = -1.25;

    let width = window.innerWidth;
    let height = window.innerHeight;
    let dpr = Math.min(window.devicePixelRatio || 1, 2);

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.floor(width * dpr);
      canvas.height = Math.floor(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    function randUniform(min, max) {
      return min + Math.random() * (max - min);
    }

    function normalize(vx, vy, vz) {
      const len = Math.hypot(vx, vy, vz) || 1.0;
      return [vx / len, vy / len, vz / len];
    }

    function clampColor(r, g, b) {
      const cr = Math.max(0, Math.min(255, r | 0));
      const cg = Math.max(0, Math.min(255, g | 0));
      const cb = Math.max(0, Math.min(255, b | 0));
      return `rgb(${cr},${cg},${cb})`;
    }

    class PointCloud3D {
      constructor() {
        this.points = [];
      }

      addPoint(x, y, z, nx, ny, nz, color, reveal, spec = 0.25) {
        const [nnx, nny, nnz] = normalize(nx, ny, nz);
        this.points.push({
          x, y, z,
          nx: nnx, ny: nny, nz: nnz,
          r: color[0], g: color[1], b: color[2],
          reveal,
          spec,
          phase: randUniform(0, TAU)
        });
      }
    }

    // ==========================================
    // CÁC HÀM TẠO KHỐI 3D (CÂY, ĐẾ TUYẾT, SAO, QUÀ, CHÂU)
    // ==========================================
    function buildTree(cloud) {
      const layers = 56;
      for (let i = 0; i < layers; i++) {
        const t = i / (layers - 1);
        const y = TREE_TOP_Y - t * (TREE_TOP_Y - TREE_BOT_Y);
        const tierWave = 0.84 + 0.16 * Math.sin(t * Math.PI * 11.0);
        const baseRadius = (0.04 + 1.18 * Math.pow(t, 0.88)) * tierWave;

        const circumference = TAU * baseRadius;
        const count = Math.max(8, Math.floor(circumference / 0.082));
        const revealT = 0.2 + t * 1.9;

        for (let j = 0; j < count; j++) {
          const ang = (j / count) * TAU + randUniform(-0.08, 0.08);
          const rJitter = baseRadius * randUniform(0.86, 1.05);
          const x = rJitter * Math.cos(ang);
          const z = rJitter * Math.sin(ang);
          const yJit = y + randUniform(-0.025, 0.025);

          const shade = randUniform(0.75, 1.15);
          const color = [26 * shade, 165 * shade, 48 * shade];
          cloud.addPoint(x, yJit, z, Math.cos(ang), 0.42, Math.sin(ang), color, revealT, 0.18);
        }
      }
    }

    function buildSnowBase(cloud) {
      const rings = 16;
      for (let rIdx = 0; rIdx < rings; rIdx++) {
        const frac = (rIdx + 1) / rings;
        const radius = 0.25 + frac * 1.58;
        const count = Math.floor((TAU * radius) / 0.095);
        const revealT = 2.0 + frac * 0.9;

        for (let j = 0; j < count; j++) {
          const ang = (j / count) * TAU + randUniform(-0.05, 0.05);
          const rad = radius + randUniform(-0.025, 0.025);
          const x = rad * Math.cos(ang);
          const z = rad * Math.sin(ang);
          const y = GROUND_Y + 0.015 * Math.sin(rad * 5.0);
          cloud.addPoint(x, y, z, 0.0, 1.0, 0.0, [195, 215, 238], revealT, 0.45);
        }
      }
    }

    function buildTopStar(cloud) {
      const cy = TREE_TOP_Y + 0.14;
      const outerR = 0.22;
      const innerR = 0.09;
      const vertices = [];

      for (let k = 0; k < 10; k++) {
        const ang = Math.PI / 2 + k * (Math.PI / 5);
        const r = k % 2 === 0 ? outerR : innerR;
        vertices.push([r * Math.cos(ang), cy + r * Math.sin(ang)]);
      }

      for (const zLayer of [-0.035, 0.0, 0.035]) {
        const scaleZ = zLayer !== 0 ? 0.72 : 1.0;
        for (let idx = 0; idx < 10; idx++) {
          const [x1, y1] = vertices[idx];
          const [x2, y2] = vertices[(idx + 1) % 10];
          const steps = 7;
          for (let s = 0; s < steps; s++) {
            const u = s / steps;
            const px = (x1 + (x2 - x1) * u) * scaleZ;
            const py = cy + (y1 - cy + (y2 - y1) * u) * scaleZ;
            cloud.addPoint(px, py, zLayer, px, py - cy, zLayer * 8, [255, 215, 45], 2.95, 0.85);
          }
        }
        cloud.addPoint(0.0, cy, zLayer, 0.0, 0.0, zLayer >= 0 ? 1.0 : -1.0, [255, 230, 80], 2.95, 0.9);
      }
    }

    function buildGarland(cloud) {
      const steps = 230;
      const turns = 4.3;
      for (let i = 0; i < steps; i++) {
        const t = i / (steps - 1);
        const y = TREE_TOP_Y - 0.12 - t * (TREE_TOP_Y - TREE_BOT_Y - 0.18);
        const tierWave = 0.86 + 0.14 * Math.sin(t * Math.PI * 11.0);
        const radius = (0.06 + 1.18 * Math.pow(t, 0.88)) * tierWave + 0.045;
        const ang = t * turns * TAU;
        const revealT = 3.3 + t * 1.3;

        for (const dy of [-0.025, 0.0, 0.025]) {
          const x = radius * Math.cos(ang);
          const z = radius * Math.sin(ang);
          cloud.addPoint(x, y + dy, z, Math.cos(ang), 0.25, Math.sin(ang), [235, 42, 52], revealT, 0.55);
        }
      }
    }

    function addSphere(cloud, cx, cy, cz, radius, color, reveal, spec = 0.75, stepAng = 0.45) {
      const latSteps = Math.max(4, Math.floor(Math.PI / stepAng));
      for (let i = 0; i <= latSteps; i++) {
        const phi = -Math.PI / 2 + (i / latSteps) * Math.PI;
        const cosP = Math.cos(phi);
        const sinP = Math.sin(phi);
        const lonSteps = Math.max(4, Math.floor((TAU * cosP) / stepAng));
        for (let j = 0; j < lonSteps; j++) {
          const theta = (j / lonSteps) * TAU;
          const nx = cosP * Math.cos(theta);
          const ny = sinP;
          const nz = cosP * Math.sin(theta);
          cloud.addPoint(
            cx + radius * nx,
            cy + radius * ny,
            cz + radius * nz,
            nx, ny, nz,
            color,
            reveal,
            spec
          );
        }
      }
    }

    function addGiftBox(cloud, cx, cz, size, yaw, boxColor, ribbonColor, reveal) {
      const [sx, sy, sz] = size;
      const hx = sx / 2, hy = sy / 2, hz = sz / 2;
      const cy = GROUND_Y + hy + 0.01;
      const cosY = Math.cos(yaw);
      const sinY = Math.sin(yaw);

      const step = 0.048;
      const nxSteps = Math.max(3, Math.floor(sx / step));
      const nySteps = Math.max(3, Math.floor(sy / step));
      const nzSteps = Math.max(3, Math.floor(sz / step));

      function pushLocal(lx, ly, lz, lnx, lny, lnz) {
        const isRibbon = Math.abs(lx) < 0.042 || Math.abs(lz) < 0.042;
        const col = isRibbon ? ribbonColor : boxColor;
        const sp = isRibbon ? 0.75 : 0.35;

        const rx = lx * cosY + lz * sinY + cx;
        const rz = -lx * sinY + lz * cosY + cz;
        const rnx = lnx * cosY + lnz * sinY;
        const rnz = -lnx * sinY + lnz * cosY;
        cloud.addPoint(rx, cy + ly, rz, rnx, lny, rnz, col, reveal, sp);
      }

      for (let ix = 0; ix <= nxSteps; ix++) {
        const lx = -hx + (ix / nxSteps) * sx;
        for (let iy = 0; iy <= nySteps; iy++) {
          const ly = -hy + (iy / nySteps) * sy;
          pushLocal(lx, ly, hz, 0, 0, 1);
          pushLocal(lx, ly, -hz, 0, 0, -1);
        }
      }

      for (let iz = 1; iz < nzSteps; iz++) {
        const lz = -hz + (iz / nzSteps) * sz;
        for (let iy = 0; iy <= nySteps; iy++) {
          const ly = -hy + (iy / nySteps) * sy;
          pushLocal(hx, ly, lz, 1, 0, 0);
          pushLocal(-hx, ly, lz, -1, 0, 0);
        }
      }

      for (let ix = 1; ix < nxSteps; ix++) {
        const lx = -hx + (ix / nxSteps) * sx;
        for (let iz = 1; iz < nzSteps; iz++) {
          const lz = -hz + (iz / nzSteps) * sz;
          pushLocal(lx, hy, lz, 0, 1, 0);
        }
      }

      const bowY = cy + hy + 0.03;
      for (const bxLocal of [-0.055, 0.0, 0.055]) {
        const bx = cx + bxLocal * cosY;
        const bz = cz - bxLocal * sinY;
        addSphere(cloud, bx, bowY, bz, 0.042, ribbonColor, reveal + 0.15, 0.85, 0.75);
      }
    }

    function buildGifts(cloud) {
      const gifts = [
        [0.42, 1.18, [0.34, 0.30, 0.34], 0.35, [35, 130, 255], [255, 215, 30], 4.3],
        [1.08, 0.76, [0.36, 0.28, 0.32], -0.42, [235, 45, 45], [255, 220, 60], 4.7],
        [-0.56, 1.12, [0.32, 0.26, 0.32], 0.28, [40, 185, 95], [255, 80, 90], 5.0],
        [-1.12, 0.65, [0.34, 0.32, 0.30], -0.30, [175, 65, 235], [255, 225, 90], 5.3],
        [0.85, -0.95, [0.34, 0.28, 0.34], 0.50, [245, 145, 35], [255, 255, 255], 5.6],
        [-0.82, -0.98, [0.34, 0.30, 0.32], -0.45, [45, 200, 225], [255, 70, 120], 5.8]
      ];
      for (const [cx, cz, size, yaw, bCol, rCol, rev] of gifts) {
        addGiftBox(cloud, cx, cz, size, yaw, bCol, rCol, rev);
      }
    }

    function buildOrnaments(cloud) {
      const palette = [
        [255, 55, 65],
        [60, 160, 255],
        [255, 215, 50],
        [255, 105, 185],
        [65, 235, 215],
        [245, 245, 255]
      ];
      const count = 46;
      for (let i = 0; i < count; i++) {
        const t = 0.14 + (i / count) * 0.80;
        const y = TREE_TOP_Y - t * (TREE_TOP_Y - TREE_BOT_Y);
        const tierWave = 0.86 + 0.14 * Math.sin(t * Math.PI * 11.0);
        const radius = (0.05 + 1.18 * Math.pow(t, 0.88)) * tierWave + 0.04;
        const ang = i * 2.39996;
        const cx = radius * Math.cos(ang);
        const cz = radius * Math.sin(ang);
        const col = palette[i % palette.length];
        const revealT = 5.4 + (i / count) * 0.7;
        addSphere(cloud, cx, y, cz, 0.068, col, revealT, 0.95, 0.58);
      }
    }

    // ==========================================
    // HÀM VẼ 47 TÊN CHIA ĐỀU 2 BÊN CÂY THÔNG
    // ==========================================
    function drawSideNames(elapsed, cxScreen, baseScale, fov, camZ) {
      if (elapsed < NAMES_REVEAL_TIME) return;

      const age = elapsed - NAMES_REVEAL_TIME;
      const t = Math.min(1.0, age / 0.95);
      // Hiệu ứng mượt cubic ease-out khi tất cả tên đồng loạt tỏa ra 2 bên
      const ease = 1 - Math.pow(1 - t, 3);
      const slideOffset = (1 - ease) * 18;

      const maxRows = Math.max(LEFT_NAMES.length, RIGHT_NAMES.length);
      const topPad = Math.max(46, height * 0.068);
      const botPad = Math.max(38, height * 0.055);
      const usableHeight = Math.max(240, height - topPad - botPad);
      const rowStep = usableHeight / (maxRows - 1);

      const nameFontSize = Math.max(8, Math.min(14, Math.floor(rowStep * 0.64)));
      ctx.font = `600 ${nameFontSize}px "Segoe UI", Tahoma, Consolas, sans-serif`;

      // Tính khoảng cách an toàn ngoài tán cây thông để không đè lên cây
      const treeHalfWidth = (1.28 * fov) / camZ;
      const innerGap = Math.max(18, baseScale * 0.032);
      const leftAnchorX = Math.max(135, cxScreen - treeHalfWidth - innerGap) - slideOffset;
      const rightAnchorX = Math.min(width - 135, cxScreen + treeHalfWidth + innerGap) + slideOffset;

      ctx.save();
      ctx.textBaseline = "middle";

      // Tiêu đề lớp phía trên cùng xuất hiện cùng lúc
      ctx.globalAlpha = ease;
      ctx.textAlign = "center";
      ctx.font = `bold ${Math.max(12, nameFontSize + 3)}px "Segoe UI", Tahoma, sans-serif`;
      ctx.shadowColor = "rgba(255, 215, 70, 0.85)";
      ctx.shadowBlur = 12;
      ctx.fillStyle = "#ffe57f";
      ctx.fillText("★ LỚP 10A6 - MERRY CHRISTMAS ★", cxScreen, topPad * 0.48);

      // Vẽ cột bên trái (24 tên - căn phải hướng vào cây tạo dáng cân đối)
      ctx.font = `600 ${nameFontSize}px "Segoe UI", Tahoma, sans-serif`;
      ctx.textAlign = "right";
      const leftOffsetY = ((maxRows - LEFT_NAMES.length) * rowStep) * 0.5;

      for (let i = 0; i < LEFT_NAMES.length; i++) {
        const y = topPad + leftOffsetY + i * rowStep;
        const theme = NAME_COLORS[i % NAME_COLORS.length];
        const twinkle = 0.82 + 0.18 * Math.sin(elapsed * 2.6 + i * 0.45);

        ctx.globalAlpha = ease * twinkle;
        ctx.shadowColor = theme.glow;
        ctx.shadowBlur = 8;
        ctx.fillStyle = theme.text;
        ctx.fillText(`${LEFT_NAMES[i]}  ✦`, leftAnchorX, y);
      }

      // Vẽ cột bên phải (23 tên - căn trái mở rộng ra ngoài tạo dáng cân đối)
      ctx.textAlign = "left";
      const rightOffsetY = ((maxRows - RIGHT_NAMES.length) * rowStep) * 0.5;

      for (let i = 0; i < RIGHT_NAMES.length; i++) {
        const y = topPad + rightOffsetY + i * rowStep;
        const theme = NAME_COLORS[(i + 2) % NAME_COLORS.length];
        const twinkle = 0.82 + 0.18 * Math.sin(elapsed * 2.6 + (i + 1) * 0.45);

        ctx.globalAlpha = ease * twinkle;
        ctx.shadowColor = theme.glow;
        ctx.shadowBlur = 8;
        ctx.fillStyle = theme.text;
        ctx.fillText(`✦  ${RIGHT_NAMES[i]}`, rightAnchorX, y);
      }

      ctx.restore();
    }

    // ==========================================
    // KHỞI TẠO DỮ LIỆU & TƯƠNG TÁC
    // ==========================================
    const cloud = new PointCloud3D();
    buildTree(cloud);
    buildSnowBase(cloud);
    buildTopStar(cloud);
    buildGarland(cloud);
    buildGifts(cloud);
    buildOrnaments(cloud);

    const starChoices = [".", ".", "+", "*"];
    const stars = Array.from({ length: 180 }, () => ({
      nx: Math.random(),
      ny: Math.random(),
      ch: starChoices[Math.floor(Math.random() * starChoices.length)],
      phase: randUniform(0, TAU)
    }));

    let angleY = 0.0;
    let pitch = 0.25;
    let paused = false;
    let startTime = performance.now();
    let lastFrameTime = startTime;
    let isDragging = false;
    let lastX = 0;
    let lastY = 0;

    function togglePause() {
      paused = !paused;
      btnPause.textContent = paused ? "Tiếp tục" : "Tạm dừng";
    }

    function resetAnimation() {
      startTime = performance.now();
      angleY = 0.0;
      pitch = 0.25;
    }

    btnPause.addEventListener("click", togglePause);
    btnReset.addEventListener("click", resetAnimation);

    window.addEventListener("keydown", (e) => {
      if (e.code === "Space") {
        e.preventDefault();
        togglePause();
      } else if (e.key === "r" || e.key === "R") {
        resetAnimation();
      }
    });

    canvas.addEventListener("pointerdown", (e) => {
      isDragging = true;
      lastX = e.clientX;
      lastY = e.clientY;
    });

    window.addEventListener("pointermove", (e) => {
      if (!isDragging) return;
      const dx = e.clientX - lastX;
      const dy = e.clientY - lastY;
      angleY += dx * 0.008;
      pitch = Math.max(-0.15, Math.min(0.85, pitch + dy * 0.005));
      lastX = e.clientX;
      lastY = e.clientY;
    });

    window.addEventListener("pointerup", () => {
      isDragging = false;
    });

    // ==========================================
    // VÒNG LẶP RENDER 60 FPS
    // ==========================================
    const [lx, ly, lz] = normalize(0.45, 0.72, 0.65);
    const rampLen = ASCII_RAMP.length - 1;

    function render(now) {
      const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
      lastFrameTime = now;
      const elapsed = (now - startTime) / 1000;

      if (!paused && !isDragging) {
        angleY += 1.12 * dt;
      }

      ctx.fillStyle = "#000000";
      ctx.fillRect(0, 0, width, height);

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      // 1. Vẽ nền sao lấp lánh
      ctx.font = "11px Consolas, 'Courier New', monospace";
      for (let i = 0; i < stars.length; i++) {
        const s = stars[i];
        const twinkle = 0.45 + 0.55 * Math.sin(elapsed * 2.5 + s.phase);
        const val = Math.floor(70 + 175 * twinkle);
        ctx.fillStyle = `rgb(${val},${val},${val})`;
        ctx.fillText(s.ch, s.nx * width, s.ny * height);
      }

      // 2. Chiếu 3D và sắp xếp chiều sâu
      const cosY = Math.cos(angleY);
      const sinY = Math.sin(angleY);
      const cosP = Math.cos(pitch);
      const sinP = Math.sin(pitch);

      const baseScale = Math.min(width, height * 1.15);
      const fov = baseScale * 0.84;
      const camZ = 5.45;
      const cxScreen = width * 0.5;
      const cyScreen = height * 0.51;
      const fontSize = Math.max(8, Math.round(baseScale / 78));

      const projected = [];
      const pts = cloud.points;

      for (let i = 0; i < pts.length; i++) {
        const p = pts[i];
        if (elapsed < p.reveal) continue;

        const age = elapsed - p.reveal;
        const pop = Math.min(1.0, age / 0.25);
        const scaleIn = 0.65 + 0.35 * pop;

        const px0 = p.x * scaleIn;
        const py0 = p.y * scaleIn;
        const pz0 = p.z * scaleIn;

        const rx = px0 * cosY + pz0 * sinY;
        const rz = -px0 * sinY + pz0 * cosY;
        const ry = py0;

        const y1 = ry * cosP - rz * sinP;
        const z1 = ry * sinP + rz * cosP;

        const denom = camZ - z1;
        if (denom <= 0.4) continue;

        const proj = fov / denom;
        const sx = cxScreen + rx * proj;
        const sy = cyScreen - y1 * proj;

        const rnx = p.nx * cosY + p.nz * sinY;
        const rnz = -p.nx * sinY + p.nz * cosY;
        const rny = p.ny;
        const ny1 = rny * cosP - rnz * sinP;
        const nz1 = rny * sinP + rnz * cosP;

        const diff = Math.max(0.0, rnx * lx + ny1 * ly + nz1 * lz);
        const sparkle = 0.08 * Math.sin(elapsed * 4.5 + p.phase);
        const highlight = Math.pow(diff, 2.2) * p.spec * 115.0;

        const depthFade = Math.max(0.45, Math.min(1.12, (z1 + 2.2) / 3.4));
        const light = (0.30 + 0.85 * diff + sparkle) * depthFade * pop;

        const color = clampColor(
          p.r * light + highlight,
          p.g * light + highlight,
          p.b * light + highlight
        );

        const lum = Math.min(
          1.0,
          Math.max(0.0, (0.22 + 0.78 * diff + p.spec * 0.35 * Math.pow(diff, 1.5)) * depthFade)
        );
        const ch = ASCII_RAMP[Math.floor(lum * rampLen)];

        projected.push({ z: z1, sx, sy, ch, color });
      }

      projected.sort((a, b) => a.z - b.z);

      // 3. Vẽ các ký tự ASCII 3D lên Canvas
      ctx.font = `bold ${fontSize}px Consolas, "Courier New", monospace`;
      for (let i = 0; i < projected.length; i++) {
        const item = projected[i];
        ctx.fillStyle = item.color;
        ctx.fillText(item.ch, item.sx, item.sy);
      }

      // 4. Vẽ toàn bộ 47 tên xuất hiện đồng loạt chia đều 2 bên cây thông
      drawSideNames(elapsed, cxScreen, baseScale, fov, camZ);

      requestAnimationFrame(render);
    }

    requestAnimationFrame(render);
  </script>
</body>
</html>
