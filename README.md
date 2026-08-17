<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DJ Blue Bot Musik</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-gray-900 text-white min-h-screen flex flex-col items-center justify-center p-4">

    <div class="max-w-2xl w-full bg-gray-800 rounded-2xl shadow-2xl p-8 border border-blue-500/30">
        <!-- Judul & Ikon -->
        <div class="text-center mb-8">
            <i class="fa-solid fa-compact-disc text-6xl text-blue-500 mb-4"></i>
            <h1 class="text-[clamp(1.8rem,5vw,2.5rem)] font-bold bg-gradient-to-r from-blue-400 to-cyan-400 bg-clip-text text-transparent">
                🎧 DJ Blue Bot Musik
            </h1>
            <p class="text-blue-300/80 mt-2">Putar Lagu: Spotify • YouTube • Deezer • Tidal • Kualitas Jernih</p>
        </div>

        <!-- Fitur -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
            <div class="bg-gray-700/70 p-4 rounded-xl flex items-center gap-3 border-l-4 border-blue-500">
                <i class="fa-solid fa-music text-blue-400 text-xl"></i>
                <span>Pencarian Cerdas</span>
            </div>
            <div class="bg-gray-700/70 p-4 rounded-xl flex items-center gap-3 border-l-4 border-cyan-500">
                <i class="fa-solid fa-headphones text-cyan-400 text-xl"></i>
                <span>Suara HD Stabil</span>
            </div>
            <div class="bg-gray-700/70 p-4 rounded-xl flex items-center gap-3 border-l-4 border-blue-500">
                <i class="fa-solid fa-link text-blue-400 text-xl"></i>
                <span>Dukung Link/Nama Lagu</span>
            </div>
            <div class="bg-gray-700/70 p-4 rounded-xl flex items-center gap-3 border-l-4 border-cyan-500">
                <i class="fa-solid fa-bolt text-cyan-400 text-xl"></i>
                <span>Cepat & Responsif</span>
            </div>
        </div>

        <!-- TOMBOL UTAMA: INVITE BOT (SUDAH JALAN!) -->
        <div class="text-center mb-6">
            <p class="text-gray-300 mb-4">Undang DJ Blue ke server Discord kamu sekarang:</p>
            <a id="inviteLink" href="https://discord.com/oauth2/authorize?client_id=1538751865833922651&permissions=8&scope=bot%20applications.commands" target="_blank"
               class="inline-flex items-center justify-center gap-2 bg-gradient-to-r from-blue-600 to-cyan-600 hover:from-blue-700 hover:to-cyan-700 text-white font-bold py-4 px-8 rounded-full text-lg transition-all transform hover:scale-105 shadow-lg shadow-blue-500/20">
                <i class="fa-solid fa-user-plus"></i>
                🚀 INVITE DJ BLUE
            </a>
        </div>

        <!-- Cara Pakai -->
        <div class="border-t border-gray-700 pt-6 text-sm text-gray-300">
            <h3 class="font-semibold text-blue-300 mb-2">📝 Cara Menggunakan:</h3>
            <p class="mb-1">1. Klik tombol di atas → Pilih Server → Izinkan Akses</p>
            <p class="mb-1">2. Masuk ke Saluran Suara (Voice Channel)</p>
            <p>3. Ketik: <code class="bg-gray-700 px-2 py-1 rounded text-blue-200">/mpsrcf_ music:Nama Lagu / Link</code></p>
        </div>

        <!-- Peringatan Keamanan -->
        <div class="mt-6 p-4 bg-red-900/40 border border-red-800 rounded-lg text-red-200 text-xs">
            <i class="fa-solid fa-shield-halved mr-2"></i>
            ⚠️ PENTING KEAMANAN: JANGAN PERNAH BERIKAN TOKEN BOT KE SIAPA PUN! ID aman dipublikasikan.
        </div>
    </div>

    <footer class="mt-10 text-gray-500 text-sm">
        © 2026 DJ Blue Bot Musik • Discord Bot 🎶
    </footer>

    <script>
        // ID Bot Sudah Terisi: 1538751865833922651
        const BOT_ID = "1538751865833922651"; 
        const inviteUrl = `https://discord.com/oauth2/authorize?client_id=${BOT_ID}&permissions=8&scope=bot%20applications.commands`;
        document.getElementById("inviteLink").href = inviteUrl;
    </script>

</body>
</html>
