# dizwa-laundryY<
[dizwa-laundry (1).html](https://github.com/user-attachments/files/23512380/dizwa-laundry.1.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DIZWA LAUNDRY</title>
  <style>
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background-color: #f5f6fa;
      margin: 0;
      color: #1e293b;
    }
    header {
      background-color: #2563eb;
      color: white;
      padding: 14px 0;
      text-align: center;
      font-size: 22px;
      font-weight: bold;
      letter-spacing: 1px;
    }
    .container {
      max-width: 800px;
      margin: 20px auto;
      background: white;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      padding: 20px;
    }
    h2, h3 { color: #1e3a8a; }
    button {
      background-color: #2563eb;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 8px 12px;
      cursor: pointer;
    }
    button:hover { background-color: #1d4ed8; }
    input, select {
      width: 100%;
      padding: 8px;
      margin: 6px 0 12px 0;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
    }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td {
      padding: 8px;
      border-bottom: 1px solid #e2e8f0;
    }
    th { background: #f1f5f9; }
    footer {
      text-align: center;
      color: #64748b;
      margin: 20px 0;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>DIZWA LAUNDRY</header>

  <div class="container" id="app">
    <h2>Selamat Datang di DIZWA LAUNDRY</h2>
    <p>Klik tombol di bawah untuk masuk atau mendaftar.</p>
    <button onclick="showLogin()">Login / Register</button>
  </div>

  <footer>© <span id="year"></span> DIZWA LAUNDRY</footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    let users = JSON.parse(localStorage.getItem('users') || '[]');
    let currentUser = JSON.parse(localStorage.getItem('currentUser') || 'null');
    let orders = JSON.parse(localStorage.getItem('orders') || '[]');
    const admins = [
      { email: "admin@dizwa.com", password: "admin123", role: "admin" },
      { email: "owner@dizwa.com", password: "owner123", role: "owner" }
    ];

    function saveData() {
      localStorage.setItem("users", JSON.stringify(users));
      localStorage.setItem("orders", JSON.stringify(orders));
      localStorage.setItem("currentUser", JSON.stringify(currentUser));
    }

    function rupiah(n) { return "Rp " + (n || 0).toLocaleString("id-ID"); }

    function showLogin() {
      document.getElementById("app").innerHTML = `
        <h3>Masuk / Daftar</h3>
        <input id="email" placeholder="Email">
        <input id="pass" type="password" placeholder="Kata sandi">
        <div style="display:flex;gap:10px;">
          <button onclick="login()">Login</button>
          <button onclick="register()">Daftar</button>
        </div>
      `;
    }

    function login() {
      const email = document.getElementById('email').value.trim();
      const pass = document.getElementById('pass').value.trim();
      const admin = admins.find(a => a.email === email && a.password === pass);
      if (admin) { currentUser = admin; saveData(); renderMain(); return; }

      const user = users.find(u => u.email === email && u.password === pass);
      if (!user) return alert("Akun tidak ditemukan!");
      currentUser = user; saveData(); renderMain();
    }

    function register() {
      const email = document.getElementById('email').value.trim();
      const pass = document.getElementById('pass').value.trim();
      if (users.find(u => u.email === email)) return alert("Email sudah terdaftar!");
      users.push({ email, password: pass, role: 'customer' });
      alert("Pendaftaran berhasil!");
      saveData();
      showLogin();
    }

    function logout() {
      currentUser = null;
      saveData();
      location.reload();
    }

    function renderMain() {
      const app = document.getElementById("app");
      if (!currentUser) return showLogin();
      if (currentUser.role === 'customer') showCustomer();
      if (currentUser.role === 'admin') showAdmin();
      if (currentUser.role === 'owner') showOwner();
    }

    function showCustomer() {
      const list = orders.filter(o => o.email === currentUser.email);
      document.getElementById("app").innerHTML = `
        <h3>Halo, ${currentUser.email}</h3>
        <button onclick="logout()">Logout</button>
        <hr>
        <h3>Buat Pesanan</h3>
        <select id="jenis">
          <option>Antar Jemput</option>
          <option>Ambil di Tempat</option>
          <option>Self Service</option>
        </select>
        <input id="berat" type="number" placeholder="Berat (kg)">
        <select id="bayar">
          <option>Transfer Bank</option>
          <option>GoPay</option>
          <option>OVO</option>
          <option>Bayar di Tempat</option>
        </select>
        <button onclick="buatPesanan()">Kirim Pesanan</button>
        <hr>
        <h3>Pesanan Saya</h3>
        ${list.length === 0 ? "<p>Belum ada pesanan.</p>" : `
          <table>
            <tr><th>ID</th><th>Layanan</th><th>Berat</th><th>Status</th><th>Total</th></tr>
            ${list.map(o => `
              <tr>
                <td>${o.id}</td>
                <td>${o.jenis}</td>
                <td>${o.berat} kg</td>
                <td>${o.status}</td>
                <td>${rupiah(o.harga)}</td>
              </tr>`).join('')}
          </table>`}
      `;
    }

    function buatPesanan() {
      const j = document.getElementById('jenis').value;
      const b = parseFloat(document.getElementById('berat').value) || 0;
      const p = document.getElementById('bayar').value;
      if (b <= 0) return alert("Berat tidak valid!");
      const harga = 7000 * b;
      const id = 'ORD' + Date.now();
      orders.push({ id, email: currentUser.email, jenis: j, berat: b, pembayaran: p, harga, status: "Proses" });
      alert("Pesanan berhasil!");
      saveData();
      showCustomer();
    }

    function showAdmin() {
      document.getElementById("app").innerHTML = `
        <h3>Dashboard Admin</h3>
        <button onclick="logout()">Logout</button>
        ${orders.length === 0 ? "<p>Belum ada pesanan.</p>" : `
        <table>
          <tr><th>ID</th><th>Pelanggan</th><th>Layanan</th><th>Berat</th><th>Status</th><th>Total</th></tr>
          ${orders.map(o => `
            <tr>
              <td>${o.id}</td>
              <td>${o.email}</td>
              <td>${o.jenis}</td>
              <td>${o.berat} kg</td>
              <td>
                <select onchange="updateStatus('${o.id}', this.value)">
                  <option ${o.status==='Proses'?'selected':''}>Proses</option>
                  <option ${o.status==='Selesai'?'selected':''}>Selesai</option>
                  <option ${o.status==='Diambil'?'selected':''}>Diambil</option>
                </select>
              </td>
              <td>${rupiah(o.harga)}</td>
            </tr>`).join('')}
        </table>`}
      `;
    }

    function updateStatus(id, st) {
      const o = orders.find(x => x.id === id);
      if (o) o.status = st;
      saveData();
    }

    function showOwner() {
      const total = orders.reduce((a,b)=>a+b.harga,0);
      document.getElementById("app").innerHTML = `
        <h3>Dashboard Owner</h3>
        <button onclick="logout()">Logout</button>
        <h4>Total Pendapatan: ${rupiah(total)}</h4>
        <hr>
        <h4>Semua Pesanan</h4>
        <table>
          <tr><th>ID</th><th>Pelanggan</th><th>Layanan</th><th>Berat</th><th>Total</th><th>Status</th></tr>
          ${orders.map(o => `
            <tr>
              <td>${o.id}</td>
              <td>${o.email}</td>
              <td>${o.jenis}</td>
              <td>${o.berat} kg</td>
              <td>${rupiah(o.harga)}</td>
              <td>${o.status}</td>
            </tr>`).join('')}
        </table>
      `;
    }

    if (currentUser) renderMain();
  </script>
</body>
</html>
