<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jerry Jones Landscaping | Lake Oswego</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@300;400;600&display=swap');
        
        body { font-family: 'Inter', sans-serif; }
        h1, h2, h3 { font-family: 'Playfair Display', serif; }
        
        .hero-gradient {
            background: linear-gradient(rgba(17, 24, 39, 0.7), rgba(17, 24, 39, 0.7)), 
                        url('https://images.unsplash.com/photo-1589923188900-85dae523342b?ixlib=rb-4.0.3&auto=format&fit=crop&w=2000&q=80');
            background-size: cover;
            background-position: center;
        }

        .text-earth-green { color: #2d5a27; }
        .bg-earth-green { background-color: #2d5a27; }
        .bg-earth-brown { background-color: #4a3728; }
        .text-charcoal { color: #1a1a1a; }
    </style>
</head>
<body class="bg-stone-50 text-gray-800">

    <!-- Navigation -->
    <nav class="flex justify-between items-center py-6 px-8 md:px-16 bg-white shadow-sm sticky top-0 z-50">
        <div class="text-2xl font-bold text-earth-green">JERRY JONES <span class="text-gray-800 italic font-light">Landscaping</span></div>
        <div class="hidden md:flex gap-8 font-medium">
            <a href="#services" class="hover:text-earth-green transition">Services</a>
            <a href="#about" class="hover:text-earth-green transition">About</a>
            <a href="tel:+15035166058" class="bg-earth-green text-white px-6 py-2 rounded-full hover:bg-emerald-900 transition">+1 (503) 516-6058</a>
        </div>
    </nav>

    <!-- Hero -->
    <header class="hero-gradient h-[80vh] flex items-center justify-center text-center text-white px-4">
        <div class="max-w-3xl">
            <h1 class="text-5xl md:text-7xl mb-6">Crafting Nature's Beauty in Lake Oswego</h1>
            <p class="text-xl mb-8 font-light text-stone-200">Professional, reliable landscaping solutions tailored to your unique outdoor vision.</p>
            <a href="tel:+15035166058" class="inline-block bg-earth-brown hover:bg-stone-800 text-white px-10 py-4 rounded-lg text-lg transition duration-300">Get a Free Estimate</a>
        </div>
    </header>

    <!-- Services -->
    <section id="services" class="py-20 px-8 md:px-16 bg-white">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-4xl text-center text-charcoal mb-16">Our Expert Services</h2>
            <div class="grid md:grid-cols-3 gap-10">
                <div class="p-8 border-t-4 border-earth-green bg-stone-50 hover:shadow-xl transition rounded-b-lg">
                    <i class="fas fa-seedling text-3xl text-earth-green mb-4"></i>
                    <h3 class="text-2xl mb-3">Lawn Maintenance</h3>
                    <p class="text-gray-600">Precise mowing, edging, and seasonal cleanup to keep your lawn pristine year-round.</p>
                </div>
                <div class="p-8 border-t-4 border-earth-brown bg-stone-50 hover:shadow-xl transition rounded-b-lg">
                    <i class="fas fa-tools text-3xl text-earth-brown mb-4"></i>
                    <h3 class="text-2xl mb-3">Hardscaping</h3>
                    <p class="text-gray-600">Custom paver patios, retaining walls, and walkways built to last and impress.</p>
                </div>
                <div class="p-8 border-t-4 border-green-800 bg-stone-50 hover:shadow-xl transition rounded-b-lg">
                    <i class="fas fa-leaf text-3xl text-green-800 mb-4"></i>
                    <h3 class="text-2xl mb-3">Garden Design</h3>
                    <p class="text-gray-600">Plant selection and landscape architecture that thrives in the Pacific Northwest climate.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact CTA -->
    <section class="py-20 bg-earth-green text-white text-center px-4">
        <div class="max-w-2xl mx-auto">
            <h2 class="text-4xl mb-6">Ready to transform your garden?</h2>
            <p class="text-lg mb-10 opacity-90">Serving Lake Oswego and surrounding areas with excellence since 2005.</p>
            <a href="tel:+15035166058" class="bg-white text-earth-green px-12 py-5 rounded-full font-bold text-xl hover:bg-stone-100 transition shadow-lg">
                <i class="fas fa-phone mr-3"></i> Call +1 (503) 516-6058
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black text-gray-400 py-10 px-8 text-center">
        <p>&copy; 2023 Jerry Jones Landscaping. All Rights Reserved.</p>
        <p class="mt-2 text-sm">Serving Lake Oswego, OR</p>
    </footer>

    <script>
        // Smooth scroll for nav links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
