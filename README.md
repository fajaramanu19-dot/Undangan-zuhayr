<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Undangan Khitanan - Muhammad Zuhayr Kamil</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg: #f4f6f3;
      --card: #ffffff;
      --text: #222925;
      --muted: #5d6861;
      --accent: #2f6650;
      --accent-dark: #214b3a;
      --border: #dfe6e1;
      --wa: #1f8a4c;
      --wa-dark: #166a39;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Plus Jakarta Sans", sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }

    body.locked {
      overflow: hidden;
    }

    h1, h2, h3, .serif {
      font-family: "Cormorant Garamond", serif;
      font-weight: 700;
      line-height: 1.2;
    }

    /* Layar Cover */
    .cover {
      position: fixed;
      inset: 0;
      background: linear-gradient(160deg, #1b382c 0%, #2f6650 100%);
      color: #f8fbf9;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      z-index: 1000;
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .cover.hide {
      opacity: 0;
      transform: translateY(-20px);
      pointer-events: none;
    }

    .cover-label {
      font-size: 0.85rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      opacity: 0.85;
      margin-bottom: 14px;
    }

    .cover h1 {
      font-size: clamp(2.2rem, 7vw, 3.4rem);
      margin-bottom: 10px;
    }

    .cover-date {
      font-size: 0.95rem;
      opacity: 0.92;
      margin-bottom: 28px;
    }

    .guest-box {
      border-top: 1px solid rgba(255, 255, 255, 0.25);
      border-bottom: 1px solid rgba(255, 255, 255, 0.25);
      padding: 14px 28px;
      margin-bottom: 28px;
      min-width: 240px;
    }

    .guest-box small {
      display: block;
      font-size: 0.78rem;
      opacity: 0.8;
      margin-bottom: 4px;
    }

    .guest-box strong {
      font-size: 1.05rem;
      font-weight: 600;
    }

    /* Konten Utama */
    .container {
      max-width: 560px;
      margin: 0 auto;
      padding: 28px 16px 64px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px 22px;
      margin-bottom: 18px;
      text-align: center;
      box-shadow: 0 8px 24px rgba(34, 41, 37, 0.04);
    }

    .eyebrow {
      font-size: 0.76rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 8px;
    }

    .card h2 {
      font-size: 2rem;
      margin-bottom: 12px;
      color: var(--text);
    }

    .muted {
      color: var(--muted);
      font-size: 0.94rem;
    }

    .divider {
      width: 48px;
      height: 1px;
      background: var(--border);
      margin: 18px auto;
    }

    /* Countdown */
    .countdown {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-top: 20px;
    }

    .time-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 6px;
    }

    .time-box .num {
      font-size: 1.35rem;
      font-weight: 600;
      color: var(--accent-dark);
      display: block;
      line-height: 1.1;
    }

    .time-box .lbl {
      font-size: 0.7rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    /* Detail Acara */
    .event-detail {
      margin: 14px 0;
    }

    .event-detail strong {
      display: block;
      font-size: 1.05rem;
      margin-bottom: 2px;
    }

    /* Tombol */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: 100%;
      padding: 12px 20px;
      border-radius: 10px;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: background-color 0.2s ease, transform 0.1s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--accent-dark);
    }

    .btn-cover {
      width: auto;
      padding: 12px 28px;
      background: #f8fbf9;
      color: #1b382c;
    }

    .btn-outline {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-outline:hover {
      background: var(--bg);
    }

    .btn-wa {
      background: var(--wa);
      color: #fff;
    }

    .btn-wa:hover {
      background: var(--wa-dark);
    }

    .btn-group {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 18px;
    }

    /* Form RSVP */
    form {
      text-align: left;
      margin-top: 16px;
    }

    .field {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 6px;
    }

    input, select, textarea {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: inherit;
      font-size: 0.94rem;
      color: var(--text);
      background: #fff;
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid rgba(47, 102, 80, 0.25);
      border-color: var(--accent);
    }

    textarea {
      resize: vertical;
      min-height: 76px;
    }

    /* Amplop Digital */
    .bank-box {
      background: var(--bg);
      border: 1px dashed var(--accent);
      border-radius: 10px;
      padding: 14px;
      margin-top: 14px;
    }

    .bank-number {
      font-size: 1.15rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      margin: 4px 0;
    }

    footer {
      text-align: center;
      font-size: 0.82rem;
      color: var(--muted);
      margin-top: 12px;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: #222925;
      color: #fff;
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 0.86rem;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 2000;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body class="locked">

  <!-- Layar Cover -->
  <section class="cover" id="cover">
    <p class="cover-label" id="coverEventType">Walimatul Khitan</p>
    <h1 id="coverTitle">Muhammad Zuhayr Kamil</h1>
    <p class="cover-date" id="coverDate">Jumat, 25 Desember 2026</p>

    <div class="guest-box">
      <small>Kepada Yth. Bapak/Ibu/Saudara/i:</small>
      <strong id="guestName">Tamu Undangan</strong>
    </div>

    <button class="btn btn-cover" id="openBtn" type="button">Buka Undangan</button>
  </section>

  <!-- Konten Utama -->
  <main class="container">
    <!-- Pembuka -->
    <section class="card">
      <p class="eyebrow">Assalamu’alaikum Wr. Wb.</p>
      <h2 id="mainTitle">Khitanan Muhammad Zuhayr Kamil</h2>
      <p class="muted">
        Dengan memohon rahmat dan ridho Allah SWT, kami bermaksud menyelenggarakan tasyakuran khitanan putra kami. Kehadiran serta doa restu Bapak/Ibu/Saudara/i merupakan kebahagiaan bagi keluarga kami.
      </p>

      <div class="countdown" id="countdown">
        <div class="time-box"><span class="num" id="cdDays">00</span><span class="lbl">Hari</span></div>
        <div class="time-box"><span class="num" id="cdHours">00</span><span class="lbl">Jam</span></div>
        <div class="time-box"><span class="num" id="cdMins">00</span><span class="lbl">Menit</span></div>
        <div class="time-box"><span class="num" id="cdSecs">00</span><span class="lbl">Detik</span></div>
      </div>
    </section>

    <!-- Waktu & Lokasi -->
    <section class="card">
      <p class="eyebrow">Waktu &amp; Tempat</p>
      <h2>Detail Acara</h2>

      <div class="event-detail">
        <strong id="eventDateText">Jumat, 25 Desember 2026</strong>
        <span class="muted" id="eventTimeText">Pukul 09.00 WIB – Selesai</span>
      </div>

      <div class="divider"></div>

      <div class="event-detail">
        <strong id="venueName">Kediaman Keluarga</strong>
        <span class="muted" id="venueAddress">Jl. Salak Putih 7</span>
      </div>

      <div class="btn-group">
        <a id="mapsBtn" class="btn btn-primary" href="#" target="_blank" rel="noopener">
          Buka Google Maps
        </a>
        <a id="calendarBtn" class="btn btn-outline" href="#" target="_blank" rel="noopener">
          Simpan ke Google Calendar
        </a>
      </div>
    </section>

    <!-- Form RSVP WhatsApp -->
    <section class="card">
      <p class="eyebrow">Konfirmasi Kehadiran</p>
      <h2>RSVP via WhatsApp</h2>
      <p class="muted">Silakan konfirmasi kehadiran Anda melalui formulir berikut.</p>

      <form id="rsvpForm">
        <div class="field">
          <label for="rsvpName">Nama Lengkap</label>
          <input type="text" id="rsvpName" required placeholder="Masukkan nama Anda" />
        </div>

        <div class="field">
          <label for="rsvpStatus">Status Kehadiran</label>
          <select id="rsvpStatus" required>
            <option value="Hadir">InsyaAllah Hadir</option>
            <option value="Tidak Hadir">Mohon Maaf Belum Bisa Hadir</option>
          </select>
        </div>

        <div class="field" id="guestCountField">
          <label for="rsvpCount">Jumlah Tamu</label>
          <select id="rsvpCount">
            <option value="1 orang">1 orang</option>
            <option value="2 orang">2 orang</option>
            <option value="3 orang">3 orang</option>
            <option value="4 orang atau lebih">4 orang atau lebih</option>
          </select>
        </div>

        <div class="field">
          <label for="rsvpNote">Ucapan / Doa (Opsional)</label>
          <textarea id="rsvpNote" placeholder="Tulis doa terbaik untuk ananda Muhammad Zuhayr Kamil..."></textarea>
        </div>

        <button type="submit" class="btn btn-wa">Kirim Konfirmasi ke WhatsApp</button>
      </form>
    </section>

    <!-- Amplop Digital -->
    <section class="card" id="giftSection">
      <p class="eyebrow">Tanda Kasih</p>
      <h2>Amplop Digital</h2>
      <p class="muted">Doa restu Anda adalah anugerah terbesar bagi kami.</p>

      <div class="bank-box">
        <small class="muted" id="bankName">Bank BNI</small>
        <div class="bank-number" id="bankNumber">46754465456</div>
        <small class="muted" id="bankOwner">a.n. Keluarga Muhammad Zuhayr Kamil</small>
        <div class="btn-group" style="margin-top: 12px;">
          <button type="button" class="btn btn-outline" id="copyBankBtn">Salin Nomor Rekening</button>
        </div>
      </div>
    </section>

    <footer>
      Terima kasih atas perhatian dan doa restunya.<br />
      Wassalamu’alaikum Wr. Wb.
    </footer>
  </main>

  <div class="toast" id="toast">Berhasil disalin</div>

  <script>
    const CONFIG = {
      eventType: "Walimatul Khitan",
      title: "Khitanan Muhammad Zuhayr Kamil",
      coverName: "Muhammad Zuhayr Kamil",
      dateText: "Jumat, 25 Desember 2026",
      timeText: "Pukul 09.00 WIB – Selesai",
      eventStartISO: "2026-12-25T09:00:00+07:00",
      eventEndISO: "2026-12-25T13:00:00+07:00",
      venueName: "Kediaman Keluarga",
      venueAddress: "Jl. Salak Putih 7",
      googleMapsUrl: "https://maps.app.goo.gl/66E1KSRdEGiv9GyV6",
      // Ganti dengan nomor WhatsApp penerima RSVP (format 628xxxxxxxxxx)
      whatsappNumber: "6281234567890",
      showGift: true,
      bankName: "Bank BNI",
      bankNumber: "46754465456",
      // Ganti nama pemilik rekening sesuai buku tabungan
      bankOwner: "a.n. Keluarga Muhammad Zuhayr Kamil"
    };

    document.title = CONFIG.title;
    document.getElementById("coverEventType").textContent = CONFIG.eventType;
    document.getElementById("coverTitle").textContent = CONFIG.coverName;
    document.getElementById("coverDate").textContent = CONFIG.dateText;
    document.getElementById("mainTitle").textContent = CONFIG.title;
    document.getElementById("eventDateText").textContent = CONFIG.dateText;
    document.getElementById("eventTimeText").textContent = CONFIG.timeText;
    document.getElementById("venueName").textContent = CONFIG.venueName;
    document.getElementById("venueAddress").textContent = CONFIG.venueAddress;
    document.getElementById("mapsBtn").href = CONFIG.googleMapsUrl;

    function toGCalDate(iso) {
      return new Date(iso).toISOString().replace(/[-:]/g, "").replace(/\.\d{3}/, "");
    }
    const gcalUrl = new URL("https://calendar.google.com/calendar/render");
    gcalUrl.searchParams.set("action", "TEMPLATE");
    gcalUrl.searchParams.set("text", CONFIG.title);
    gcalUrl.searchParams.set("dates", `${toGCalDate(CONFIG.eventStartISO)}/${toGCalDate(CONFIG.eventEndISO)}`);
    gcalUrl.searchParams.set("details", `Undangan ${CONFIG.title}. Lokasi: ${CONFIG.venueAddress}`);
    gcalUrl.searchParams.set("location", CONFIG.venueAddress);
    document.getElementById("calendarBtn").href = gcalUrl.toString();

    const params = new URLSearchParams(window.location.search);
    const guestParam = params.get("to");
    if (guestParam) {
      document.getElementById("guestName").textContent = guestParam;
      document.getElementById("rsvpName").value = guestParam;
    }

    document.getElementById("openBtn").addEventListener("click", () => {
      document.getElementById("cover").classList.add("hide");
      document.body.classList.remove("locked");
    });

    const targetTime = new Date(CONFIG.eventStartISO).getTime();
    function updateCountdown() {
      const diff = targetTime - Date.now();
      if (diff <= 0) {
        document.getElementById("cdDays").textContent = "00";
        document.getElementById("cdHours").textContent = "00";
        document.getElementById("cdMins").textContent = "00";
        document.getElementById("cdSecs").textContent = "00";
        return;
      }
      const d = Math.floor(diff / (1000 * 60 * 60 * 24));
      const h = Math.floor((diff / (1000 * 60 * 60)) % 24);
      const m = Math.floor((diff / (1000 * 60)) % 60);
      const s = Math.floor((diff / 1000) % 60);
      document.getElementById("cdDays").textContent = String(d).padStart(2, "0");
      document.getElementById("cdHours").textContent = String(h).padStart(2, "0");
      document.getElementById("cdMins").textContent = String(m).padStart(2, "0");
      document.getElementById("cdSecs").textContent = String(s).padStart(2, "0");
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);

    const statusEl = document.getElementById("rsvpStatus");
    const countField = document.getElementById("guestCountField");
    statusEl.addEventListener("change", () => {
      countField.style.display = statusEl.value === "Hadir" ? "block" : "none";
    });

    document.getElementById("rsvpForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("rsvpName").value.trim();
      const status = statusEl.value;
      const count = document.getElementById("rsvpCount").value;
      const note = document.getElementById("rsvpNote").value.trim();

      let message = `Halo, saya *${name}* ingin mengonfirmasi kehadiran untuk *${CONFIG.title}* (25 Desember 2026).\n\n`;
      message += `• Status: *${status}*\n`;
      if (status === "Hadir") {
        message += `• Jumlah tamu: *${count}*\n`;
      }
      if (note) {
        message += `• Ucapan/Doa: ${note}\n`;
      }

      const waUrl = `https://wa.me/${CONFIG.whatsappNumber}?text=${encodeURIComponent(message)}`;
      window.open(waUrl, "_blank", "noopener");
    });

    const giftSection = document.getElementById("giftSection");
    if (!CONFIG.showGift) {
      giftSection.style.display = "none";
    } else {
      document.getElementById("bankName").textContent = CONFIG.bankName;
      document.getElementById("bankNumber").textContent = CONFIG.bankNumber;
      document.getElementById("bankOwner").textContent = CONFIG.bankOwner;

      document.getElementById("copyBankBtn").addEventListener("click", () => {
        navigator.clipboard.writeText(CONFIG.bankNumber).then(() => {
          const toast = document.getElementById("toast");
          toast.textContent = "Nomor rekening BNI berhasil disalin";
          toast.classList.add("show");
          setTimeout(() => toast.classList.remove("show"), 2200);
        });
      });
    }
  </script>
</body>
</html>
