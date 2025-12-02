# kelompok10<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flaisy Snack - Pedas Nikmat yang bikin ketagihan!</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Dosis (Aesthetic/Soft) and Inter (Body) -->
    <link href="https://fonts.googleapis.com/css2?family=Dosis:wght@200..800&family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, addDoc, onSnapshot, collection, query, serverTimestamp, setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Set log level for debugging
        setLogLevel('debug');

        // Global variables provided by the Canvas environment
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let app;
        let db;
        let auth;
        let userId = null;
        let isAuthReady = false;
        
        // Expose to global scope for use in the main script
        window.firebaseReadyPromise = new Promise(async (resolve) => {
            try {
                if (Object.keys(firebaseConfig).length === 0) {
                    console.error("Firebase configuration is missing.");
                    return;
                }
                
                app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);

                // Sign in logic
                const authPromise = new Promise((res) => {
                    onAuthStateChanged(auth, async (user) => {
                        if (user) {
                            userId = user.uid;
                        } else {
                            // Sign in anonymously if no token is available
                            await signInAnonymously(auth);
                            userId = auth.currentUser.uid;
                        }
                        isAuthReady = true;
                        res();
                    });
                });

                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    // Wait for the onAuthStateChanged listener to handle anonymous sign-in
                    await authPromise; 
                }
                
                window.db = db;
                window.auth = auth;
                window.userId = userId;
                window.appId = appId;
                resolve({ db, auth, userId, appId });

            } catch (error) {
                console.error("Firebase Initialization Error:", error);
            }
        });
    </script>
    <style>
        /* Custom Styles for Aesthetic and Responsive Design */
        :root {
            --color-cream: #F9F5F0;
            --color-spicy-red: #D9534F; /* Muted Spicy Red for elegance */
            --color-dark-text: #333333;
            --font-aesthetic: 'Dosis', sans-serif;
            --font-body: 'Inter', sans-serif;
        }
        
        body {
            font-family: var(--font-body);
            background-color: var(--color-cream);
            color: var(--color-dark-text);
        }
        
        .header-font {
            font-family: var(--font-aesthetic);
        }

        /* Chili Animation Setup */
        .chili-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            pointer-events: none;
            z-index: 10;
        }
        
        .chili-flake {
            position: absolute;
            color: var(--color-spicy-red);
            font-size: 1.5rem;
            opacity: 0.8;
            user-select: none;
            animation: fall linear infinite;
        }

        @keyframes fall {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 0.8; }
            100% { transform: translateY(100vh) rotate(360deg); opacity: 0.2; }
        }

        /* Custom Scrollbar for Aesthetic */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: var(--color-cream);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--color-spicy-red);
            border-radius: 10px;
        }
    </style>
</head>
<body class="min-h-screen antialiased">

    <!-- Chili Animation Container -->
    <div id="chili-flakes" class="chili-container"></div>

    <!-- Main Application Container -->
    <div id="app" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-16">

        <!-- Header/Navigation -->
        <header class="py-6 flex justify-between items-center border-b border-gray-200">
            <h1 class="text-3xl font-extrabold tracking-tight header-font text-gray-800">
                Flaisy <span class="text-[--color-spicy-red]">Snack</span>
            </h1>
            <button onclick="window.showCartModal()" class="flex items-center space-x-2 p-2 rounded-full bg-[--color-spicy-red] text-white shadow-lg hover:shadow-xl transition duration-300">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>
                <span id="cart-item-count" class="font-bold text-sm">0</span>
            </button>
        </header>

        <!-- Hero Section -->
        <section class="text-center py-16 sm:py-24">
            <h2 class="text-6xl sm:text-7xl font-bold header-font mb-4 leading-tight">
                Pedas Nikmat yang bikin <span class="text-[--color-spicy-red]">ketagihan!</span>
            </h2>
            <p class="text-xl sm:text-2xl text-gray-600 mb-8 header-font italic">
                Cemilan renyah, pedas bikin nangih!
            </p>
            <a href="#products" class="inline-block px-8 py-3 text-lg font-semibold rounded-full bg-[--color-spicy-red] text-white shadow-xl transform hover:scale-105 transition duration-300">
                Pesan Sekarang Juga!
            </a>
        </section>

        <!-- Products Section -->
        <section id="products" class="py-12">
            <h3 class="text-4xl font-bold text-center mb-10 header-font">Produk Spesial Kami</h3>
            <div class="grid md:grid-cols-2 gap-10">
                
                <!-- Product 1: Basreng Pedas -->
                <div id="product-basreng" class="bg-white rounded-xl shadow-2xl overflow-hidden hover:shadow-spicy transition duration-300 transform hover:-translate-y-1">
                    <img src="https://o-cdf.oramiland.com/unsafe/cnc-magazine.oramiland.com/parenting/original_images/Screen_Shot_2024-05-24_at_18.47.39.png" onerror="this.onerror=null;this.src='https://placehold.co/600x400/D9534F/FFFFFF?text=Basreng+Pedas';" alt="" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h4 class="text-3xl font-bold header-font mb-2">Basreng Pedas</h4>
                        <p class="text-gray-600 mb-4">Baso goreng renyah dengan bumbu cabai pilihan. Setiap gigitan adalah ledakan rasa gurih dan pedas yang membuat Anda tak bisa berhenti!</p>
                        <div class="flex justify-between items-center">
                            <span class="text-3xl font-extrabold text-[--color-spicy-red]">Rp 5.000</span>
                            <button onclick="window.addToCart('Basreng Pedas', 5000)" class="px-6 py-2 rounded-full bg-gray-800 text-white font-semibold hover:bg-[--color-spicy-red] transition duration-300 shadow-md">
                                Tambah ke Keranjang
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Product 2: Makaroni Pedas -->
                <div id="product-makaroni" class="bg-white rounded-xl shadow-2xl overflow-hidden hover:shadow-spicy transition duration-300 transform hover:-translate-y-1">
                    <img src="https://down-id.img.susercontent.com/file/85682004a253e70891e328dd4e103c46" onerror="this.onerror=null;this.src='https://placehold.co/600x400/D9534F/FFFFFF?text=Makaroni+Pedas';" alt="" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h4 class="text-3xl font-bold header-font mb-2">Makaroni Pedas</h4>
                        <p class="text-gray-600 mb-4">Makaroni kriuk yang dibalut bumbu pedas manis rahasia. Rasanya yang unik dan teksturnya yang renyah dijamin membuat ketagihan!</p>
                        <div class="flex justify-between items-center">
                            <span class="text-3xl font-extrabold text-[--color-spicy-red]">Rp 5.000</span>
                            <button onclick="window.addToCart('Makaroni Pedas', 5000)" class="px-6 py-2 rounded-full bg-gray-800 text-white font-semibold hover:bg-[--color-spicy-red] transition duration-300 shadow-md">
                                Tambah ke Keranjang
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- Testimonial Section -->
        <section id="testimonials" class="py-12">
            <h3 class="text-4xl font-bold text-center mb-10 header-font">Apa Kata Pelanggan Kami?</h3>
            
            <!-- Testimonial List -->
            <div id="testimonial-list" class="grid md:grid-cols-3 gap-6 mb-8">
                <!-- Testimonials will be loaded here from Firestore -->
                <p class="col-span-3 text-center text-gray-500">Memuat komentar...</p>
            </div>

            <!-- Add Comment Form -->
            <div class="max-w-xl mx-auto p-6 bg-white rounded-xl shadow-xl">
                <h4 class="text-2xl font-bold mb-4 header-font text-center">Tinggalkan Komentar Anda</h4>
                <input type="text" id="comment-name" placeholder="Nama Anda" class="w-full p-3 mb-3 border border-gray-300 rounded-lg focus:ring-1 focus:ring-[--color-spicy-red]">
                <textarea id="comment-text" rows="3" placeholder="Bagaimana rasa Flaisy Snack?" class="w-full p-3 mb-4 border border-gray-300 rounded-lg focus:ring-1 focus:ring-[--color-spicy-red]"></textarea>
                <button onclick="window.submitComment()" class="w-full py-3 rounded-lg bg-[--color-spicy-red] text-white font-bold hover:bg-red-700 transition duration-300 shadow-md">
                    Kirim Komentar
                </button>
            </div>
        </section>
        
        <!-- Payment Methods Section -->
        <section class="py-12 text-center">
            <h3 class="text-3xl font-bold mb-6 header-font">Metode Pembayaran yang Fleksibel</h3>
            <p class="text-gray-600 mb-8 max-w-2xl mx-auto">Kami menerima pembayaran melalui E-Wallet favorit Anda, QRIS, dan juga Cash/Bayar di Tempat (COD).</p>
            
            <div class="flex flex-wrap justify-center items-center gap-6 p-6 bg-white rounded-xl shadow-xl">
                <!-- Icon/Text for Dana -->
                <div class="text-center">
                    <span class="text-4xl font-black text-blue-600">DANA</span>
                </div>
                <!-- Icon/Text for GoPay -->
                <div class="text-center">
                    <span class="text-4xl font-black text-green-600">GoPay</span>
                </div>
                <!-- Icon/Text for OVO -->
                <div class="text-center">
                    <span class="text-4xl font-black text-purple-600">OVO</span>
                </div>
                <!-- Icon/Text for ShopeePay -->
                <div class="text-center">
                    <span class="text-4xl font-black text-orange-500">ShopeePay</span>
                </div>
                <!-- Icon/Text for QRIS -->
                <div class="text-center">
                    <span class="text-4xl font-black text-red-700">QRIS</span>
                </div>
                <!-- Icon/Text for COD -->
                <div class="text-center">
                    <svg class="w-10 h-10 mx-auto text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 9V7a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2V9m0 0a2 2 0 002 2h6a2 2 0 002-2m-2 0H9m-9 0V3h24v6h-3.414l-2 2H3V9z"></path></svg>
                    <span class="text-sm font-semibold mt-1">COD/Bayar di Tempat</span>
                </div>
            </div>
        </section>

    </div>

    <!-- Footer Section -->
    <footer class="bg-gray-800 text-white p-6 mt-10">
        <div class="max-w-7xl mx-auto text-center">
            <!-- Footer Slogan with Cute/Pop Font Style -->
            <p class="text-3xl font-extrabold tracking-widest header-font text-yellow-300" style="text-shadow: 2px 2px var(--color-spicy-red), 4px 4px #000;">
                Flaisy Snack — Teman Setia Waktu Santai!
            </p>
            
            <p class="text-xs mt-4 text-gray-400">
                <!-- Credit Text as requested -->
                Di buat Oleh Safira Dwi Natasya Dopas, Nur Aisyah, Bunga Azzahra_XII-I
            </p>
        </div>
    </footer>


    <!-- Cart Modal (Hidden by default) -->
    <div id="cart-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50">
        <div class="bg-[--color-cream] rounded-xl p-6 w-11/12 max-w-lg shadow-2xl">
            <h3 class="text-3xl font-bold header-font mb-4 border-b pb-2">Keranjang Belanja</h3>
            
            <div id="cart-items-list" class="max-h-64 overflow-y-auto mb-4 space-y-3">
                <!-- Cart items will be displayed here -->
                <p class="text-gray-500 italic">Keranjang kosong.</p>
            </div>

            <div class="flex justify-between items-center text-xl font-bold mb-4 pt-2 border-t border-gray-300">
                <span>Total Belanja:</span>
                <span id="cart-total" class="text-[--color-spicy-red]">Rp 0</span>
            </div>
            
            <h4 class="text-xl font-bold header-font mb-3">Data Pemesanan & Pembayaran</h4>
            
            <input type="text" id="customer-name" placeholder="Nama Lengkap" class="w-full p-3 mb-3 border border-gray-300 rounded-lg focus:ring-1 focus:ring-[--color-spicy-red]">
            <textarea id="customer-address" rows="2" placeholder="Alamat Lengkap (Jl, No Rumah, Kel, Kec)" class="w-full p-3 mb-3 border border-gray-300 rounded-lg focus:ring-1 focus:ring-[--color-spicy-red]"></textarea>

            <select id="payment-method" class="w-full p-3 mb-4 border border-gray-300 rounded-lg focus:ring-1 focus:ring-[--color-spicy-red]">
                <option value="" disabled selected>Pilih Metode Pembayaran</option>
                <option value="DANA">DANA (E-Wallet)</option>
                <option value="GoPay">GoPay (E-Wallet)</option>
                <option value="OVO">OVO (E-Wallet)</option>
                <option value="ShopeePay">ShopeePay (E-Wallet)</option>
                <option value="QRIS">QRIS</option>
                <option value="COD">Cash/Bayar di Tempat (COD)</option>
            </select>

            <div class="flex space-x-3">
                <button onclick="window.placeOrder()" class="flex-1 py-3 rounded-lg bg-[--color-spicy-red] text-white font-bold hover:bg-red-700 transition duration-300 shadow-md">
                    Konfirmasi Pesanan via WhatsApp
                </button>
                <button onclick="window.hideCartModal()" class="py-3 px-4 rounded-lg bg-gray-400 text-gray-800 font-bold hover:bg-gray-500 transition duration-300">
                    Tutup
                </button>
            </div>
            <p id="order-message" class="text-sm mt-3 text-center text-red-500 hidden">Silahkan isi semua kolom dan keranjang tidak boleh kosong.</p>
        </div>
    </div>


    <script>
        // --- Global State ---
        let cart = [];
        const adminWhatsappNumber = '6289510121183';
        const modal = document.getElementById('cart-modal');
        const cartCountEl = document.getElementById('cart-item-count');
        const cartTotalEl = document.getElementById('cart-total');
        const cartListEl = document.getElementById('cart-items-list');
        const orderMsgEl = document.getElementById('order-message');
        const testimonialsListEl = document.getElementById('testimonial-list');
        
        const BASRENG = { name: 'Basreng Pedas', price: 5000 };
        const MAKARONI = { name: 'Makaroni Pedas', price: 5000 };
        
        // --- Utility Functions ---

        /** Formats number to IDR currency string. */
        const formatRupiah = (number) => {
            return new Intl.NumberFormat('id-ID', {
                style: 'currency',
                currency: 'IDR',
                minimumFractionDigits: 0
            }).format(number);
        };
        
        /** Renders the cart UI based on the current cart array. */
        const renderCart = () => {
            let total = 0;
            const uniqueItems = {};

            // Aggregate items
            cart.forEach(item => {
                if (!uniqueItems[item.name]) {
                    uniqueItems[item.name] = { ...item, quantity: 0 };
                }
                uniqueItems[item.name].quantity++;
                total += item.price;
            });
            
            cartTotalEl.textContent = formatRupiah(total);
            cartCountEl.textContent = cart.length;

            cartListEl.innerHTML = '';
            
            if (cart.length === 0) {
                cartListEl.innerHTML = '<p class="text-gray-500 italic">Keranjang kosong.</p>';
                return;
            }

            // Render aggregated list
            Object.values(uniqueItems).forEach(item => {
                const itemTotal = item.price * item.quantity;
                const div = document.createElement('div');
                div.className = 'flex justify-between items-center p-2 bg-white rounded-lg shadow-sm border border-gray-200';
                div.innerHTML = `
                    <span class="text-gray-800 font-semibold">${item.quantity}x ${item.name}</span>
                    <div class="flex items-center space-x-2">
                        <span class="text-sm text-gray-600">${formatRupiah(itemTotal)}</span>
                        <button onclick="window.removeFromCart('${item.name}')" class="text-red-500 hover:text-red-700 transition">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
                        </button>
                    </div>
                `;
                cartListEl.appendChild(div);
            });
        };

        // --- Cart Operations ---
        window.addToCart = (productName, pri
