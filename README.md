<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#104522">

<title>Sistem Jam Perbahasan | 4B Negeri Perak</title>

<script src="https://cdn.tailwindcss.com"></script>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<script>
tailwind.config = {
    theme: {
        extend: {
            fontFamily: {
                sans: ['Inter', 'sans-serif']
            },
            colors: {
                perak: {
                    green: '#176333',
                    dark: '#104522',
                    light: '#eaf5eb',
                    gold: '#e6c542',
                    goldDark: '#c9a626'
                }
            }
        }
    }
};
</script>

<style>
* {
    box-sizing: border-box;
}

body {
    background: #f4f7f2;
    color: #1e2923;
    font-family: Inter, sans-serif;
    overflow-x: hidden;
}

.corporate-stripe {
    height: 5px;
    background: linear-gradient(
        90deg,
        #e8a42d,
        #df403c,
        #2877bc,
        #258b46,
        #e8a42d
    );
}

.tabular-timer {
    font-variant-numeric: tabular-nums;
    line-height: 1.05;
}

.timer-warning {
    color: #ffd45d !important;
}

.timer-expired {
    color: #ff6666 !important;
    animation: pulseAlarm .9s infinite;
}

@keyframes pulseAlarm {
    0%, 100% {
        opacity: 1;
        transform: scale(1);
    }
    50% {
        opacity: .5;
        transform: scale(.99);
    }
}

/* LOGO UTAMA */

.logo-img {
    width: 110px;
    height: 110px;
    object-fit: contain;
    background: white;
    border-radius: 50%;
    padding: 5px;
    border: 3px solid #e6c542;
    box-shadow: 0 5px 20px rgba(0,0,0,.2);
}

/* LOGO PROJEKTOR */

.projector-logo-container {
    display: none;
    justify-content: center;
    align-items: center;
    margin-bottom: 12px;
}

.projector-logo {
    width: clamp(100px, 12vw, 155px);
    height: clamp(100px, 12vw, 155px);
    object-fit: contain;
    background: white;
    padding: 5px;
    border: 3px solid #e6c542;
    border-radius: 50%;
    box-shadow: 0 5px 20px rgba(0,0,0,.3);
}

/* =====================================
   MOD PROJEKTOR - DESKTOP FULLSCREEN
===================================== */

html.projector-active,
body.projector-mode {
    width: 100%;
    height: 100%;
    margin: 0 !important;
    padding: 0 !important;
    overflow: hidden !important;
}

body.projector-mode {
    background: #073b20 !important;
    min-height: 100vh;
}

body.projector-mode header,
body.projector-mode footer,
body.projector-mode .management-section {
    display: none !important;
}

/* MAIN SCREEN */

body.projector-mode main {
    position: fixed !important;
    inset: 0 !important;

    width: 100vw !important;
    height: 100vh !important;
    max-width: none !important;

    margin: 0 !important;

    padding: 2vh 3vw 100px !important;

    display: flex !important;
    align-items: center !important;
    justify-content: center !important;
}

/* KAD JAM */

body.projector-mode .timer-card {
    width: 100% !important;
    max-width: none !important;

    height: 100% !important;
    min-height: 0 !important;

    padding: 2vh 4vw !important;

    border-radius: 22px !important;
    border-width: 3px !important;

    display: flex !important;
    flex-direction: column !important;

    justify-content: center !important;
    align-items: center !important;

    gap: 1vh;

    overflow-y: auto;
}

/* LOGO */

body.projector-mode .projector-logo-container {
    display: flex !important;
    margin-bottom: 1vh;
}

body.projector-mode .projector-logo {
    width: clamp(60px, 6vw, 95px);
    height: clamp(60px, 6vw, 95px);
}

/* STATUS */

body.projector-mode .timer-card > div:first-of-type {
    width: 100%;
    max-width: 1100px;
    margin-bottom: 1vh;
}

/* NAMA PEMBAHAS */

body.projector-mode #currentName {
    font-size: clamp(36px, 4.5vw, 78px) !important;
    line-height: 1.12;
    margin-bottom: 5px;
}

body.projector-mode #currentPosition {
    font-size: clamp(19px, 2vw, 32px) !important;
}

/* JAM DIGITAL */

body.projector-mode #timerDisplay {
    width: 100% !important;

    font-size: clamp(90px, 15vw, 225px) !important;

    line-height: 1 !important;
    letter-spacing: -.055em;

    white-space: nowrap;
    text-align: center;

    margin: 2vh auto !important;
}

/* PROGRESS BAR */

body.projector-mode #progressContainer {
    width: 75% !important;
    max-width: 1100px !important;
    height: 12px !important;
    margin-bottom: 1vh !important;
}

/* BUTANG JAM */

body.projector-mode .timer-controls {
    width: 100% !important;

    display: flex !important;
    justify-content: center !important;
    align-items: center !important;

    flex-wrap: wrap !important;

    gap: 12px !important;
    margin-top: 1vh !important;
}

body.projector-mode .timer-controls button {
    flex: 0 1 auto !important;

    min-width: 135px !important;

    padding: 14px 24px !important;

    font-size: clamp(13px, 1.2vw, 18px) !important;

    border-radius: 12px !important;
}

/* SEMBUNYIKAN PINTASAN */

body.projector-mode .keyboard-hints {
    display: none !important;
}

/* =====================================
   BUTANG PROJEKTOR DI BAWAH KAD
===================================== */

#projectorControls {
    display: none;

    position: fixed;

    left: 50%;
    bottom: 15px;

    top: auto;
    right: auto;

    transform: translateX(-50%);

    z-index: 9999;

    width: max-content;
    max-width: calc(100vw - 24px);

    justify-content: center;
    align-items: center;

    flex-direction: row;
    flex-wrap: wrap;

    gap: 10px;
}

#projectorControls button {
    border: 1px solid rgba(255,255,255,.8);

    box-shadow: 0 3px 10px rgba(0,0,0,.25);

    font-size: 12px;
    font-weight: 900;

    padding: 10px 17px;

    border-radius: 10px;

    white-space: nowrap;
    cursor: pointer;
}

body.projector-mode #projectorControls {
    display: flex !important;
}

/* LOCENG */

body.projector-mode #alarmBox {
    max-width: 600px;
    width: 90%;
}

/* =====================================
   DESKTOP KECIL / LAPTOP
===================================== */

@media (min-width: 641px) and (max-width: 1100px) {

    body.projector-mode main {
        padding: 2vh 2vw 90px !important;
    }

    body.projector-mode #timerDisplay {
        font-size: clamp(85px, 14vw, 155px) !important;
    }

    body.projector-mode .timer-controls button {
        min-width: 115px !important;
        padding: 12px 17px !important;
    }
}

/* =====================================
   TELEFON DAN TABLET
===================================== */

@media (max-width: 640px) {

    body.projector-mode main {
        padding: 8px 8px 78px !important;
    }

    body.projector-mode .timer-card {
        padding: 12px !important;
        border-radius: 14px !important;
        gap: 5px;
    }

    body.projector-mode .projector-logo {
        width: 55px;
        height: 55px;
    }

    body.projector-mode #currentName {
        font-size: clamp(26px, 7vw, 40px) !important;
    }

    body.projector-mode #currentPosition {
        font-size: 15px !important;
    }

    body.projector-mode #timerDisplay {
        font-size: clamp(65px, 17vw, 105px) !important;
        margin: 12px auto !important;
    }

    body.projector-mode #progressContainer {
        width: 90% !important;
        height: 7px !important;
    }

    body.projector-mode .timer-controls {
        gap: 6px !important;
    }

    body.projector-mode .timer-controls button {
        min-width: 0 !important;
        flex: 1 1 40% !important;
        padding: 10px 6px !important;
        font-size: 11px !important;
    }

    #projectorControls {
        bottom: 8px;
        gap: 6px;
    }

    #projectorControls button {
        font-size: 9px;
        padding: 8px 10px;
    }
}

/* SKRIN RENDAH */

@media (max-height: 600px) {

    body.projector-mode main {
        padding-top: 5px !important;
        padding-bottom: 75px !important;
    }

    body.projector-mode .timer-card {
        padding: 5px 20px !important;
        gap: 0;
    }

    body.projector-mode .projector-logo-container {
        margin-bottom: 2px;
    }

    body.projector-mode .projector-logo {
        width: 45px;
        height: 45px;
    }

    body.projector-mode #timerDisplay {
        font-size: clamp(70px, 13vw, 140px) !important;
        margin: 8px auto !important;
    }

    body.projector-mode #currentName {
        font-size: clamp(25px, 3vw, 45px) !important;
    }

    body.projector-mode .timer-controls button {
        padding: 8px 15px !important;
    }

    #projectorControls {
        bottom: 5px;
    }
}
/* POPUP TAMAT MASA - NAIK TANPA GANGGU SUSUNAN */

body.projector-mode .timer-card {
    position: relative !important;
}

body.projector-mode #alarmBox {
    position: absolute !important;
    top: 65% !important;
    left: 50% !important;
    transform: translate(-50%, -50%) !important;
    margin: 0 !important;
    width: min(90%, 600px) !important;
    z-index: 100 !important;
    box-shadow: 0 15px 40px rgba(0,0,0,.35);
}

</style>
</head>

<body class="min-h-screen flex flex-col">

<!-- HEADER -->

<header class="bg-gradient-to-br from-perak-dark via-[#1e7a3f] to-perak-dark text-white text-center shadow-lg">

    <div class="max-w-5xl mx-auto px-4 py-6">

        <div class="flex justify-center mb-3">

            <img
                src="./logo-4b-perak.png.JPG"
                alt="Logo 4B Negeri Perak"
                class="logo-img"
                onerror="this.style.display='none'; document.getElementById('fallbackLogo').classList.remove('hidden');"
            >

            <div id="fallbackLogo"
                class="hidden w-28 h-28 rounded-full bg-white text-perak-dark border-4 border-perak-gold flex items-center justify-center font-black text-xl">
                4B PERAK
            </div>

        </div>

        <h1 class="text-xl sm:text-3xl font-black uppercase tracking-wide">
            Persidangan Rakan Demokrasi
        </h1>

        <h2 class="text-sm sm:text-xl font-bold text-perak-gold mt-1 uppercase tracking-wider">
            Gerakan Belia 4B Negeri Perak
        </h2>

        <p class="text-xs text-emerald-100 mt-2 tracking-widest uppercase">
            Sistem Pengurusan Masa Perbahasan Digital
        </p>

    </div>

    <div class="corporate-stripe"></div>

</header>


<!-- KAWALAN MOD PROJEKTOR -->

<div id="projectorControls">

    <button
        onclick="nextSpeaker()"
        class="bg-emerald-500 hover:bg-emerald-400 text-white">

        PEMBAHAS SETERUSNYA →

    </button>

    <button
        onclick="exitProjector()"
        class="bg-rose-600 hover:bg-rose-500 text-white">

        ✕ KELUAR MOD PROJEKTOR

    </button>

</div>


<!-- KANDUNGAN UTAMA -->

<main class="flex-grow w-full max-w-6xl mx-auto px-4 sm:px-6 my-6 sm:my-8">

<!-- PAPARAN JAM -->

<section class="timer-card bg-gradient-to-br from-perak-dark via-[#195e32] to-[#217840] text-white border-[3px] border-perak-gold rounded-2xl p-6 sm:p-10 text-center shadow-2xl relative overflow-hidden">

    <!-- LOGO PROJEKTOR -->

    <div class="projector-logo-container">

        <img
            src="./logo-4b-perak.png.JPG"
            alt="Logo Gerakan Belia 4B Negeri Perak"
            class="projector-logo"
            onerror="this.style.display='none';"
        >

    </div>

    <!-- STATUS -->

    <div class="flex flex-col sm:flex-row items-center justify-between gap-2 mb-4 w-full">

        <span class="text-perak-gold text-xs sm:text-sm font-extrabold tracking-widest uppercase">
            Pembahas Sedang Berucap
        </span>

        <span id="statusBadge"
            class="inline-flex items-center gap-2 bg-slate-600 text-white px-4 py-1.5 rounded-full text-xs font-bold uppercase">

            <span id="statusDot" class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>

            <span id="statusText">BELUM BERMULA</span>

        </span>

    </div>

    <!-- NAMA PEMBAHAS -->

    <div class="my-3">

        <h3 id="currentName"
            class="text-2xl sm:text-4xl md:text-5xl font-black tracking-tight break-words">

            BELUM ADA PEMBAHAS

        </h3>

        <p id="currentPosition"
            class="text-emerald-100 text-sm sm:text-lg font-medium mt-2">

            Sila pilih pembahas daripada senarai

        </p>

    </div>

    <!-- JAM DIGITAL -->

    <div id="timerDisplay"
        class="tabular-timer text-7xl sm:text-9xl md:text-[10.5rem] font-black my-5 select-none">

        05:00

    </div>

    <!-- PROGRESS BAR -->

    <div id="progressContainer"
        class="w-full max-w-2xl mx-auto bg-black/30 h-3 rounded-full overflow-hidden mb-6 border border-white/10">

        <div id="progressBar"
            class="bg-emerald-400 h-full transition-all duration-300"
            style="width:100%">
        </div>

    </div>

    <!-- AMARAN MASA TAMAT -->

    <div id="alarmBox"
        class="hidden bg-red-700 border-2 border-white rounded-xl p-5 my-4 max-w-lg mx-auto shadow-2xl">

        <div class="text-lg sm:text-xl font-black">
            ⚠️ MASA PERBAHASAN TELAH TAMAT!
        </div>

        <p class="text-sm text-red-100 mt-2 mb-4">
            Sila tamatkan ucapan pembahas sekarang.
        </p>

        <button
            onclick="stopAlarm()"
            class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-black px-6 py-3 rounded-lg">

            🔕 HENTIKAN LOCENG

        </button>

    </div>

    <!-- KAWALAN JAM -->

    <div class="timer-controls flex flex-wrap justify-center gap-2.5 sm:gap-3.5 mt-4 w-full">

        <button id="btnStart"
            onclick="startTimer()"
            class="flex-1 sm:flex-none min-w-[120px] bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg">
            ▶ MULA
        </button>

        <button id="btnPause"
            onclick="pauseTimer()"
            class="flex-1 sm:flex-none min-w-[120px] bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-extrabold py-3.5 px-6 rounded-xl shadow-lg">
            ⏸ JEDA
        </button>

        <button id="btnResume"
            onclick="resumeTimer()"
            class="flex-1 sm:flex-none min-w-[120px] bg-sky-600 hover:bg-sky-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg">
            ▶ SAMBUNG
        </button>

        <button id="btnReset"
            onclick="resetTimer()"
            class="flex-1 sm:flex-none min-w-[120px] bg-rose-600 hover:bg-rose-500 text-white font-extrabold py-3.5 px-6 rounded-xl shadow-lg">
            ↻ RESET
        </button>

    </div>

    <!-- PINTASAN -->

    <div class="keyboard-hints hidden md:block text-[11px] text-emerald-200/70 mt-5">

        Pintasan: SPACE = MULA/JEDA |
        R = RESET |
        F = MOD PROJEKTOR |
        N = PEMBAHAS SETERUSNYA

    </div>

</section>


<!-- STATISTIK -->

<section class="management-section grid grid-cols-3 gap-3 sm:gap-5 my-6">

    <div class="bg-white border rounded-xl p-4 text-center shadow-sm">

        <strong id="totalSpeakers"
            class="block text-2xl sm:text-4xl font-black text-perak-green">0</strong>

        <span class="text-xs font-bold text-slate-500 uppercase">
            Jumlah Pembahas
        </span>

    </div>

    <div class="bg-white border rounded-xl p-4 text-center shadow-sm">

        <strong id="completedSpeakers"
            class="block text-2xl sm:text-4xl font-black text-emerald-600">0</strong>

        <span class="text-xs font-bold text-slate-500 uppercase">
            Selesai Berucap
        </span>

    </div>

    <div class="bg-white border rounded-xl p-4 text-center shadow-sm">

        <strong id="waitingSpeakers"
            class="block text-2xl sm:text-4xl font-black text-amber-600">0</strong>

        <span class="text-xs font-bold text-slate-500 uppercase">
            Menunggu Giliran
        </span>

    </div>

</section>


<!-- PENGURUSAN PEMBAHAS -->

<section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 mb-6 shadow-sm">

    <h3 class="text-lg font-extrabold text-perak-green uppercase mb-1">
        Pengurusan Pembahas
    </h3>

    <p class="text-sm text-slate-500 mb-5">
        Daftar nama pembahas dan tetapkan masa perbahasan.
    </p>

    <form id="speakerForm" class="space-y-4">

        <div class="grid grid-cols-1 md:grid-cols-12 gap-4">

            <div class="md:col-span-5">

                <label class="block text-xs font-bold mb-2 uppercase">
                    Nama Penuh Pembahas *
                </label>

                <input
                    id="speakerName"
                    type="text"
                    maxlength="100"
                    required
                    placeholder="Contoh: Ahmad bin Abdullah"
                    class="w-full px-3.5 py-3 border rounded-xl text-sm focus:ring-2 focus:ring-green-600 outline-none">

            </div>

            <div class="md:col-span-5">

                <label class="block text-xs font-bold mb-2 uppercase">
                    Jawatan / Kawasan / Perwakilan
                </label>

                <input
                    id="speakerPosition"
                    type="text"
                    maxlength="100"
                    placeholder="Contoh: Wakil Kawasan Parit"
                    class="w-full px-3.5 py-3 border rounded-xl text-sm focus:ring-2 focus:ring-green-600 outline-none">

            </div>

            <div class="md:col-span-2">

                <label class="block text-xs font-bold mb-2 uppercase">
                    Masa (Minit) *
                </label>

                <input
                    id="speakerTime"
                    type="number"
                    min="1"
                    max="180"
                    value="5"
                    required
                    class="w-full px-3.5 py-3 border rounded-xl text-sm font-bold text-center">

            </div>

        </div>

        <div class="flex flex-wrap gap-3">

            <button
                id="submitBtn"
                type="submit"
                class="bg-perak-gold hover:bg-perak-goldDark text-perak-dark font-extrabold text-sm px-6 py-3 rounded-xl">

                + TAMBAH PEMBAHAS

            </button>

            <button
                id="cancelEditBtn"
                type="button"
                onclick="cancelEdit()"
                class="hidden bg-slate-200 text-slate-700 font-bold text-sm px-5 py-3 rounded-xl">

                BATAL KEMASKINI

            </button>

        </div>

    </form>

</section>


<!-- SENARAI GILIRAN -->

<section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 mb-6 shadow-sm">

    <div class="flex flex-col sm:flex-row justify-between gap-3 mb-5">

        <div>

            <h3 class="text-lg font-extrabold text-perak-green uppercase">
                Senarai Giliran Pembahas
            </h3>

            <p class="text-sm text-slate-500">
                Pilih pembahas untuk memulakan sesi perbahasan.
            </p>

        </div>

        <div class="flex flex-wrap gap-2">

            <button
                onclick="nextSpeaker()"
                class="bg-perak-green text-white font-bold text-xs px-4 py-3 rounded-xl">
                PEMBAHAS SETERUSNYA →
            </button>

            <button
                onclick="testAlarm()"
                class="bg-amber-500 text-white font-bold text-xs px-4 py-3 rounded-xl">
                🔔 UJI LOCENG
            </button>

            <button
                onclick="toggleProjector()"
                class="bg-sky-700 text-white font-bold text-xs px-4 py-3 rounded-xl">
                ⛶ MOD PROJEKTOR
            </button>

        </div>

    </div>

    <div id="speakerList"
        class="divide-y divide-slate-200 border rounded-xl overflow-hidden">

        <div class="p-8 text-center text-slate-400 text-sm">
            Belum ada pembahas didaftarkan.
        </div>

    </div>

</section>


<!-- TETAPAN SISTEM -->

<section class="management-section bg-white border border-slate-200 border-t-4 border-t-perak-green rounded-2xl p-5 sm:p-7 shadow-sm">

    <h3 class="text-lg font-extrabold text-perak-green uppercase mb-4">
        Tetapan Sistem
    </h3>

    <div class="flex flex-col sm:flex-row gap-4 max-w-xl">

        <div class="flex-grow">

            <label class="block text-xs font-bold uppercase mb-2">
                Masa Lalai Pembahas (Minit)
            </label>

            <input
                id="defaultTime"
                type="number"
                min="1"
                max="180"
                value="5"
                class="w-full px-3.5 py-3 border rounded-xl text-sm font-bold">

        </div>

        <div class="flex flex-wrap gap-2 items-end">

            <button
                onclick="saveDefaultTime()"
                class="bg-perak-gold text-perak-dark font-extrabold text-xs px-5 py-3 rounded-xl">
                SIMPAN TETAPAN
            </button>

            <button
                onclick="confirmClearAll()"
                class="bg-rose-600 text-white font-extrabold text-xs px-5 py-3 rounded-xl">
                PADAM SEMUA DATA
            </button>

        </div>

    </div>

    <p class="text-xs text-slate-400 mt-4">
        Semua data disimpan secara automatik dalam pelayar web ini.
    </p>

</section>

</main>


<!-- FOOTER -->

<footer class="text-center py-6 px-4 text-slate-500 text-xs border-t bg-white">

    <strong class="text-perak-green">
        SISTEM JAM PERBAHASAN DIGITAL
    </strong>

    <br>
    PERSIDANGAN RAKAN DEMOKRASI

    <br>
    GERAKAN BELIA 4B MALAYSIA NEGERI PERAK

</footer>


<!-- MODAL -->

<div id="customModal"
    class="hidden fixed inset-0 z-[10000] bg-black/60 flex items-center justify-center p-4">

    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl">

        <h4 id="modalTitle"
            class="text-lg font-black text-slate-800 mb-2">
            Makluman Sistem
        </h4>

        <p id="modalMessage"
            class="text-sm text-slate-600 mb-6 leading-relaxed">
        </p>

        <div class="flex justify-end gap-3">

            <button id="modalCancelBtn"
                class="hidden bg-slate-200 text-slate-700 font-bold text-sm px-4 py-2.5 rounded-xl">
                Batal
            </button>

            <button id="modalConfirmBtn"
                class="bg-perak-green text-white font-bold text-sm px-5 py-2.5 rounded-xl">
                Baik, Faham
            </button>

        </div>

    </div>

</div>


<!-- =========================================
     JAVASCRIPT
========================================= -->

<script>

// STATE

let speakers = [];
let currentIndex = -1;

let defaultMinutes = 5;
let totalAllocatedSeconds = 300;
let remaining = 300;

let state = "idle";
let deadline = null;
let timerInterval = null;

let editingIndex = -1;

let audioContext = null;
let alarmActive = false;
let alarmTimeout = null;
let alarmNodes = [];


// MODAL

function showNotice(message, title = "Makluman Sistem") {

    const modal = document.getElementById("customModal");

    document.getElementById("modalTitle").textContent = title;
    document.getElementById("modalMessage").textContent = message;

    const cancel = document.getElementById("modalCancelBtn");
    const confirm = document.getElementById("modalConfirmBtn");

    cancel.classList.add("hidden");

    confirm.textContent = "Baik, Faham";
    confirm.onclick = () => modal.classList.add("hidden");

    modal.classList.remove("hidden");
}


function showConfirm(message, callback, title = "Pengesahan") {

    const modal = document.getElementById("customModal");

    document.getElementById("modalTitle").textContent = title;
    document.getElementById("modalMessage").textContent = message;

    const cancel = document.getElementById("modalCancelBtn");
    const confirm = document.getElementById("modalConfirmBtn");

    cancel.classList.remove("hidden");

    confirm.textContent = "Ya, Teruskan";

    cancel.onclick = () => modal.classList.add("hidden");

    confirm.onclick = () => {

        modal.classList.add("hidden");

        if (typeof callback === "function") callback();

    };

    modal.classList.remove("hidden");
}


// SIMPAN DATA

function saveData() {

    try {

        localStorage.setItem(
            "4BPerakSpeakers",
            JSON.stringify(speakers)
        );

        localStorage.setItem(
            "4BPerakDefault",
            String(defaultMinutes)
        );

    } catch(error) {

        console.error("Gagal menyimpan data:", error);

    }
}


function loadData() {

    try {

        const saved = JSON.parse(
            localStorage.getItem("4BPerakSpeakers") || "[]"
        );

        speakers = Array.isArray(saved)
            ? saved.filter(s =>
                s &&
                typeof s.name === "string" &&
                Number.isFinite(Number(s.minutes)) &&
                Number(s.minutes) >= 1 &&
                Number(s.minutes) <= 180
            ).map(s => ({
                name: s.name,
                position: s.position || "",
                minutes: Number(s.minutes),
                completed: Boolean(s.completed)
            }))
            : [];

    } catch(error) {

        speakers = [];

    }

    const savedDefault = Number(
        localStorage.getItem("4BPerakDefault")
    );

    defaultMinutes =
        Number.isInteger(savedDefault) &&
        savedDefault >= 1 &&
        savedDefault <= 180
            ? savedDefault
            : 5;

    totalAllocatedSeconds = defaultMinutes * 60;
    remaining = totalAllocatedSeconds;

    document.getElementById("defaultTime").value = defaultMinutes;
    document.getElementById("speakerTime").value = defaultMinutes;

    renderList();

}


// FORMAT MASA

function formatTime(seconds) {

    const safe = Math.max(0, Math.ceil(seconds));

    const mins = Math.floor(safe / 60);
    const secs = safe % 60;

    return (
        String(mins).padStart(2, "0") +
        ":" +
        String(secs).padStart(2, "0")
    );

}


// KEMASKINI PAPARAN JAM

function updateTimerDisplay() {

    const timer = document.getElementById("timerDisplay");
    const badge = document.getElementById("statusBadge");
    const dot = document.getElementById("statusDot");
    const status = document.getElementById("statusText");
    const bar = document.getElementById("progressBar");

    timer.textContent = formatTime(remaining);

    timer.classList.remove(
        "timer-warning",
        "timer-expired"
    );

    const percentage = totalAllocatedSeconds > 0
        ? Math.max(0, Math.min(
            100,
            (remaining / totalAllocatedSeconds) * 100
        ))
        : 0;

    bar.style.width = percentage + "%";

    if (remaining <= 0) {

        timer.classList.add("timer-expired");
        bar.className = "bg-rose-500 h-full transition-all";

    } else if (remaining <= 30) {

        timer.classList.add("timer-warning");
        bar.className = "bg-amber-400 h-full transition-all";

    } else {

        bar.className = "bg-emerald-400 h-full transition-all";

    }

    const configs = {

        idle: {
            text: "BELUM BERMULA",
            badge: "bg-slate-600",
            dot: "bg-slate-300"
        },

        running: {
            text: "SEDANG BERBAHAS",
            badge: "bg-emerald-600",
            dot: "bg-emerald-200 animate-ping"
        },

        paused: {
            text: "DIJEDA SEMENTARA",
            badge: "bg-amber-600",
            dot: "bg-amber-200"
        },

        finished: {
            text: "MASA TAMAT",
            badge: "bg-rose-600",
            dot: "bg-white animate-ping"
        }

    };

    const config = configs[state];

    status.textContent = config.text;

    badge.className =
        "inline-flex items-center gap-2 text-white px-4 py-1.5 rounded-full text-xs font-bold uppercase shadow " +
        config.badge;

    dot.className =
        "w-2.5 h-2.5 rounded-full " + config.dot;

}


// PEMBAHAS AKTIF

function displayCurrentSpeaker() {

    const speaker = speakers[currentIndex];

    const name = document.getElementById("currentName");
    const position = document.getElementById("currentPosition");

    if (!speaker) {

        name.textContent = "BELUM ADA PEMBAHAS";

        position.textContent =
            "Sila pilih pembahas daripada senarai";

        totalAllocatedSeconds = defaultMinutes * 60;
        remaining = totalAllocatedSeconds;

        updateTimerDisplay();

        return;

    }

    name.textContent = speaker.name;

    position.textContent =
        speaker.position || "Wakil Perwakilan";

    updateTimerDisplay();

}


// AUDIO

async function prepareAudio() {

    try {

        const AudioClass =
            window.AudioContext || window.webkitAudioContext;

        if (!AudioClass) return false;

        if (!audioContext) {
            audioContext = new AudioClass();
        }

        if (audioContext.state === "suspended") {
            await audioContext.resume();
        }

        return audioContext.state === "running";

    } catch(error) {

        return false;

    }

}


function playBell() {

    if (!audioContext || audioContext.state !== "running") return;

    const now = audioContext.currentTime;

    const frequencies = [880, 1174.66, 880, 1174.66];

    frequencies.forEach((frequency, index) => {

        const oscillator = audioContext.createOscillator();
        const gain = audioContext.createGain();

        oscillator.type = "triangle";
        oscillator.frequency.value = frequency;

        oscillator.connect(gain);
        gain.connect(audioContext.destination);

        const start = now + index * 0.32;

        gain.gain.setValueAtTime(0, start);

        gain.gain.linearRampToValueAtTime(
            0.5,
            start + 0.03
        );

        gain.gain.exponentialRampToValueAtTime(
            0.001,
            start + 0.30
        );

        oscillator.start(start);
        oscillator.stop(start + 0.32);

        alarmNodes.push(oscillator);

    });

}


async function testAlarm() {

    const ready = await prepareAudio();

    if (!ready) {

        showNotice(
            "Pelayar tidak membenarkan audio. Cuba klik UJI LOCENG sekali lagi.",
            "Audio Tidak Aktif"
        );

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

    document.getElementById("alarmBox")
        .classList.remove("hidden");

    const ready = await prepareAudio();

    if (!ready || !alarmActive) return;

    function repeatBell() {

        if (!alarmActive) return;

        playBell();

        alarmTimeout = setTimeout(
            repeatBell,
            1800
        );

    }

    repeatBell();

}


function stopAlarm() {

    alarmActive = false;

    clearTimeout(alarmTimeout);

    alarmNodes.forEach(node => {

        try {
            node.stop();
        } catch(error) {}

    });

    alarmNodes = [];

    document.getElementById("alarmBox")
        .classList.add("hidden");

}


// TIMER

async function startTimer() {

    if (currentIndex < 0) {

        showNotice(
            "Sila pilih pembahas terlebih dahulu.",
            "Tiada Pembahas Dipilih"
        );

        return;

    }

    if (state === "running") return;

    if (state === "finished") {

        showNotice(
            "Masa telah tamat. Sila RESET atau pilih pembahas seterusnya."
        );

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

    remaining = Math.max(
        0,
        Math.ceil((deadline - Date.now()) / 1000)
    );

    updateTimerDisplay();

    if (remaining <= 0) {
        finishTimer();
    }

}


function finishTimer() {

    if (state === "finished") return;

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

    remaining = Math.max(
        0,
        Math.ceil((deadline - Date.now()) / 1000)
    );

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


// PENDAFTARAN PEMBAHAS

document.getElementById("speakerForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    const name =
        document.getElementById("speakerName").value.trim();

    const position =
        document.getElementById("speakerPosition").value.trim();

    const minutes =
        Number(document.getElementById("speakerTime").value);

    if (!name) {

        showNotice("Sila masukkan nama pembahas.");
        return;

    }

    if (
        !Number.isInteger(minutes) ||
        minutes < 1 ||
        minutes > 180
    ) {

        showNotice("Masa mestilah antara 1 hingga 180 minit.");
        return;

    }

    if (editingIndex >= 0) {

        if (
            editingIndex === currentIndex &&
            (state === "running" || state === "paused")
        ) {

            showNotice(
                "Sila RESET jam sebelum mengemaskini pembahas aktif."
            );

            return;

        }

        const existing = speakers[editingIndex];

        speakers[editingIndex] = {
            name,
            position,
            minutes,
            completed: existing.completed
        };

        if (
            editingIndex === currentIndex &&
            state !== "finished"
        ) {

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

    document.getElementById("speakerTime").value =
        defaultMinutes;

    document.getElementById("submitBtn").textContent =
        "+ TAMBAH PEMBAHAS";

    document.getElementById("cancelEditBtn")
        .classList.add("hidden");

}


function cancelEdit() {

    editingIndex = -1;

    resetForm();

}


function editSpeaker(index) {

    if (
        index === currentIndex &&
        (state === "running" || state === "paused")
    ) {

        showNotice(
            "Sila RESET jam terlebih dahulu."
        );

        return;

    }

    editingIndex = index;

    const speaker = speakers[index];

    document.getElementById("speakerName").value =
        speaker.name;

    document.getElementById("speakerPosition").value =
        speaker.position;

    document.getElementById("speakerTime").value =
        speaker.minutes;

    document.getElementById("submitBtn").textContent =
        "✓ SIMPAN PERUBAHAN";

    document.getElementById("cancelEditBtn")
        .classList.remove("hidden");

    document.getElementById("speakerForm")
        .scrollIntoView({ behavior: "smooth" });

}


// PADAM PEMBAHAS

function deleteSpeaker(index) {

    if (
        index === currentIndex &&
        (state === "running" || state === "paused")
    ) {

        showNotice(
            "Sila RESET jam sebelum memadam pembahas aktif."
        );

        return;

    }

    const name = speakers[index]?.name || "pembahas ini";

    showConfirm(
        `Adakah anda pasti mahu memadam "${name}"?`,
        () => {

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

                if (index < currentIndex) {
                    currentIndex--;
                }

            }

            if (editingIndex === index) {

                editingIndex = -1;
                resetForm();

            } else if (editingIndex > index) {

                editingIndex--;

            }

            saveData();
            renderList();

        },
        "Padam Pembahas"
    );

}


// PILIH PEMBAHAS

function selectSpeaker(index, silent = false) {

    if (index < 0 || index >= speakers.length) return;

    if (
        !silent &&
        (state === "running" || state === "paused")
    ) {

        showNotice(
            "Sila RESET jam sebelum menukar pembahas."
        );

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


// PEMBAHAS SETERUSNYA

function nextSpeaker() {

    if (state === "running" || state === "paused") {

        showNotice(
            "Sila JEDA atau RESET jam sebelum menukar pembahas.",
            "Sesi Sedang Aktif"
        );

        return;

    }

    if (speakers.length === 0) {

        showNotice(
            "Sila daftar pembahas terlebih dahulu."
        );

        return;

    }

    let nextIndex = -1;

    for (
        let i = currentIndex + 1;
        i < speakers.length;
        i++
    ) {

        if (!speakers[i].completed) {
            nextIndex = i;
            break;
        }

    }

    if (nextIndex === -1) {

        for (let i = 0; i <= currentIndex; i++) {

            if (!speakers[i].completed) {
                nextIndex = i;
                break;
            }

        }

    }

    if (nextIndex === -1) {

        showNotice(
            "Semua pembahas telah selesai berucap.",
            "Persidangan Selesai"
        );

        return;

    }

    stopAlarm();

    selectSpeaker(nextIndex, true);

}


// PAPAR SENARAI PEMBAHAS

function renderList() {

    const list = document.getElementById("speakerList");

    list.innerHTML = "";

    if (speakers.length === 0) {

        list.innerHTML = `
            <div class="p-8 text-center text-slate-400 text-sm">
                Belum ada pembahas didaftarkan.
            </div>
        `;

    } else {

        speakers.forEach((speaker, index) => {

            const isCurrent = index === currentIndex;

            const row = document.createElement("div");

            row.className =
                "flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-4 " +
                (isCurrent
                    ? "bg-perak-light border-l-4 border-l-perak-gold"
                    : "bg-white hover:bg-slate-50");

            const info = document.createElement("div");

            info.className = "min-w-0 flex-1";

            const heading = document.createElement("div");

            heading.className =
                "flex items-center gap-2 flex-wrap";

            const name = document.createElement("span");

            name.className =
                "font-extrabold text-perak-dark text-sm sm:text-base";

            name.textContent = `${index + 1}. ${speaker.name}`;

            const badge = document.createElement("span");

            badge.className = speaker.completed
                ? "bg-emerald-100 text-emerald-800 text-xs font-bold px-2 py-1 rounded-full"
                : "bg-amber-100 text-amber-800 text-xs font-bold px-2 py-1 rounded-full";

            badge.textContent = speaker.completed
                ? "SELESAI"
                : "MENUNGGU";

            heading.append(name, badge);

            const description = document.createElement("p");

            description.className =
                "text-xs text-slate-500 mt-1";

            description.textContent =
                (speaker.position || "Wakil Perwakilan") +
                " • " +
                speaker.minutes +
                " Minit";

            info.append(heading, description);

            const actions = document.createElement("div");

            actions.className =
                "flex items-center gap-2 flex-wrap shrink-0";


            function makeButton(label, color, callback) {

                const button = document.createElement("button");

                button.type = "button";
                button.textContent = label;

                button.className =
                    color + " font-bold text-xs px-3 py-2 rounded-lg";

                button.addEventListener("click", callback);

                return button;

            }


            actions.append(

                makeButton(
                    isCurrent ? "✓ DIPILIH" : "PILIH",
                    isCurrent
                        ? "bg-perak-dark text-perak-gold"
                        : "bg-perak-green text-white",
                    () => selectSpeaker(index)
                ),

                makeButton(
                    "EDIT",
                    "bg-perak-gold text-perak-dark",
                    () => editSpeaker(index)
                ),

                makeButton(
                    "PADAM",
                    "bg-rose-100 text-rose-700",
                    () => deleteSpeaker(index)
                )

            );

            row.append(info, actions);

            list.appendChild(row);

        });

    }

    document.getElementById("totalSpeakers").textContent =
        speakers.length;

    document.getElementById("completedSpeakers").textContent =
        speakers.filter(s => s.completed).length;

    document.getElementById("waitingSpeakers").textContent =
        speakers.filter(s => !s.completed).length;

}


// TETAPAN MASA

function saveDefaultTime() {

    const value = Number(
        document.getElementById("defaultTime").value
    );

    if (
        !Number.isInteger(value) ||
        value < 1 ||
        value > 180
    ) {

        showNotice(
            "Masa lalai mestilah antara 1 hingga 180 minit."
        );

        return;

    }

    defaultMinutes = value;

    document.getElementById("speakerTime").value =
        defaultMinutes;

    if (currentIndex === -1) {

        totalAllocatedSeconds = defaultMinutes * 60;
        remaining = totalAllocatedSeconds;

        updateTimerDisplay();

    }

    saveData();

    showNotice(
        `Masa lalai berjaya ditetapkan kepada ${defaultMinutes} minit.`,
        "Tetapan Disimpan"
    );

}


// PADAM SEMUA DATA

function confirmClearAll() {

    if (speakers.length === 0) {

        showNotice("Tiada data untuk dipadam.");
        return;

    }

    showConfirm(
        "Semua rekod pembahas akan dipadamkan. Adakah anda pasti?",
        () => {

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

        },
        "Padam Semua Data"
    );

}


// ==========================================
// MOD PROJEKTOR - FUNGSI BAHARU
// ==========================================

async function toggleProjector() {

    const entering =
        !document.body.classList.contains("projector-mode");

    if (entering) {

        // Aktifkan paparan projektor

        document.body.classList.add("projector-mode");
        document.documentElement.classList.add("projector-active");

        const controls =
            document.getElementById("projectorControls");

        controls.style.display = "flex";

        // Aktifkan fullscreen

        try {

            if (!document.fullscreenElement) {

                await document.documentElement.requestFullscreen();

            }

        } catch(error) {

            console.log(
                "Fullscreen tidak disokong. Mod projektor masih aktif."
            );

        }

    } else {

        await exitProjector();

    }

}


// KELUAR MOD PROJEKTOR

async function exitProjector() {

    document.body.classList.remove("projector-mode");

    document.documentElement.classList.remove("projector-active");

    const controls =
        document.getElementById("projectorControls");

    controls.style.display = "none";

    // Keluar fullscreen

    if (document.fullscreenElement) {

        try {

            await document.exitFullscreen();

        } catch(error) {

            console.log("Tidak dapat keluar daripada fullscreen.");

        }

    }

}


// PANTAU STATUS FULLSCREEN

document.addEventListener("fullscreenchange", () => {

    if (!document.fullscreenElement) {

        document.body.classList.remove("projector-mode");

        document.documentElement.classList.remove("projector-active");

        const controls =
            document.getElementById("projectorControls");

        controls.style.display = "none";

    }

});


// PINTASAN PAPAN KEKUNCI

document.addEventListener("keydown", event => {

    if (
        ["INPUT", "TEXTAREA"].includes(
            document.activeElement.tagName
        )
    ) return;

    if (
        !document.getElementById("customModal")
            .classList.contains("hidden")
    ) return;

    if (event.code === "Space") {

        event.preventDefault();

        if (state === "running") {

            pauseTimer();

        } else if (state === "paused") {

            resumeTimer();

        } else {

            startTimer();

        }

    } else if (event.key.toLowerCase() === "r") {

        resetTimer();

    } else if (event.key.toLowerCase() === "f") {

        toggleProjector();

    } else if (event.key.toLowerCase() === "n") {

        nextSpeaker();

    }

});


// PERMULAAN SISTEM

loadData();

displayCurrentSpeaker();

updateTimerDisplay();

</script>

</body>
</html>
