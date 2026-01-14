<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PriceHunter (OOP Version)</title>
    
    <!-- Libraries -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

    <style>
        body { font-family: 'Kanit', sans-serif; background-color: #f8fafc; }
        .hidden { display: none !important; }
        .fade-in { animation: fadeIn 0.3s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        /* ซ่อน Scrollbar แนวนอนแต่ยังเลื่อนได้ */
        .scrollbar-hide::-webkit-scrollbar { display: none; }
        .scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="flex flex-col min-h-screen">

    <!-- Navbar -->
    <nav class="bg-indigo-600 text-white sticky top-0 z-40 shadow-lg">
        <div class="container mx-auto px-4 py-3 flex flex-col md:flex-row justify-between items-center">
            <a href="#" class="text-2xl font-bold flex items-center hover:text-indigo-100 transition">
                <i class="fas fa-search-dollar mr-2"></i> PriceHunter
            </a>

            <div class="w-full md:w-1/2 relative mx-4 mt-3 md:mt-0">
                <input type="text" id="searchInput" placeholder="ค้นหาสินค้า (เช่น มาม่า, หูฟัง)..." 
                    class="w-full px-4 py-2 rounded-full text-gray-800 focus:outline-none focus:ring-2 focus:ring-indigo-300 shadow-inner">
                <i class="fas fa-search absolute right-4 top-3 text-gray-400"></i>
            </div>

            <div class="mt-3 md:mt-0" id="navContainer">
                <!-- ปุ่ม Login/Logout จะถูกสร้างด้วย JS -->
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8 flex-grow">
        <!-- Welcome Section -->
        <div id="welcomeSection" class="hidden mb-8 fade-in">
            <div class="bg-gradient-to-r from-indigo-500 to-purple-500 rounded-xl shadow-lg p-6 text-white flex justify-between items-center">
                <div>
                    <h2 class="text-2xl font-bold">สวัสดี, <span id="usernameDisplay">User</span> 👋</h2>
                    <p class="opacity-90 text-sm mt-1">วันนี้คุณต้องการเปรียบเทียบราคาสินค้าอะไร?</p>
                </div>
                <i class="fas fa-shopping-basket text-5xl opacity-20"></i>
            </div>
        </div>

        <!-- Filters -->
        <div class="flex overflow-x-auto space-x-3 mb-8 pb-2 scrollbar-hide" id="categoryFilters">
            <button data-cat="all" class="filter-btn bg-indigo-600 text-white px-6 py-2 rounded-full shadow font-medium whitespace-nowrap transition">ทั้งหมด</button>
            <button data-cat="food" class="filter-btn bg-white text-gray-600 px-6 py-2 rounded-full shadow hover:bg-gray-50 font-medium whitespace-nowrap transition">อาหาร</button>
            <button data-cat="household" class="filter-btn bg-white text-gray-600 px-6 py-2 rounded-full shadow hover:bg-gray-50 font-medium whitespace-nowrap transition">ของใช้ในบ้าน</button>
            <button data-cat="electronics" class="filter-btn bg-white text-gray-600 px-6 py-2 rounded-full shadow hover:bg-gray-50 font-medium whitespace-nowrap transition">ไอที</button>
        </div>

        <!-- Product Grid -->
        <div id="productGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            <!-- สินค้าจะถูก Render ที่นี่ -->
        </div>

        <!-- Empty State -->
        <div id="emptyState" class="hidden text-center py-16 text-gray-400 fade-in">
            <i class="fas fa-ghost text-6xl mb-4 opacity-50"></i>
            <p class="text-xl font-light">ไม่พบสินค้าที่คุณตามหา</p>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-6 mt-auto">
        <div class="container mx-auto text-center">
            <p class="opacity-75">© 2024 PriceHunter Project. All rights reserved.</p>
        </div>
    </footer>

    <!-- Modals -->
    <!-- Login Modal -->
    <div id="loginModal" class="fixed inset-0 bg-black/60 hidden flex items-center justify-center z-50 p-4 backdrop-blur-sm">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-sm p-8 relative fade-in">
            <button class="close-modal absolute top-4 right-4 text-gray-400 hover:text-gray-600 text-xl">&times;</button>
            <h3 class="text-2xl font-bold text-gray-800 text-center mb-6">เข้าสู่ระบบ</h3>
            <form id="loginForm" class="space-y-4">
                <input type="text" name="username" placeholder="Username (เช่น admin)" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none" required>
                <input type="password" name="password" placeholder="Password (เช่น 1234)" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none" required>
                <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2.5 rounded-lg transition">Log In</button>
            </form>
            <p class="mt-4 text-center text-sm text-gray-500">ยังไม่มีบัญชี? <a href="#" id="toRegister" class="text-indigo-600 font-bold">สมัครสมาชิก</a></p>
            <div class="mt-4 p-2 bg-gray-100 rounded text-xs text-center text-gray-500">Demo User: <b>admin</b> / Pass: <b>1234</b></div>
        </div>
    </div>

    <!-- Register Modal -->
    <div id="registerModal" class="fixed inset-0 bg-black/60 hidden flex items-center justify-center z-50 p-4 backdrop-blur-sm">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-sm p-8 relative fade-in">
            <button class="close-modal absolute top-4 right-4 text-gray-400 hover:text-gray-600 text-xl">&times;</button>
            <h3 class="text-2xl font-bold text-gray-800 text-center mb-6">สมัครสมาชิก</h3>
            <form id="registerForm" class="space-y-4">
                <input type="text" name="username" placeholder="ตั้งชื่อ Username" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-green-500 outline-none" required>
                <input type="email" name="email" placeholder="Email Address" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-green-500 outline-none" required>
                <input type="password" name="password" placeholder="ตั้งรหัสผ่าน" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-green-500 outline-none" required>
                <button type="submit" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-2.5 rounded-lg transition">Register</button>
            </form>
            <p class="mt-4 text-center text-sm text-gray-500">มีบัญชีแล้ว? <a href="#" id="toLogin" class="text-indigo-600 font-bold">เข้าสู่ระบบ</a></p>
        </div>
    </div>

    <!-- Product Detail Modal -->
    <div id="detailModal" class="fixed inset-0 bg-black/60 hidden flex items-center justify-center z-50 p-4 backdrop-blur-sm">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-2xl overflow-hidden fade-in flex flex-col max-h-[90vh]">
            <div class="bg-gray-50 px-6 py-4 flex justify-between items-center border-b shrink-0">
                <h3 class="text-xl font-bold text-gray-800" id="detailTitle">Product Name</h3>
                <button class="close-modal text-gray-400 hover:text-red-500 text-2xl">&times;</button>
            </div>
            <div class="p-6 overflow-y-auto">
                <div class="flex flex-col md:flex-row gap-6 mb-6">
                    <div id="detailIcon" class="w-full md:w-1/3 h-40 rounded-lg flex items-center justify-center text-6xl bg-gray-100 text-gray-400"></div>
                    <div class="w-full md:w-2/3">
                        <p id="detailDesc" class="text-gray-600 mb-4">Description</p>
                        <div class="bg-green-50 border border-green-200 rounded-lg p-3 flex items-center gap-3">
                            <i class="fas fa-check-circle text-green-500 text-xl"></i>
                            <div>
                                <span class="text-xs text-gray-500 uppercase font-bold">ราคาดีที่สุด</span>
                                <div id="detailBestPrice" class="text-xl font-bold text-green-700">฿0</div>
                            </div>
                        </div>
                    </div>
                </div>
                <h4 class="font-bold text-gray-700 mb-3 pb-2 border-b">ตารางเปรียบเทียบราคา</h4>
                <div class="overflow-hidden rounded-lg border border-gray-200">
                    <table class="w-full text-sm text-left">
                        <thead class="bg-gray-100 text-gray-600 uppercase text-xs">
                            <tr><th class="px-4 py-3">ร้านค้า</th><th class="px-4 py-3 text-right">ราคา</th><th class="px-4 py-3 text-center">สถานะ</th></tr>
                        </thead>
                        <tbody id="priceTableBody" class="divide-y divide-gray-100"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT OOP LOGIC -->
    <script>
        /**
         * 1. CLASS: Database
         * หน้าที่: ติดต่อกับ LocalStorage (เสมือนฐานข้อมูล)
         */
        class Database {
            constructor() {
                this.usersKey = 'pricehunter_users_db';
                this.sessionKey = 'pricehunter_session';
                this.init();
            }

            init() {
                // ถ้ายังไม่มีฐานข้อมูล ให้สร้าง Admin เริ่มต้น
                if (!localStorage.getItem(this.usersKey)) {
                    const initialData = [{ username: 'admin', password: '1234', email: 'admin@demo.com' }];
                    localStorage.setItem(this.usersKey, JSON.stringify(initialData));
                }
            }

            // ดึงรายชื่อผู้ใช้ทั้งหมด
            getUsers() { return JSON.parse(localStorage.getItem(this.usersKey) || '[]'); }
            
            // บันทึกผู้ใช้ใหม่
            saveUser(userObj) {
                const users = this.getUsers();
                users.push(userObj);
                localStorage.setItem(this.usersKey, JSON.stringify(users));
            }

            // ดึงข้อมูล User ที่ล็อกอินอยู่ (Session)
            getSession() { return JSON.parse(localStorage.getItem(this.sessionKey)); }
            
            // บันทึก Session
            setSession(userObj) { localStorage.setItem(this.sessionKey, JSON.stringify(userObj)); }
            
            // ลบ Session (Logout)
            clearSession() { localStorage.removeItem(this.sessionKey); }
        }

        /**
         * 2. CLASS: Product
         * หน้าที่: เป็นแม่แบบ (Blueprint) ของสินค้าแต่ละชิ้น
         */
        class Product {
            constructor(id, name, category, desc, prices) {
                this.id = id;
                this.name = name;
                this.category = category;
                this.desc = desc;
                this.prices = prices; // Array of objects { shop, price }
            }

            // Method: หาราคาต่ำสุด
            getMinPrice() {
                return Math.min(...this.prices.map(p => p.price));
            }

            // Method: เลือกสไตล์และไอคอนตามหมวดหมู่
            getCategoryStyle() {
                const styles = {
                    'food': { icon: 'fa-utensils', color: 'bg-orange-100 text-orange-600' },
                    'household': { icon: 'fa-home', color: 'bg-green-100 text-green-600' },
                    'electronics': { icon: 'fa-laptop', color: 'bg-blue-100 text-blue-600' }
                };
                return styles[this.category] || { icon: 'fa-box', color: 'bg-gray-100 text-gray-500' };
            }

            // Method: สร้าง HTML Card สำหรับแสดงผลที่หน้าเว็บ
            renderHTML() {
                const style = this.getCategoryStyle();
                const minP = this.getMinPrice();
                
                return `
                    <div class="product-card bg-white rounded-xl shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 flex flex-col h-full group cursor-pointer" onclick="app.ui.openDetail(${this.id})">
                        <div class="relative h-40 w-full flex items-center justify-center ${style.color} rounded-t-xl overflow-hidden">
                            <i class="fas ${style.icon} text-5xl opacity-80 group-hover:scale-110 transition-transform duration-300"></i>
                            <div class="absolute top-2 right-2 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded shadow">
                                ประหยัดสุด ฿${minP}
                            </div>
                        </div>
                        <div class="p-4 flex-grow flex flex-col">
                            <span class="text-xs text-gray-400 uppercase tracking-wide mb-1">${this.category}</span>
                            <h3 class="text-lg font-bold text-gray-800 leading-tight mb-2 line-clamp-2">${this.name}</h3>
                            <div class="mt-auto flex justify-between items-end pt-3 border-t border-gray-50">
                                <span class="text-xs text-gray-400">เทียบ ${this.prices.length} ร้านค้า</span>
                                <span class="text-indigo-600 font-semibold text-sm">ดูราคา <i class="fas fa-chevron-right text-xs"></i></span>
                            </div>
                        </div>
                    </div>
                `;
            }
        }

        /**
         * 3. CLASS: AuthSystem
         * หน้าที่: จัดการ Logic การเข้าสู่ระบบ/สมัครสมาชิก
         */
        class AuthSystem {
            constructor(db) {
                this.db = db;
                this.currentUser = this.db.getSession();
            }

            login(username, password) {
                const users = this.db.getUsers();
                const found = users.find(u => u.username === username && u.password === password);
                if (found) {
                    this.currentUser = found;
                    this.db.setSession(found);
                    return { success: true, user: found };
                }
                return { success: false, message: 'ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง' };
            }

            register(username, email, password) {
                const users = this.db.getUsers();
                if (users.find(u => u.username === username)) {
                    return { success: false, message: 'ชื่อผู้ใช้นี้มีอยู่ในระบบแล้ว' };
                }
                const newUser = { username, email, password };
                this.db.saveUser(newUser);
                return { success: true };
            }

            logout() {
                this.currentUser = null;
                this.db.clearSession();
                window.location.reload();
            }
        }

        /**
         * 4. CLASS: ProductManager
         * หน้าที่: เก็บข้อมูลสินค้าทั้งหมด ค้นหา และกรองข้อมูล
         */
        class ProductManager {
            constructor() {
                this.products = [];
                this.loadMockData();
            }

            loadMockData() {
                // ข้อมูลจำลอง (Mock Data)
                const rawData = [
                    { id: 1, name: "บะหมี่กึ่งสำเร็จรูป รสต้มยำกุ้ง (แพ็ค 10)", category: "food", desc: "รสแซ่บจี๊ดจ๊าดถึงใจ เส้นเหนียวนุ่ม", prices: [{ shop: "Big C", price: 58 }, { shop: "Lotus's", price: 60 }, { shop: "Shopee", price: 55 }] },
                    { id: 2, name: "น้ำปลาแท้ ตราปลาหมึก 700 มล.", category: "food", desc: "หมักธรรมชาติ กลิ่นหอม รสกลมกล่อม", prices: [{ shop: "Big C", price: 29 }, { shop: "Lotus's", price: 32 }, { shop: "Lazada", price: 35 }] },
                    { id: 3, name: "น้ำยาปรับผ้านุ่ม สูตรเข้มข้น", category: "household", desc: "หอมนาน 14 วัน ผ้านุ่มฟู", prices: [{ shop: "Big C", price: 65 }, { shop: "Watsons", price: 69 }, { shop: "Shopee", price: 49 }] },
                    { id: 4, name: "หูฟัง Bluetooth 5.0", category: "electronics", desc: "เสียงดี เบสหนัก ตัดเสียงรบกวน", prices: [{ shop: "Shopee", price: 299 }, { shop: "Lazada", price: 250 }, { shop: "Banana", price: 390 }] },
                    { id: 5, name: "เมาส์ไร้สาย Wireless Mouse", category: "electronics", desc: "จับถนัดมือ ประหยัดแบตเตอรี่", prices: [{ shop: "Advice", price: 199 }, { shop: "Shopee", price: 150 }] },
                    { id: 6, name: "ข้าวหอมมะลิ 5 กก.", category: "food", desc: "ข้าวใหม่ หอม นุ่ม อร่อย", prices: [{ shop: "Big C", price: 189 }, { shop: "Lotus's", price: 185 }] }
                ];

                // แปลงข้อมูลดิบ ให้เป็น Object ของ Class Product
                this.products = rawData.map(p => new Product(p.id, p.name, p.category, p.desc, p.prices));
            }

            getAll() { return this.products; }

            getById(id) { return this.products.find(p => p.id === id); }

            search(keyword, category = 'all') {
                const lowerKey = keyword.toLowerCase();
                return this.products.filter(p => {
                    const matchName = p.name.toLowerCase().includes(lowerKey);
                    const matchCat = category === 'all' || p.category === category;
                    return matchName && matchCat;
                });
            }
        }

        /**
         * 5. CLASS: UIManager
         * หน้าที่: ควบคุม HTML DOM, Events และการแสดงผลหน้าจอ
         */
        class UIManager {
            constructor(app) {
                this.app = app;
                this.bindEvents();
            }

            bindEvents() {
                // Event ปิด Modal ทั้งหมด
                document.querySelectorAll('.close-modal').forEach(btn => {
                    btn.addEventListener('click', () => this.closeAllModals());
                });

                // ปุ่มกรองหมวดหมู่
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        this.updateActiveFilter(e.target);
                        this.app.filterProducts(e.target.dataset.cat);
                    });
                });

                // ช่องค้นหา
                document.getElementById('searchInput').addEventListener('keyup', (e) => {
                    this.app.searchProducts(e.target.value);
                });

                // ลิงก์สลับ Login/Register
                document.getElementById('toRegister').onclick = () => { this.closeAllModals(); this.openModal('registerModal'); };
                document.getElementById('toLogin').onclick = () => { this.closeAllModals(); this.openModal('loginModal'); };
            }

            updateActiveFilter(targetBtn) {
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.classList.remove('bg-indigo-600', 'text-white');
                    btn.classList.add('bg-white', 'text-gray-600');
                });
                targetBtn.classList.remove('bg-white', 'text-gray-600');
                targetBtn.classList.add('bg-indigo-600', 'text-white');
            }

            renderProducts(productList) {
                const container = document.getElementById('productGrid');
                container.innerHTML = "";
                
                if (productList.length === 0) {
                    document.getElementById('emptyState').classList.remove('hidden');
                } else {
                    document.getElementById('emptyState').classList.add('hidden');
                    productList.forEach(product => {
                        // เรียกใช้ Method ของ Class Product
                        container.innerHTML += product.renderHTML();
                    });
                }
            }

            renderNavbar(user) {
                const nav = document.getElementById('navContainer');
                if (user) {
                    document.getElementById('welcomeSection').classList.remove('hidden');
                    document.getElementById('usernameDisplay').innerText = user.username;
                    nav.innerHTML = `
                        <div class="flex items-center gap-3">
                            <span class="text-indigo-100 text-sm hidden md:inline">${user.email}</span>
                            <button onclick="app.logout()" class="bg-red-500 hover:bg-red-600 text-white px-4 py-1.5 rounded-full text-sm font-bold shadow transition">
                                <i class="fas fa-sign-out-alt"></i> Logout
                            </button>
                        </div>
                    `;
                } else {
                    document.getElementById('welcomeSection').classList.add('hidden');
                    nav.innerHTML = `
                        <button onclick="app.ui.openModal('loginModal')" class="text-white hover:text-indigo-200 font-medium mr-4">Login</button>
                        <button onclick="app.ui.openModal('registerModal')" class="bg-white text-indigo-600 hover:bg-indigo-50 px-5 py-2 rounded-full font-bold shadow transition">Register</button>
                    `;
                }
            }

            openDetail(productId) {
                const product = this.app.productManager.getById(productId);
                if (!product) return;

                document.getElementById('detailTitle').innerText = product.name;
                document.getElementById('detailDesc').innerText = product.desc;
                document.getElementById('detailBestPrice').innerText = `฿${product.getMinPrice()}`;

                const style = product.getCategoryStyle();
                const iconDiv = document.getElementById('detailIcon');
                iconDiv.className = `w-full md:w-1/3 h-40 rounded-lg flex items-center justify-center text-6xl ${style.color}`;
                iconDiv.innerHTML = `<i class="fas ${style.icon}"></i>`;

                const tbody = document.getElementById('priceTableBody');
                tbody.innerHTML = "";
                
                // เรียงราคาจากน้อยไปมาก
                const sortedPrices = [...product.prices].sort((a, b) => a.price - b.price);
                const bestPrice = sortedPrices[0].price;

                sortedPrices.forEach(p => {
                    const isBest = p.price === bestPrice;
                    tbody.innerHTML += `
                        <tr class="hover:bg-gray-50 transition">
                            <td class="px-4 py-3 text-gray-700 font-medium">${p.shop}</td>
                            <td class="px-4 py-3 text-right ${isBest ? 'text-green-600 font-bold' : 'text-gray-900'}">฿${p.price}</td>
                            <td class="px-4 py-3 text-center">${isBest ? '<span class="bg-green-100 text-green-700 text-xs px-2 py-1 rounded-full">ถูกสุด</span>' : '-'}</td>
                        </tr>
                    `;
                });

                this.openModal('detailModal');
            }

            openModal(id) { document.getElementById(id).classList.remove('hidden'); }
            closeAllModals() {
                document.querySelectorAll('[id$="Modal"]').forEach(m => m.classList.add('hidden'));
            }
        }

        /**
         * 6. CLASS: App
         * หน้าที่: เป็น Main Controller เชื่อมโยงทุก Class เข้าด้วยกัน
         */
        class App {
            constructor() {
                // เริ่มต้นระบบย่อย
                this.db = new Database();
                this.auth = new AuthSystem(this.db);
                this.productManager = new ProductManager();
                this.ui = new UIManager(this); // ส่ง 'this' (App) ไปให้ UI ใช้เรียกกลับ
                
                this.currentCategory = 'all';
                this.currentSearch = '';

                this.init();
            }

            init() {
                // Render ครั้งแรก
                this.ui.renderNavbar(this.auth.currentUser);
                this.ui.renderProducts(this.productManager.getAll());

                // ผูก Events ของฟอร์ม (Form Bindings)
                this.bindAuthForms();
            }

            bindAuthForms() {
                document.getElementById('loginForm').onsubmit = (e) => {
                    e.preventDefault();
                    const u = e.target.username.value;
                    const p = e.target.password.value;
                    const res = this.auth.login(u, p);
                    
                    if (res.success) {
                        Swal.fire({ icon: 'success', title: 'สำเร็จ', text: 'เข้าสู่ระบบเรียบร้อย', timer: 1500, showConfirmButton: false }).then(() => window.location.reload());
                    } else {
                        Swal.fire({ icon: 'error', title: 'ผิดพลาด', text: res.message });
                    }
                };

                document.getElementById('registerForm').onsubmit = (e) => {
                    e.preventDefault();
                    const u = e.target.username.value;
                    const em = e.target.email.value;
                    const p = e.target.password.value;
                    const res = this.auth.register(u, em, p);

                    if (res.success) {
                        Swal.fire({ icon: 'success', title: 'สำเร็จ', text: 'สมัครสมาชิกแล้ว กรุณาเข้าสู่ระบบ' });
                        this.ui.closeAllModals();
                        this.ui.openModal('loginModal');
                    } else {
                        Swal.fire({ icon: 'warning', title: 'แจ้งเตือน', text: res.message });
                    }
                };
            }

            logout() {
                Swal.fire({
                    title: 'ยืนยันการออกจากระบบ?',
                    icon: 'question',
                    showCancelButton: true,
                    confirmButtonText: 'ใช่, ออกจากระบบ',
                    cancelButtonText: 'ยกเลิก'
                }).then((result) => {
                    if (result.isConfirmed) this.auth.logout();
                });
            }

            // Logic ประมวลผล Grid สินค้า
            refreshGrid() {
                const results = this.productManager.search(this.currentSearch, this.currentCategory);
                this.ui.renderProducts(results);
            }

            filterProducts(category) {
                this.currentCategory = category;
                this.refreshGrid();
            }

            searchProducts(keyword) {
                this.currentSearch = keyword;
                this.refreshGrid();
            }
        }

        // --- Start Application (เริ่มทำงาน) ---
        const app = new App();

    </script>
</body>
</html>
