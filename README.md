<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechPulse PC - Premium Gaming & Workstation PCs</title>
    <link rel="icon" type="image/x-icon" href="/static/favicon.ico">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3a86ff',
                        secondary: '#8338ec',
                        accent: '#ff006e',
                        dark: '#1a1a2e',
                    }
                }
            }
        }
    </script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;700&family=Poppins:wght@300;400;600&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f8f9fa;
        }
        
        .hero-gradient {
            background: linear-gradient(135deg, rgba(58,134,255,0.15) 0%, rgba(131,56,236,0.15) 100%);
        }
        
        .font-tech {
            font-family: 'Orbitron', sans-serif;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">
    <!-- Navigation -->
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i data-feather="cpu" class="text-primary h-8 w-8"></i>
                <span class="font-tech text-2xl font-bold text-dark">TechPulse<span class="text-primary">PC</span></span>
            </div>
            
            <div class="hidden md:flex items-center space-x-8">
                <a href="#systems" class="text-dark hover:text-primary transition duration-300">Systems</a>
                <a href="#components" class="text-dark hover:text-primary transition duration-300">Components</a>
                <a href="#services" class="text-dark hover:text-primary transition duration-300">Services</a>
                <a href="#about" class="text-dark hover:text-primary transition duration-300">About</a>
                <a href="#contact" class="px-4 py-2 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300">Contact Us</a>
            </div>
            
            <button class="md:hidden focus:outline-none" id="mobile-menu-button">
                <i data-feather="menu" class="h-6 w-6"></i>
            </button>
        </div>
        
        <!-- Mobile Menu -->
        <div class="md:hidden hidden bg-white w-full px-4 py-2 shadow-md" id="mobile-menu">
            <div class="flex flex-col space-y-3">
                <a href="#systems" class="text-dark hover:text-primary py-2">Systems</a>
                <a href="#components" class="text-dark hover:text-primary py-2">Components</a>
                <a href="#services" class="text-dark hover:text-primary py-2">Services</a>
                <a href="#about" class="text-dark hover:text-primary py-2">About</a>
                <a href="#contact" class="px-4 py-2 bg-primary text-white rounded-full text-center">Contact</a>
            </div>
        </div>
    </nav>
    
    <!-- Hero Section -->
    <section class="hero-gradient py-20">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-10 md:mb-0">
                <h1 class="font-tech text-4xl md:text-6xl font-bold text-dark mb-4">
                    Power Your <span class="text-primary">Dream</span> Setup
                </h1>
                <p class="text-lg text-gray-600 mb-8">
                    Custom-built gaming PCs and workstations tailored to your needs. 
                    Premium components, expert assembly, and unbeatable performance.
                </p>
                <div class="flex flex-col sm:flex-row space-y-3 sm:space-y-0 sm:space-x-4">
                    <a href="#systems" class="px-6 py-3 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300 text-center font-medium">
                        Shop Now
                    </a>
                    <a href="#contact" class="px-6 py-3 border-2 border-primary text-primary rounded-full hover:bg-primary hover:text-white transition duration-300 text-center font-medium">
                        Custom Build
                    </a>
                </div>
            </div>
            <div class="md:w-1/2 flex justify-center">
                <img src="http://static.photos/technology/1024x576/42" alt="Premium Gaming PC" class="rounded-lg shadow-xl max-w-full h-auto">
            </div>
        </div>
    </section>
    
    <!-- Featured Systems -->
    <section id="systems" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-4">Featured Systems</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    Our most popular builds, ready to ship or customize to your exact specifications
                </p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- PC 1 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <div class="h-48 bg-gray-200 flex items-center justify-center">
                        <img src="http://static.photos/gaming/640x360/101" alt="Vortex Gaming PC" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="font-tech text-xl font-bold text-dark">Vortex XT</h3>
                            <span class="bg-primary bg-opacity-10 text-primary px-3 py-1 rounded-full text-sm font-medium">BEST SELLER</span>
                        </div>
                        <p class="text-gray-600 mb-4">High-performance gaming rig with RTX 4080 and liquid cooling</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-dark text-xl">$2,499</span>
                            <button class="px-4 py-2 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300 text-sm">
                                Configure
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- PC 2 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <div class="h-48 bg-gray-200 flex items-center justify-center">
                        <img src="http://static.photos/workspace/640x360/102" alt="Titan Workstation" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="font-tech text-xl font-bold text-dark">Titan Pro</h3>
                            <span class="bg-secondary bg-opacity-10 text-secondary px-3 py-1 rounded-full text-sm font-medium">NEW</span>
                        </div>
                        <p class="text-gray-600 mb-4">Professional workstation for creators and developers</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-dark text-xl">$3,299</span>
                            <button class="px-4 py-2 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300 text-sm">
                                Configure
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- PC 3 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <div class="h-48 bg-gray-200 flex items-center justify-center">
                        <img src="http://static.photos/minimal/640x360/103" alt="Nova Mini" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="font-tech text-xl font-bold text-dark">Nova Mini</h3>
                            <span class="bg-accent bg-opacity-10 text-accent px-3 py-1 rounded-full text-sm font-medium">COMPACT</span>
                        </div>
                        <p class="text-gray-600 mb-4">Powerful small form factor PC with big performance</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-dark text-xl">$1,799</span>
                            <button class="px-4 py-2 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300 text-sm">
                                Configure
                            </button>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <a href="#" class="inline-flex items-center text-primary font-medium">
                    View All Systems <i data-feather="arrow-right" class="ml-2 h-4 w-4"></i>
                </a>
            </div>
        </div>
    </section>
    
    <!-- Components Section -->
    <section id="components" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-4">Premium Components</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    Hand-selected components from top manufacturers for maximum performance and reliability
                </p>
            </div>
            
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="cpu" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Processors</span>
                </div>
                
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="box" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Graphics Cards</span>
                </div>
                
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="hard-drive" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Storage</span>
                </div>
                
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="memory" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Memory</span>
                </div>
                
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="motherboard" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Motherboards</span>
                </div>
                
                <div class="bg-white p-4 rounded-lg shadow-sm hover:shadow-md transition duration-300 flex flex-col items-center">
                    <div class="h-16 w-16 mb-3 flex items-center justify-center">
                        <i data-feather="battery" class="text-primary h-8 w-8"></i>
                    </div>
                    <span class="text-sm font-medium text-center">Power Supplies</span>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Services Section -->
    <section id="services" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-4">Our Services</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    Beyond just building PCs - we're your complete tech solution
                </p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition duration-300">
                    <div class="w-16 h-16 bg-primary bg-opacity-10 rounded-full flex items-center justify-center mb-6">
                        <i data-feather="settings" class="text-primary h-8 w-8"></i>
                    </div>
                    <h3 class="font-bold text-xl text-dark mb-3">Custom Builds</h3>
                    <p class="text-gray-600">
                        Tell us your needs and budget, and we'll design the perfect system just for you.
                    </p>
                </div>
                
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition duration-300">
                    <div class="w-16 h-16 bg-secondary bg-opacity-10 rounded-full flex items-center justify-center mb-6">
                        <i data-feather="tool" class="text-secondary h-8 w-8"></i>
                    </div>
                    <h3 class="font-bold text-xl text-dark mb-3">Optimization</h3>
                    <p class="text-gray-600">
                        Fine-tuned performance for gaming, content creation, or professional workloads.
                    </p>
                </div>
                
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition duration-300">
                    <div class="w-16 h-16 bg-accent bg-opacity-10 rounded-full flex items-center justify-center mb-6">
                        <i data-feather="shield" class="text-accent h-8 w-8"></i>
                    </div>
                    <h3 class="font-bold text-xl text-dark mb-3">Extended Warranty</h3>
                    <p class="text-gray-600">
                        Peace of mind with our comprehensive support and warranty options.
                    </p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- About Section -->
    <section id="about" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-10 md:mb-0 md:pr-10">
                    <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-6">Why Choose TechPulse PC</h2>
                    <p class="text-gray-600 mb-6">
                        Founded by passionate PC enthusiasts, we combine technical expertise with a commitment to quality. Every system we build undergoes rigorous testing to ensure it meets our high standards.
                    </p>
                    <ul class="space-y-3">
                        <li class="flex items-start">
                            <i data-feather="check-circle" class="text-primary mr-3 mt-1"></i>
                            <span class="text-gray-700">Hand-built by certified technicians</span>
                        </li>
                        <li class="flex items-start">
                            <i data-feather="check-circle" class="text-primary mr-3 mt-1"></i>
                            <span class="text-gray-700">48-hour burn-in testing for all systems</span>
                        </li>
                        <li class="flex items-start">
                            <i data-feather="check-circle" class="text-primary mr-3 mt-1"></i>
                            <span class="text-gray-700">No bloatware - clean OS installation</span>
                        </li>
                        <li class="flex items-start">
                            <i data-feather="check-circle" class="text-primary mr-3 mt-1"></i>
                            <span class="text-gray-700">Lifetime technical support</span>
                        </li>
                    </ul>
                </div>
                <div class="md:w-1/2">
                    <img src="http://static.photos/workspace/1024x576/104" alt="Tech workshop" class="rounded-lg shadow-lg w-full">
                </div>
            </div>
        </div>
    </section>
    
    <!-- Testimonials -->
    <section class="py-16 bg-primary bg-opacity-5">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-4">What Our Customers Say</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    Don't just take our word for it - hear from our satisfied customers
                </p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <div class="flex items-center mb-4">
                        <div class="h-12 w-12 rounded-full bg-gray-200 overflow-hidden mr-4">
                            <img src="http://static.photos/people/200x200/201" alt="Alex Johnson" class="h-full w-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-bold text-dark">Alex Johnson</h4>
                            <div class="flex text-yellow-400">
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">
                        "My Vortex XT arrived faster than expected and the performance is incredible. The cable management is artwork - you can tell these guys care about their craft."
                    </p>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <div class="flex items-center mb-4">
                        <div class="h-12 w-12 rounded-full bg-gray-200 overflow-hidden mr-4">
                            <img src="http://static.photos/people/200x200/202" alt="Sarah Miller" class="h-full w-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-bold text-dark">Sarah Miller</h4>
                            <div class="flex text-yellow-400">
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">
                        "As a video editor, I needed a machine that could handle 8K footage. The Titan Pro has exceeded all my expectations. Their support team helped optimize it for my workflow."
                    </p>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <div class="flex items-center mb-4">
                        <div class="h-12 w-12 rounded-full bg-gray-200 overflow-hidden mr-4">
                            <img src="http://static.photos/people/200x200/203" alt="Mike Chen" class="h-full w-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-bold text-dark">Mike Chen</h4>
                            <div class="flex text-yellow-400">
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                                <i data-feather="star" class="h-4 w-4 fill-current"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">
                        "The Nova Mini is perfect for my small apartment. It's silent when I'm working but handles all my games at max settings. Couldn't be happier with my purchase."
                    </p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- CTA Section -->
    <section class="py-16 bg-dark text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="font-tech text-3xl md:text-4xl font-bold mb-6">Ready to Build Your Dream PC?</h2>
            <p class="text-gray-300 max-w-2xl mx-auto mb-8">
                Whether you need a gaming powerhouse, content creation workstation, or compact HTPC - we'll make it happen.
            </p>
            <a href="#contact" class="inline-block px-8 py-3 bg-primary hover:bg-opacity-90 rounded-full font-medium transition duration-300">
                Get Started Now
            </a>
        </div>
    </section>
    
    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row">
                <div class="md:w-1/2 mb-10 md:mb-0 md:pr-10">
                    <h2 class="font-tech text-3xl md:text-4xl font-bold text-dark mb-6">Let's Talk</h2>
                    <p class="text-gray-600 mb-8">
                        Have questions about our systems or services? Fill out the form and our team will get back to you within 24 hours.
                    </p>
                    
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mr-4 mt-1">
                                <i data-feather="mail" class="text-primary"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-dark">Email</h4>
                                <p class="text-gray-600">support@techpulsepc.com</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mr-4 mt-1">
                                <i data-feather="phone" class="text-primary"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-dark">Phone</h4>
                                <p class="text-gray-600">1-800-TECH-PC</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mr-4 mt-1">
                                <i data-feather="clock" class="text-primary"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-dark">Hours</h4>
                                <p class="text-gray-600">Mon-Fri: 9AM - 6PM EST</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-1/2">
                    <form class="bg-gray-50 p-8 rounded-lg shadow-sm">
                        <div class="mb-6">
                            <label for="name" class="block text-gray-700 font-medium mb-2">Name</label>
                            <input type="text" id="name" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent">
                        </div>
                        
                        <div class="mb-6">
                            <label for="email" class="block text-gray-700 font-medium mb-2">Email</label>
                            <input type="email" id="email" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent">
                        </div>
                        
                        <div class="mb-6">
                            <label for="subject" class="block text-gray-700 font-medium mb-2">Subject</label>
                            <select id="subject" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent">
                                <option>General Inquiry</option>
                                <option>Custom Build Request</option>
                                <option>Support Question</option>
                                <option>Order Status</option>
                            </select>
                        </div>
                        
                        <div class="mb-6">
                            <label for="message" class="block text-gray-700 font-medium mb-2">Message</label>
                            <textarea id="message" rows="4" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent"></textarea>
                        </div>
                        
                        <button type="submit" class="w-full px-6 py-3 bg-primary text-white rounded-full hover:bg-opacity-90 transition duration-300 font-medium">
                            Send Message
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Footer -->
    <footer class="bg-dark text-gray-300 py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i data-feather="cpu" class="text-primary h-6 w-6"></i>
                        <span class="font-tech text-xl font-bold text-white">TechPulse<span class="text-primary">PC</span></span>
                    </div>
                    <p class="mb-4">
                        Premium custom PCs for gamers, creators, and professionals.
                    </p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition duration-300">
                            <i data-feather="facebook" class="h-5 w-5"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white transition duration-300">
                            <i data-feather="twitter" class="h-5 w-5"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white transition duration-300">
                            <i data-feather="instagram" class="h-5 w-5"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white transition duration-300">
                            <i data-feather="youtube" class="h-5 w-5"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-white font-bold mb-4">Shop</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition duration-300">Gaming PCs</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Workstations</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Small Form Factor</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Prebuilt Systems</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Components</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-white font-bold mb-4">Support</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition duration-300">Contact Us</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">FAQs</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Shipping Policy</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Returns & Warranty</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Build Guides</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-white font-bold mb-4">Company</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition duration-300">About Us</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Reviews</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Blog</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Careers</a></li>
                        <li><a href="#" class="hover:text-white transition duration-300">Press</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="pt-8 border-t border-gray-700 flex flex-col md:flex-row justify-between items-center">
                <p class="mb-4 md:mb-0">
                    &copy; 2023 TechPulse PC. All rights reserved.
                </p>
                <div class="flex space-x-6">
                    <a href="#" class="hover:text-white transition duration-300">Privacy Policy</a>
                    <a href="#" class="hover:text-white transition duration-300">Terms of Service</a>
                    <a href="#" class="hover:text-white transition duration-300">Cookie Policy</a>
                </div>
            </div>
        </div>
    </footer>
    
    <script>
        // Mobile menu toggle
        document.getElementById('mobile-menu-button').addEventListener('click', function() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        });
        
        // Initialize Feather Icons
        feather.replace();
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    targetElement.scrollIntoView({
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    const mobileMenu = document.getElementById('mobile-menu');
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
    </script>
</body>
</html>