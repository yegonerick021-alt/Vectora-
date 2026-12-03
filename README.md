<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>VECTORA CAPITAL INVESTMENT</title>
  <!-- Font Awesome 6 (free icons) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: #f8faff;
      color: #0b1a2f;
      line-height: 1.5;
    }

    /* Color variables */
    :root {
      --dark-blue: #0a1e3c;
      --blue-accent: #1e3a6b;
      --gold: #c9a03d;
      --gold-light: #e2bc6c;
      --white: #ffffff;
      --gray-light: #f1f5f9;
      --gray-border: #d9e2ef;
      --success: #2b7a4b;
      --warning: #b7811a;
      --danger: #b33a3a;
    }

    /* Header */
    .header {
      background-color: var(--dark-blue);
      color: var(--white);
      padding: 1rem 1.5rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      border-bottom: 3px solid var(--gold);
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    }

    .logo-area {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .logo-icon {
      background: var(--gold);
      width: 40px;
      height: 40px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--dark-blue);
      font-size: 1.6rem;
      font-weight: 700;
    }

    .brand {
      display: flex;
      flex-direction: column;
    }

    .brand-name {
      font-size: 1.3rem;
      font-weight: 800;
      letter-spacing: -0.5px;
      line-height: 1.2;
    }

    .brand-tagline {
      font-size: 0.65rem;
      color: var(--gold-light);
      letter-spacing: 0.3px;
      font-weight: 400;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.7rem 1.4rem;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.95rem;
      border: none;
      cursor: pointer;
      transition: all 0.2s ease;
      text-decoration: none;
      background: transparent;
    }

    .btn-gold {
      background-color: var(--gold);
      color: var(--dark-blue);
      border: 1px solid var(--gold);
    }

    .btn-gold:hover {
      background-color: var(--gold-light);
      border-color: var(--gold-light);
      transform: translateY(-2px);
    }

    .btn-outline-gold {
      background: transparent;
      color: var(--gold);
      border: 1.5px solid var(--gold);
    }

    .btn-outline-gold:hover {
      background: rgba(201, 160, 61, 0.1);
    }

    .btn-outline-light {
      background: transparent;
      color: white;
      border: 1.5px solid white;
    }

    .btn-outline-light:hover {
      background: rgba(255,255,255,0.1);
    }

    .btn-block {
      width: 100%;
      padding: 0.9rem;
      font-size: 1rem;
      border-radius: 50px;
    }

    .btn-small {
      padding: 0.4rem 1rem;
      font-size: 0.8rem;
    }

    /* Container */
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1.5rem 1rem;
    }

    /* Section titles */
    .section-title {
      font-size: 1.8rem;
      font-weight: 700;
      color: var(--dark-blue);
      margin-bottom: 0.5rem;
      letter-spacing: -0.02em;
    }

    .section-sub {
      color: #4a5c72;
      margin-bottom: 1.8rem;
      font-weight: 400;
    }

    .gold-underline {
      width: 70px;
      height: 4px;
      background: var(--gold);
      margin: 0.75rem 0 1.5rem 0;
      border-radius: 4px;
    }

    /* Cards & grids */
    .card {
      background: var(--white);
      border-radius: 20px;
      padding: 1.5rem;
      box-shadow: 0 8px 24px rgba(10, 30, 60, 0.06);
      border: 1px solid var(--gray-border);
      transition: box-shadow 0.2s;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.5rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.5rem;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.2rem;
    }

    /* Form styles */
    .form-group {
      margin-bottom: 1.2rem;
    }

    .form-group label {
      display: block;
      font-weight: 600;
      font-size: 0.85rem;
      color: var(--dark-blue);
      margin-bottom: 0.3rem;
      letter-spacing: 0.2px;
    }

    .form-group input,
    .form-group select {
      width: 100%;
      padding: 0.85rem 1rem;
      border: 1.5px solid var(--gray-border);
      border-radius: 14px;
      font-size: 1rem;
      background: var(--white);
      transition: border 0.15s;
    }

    .form-group input:focus,
    .form-group select:focus {
      outline: none;
      border-color: var(--gold);
      box-shadow: 0 0 0 3px rgba(201, 160, 61, 0.15);
    }

    .form-row {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .form-row .form-group {
      flex: 1 1 200px;
    }

    .pin-row {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .pin-row .form-group {
      flex: 1;
    }

    /* Dashboard specific */
    .balance-card {
      background: linear-gradient(135deg, var(--dark-blue) 0%, #14315a 100%);
      color: white;
      border-radius: 22px;
      padding: 1.8rem;
      border: 1px solid var(--gold);
      box-shadow: 0 12px 30px rgba(10, 30, 60, 0.2);
    }

    .balance-amount {
      font-size: 2.5rem;
      font-weight: 800;
      color: var(--gold-light);
      letter-spacing: -1px;
      line-height: 1.2;
    }

    .account-id {
      font-family: monospace;
      background: rgba(255,255,255,0.1);
      padding: 0.2rem 0.8rem;
      border-radius: 30px;
      font-size: 0.85rem;
    }

    .badge {
      display: inline-block;
      padding: 0.25rem 0.9rem;
      border-radius: 30px;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .badge-success {
      background: #e0f2e6;
      color: #1e6b3b;
    }

    .badge-pending {
      background: #fff3d6;
      color: #a76b0a;
    }

    .badge-failed {
      background: #fce4e4;
      color: #a12b2b;
    }

    .badge-active {
      background: #dff0d8;
      color: #2b6b3a;
    }

    /* Tables */
    .table-wrapper {
      overflow-x: auto;
      background: white;
      border-radius: 16px;
      border: 1px solid var(--gray-border);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
    }

    th {
      text-align: left;
      padding: 0.9rem 1rem;
      background: var(--gray-light);
      color: var(--dark-blue);
      font-weight: 700;
      border-bottom: 2px solid var(--gray-border);
    }

    td {
      padding: 0.9rem 1rem;
      border-bottom: 1px solid var(--gray-border);
    }

    /* Tabs for login / register */
    .auth-tabs {
      display: flex;
      gap: 1rem;
      margin-bottom: 2rem;
      border-bottom: 1px solid var(--gray-border);
      padding-bottom: 0.5rem;
    }

    .auth-tab {
      font-weight: 700;
      font-size: 1.2rem;
      color: #7a8b9f;
      cursor: pointer;
      padding: 0.5rem 0.2rem;
      border-bottom: 3px solid transparent;
    }

    .auth-tab.active {
      color: var(--dark-blue);
      border-bottom-color: var(--gold);
    }

    .auth-section {
      display: none;
    }

    .auth-section.active {
      display: block;
    }

    /* Deposit modal / inline */
    .deposit-box {
      background: var(--gray-light);
      padding: 1.5rem;
      border-radius: 24px;
      border: 1px solid var(--gold-light);
      margin-top: 1.5rem;
    }

    .confirm-details {
      background: white;
      padding: 1rem;
      border-radius: 16px;
      border-left: 5px solid var(--gold);
      margin: 1rem 0;
    }

    /* Admin */
    .admin-header {
      display: flex;
      align-items: center;
      gap: 1rem;
      color: var(--dark-blue);
      font-weight: 700;
    }

    /* Mobile tweaks */
    @media (max-width: 768px) {
      .grid-2, .grid-3, .grid-4 {
        grid-template-columns: 1fr;
      }

      .header {
        flex-direction: column;
        align-items: stretch;
        gap: 0.8rem;
      }

      .header-actions {
        display: flex;
        gap: 0.6rem;
        justify-content: flex-end;
      }

      .brand-name {
        font-size: 1.1rem;
      }

      .section-title {
        font-size: 1.5rem;
      }

      .balance-amount {
        font-size: 2rem;
      }

      .btn {
        padding: 0.6rem 1rem;
        font-size: 0.85rem;
      }
    }

    @media (max-width: 480px) {
      .pin-row {
        flex-direction: column;
      }

      .form-row {
        flex-direction: column;
      }
    }

    /* utilities */
    .text-gold { color: var(--gold); }
    .text-muted { color: #6b7f99; font-size: 0.9rem; }
    .mt-2 { margin-top: 0.5rem; }
    .mt-3 { margin-top: 1rem; }
    .mt-4 { margin-top: 1.5rem; }
    .mb-2 { margin-bottom: 0.5rem; }
    .mb-3 { margin-bottom: 1rem; }
    .mb-4 { margin-bottom: 1.5rem; }
    .flex { display: flex; }
    .flex-between { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.5rem; }
    .hidden { display: none; }
    .text-center { text-align: center; }
  </style>
</head>
<body>

<!-- ========== HEADER ========== -->
<header class="header">
  <div class="logo-area">
    <div class="logo-icon">V</div>
    <div class="brand">
      <span class="brand-name">VECTORA CAPITAL</span>
      <span class="brand-tagline">Building Financial Opportunities for a Better Tomorrow</span>
    </div>
  </div>
  <div class="header-actions">
    <button class="btn btn-outline-light btn-small" id="headerLoginBtn"><i class="fas fa-sign-in-alt"></i> Login</button>
    <button class="btn btn-gold btn-small" id="headerRegisterBtn"><i class="fas fa-user-plus"></i> Register</button>
  </div>
</header>

<!-- ========== MAIN CONTAINER ========== -->
<main class="container" id="appContainer">

  <!-- ========== HOMEPAGE SECTION ========== -->
  <section id="homeSection">
    <div class="grid-2" style="align-items: center;">
      <div>
        <h1 class="section-title" style="font-size: 2.2rem;">Grow your wealth with <span class="text-gold">Vectora Capital</span></h1>
        <div class="gold-underline"></div>
        <p style="font-size: 1.1rem; color: #2d4059; margin-bottom: 1.5rem;">Building financial opportunities for a better tomorrow. Join thousands of investors earning competitive returns with as little as $20.</p>
        <div style="display: flex; gap: 1rem; flex-wrap: wrap;">
          <button class="btn btn-gold btn-block" style="flex:1;" id="homeRegisterBtn"><i class="fas fa-user-plus"></i> Get Started</button>
          <button class="btn btn-outline-gold btn-block" style="flex:1;" id="homeLoginBtn"><i class="fas fa-sign-in-alt"></i> Login</button>
        </div>
        <div style="display: flex; gap: 2rem; margin-top: 2rem; flex-wrap: wrap;">
          <div><i class="fas fa-shield-alt text-gold"></i> <strong>Secure</strong> <span class="text-muted">256-bit encryption</span></div>
          <div><i class="fas fa-clock text-gold"></i> <strong>24/7</strong> <span class="text-muted">Customer support</span></div>
          <div><i class="fas fa-chart-line text-gold"></i> <strong>Min $20</strong> <span class="text-muted">Investment</span></div>
        </div>
      </div>
      <div class="card" style="background: linear-gradient(145deg, #ffffff, #f3f7ff);">
        <h3 style="color: var(--dark-blue); margin-bottom: 1rem;">Why invest with us?</h3>
        <ul style="list-style: none;">
          <li style="margin-bottom: 0.9rem;"><i class="fas fa-check-circle text-gold"></i> <strong>High-yield returns</strong> – up to 18% p.a.</li>
          <li style="margin-bottom: 0.9rem;"><i class="fas fa-check-circle text-gold"></i> <strong>Low entry</strong> – start with just $20</li>
          <li style="margin-bottom: 0.9rem;"><i class="fas fa-check-circle text-gold"></i> <strong>Mobile money</strong> – instant deposits</li>
          <li style="margin-bottom: 0.9rem;"><i class="fas fa-check-circle text-gold"></i> <strong>Transparent</strong> – real-time transaction history</li>
          <li style="margin-bottom: 0.9rem;"><i class="fas fa-check-circle text-gold"></i> <strong>Dedicated support</strong> – we're here to help</li>
        </ul>
        <div style="background: var(--dark-blue); padding: 0.8rem; border-radius: 16px; color: white; margin-top: 1rem; text-align: center;">
          <i class="fas fa-phone-alt text-gold"></i> Customer support: +1 (800) 555-0199
        </div>
      </div>
    </div>

    <div class="grid-3 mt-4">
      <div class="card text-center"><i class="fas fa-dollar-sign" style="font-size: 2rem; color: var(--gold);"></i><h3>$20</h3><p class="text-muted">Minimum investment</p></div>
      <div class="card text-center"><i class="fas fa-users" style="font-size: 2rem; color: var(--gold);"></i><h3>12,400+</h3><p class="text-muted">Active investors</p></div>
      <div class="card text-center"><i class="fas fa-hand-holding-usd" style="font-size: 2rem; color: var(--gold);"></i><h3>$8.2M+</h3><p class="text-muted">Assets managed</p></div>
    </div>
  </section>

  <!-- ========== AUTH SECTION (login / register) ========== -->
  <section id="authSection" class="hidden">
    <div class="auth-tabs">
      <div class="auth-tab" id="tabLogin">Login</div>
      <div class="auth-tab" id="tabRegister">Register</div>
    </div>

    <!-- LOGIN FORM -->
    <div id="loginFormSection" class="auth-section">
      <div class="card" style="max-width: 450px; margin: 0 auto;">
        <h2 class="section-title" style="font-size: 1.6rem;">Welcome back</h2>
        <p class="text-muted mb-4">Log in with your phone number and 4-digit PIN.</p>
        <div class="form-group">
          <label><i class="fas fa-phone"></i> Phone Number</label>
          <input type="tel" id="loginPhone" placeholder="e.g. 0712345678" autocomplete="tel">
        </div>
        <div class="form-group">
          <label><i class="fas fa-lock"></i> 4-Digit PIN</label>
          <input type="password" id="loginPin" inputmode="numeric" maxlength="4" placeholder="••••" pattern="\d{4}" autocomplete="current-password">
        </div>
        <button class="btn btn-gold btn-block" id="loginSubmitBtn"><i class="fas fa-arrow-right-to-bracket"></i> Login</button>
        <p class="text-muted mt-3 text-center">Don't have an account? <a href="#" id="switchToRegister" style="color: var(--gold); font-weight: 600;">Register</a></p>
        <div id="loginError" class="text-center mt-2" style="color: var(--danger); font-size: 0.9rem;"></div>
      </div>
    </div>

    <!-- REGISTER FORM -->
    <div id="registerFormSection" class="auth-section">
      <div class="card" style="max-width: 600px; margin: 0 auto;">
        <h2 class="section-title" style="font-size: 1.6rem;">Create your account</h2>
        <p class="text-muted mb-4">All fields required. Minimum investment $20.</p>
        <form id="registerForm">
          <div class="form-row">
            <div class="form-group">
              <label>Full Names</label>
              <input type="text" id="regFullNames" placeholder="John Doe" required>
            </div>
            <div class="form-group">
              <label>Phone Number</label>
              <input type="tel" id="regPhone" placeholder="0712345678" required>
            </div>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>ID Number</label>
              <input type="text" id="regIdNumber" placeholder="12345678" required>
            </div>
            <div class="form-group">
              <label>Occupation</label>
              <input type="text" id="regOccupation" placeholder="Engineer" required>
            </div>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>Age</label>
              <input type="number" id="regAge" min="18" max="120" placeholder="25" required>
            </div>
            <div class="form-group">
              <label>Investment Amount (min $20)</label>
              <input type="number" id="regAmount" min="20" step="1" value="20" required>
            </div>
          </div>
          <div class="pin-row">
            <div class="form-group">
              <label>Create 4-Digit PIN</label>
              <input type="password" id="regPin" inputmode="numeric" maxlength="4" pattern="\d{4}" placeholder="••••" required>
            </div>
            <div class="form-group">
              <label>Confirm PIN</label>
              <input type="password" id="regConfirmPin" inputmode="numeric" maxlength="4" pattern="\d{4}" placeholder="••••" required>
            </div>
          </div>
          <button type="submit" class="btn btn-gold btn-block mt-3"><i class="fas fa-user-plus"></i> Register</button>
          <p class="text-muted mt-3 text-center">Already registered? <a href="#" id="switchToLogin" style="color: var(--gold); font-weight: 600;">Login</a></p>
          <div id="registerError" class="text-center mt-2" style="color: var(--danger); font-size: 0.9rem;"></div>
        </form>
      </div>
    </div>
  </section>

  <!-- ========== CUSTOMER DASHBOARD ========== -->
  <section id="dashboardSection" class="hidden">
    <div class="flex-between mb-4">
      <div>
        <h2 class="section-title" style="font-size: 1.8rem;">Dashboard</h2>
        <p class="text-muted" id="welcomeName">Welcome back</p>
      </div>
      <button class="btn btn-outline-gold btn-small" id="logoutBtn"><i class="fas fa-sign-out-alt"></i> Logout</button>
    </div>

    <!-- Balance + account info -->
    <div class="grid-2 mb-4" style="grid-template-columns: 1fr 1fr;">
      <div class="balance-card">
        <div class="flex-between">
          <span>Investment Balance</span>
          <span class="badge badge-active" id="accountStatusBadge">Active</span>
        </div>
        <div class="balance-amount" id="dashboardBalance">$0.00</div>
        <div class="flex-between mt-2">
          <span>Account ID: <span id="dashboardAccountId" class="account-id">VEC-0000</span></span>
          <span><i class="fas fa-user"></i> <span id="dashboardFullName">Customer</span></span>
        </div>
      </div>
      <div class="card" style="display: flex; flex-direction: column; justify-content: center;">
        <button class="btn btn-gold btn-block" id="depositMainBtn" style="font-size: 1.1rem;"><i class="fas fa-plus-circle"></i> DEPOSIT</button>
        <p class="text-muted mt-2 text-center">Minimum deposit $20</p>
        <div class="flex-between mt-3">
          <span><i class="fas fa-headset text-gold"></i> Support: +1 (800) 555-0199</span>
          <span><i class="fas fa-envelope text-gold"></i> support@vectoracapital.com</span>
        </div>
      </div>
    </div>

    <!-- Deposit form (hidden by default) -->
    <div id="depositFormBox" class="deposit-box hidden">
      <h3 style="color: var(--dark-blue);"><i class="fas fa-mobile-alt text-gold"></i> Mobile Money Deposit</h3>
      <p class="text-muted">Enter the phone number and amount. A payment prompt will be sent to your phone.</p>
      <div class="form-row">
        <div class="form-group">
          <label>Mobile Money Phone Number</label>
          <input type="tel" id="depositPhone" placeholder="e.g. 0712345678">
        </div>
        <div class="form-group">
          <label>Amount (min $20)</label>
          <input type="number" id="depositAmount" min="20" step="1" value="20">
        </div>
      </div>
      <div class="confirm-details" id="depositPreview">
        <p><strong>Confirm deposit:</strong></p>
        <p>Phone: <span id="previewPhone">—</span> &nbsp;|&nbsp; Amount: <span id="previewAmount">$0</span></p>
      </div>
      <div class="flex" style="gap: 1rem;">
        <button class="btn btn-gold" style="flex:1;" id="confirmDepositBtn"><i class="fas fa-check-circle"></i> Confirm & Pay</button>
        <button class="btn btn-outline-gold" style="flex:1;" id="cancelDepositBtn">Cancel</button>
      </div>
      <p class="text-muted mt-2"><i class="fas fa-shield-alt"></i> You will receive a prompt on your phone. Never share your mobile money PIN with anyone.</p>
      <div id="depositStatusMsg" class="mt-2" style="font-weight: 600;"></div>
    </div>

    <!-- Deposit history, Investment history, Transaction history -->
    <div class="grid-2 mt-4">
      <div class="card">
        <h4><i class="fas fa-history text-gold"></i> Deposit History</h4>
        <div class="table-wrapper mt-2">
          <table>
            <thead><tr><th>Date</th><th>Amount</th><th>Status</th></tr></thead>
            <tbody id="depositHistoryBody">
              <tr><td colspan="3" class="text-muted">No deposits yet</td></tr>
            </tbody>
          </table>
        </div>
      </div>
      <div class="card">
        <h4><i class="fas fa-chart-pie text-gold"></i> Investment History</h4>
        <div class="table-wrapper mt-2">
          <table>
            <thead><tr><th>Date</th><th>Amount</th><th>Return</th></tr></thead>
            <tbody id="investmentHistoryBody">
              <tr><td colspan="3" class="text-muted">No investments yet</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <div class="card mt-4">
      <h4><i class="fas fa-exchange-alt text-gold"></i> Transaction History</h4>
      <div class="table-wrapper mt-2">
        <table>
          <thead><tr><th>Date</th><th>Type</th><th>Amount</th><th>Status</th></tr></thead>
          <tbody id="transactionHistoryBody">
            <tr><td colspan="4" class="text-muted">No transactions yet</td></tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="card mt-4 text-center" style="background: var(--gray-light);">
      <i class="fas fa-headset text-gold" style="font-size: 2rem;"></i>
      <h4>Customer Support</h4>
      <p>Email: support@vectoracapital.com &nbsp;|&nbsp; Phone: +1 (800) 555-0199</p>
    </div>
  </section>

  <!-- ========== ADMIN DASHBOARD (simplified) ========== -->
  <section id="adminSection" class="hidden">
    <div class="flex-between mb-4">
      <div class="admin-header"><i class="fas fa-user-shield text-gold"></i> Admin Dashboard</div>
      <button class="btn btn-outline-gold btn-small" id="adminLogoutBtn">Logout</button>
    </div>
    <div class="grid-2">
      <div class="card">
        <h4>Registered Customers</h4>
        <div class="table-wrapper mt-2">
          <table><thead><tr><th>Name</th><th>Phone</th><th>Balance</th></tr></thead>
          <tbody id="adminCustomersBody"><tr><td colspan="3">Sample Customer</td></tr></tbody></table>
        </div>
      </div>
      <div class="card">
        <h4>Verified Deposits</h4>
        <div class="table-wrapper mt-2">
          <table><thead><tr><th>Customer</th><th>Amount</th><th>Status</th></tr></thead>
          <tbody id="adminDepositsBody"><tr><td colspan="3">No verified deposits</td></tr></tbody></table>
        </div>
      </div>
    </div>
    <div class="card mt-4">
      <h4>All Transactions</h4>
      <div class="table-wrapper mt-2">
        <table><thead><tr><th>Date</th><th>User</th><th>Type</th><th>Amount</th><th>Status</th></tr></thead>
        <tbody id="adminTransactionsBody"><tr><td colspan="5">No transactions</td></tr></tbody></table>
      </div>
    </div>
    <div class="card mt-4">
      <h4>Customer Support Enquiries</h4>
      <div class="table-wrapper mt-2">
        <table><thead><tr><th>Customer</th><th>Message</th><th>Status</th></tr></thead>
        <tbody id="adminSupportBody"><tr><td colspan="3">No enquiries</td></tr></tbody></table>
      </div>
    </div>
  </section>

</main>

<!-- ========== JAVASCRIPT ========== -->
<script>
  (function() {
    // ---------- DATA STORE (simulated, sessionStorage for demo) ----------
    // In production this would be server-side. We never store mobile money PINs.
    const STORE_KEY = 'vectora_demo_data';

    function getStore() {
      const raw = sessionStorage.getItem(STORE_KEY);
      if (raw) return JSON.parse(raw);
      return {
        customers: [],
        transactions: [],
        deposits: [],
        investments: [],
        support: [],
        currentUser: null, // phone number
        adminLoggedIn: false
      };
    }

    function saveStore(data) {
      sessionStorage.setItem(STORE_KEY, JSON.stringify(data));
    }

    let store = getStore();

    // ---------- UTILS ----------
    function hashPin(pin) {
      // Simulated hash – in production use bcrypt/argon2 server-side.
      return 'hashed_' + btoa(pin + 'vectora_salt');
    }

    function generateAccountId() {
      const num = Math.floor(1000 + Math.random() * 9000);
      return 'VEC-' + num;
    }

    function formatMoney(amount) {
      return '$' + Number(amount).toFixed(2);
    }

    function now() {
      return new Date().toLocaleString();
    }

    // ---------- DOM refs ----------
    const homeSection = document.getElementById('homeSection');
    const authSection = document.getElementById('authSection');
    const dashboardSection = document.getElementById('dashboardSection');
    const adminSection = document.getElementById('adminSection');

    const tabLogin = document.getElementById('tabLogin');
    const tabRegister = document.getElementById('tabRegister');
    const loginFormSection = document.getElementById('loginFormSection');
    const registerFormSection = document.getElementById('registerFormSection');

    // Buttons
    const headerLoginBtn = document.getElementById('headerLoginBtn');
    const headerRegisterBtn = document.getElementById('headerRegisterBtn');
    const homeLoginBtn = document.getElementById('homeLoginBtn');
    const homeRegisterBtn = document.getElementById('homeRegisterBtn');
    const switchToRegister = document.getElementById('switchToRegister');
    const switchToLogin = document.getElementById('switchToLogin');
    const logoutBtn = document.getElementById('logoutBtn');
    const adminLogoutBtn = document.getElementById('adminLogoutBtn');

    // Login
    const loginPhone = document.getElementById('loginPhone');
    const loginPin = document.getElementById('loginPin');
    const loginSubmitBtn = document.getElementById('loginSubmitBtn');
    const loginError = document.getElementById('loginError');

    // Register
    const registerForm = document.getElementById('registerForm');
    const regFullNames = document.getElementById('regFullNames');
    const regPhone = document.getElementById('regPhone');
    const regIdNumber = document.getElementById('regIdNumber');
    const regOccupation = document.getElementById('regOccupation');
    const regAge = document.getElementById('regAge');
    const regAmount = document.getElementById('regAmount');
    const regPin = document.getElementById('regPin');
    const regConfirmPin = document.getElementById('regConfirmPin');
    const registerError = document.getElementById('registerError');

    // Dashboard
    const dashboardFullName = document.getElementById('dashboardFullName');
    const dashboardAccountId = document.getElementById('dashboardAccountId');
    const dashboardBalance = document.getElementById('dashboardBalance');
    const welcomeName = document.getElementById('welcomeName');
    const accountStatusBadge = document.getElementById('accountStatusBadge');

    // Deposit
    const depositMainBtn = document.getElementById('depositMainBtn');
    const depositFormBox = document.getElementById('depositFormBox');
    const depositPhone = document.getElementById('depositPhone');
    const depositAmount = document.getElementById('depositAmount');
    const previewPhone = document.getElementById('previewPhone');
    const previewAmount = document.getElementById('previewAmount');
    const confirmDepositBtn = document.getElementById('confirmDepositBtn');
    const cancelDepositBtn = document.getElementById('cancelDepositBtn');
    const depositStatusMsg = document.getElementById('depositStatusMsg');

    // History bodies
    const depositHistoryBody = document.getElementById('depositHistoryBody');
    const investmentHistoryBody = document.getElementById('investmentHistoryBody');
    const transactionHistoryBody = document.getElementById('transactionHistoryBody');

    // Admin bodies
    const adminCustomersBody = document
