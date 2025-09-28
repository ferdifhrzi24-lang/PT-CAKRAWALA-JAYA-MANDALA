<!DOCTYPE html>
<html lang="en">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PT. Cakrawala Jaya Mandala - Construction & Mining Experts</title>
    <meta name="description" content=PT. Cakrawala Jaya Mandala – A leading provider of construction, mining, and mining transportation services with years of experience in the industry">
    <meta name="keywords" content="construction, mining, transportation, infrastructure, heavy equipment, mining services">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: "#1e40af",
                        secondary: "#0c4a6e",
                        accent: "#ea580c",
                        neutral: "#1f2937"
                    }
                }
            }
        }
    </script>
</head>
<body class="min-h-screen bg-gray-50">
    <!-- Header & Navigation -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <nav class="container mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <div class="flex items-center">
                    <div class="w-12 h-12 bg-primary rounded-full flex items-center justify-center text-white font-bold text-xl mr-3">
                        CJM
                    </div>
                    <span class="text-xl font-bold text-neutral">PT. Cakrawala Jaya Mandala</span>
                </div>
                
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="text-neutral hover:text-primary transition-colors font-medium">Home</a>
                    <a href="#about" class="text-neutral hover:text-primary transition-colors font-medium">About</a>
                    <a href="#services" class="text-neutral hover:text-primary transition-colors font-medium">Services</a>
                    <a href="#projects" class="text-neutral hover:text-primary transition-colors font-medium">Projects</a>
                    <a href="#contact" class="text-neutral hover:text-primary transition-colors font-medium">Contact</a>
                </div>
                
                <button class="md:hidden text-neutral">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="relative bg-gradient-to-r from-primary to-secondary text-white py-20">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto text-center">
                <h1 class="text-4xl md:text-5xl font-bold mb-6">Building Indonesia's Future</h1>
                <p class="text-xl mb-8">construction,expert mining and transportation services experts with industry excellence</p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <button class="bg-accent hover:bg-orange-700 text-white px-8 py-3 rounded-lg font-semibold transition-colors">
                        Our Projects
                    </button>
                    <button class="border-2 border-white hover:bg-white hover:text-primary px-8 py-3 rounded-lg font-semibold transition-colors">
                        Contact Us
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-neutral mb-4">About Our Company</h2>
                <div class="w-20 h-1 bg-accent mx-auto"></div>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div>
                    <h3 class="text-2xl font-bold text-neutral mb-6">Excellence in Construction & Mining</h3>
                    <p class="text-gray-600 mb-6">
                        PT. Cakrawala Jaya Mandala has been a trusted partner in Indonesia's infrastructure development since 2025. 
                        We specialize in delivering comprehensive solutions for construction projects, mining operations, and heavy 
                        equipment transportation.
                    </p>
                    <p class="text-gray-600 mb-8">
                        Our team of experienced professionals and state-of-the-art equipment ensures that every project meets 
                        the highest standards of quality, safety, and environmental responsibility.
                    </p>
                    
                    <div class="grid grid-cols-2 gap-6">
                        <div class="text-center">
                            <div class="text-4xl font-bold text-primary mb-2">20+</div>
                            <div class="text-gray-600">Years Experience</div>
                        </div>
                        <div class="text-center">
                            <div class="text-4xl font-bold text-primary mb-2">150+</div>
                            <div class="text-gray-600">Projects Completed</div>
                        </div>
                        <div class="text-center">
                            <div class="text-4xl font-bold text-primary mb-2">50+</div>
                            <div class="text-gray-600">Expert Team</div>
                        </div>
                        <div class="text-center">
                            <div class="text-4xl font-bold text-primary mb-2">24/7</div>
                            <div class="text-gray-600">Support</div>
                        </div>
                    </div>
                </div>
                
                <div class="relative">
                    <img 
                        src="https://picsum.photos/600/400?random=1" 
                        alt="Construction site with heavy equipment" 
                        class="rounded-lg shadow-xl"
                        loading="lazy"
                    >
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 bg-gray-100">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-neutral mb-4">Our Services</h2>
                <div class="w-20 h-1 bg-accent mx-auto"></div>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-white p-8 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <div class="w-16 h-16 bg-primary rounded-full flex items-center justify-center text-white text-2xl mb-6">
                        <i class="fas fa-hard-hat"></i>
                    </div>
                    <h3 class="text-xl font-bold text-neutral mb-4">Construction Services</h3>
                    <p class="text-gray-600">
                        Comprehensive construction solutions including civil works, building construction, 
                        infrastructure development, and project management services.
                    </p>
                </div>
                
                <div class="bg-white p-8 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <div class="w-16 h-16 bg-primary rounded-full flex items-center justify-center text-white text-2xl mb-6">
                        <i class="fas fa-mountain"></i>
                    </div>
                    <h3 class="text-xl font-bold text-neutral mb-4">Mining Operations</h3>
                    <p class="text-gray-600">
                        Expert mining services including exploration, extraction, processing, and 
                        environmental management for various mineral resources.
                    </p>
                </div>
                
                <div class="bg-white p-8 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <div class="w-16 h-16 bg-primary rounded-full flex items-center justify-center text-white text-2xl mb-6">
                        <i class="fas fa-truck-moving"></i>
                    </div>
                    <h3 class="text-xl font-bold text-neutral mb-4">Mining Transportation</h3>
                    <p class="text-gray-600">
                        Specialized heavy equipment transportation and logistics services for mining 
                        operations, ensuring safe and efficient material handling.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-neutral mb-4">Featured Projects</h2>
                <div class="w-20 h-1 bg-accent mx-auto"></div>
            </div>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="group relative overflow-hidden rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <img 
                        src="https://picsum.photos/400/300?random=2" 
                        alt="Infrastructure construction project" 
                        class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                        loading="lazy"
                    >
                    <div class="absolute inset-0 bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity flex items-end">
                        <div class="p-6 text-white">
                            <h3 class="text-xl font-bold mb-2">Jakarta Highway Expansion</h3>
                            <p>15km highway construction with advanced engineering solutions</p>
                        </div>
                    </div>
                </div>
                
                <div class="group relative overflow-hidden rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <img 
                        src="https://picsum.photos/400/300?random=3" 
                        alt="Mining operation site" 
                        class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                        loading="lazy"
                    >
                    <div class="absolute inset-0 bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity flex items-end">
                        <div class="p-6 text-white">
                            <h3 class="text-xl font-bold mb-2">Borneo Coal Mining</h3>
                            <p>Large-scale coal mining operation with environmental compliance</p>
                        </div>
                    </div>
                </div>
                
                <div class="group relative overflow-hidden rounded-lg shadow-md hover:shadow-xl transition-shadow">
                    <img 
                        src="https://picsum.photos/400/300?random=4" 
                        alt="Heavy equipment transportation" 
                        class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                        loading="lazy"
                    >
                    <div class="absolute inset-0 bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity flex items-end">
                        <div class="p-6 text-white">
                            <h3 class="text-xl font-bold mb-2">Equipment Logistics</h3>
                            <p>Specialized transportation of mining equipment across Indonesia</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <button class="bg-primary hover:bg-blue-800 text-white px-8 py-3 rounded-lg font-semibold transition-colors">
                    View All Projects
                </button>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-gray-100">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-neutral mb-4">Contact Us</h2>
                <div class="w-20 h-1 bg-accent mx-auto"></div>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12">
                <div>
                    <h3 class="text-2xl font-bold text-neutral mb-6">Get In Touch</h3>
                    <p class="text-gray-600 mb-8">
                        Interested in our services? Contact us today to discuss how we can support your 
                        construction, mining, or transportation needs.
                    </p>
                    
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="w-10 h-10 bg-primary rounded-full flex items-center justify-center text-white mr-4">
                                <i class="fas fa-map-marker-alt"></i>
                            </div>
                            <div>
                                <h4 class="font-semibold text-neutral">Address</h4>
                                <p class="text-gray-600">Jl. Industri Raya No. 123, Jakarta Selatan, Indonesia</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="w-10 h-10 bg-primary rounded-full flex items-center justify-center text-white mr-4">
                                <i class="fas fa-phone"></i>
                            </div>
                            <div>
                                <h4 class="font-semibold text-neutral">Phone</h4>
                                <p class="text-gray-600">+62 21 1234 5678</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="w-10 h-10 bg-primary rounded-full flex items-center justify-center text-white mr-4">
                                <i class="fas fa-envelope"></i>
                            </div>
                            <div>
                                <h4 class="font-semibold text-neutral">Email</h4>
                                <p class="text-gray-600">info@cakrawalajayamandala.co.id</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="bg-white p-8 rounded-lg shadow-md">
                    <form class="space-y-6">
                        <div class="grid md:grid-cols-2 gap-6">
                            <div>
                                <label for="name" class="block text-sm font-medium text-gray-700 mb-2">Full Name</label>
                                <input type="text" id="name" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent">
                            </div>
                            <div>
                                <label for="email" class="block text-sm font-medium text-gray-700 mb-2">Email Address</label>
                                <input type="email" id="email" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent">
                            </div>
                        </div>
                        
                        <div>
                            <label for="subject" class="block text-sm font-medium text-gray-700 mb-2">Subject</label>
                            <input type="text" id="subject" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent">
                        </div>
                        
                        <div>
                            <label for="message" class="block text-sm font-medium text-gray-700 mb-2">Message</label>
                            <textarea id="message" rows="5" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"></textarea>
                        </div>
                        
                        <button type="submit" class="w-full bg-primary hover:bg-blue-800 text-white py-3 rounded-lg font-semibold transition-colors">
                            Send Message
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-neutral text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-xl font-bold mb-6">PT. Cakrawala Jaya Mandala</h3>
                    <p class="text-gray-300 mb-6">
                        Building Indonesia's infrastructure with excellence, safety, and environmental responsibility.
                    </p>
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 bg-primary rounded-full flex items-center justify-center hover:bg-blue-700 transition-colors">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-primary rounded-full flex items-center justify-center hover:bg-blue-700 transition-colors">
                            <i class="fab fa-twitter"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-primary rounded-full flex items-center justify-center hover:bg-blue-700 transition-colors">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-primary rounded-full flex items-center justify-center hover:bg-blue-700 transition-colors">
                            <i class="fab fa-instagram"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-lg font-semibold mb-6">Quick Links</h4>
                    <ul class="space-y-3">
                        <li><a href="#home" class="text-gray-300 hover:text-white transition-colors">Home</a></li>
                        <li><a href="#about" class="text-gray-300 hover:text-white transition-colors">About Us</a></li>
                        <li><a href="#services" class="text-gray-300 hover:text-white transition-colors">Services</a></li>
                        <li><a href="#projects" class="text-gray-300 hover:text-white transition-colors">Projects</a></li>
                        <li><a href="#contact" class="text-gray-300 hover:text-white transition-colors">Contact</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-semibold mb-6">Services</h4>
                    <ul class="space-y-3">
                        <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Construction</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Mining Operations</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Transportation</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Project Management</a></li>
                        <li><a href="#" class="text-gray-300 hover:text-white transition-colors">Consulting</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-semibold mb-6">Newsletter</h4>
                    <p class="text-gray-300 mb-4">Subscribe to our newsletter for updates</p>
                    <form class="flex">
                        <input type="email" placeholder="Your email" class="flex-1 px-4 py-2 rounded-l-lg text-gray-800">
                        <button type="submit" class="bg-accent hover:bg-orange-700 px-4 py-2 rounded-r-lg transition-colors">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </form>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-12 pt-8 text-center text-gray-400">
                <p>&copy; 2023 PT. Cakrawala Jaya Mandala. All rights reserved.</p>
            </div>
        </div>
    </footer>
    
    <script>
        // Navigation smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Form submission handling
        const contactForm = document.querySelector('form');
        if (contactForm) {
            contactForm.addEventListener('submit', function(e) {
                e.preventDefault();
                alert('Thank you for your message! We will contact you soon.');
                this.reset();
            });
        }

        // Newsletter form
        const newsletterForm = document.querySelector('footer form');
        if (newsletterForm) {
            newsletterForm.addEventListener('submit', function(e) {
                e.preventDefault();
                alert('Thank you for subscribing to our newsletter!');
                this.querySelector('input').value = '';
            });
        }
    </script>
</body>
</html># PT-CAKRAWALA-JAYA-MANDALA
