<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Website Login</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: #f0f2f5;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* ===== LOGIN ===== */
    .page {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      padding: 2rem;
    }

    .card {
      background: #ffffff;
      border: 1px solid #e0e0e0;
      border-radius: 14px;
      padding: 2.5rem 2.5rem;
      width: 100%;
      max-width: 400px;
      box-shadow: 0 4px 24px rgba(0,0,0,0.07);
    }

    .logo {
      text-align: center;
      margin-bottom: 1.75rem;
    }

    .logo-circle {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: #dbeafe;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 0.75rem;
    }

    .logo-circle svg {
      width: 26px;
      height: 26px;
      color: #1d6fd8;
      stroke: #1d6fd8;
    }

    .logo h1 {
      font-size: 20px;
      font-weight: 600;
      color: #1a1a1a;
    }

    .logo p {
      font-size: 13px;
      color: #6b7280;
      margin-top: 4px;
    }

    .field {
      margin-bottom: 1rem;
    }

    .field label {
      display: block;
      font-size: 13px;
      font-weight: 500;
      color: #374151;
      margin-bottom: 6px;
    }

    .field input {
      width: 100%;
      padding: 10px 14px;
      font-size: 14px;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      background: #fff;
      color: #1a1a1a;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .field input:focus {
      border-color: #3b82f6;
      box-shadow: 0 0 0 3px rgba(59,130,246,0.15);
    }

    .btn-login {
      width: 100%;
      padding: 11px;
      font-size: 14px;
      font-weight: 600;
      background: #1d6fd8;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 0.75rem;
      transition: background 0.2s;
    }

    .btn-login:hover { background: #1558b0; }

    .err {
      font-size: 12px;
      color: #dc2626;
      margin-top: 8px;
      text-align: center;
      display: none;
    }

    /* ===== WELCOME ===== */
    .welcome-page {
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 3rem 2rem;
      width: 100%;
    }

    .welcome-card {
      background: #ffffff;
      border: 1px solid #e0e0e0;
      border-radius: 14px;
      padding: 3rem 2.5rem;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 4px 24px rgba(0,0,0,0.07);
    }

    .welcome-icon {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      background: #dcfce7;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 1.5rem;
    }

    .welcome-icon svg {
      width: 30px;
      height: 30px;
      stroke: #16a34a;
    }

    .welcome-card h2 {
      font-size: 24px;
      font-weight: 600;
      color: #1a1a1a;
      margin-bottom: 0.5rem;
    }

    .welcome-card p {
      font-size: 15px;
      color: #6b7280;
      line-height: 1.7;
      max-width: 300px;
      margin: 0 auto;
    }

    .user-badge {
      display: inline-block;
      margin-top: 1.25rem;
      padding: 6px 18px;
      background: #f3f4f6;
      border: 1px solid #e5e7eb;
      border-radius: 999px;
      font-size: 13px;
      color: #374151;
      font-weight: 500;
    }

    .btn-logout {
      margin-top: 2rem;
      padding: 9px 28px;
      font-size: 13px;
      background: transparent;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      color: #6b7280;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn-logout:hover { background: #f3f4f6; }
  </style>
</head>
<body>

  <!-- Halaman Login -->
  <div class="page" id="login-view">
    <div class="card">
      <div class="logo">
        <div class="logo-circle">
          <svg fill="none" viewBox="0 0 24 24" stroke-width="2" xmlns="http://www.w3.org/2000/svg">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
        </div>
        <h1>Masuk ke Akun</h1>
        <p>Silakan login untuk melanjutkan</p>
      </div>

      <div class="field">
        <label for="username">Username</label>
        <input type="text" id="username" placeholder="Masukkan username" />
      </div>

      <div class="field">
        <label for="password">Password</label>
        <input type="password" id="password" placeholder="Masukkan password" />
      </div>

      <p class="err" id="err-msg">Username atau password salah. Coba lagi.</p>
      <button class="btn-login" onclick="doLogin()">Masuk</button>
    </div>
  </div>

  <!-- Halaman Selamat Datang -->
  <div class="welcome-page" id="welcome-view">
    <div class="welcome-card">
      <div class="welcome-icon">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" xmlns="http://www.w3.org/2000/svg">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
        </svg>
      </div>
      <h2>Selamat Datang!</h2>
      <p>Anda berhasil masuk. Selamat datang di website kami, semoga harimu menyenangkan.</p>
      <div class="user-badge" id="user-badge"></div>
      <br>
      <button class="btn-logout" onclick="doLogout()">Keluar</button>
    </div>
  </div>

  <script>
    // Daftar akun yang valid
    const users = {
      "admin": "admin123",
      "user": "user123"
    };

    function doLogin() {
      const username = document.getElementById('username').value.trim();
      const password = document.getElementById('password').value;
      const errMsg = document.getElementById('err-msg');

      if (users[username] && users[username] === password) {
        errMsg.style.display = 'none';
        document.getElementById('user-badge').textContent = 'Halo, ' + username + '!';
        document.getElementById('login-view').style.display = 'none';
        document.getElementById('welcome-view').style.display = 'flex';
      } else {
        errMsg.style.display = 'block';
      }
    }

    function doLogout() {
      document.getElementById('username').value = '';
      document.getElementById('password').value = '';
      document.getElementById('welcome-view').style.display = 'none';
      document.getElementById('login-view').style.display = 'flex';
    }

    // Tekan Enter untuk login
    document.getElementById('password').addEventListener('keydown', function(e) {
      if (e.key === 'Enter') doLogin();
    });
  </script>

</body>
</html>
