# vineyard_attendance
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ATTENDANCE MANAGEMENT SYSTEM</title>
  <style>
    * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body {
      background-color: #0d0d0d;
      color: #f5f5f5;
      margin: 0;
      padding: 20px;
    }
    h1 {
      color: #ffd700;
      text-align: center;
      letter-spacing: 2px;
      margin-bottom: 5px;
      font-size: 2rem;
    }
    .subtitle {
      text-align: center;
      color: #aaa;
      margin-bottom: 25px;
      font-size: 0.9rem;
    }
    .container {
      max-width: 900px;
      margin: 0 auto;
    }
    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin-bottom: 20px;
    }
    .stat-card {
      background: #1a1a1a;
      border: 1px solid #333;
      border-top: 3px solid #ffd700;
      padding: 15px;
      border-radius: 8px;
      text-align: center;
    }
    .stat-card h2 {
      margin: 0;
      color: #ffd700;
      font-size: 1.8rem;
    }
    .stat-card p {
      margin: 5px 0 0;
      color: #bbb;
      font-size: 0.85rem;
    }
    .card {
      background: #1a1a1a;
      border: 1px solid #333;
      border-radius: 8px;
      padding: 20px;
      margin-bottom: 20px;
    }
    .card h3 {
      margin-top: 0;
      color: #ffd700;
      border-bottom: 1px solid #333;
      padding-bottom: 8px;
    }
    .form-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }
    input[type="text"], input[type="tel"], input[type="date"], select {
      flex: 1;
      min-width: 150px;
      padding: 10px;
      border: 1px solid #444;
      border-radius: 5px;
      background: #0d0d0d;
      color: #fff;
      font-size: 0.95rem;
    }
    input:focus, select:focus {
      outline: none;
      border-color: #ffd700;
    }
    button {
      padding: 10px 18px;
      border: none;
      border-radius: 5px;
      font-weight: bold;
      cursor: pointer;
      font-size: 0.9rem;
    }
    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
    .btn-gold {
      background: #ffd700;
      color: #000;
    }
    .btn-gold:hover:not(:disabled) { background: #e6c200; }
    .btn-dark {
      background: #333;
      color: #fff;
    }
    .btn-dark:hover:not(:disabled) { background: #444; }
    .btn-danger {
      background: #8b1e1e;
      color: #fff;
    }
    .btn-danger:hover:not(:disabled) { background: #a82424; }
    .btn-present {
      background: #28a745;
      color: #fff;
      padding: 6px 12px;
      font-size: 0.8rem;
    }
    .btn-delete {
      background: #dc3545;
      color: #fff;
      padding: 6px 10px;
      font-size: 0.8rem;
    }
    .camera-box {
      margin-top: 14px;
      background: #0d0d0d;
      border: 1px solid #333;
      border-radius: 8px;
      padding: 12px;
      display: none;
    }
    .camera-box.active {
      display: block;
    }
    .video-wrap {
      position: relative;
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      border-radius: 6px;
      overflow: hidden;
      border: 1px solid #444;
      background: #000;
    }
    video {
      width: 100%;
      display: block;
      max-height: 340px;
      object-fit: cover;
    }
    .scan-status {
      text-align: center;
      margin-top: 10px;
      font-size: 0.9rem;
      color: #ffd700;
    }
    .scan-status.ok { color: #75e97a; }
    .scan-status.err { color: #ff8a8a; }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }
    th, td {
      padding: 10px;
      text-align: left;
      border-bottom: 1px solid #2c2c2c;
    }
    th { color: #ffd700; font-size: 0.9rem; }
    .badge {
      padding: 4px 8px;
      border-radius: 4px;
      font-size: 0.75rem;
      font-weight: bold;
    }
    .badge-present { background: #1e4620; color: #75e97a; }
    .badge-absent { background: #4a1c1c; color: #ff8a8a; }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 10px;
    }
  </style>
  <!-- Fallback QR decoder when BarcodeDetector lacks QR support -->
  <script src="https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.min.js"></script>
</head>
<body>

<div class="container">
  <h1>VINEYARD ATTENDANCE SYSTEM</h1>
  <p class="subtitle">Manage Members, Check-Ins &amp; Daily Attendance</p>

  <!-- Summary Stats -->
  <div class="stats">
    <div class="stat-card">
      <h2 id="totalMembers">0</h2>
      <p>Total Members</p>
    </div>
    <div class="stat-card">
      <h2 id="presentCount">0</h2>
      <p>Present Today</p>
    </div>
    <div class="stat-card">
      <h2 id="absentCount">0</h2>
      <p>Absent Today</p>
    </div>
  </div>

  <!-- Quick Barcode / ID / Camera Check-In -->
  <div class="card">
    <h3>Quick Check-In (Barcode, QR Code or Member ID)</h3>
    <div class="form-row">
      <input type="text" id="scanInput" placeholder="Scan barcode/QR or type Member ID &amp; press Enter..." autofocus>
      <button class="btn-gold" onclick="scanCheckIn()">Check In</button>
      <button class="btn-dark" id="startCamBtn" onclick="startCamera()">Start Camera</button>
      <button class="btn-danger" id="stopCamBtn" onclick="stopCamera()" disabled>Stop Camera</button>
    </div>

    <div class="camera-box" id="cameraBox">
      <div class="form-row" style="margin-bottom:10px;">
        <select id="cameraSelect" onchange="switchCamera()" aria-label="Select camera"></select>
      </div>
      <div class="video-wrap">
        <video id="video" playsinline muted></video>
      </div>
      <canvas id="scanCanvas" hidden></canvas>
      <div class="scan-status" id="scanStatus">Point camera at a barcode or QR code...</div>
    </div>
  </div>

  <!-- Add New Member -->
  <div class="card">
    <h3>Register New Member</h3>
    <div class="form-row">
      <input type="text" id="memberId" placeholder="Member ID / Barcode / QR Value">
      <input type="text" id="memberName" placeholder="Full Name">
      <input type="tel" id="memberPhone" placeholder="Phone Number">
      <button class="btn-gold" onclick="addMember()">Add Member</button>
    </div>
  </div>

  <!-- Attendance Table -->
  <div class="card">
    <div class="top-bar">
      <h3 style="border:none; margin:0; padding:0;">Attendance Log</h3>
      <div style="display:flex; gap:10px; align-items:center;">
        <input type="date" id="datePicker" onchange="render()">
        <button class="btn-dark" onclick="exportCSV()">Export CSV</button>
      </div>
    </div>
    <table>
      <thead>
        <tr>
          <th>ID / Barcode</th>
          <th>Name</th>
          <th>Phone</th>
          <th>Status</th>
          <th>Time</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody id="attendanceTable"></tbody>
    </table>
  </div>
</div>

<script>
  let members = JSON.parse(localStorage.getItem('vineyard_members')) || [];
  let attendance = JSON.parse(localStorage.getItem('vineyard_attendance')) || {};

  const datePicker = document.getElementById('datePicker');
  datePicker.valueAsDate = new Date();

  const video = document.getElementById('video');
  const canvas = document.getElementById('scanCanvas');
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  const cameraBox = document.getElementById('cameraBox');
  const cameraSelect = document.getElementById('cameraSelect');
  const startCamBtn = document.getElementById('startCamBtn');
  const stopCamBtn = document.getElementById('stopCamBtn');
  const scanStatus = document.getElementById('scanStatus');

  let stream = null;
  let rafId = null;
  let detector = null;
  let lastCode = '';
  let lastScanTime = 0;
  const SCAN_COOLDOWN_MS = 2500;

  function saveData() {
    localStorage.setItem('vineyard_members', JSON.stringify(members));
    localStorage.setItem('vineyard_attendance', JSON.stringify(attendance));
  }

  function setScanStatus(msg, type = '') {
    scanStatus.textContent = msg;
    scanStatus.className = 'scan-status' + (type ? ' ' + type : '');
  }

  async function initDetector() {
    if (!('BarcodeDetector' in window)) return null;
    try {
      const supported = await BarcodeDetector.getSupportedFormats();
      const wanted = ['qr_code', 'code_128', 'code_39', 'ean_13', 'ean_8', 'upc_a', 'upc_e', 'codabar', 'itf'];
      const formats = wanted.filter(f => supported.includes(f));
      return new BarcodeDetector({ formats: formats.length ? formats : supported });
    } catch {
      return null;
    }
  }

  async function populateCameras() {
    if (!navigator.mediaDevices || !navigator.mediaDevices.enumerateDevices) return;
    const devices = await navigator.mediaDevices.enumerateDevices();
    const cams = devices.filter(d => d.kind === 'videoinput');
    const prev = cameraSelect.value;
    cameraSelect.innerHTML = '';
    cams.forEach((cam, idx) => {
      const opt = document.createElement('option');
      opt.value = cam.deviceId;
      opt.textContent = cam.label || `Camera ${idx + 1}`;
      cameraSelect.appendChild(opt);
    });
    if (prev && cams.some(c => c.deviceId === prev)) {
      cameraSelect.value = prev;
    }
  }

  async function startCamera(deviceId = null) {
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      alert('Camera API is not available in this browser.');
      return;
    }
    stopCameraStreamOnly();

    if (!detector) detector = await initDetector();

    const constraints = {
      video: deviceId
        ? { deviceId: { exact: deviceId } }
        : { facingMode: { ideal: 'environment' } },
      audio: false
    };

    try {
      stream = await navigator.mediaDevices.getUserMedia(constraints);
      video.srcObject = stream;
      await video.play();

      cameraBox.classList.add('active');
      startCamBtn.disabled = true;
      stopCamBtn.disabled = false;
      setScanStatus('Point camera at a barcode or QR code...');

      await populateCameras();
      const track = stream.getVideoTracks()[0];
      const settings = track && track.getSettings ? track.getSettings() : {};
      if (settings.deviceId) cameraSelect.value = settings.deviceId;

      rafId = requestAnimationFrame(scanFrame);
    } catch (err) {
      setScanStatus('Camera error: ' + (err.message || 'Permission denied'), 'err');
    }
  }

  function stopCameraStreamOnly() {
    if (rafId) {
      cancelAnimationFrame(rafId);
      rafId = null;
    }
    if (stream) {
      stream.getTracks().forEach(t => t.stop());
      stream = null;
    }
    video.srcObject = null;
  }

  function stopCamera() {
    stopCameraStreamOnly();
    cameraBox.classList.remove('active');
    startCamBtn.disabled = false;
    stopCamBtn.disabled = true;
    setScanStatus('Camera stopped.');
  }

  async function switchCamera() {
    if (!stream) return;
    await startCamera(cameraSelect.value);
  }

  async function scanFrame() {
    if (!stream) return;

    if (video.readyState === video.HAVE_ENOUGH_DATA) {
      let codeValue = '';

      if (detector) {
        try {
          const codes = await detector.detect(video);
          if (codes && codes.length > 0 && codes[0].rawValue) {
            codeValue = codes[0].rawValue.trim();
          }
        } catch {
          // Ignore transient frame detection errors
        }
      }

      if (!codeValue && typeof jsQR === 'function') {
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        if (canvas.width && canvas.height) {
          ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
          const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
          const qr = jsQR(imageData.data, imageData.width, imageData.height);
          if (qr && qr.data) codeValue = qr.data.trim();
        }
      }

      if (codeValue) {
        const now = Date.now();
        if (codeValue !== lastCode || now - lastScanTime > SCAN_COOLDOWN_MS) {
          lastCode = codeValue;
          lastScanTime = now;
          handleScannedCode(codeValue);
        }
      }
    }

    rafId = requestAnimationFrame(scanFrame);
  }

  function handleScannedCode(code) {
    document.getElementById('scanInput').value = code;
    const member = members.find(m => m.id.toLowerCase() === code.toLowerCase());
    if (!member) {
      setScanStatus(`Scanned "${code}" — not registered.`, 'err');
      return;
    }
    markPresent(member.id);
    setScanStatus(`Checked in ${member.name} (${member.id})`, 'ok');
  }

  function addMember() {
    const id = document.getElementById('memberId').value.trim();
    const name = document.getElementById('memberName').value.trim();
    const phone = document.getElementById('memberPhone').value.trim();

    if (!id || !name) {
      alert('Please enter at least Member ID and Full Name.');
      return;
    }
    if (members.some(m => m.id === id)) {
      alert('A member with this ID already exists.');
      return;
    }

    members.push({ id, name, phone });
    saveData();
    document.getElementById('memberId').value = '';
    document.getElementById('memberName').value = '';
    document.getElementById('memberPhone').value = '';
    render();
  }

  function markPresent(id) {
    const date = datePicker.value;
    if (!attendance[date]) attendance[date] = {};
    const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    attendance[date][id] = { status: 'Present', time: now };
    saveData();
    render();
  }

  function scanCheckIn() {
    const input = document.getElementById('scanInput');
    const code = input.value.trim();
    if (!code) return;

    const member = members.find(m => m.id.toLowerCase() === code.toLowerCase());
    if (!member) {
      alert('Member ID "' + code + '" not found.');
    } else {
      markPresent(member.id);
    }
    input.value = '';
    input.focus();
  }

  document.getElementById('scanInput').addEventListener('keypress', function (e) {
    if (e.key === 'Enter') scanCheckIn();
  });

  function deleteMember(id) {
    if (!confirm('Remove this member?')) return;
    members = members.filter(m => m.id !== id);
    saveData();
    render();
  }

  function exportCSV() {
    const date = datePicker.value;
    const records = attendance[date] || {};
    let csv = 'Member ID,Name,Phone,Status,Time\n';

    members.forEach(m => {
      const rec = records[m.id];
      const status = rec ? rec.status : 'Absent';
      const time = rec ? rec.time : '-';
      csv += `"${m.id}","${m.name}","${m.phone}","${status}","${time}"\n`;
    });

    const blob = new Blob([csv], { type: 'text/csv' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `vineyard-attendance-${date}.csv`;
    a.click();
  }

  function render() {
    const date = datePicker.value;
    const records = attendance[date] || {};
    const tbody = document.getElementById('attendanceTable');
    tbody.innerHTML = '';

    let present = 0;

    members.forEach(m => {
      const rec = records[m.id];
      const isPresent = rec && rec.status === 'Present';
      if (isPresent) present++;

      const row = document.createElement('tr');
      row.innerHTML = `
        <td>${m.id}</td>
        <td>${m.name}</td>
        <td>${m.phone || '-'}</td>
        <td><span class="badge ${isPresent ? 'badge-present' : 'badge-absent'}">${isPresent ? 'Present' : 'Absent'}</span></td>
        <td>${isPresent ? rec.time : '-'}</td>
        <td>
          ${!isPresent ? `<button class="btn-present" onclick="markPresent('${m.id}')">Mark Present</button>` : ''}
          <button class="btn-delete" onclick="deleteMember('${m.id}')">Delete</button>
        </td>
      `;
      tbody.appendChild(row);
    });

    document.getElementById('totalMembers').textContent = members.length;
    document.getElementById('presentCount').textContent = present;
    document.getElementById('absentCount').textContent = members.length - present;
  }

  window.addEventListener('beforeunload', stopCameraStreamOnly);
  render();
</script>

</body>
</html>
