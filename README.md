<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Innovate Solutions</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .hidden-section {
            display: none;
        }
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #3b82f6;
            border-radius: 50%;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- Navbar -->
    <header class="bg-white text-gray-800 p-4 shadow-md sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <a href="#" id="home-link" class="text-2xl font-bold rounded-lg p-2 hover:bg-gray-100 transition-colors duration-300">Innovate Solutions</a>
            <nav class="hidden md:flex space-x-6">
                <a href="#services" class="nav-link hover:text-blue-600 transition-colors duration-300">Services</a>
                <a href="#about" class="nav-link hover:text-blue-600 transition-colors duration-300">About Us</a>
                <a href="#testimonials" class="nav-link hover:text-blue-600 transition-colors duration-300">Testimonials</a>
                <a href="#contact" class="nav-link hover:text-blue-600 transition-colors duration-300">Contact</a>
            </nav>
            <button id="mobile-menu-button" class="md:hidden p-2 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-400">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden mt-2 text-center">
            <nav class="flex flex-col space-y-2">
                <a href="#services" class="nav-link block py-2 px-4 rounded-lg hover:bg-gray-100 transition-colors duration-300">Services</a>
                <a href="#about" class="nav-link block py-2 px-4 rounded-lg hover:bg-gray-100 transition-colors duration-300">About Us</a>
                <a href="#testimonials" class="nav-link block py-2 px-4 rounded-lg hover:bg-gray-100 transition-colors duration-300">Testimonials</a>
                <a href="#contact" class="nav-link block py-2 px-4 rounded-lg hover:bg-gray-100 transition-colors duration-300">Contact</a>
            </nav>
        </div>
    </header>

    <main id="main-content" class="container mx-auto p-4 md:p-8">
        <!-- Main Content Sections (Initially visible) -->
        <div id="home-page-sections">
            <!-- Hero Section -->
            <section class="bg-gradient-to-r from-blue-500 to-indigo-600 rounded-3xl shadow-xl p-10 md:p-20 text-center text-white my-12">
                <h1 class="text-3xl md:text-5xl font-bold leading-tight mb-4">Driving Innovation, Delivering Results</h1>
                <p class="text-lg md:text-xl mb-8 opacity-90">Your partner in navigating the complexities of modern business with strategic solutions and creative excellence.</p>
                <a href="#services" class="bg-white text-blue-600 font-semibold py-3 px-8 rounded-full shadow-lg hover:bg-gray-100 transition-colors duration-300">Explore Our Services</a>
            </section>

            <!-- Services Section -->
            <section id="services" class="my-16">
                <h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-blue-900">Our Expertise</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Service Card 1 - Added data-service attribute to identify -->
                    <div data-service="consulting" class="service-card cursor-pointer bg-white rounded-2xl shadow-lg p-8 text-center transition-transform transform hover:scale-105 duration-300">
                        <div class="w-16 h-16 mx-auto mb-4 bg-blue-100 rounded-full flex items-center justify-center text-blue-600">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19V6l12-3v13.5m0-13.5L9 3m12 0L9 6m0 13.5V6m0 13.5H3m12 0h6m0-13.5L12 9l-3 10.5m0 0L3 13.5"></path></svg>
                        </div>
                        <h3 class="text-2xl font-semibold mb-2">Strategic Consulting</h3>
                        <p class="text-gray-600">We help you define a clear vision and develop actionable plans to achieve your business goals.</p>
                    </div>
                    <!-- Service Card 2 -->
                    <div data-service="development" class="service-card cursor-pointer bg-white rounded-2xl shadow-lg p-8 text-center transition-transform transform hover:scale-105 duration-300">
                        <div class="w-16 h-16 mx-auto mb-4 bg-blue-100 rounded-full flex items-center justify-center text-blue-600">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
                        </div>
                        <h3 class="text-2xl font-semibold mb-2">Software Development</h3>
                        <p class="text-gray-600">Our expert team builds custom software solutions that are scalable, efficient, and user-friendly.</p>
                    </div>
                    <!-- Service Card 3 -->
                    <div data-service="marketing" class="service-card cursor-pointer bg-white rounded-2xl shadow-lg p-8 text-center transition-transform transform hover:scale-105 duration-300">
                        <div class="w-16 h-16 mx-auto mb-4 bg-blue-100 rounded-full flex items-center justify-center text-blue-600">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c1.657 0 3 .895 3 2s-1.343 2-3 2S9 11.105 9 10s1.343-2 3-2z"></path><path d="M12 21a9 9 0 100-18 9 9 0 000 18z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-semibold mb-2">Digital Marketing</h3>
                        <p class="text-gray-600">We craft compelling digital campaigns to boost your brand visibility and engage your target audience.</p>
                    </div>
                </div>
            </section>

            <!-- Spark Your Innovation Section - New Gemini API Feature -->
            <section id="gemini-feature" class="my-16 bg-white rounded-3xl shadow-xl p-8 md:p-12">
                <h2 class="text-3xl md:text-4xl font-bold text-center mb-8 text-blue-900">Spark Your Innovation ✨</h2>
                <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto leading-relaxed mb-6">
                    Have a business idea but not sure how to get started? Describe your concept below, and our AI will generate tailored strategic, software, and marketing ideas to help you take the next step.
                </p>
                <div class="max-w-3xl mx-auto">
                    <textarea id="idea-input" placeholder="e.g., A mobile app that connects local dog walkers with pet owners." rows="5" class="w-full p-4 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-400 mb-4"></textarea>
                    <button id="generate-button" class="w-full bg-blue-600 text-white font-semibold py-3 rounded-lg hover:bg-blue-700 transition-colors duration-300 flex items-center justify-center">
                        <span id="button-text">Generate Project Ideas ✨</span>
                        <div id="loader" class="loader ml-3 hidden"></div>
                    </button>
                    <div id="result-container" class="mt-8 p-6 bg-gray-50 rounded-lg border border-gray-200 hidden">
                        <h3 class="font-bold text-xl mb-4 text-blue-800">Your Innovation Sparked!</h3>
                        <div id="result-text" class="prose max-w-none text-gray-700 leading-relaxed"></div>
                    </div>
                </div>
            </section>

            <!-- About Section -->
            <section id="about" class="my-16 bg-white rounded-3xl shadow-xl p-8 md:p-12">
                <h2 class="text-3xl md:text-4xl font-bold text-center mb-8 text-blue-900">About Us</h2>
                <p class="text-lg text-center text-gray-700 max-w-3xl mx-auto leading-relaxed">
                    Innovate Solutions is a team of passionate professionals dedicated to helping businesses succeed in a rapidly changing world. We combine deep industry knowledge with innovative thinking to provide tailored solutions that address your unique challenges and opportunities. Our mission is to empower you to grow, adapt, and lead in your market.
                </p>
            </section>

            <!-- Testimonials Section -->
            <section id="testimonials" class="my-16">
                <h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-blue-900">What Our Clients Say</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- Testimonial 1 -->
                    <div class="bg-gray-50 rounded-2xl p-6 shadow-md border-t-4 border-blue-500">
                        <p class="text-gray-700 italic mb-4">"Innovate Solutions transformed our business operations. Their strategic insights were invaluable."</p>
                        <p class="font-semibold text-gray-800">- Jane Doe, CEO of TechCorp</p>
                    </div>
                    <!-- Testimonial 2 -->
                    <div class="bg-gray-50 rounded-2xl p-6 shadow-md border-t-4 border-blue-500">
                        <p class="text-gray-700 italic mb-4">"Their software development team delivered a perfect solution ahead of schedule. Highly recommended!"</p>
                        <p class="font-semibold text-gray-800">- John Smith, Founder of Creative Agency</p>
                    </div>
                    <!-- Testimonial 3 -->
                    <div class="bg-gray-50 rounded-2xl p-6 shadow-md border-t-4 border-blue-500">
                        <p class="text-gray-700 italic mb-4">"We saw a significant increase in our brand's online presence thanks to their marketing expertise."</p>
                        <p class="font-semibold text-gray-800">- Emily Davis, Marketing Director</p>
                    </div>
                </div>
            </section>

            <!-- Contact Section -->
            <section id="contact" class="my-16">
                <h2 class="text-3xl md:text-4xl font-bold text-center mb-8 text-blue-900">Get in Touch</h2>
                <div class="bg-white rounded-3xl shadow-xl p-8 md:p-12 max-w-lg mx-auto">
                    <p class="text-gray-700 text-center mb-6">Ready to innovate? Contact us to discuss your project and how we can help you achieve your goals.</p>
                    <form class="space-y-4">
                        <input type="text" placeholder="Your Name" class="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        <input type="email" placeholder="Your Email" class="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        <textarea placeholder="Your Message" rows="4" class="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-400"></textarea>
                        <button type="submit" class="w-full bg-blue-600 text-white font-semibold py-3 rounded-lg hover:bg-blue-700 transition-colors duration-300">Send Message</button>
                    </form>
                </div>
            </section>
        </div>

        <!-- Services Detail Page (Initially hidden) -->
        <section id="services-detail" class="hidden-section my-16">
            <button id="back-button" class="mb-8 flex items-center text-blue-600 hover:text-blue-800 transition-colors duration-300">
                <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
                Back to Home
            </button>

            <h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-blue-900">Comprehensive Services</h2>
            
            <!-- Service 1: Strategic Consulting -->
            <div class="bg-white rounded-2xl shadow-xl p-8 md:p-12 my-8">
                <h3 class="text-2xl font-bold mb-4 text-blue-600">Strategic Consulting</h3>
                <p class="text-lg text-gray-700 leading-relaxed mb-6">Our consulting services are designed to help you navigate the ever-evolving business landscape. We provide in-depth analysis and data-driven insights to help you make informed decisions and build a robust, future-proof strategy.</p>
                <div class="space-y-4">
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">Business Analysis & Planning</h4>
                        <p class="text-gray-600">Detailed market research, SWOT analysis, and goal-setting.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $5000</p>
                    </div>
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">Operational Efficiency Review</h4>
                        <p class="text-gray-600">Streamlining workflows and optimizing resource allocation.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $7500</p>
                    </div>
                </div>
            </div>

            <!-- Service 2: Software Development -->
            <div class="bg-white rounded-2xl shadow-xl p-8 md:p-12 my-8">
                <h3 class="text-2xl font-bold mb-4 text-blue-600">Software Development</h3>
                <p class="text-lg text-gray-700 leading-relaxed mb-6">From mobile apps to enterprise software, our developers create custom solutions that are high-performing, secure, and tailored to your exact specifications. We follow an agile process to ensure transparent communication and timely delivery.</p>
                <div class="space-y-4">
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">Custom Web Applications</h4>
                        <p class="text-gray-600">Building scalable web applications from scratch using modern frameworks.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $15,000</p>
                    </div>
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">Mobile App Development (iOS/Android)</h4>
                        <p class="text-gray-600">Creating native or cross-platform mobile apps with a focus on user experience.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $20,000</p>
                    </div>
                </div>
            </div>

            <!-- Service 3: Digital Marketing -->
            <div class="bg-white rounded-2xl shadow-xl p-8 md:p-12 my-8">
                <h3 class="text-2xl font-bold mb-4 text-blue-600">Digital Marketing</h3>
                <p class="text-lg text-gray-700 leading-relaxed mb-6">Expand your reach and connect with your audience through our comprehensive digital marketing services. We specialize in creating targeted campaigns that drive traffic, generate leads, and boost conversions.</p>
                <div class="space-y-4">
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">SEO & Content Strategy</h4>
                        <p class="text-gray-600">Improving your search engine ranking and creating engaging content.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $2500/month</p>
                    </div>
                    <div class="bg-gray-50 rounded-xl p-4 border-l-4 border-blue-500">
                        <h4 class="font-semibold text-lg text-gray-800">Social Media Management</h4>
                        <p class="text-gray-600">Managing and growing your social media presence with consistent branding.</p>
                        <p class="font-bold text-right text-blue-700 mt-2">Starts at $1500/month</p>
                    </div>
                </div>
            </div>

            <button id="back-button-bottom" class="mt-8 flex items-center text-blue-600 hover:text-blue-800 transition-colors duration-300 mx-auto">
                <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
                Back to Home
            </button>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white p-6 md:p-8 text-center mt-12">
        <p>&copy; 2024 Innovate Solutions. All rights reserved.</p>
        <div class="flex justify-center space-x-4 mt-4">
            <a href="#" class="hover:text-blue-300 transition-colors duration-300">LinkedIn</a>
            <a href="#" class="hover:text-blue-300 transition-colors duration-300">Twitter</a>
            <a href="#" class="hover:text-blue-300 transition-colors duration-300">Facebook</a>
        </div>
    </footer>

    <!-- Message Box for Form Submission -->
    <div id="message-box" class="fixed bottom-4 right-4 bg-gray-800 text-white px-6 py-3 rounded-lg shadow-lg opacity-0 transition-opacity duration-300">
        <!-- Message will be inserted here -->
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Get all necessary elements
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            const form = document.querySelector('#contact form');
            const messageBox = document.getElementById('message-box');
            const homePageSections = document.getElementById('home-page-sections');
            const servicesDetailPage = document.getElementById('services-detail');
            const serviceCards = document.querySelectorAll('.service-card');
            const backButtons = document.querySelectorAll('#back-button, #back-button-bottom');
            const homeLink = document.getElementById('home-link');

            // Gemini API elements
            const ideaInput = document.getElementById('idea-input');
            const generateButton = document.getElementById('generate-button');
            const resultContainer = document.getElementById('result-container');
            const resultText = document.getElementById('result-text');
            const buttonText = document.getElementById('button-text');
            const loader = document.getElementById('loader');

            // --- Navigation & UI Functionality ---

            // Toggle mobile menu visibility
            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            // Handle showing and hiding the services detail page
            function showServicesDetail() {
                homePageSections.classList.add('hidden-section');
                servicesDetailPage.classList.remove('hidden-section');
                window.scrollTo({ top: 0, behavior: 'smooth' }); // Scroll to the top of the page
            }

            function showHomePage() {
                servicesDetailPage.classList.add('hidden-section');
                homePageSections.classList.remove('hidden-section');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            // Add click listeners to service cards to show the detail page
            serviceCards.forEach(card => {
                card.addEventListener('click', showServicesDetail);
            });

            // Add click listeners to back buttons to return to the home page
            backButtons.forEach(button => {
                button.addEventListener('click', showHomePage);
            });

            // Clicking the brand name on the navbar also returns home
            homeLink.addEventListener('click', (event) => {
                event.preventDefault();
                showHomePage();
            });

            // Handle navigation links in the navbar
            const navLinks = document.querySelectorAll('.nav-link');
            navLinks.forEach(link => {
                link.addEventListener('click', (event) => {
                    // Check if we are on the services detail page
                    if (!homePageSections.classList.contains('hidden-section')) {
                        // If we are on the home page, let the default anchor link behavior happen
                        return;
                    }

                    // Otherwise, switch back to the home page and then navigate
                    event.preventDefault();
                    showHomePage();
                    setTimeout(() => {
                        const targetId = event.target.getAttribute('href');
                        const targetElement = document.querySelector(targetId);
                        if (targetElement) {
                            targetElement.scrollIntoView({ behavior: 'smooth' });
                        }
                    }, 50); // Small delay to allow page transition
                });
            });

            // --- Form Submission & Message Box ---
            
            form.addEventListener('submit', (event) => {
                event.preventDefault(); // Prevent form from submitting normally
                showMessage("Thank you! Your message has been sent.");
                form.reset();
            });

            function showMessage(message) {
                messageBox.textContent = message;
                messageBox.classList.remove('opacity-0');
                messageBox.classList.add('opacity-100');

                setTimeout(() => {
                    messageBox.classList.remove('opacity-100');
                    messageBox.classList.add('opacity-0');
                }, 3000);
            }

            // --- Gemini API Functionality ---
            generateButton.addEventListener('click', async () => {
                const idea = ideaInput.value.trim();
                if (!idea) {
                    showMessage("Please enter your business idea first!");
                    return;
                }

                // Show loading state
                buttonText.textContent = 'Generating...';
                loader.classList.remove('hidden');
                generateButton.disabled = true;
                resultContainer.classList.add('hidden');
                resultText.innerHTML = '';

                const systemPrompt = `You are a world-class strategic consultant for a company named Innovate Solutions. Your goal is to provide a potential client with tailored, high-level strategic, software, and marketing ideas for their business concept. Provide a concise, professional, and well-structured response using Markdown for headings and lists. Start with a friendly salutation, then break down the ideas into three clear sections: Strategic Vision, Recommended Software Solutions, and Digital Marketing Roadmap. Each section should have 2-3 bullet points. Do not mention pricing or specific company names.`;

                const userQuery = `My business idea is: ${idea}`;
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

                const payload = {
                    contents: [{ parts: [{ text: userQuery }] }],
                    systemInstruction: {
                        parts: [{ text: systemPrompt }]
                    },
                };

                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        throw new Error(`API call failed with status: ${response.status}`);
                    }

                    const result = await response.json();
                    const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;

                    if (text) {
                        resultText.innerHTML = marked.parse(text); // Use a markdown parser
                        resultContainer.classList.remove('hidden');
                    } else {
                        throw new Error("No text found in API response.");
                    }
                } catch (error) {
                    console.error("Gemini API Error:", error);
                    resultText.innerHTML = '<p class="text-red-600">Sorry, we couldn\'t generate ideas at this time. Please try again later!</p>';
                    resultContainer.classList.remove('hidden');
                } finally {
                    // Reset button state
                    buttonText.textContent = 'Generate Project Ideas ✨';
                    loader.classList.add('hidden');
                    generateButton.disabled = false;
                }
            });

            // The `marked` library is used to parse markdown from the Gemini API response
            const markedScript = document.createElement('script');
            markedScript.src = 'https://cdn.jsdelivr.net/npm/marked/marked.min.js';
            document.head.appendChild(markedScript);
        });
    </script>
</body>
</html>
