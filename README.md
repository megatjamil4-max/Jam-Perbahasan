<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#104522">
    <title>Sistem Jam Perbahasan | 4B Negeri Perak</title>
    
    <!-- Memuatkan Tailwind CSS untuk reka bentuk responsif dan moden -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Fon Inter dari Google Fonts untuk kejelasan tipografi -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        perak: {
                            green: '#176333',
                            dark: '#104522',
                            light: '#eaf5eb',
                            gold: '#e6c542',
                            goldDark: '#c9a626',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Gaya khusus untuk animasi dan paparan skrin penuh (Mod Projektor) */
        body {
            background-color: #f4f7f2;
            color: #1e2923;
            overflow-x: hidden;
        }

        /* Jalur warna korporat di bahagian bawah pengepala */
        .corporate-stripe {
            height: 5px;
            background: linear-gradient(90deg, #e8a42d 0%, #df403c 25%, #2877bc 50%, #258b46 75%, #e8a42d 100%);
        }

        /* Tipografi jam digital supaya nombor tidak bergerak-gerak semasa mengira */
        .tabular-timer {
            font-variant-numeric: tabular-nums;
            line-height: 1.05;
        }

        /* Animasi kelipan apabila masa tamat */
        @keyframes pulseAlarm {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.45; transform: scale(0.99); }
        }

        .timer-expired {
            color: #ff6b6b !important;
            animation: pulseAlarm 0.9s infinite ease-in-out;
        }

        .timer-warning {
            color: #ffd45d !important;
        }

/* MOD PROJEKTOR - PAPARAN SKRIN BESAR */

body.projector-mode {
    background: #073b20;
    overflow: hidden;
}

body.projector-mode .management-section,
body.projector-mode footer {
    display: none !important;
}

body.projector-mode header {
    padding: 0;
}

body.projector-mode header .max-w-5xl {
    padding-top: 10px;
    padding-bottom: 10px;
}

body.projector-mode header .logo-img {
    width: 55px;
    height: 55px;
    margin-bottom: 5px;
}

body.projector-mode header h1 {
    font-size: clamp(1.2rem, 2.5vw, 2rem);
}

body.projector-mode header h2 {
    font-size: clamp(0.9rem, 1.6vw, 1.3rem);
}


body.projector-mode header .logo-img {
    width: 90px !important;
    height: 90px !important;
    margin-bottom: 12px !important;
    border-radius: 50%;
    object-fit: contain;
    background: white;
    padding: 5px;
    border: 3px solid #e6c542;
    box-shadow: 0 5px 20px rgba(0,0,0,0.3);
}

body.projector-mode main {
    width: 100%;
    max-width: none;
    margin: 0 auto;
    padding: 15px 3%;
}

body.projector-mode .timer-card {
    width: 100%;
    min-height: calc(100vh - 115px);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: clamp(15px, 3vw, 40px);
    border-radius: 22px;
}

body.projector-mode #currentName {
    font-size: clamp(2rem, 4vw, 4rem);
    margin-bottom: 8px;
}

body.projector-mode #currentPosition {
    font-size: clamp(1rem, 2vw, 1.8rem);
}

body.projector-mode #timerDisplay {
    width: 100%;
    white-space: nowrap;
    overflow: visible;
    font-size: clamp(4rem, 15vw, 12rem);
    line-height: 1;
    letter-spacing: -0.04em;
    margin: 25px auto;
    text-align: center;
}

body.projector-mode #progressBar {
    max-width: 85%;
}

body.projector-mode .timer-card button {
    font-size: clamp(0.85rem, 1.3vw, 1.2rem);
}

body.projector-mode #exitProjectorBtn {
    position: fixed;
    top: 12px;
    right: 12px;
    z-index: 100;
}

    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- =================================================================== -->
    <!-- PENGEPALA UTAMA (HEADER & LOGO 4B NEGERI PERAK)                      -->
    <!-- =================================================================== -->
    <header class="bg-gradient-to-br from-perak-dark via-[#1e7a3f] to-perak-dark text-white text-center shadow-lg relative">
        <div class="max-w-5xl mx-auto px-4 py-6 transition-all duration-300">
            <!-- Logo dengan fallback ikon SVG sekiranya fail imej tiada -->
            <div class="flex justify-center mb-3">
                <img 
                    src="logo-4b-perak.png.JPG" 
                    alt="Logo Gerakan Belia 4B Malaysia Negeri Perak" 
                    class="logo-img w-28 h-28 sm:w-32 sm:h-32 object-contain bg-white rounded-full p-1.5 shadow-xl border-2 border-perak-gold transition-all"
                    onerror="this.style.display='none'; document.getElementById('fallbackLogo').classList.remove('hidden');"
                >
                <!-- Ikon SVG gantian rasmi jika gambar tidak ditemui -->
                <div id="fallbackLogo" class="hidden logo-img w-24 h-24 sm:w-28 sm:h-28 bg-white rounded-full flex items-center justify-center shadow-xl border-2 border-perak-gold text-perak-dark font-black text-2xl tracking-tighter">
                    4B PERAK
                </div>
            </div>

            <h1 class="text-xl sm:text-3xl font-black tracking-wide uppercase">
                Persidangan Rakan Demokrasi
            </h1>
            <h2 class="text-sm sm:text-xl font-bold text-perak-gold mt-1 uppercase tracking-wider">
                Gerakan Belia 4B Negeri Perak
            </h2>
            <p class="text-[11px] sm:text-xs text-emerald-100/80 tracking-[0.25em] mt-2 font-semibold uppercase">
                Sistem Pengurusan Masa Perbahasan Digital
            </p>
        </div>
        <div class="corporate-stripe"></div>
    </header>

    <!-- Butang Keluar Mod Projektor (Terapung di penjuru atas kanan) -->
    
<!-- KAWALAN MOD PROJEKTOR -->

<div id="projectorControls"
     class="hidden fixed top-4 right-4 z-50 flex flex-col gap-3">

    <button
        onclick="nextSpeaker()"
        class="bg-emerald-500 hover:bg-emerald-400 text-white font-black text-sm md:text-lg px-5 py-4 rounded-xl shadow-2xl border-2 border-white">
        PEMBAHAS SETERUSNYA →
    </button>

    <button
        onclick="toggleProjector()"
        class="bg-rose-600 hover:bg-rose-500 text-white font-black text-sm px-5 py-3 rounded-xl shadow-2xl border border-white">
        ✕ KELUAR MOD PROJEKTOR
    </button>

</div>

    <!-- =================================================================== -->
    <!-- KANDUNGAN UTAMA                                                     -->
    <!-- =================================================================== -->
    <main class="flex-grow w-full max-w-6xl mx-auto px-4 sm:px-6 my-6 sm:my-8">

        <!-- =============================================================== -->
        <!-- PAPARAN JAM UTAMA (TIMER DISPLAY PANEL)                         -->
        <!-- =============================================================== -->
        <section class="timer-card bg-gradient-to-br from-perak-dark via-[#195e32] to-[#217840] text-white border-[3px] border-perak-gold rounded-2xl p-6 sm:p-10 text-center shadow-2xl relative overflow-hidden">
            
            <!-- Lencana Status Semasa -->
            <div class="flex flex-col sm:flex-row items-center justify-between gap-2 mb-4">
                <span class="text-perak-gold text-xs sm:text-sm font-extrabold tracking-[0.2em] uppercase">
                    Pembahas Sedang Berucap
                </span>
                <span id="statusBadge" class="inline-flex items-center gap-2 bg-slate-600/90 text-white px-4 py-1.5 rounded-full text-xs font-bold tracking-wider uppercase shadow">
                    <span id="statusDot" class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                    <span id="statusText">BELUM BERMULA</span>
                </span>
            </div>

            <!-- Maklumat Pembahas Aktif -->
            <div class="my-3">
                <h3 id="currentName" class="text-2xl sm:text-4xl md:text-5xl font-black tracking-tight break-words">
                    BELUM ADA PEMBAHAS
                </h3>
                <p id="currentPosition" class="text-emerald-100/90 text-sm sm:text-lg font-medium mt-1.5">
                    Sila pilih atau daftar pembahas daripada senarai di bawah
                </p>
            </div>

            <!-- Paparan Angka Jam Utama -->
            <div id="timerDisplay" class="tabular-timer text-7xl sm:text-9xl md:text-[10.5rem] font-black tracking-tight my-4 sm:my-6 select-none drop-shadow-md">
                05:00
            </div>

            <!-- Bar Kemajuan Visual (Progress Bar) -->
            <div class="w-full max-w-2xl mx-auto bg-black/30 h-3 rounded-full overflow-hidden mb-6 border border-white/10">
                <div id="progressBar" class="bg-emerald-400 h-full transition-all duration-300 ease-linear" style="width: 100%;"></div>
            </div>

            <!-- Kotak Amaran Loceng Tamat Masa -->
            <div id="alarmBox" class="hidden bg-red-700/95 border-2 border-white rounded-xl p-5 my-4 max-w-lg mx-auto shadow-2xl animate-bounce">
                <div class="text-lg sm:text-xl font-black tracking-wide flex items-center justify-center gap-2">
                    <span>⚠️ MASA PERBAHASAN TELAH TAMAT!</span>
                </div>
                <p class="text-sm text-red-100 mt-1 mb-4">Sila tamatkan ucapan pembahas sekarang.</p>
                <button 
                    onclick="stopAlarm()" 
                    class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-black px-6 py-2.5 rounded-lg shadow-lg transition transform active:scale-95 cursor-pointer"
                >
                    🔕 HENTIKAN LOCENG
                </button>
            </div>

            <!-- Butang Kawalan Jam -->
            <div class="flex flex-wrap justify-center gap-2.5 sm:gap-3.5 mt-4">
                <button id="btnStart" onclick="startTimer()" class="flex-1 sm:flex-none min-w-[120px] bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg transition transform active:scale-95 cursor-pointer">
                    ▶ MULA
                </button>
                <button id="btnPause" onclick="pauseTimer()" class="flex-1 sm:flex-none min-w-[120px] bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-extrabold py-3.5 px-6 rounded-xl shadow-lg transition transform active:scale-95 cursor-pointer">
                    ⏸ JEDA
                </button>
                <button id="btnResume" onclick="resumeTimer()" class="flex-1 sm:flex-none min-w-[120px] bg-sky-600 hover:bg-sky-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg transition transform active:scale-95 cursor-pointer">
                    ▶ SAMBUNG
                </button>
                <button id="btnReset" onclick="resetTimer()" class="flex-1 sm:flex-none min-w-[120px] bg-rose-600 hover:bg-rose-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg transition transform active:scale-95 cursor-pointer">
                    ↻ RESET
                </button>
            </div>

            <!-- Petunjuk Pintasan Papan Kekunci -->
            <div class="hidden md:block text-[11px] text-emerald-200/70 mt-5">
                Pintasan Papan Kekunci: <kbd class="bg-black/30 px-1.5 py-0.5 rounded">Space</kbd> Mula/Jeda &bull; <kbd class="bg-black/30 px-1.5 py-0.5 rounded">R</kbd> Reset &bull; <kbd class="bg-black/30 px-1.5 py-0.5 rounded">F</kbd> Mod Projektor
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- KAD RINGKASAN STATISTIK PEMBAHAS                                -->
        <!-- =============================================================== -->
        <section class="management-section grid grid-cols-3 gap-3 sm:gap-5 my-6">
            <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm">
                <strong id="totalSpeakers" class="block text-2xl sm:text-4xl font-black text-perak-green">0</strong>
                <span class="text-[11px] sm:text-xs font-bold text-slate-500 tracking-wider uppercase mt-1 block">Jumlah Pembahas</span>
            </div>
            <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm">
                <strong id="completedSpeakers" class="block text-2xl sm:text-4xl font-black text-emerald-600">0</strong>
                <span class="text-[11px] sm:text-xs font-bold text-slate-500 tracking-wider uppercase mt-1 block">Selesai Berucap</span>
            </div>
            <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm">
                <strong id="waitingSpeakers" class="block text-2xl sm:text-4xl font-black text-amber-600">0</strong>
                <span class="text-[11px] sm:text-xs font-bold text-slate-500 tracking-wider uppercase mt-1 block">Menunggu Giliran</span>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- BORANG PENGURUSAN & PENDAFTARAN PEMBAHAS                        -->
        <!-- =============================================================== -->
        <section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 mb-6 shadow-sm">
            <div class="mb-5">
                <h3 class="text-lg font-extrabold text-perak-green uppercase tracking-wide">
                    Pengurusan Pembahas
                </h3>
                <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                    Daftar nama pembahas baharu dan tetapkan peruntukan masa perbahasan.
                </p>
            </div>

            <form id="speakerForm" class="space-y-4">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                    <div class="md:col-span-5">
                        <label for="speakerName" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">
                            Nama Penuh Pembahas <span class="text-red-500">*</span>
                        </label>
                        <input 
                            id="speakerName" 
                            type="text" 
                            placeholder="Contoh: Ahmad bin Abdullah" 
                            required 
                            maxlength="100"
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-perak-green focus:border-transparent transition"
                        >
                    </div>

                    <div class="md:col-span-5">
                        <label for="speakerPosition" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">
                            Jawatan / Kawasan / Perwakilan
                        </label>
                        <input 
                            id="speakerPosition" 
                            type="text" 
                            placeholder="Contoh: Wakil Kawasan Tambun" 
                            maxlength="100"
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-perak-green focus:border-transparent transition"
                        >
                    </div>

                    <div class="md:col-span-2">
                        <label for="speakerTime" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">
                            Masa (Minit) <span class="text-red-500">*</span>
                        </label>
                        <input 
                            id="speakerTime" 
                            type="number" 
                            min="1" 
                            max="180" 
                            value="5" 
                            required
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-bold text-center focus:outline-none focus:ring-2 focus:ring-perak-green focus:border-transparent transition"
                        >
                    </div>
                </div>

                <div class="flex flex-wrap gap-3 pt-2">
                    <button 
                        id="submitBtn" 
                        type="submit" 
                        class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-extrabold text-sm px-6 py-3 rounded-xl shadow transition transform active:scale-95 cursor-pointer"
                    >
                        + TAMBAH PEMBAHAS
                    </button>
                    <button 
                        id="cancelEditBtn" 
                        type="button" 
                        onclick="cancelEdit()" 
                        class="hidden bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-sm px-5 py-3 rounded-xl transition cursor-pointer"
                    >
                        BATAL KEMASKINI
                    </button>
                </div>
            </form>
        </section>

        <!-- =============================================================== -->
        <!-- SENARAI GILIRAN PEMBAHAS                                        -->
        <!-- =============================================================== -->
        <section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 mb-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
                <div>
                    <h3 class="text-lg font-extrabold text-perak-green uppercase tracking-wide">
                        Senarai Giliran Pembahas
                    </h3>
                    <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                        Klik butang <strong>PILIH</strong> pada nama pembahas untuk memaparkan masa di skrin utama.
                    </p>
                </div>

                <!-- Bar Alat Pantas -->
                <div class="flex flex-wrap gap-2">
                    <button onclick="nextSpeaker()" class="bg-perak-green hover:bg-perak-dark text-white font-bold text-xs px-4 py-2.5 rounded-xl shadow transition cursor-pointer">
                        PEMBAHAS SETERUSNYA →
                    </button>
                    <button onclick="testAlarm()" class="bg-amber-500 hover:bg-amber-600 text-white font-bold text-xs px-4 py-2.5 rounded-xl shadow transition cursor-pointer">
                        🔔 UJI LOCENG
                    </button>
                    <button onclick="toggleProjector()" class="bg-sky-700 hover:bg-sky-800 text-white font-bold text-xs px-4 py-2.5 rounded-xl shadow transition cursor-pointer">
                        ⛶ MOD PROJEKTOR
                    </button>
                </div>
            </div>

            <!-- Bekas Senarai Pembahas -->
            <div id="speakerList" class="divide-y divide-slate-200 border border-slate-200 rounded-xl overflow-hidden">
                <div class="p-8 text-center text-slate-400 text-sm">
                    Belum ada pembahas didaftarkan dalam senarai.
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- TETAPAN SISTEM & DATA                                           -->
        <!-- =============================================================== -->
        <section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 shadow-sm">
            <h3 class="text-lg font-extrabold text-perak-green uppercase tracking-wide mb-4">
                Tetapan Sistem
            </h3>

            <div class="flex flex-col sm:flex-row sm:items-end gap-4 max-w-xl">
                <div class="flex-grow">
                    <label for="defaultTime" class="block text-xs font-bold text-slate-700 uppercase mb-1.5">
                        Masa Lalai Pembahas (Minit)
                    </label>
                    <input 
                        id="defaultTime" 
                        type="number" 
                        min="1" 
                        max="180" 
                        value="5"
                        class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-bold focus:outline-none focus:ring-2 focus:ring-perak-green"
                    >
                </div>

                <div class="flex flex-wrap gap-2.5">
                    <button onclick="saveDefaultTime()" class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-extrabold text-xs sm:text-sm px-5 py-3 rounded-xl shadow transition cursor-pointer">
                        SIMPAN TETAPAN
                    </button>
                    <button onclick="confirmClearAll()" class="bg-rose-600 hover:bg-rose-700 text-white font-extrabold text-xs sm:text-sm px-5 py-3 rounded-xl shadow transition cursor-pointer">
                        PADAM SEMUA DATA
                    </button>
                </div>
            </div>

            <p class="text-xs text-slate-400 mt-4">
                * Semua senarai pembahas dan tetapan masa disimpan secara automatik dalam pelayar web ini.
            </p>
        </section>

    </main>

    <!-- =================================================================== -->
    <!-- PENGAKHIR (FOOTER)                                                  -->
    <!-- =================================================================== -->
    <footer class="text-center py-6 px-4 text-slate-500 text-xs leading-relaxed border-t border-slate-200 bg-white/60">
        <strong class="text-perak-green">SISTEM JAM PERBAHASAN DIGITAL</strong><br>
        PERSIDANGAN RAKAN DEMOKRASI &bull; GERAKAN BELIA 4B MALAYSIA NEGERI PERAK
    </footer>

    <!-- =================================================================== -->
    <!-- MODAL NOTIFIKASI & PENGESAHAN (MENGGANTIKAN ALERT/CONFIRM)          -->
    <!-- =================================================================== -->
    <div id="customModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border-t-4 border-perak-green transform transition-all">
            <h4 id="modalTitle" class="text-lg font-black text-slate-800 mb-2">Makluman Sistem</h4>
            <p id="modalMessage" class="text-sm text-slate-600 mb-6 leading-relaxed"></p>
            <div id="modalActions" class="flex justify-end gap-3">
                <button id="modalCancelBtn" class="hidden bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-sm px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Batal
                </button>
                <button id="modalConfirmBtn" class="bg-perak-green hover:bg-perak-dark text-white font-bold text-sm px-5 py-2.5 rounded-xl shadow transition cursor-pointer">
                    Baik, Faham
                </button>
            </div>
        </div>
    </div>

    <!-- =================================================================== -->
    <!-- LOGIK JAVASCRIPT SISTEM                                             -->
    <!-- =================================================================== -->
    <script>
        // =================================================================
        // PEMBOLEH UBAH KEADAAN (STATE VARIABLES)
        // =================================================================
        let speakers = [];
        let currentIndex = -1;
        let defaultMinutes = 5;
        let totalAllocatedSeconds = 300;
        let remaining = 300;
        let state = "idle"; // 'idle', 'running', 'paused', 'finished'
        let deadline = null;
        let timerInterval = null;
        let editingIndex = -1;

        // Pemboleh ubah Audio Web API
        let audioContext = null;
        let alarmActive = false;
        let alarmTimeout = null;
        let alarmNodes = [];

        // =================================================================
        // SISTEM MODAL NOTIFIKASI & PENGESAHAN (TANPA ALERT/CONFIRM)
        // =================================================================
        function showNotice(message, title = "Makluman Sistem") {
            const modal = document.getElementById("customModal");
            document.getElementById("modalTitle").textContent = title;
            document.getElementById("modalMessage").textContent = message;
            
            const cancelBtn = document.getElementById("modalCancelBtn");
            const confirmBtn = document.getElementById("modalConfirmBtn");
            
            cancelBtn.classList.add("hidden");
            confirmBtn.textContent = "Baik, Faham";
            confirmBtn.className = "bg-perak-green hover:bg-perak-dark text-white font-bold text-sm px-5 py-2.5 rounded-xl shadow transition cursor-pointer";
            
            confirmBtn.onclick = () => {
                modal.classList.add("hidden");
            };
            
            modal.classList.remove("hidden");
        }

        function showConfirm(message, onConfirm, title = "Pengesahan Tindakan", isDanger = true) {
            const modal = document.getElementById("customModal");
            document.getElementById("modalTitle").textContent = title;
            document.getElementById("modalMessage").textContent = message;
            
            const cancelBtn = document.getElementById("modalCancelBtn");
            const confirmBtn = document.getElementById("modalConfirmBtn");
            
            cancelBtn.classList.remove("hidden");
            confirmBtn.textContent = "Ya, Teruskan";
            confirmBtn.className = isDanger 
                ? "bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm px-5 py-2.5 rounded-xl shadow transition cursor-pointer"
                : "bg-perak-green hover:bg-perak-dark text-white font-bold text-sm px-5 py-2.5 rounded-xl shadow transition cursor-pointer";
            
            cancelBtn.onclick = () => {
                modal.classList.add("hidden");
            };
            
            confirmBtn.onclick = () => {
                modal.classList.add("hidden");
                if (typeof onConfirm === "function") onConfirm();
            };
            
            modal.classList.remove("hidden");
        }

        // =================================================================
        // PENYIMPANAN & PEMUATAN DATA (LOCALSTORAGE)
        // =================================================================
        function saveData() {
            try {
                localStorage.setItem("4BPerakSpeakers", JSON.stringify(speakers));
                localStorage.setItem("4BPerakDefault", String(defaultMinutes));
            } catch (error) {
                console.error("Gagal menyimpan data ke pelayar:", error);
            }
        }

        function loadData() {
            try {
                const saved = JSON.parse(localStorage.getItem("4BPerakSpeakers") || "[]");
                speakers = Array.isArray(saved) ? saved.filter(s => 
                    s && typeof s.name === "string" && 
                    Number.isFinite(Number(s.minutes)) && 
                    Number(s.minutes) >= 1 && Number(s.minutes) <= 180
                ).map(s => ({
                    name: s.name,
                    position: s.position || "",
                    minutes: Number(s.minutes),
                    completed: Boolean(s.completed)
                })) : [];
            } catch (error) {
                speakers = [];
            }

            const savedDefault = Number(localStorage.getItem("4BPerakDefault"));
            defaultMinutes = (Number.isInteger(savedDefault) && savedDefault >= 1 && savedDefault <= 180) ? savedDefault : 5;
            totalAllocatedSeconds = defaultMinutes * 60;
            remaining = totalAllocatedSeconds;

            document.getElementById("defaultTime").value = defaultMinutes;
            document.getElementById("speakerTime").value = defaultMinutes;
            renderList();
        }

        // =================================================================
        // PEMFORMATAN MASA & KEMASKINI PAPARAN JAM
        // =================================================================
        function formatTime(seconds) {
            const safeSeconds = Math.max(0, Math.ceil(seconds));
            const mins = Math.floor(safeSeconds / 60);
            const secs = safeSeconds % 60;
            return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
        }

        function updateTimerDisplay() {
            const timerEl = document.getElementById("timerDisplay");
            const statusBadge = document.getElementById("statusBadge");
            const statusDot = document.getElementById("statusDot");
            const statusText = document.getElementById("statusText");
            const progressBar = document.getElementById("progressBar");

            timerEl.textContent = formatTime(remaining);
            timerEl.classList.remove("timer-warning", "timer-expired");

            // Kemaskini warna amaran pada angka jam & bar kemajuan
            const percentage = totalAllocatedSeconds > 0 ? Math.max(0, Math.min(100, (remaining / totalAllocatedSeconds) * 100)) : 0;
            progressBar.style.width = `${percentage}%`;

            if (remaining <= 0) {
                timerEl.classList.add("timer-expired");
                progressBar.className = "bg-rose-500 h-full transition-all duration-300";
            } else if (remaining <= 30) {
                timerEl.classList.add("timer-warning");
                progressBar.className = "bg-amber-400 h-full transition-all duration-300";
            } else {
                progressBar.className = "bg-emerald-400 h-full transition-all duration-300";
            }

            // Kemaskini Lencana Status
            const statusConfig = {
                idle: { text: "BELUM BERMULA", badge: "bg-slate-600/90", dot: "bg-slate-300" },
                running: { text: "SEDANG BERBAHAS", badge: "bg-emerald-600", dot: "bg-emerald-200 animate-ping" },
                paused: { text: "DIJEDA SEMENTARA", badge: "bg-amber-600", dot: "bg-amber-200" },
                finished: { text: "MASA TAMAT", badge: "bg-rose-600", dot: "bg-white animate-ping" }
            };

            const currentStatus = statusConfig[state];
            statusText.textContent = currentStatus.text;
            statusBadge.className = `inline-flex items-center gap-2 text-white px-4 py-1.5 rounded-full text-xs font-bold tracking-wider uppercase shadow ${currentStatus.badge}`;
            statusDot.className = `w-2.5 h-2.5 rounded-full ${currentStatus.dot}`;
        }

        function displayCurrentSpeaker() {
            const speaker = speakers[currentIndex];
            const nameEl = document.getElementById("currentName");
            const posEl = document.getElementById("currentPosition");

            if (!speaker) {
                nameEl.textContent = "BELUM ADA PEMBAHAS";
                posEl.textContent = "Sila pilih atau daftar pembahas daripada senarai di bawah";
                totalAllocatedSeconds = defaultMinutes * 60;
                remaining = totalAllocatedSeconds;
                updateTimerDisplay();
                return;
            }

            nameEl.textContent = speaker.name;
            posEl.textContent = speaker.position || "Wakil Perwakilan";
            updateTimerDisplay();
        }

        // =================================================================
        // SISTEM AUDIO & LOCENG DIGITAL (WEB AUDIO API)
        // =================================================================
        async function prepareAudio() {
            try {
                const AudioClass = window.AudioContext || window.webkitAudioContext;
                if (!AudioClass) {
                    showNotice("Pelayar web ini tidak menyokong penjanaan audio loceng.", "Amaran Audio");
                    return false;
                }
                if (!audioContext) {
                    audioContext = new AudioClass();
                }
                if (audioContext.state === "suspended") {
                    await audioContext.resume();
                }
                return audioContext.state === "running";
            } catch (error) {
                return false;
            }
        }

        function playBell() {
            if (!audioContext || audioContext.state !== "running") return;

            const now = audioContext.currentTime;
            // Nada loceng dewan persidangan yang jelas (A5 - D6)
            const frequencies = [880, 1174.66, 880, 1174.66];

            frequencies.forEach((freq, idx) => {
                const osc = audioContext.createOscillator();
                const gain = audioContext.createGain();

                osc.type = "triangle";
                osc.frequency.value = freq;

                osc.connect(gain);
                gain.connect(audioContext.destination);

                const startTime = now + idx * 0.32;
                gain.gain.setValueAtTime(0, startTime);
                gain.gain.linearRampToValueAtTime(0.5, startTime + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.001, startTime + 0.30);

                osc.start(startTime);
                osc.stop(startTime + 0.32);
                alarmNodes.push(osc);
            });
        }

        async function testAlarm() {
            const ready = await prepareAudio();
            if (!ready) {
                showNotice("Sila klik di mana-mana bahagian skrin dahulu untuk membenarkan bunyi audio.", "Audio Disekat");
                return;
            }
            stopAlarm();
            alarmActive = true;
            playBell();
            alarmTimeout = setTimeout(() => {
                stopAlarm();
            }, 2200);
        }

        async function startAlarm() {
            stopAlarm();
            alarmActive = true;
            document.getElementById("alarmBox").classList.remove("hidden");

            const ready = await prepareAudio();
            if (!ready || !alarmActive) return;

            function repeatBell() {
                if (!alarmActive) return;
                playBell();
                alarmTimeout = setTimeout(repeatBell, 1800);
            }
            repeatBell();
        }

        function stopAlarm() {
            alarmActive = false;
            clearTimeout(alarmTimeout);
            alarmNodes.forEach(node => {
                try { node.stop(); } catch (e) {}
            });
            alarmNodes = [];
            document.getElementById("alarmBox").classList.add("hidden");
        }

        // =================================================================
        // KAWALAN PEMASA (MULA, JEDA, SAMBUNG, RESET)
        // =================================================================
        async function startTimer() {
            if (currentIndex < 0) {
                showNotice("Sila pilih seorang pembahas daripada senarai giliran terlebih dahulu.", "Tiada Pembahas Dipilih");
                return;
            }
            if (state === "running") return;
            if (state === "finished") {
                showNotice("Masa untuk pembahas ini telah tamat. Sila tekan RESET atau pilih pembahas seterusnya.", "Sesi Tamat");
                return;
            }
            if (remaining <= 0) {
                finishTimer();
                return;
            }

            await prepareAudio();
            state = "running";
            deadline = Date.now() + remaining * 1000;
            updateTimerDisplay();

            clearInterval(timerInterval);
            timerInterval = setInterval(tick, 100);
        }

        function tick() {
            if (state !== "running") return;
            remaining = Math.max(0, Math.ceil((deadline - Date.now()) / 1000));
            updateTimerDisplay();

            if (remaining <= 0) {
                finishTimer();
            }
        }

        function finishTimer() {
            clearInterval(timerInterval);
            timerInterval = null;
            remaining = 0;
            state = "finished";

            if (speakers[currentIndex]) {
                speakers[currentIndex].completed = true;
            }

            saveData();
            renderList();
            updateTimerDisplay();
            startAlarm();
        }

        function pauseTimer() {
            if (state !== "running") return;
            remaining = Math.max(0, Math.ceil((deadline - Date.now()) / 1000));
            clearInterval(timerInterval);
            timerInterval = null;
            state = "paused";
            updateTimerDisplay();
        }

        async function resumeTimer() {
            if (state !== "paused") return;
            await startTimer();
        }

        function resetTimer() {
            clearInterval(timerInterval);
            timerInterval = null;
            stopAlarm();

            const speaker = speakers[currentIndex];
            if (speaker) {
                speaker.completed = false;
                totalAllocatedSeconds = speaker.minutes * 60;
                remaining = totalAllocatedSeconds;
            } else {
                totalAllocatedSeconds = defaultMinutes * 60;
                remaining = totalAllocatedSeconds;
            }

            deadline = null;
            state = "idle";
            saveData();
            renderList();
            updateTimerDisplay();
        }

        // =================================================================
        // PENGURUSAN SENARAI PEMBAHAS (TAMBAH, EDIT, PADAM, PILIH)
        // =================================================================
        document.getElementById("speakerForm").addEventListener("submit", function(e) {
            e.preventDefault();

            const name = document.getElementById("speakerName").value.trim();
            const position = document.getElementById("speakerPosition").value.trim();
            const minutes = Number(document.getElementById("speakerTime").value);

            if (!name) {
                showNotice("Sila masukkan nama penuh pembahas.", "Maklumat Tidak Lengkap");
                return;
            }
            if (!Number.isInteger(minutes) || minutes < 1 || minutes > 180) {
                showNotice("Tempoh masa mestilah nombor bulat antara 1 hingga 180 minit.", "Masa Tidak Sah");
                return;
            }

            if (editingIndex >= 0) {
                if (editingIndex === currentIndex && (state === "running" || state === "paused")) {
                    showNotice("Sila tekan RESET pada jam sebelum mengemaskini maklumat pembahas yang sedang berucap.", "Sesi Sedang Aktif");
                    return;
                }

                const existing = speakers[editingIndex];
                speakers[editingIndex] = {
                    name,
                    position,
                    minutes,
                    completed: existing.completed
                };

                if (editingIndex === currentIndex && state !== "finished") {
                    totalAllocatedSeconds = minutes * 60;
                    remaining = totalAllocatedSeconds;
                    displayCurrentSpeaker();
                }

                editingIndex = -1;
            } else {
                speakers.push({
                    name,
                    position,
                    minutes,
                    completed: false
                });

                // Pilih secara automatik jika ini pembahas pertama didaftarkan
                if (speakers.length === 1 && currentIndex === -1) {
                    selectSpeaker(0, true);
                }
            }

            saveData();
            renderList();
            resetForm();
        });

        function resetForm() {
            document.getElementById("speakerForm").reset();
            document.getElementById("speakerTime").value = defaultMinutes;
            document.getElementById("submitBtn").textContent = "+ TAMBAH PEMBAHAS";
            document.getElementById("cancelEditBtn").classList.add("hidden");
        }

        function cancelEdit() {
            editingIndex = -1;
            resetForm();
        }

        function editSpeaker(index) {
            if (index === currentIndex && (state === "running" || state === "paused")) {
                showNotice("Sila RESET jam terlebih dahulu sebelum mengedit pembahas aktif.", "Tidak Dibenarkan");
                return;
            }

            editingIndex = index;
            const speaker = speakers[index];
            document.getElementById("speakerName").value = speaker.name;
            document.getElementById("speakerPosition").value = speaker.position;
            document.getElementById("speakerTime").value = speaker.minutes;

            document.getElementById("submitBtn").textContent = "✓ SIMPAN PERUBAHAN";
            document.getElementById("cancelEditBtn").classList.remove("hidden");
            document.getElementById("speakerForm").scrollIntoView({ behavior: "smooth" });
        }

        function deleteSpeaker(index) {
            if (index === currentIndex && (state === "running" || state === "paused")) {
                showNotice("Sila RESET jam terlebih dahulu sebelum memadam pembahas aktif.", "Tidak Dibenarkan");
                return;
            }

            const speakerName = speakers[index]?.name || "pembahas ini";
            showConfirm(`Adakah anda pasti mahu memadam "${speakerName}" daripada senarai?`, () => {
                if (index === currentIndex) {
                    clearInterval(timerInterval);
                    timerInterval = null;
                    stopAlarm();
                    speakers.splice(index, 1);
                    currentIndex = -1;
                    totalAllocatedSeconds = defaultMinutes * 60;
                    remaining = totalAllocatedSeconds;
                    state = "idle";
                    deadline = null;
                    displayCurrentSpeaker();
                } else {
                    speakers.splice(index, 1);
                    if (index < currentIndex) currentIndex--;
                }

                if (editingIndex === index) {
                    editingIndex = -1;
                    resetForm();
                } else if (editingIndex > index) {
                    editingIndex--;
                }

                saveData();
                renderList();
            }, "Padam Pembahas");
        }

        function selectSpeaker(index, silent = false) {
            if (!silent && (state === "running" || state === "paused")) {
                showNotice("Sila tekan RESET sebelum menukar kepada pembahas lain.", "Jam Sedang Berjalan");
                return;
            }

            stopAlarm();
            clearInterval(timerInterval);
            timerInterval = null;

            currentIndex = index;
            totalAllocatedSeconds = speakers[index].minutes * 60;
            remaining = totalAllocatedSeconds;
            deadline = null;
            state = "idle";

            displayCurrentSpeaker();
            renderList();
        }

        function nextSpeaker() {
            if (state === "running" || state === "paused") {
                showNotice("Sila RESET atau tamatkan ucapan pembahas semasa terlebih dahulu.", "Sesi Sedang Aktif");
                return;
            }

            if (speakers.length === 0) {
                showNotice("Tiada pembahas dalam senarai. Sila daftar pembahas dahulu.", "Senarai Kosong");
                return;
            }

            stopAlarm();
            clearInterval(timerInterval);
            timerInterval = null;

            let nextIdx = -1;
            for (let i = currentIndex + 1; i < speakers.length; i++) {
                if (!speakers[i].completed) {
                    nextIdx = i;
                    break;
                }
            }
            if (nextIdx === -1) {
                for (let i = 0; i <= currentIndex; i++) {
                    if (!speakers[i].completed) {
                        nextIdx = i;
                        break;
                    }
                }
            }

            if (nextIdx === -1) {
                showNotice("Semua pembahas dalam senarai telah selesai berucap.", "Sesi Selesai");
                return;
            }

            selectSpeaker(nextIdx, true);
        }

        function renderList() {
            const listEl = document.getElementById("speakerList");
            listEl.innerHTML = "";

            if (speakers.length === 0) {
                listEl.innerHTML = `
                    <div class="p-8 text-center text-slate-400 text-sm">
                        Belum ada pembahas didaftarkan dalam senarai.
                    </div>
                `;
            } else {
                speakers.forEach((speaker, index) => {
                    const isCurrent = index === currentIndex;
                    const row = document.createElement("div");
                    row.className = `flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-4 transition ${
                        isCurrent ? "bg-perak-light border-l-4 border-l-perak-gold" : "bg-white hover:bg-slate-50"
                    }`;

                    // Lencana status selesai/menunggu
                    const badgeHtml = speaker.completed
                        ? `<span class="inline-block bg-emerald-100 text-emerald-800 text-[10px] font-extrabold px-2 py-0.5 rounded-full uppercase">Selesai</span>`
                        : `<span class="inline-block bg-amber-100 text-amber-800 text-[10px] font-extrabold px-2 py-0.5 rounded-full uppercase">Menunggu</span>`;

                    row.innerHTML = `
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-2 flex-wrap">
                                <span class="font-extrabold text-perak-dark text-sm sm:text-base break-words">
                                    ${index + 1}. ${escapeHtml(speaker.name)}
                                </span>
                                ${badgeHtml}
                            </div>
                            <p class="text-xs text-slate-500 mt-1">
                                ${escapeHtml(speaker.position || "Wakil Perwakilan")} &bull; 
                                <strong class="text-slate-700">${speaker.minutes} Minit</strong>
                            </p>
                        </div>
                        <div class="flex items-center gap-2 shrink-0">
                            <button type="button" onclick="selectSpeaker(${index})" class="${
                                isCurrent ? "bg-perak-dark text-perak-gold" : "bg-perak-green hover:bg-perak-dark text-white"
                            } font-bold text-xs px-3.5 py-2 rounded-lg shadow-xs transition cursor-pointer">
                                ${isCurrent ? "✓ DIPILIH" : "PILIH"}
                            </button>
                            <button type="button" onclick="editSpeaker(${index})" class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-bold text-xs px-3 py-2 rounded-lg transition cursor-pointer">
                                EDIT
                            </button>
                            <button type="button" onclick="deleteSpeaker(${index})" class="bg-rose-100 hover:bg-rose-600 text-rose-700 hover:text-white font-bold text-xs px-3 py-2 rounded-lg transition cursor-pointer">
                                PADAM
                            </button>
                        </div>
                    `;
                    listEl.appendChild(row);
                });
            }

            // Kemaskini statistik ringkasan
            document.getElementById("totalSpeakers").textContent = speakers.length;
            document.getElementById("completedSpeakers").textContent = speakers.filter(s => s.completed).length;
            document.getElementById("waitingSpeakers").textContent = speakers.filter(s => !s.completed).length;
        }

        // Fungsi keselamatan XSS untuk teks input pengguna
        function escapeHtml(text) {
            const div = document.createElement("div");
            div.textContent = text;
            return div.innerHTML;
        }

        // =================================================================
        // TETAPAN SISTEM & MOD PROJEKTOR
        // =================================================================
        function saveDefaultTime() {
            const val = Number(document.getElementById("defaultTime").value);
            if (!Number.isInteger(val) || val < 1 || val > 180) {
                showNotice("Sila masukkan masa lalai antara 1 hingga 180 minit.", "Input Tidak Sah");
                return;
            }

            defaultMinutes = val;
            document.getElementById("speakerTime").value = defaultMinutes;

            if (currentIndex === -1) {
                totalAllocatedSeconds = defaultMinutes * 60;
                remaining = totalAllocatedSeconds;
                updateTimerDisplay();
            }

            saveData();
            showNotice(`Masa lalai pembahas berjaya ditetapkan kepada ${defaultMinutes} minit.`, "Tetapan Disimpan");
        }

        function confirmClearAll() {
            if (speakers.length === 0) {
                showNotice("Tiada data pembahas untuk dipadam.", "Senarai Kosong");
                return;
            }
            showConfirm("AMARAN: Semua rekod nama pembahas akan dipadamkan secara kekal. Adakah anda pasti?", () => {
                clearInterval(timerInterval);
                timerInterval = null;
                stopAlarm();

                speakers = [];
                currentIndex = -1;
                editingIndex = -1;
                totalAllocatedSeconds = defaultMinutes * 60;
                remaining = totalAllocatedSeconds;
                state = "idle";
                deadline = null;

                saveData();
                resetForm();
                displayCurrentSpeaker();
                renderList();
            }, "Padam Semua Data");
        }

        
async function toggleProjector() {
    const entering = !document.body.classList.contains("projector-mode");
    const controls = document.getElementById("projectorControls");

    if (entering) {
        document.body.classList.add("projector-mode");
        controls.classList.remove("hidden");

        try {
            if (!document.fullscreenElement) {
                await document.documentElement.requestFullscreen();
            }
        } catch (e) {
            console.log("Fullscreen tidak disokong");
        }

    } else {
        document.body.classList.remove("projector-mode");
        controls.classList.add("hidden");

        if (document.fullscreenElement) {
            try {
                await document.exitFullscreen();
            } catch (e) {}
        }
    }
}

        // Segerakkan mod projektor jika pengguna menekan kekunci ESC
        document.addEventListener("fullscreenchange", () => {
            if (!document.fullscreenElement) {
                document.body.classList.remove("projector-mode");
                document.getElementById("exitProjectorBtn").classList.add("hidden");
            }
        });

        // Pintasan papan kekunci untuk pengendali jam (kecuali semasa menaip dalam input)
        document.addEventListener("keydown", (e) => {
            if (["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)) return;
            if (!document.getElementById("customModal").classList.contains("hidden")) return;

            if (e.code === "Space") {
                e.preventDefault();
                if (state === "running") pauseTimer();
                else if (state === "paused") resumeTimer();
                else startTimer();
            } else if (e.key.toLowerCase() === "r") {
                resetTimer();
            } else if (e.key.toLowerCase() === "f") {
                toggleProjector();
            }
        });

        // =================================================================
        // INISIALISASI AWAL SISTEM
        // =================================================================
        loadData();
        displayCurrentSpeaker();
        updateTimerDisplay();
    </script>
</body>
</html>