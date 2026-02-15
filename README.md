# Bumdes
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SiPeta - Monitoring BUMDes</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .tab-content { display: none; }
        .tab-content.active { display: block; }
    </style>
</head>
<body class="bg-gray-50 min-h-screen pb-20">

    <!-- Header -->
    <header class="bg-orange-600 text-white p-4 shadow-lg sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-xl font-bold flex items-center gap-2">
                <span>🥚</span> SiPeta BUMDes
            </h1>
            <div id="date-display" class="text-sm opacity-90"></div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto p-4">
        
        <!-- Tab Dashboard -->
        <div id="dashboard" class="tab-content active space-y-6">
            <!-- Ringkasan Statis -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-orange-500">
                    <p class="text-gray-500 text-xs uppercase font-bold">Produksi Hari Ini</p>
                    <p id="stat-today-egg" class="text-2xl font-bold text-gray-800">0</p>
                    <p class="text-green-600 text-xs mt-1">Butir</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-blue-500">
                    <p class="text-gray-500 text-xs uppercase font-bold">Pakan Terpakai</p>
                    <p id="stat-today-feed" class="text-2xl font-bold text-gray-800">0</p>
                    <p class="text-blue-600 text-xs mt-1">Kg</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-red-500">
                    <p class="text-gray-500 text-xs uppercase font-bold">Mortalitas</p>
                    <p id="stat-today-death" class="text-2xl font-bold text-gray-800">0</p>
                    <p class="text-red-600 text-xs mt-1">Ekor</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-yellow-500">
                    <p class="text-gray-500 text-xs uppercase font-bold">Hen Day (%)</p>
                    <p id="stat-henday" class="text-2xl font-bold text-gray-800">0%</p>
                    <p class="text-yellow-600 text-xs mt-1">Efisiensi</p>
                </div>
            </div>

            <!-- Grafik -->
            <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100">
                <h3 class="font-bold text-gray-700 mb-4">Tren Produksi 7 Hari Terakhir</h3>
                <canvas id="productionChart" height="200"></canvas>
            </div>

            <!-- List Catatan Terakhir -->
            <div class="bg-white rounded-xl shadow-sm overflow-hidden border border-gray-100">
                <div class="p-4 border-b border-gray-100 bg-gray-50 flex justify-between items-center">
                    <h3 class="font-bold text-gray-700">Riwayat Harian</h3>
                    <button onclick="clearData()" class="text-xs text-red-500 font-semibold">Reset Data</button>
                </div>
                <div id="history-list" class="divide-y divide-gray-100 max-h-60 overflow-y-auto">
                    <!-- Data will be injected here -->
                </div>
            </div>
        </div>

        <!-- Tab Input -->
        <div id="input" class="tab-content space-y-6">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
                <h2 class="text-lg font-bold text-gray-800 mb-4">Input Data Harian</h2>
                <form id="entryForm" class="space-y-4">
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Jumlah Telur (Butir)</label>
                        <input type="number" id="input-egg" required class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm p-3 bg-gray-50 focus:ring-orange-500 focus:border-orange-500" placeholder="Contoh: 450">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Pakan Terpakai (Kg)</label>
                        <input type="number" id="input-feed" required class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm p-3 bg-gray-50 focus:ring-orange-500 focus:border-orange-500" placeholder="Contoh: 25">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Ayam Mati (Ekor)</label>
                        <input type="number" id="input-death" required value="0" class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm p-3 bg-gray-50 focus:ring-orange-500 focus:border-orange-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Catatan/Kondisi</label>
                        <textarea id="input-note" class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm p-3 bg-gray-50 focus:ring-orange-500 focus:border-orange-500" rows="2" placeholder="Kondisi cuaca atau kesehatan ayam..."></textarea>
                    </div>
                    <button type="submit" class="w-full bg-orange-600 text-white font-bold py-3 rounded-lg hover:bg-orange-700 transition shadow-md">Simpan Data</button>
                </form>
            </div>

            <div class="bg-blue-50 p-4 rounded-xl border border-blue-100">
                <h4 class="text-blue-800 font-bold text-sm mb-1">💡 Tips Pendamping:</h4>
                <p class="text-blue-700 text-xs">Ingatkan pekerja untuk mengisi data setiap sore setelah pengambilan telur terakhir agar monitoring real-time.</p>
            </div>
        </div>

        <!-- Tab Pengaturan -->
        <div id="settings" class="tab-content">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
                <h2 class="text-lg font-bold text-gray-800 mb-4">Profil Kandang BUMDes</h2>
                <div class="space-y-4">
                    <div>
                        <label class="block text-sm font-medium text-gray-700">Populasi Ayam Awal (Ekor)</label>
                        <input type="number" id="config-pop" value="500" class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm p-3 bg-gray-50">
                    </div>
                    <button onclick="saveConfig()" class="w-full bg-gray-800 text-white font-bold py-3 rounded-lg">Update Populasi</button>
                </div>
            </div>
        </div>

    </main>

    <!-- Navigation Bar -->
    <nav class="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 flex justify-around p-2 shadow-2xl z-50">
        <button onclick="switchTab('dashboard')" class="flex flex-col items-center p-2 text-orange-600" id="nav-dashboard">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
            <span class="text-[10px] font-bold">Dashboard</span>
        </button>
        <button onclick="switchTab('input')" class="flex flex-col items-center p-2 text-gray-400" id="nav-input">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
            <span class="text-[10px] font-bold">Input Data</span>
        </button>
        <button onclick="switchTab('settings')" class="flex flex-col items-center p-2 text-gray-400" id="nav-settings">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37a1.724 1.724 0 002.572-1.065z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
            <span class="text-[10px] font-bold">Profil</span>
        </button>
    </nav>

    <!-- Modal Notification -->
    <div id="toast" class="fixed top-20 left-1/2 transform -translate-x-1/2 bg-green-600 text-white px-6 py-2 rounded-full shadow-lg opacity-0 transition-opacity pointer-events-none">
        Data berhasil disimpan!
    </div>

    <script>
        // State Management
        let dataRecords = JSON.parse(localStorage.getItem('sipeta_records')) || [];
        let config = JSON.parse(localStorage.getItem('sipeta_config')) || { population: 500 };
        let chartInstance = null;

        // Initialization
        window.onload = () => {
            updateDate();
            renderDashboard();
            document.getElementById('config-pop').value = config.population;
        };

        function updateDate() {
            const now = new Date();
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('date-display').innerText = now.toLocaleDateString('id-ID', options);
        }

        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            
            // Update Nav Style
            document.querySelectorAll('nav button').forEach(btn => btn.classList.replace('text-orange-600', 'text-gray-400'));
            document.getElementById('nav-' + tabId).classList.replace('text-gray-400', 'text-orange-600');

            if(tabId === 'dashboard') renderDashboard();
        }

        // Form Submission
        document.getElementById('entryForm').onsubmit = (e) => {
            e.preventDefault();
            const record = {
                id: Date.now(),
                date: new Date().toISOString().split('T')[0],
                eggs: parseInt(document.getElementById('input-egg').value),
                feed: parseFloat(document.getElementById('input-feed').value),
                death: parseInt(document.getElementById('input-death').value),
                note: document.getElementById('input-note').value
            };

            dataRecords.unshift(record);
            localStorage.setItem('sipeta_records', JSON.stringify(dataRecords));
            
            showToast();
            e.target.reset();
            switchTab('dashboard');
        };

        function saveConfig() {
            config.population = parseInt(document.getElementById('config-pop').value);
            localStorage.setItem('sipeta_config', JSON.stringify(config));
            showToast("Konfigurasi diupdate!");
            switchTab('dashboard');
        }

        function renderDashboard() {
            const today = new Date().toISOString().split('T')[0];
            const todayData = dataRecords.find(r => r.date === today) || { eggs: 0, feed: 0, death: 0 };
            
            // Current Mortality adjustment (simple version)
            const totalDeathSoFar = dataRecords.reduce((sum, r) => sum + r.death, 0);
            const currentPop = config.population - totalDeathSoFar;
            
            // Update Stats
            document.getElementById('stat-today-egg').innerText = todayData.eggs;
            document.getElementById('stat-today-feed').innerText = todayData.feed;
            document.getElementById('stat-today-death').innerText = todayData.death;
            
            const henDay = currentPop > 0 ? ((todayData.eggs / currentPop) * 100).toFixed(1) : 0;
            document.getElementById('stat-henday').innerText = henDay + '%';

            renderHistory();
            renderChart();
        }

        function renderHistory() {
            const list = document.getElementById('history-list');
            list.innerHTML = dataRecords.length ? '' : '<div class="p-8 text-center text-gray-400 text-sm">Belum ada data tercatat</div>';
            
            dataRecords.slice(0, 10).forEach(r => {
                const div = document.createElement('div');
                div.className = 'p-4 flex justify-between items-center hover:bg-gray-50';
                div.innerHTML = `
                    <div>
                        <p class="font-bold text-gray-800 text-sm">${new Date(r.date).toLocaleDateString('id-ID', {day:'numeric', month:'short'})}</p>
                        <p class="text-xs text-gray-500">${r.note || 'Tanpa catatan'}</p>
                    </div>
                    <div class="text-right">
                        <p class="font-bold text-orange-600">${r.eggs} Butir</p>
                        <p class="text-[10px] text-gray-400">${r.feed}kg Pakan • ${r.death} Mati</p>
                    </div>
                `;
                list.appendChild(div);
            });
        }

        function renderChart() {
            const ctx = document.getElementById('productionChart').getContext('2d');
            const last7Days = dataRecords.slice(0, 7).reverse();
            
            if (chartInstance) chartInstance.destroy();

            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: last7Days.map(r => new Date(r.date).toLocaleDateString('id-ID', {day:'numeric', month:'short'})),
                    datasets: [{
                        label: 'Butir Telur',
                        data: last7Days.map(r => r.eggs),
                        borderColor: '#ea580c',
                        backgroundColor: 'rgba(234, 88, 12, 0.1)',
                        borderWidth: 3,
                        tension: 0.4,
                        fill: true,
                        pointBackgroundColor: '#ea580c'
                    }]
                },
                options: {
                    responsive: true,
                    plugins: { legend: { display: false } },
                    scales: {
                        y: { beginAtZero: true, grid: { display: false } },
                        x: { grid: { display: false } }
                    }
                }
            });
        }

        function showToast(msg = "Data berhasil disimpan!") {
            const toast = document.getElementById('toast');
            toast.innerText = msg;
            toast.classList.replace('opacity-0', 'opacity-100');
            setTimeout(() => toast.classList.replace('opacity-100', 'opacity-0'), 2500);
        }

        function clearData() {
            if(confirm("Hapus semua data riwayat?")) {
                dataRecords = [];
                localStorage.removeItem('sipeta_records');
                renderDashboard();
            }
        }
    </script>
</body>
</html>
