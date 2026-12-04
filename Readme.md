<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Attestation & Apostille Admin Portal</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #18202c;
      --muted: #5c677d;
      --accent: #0f4c81;
      --border: #dce2ec;
    }
    * { box-sizing: border-box; font-family: Arial, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 20px; }
    h1 { margin: 0 0 16px; font-size: 22px; }
    .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 20px; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 8px; padding: 16px; }
    .field { margin-bottom: 12px; }
    label { display: block; font-size: 12px; font-weight: bold; margin-bottom: 4px; color: var(--muted); }
    input, select { width: 100%; padding: 8px 10px; border: 1px solid var(--border); border-radius: 6px; font-size: 14px; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    button { background: var(--accent); color: #fff; border: none; padding: 9px 14px; border-radius: 6px; cursor: pointer; font-size: 13px; }
    button.secondary { background: #4a5568; }
    .preview-box { border: 1px dashed #94a3b8; border-radius: 8px; padding: 16px; background: #fafbfd; }
    .preview-title { font-weight: bold; font-size: 16px; color: var(--accent); margin-bottom: 10px; }
    .kv { margin-bottom: 6px; font-size: 14px; }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; font-size: 13px; }
    th, td { border-bottom: 1px solid var(--border); padding: 8px; text-align: left; }
    th { background: #f8fafc; }
    .actions { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 12px; }
    @media (max-width: 820px) { .grid { grid-template-columns: 1fr; } }
    @media print { .no-print { display: none; } body { background: #fff; padding: 0; } }
  </style>
</head>
<body>
  <h1>Apostille & Attestation Admin Portal</h1>

  <div class="grid">
    <form id="entryForm" class="card no-print">
      <div class="row">
        <div class="field">
          <label for="appId">Application / Case ID</label>
          <input id="appId" value="562537" required />
        </div>
        <div class="field">
          <label for="serviceType">Service Type</label>
          <select id="serviceType">
            <option>Apostille</option>
            <option>General Attestation</option>
          </select>
        </div>
      </div>

      <div class="row">
        <div class="field">
          <label for="applicantName">Applicant Name</label>
          <input id="applicantName" placeholder="Full Name" required />
        </div>
        <div class="field">
          <label for="destination">Destination Country</label>
          <input id="destination" placeholder="e.g., Italy, Spain, UAE" required />
        </div>
      </div>

      <div class="row">
        <div class="field">
          <label for="docType">Document & Prior Clearance</label>
          <input id="docType" placeholder="e.g., Degree (HEC), Nikahnama (NADRA)" required />
        </div>
        <div class="field">
          <label for="status">Status</label>
          <select id="status">
            <option>Pending Review</option>
            <option>Approved for Booking</option>
            <option>Fee Paid / In Process</option>
            <option>Completed / Issued</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button type="submit">Save to Ledger</button>
        <button type="button" class="secondary" onclick="window.print()">Print Preview</button>
      </div>
    </form>

    <div class="card">
      <div class="preview-box">
        <div class="preview-title">Live Record Preview</div>
        <div class="kv"><strong>Case ID:</strong> <span id="p_appId">562537</span></div>
        <div class="kv"><strong>Service:</strong> <span id="p_serviceType">Apostille</span></div>
        <div class="kv"><strong>Applicant:</strong> <span id="p_applicantName">-</span></div>
        <div class="kv"><strong>Destination:</strong> <span id="p_destination">-</span></div>
        <div class="kv"><strong>Document:</strong> <span id="p_docType">-</span></div>
        <div class="kv"><strong>Status:</strong> <span id="p_status">Pending Review</span></div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="no-print" style="display:flex; justify-content:space-between; align-items:center; gap:10px; flex-wrap:wrap;">
      <input id="searchInput" placeholder="Search by Case ID, name, country, or status..." style="max-width:340px;" />
      <div class="actions" style="margin-top:0;">
        <button type="button" onclick="exportCSV()">Export CSV</button>
        <button type="button" class="secondary" onclick="clearAll()">Clear Ledger</button>
      </div>
    </div>

    <table>
      <thead>
        <tr>
          <th>Case ID</th>
          <th>Service</th>
          <th>Applicant</th>
          <th>Destination</th>
          <th>Document</th>
          <th>Status</th>
          <th class="no-print">Action</th>
        </tr>
      </thead>
      <tbody id="ledgerBody"></tbody>
    </table>
  </div>

  <script>
    const STORAGE_KEY = "mofa_admin_ledger_v1";
    const fields = ["appId", "serviceType", "applicantName", "destination", "docType", "status"];

    function getRecords() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
    }

    function saveRecords(records) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(records));
    }

    function updatePreview() {
      fields.forEach((id) => {
        const val = document.getElementById(id).value.trim();
        document.getElementById("p_" + id).textContent = val || "-";
      });
    }

    function renderLedger() {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const tbody = document.getElementById("ledgerBody");
      const records = getRecords().filter((r) =>
        Object.values(r).some((v) => String(v).toLowerCase().includes(q))
      );

      tbody.innerHTML = records.map((r, idx) => `
        <tr>
          <td>${r.appId}</td>
          <td>${r.serviceType}</td>
          <td>${r.applicantName}</td>
          <td>${r.destination}</td>
          <td>${r.docType}</td>
          <td>${r.status}</td>
          <td class="no-print"><button type="button" class="secondary" onclick="deleteRow(${idx})">Remove</button></td>
        </tr>
      `).join("");
    }

    function deleteRow(idx) {
      const records = getRecords();
      records.splice(idx, 1);
      saveRecords(records);
      renderLedger();
    }

    function clearAll() {
      if (confirm("Delete all saved ledger records?")) {
        localStorage.removeItem(STORAGE_KEY);
        renderLedger();
      }
    }

    function exportCSV() {
      const records = getRecords();
      if (!records.length) return;
      const headers = ["Case ID", "Service", "Applicant", "Destination", "Document", "Status"];
      const rows = records.map((r) =>
        [r.appId, r.serviceType, r.applicantName, r.destination, r.docType, r.status]
          .map((v) => `"${String(v).replace(/"/g, '""')}"`).join(",")
      );
      const blob = new Blob([[headers.join(","), ...rows].join("\n")], { type: "text/csv" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "attestation-ledger.csv";
      a.click();
      URL.revokeObjectURL(url);
    }

    fields.forEach((id) => {
      document.getElementById(id).addEventListener("input", updatePreview);
      document.getElementById(id).addEventListener("change", updatePreview);
    });

    document.getElementById("entryForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const entry = {};
      fields.forEach((id) => (entry[id] = document.getElementById(id).value.trim()));
      const records = getRecords();
      records.unshift(entry);
      saveRecords(records);
      renderLedger();
      e.target.reset();
      document.getElementById("appId").value = "562537";
      updatePreview();
    });

    document.getElementById("searchInput").addEventListener("input", renderLedger);

    updatePreview();
    renderLedger();
  </script>
</body>
</html>
