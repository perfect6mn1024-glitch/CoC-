[!-- 下絵（ガイド画像）コントロール --.txt](https://github.com/user-attachments/files/36955117/--.--.txt)
<!-- 下絵（ガイド画像）コントロール -->
<div id="underlay-panel" style="position:fixed;right:16px;bottom:16px;z-index:9999;background:rgba(24,26,32,0.92);color:#f3f4f6;padding:12px 14px;border-radius:10px;font-family:sans-serif;font-size:12px;width:250px;box-shadow:0 6px 20px rgba(0,0,0,0.35);border:1px solid rgba(255,255,255,0.14);">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
    <strong>下絵ガイド設定</strong>
    <label style="cursor:pointer;display:flex;align-items:center;gap:4px;">
      <input type="checkbox" id="underlay-visible" checked> 表示
    </label>
  </div>

  <input type="file" id="underlay-file" accept="image/*" style="width:100%;margin-bottom:8px;font-size:11px;">

  <div style="margin-bottom:6px;">
    <div style="display:flex;justify-content:space-between;">
      <span>透過度</span>
      <span id="underlay-alpha-val">45%</span>
    </div>
    <input type="range" id="underlay-alpha" min="0" max="100" value="45" style="width:100%;">
  </div>

  <div style="margin-bottom:6px;">
    <div style="display:flex;justify-content:space-between;">
      <span>拡大率</span>
      <span id="underlay-scale-val">100%</span>
    </div>
    <input type="range" id="underlay-scale" min="20" max="300" value="100" style="width:100%;">
  </div>

  <div style="display:flex;gap:6px;margin-top:8px;">
    <button type="button" id="underlay-drag-mode" style="flex:1;padding:5px 8px;cursor:pointer;border-radius:6px;border:1px solid #60a5fa;background:#1d4ed8;color:#fff;">下絵をドラッグ移動: OFF</button>
    <button type="button" id="underlay-reset" style="padding:5px 8px;cursor:pointer;border-radius:6px;border:1px solid #6b7280;background:#374151;color:#fff;">リセット</button>
  </div>
</div>

<script>
(() => {
  const fileInput = document.getElementById('underlay-file');
  const visibleCheck = document.getElementById('underlay-visible');
  const alphaSlider = document.getElementById('underlay-alpha');
  const scaleSlider = document.getElementById('underlay-scale');
  const alphaVal = document.getElementById('underlay-alpha-val');
  const scaleVal = document.getElementById('underlay-scale-val');
  const dragModeBtn = document.getElementById('underlay-drag-mode');
  const resetBtn = document.getElementById('underlay-reset');

  // ページ内のメインCanvasを探して重ねる（見つからなければ画面全体を覆うCanvasを作成）
  const mainCanvas = document.querySelector('canvas');
  const overlay = document.createElement('canvas');
  overlay.id = 'underlay-overlay-canvas';
  overlay.style.position = mainCanvas ? 'absolute' : 'fixed';
  overlay.style.left = '0';
  overlay.style.top = '0';
  overlay.style.zIndex = '500';
  overlay.style.pointerEvents = 'none'; // 通常時は下のマップ編集操作を邪魔しない

  if (mainCanvas && mainCanvas.parentElement) {
    const parentStyle = getComputedStyle(mainCanvas.parentElement);
    if (parentStyle.position === 'static') {
      mainCanvas.parentElement.style.position = 'relative';
    }
    mainCanvas.parentElement.appendChild(overlay);
  } else {
    document.body.appendChild(overlay);
  }

  const ctx = overlay.getContext('2d');
  let img = null;
  let offsetX = 0;
  let offsetY = 0;
  let scale = 1;
  let alpha = 0.45;
  let visible = true;
  let dragMode = false;
  let isDragging = false;
  let startX = 0;
  let startY = 0;

  function syncCanvasSize() {
    if (mainCanvas) {
      overlay.width = mainCanvas.width || mainCanvas.clientWidth || window.innerWidth;
      overlay.height = mainCanvas.height || mainCanvas.clientHeight || window.innerHeight;
      overlay.style.width = (mainCanvas.clientWidth || overlay.width) + 'px';
      overlay.style.height = (mainCanvas.clientHeight || overlay.height) + 'px';
    } else {
      overlay.width = window.innerWidth;
      overlay.height = window.innerHeight;
    }
    render();
  }

  function render() {
    ctx.clearRect(0, 0, overlay.width, overlay.height);
    if (!img || !visible) return;

    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.translate(offsetX, offsetY);
    ctx.scale(scale, scale);
    ctx.drawImage(img, 0, 0);
    ctx.restore();
  }

  fileInput.addEventListener('change', (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      const loaded = new Image();
      loaded.onload = () => {
        img = loaded;
        offsetX = 20;
        offsetY = 20;
        scale = 1;
        scaleSlider.value = '100';
        scaleVal.textContent = '100%';
        syncCanvasSize();
      };
      loaded.src = ev.target.result;
    };
    reader.readAsDataURL(file);
  });

  visibleCheck.addEventListener('change', () => {
    visible = visibleCheck.checked;
    render();
  });

  alphaSlider.addEventListener('input', () => {
    alpha = Number(alphaSlider.value) / 100;
    alphaVal.textContent = `${alphaSlider.value}%`;
    render();
  });

  scaleSlider.addEventListener('input', () => {
    scale = Number(scaleSlider.value) / 100;
    scaleVal.textContent = `${scaleSlider.value}%`;
    render();
  });

  dragModeBtn.addEventListener('click', () => {
    dragMode = !dragMode;
    overlay.style.pointerEvents = dragMode ? 'auto' : 'none';
    overlay.style.cursor = dragMode ? 'grab' : 'default';
    dragModeBtn.textContent = `下絵をドラッグ移動: ${dragMode ? 'ON' : 'OFF'}`;
    dragModeBtn.style.background = dragMode ? '#15803d' : '#1d4ed8';
  });

  resetBtn.addEventListener('click', () => {
    offsetX = 0;
    offsetY = 0;
    scale = 1;
    alpha = 0.45;
    alphaSlider.value = '45';
    scaleSlider.value = '100';
    alphaVal.textContent = '45%';
    scaleVal.textContent = '100%';
    render();
  });

  overlay.addEventListener('pointerdown', (e) => {
    if (!dragMode) return;
    isDragging = true;
    startX = e.clientX - offsetX;
    startY = e.clientY - offsetY;
    overlay.style.cursor = 'grabbing';
  });

  window.addEventListener('pointermove', (e) => {
    if (!isDragging) return;
    offsetX = e.clientX - startX;
    offsetY = e.clientY - startY;
    render();
  });

  window.addEventListener('pointerup', () => {
    if (!isDragging) return;
    isDragging = false;
    overlay.style.cursor = dragMode ? 'grab' : 'default';
  });

  window.addEventListener('resize', syncCanvasSize);
  syncCanvasSize();
})();
</script>
</body
