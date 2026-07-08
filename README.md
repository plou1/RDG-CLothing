<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RDG Clothing | Premium Streetwear</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root { --accent: #E50914; }
        body { background-color: #0a0a0a; color: white; font-family: 'Inter', sans-serif; }
        .bg-accent { background-color: var(--accent); }
        .text-accent { color: var(--accent); }
        .glass { background: rgba(255, 255, 255, 0.05); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.1); }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
            <h1 class="text-2xl font-bold tracking-tighter">RDG<span class="text-accent">CLOTHING</span></h1>
            <div class="hidden md:flex space-x-8 font-medium">
                <a href="#home" class="hover:text-accent">Home</a>
                <a href="#shop" class="hover:text-accent">Shop</a>
                <a href="#about" class="hover:text-accent">About</a>
                <a href="#contact" class="hover:text-accent">Contact</a>
            </div>
            <button id="cartBtn" class="relative"><i class="fa-solid fa-cart-shopping text-xl"></i><span id="cartCount" class="absolute -top-2 -right-2 bg-accent text-xs rounded-full w-4 h-4 text-center">0</span></button>
        </div>
    </nav>

    <!-- Hero -->
    <section id="home" class="h-screen flex items-center justify-center bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1523381210434-271e8be1f52b?auto=format&fit=crop&q=80&w=2000');">
        <div class="text-center bg-black/50 p-10 rounded-xl">
            <h2 class="text-6xl font-black uppercase mb-4">Built Different.</h2>
            <p class="text-xl mb-8">Wear Confidence. Elevate your aesthetic.</p>
            <a href="#shop" class="bg-accent px-8 py-3 rounded-full font-bold hover:scale-105 transition">SHOP NOW</a>
        </div>
    </section>

    <!-- Shop Grid -->
    <section id="shop" class="max-w-7xl mx-auto px-4 py-20">
        <h3 class="text-4xl font-bold mb-12 text-center">New Arrivals</h3>
        <div id="productGrid" class="grid grid-cols-1 md:grid-cols-4 gap-8"></div>
    </section>

    <!-- About Section -->
    <section id="about" class="bg-white/5 py-20">
        <div class="max-w-4xl mx-auto px-4 text-center">
            <h3 class="text-4xl font-bold mb-8">About RDG Clothing</h3>
            <p class="text-lg leading-relaxed mb-6">RDG Clothing represents the intersection of luxury and street culture. Our mission is to provide high-quality, durable streetwear that empowers self-expression.</p>
        </div>
    </section>

    <!-- Contact & Footer -->
    <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <h3 class="text-4xl font-bold mb-12 text-center">Contact Us</h3>
        <form class="max-w-lg mx-auto grid gap-4">
            <input type="text" placeholder="Name" class="p-3 bg-white/10 rounded w-full">
            <input type="email" placeholder="Email" class="p-3 bg-white/10 rounded w-full">
            <textarea placeholder="Message" class="p-3 bg-white/10 rounded w-full h-32"></textarea>
            <button class="bg-accent py-3 rounded font-bold">SEND MESSAGE</button>
        </form>
    </section>

    <footer class="py-12 border-t border-white/10 text-center">
        <p>&copy; 2026 RDG Clothing. All rights reserved.</p>
    </footer>

    <!-- Cart Modal -->
    <div id="cartModal" class="fixed inset-0 bg-black/80 hidden z-50 flex justify-end">
        <div class="w-full max-w-md bg-[#1a1a1a] p-8 h-full overflow-y-auto">
            <div class="flex justify-between items-center mb-8">
                <h3 class="text-2xl font-bold">Your Cart</h3>
                <button onclick="toggleCart()" class="text-2xl">&times;</button>
            </div>
            <div id="cartItems"></div>
            <div id="cartTotal" class="mt-8 border-t pt-4 font-bold text-xl"></div>
        </div>
    </div>

    <script>
        const products = [
            {id: 1, name: "RDG TATAGOS KABA Tee", price: 500, img: "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=400"},
            {id: 2, name: "Premium Street Hoodie", price: 1200, img: "https://images.unsplash.com/photo-1556821840-3a63f95609a7?auto=format&fit=crop&w=400"},
            {id: 3, name: "Essential Cargo Pants", price: 950, img: "https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?auto=format&fit=crop&w=400"},
            {id: 4, name: "Oversized Bomber Jacket", price: 2500, img: "https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=400"}
        ];

        let cart = JSON.parse(localStorage.getItem('cart')) || [];

        function updateUI() {
            const grid = document.getElementById('productGrid');
            grid.innerHTML = products.map(p => `
                <div class="glass p-4 rounded-xl group hover:border-accent transition">
                    <img src="${p.img}" class="w-full h-64 object-cover rounded mb-4">
                    <h4 class="font-bold text-lg">${p.name}</h4>
                    <p class="text-accent font-bold">₱${p.price}</p>
                    <button onclick="addToCart(${p.id})" class="w-full mt-4 bg-white text-black py-2 rounded hover:bg-accent hover:text-white transition">Add to Cart</button>
                </div>
            `).join('');
            
            const cartList = document.getElementById('cartItems');
            cartList.innerHTML = cart.map((p, i) => `
                <div class="flex justify-between mb-4 glass p-2 rounded">
                    <span>${p.name}</span>
                    <span>₱${p.price}</span>
                </div>
            `).join('');
            
            document.getElementById('cartCount').innerText = cart.length;
            document.getElementById('cartTotal').innerText = `Total: ₱${cart.reduce((sum, p) => sum + p.price, 0)}`;
        }

        function addToCart(id) {
            cart.push(products.find(p => p.id === id));
            localStorage.setItem('cart', JSON.stringify(cart));
            updateUI();
        }

        function toggleCart() {
            document.getElementById('cartModal').classList.toggle('hidden');
        }

        document.getElementById('cartBtn').addEventListener('click', toggleCart);
        updateUI();
    </script>
</body>
</html>
