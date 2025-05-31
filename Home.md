<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creative Designer Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #0f172a;
            color: #e2e8f0;
            scroll-behavior: smooth;
        }
        
        .hero-text {
            background: linear-gradient(90deg, #6366f1, #8b5cf6, #ec4899);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .project-card {
            transition: all 0.3s ease;
            transform: translateY(0);
        }
        
        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        
        .skill-bar {
            height: 6px;
            border-radius: 3px;
            background: linear-gradient(90deg, #6366f1, #8b5cf6);
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background: linear-gradient(90deg, #6366f1, #8b5cf6);
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
    </style>
</head>
<body class="min-h-screen">
    <!-- Navigation -->
    <nav class="fixed w-full bg-gray-900 bg-opacity-90 backdrop-blur-sm z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center">
                    <div class="flex-shrink-0">
                        <span class="text-2xl font-bold text-white">CD.</span>
                    </div>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-8">
                        <a href="#home" class="nav-link text-gray-300 hover:text-white px-3 py-2 text-sm font-medium">Home</a>
                        <a href="#about" class="nav-link text-gray-300 hover:text-white px-3 py-2 text-sm font-medium">About</a>
                        <a href="#work" class="nav-link text-gray-300 hover:text-white px-3 py-2 text-sm font-medium">Work</a>
                        <a href="#skills" class="nav-link text-gray-300 hover:text-white px-3 py-2 text-sm font-medium">Skills</a>
                        <a href="#contact" class="nav-link text-gray-300 hover:text-white px-3 py-2 text-sm font-medium">Contact</a>
                    </div>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-button" class="text-gray-300 hover:text-white focus:outline-none">
                        <i class="fas fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-gray-800">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Home</a>
                <a href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">About</a>
                <a href="#work" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Work</a>
                <a href="#skills" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Skills</a>
                <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Contact</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="pt-32 pb-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="flex flex-col md:flex-row items-center justify-between">
            <div class="md:w-1/2 mb-10 md:mb-0">
                <h1 class="text-4xl md:text-6xl font-bold mb-4">Hi, I'm <span class="hero-text">Alex</span></h1>
                <h2 class="text-2xl md:text-3xl font-semibold text-gray-400 mb-6">Graphic Designer & Visual Artist</h2>
                <p class="text-gray-400 mb-8 max-w-lg">I create stunning visual experiences that tell stories and captivate audiences. With a passion for design and attention to detail, I bring ideas to life through thoughtful aesthetics.</p>
                <div class="flex space-x-4">
                    <a href="#work" class="px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 rounded-full font-medium hover:opacity-90 transition duration-300">View My Work</a>
                    <a href="#contact" class="px-6 py-3 border border-gray-600 rounded-full font-medium hover:bg-gray-800 transition duration-300">Contact Me</a>
                </div>
                <div class="flex mt-8 space-x-4">
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300"><i class="fab fa-behance text-2xl"></i></a>
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300"><i class="fab fa-dribbble text-2xl"></i></a>
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300"><i class="fab fa-instagram text-2xl"></i></a>
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300"><i class="fab fa-linkedin text-2xl"></i></a>
                </div>
            </div>
            <div class="md:w-1/2 flex justify-center">
                <div class="relative w-64 h-64 md:w-80 md:h-80 lg:w-96 lg:h-96">
                    <div class="absolute inset-0 bg-gradient-to-br from-indigo-500 to-purple-600 rounded-full opacity-20 blur-xl"></div>
                    <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=688&q=80" 
                         alt="Designer portrait" 
                         class="relative z-10 w-full h-full object-cover rounded-full border-4 border-gray-800 floating">
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto bg-gray-800 bg-opacity-50 rounded-3xl my-10">
        <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">About <span class="hero-text">Me</span></h2>
            <div class="w-20 h-1 bg-gradient-to-r from-indigo-500 to-purple-600 mx-auto"></div>
        </div>
        <div class="flex flex-col md:flex-row items-center">
            <div class="md:w-1/3 mb-8 md:mb-0 flex justify-center">
                <div class="relative w-48 h-48 md:w-56 md:h-56">
                    <div class="absolute inset-0 bg-gradient-to-br from-indigo-500 to-purple-600 rounded-full opacity-20 blur-xl"></div>
                    <img src="https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=687&q=80" 
                         alt="Designer working" 
                         class="relative z-10 w-full h-full object-cover rounded-full border-4 border-gray-800">
                </div>
            </div>
            <div class="md:w-2/3 md:pl-12">
                <h3 class="text-2xl font-semibold mb-4">Creative Designer with 8+ Years of Experience</h3>
                <p class="text-gray-400 mb-6">I specialize in creating visually compelling designs that communicate brand messages effectively. My approach combines strategic thinking with artistic execution to deliver designs that are both beautiful and functional.</p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="flex items-start">
                        <div class="bg-indigo-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-palette text-indigo-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold mb-2">Visual Identity</h4>
                            <p class="text-gray-400 text-sm">Crafting unique brand identities that stand out in competitive markets.</p>
                        </div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-purple-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-mobile-alt text-purple-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold mb-2">UI/UX Design</h4>
                            <p class="text-gray-400 text-sm">Designing intuitive digital experiences that users love.</p>
                        </div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-pink-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-cubes text-pink-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold mb-2">3D Modeling</h4>
                            <p class="text-gray-400 text-sm">Creating stunning 3D visuals for products and marketing.</p>
                        </div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-blue-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-photo-video text-blue-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold mb-2">Motion Graphics</h4>
                            <p class="text-gray-400 text-sm">Bringing designs to life with captivating animations.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Work Section -->
    <section id="work" class="py-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">My <span class="hero-text">Portfolio</span></h2>
            <div class="w-20 h-1 bg-gradient-to-r from-indigo-500 to-purple-600 mx-auto"></div>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Project 1 -->
            <div class="project-card bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg">
                <div class="relative overflow-hidden h-64">
                    <img src="https://images.unsplash.com/photo-1467232004584-a241de8bcf5d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1169&q=80" 
                         alt="Brand Identity Project" 
                         class="w-full h-full object-cover transition duration-500 hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black to-transparent opacity-70"></div>
                    <div class="absolute bottom-0 left-0 p-6">
                        <h3 class="text-xl font-bold text-white">Nova Brand Identity</h3>
                        <p class="text-gray-300">Logo Design, Brand Guidelines</p>
                    </div>
                </div>
                <div class="p-6">
                    <p class="text-gray-400 mb-4">Complete brand identity for a tech startup, including logo, color palette, typography, and brand guidelines.</p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Logo Design</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Branding</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Typography</span>
                    </div>
                </div>
            </div>
            
            <!-- Project 2 -->
            <div class="project-card bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg">
                <div class="relative overflow-hidden h-64">
                    <img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1074&q=80" 
                         alt="Mobile App Design" 
                         class="w-full h-full object-cover transition duration-500 hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black to-transparent opacity-70"></div>
                    <div class="absolute bottom-0 left-0 p-6">
                        <h3 class="text-xl font-bold text-white">Zenith Mobile App</h3>
                        <p class="text-gray-300">UI/UX Design, Prototyping</p>
                    </div>
                </div>
                <div class="p-6">
                    <p class="text-gray-400 mb-4">User interface and experience design for a meditation and mindfulness mobile application.</p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">UI Design</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">UX Research</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Prototyping</span>
                    </div>
                </div>
            </div>
            
            <!-- Project 3 -->
            <div class="project-card bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg">
                <div class="relative overflow-hidden h-64">
                    <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" 
                         alt="Packaging Design" 
                         class="w-full h-full object-cover transition duration-500 hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black to-transparent opacity-70"></div>
                    <div class="absolute bottom-0 left-0 p-6">
                        <h3 class="text-xl font-bold text-white">Bloom Packaging</h3>
                        <p class="text-gray-300">Packaging Design, 3D Rendering</p>
                    </div>
                </div>
                <div class="p-6">
                    <p class="text-gray-400 mb-4">Sustainable packaging design for a luxury skincare line, including 3D renders and physical prototypes.</p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Packaging</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">3D Modeling</span>
                        <span class="px-3 py-1 bg-gray-700 rounded-full text-xs text-gray-300">Sustainability</span>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="text-center mt-12">
            <a href="#" class="inline-flex items-center px-6 py-3 border border-gray-600 rounded-full font-medium hover:bg-gray-800 transition duration-300">
                View All Projects
                <i class="fas fa-arrow-right ml-2"></i>
            </a>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto bg-gray-800 bg-opacity-50 rounded-3xl my-10">
        <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">My <span class="hero-text">Skills</span></h2>
            <div class="w-20 h-1 bg-gradient-to-r from-indigo-500 to-purple-600 mx-auto"></div>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
            <div>
                <h3 class="text-xl font-semibold mb-6">Design Skills</h3>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Adobe Photoshop</span>
                        <span class="text-gray-400">95%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 95%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Adobe Illustrator</span>
                        <span class="text-gray-400">90%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 90%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Figma</span>
                        <span class="text-gray-400">85%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 85%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Blender</span>
                        <span class="text-gray-400">80%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 80%"></div>
                    </div>
                </div>
            </div>
            
            <div>
                <h3 class="text-xl font-semibold mb-6">Other Skills</h3>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Brand Strategy</span>
                        <span class="text-gray-400">90%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 90%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Typography</span>
                        <span class="text-gray-400">88%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 88%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">Color Theory</span>
                        <span class="text-gray-400">92%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 92%"></div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="flex justify-between mb-2">
                        <span class="font-medium">User Research</span>
                        <span class="text-gray-400">85%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div class="skill-bar h-2 rounded-full" style="width: 85%"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Get In <span class="hero-text">Touch</span></h2>
            <div class="w-20 h-1 bg-gradient-to-r from-indigo-500 to-purple-600 mx-auto"></div>
        </div>
        
        <div class="flex flex-col md:flex-row gap-12">
            <div class="md:w-1/2">
                <h3 class="text-2xl font-semibold mb-6">Let's Collaborate</h3>
                <p class="text-gray-400 mb-8">Have a project in mind or want to discuss potential opportunities? Feel free to reach out—I'm always open to new creative challenges and collaborations.</p>
                
                <div class="space-y-6">
                    <div class="flex items-start">
                        <div class="bg-indigo-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-envelope text-indigo-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold">Email</h4>
                            <p class="text-gray-400">hello@creative-designer.com</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start">
                        <div class="bg-purple-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-phone-alt text-purple-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold">Phone</h4>
                            <p class="text-gray-400">+1 (555) 123-4567</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start">
                        <div class="bg-pink-500 bg-opacity-20 p-3 rounded-full mr-4">
                            <i class="fas fa-map-marker-alt text-pink-400"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold">Location</h4>
                            <p class="text-gray-400">San Francisco, CA</p>
                        </div>
                    </div>
                </div>
                
                <div class="mt-10">
                    <h4 class="font-semibold mb-4">Follow Me</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 flex items-center justify-center bg-gray-800 rounded-full hover:bg-indigo-600 transition duration-300">
                            <i class="fab fa-behance"></i>
                        </a>
                        <a href="#" class="w-10 h-10 flex items-center justify-center bg-gray-800 rounded-full hover:bg-pink-600 transition duration-300">
                            <i class="fab fa-dribbble"></i>
                        </a>
                        <a href="#" class="w-10 h-10 flex items-center justify-center bg-gray-800 rounded-full hover:bg-blue-600 transition duration-300">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                        <a href="#" class="w-10 h-10 flex items-center justify-center bg-gray-800 rounded-full hover:bg-purple-600 transition duration-300">
                            <i class="fab fa-instagram"></i>
                        </a>
                    </div>
                </div>
            </div>
            
            <div class="md:w-1/2">
                <form class="space-y-6">
                    <div>
                        <label for="name" class="block text-sm font-medium mb-2">Full Name</label>
                        <input type="text" id="name" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Your name">
                    </div>
                    
                    <div>
                        <label for="email" class="block text-sm font-medium mb-2">Email Address</label>
                        <input type="email" id="email" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="your@email.com">
                    </div>
                    
                    <div>
                        <label for="subject" class="block text-sm font-medium mb-2">Subject</label>
                        <input type="text" id="subject" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Project inquiry">
                    </div>
                    
                    <div>
                        <label for="message" class="block text-sm font-medium mb-2">Message</label>
                        <textarea id="message" rows="5" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Tell me about your project..."></textarea>
                    </div>
                    
                    <button type="submit" class="w-full px-6 py-3 bg-gradient-to-r from-indigo-500 to-purple-600 rounded-lg font-medium hover:opacity-90 transition duration-300">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 px-4 sm:px-6 lg:px-8 bg-gray-900">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-6 md:mb-0">
                    <span class="text-2xl font-bold text-white">CD.</span>
                    <p class="text-gray-400 mt-2">© 2023 Creative Designer. All rights reserved.</p>
                </div>
                
                <div class="flex space-x-6">
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300">Privacy Policy</a>
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300">Terms of Service</a>
                    <a href="#" class="text-gray-400 hover:text-white transition duration-300">Cookies</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
        
        // Add shadow to navbar on scroll
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 10) {
                nav.classList.add('shadow-lg');
            } else {
                nav.classList.remove('shadow-lg');
            }
        });
        
        // Animation on scroll
        const animateOnScroll = () => {
            const elements = document.querySelectorAll('.project-card');
            
            elements.forEach(element => {
                const elementPosition = element.getBoundingClientRect().top;
                const screenPosition = window.innerHeight / 1.2;
                
                if (elementPosition < screenPosition) {
                    element.style.opacity = '1';
                    element.style.transform = 'translateY(0)';
                }
            });534535536537538539540541542543544545546547548549550551552553554555556
        
        window.addEventListener('scroll', animateOnScroll);
        window.addEventListener('load', animateOnScroll);
    </script>
<p style="border-radius: 8px; text-align: center; font-size: 12px; color: #fff; margin-top: 16px;position: fixed; left: 8px; bottom: 8px; z-index: 10; background: rgba(0, 0, 0, 0.8); padding: 4px 8px;">Made with <img src="https://enzostvs-deepsite.hf.space/logo.svg" alt="DeepSite Logo" style="width: 16px; height: 16px; vertical-align: middle;display:inline-block;margin-right:3px;filter:brightness(0) invert(1);"><a href="https://enzostvs-deepsite.hf.space" style="color: #fff;text-decoration: underline;" target="_blank" >DeepSite</a> - 🧬 <a href="https://enzostvs-deepsite.hf.space?remix=secondcris21345678/site" style="color: #fff;text-decoration: underline;" target="_blank" >Remix</a></p></body>
</html>
489    <script>
What do you want to ask AI next?


REQUIRED
Login with Hugging Face
You reached the limit of free AI usage. Please login to continue.

Sign in with Hugging Face
PRO
Your free inference quota is exhausted
Upgrade to a PRO account to activate Inference Providers and continue using DeepSite.

It also unlocks thousands of Space apps powered by ZeroGPU for 3d, audio, music, video and more!

Subscribe to PRO (\$9/month)
$0
        };
        
        // Set initial state for animation
        document.querySelectorAll('.project-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'all 0.6s ease';
        });
        
        window.addEventListener('scroll', animateOnScroll);
        window.addEventListener('load', animateOnScroll);
    </script>
</body>
</html>

