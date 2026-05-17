[index.html](https://github.com/user-attachments/files/27907370/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Historia Clínica Oftalmológica</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@300;400;500&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d1117; --surface: #161b22; --surface2: #1c2333;
    --border: #30363d; --accent: #39d0c8; --accent2: #1a6b67;
    --text: #e6edf3; --text-muted: #7d8590;
    --danger: #f85149; --success: #3fb950;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text); font-family: 'Lato', sans-serif; min-height: 100vh; font-size: 14px; }

  header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 16px 32px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; }
  .logo { display: flex; align-items: center; gap: 12px; }
  .logo-icon { width: 36px; height: 36px; background: var(--accent2); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 18px; }
  .logo-text { font-family: 'DM Serif Display', serif; font-size: 18px; color: var(--accent); }
  .logo-sub { font-size: 11px; color: var(--text-muted); font-family: 'DM Mono', monospace; letter-spacing: 1px; text-transform: uppercase; }
  .header-actions { display: flex; gap: 10px; align-items: center; }

  .btn { padding: 8px 16px; border-radius: 6px; border: none; cursor: pointer; font-family: 'Lato', sans-serif; font-size: 13px; font-weight: 700; transition: all 0.15s; display: inline-flex; align-items: center; gap: 6px; }
  .btn-primary { background: var(--accent); color: #0d1117; }
  .btn-primary:hover { background: #4de8e0; }
  .btn-secondary { background: var(--surface2); color: var(--text); border: 1px solid var(--border); }
  .btn-secondary:hover { background: var(--border); }
  .btn-danger { background: transparent; color: var(--danger); border: 1px solid var(--danger); }
  .btn-danger:hover { background: var(--danger); color: white; }
  .btn-ghost { background: transparent; color: var(--text-muted); border: 1px solid var(--border); }
  .btn-ghost:hover { color: var(--text); }
  .btn-sm { padding: 5px 10px; font-size: 12px; }

  .container { max-width: 1100px; margin: 0 auto; padding: 32px 24px; }

  .status-banner { border-radius: 10px; padding: 14px 18px; margin-bottom: 24px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
  .status-banner.conectado { background: linear-gradient(135deg, #1a3a2a, #1c2333); border: 1px solid #2a6a4a; }
  .status-banner.desconectado { background: linear-gradient(135deg, #3a1a1a, #2333); border: 1px solid #6a2a2a; }
  .status-banner.conectando { background: linear-gradient(135deg, #3a3a1a, #2333); border: 1px solid #6a6a2a; }
  .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--text-muted); display: inline-block; }
  .dot.ok { background: var(--success); box-shadow: 0 0 6px var(--success); }
  .dot.error { background: var(--danger); }
  .dot.loading { background: #d29922; animation: pulse 1s infinite; }
  @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.3; } }

  .search-bar { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 20px 24px; margin-bottom: 24px; display: flex; gap: 12px; align-items: center; }
  .search-input-wrap { flex: 1; position: relative; }
  .search-input { width: 100%; background: var(--surface2); border: 1px solid var(--border); border-radius: 6px; color: var(--text); font-family: 'Lato', sans-serif; font-size: 14px; padding: 10px 12px; outline: none; transition: border-color 0.2s; }
  .search-input:focus { border-color: var(--accent); }
  .search-input::placeholder { color: var(--text-muted); }

  .section-title { font-family: 'DM Serif Display', serif; font-size: 22px; margin-bottom: 16px; display: flex; align-items: center; justify-content: space-between; }
  .badge { font-family: 'DM Mono', monospace; font-size: 11px; background: var(--accent2); color: var(--accent); padding: 2px 8px; border-radius: 20px; }

  .patient-list { display: flex; flex-direction: column; gap: 8px; }
  .patient-card { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 16px 20px; display: flex; align-items: center; justify-content: space-between; cursor: pointer; transition: all 0.15s; }
  .patient-card:hover { border-color: var(--accent2); background: var(--surface2); }
  .patient-name { font-weight: 700; font-size: 15px; margin-bottom: 4px; }
  .patient-meta { font-size: 12px; color: var(--text-muted); font-family: 'DM Mono', monospace; display: flex; gap: 16px; }
  .patient-date { font-size: 12px; color: var(--text-muted); font-family: 'DM Mono', monospace; text-align: right; }
  .patient-actions { display: flex; gap: 8px; margin-left: 16px; }

  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 200; align-items: flex-start; justify-content: center; padding: 32px 16px; overflow-y: auto; }
  .modal-overlay.open { display: flex; }
  .modal { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; width: 100%; max-width: 780px; animation: slideIn 0.2s ease; }
  @keyframes slideIn { from { opacity: 0; transform: translateY(-20px); } to { opacity: 1; transform: translateY(0); } }
  .modal-header { padding: 20px 24px; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; }
  .modal-title { font-family: 'DM Serif Display', serif; font-size: 20px; color: var(--accent); }
  .modal-body { padding: 24px; }
  .modal-footer { padding: 16px 24px; border-top: 1px solid var(--border); display: flex; justify-content: flex-end; gap: 10px; }
  .close-btn { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 20px; padding: 4px; }
  .close-btn:hover { color: var(--text); }

  .form-section { margin-bottom: 24px; }
  .form-section-title { font-family: 'DM Mono', monospace; font-size: 11px; text-transform: uppercase; letter-spacing: 1.5px; color: var(--accent); margin-bottom: 14px; padding-bottom: 8px; border-bottom: 1px solid var(--accent2); }
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group.full { grid-column: 1 / -1; }
  label { font-size: 11px; color: var(--text-muted); font-family: 'DM Mono', monospace; text-transform: uppercase; letter-spacing: 0.8px; }
  input[type="text"], input[type="number"], input[type="date"], textarea {
    background: var(--surface2); border: 1px solid var(--border); border-radius: 6px; color: var(--text);
    font-family: 'Lato', sans-serif; font-size: 14px; padding: 9px 12px; outline: none; transition: border-color 0.2s; width: 100%;
  }
  input:focus, textarea:focus { border-color: var(--accent); }
  textarea { resize: vertical; min-height: 70px; }

  .refraccion-table { background: var(--surface2); border: 1px solid var(--border); border-radius: 8px; overflow: hidden; font-family: 'DM Mono', monospace; font-size: 13px; }
  .refraccion-table table { width: 100%; border-collapse: collapse; }
  .refraccion-table th { background: var(--bg); padding: 8px 12px; text-align: center; font-size: 11px; color: var(--accent); letter-spacing: 1px; text-transform: uppercase; border-bottom: 1px solid var(--border); }
  .refraccion-table td { padding: 6px 4px; border-bottom: 1px solid var(--border); vertical-align: middle; text-align: center; }
  .refraccion-table tr:last-child td { border-bottom: none; }
  .refraccion-table .eye-label { font-weight: 700; color: var(--accent); padding: 8px 12px; font-size: 12px; background: rgba(57,208,200,0.05); }
  .refraccion-table input { background: transparent; border: 1px solid transparent; border-radius: 4px; color: var(--text); font-family: 'DM Mono', monospace; font-size: 13px; padding: 4px 6px; text-align: center; width: 70px; outline: none; }
  .refraccion-table input:focus { border-color: var(--accent); background: var(--surface); }

  .detail-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 20px; }
  .detail-field { background: var(--surface2); border-radius: 6px; padding: 12px 14px; }
  .detail-field label { display: block; margin-bottom: 4px; }
  .detail-field .value { font-size: 14px; color: var(--text); }

  .empty-state { text-align: center; padding: 60px 20px; color: var(--text-muted); }
  .empty-state h3 { font-family: 'DM Serif Display', serif; font-size: 20px; color: var(--text); margin-bottom: 8px; }

  .toast { position: fixed; bottom: 24px; right: 24px; padding: 12px 20px; border-radius: 8px; font-weight: 700; font-size: 13px; z-index: 999; display: none; animation: fadeIn 0.2s ease; }
  .toast.ok { background: var(--success); color: #0d1117; }
  .toast.err { background: var(--danger); color: white; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

  @media (max-width: 600px) { .form-grid, .detail-grid { grid-template-columns: 1fr; } header { padding: 12px 16px; } .container { padding: 20px 16px; } }
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-icon">👁️</div>
    <div>
      <div class="logo-text">OFTALMORecord</div>
      <div class="logo-sub">Historia Clínica Digital</div>
    </div>
  </div>
  <div class="header-actions">
    <button class="btn btn-ghost" onclick="cargarDesdeSheets()" id="btnRecargar" style="display:none">🔄 Recargar</button>
    <button class="btn btn-primary" onclick="abrirNuevo()">+ Nueva Historia</button>
  </div>
</header>

<div class="container">

  <!-- STATUS BANNER -->
  <div class="status-banner desconectado" id="statusBanner">
    <div style="display:flex; align-items:center; gap:12px">
      <span style="font-size:22px">☁️</span>
      <div>
        <div style="font-weight:700; margin-bottom:2px">Google Sheets</div>
        <div style="display:flex; align-items:center; gap:6px; font-size:12px; font-family:'DM Mono',monospace">
          <div class="dot" id="statusDot"></div>
          <span id="statusText">No conectado</span>
        </div>
      </div>
    </div>
    <button class="btn btn-secondary" onclick="conectar()" id="btnConectar">Conectar</button>
  </div>

  <!-- BUSCADOR -->
  <div class="search-bar">
    <div class="search-input-wrap">
      <input type="text" class="search-input" id="searchInput" placeholder="Buscar por nombre, apellido o DNI..." oninput="buscar()">
    </div>
    <button class="btn btn-ghost" onclick="limpiarBusqueda()">✕ Limpiar</button>
  </div>

  <div class="section-title">
    <span>Pacientes <span class="badge" id="totalBadge">0</span></span>
  </div>

  <div class="patient-list" id="patientList">
    <div class="empty-state">
      <h3>Conectá Google Sheets para empezar</h3>
      <p>Tocá el botón "Conectar" arriba</p>
    </div>
  </div>
</div>

<!-- MODAL FORM -->
<div class="modal-overlay" id="modalForm">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title" id="modalTitle">Nueva Historia Clínica</div>
      <button class="close-btn" onclick="cerrarModal()">✕</button>
    </div>
    <div class="modal-body">
      <div class="form-section">
        <div class="form-section-title">📋 Datos del Paciente</div>
        <div class="form-grid">
          <div class="form-group"><label>Fecha</label><input type="date" id="fFecha"></div>
          <div class="form-group"><label>DNI</label><input type="text" id="fDni" placeholder="12.345.678"></div>
          <div class="form-group"><label>Apellido</label><input type="text" id="fApellido"></div>
          <div class="form-group"><label>Nombre</label><input type="text" id="fNombre"></div>
          <div class="form-group"><label>Edad</label><input type="number" id="fEdad" min="0" max="120"></div>
          <div class="form-group"><label>Obra Social / Particular</label><input type="text" id="fObraSocial" placeholder="Particular / OSDE / IOMA..."></div>
          <div class="form-group full"><label>Antecedentes</label><textarea id="fAntecedentes" placeholder="HTA, DBT, cirugías previas, medicación..."></textarea></div>
        </div>
      </div>

      <div class="form-section">
        <div class="form-section-title">👁 Agudeza Visual y Refracción</div>
        <div class="refraccion-table">
          <table>
            <thead><tr><th>Ojo</th><th>AV S/C</th><th>AV C/C</th><th>Esfera</th><th>Cilindro</th><th>Eje</th><th>ADD</th></tr></thead>
            <tbody>
              <tr>
                <td class="eye-label">OD</td>
                <td><input type="text" id="avscOD" placeholder="x/10"></td>
                <td><input type="text" id="avccOD" placeholder="x/10"></td>
                <td><input type="text" id="esfOD" placeholder="+/-0.00"></td>
                <td><input type="text" id="cilOD" placeholder="-0.00"></td>
                <td><input type="text" id="ejeOD" placeholder="0°"></td>
                <td><input type="text" id="addOD" placeholder="+0.00"></td>
              </tr>
              <tr>
                <td class="eye-label">OI</td>
                <td><input type="text" id="avscOI" placeholder="x/10"></td>
                <td><input type="text" id="avccOI" placeholder="x/10"></td>
                <td><input type="text" id="esfOI" placeholder="+/-0.00"></td>
                <td><input type="text" id="cilOI" placeholder="-0.00"></td>
                <td><input type="text" id="ejeOI" placeholder="0°"></td>
                <td><input type="text" id="addOI" placeholder="+0.00"></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="form-section">
        <div class="form-section-title">🔬 Exámenes</div>
        <div class="form-grid">
          <div class="form-group"><label>BMC</label><textarea id="fBmc" placeholder="Segmento anterior..." style="min-height:55px"></textarea></div>
          <div class="form-group"><label>PIO</label><input type="text" id="fPio" placeholder="OD: 14 / OI: 15 mmHg"></div>
          <div class="form-group"><label>Fondo de Ojo</label><textarea id="fFo" placeholder="Papila, mácula, vasos..." style="min-height:55px"></textarea></div>
          <div class="form-group"><label>OCT</label><textarea id="fOct" placeholder="Resultados OCT..." style="min-height:55px"></textarea></div>
          <div class="form-group full"><label>Diagnóstico</label><textarea id="fDiagnostico"></textarea></div>
          <div class="form-group full"><label>Próximo control</label><input type="text" id="fProximo" placeholder="Ej: 6 meses / Al año"></div>
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="cerrarModal()">Cancelar</button>
      <button class="btn btn-primary" onclick="guardarHistoria()">💾 Guardar</button>
    </div>
  </div>
</div>

<!-- MODAL DETALLE -->
<div class="modal-overlay" id="modalDetalle">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title" id="detalleTitulo">—</div>
      <button class="close-btn" onclick="cerrarDetalle()">✕</button>
    </div>
    <div class="modal-body" id="detalleBody"></div>
    <div class="modal-footer">
      <button class="btn btn-danger btn-sm" onclick="eliminarDesdeDetalle()">🗑 Eliminar</button>
      <button class="btn btn-ghost" onclick="cerrarDetalle()">Cerrar</button>
      <button class="btn btn-primary" onclick="editarDesdeDetalle()">✏️ Editar</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ─── CONFIGURACIÓN ────────────────────────────────────────────────────────────
const SHEET_ID = '1LmHphGkWXg2cXJhKxta5g1IfLBX0x77maDiO51hT4-0';
const CLIENT_ID = '898888239310-028rqm7hqffq3vgi-c8h4uv4vjudlo3m9.apps.googleusercontent.com';
const API_KEY = 'AIzaSyA4UghJ6wvq-7tcpfJghFvnbcxlOVs2XZ';
const SCOPES = 'https://www.googleapis.com/auth/spreadsheets';
const SHEET_NAME = 'Historias';

const COLUMNAS = ['ID','Fecha','DNI','Apellido','Nombre','Edad','ObraSocial','Antecedentes',
  'avscOD','avccOD','esfOD','cilOD','ejeOD','addOD',
  'avscOI','avccOI','esfOI','cilOI','ejeOI','addOI',
  'BMC','PIO','FO','OCT','Diagnostico','Proximo'];

let tokenClient;
let accessToken = null;
let historias = [];
let editandoId = null;
let detalleId = null;

// ─── AUTH ─────────────────────────────────────────────────────────────────────
function conectar() {
  setStatus('conectando', 'Conectando...');
  tokenClient.requestAccessToken();
}

async function onTokenReceived(token) {
  accessToken = token;
  setStatus('ok', 'Conectado a Google Sheets ✓');
  document.getElementById('btnConectar').style.display = 'none';
  document.getElementById('btnRecargar').style.display = 'inline-flex';
  await asegurarHoja();
  await cargarDesdeSheets();
}

// ─── SHEETS API ───────────────────────────────────────────────────────────────
async function sheetsGet(range) {
  const r = await fetch(
    `https://sheets.googleapis.com/v4/spreadsheets/${SHEET_ID}/values/${encodeURIComponent(range)}?key=${API_KEY}`,
    { headers: { Authorization: `Bearer ${accessToken}` } }
  );
  return r.json();
}

async function sheetsAppend(values) {
  const r = await fetch(
    `https://sheets.googleapis.com/v4/spreadsheets/${SHEET_ID}/values/${encodeURIComponent(SHEET_NAME)}!A1:append?valueInputOption=RAW&insertDataOption=INSERT_ROWS`,
    {
      method: 'POST',
      headers: { Authorization: `Bearer ${accessToken}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ values })
    }
  );
  return r.json();
}

async function sheetsUpdate(range, values) {
  const r = await fetch(
    `https://sheets.googleapis.com/v4/spreadsheets/${SHEET_ID}/values/${encodeURIComponent(range)}?valueInputOption=RAW`,
    {
      method: 'PUT',
      headers: { Authorization: `Bearer ${accessToken}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ values })
    }
  );
  return r.json();
}

async function sheetsBatchClear(ranges) {
  await fetch(
    `https://sheets.googleapis.com/v4/spreadsheets/${SHEET_ID}/values:batchClear`,
    {
      method: 'POST',
      headers: { Authorization: `Bearer ${accessToken}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ ranges })
    }
  );
}

async function asegurarHoja() {
  // Verificar si la hoja existe y tiene encabezados
  try {
    const data = await sheetsGet(`${SHEET_NAME}!A1:Z1`);
    if (!data.values || data.values[0]?.[0] !== 'ID') {
      await sheetsUpdate(`${SHEET_NAME}!A1`, [COLUMNAS]);
    }
  } catch(e) {
    await sheetsUpdate(`${SHEET_NAME}!A1`, [COLUMNAS]);
  }
}

async function cargarDesdeSheets() {
  try {
    const data = await sheetsGet(`${SHEET_NAME}!A2:Z1000`);
    historias = (data.values || []).map(row => ({
      id: row[0] || '',
      fecha: row[1] || '',
      dni: row[2] || '',
      apellido: row[3] || '',
      nombre: row[4] || '',
      edad: row[5] || '',
      obraSocial: row[6] || '',
      antecedentes: row[7] || '',
      avscOD: row[8] || '', avccOD: row[9] || '', esfOD: row[10] || '', cilOD: row[11] || '', ejeOD: row[12] || '', addOD: row[13] || '',
      avscOI: row[14] || '', avccOI: row[15] || '', esfOI: row[16] || '', cilOI: row[17] || '', ejeOI: row[18] || '', addOI: row[19] || '',
      bmc: row[20] || '', pio: row[21] || '', fo: row[22] || '', oct: row[23] || '',
      diagnostico: row[24] || '', proximo: row[25] || '',
    })).filter(h => h.id);
    renderLista(historias);
    mostrarToast('Datos cargados ✓', 'ok');
  } catch(e) {
    mostrarToast('Error al cargar datos', 'err');
  }
}

// ─── GUARDAR ──────────────────────────────────────────────────────────────────
async function guardarHistoria() {
  const data = leerForm();
  if (!data.apellido && !data.nombre) { alert('Ingresá al menos nombre o apellido.'); return; }

  mostrarToast('Guardando...', 'ok');

  if (accessToken) {
    // Guardar en Sheets
    if (editandoId) {
      const idx = historias.findIndex(h => h.id === editandoId);
      if (idx === -1) return;
      const fila = idx + 2;
      const row = histToRow({ ...historias[idx], ...data });
      await sheetsUpdate(`${SHEET_NAME}!A${fila}:Z${fila}`, [row]);
    } else {
      const id = Date.now().toString();
      const row = histToRow({ id, ...data });
      await sheetsAppend([row]);
    }
    cerrarModal();
    await cargarDesdeSheets();
  } else {
    // Guardar localmente
    if (editandoId) {
      const idx = historias.findIndex(h => h.id === editandoId);
      historias[idx] = { ...historias[idx], ...data };
    } else {
      historias.unshift({ id: Date.now().toString(), ...data });
    }
    localStorage.setItem('historias_local', JSON.stringify(historias));
    cerrarModal();
    renderLista(historias);
  }
  mostrarToast('Historia guardada ✓', 'ok');
}

function histToRow(h) {
  return [
    h.id, h.fecha, h.dni, h.apellido, h.nombre, h.edad, h.obraSocial, h.antecedentes,
    h.avscOD, h.avccOD, h.esfOD, h.cilOD, h.ejeOD, h.addOD,
    h.avscOI, h.avccOI, h.esfOI, h.cilOI, h.ejeOI, h.addOI,
    h.bmc, h.pio, h.fo, h.oct, h.diagnostico, h.proximo
  ];
}

async function eliminarHistoria(id) {
  if (!confirm('¿Eliminás esta historia? No se puede deshacer.')) return;
  const idx = historias.findIndex(h => h.id === id);
  if (idx === -1) return;
  const fila = idx + 2;
  // Limpiar la fila
  await sheetsBatchClear([`${SHEET_NAME}!A${fila}:Z${fila}`]);
  await cargarDesdeSheets();
  mostrarToast('Eliminada', 'ok');
}

// ─── RENDER ───────────────────────────────────────────────────────────────────
function renderLista(lista) {
  document.getElementById('totalBadge').textContent = historias.length;
  const container = document.getElementById('patientList');
  if (lista.length === 0) {
    container.innerHTML = `<div class="empty-state"><h3>${historias.length === 0 ? 'Sin historias clínicas' : 'Sin resultados'}</h3><p>${historias.length === 0 ? 'Tocá "+ Nueva Historia" para empezar' : 'Probá con otro nombre o DNI'}</p></div>`;
    return;
  }
  container.innerHTML = lista.map(h => `
    <div class="patient-card" onclick="verDetalle('${h.id}')">
      <div style="flex:1">
        <div class="patient-name">${h.apellido}, ${h.nombre}</div>
        <div class="patient-meta">
          <span>DNI: ${h.dni || '—'}</span>
          <span>Edad: ${h.edad || '—'}</span>
          <span>${h.obraSocial || '—'}</span>
        </div>
      </div>
      <div style="display:flex; align-items:center; gap:16px">
        <div class="patient-date">${formatFecha(h.fecha)}</div>
        <div class="patient-actions" onclick="event.stopPropagation()">
          <button class="btn btn-ghost btn-sm" onclick="editarHistoria('${h.id}')">✏️</button>
          <button class="btn btn-danger btn-sm" onclick="eliminarHistoria('${h.id}')">🗑</button>
        </div>
      </div>
    </div>`).join('');
}

function buscar() {
  const q = document.getElementById('searchInput').value.toLowerCase().trim();
  if (!q) { renderLista(historias); return; }
  renderLista(historias.filter(h =>
    (h.nombre||'').toLowerCase().includes(q) ||
    (h.apellido||'').toLowerCase().includes(q) ||
    (h.dni||'').includes(q)
  ));
}

function limpiarBusqueda() {
  document.getElementById('searchInput').value = '';
  renderLista(historias);
}

function formatFecha(f) {
  if (!f) return '—';
  const [y,m,d] = f.split('-');
  return `${d}/${m}/${y}`;
}

// ─── DETALLE ──────────────────────────────────────────────────────────────────
function verDetalle(id) {
  detalleId = id;
  const h = historias.find(x => x.id === id);
  if (!h) return;
  document.getElementById('detalleTitulo').textContent = `${h.apellido}, ${h.nombre}`;
  const campo = (label, val) => val ? `<div class="detail-field"><label>${label}</label><div class="value">${val}</div></div>` : '';
  document.getElementById('detalleBody').innerHTML = `
    <div class="detail-grid">
      ${campo('Fecha', formatFecha(h.fecha))}${campo('DNI', h.dni)}
      ${campo('Edad', h.edad ? h.edad+' años' : '')}${campo('Obra Social', h.obraSocial)}
    </div>
    ${h.antecedentes ? `<div class="form-section-title" style="margin-bottom:10px">Antecedentes</div><div class="detail-field" style="margin-bottom:20px"><div class="value">${h.antecedentes}</div></div>` : ''}
    <div class="form-section-title" style="margin-bottom:10px">👁 Refracción</div>
    <div class="refraccion-table" style="margin-bottom:20px">
      <table>
        <thead><tr><th>Ojo</th><th>AV S/C</th><th>AV C/C</th><th>Esfera</th><th>Cilindro</th><th>Eje</th><th>ADD</th></tr></thead>
        <tbody>
          <tr><td class="eye-label">OD</td><td>${h.avscOD||'—'}</td><td>${h.avccOD||'—'}</td><td>${h.esfOD||'—'}</td><td>${h.cilOD||'—'}</td><td>${h.ejeOD||'—'}</td><td>${h.addOD||'—'}</td></tr>
          <tr><td class="eye-label">OI</td><td>${h.avscOI||'—'}</td><td>${h.avccOI||'—'}</td><td>${h.esfOI||'—'}</td><td>${h.cilOI||'—'}</td><td>${h.ejeOI||'—'}</td><td>${h.addOI||'—'}</td></tr>
        </tbody>
      </table>
    </div>
    <div class="form-section-title" style="margin-bottom:10px">🔬 Exámenes</div>
    <div class="detail-grid">
      ${campo('BMC', h.bmc)}${campo('PIO', h.pio)}${campo('Fondo de Ojo', h.fo)}${campo('OCT', h.oct)}
      ${campo('Diagnóstico', h.diagnostico)}${campo('Próximo control', h.proximo)}
    </div>`;
  document.getElementById('modalDetalle').classList.add('open');
}

function cerrarDetalle() { document.getElementById('modalDetalle').classList.remove('open'); }
function editarDesdeDetalle() { cerrarDetalle(); editarHistoria(detalleId); }
function eliminarDesdeDetalle() { cerrarDetalle(); eliminarHistoria(detalleId); }

// ─── FORM ─────────────────────────────────────────────────────────────────────
function abrirNuevo() {
  editandoId = null;
  document.getElementById('modalTitle').textContent = 'Nueva Historia Clínica';
  limpiarForm();
  document.getElementById('fFecha').value = new Date().toISOString().split('T')[0];
  document.getElementById('modalForm').classList.add('open');
}

function editarHistoria(id) {
  editandoId = id;
  const h = historias.find(x => x.id === id);
  if (!h) return;
  document.getElementById('modalTitle').textContent = `Editar — ${h.apellido}, ${h.nombre}`;
  cargarForm(h);
  document.getElementById('modalForm').classList.add('open');
}

function cerrarModal() { document.getElementById('modalForm').classList.remove('open'); }

function limpiarForm() {
  ['fFecha','fDni','fApellido','fNombre','fEdad','fObraSocial','fAntecedentes',
   'avscOD','avccOD','esfOD','cilOD','ejeOD','addOD',
   'avscOI','avccOI','esfOI','cilOI','ejeOI','addOI',
   'fBmc','fPio','fFo','fOct','fDiagnostico','fProximo'
  ].forEach(id => document.getElementById(id).value = '');
}

function cargarForm(h) {
  document.getElementById('fFecha').value = h.fecha||'';
  document.getElementById('fDni').value = h.dni||'';
  document.getElementById('fApellido').value = h.apellido||'';
  document.getElementById('fNombre').value = h.nombre||'';
  document.getElementById('fEdad').value = h.edad||'';
  document.getElementById('fObraSocial').value = h.obraSocial||'';
  document.getElementById('fAntecedentes').value = h.antecedentes||'';
  document.getElementById('avscOD').value = h.avscOD||'';
  document.getElementById('avccOD').value = h.avccOD||'';
  document.getElementById('esfOD').value = h.esfOD||'';
  document.getElementById('cilOD').value = h.cilOD||'';
  document.getElementById('ejeOD').value = h.ejeOD||'';
  document.getElementById('addOD').value = h.addOD||'';
  document.getElementById('avscOI').value = h.avscOI||'';
  document.getElementById('avccOI').value = h.avccOI||'';
  document.getElementById('esfOI').value = h.esfOI||'';
  document.getElementById('cilOI').value = h.cilOI||'';
  document.getElementById('ejeOI').value = h.ejeOI||'';
  document.getElementById('addOI').value = h.addOI||'';
  document.getElementById('fBmc').value = h.bmc||'';
  document.getElementById('fPio').value = h.pio||'';
  document.getElementById('fFo').value = h.fo||'';
  document.getElementById('fOct').value = h.oct||'';
  document.getElementById('fDiagnostico').value = h.diagnostico||'';
  document.getElementById('fProximo').value = h.proximo||'';
}

function leerForm() {
  return {
    fecha: document.getElementById('fFecha').value,
    dni: document.getElementById('fDni').value.trim(),
    apellido: document.getElementById('fApellido').value.trim(),
    nombre: document.getElementById('fNombre').value.trim(),
    edad: document.getElementById('fEdad').value,
    obraSocial: document.getElementById('fObraSocial').value.trim(),
    antecedentes: document.getElementById('fAntecedentes').value.trim(),
    avscOD: document.getElementById('avscOD').value.trim(),
    avccOD: document.getElementById('avccOD').value.trim(),
    esfOD: document.getElementById('esfOD').value.trim(),
    cilOD: document.getElementById('cilOD').value.trim(),
    ejeOD: document.getElementById('ejeOD').value.trim(),
    addOD: document.getElementById('addOD').value.trim(),
    avscOI: document.getElementById('avscOI').value.trim(),
    avccOI: document.getElementById('avccOI').value.trim(),
    esfOI: document.getElementById('esfOI').value.trim(),
    cilOI: document.getElementById('cilOI').value.trim(),
    ejeOI: document.getElementById('ejeOI').value.trim(),
    addOI: document.getElementById('addOI').value.trim(),
    bmc: document.getElementById('fBmc').value.trim(),
    pio: document.getElementById('fPio').value.trim(),
    fo: document.getElementById('fFo').value.trim(),
    oct: document.getElementById('fOct').value.trim(),
    diagnostico: document.getElementById('fDiagnostico').value.trim(),
    proximo: document.getElementById('fProximo').value.trim(),
  };
}

// ─── UI HELPERS ───────────────────────────────────────────────────────────────
function setStatus(state, text) {
  const banner = document.getElementById('statusBanner');
  const dot = document.getElementById('statusDot');
  const txt = document.getElementById('statusText');
  banner.className = 'status-banner ' + (state === 'ok' ? 'conectado' : state === 'error' ? 'desconectado' : 'conectando');
  dot.className = 'dot ' + (state === 'ok' ? 'ok' : state === 'error' ? 'error' : 'loading');
  txt.textContent = text;
}

function mostrarToast(msg, tipo) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = `toast ${tipo}`;
  t.style.display = 'block';
  setTimeout(() => t.style.display = 'none', 3000);
}

// ─── INIT ─────────────────────────────────────────────────────────────────────
window.onload = () => {
  // Cargar datos locales si existen
  const local = localStorage.getItem('historias_local');
  if (local) {
    historias = JSON.parse(local);
    renderLista(historias);
  }
  google.accounts.id.initialize({ client_id: CLIENT_ID });
  tokenClient = google.accounts.oauth2.initTokenClient({
    client_id: CLIENT_ID,
    scope: SCOPES,
    callback: (resp) => {
      if (resp.error) { setStatus('error', 'Error al conectar'); return; }
      onTokenReceived(resp.access_token);
    }
  });
};
</script>

<script src="https://accounts.google.com/gsi/client" async defer></script>
</body>
</html>
