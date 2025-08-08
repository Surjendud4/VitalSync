# VitalSync
Helath Care System
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>VitalSync Phase 1 Suite</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body { background:#f1f4f9; }
    .main-nav { background:#093958; }
    .vitalsync-brand { font-family:'Segoe UI',sans-serif; font-weight:bold;font-size:2em;letter-spacing:1.5px;color:#17b8be;}
    .module-box {transition:.17s;min-height:230px;}
    .module-box:hover {box-shadow:0 8px 30px #17869535; transform:scale(1.025);}
    .feature-list {font-size:.97em; margin-top:2px;}
    .badge-pill{border-radius:20px;padding:.40em .9em;}
    @media (max-width: 600px){.main-nav{font-size:.92em;}}
  </style>
</head>
<body>
<nav class="navbar main-nav navbar-expand-lg navbar-dark mb-4">
  <div class="container-fluid">
    <span class="vitalsync-brand me-2">VitalSync</span>
    <span class="navbar-text text-info ms-3">Hospital | LIMS | EMR | Triage - Phase 1</span>
  </div>
</nav>
<div class="container">
  <div class="row g-4 mb-2">
    <!-- HMS -->
    <div class="col-md-6 col-lg-4">
      <div class="card module-box shadow-sm h-100">
        <div class="card-header bg-primary text-light">🏥 HMS – Hospital Management</div>
        <div class="card-body">
          <ul class="feature-list">
            <li>Finance Dashboard, Staff Payroll, Commissions, Revenue</li>
            <li>Supplier & Inventory, Admission/Discharge, Pharmacy logs</li>
            <li>Nursing/Caregiver Logs, Role-Based Access, Document Upload</li>
            <li>Workflow tracking (admit, discharge, pharmacy)</li>
          </ul>
          <a href="#hms" class="btn btn-outline-primary mt-2" data-bs-toggle="modal" data-bs-target="#hmsModal">Open HMS</a>
        </div>
      </div>
    </div>
    <!-- EMR -->
    <div class="col-md-6 col-lg-4">
      <div class="card module-box shadow-sm h-100">
        <div class="card-header bg-danger text-light">📑 EMR – E-Medical Records</div>
        <div class="card-body">
          <ul class="feature-list">
            <li>Barcode Logging, Post-Discharge Alerts</li>
            <li>Medication Reminders, Status Entry, Chronic Dashboards</li>
            <li>Patient Feedback, Appointment Booking, R&D Logs</li>
            <li>Report upload/interpretation, Feedback Portal</li>
          </ul>
          <a href="#emr" class="btn btn-outline-danger mt-2" data-bs-toggle="modal" data-bs-target="#emrModal">Open EMR</a>
        </div>
      </div>
    </div>
    <!-- LIMS -->
    <div class="col-md-6 col-lg-4">
      <div class="card module-box shadow-sm h-100">
        <div class="card-header bg-success text-light">🧬 LIMS – Lab Info Mgmt</div>
        <div class="card-body">
          <ul class="feature-list">
            <li>Sample & Chain-of-Custody, Barcode Scan</li>
            <li>Test Result Mgmt, Approval Flows, Digital Sign</li>
            <li>Automation: work-lists, priority routing, alerts</li>
            <li>Analytics Dashboard, QC, Audit, Inventory</li>
          </ul>
          <a href="#lims" class="btn btn-outline-success mt-2" data-bs-toggle="modal" data-bs-target="#limsModal">Open LIMS</a>
        </div>
      </div>
    </div>
    <!-- Emergency & Triage -->
    <div class="col-md-6 col-lg-4">
      <div class="card module-box shadow-sm h-100">
        <div class="card-header bg-warning">🚨 Emergency & Triage Assistant</div>
        <div class="card-body">
          <ul class="feature-list">
            <li>Symptom Input, Severity Engine, Action Table</li>
            <li>Real-time ER Recommendations, Alerts</li>
            <li>ICD + Dept Mapping, Emergency Contact Notify</li>
            <li>Admin Dashboard, Analytics, Response Metrics</li>
          </ul>
          <a href="#triage" class="btn btn-outline-warning mt-2" data-bs-toggle="modal" data-bs-target="#triageModal">Open Triage</a>
        </div>
      </div>
    </div>
  </div>

  <!-- --- Modals for modules --- -->
  <!-- HMS Modal -->
  <div class="modal fade" id="hmsModal" tabindex="-1">
    <div class="modal-dialog modal-lg"><div class="modal-content">
      <div class="modal-header bg-primary text-light"><h4 class="modal-title">🏥 Hospital Dashboard</h4>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <ul>
          <li><b>Finance Summary:</b> Payment modes, avg spend, monthly trends</li>
          <li><b>Staff Panel:</b> Salary, commission, net profit, payroll export</li>
          <li><b>Inventory:</b> Supplier, pharmacy, manual stock tracker</li>
          <li><b>Workflows:</b> Admission/discharge, logging, document uploads</li>
          <li><b>Role-based Access (RLS)</b></li>
        </ul>
        <div class="alert alert-info">See all data and reports in an integrated dashboard view.</div>
      </div>
    </div></div>
  </div>
  <!-- EMR Modal -->
  <div class="modal fade" id="emrModal" tabindex="-1">
    <div class="modal-dialog modal-lg"><div class="modal-content">
      <div class="modal-header bg-danger text-light"><h4 class="modal-title">📑 EMR Records Suite</h4>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <ul>
          <li><b>Barcode Logging:</b> Scan patient/sample for instant lookup</li>
          <li><b>Alerts:</b> Medication reminders, follow-ups, manual data capture</li>
          <li><b>Chronic Disease Dashboards</b>
            <ul>
              <li>Appointments, patient engagement, department-level analytics</li>
              <li>Manual report review/upload, R&D logs</li>
            </ul>
          </li>
        </ul>
        <div class="alert alert-danger">All medical data is securely managed and centrally accessible.</div>
      </div>
    </div></div>
  </div>
  <!-- LIMS Modal -->
  <div class="modal fade" id="limsModal" tabindex="-1">
    <div class="modal-dialog modal-lg"><div class="modal-content">
      <div class="modal-header bg-success text-light"><h4 class="modal-title">🧬 LIMS Sample & Result Dashboard</h4>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <ul>
          <li><b>Sample Mgmt:</b> Unique ID/barcode, custody logs, status, rejection handling</li>
          <li><b>Test Result Workflow:</b> Multi-test order, upload, approval, digital sign</li>
          <li><b>Workflow Automation:</b> Priority-based, routing, TAT, alerts, review tracking</li>
          <li><b>Analytics:</b> Productivity, QC, lot/reagent, vendor mgmt</li>
        </ul>
        <div class="alert alert-success">Samples, results, and workflow tracked with full audit and analytics.</div>
      </div>
    </div></div>
  </div>
  <!-- Emergency & Triage Modal -->
  <div class="modal fade" id="triageModal" tabindex="-1">
    <div class="modal-dialog modal-lg"><div class="modal-content">
      <div class="modal-header bg-warning"><h4 class="modal-title">🚨 Emergency & Triage Engine</h4>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <form class="row g-3 mb-3" id="triage-form">
          <div class="col-7">
            <label class="form-label">Symptom</label>
            <input type="text" class="form-control" id="symVal" placeholder="Eg: Chest Pain" required>
          </div>
          <div class="col-5">
            <label class="form-label">Severity</label>
            <select class="form-select" id="sevVal" required>
              <option value="">Select</option>
              <option>MILD</option><option>MODERATE</option>
              <option>HIGH</option><option>CRITICAL</option>
            </select>
          </div>
          <div class="col-12"><button class="btn btn-warning" type="submit">Check Action</button></div>
        </form>
        <div id="triageResult"></div>
        <div class="alert alert-warning mt-3">Severity-based recommendations, department mapping, alert workflow included.</div>
      </div>
    </div></div>
  </div>
  <div class="text-center py-4 text-muted"><small>VitalSync © 2025. All rights reserved.</small></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
<script>
// Triage logic table (simplified demo for client preview)
const triageTable = [
  { symptom: 'Chest Pain', severity: 'CRITICAL', dept:'Cardiology', action:'Call Ambulance', code:'I20.9' },
  { symptom: 'Chest Pain', severity: 'HIGH', dept:'Cardiology', action:'ER Visit', code:'I20.9' },
  { symptom: 'Fever', severity: 'MILD', dept:'General Medicine', action:'Home Care', code:'R50.9' },
  { symptom: 'Shortness of Breath', severity: 'CRITICAL', dept:'Pulmonology', action:'Call Ambulance', code:'R06.0' }
];
document.getElementById('triage-form').onsubmit = function(e){
  e.preventDefault();
  const s = document.getElementById('symVal').value.trim(),
        sev = document.getElementById('sevVal').value.trim();
  let row = triageTable.find(x=>x.symptom.toLowerCase()===s.toLowerCase()&&x.severity===sev);
  let out = '';
  if(row) out = `<div class="alert alert-danger">
    <b>${row.action}!</b> <br>Dept: ${row.dept} <br>ICD Code: ${row.code}
    <br>Alert sent to staff & family.</div>`;
  else out = `<div class="alert alert-secondary">No protocol for this combination. Send to admin for review.</div>`;
  document.getElementById('triageResult').innerHTML = out;
};
</script>
</body>
</html>
