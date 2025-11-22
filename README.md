# Auto-KTON
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Auto-KTON - Premium Car Marketplace</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css">
  <style>
    :root {
      --primary-color: #1a73e8;
      --secondary-color: #f8f9fa;
      --accent-color: #ff6b6b;
      --text-dark: #212529;
      --text-light: #6c757d;
      --border-color: #dee2e6;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      color: var(--text-dark);
      line-height: 1.6;
    }

    /* Header Styles */
    .navbar {
      background-color: white;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
      padding: 1rem 0;
    }

    .navbar-brand {
      font-weight: 700;
      font-size: 1.8rem;
      color: var(--primary-color) !important;
    }

    .nav-link {
      color: var(--text-dark) !important;
      font-weight: 500;
      margin: 0 0.5rem;
      transition: color 0.3s;
    }

    .nav-link:hover {
      color: var(--primary-color) !important;
    }

    .btn-primary-custom {
      background-color: var(--primary-color);
      border: none;
      padding: 0.5rem 1.5rem;
      font-weight: 600;
      border-radius: 50px;
      transition: all 0.3s;
    }

    .btn-primary-custom:hover {
      background-color: #1557b0;
      transform: translateY(-2px);
      box-shadow: 0 5px 15px rgba(26, 115, 232, 0.3);
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      padding: 5rem 0;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: url('https://images.unsplash.com/photo-1554224712-d8560f709cbe?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80') center/cover;
      opacity: 0.2;
      z-index: 0;
    }

    .hero-content {
      position: relative;
      z-index: 1;
    }

    .hero h1 {
      font-size: 3.5rem;
      font-weight: 700;
      margin-bottom: 1.5rem;
      animation: fadeInUp 0.8s ease-out;
    }

    .hero p {
      font-size: 1.3rem;
      margin-bottom: 2rem;
      animation: fadeInUp 0.8s ease-out 0.2s;
      animation-fill-mode: both;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }

      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Search Section */
    .search-section {
      background-color: white;
      padding: 2rem;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
      margin-top: -3rem;
      position: relative;
      z-index: 2;
    }

    .search-form {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      align-items: end;
    }

    .form-control,
    .form-select {
      border-radius: 10px;
      border: 1px solid var(--border-color);
      padding: 0.75rem 1rem;
      font-size: 1rem;
    }

    .form-control:focus,
    .form-select:focus {
      border-color: var(--primary-color);
      box-shadow: 0 0 0 0.2rem rgba(26, 115, 232, 0.25);
    }

    /* Features Section */
    .features {
      padding: 5rem 0;
      background-color: var(--secondary-color);
    }

    .feature-card {
      background: white;
      border-radius: 15px;
      padding: 2rem;
      text-align: center;
      transition: all 0.3s;
      height: 100%;
      border: 1px solid transparent;
    }

    .feature-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
      border-color: var(--primary-color);
    }

    .feature-icon {
      font-size: 3rem;
      color: var(--primary-color);
      margin-bottom: 1.5rem;
    }

    /* Car Listings */
    .car-listings {
      padding: 5rem 0;
    }

    .section-title {
      text-align: center;
      margin-bottom: 3rem;
    }

    .section-title h2 {
      font-size: 2.5rem;
      font-weight: 700;
      color: var(--text-dark);
      margin-bottom: 1rem;
    }

    .section-title p {
      font-size: 1.1rem;
      color: var(--text-light);
    }

    .car-card {
      background: white;
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
      transition: all 0.3s;
      height: 100%;
    }

    .car-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
    }

    .car-img {
      height: 200px;
      object-fit: cover;
      width: 100%;
    }

    .car-body {
      padding: 1.5rem;
    }

    .car-title {
      font-size: 1.3rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
    }

    .car-price {
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--primary-color);
      margin-bottom: 1rem;
    }

    .car-details {
      display: flex;
      justify-content: space-between;
      margin-bottom: 1rem;
      color: var(--text-light);
    }

    .car-detail-item {
      display: flex;
      align-items: center;
      gap: 0.3rem;
    }

    .car-detail-item i {
      color: var(--primary-color);
    }

    /* AI Chatbot */
    .chatbot-container {
      position: fixed;
      bottom: 30px;
      right: 30px;
      z-index: 1000;
    }

    .chatbot-toggle {
      width: 60px;
      height: 60px;
      background-color: var(--primary-color);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 1.5rem;
      cursor: pointer;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
      transition: all 0.3s;
    }

    .chatbot-toggle:hover {
      background-color: #1557b0;
      transform: scale(1.1);
    }

    .chatbot-window {
      position: absolute;
      bottom: 80px;
      right: 0;
      width: 350px;
      height: 500px;
      background: white;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      display: none;
      flex-direction: column;
      overflow: hidden;
    }

    .chatbot-header {
      background-color: var(--primary-color);
      color: white;
      padding: 1rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .chatbot-messages {
      flex: 1;
      padding: 1rem;
      overflow-y: auto;
      background-color: #f8f9fa;
    }

    .message {
      margin-bottom: 1rem;
      display: flex;
      gap: 0.5rem;
    }

    .message.user {
      justify-content: flex-end;
    }

    .message-bubble {
      max-width: 80%;
      padding: 0.75rem 1rem;
      border-radius: 15px;
      background-color: white;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    }

    .message.user .message-bubble {
      background-color: var(--primary-color);
      color: white;
    }

    .chatbot-input {
      padding: 1rem;
      border-top: 1px solid var(--border-color);
      display: flex;
      gap: 0.5rem;
    }

    .chatbot-input input {
      flex: 1;
      border: 1px solid var(--border-color);
      border-radius: 25px;
      padding: 0.5rem 1rem;
    }

    .chatbot-input button {
      background-color: var(--primary-color);
      color: white;
      border: none;
      border-radius: 50%;
      width: 40px;
      height: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Testimonials */
    .testimonials {
      padding: 5rem 0;
      background-color: var(--secondary-color);
    }

    .testimonial-card {
      background: white;
      border-radius: 15px;
      padding: 2rem;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
      height: 100%;
    }

    .testimonial-text {
      font-style: italic;
      margin-bottom: 1.5rem;
      color: var(--text-light);
    }

    .testimonial-author {
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .author-img {
      width: 50px;
      height: 50px;
      border-radius: 50%;
      object-fit: cover;
    }

    /* Footer */
    footer {
      background-color: var(--text-dark);
      color: white;
      padding: 3rem 0 1rem;
    }

    .footer-links a {
      color: #adb5bd;
      text-decoration: none;
      display: block;
      margin-bottom: 0.5rem;
      transition: color 0.3s;
    }

    .footer-links a:hover {
      color: white;
    }

    .social-links a {
      color: white;
      font-size: 1.5rem;
      margin-right: 1rem;
      transition: color 0.3s;
    }

    .social-links a:hover {
      color: var(--primary-color);
    }

    /* Responsive Design */
    @media (max-width: 992px) {
      .hero h1 {
        font-size: 2.5rem;
      }

      .hero p {
        font-size: 1.1rem;
      }

      .search-form {
        flex-direction: column;
      }

      .search-form>div {
        width: 100%;
      }
    }

    @media (max-width: 768px) {
      .hero {
        padding: 3rem 0;
      }

      .hero h1 {
        font-size: 2rem;
      }

      .section-title h2 {
        font-size: 2rem;
      }

      .chatbot-window {
        width: 90%;
        right: 5%;
      }
    }

    @media (max-width: 576px) {
      .navbar-brand {
        font-size: 1.5rem;
      }

      .hero h1 {
        font-size: 1.8rem;
      }

      .feature-card {
        margin-bottom: 1.5rem;
      }
    }
  </style>
</head>

<body>
  <!-- Navigation -->
  <nav class="navbar navbar-expand-lg navbar-light">
    <div class="container">
      <a class="navbar-brand" href="#"><i class="bi bi-car-front-fill"></i> Auto-KTON</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <a class="nav-link" href="#">Home</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">Cars</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">Sell Your Car</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">Financing</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#">About</a>
          </li>
        </ul>
        <button class="btn btn-primary-custom ms-3">Sign In</button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section class="hero">
    <div class="container hero-content">
      <div class="row align-items-center">
        <div class="col-lg-6">
          <h1>Find Your Perfect Car with AI Assistance</h1>
          <p>Discover thousands of quality vehicles with our intelligent matching system</p>
          <button class="btn btn-primary-custom btn-lg">Browse Cars <i class="bi bi-arrow-right"></i></button>
        </div>
      </div>
    </div>
  </section>

  <!-- Search Section -->
  <section class="container search-section">
    <form class="search-form">
      <div class="col-md-3">
        <label class="form-label">Make</label>
        <select class="form-select">
          <option selected>All Makes</option>
          <option>Toyota</option>
          <option>Honda</option>
          <option>Ford</option>
          <option>BMW</option>
          <option>Mercedes</option>
        </select>
      </div>
      <div class="col-md-3">
        <label class="form-label">Model</label>
        <select class="form-select">
          <option selected>All Models</option>
          <option>Camry</option>
          <option>Accord</option>
          <option>Mustang</option>
          <option>X5</option>
          <option>C-Class</option>
        </select>
      </div>
      <div class="col-md-2">
        <label class="form-label">Price Range</label>
        <select class="form-select">
          <option selected>Any</option>
          <option>Under $10k</option>
          <option>$10k - $20k</option>
          <option>$20k - $30k</option>
          <option>Above $30k</option>
        </select>
      </div>
      <div class="col-md-2">
        <label class="form-label">Year</label>
        <select class="form-select">
          <option selected>Any Year</option>
          <option>2023</option>
          <option>2022</option>
          <option>2021</option>
          <option>2020</option>
        </select>
      </div>
      <div class="col-md-2">
        <button type="submit" class="btn btn-primary-custom w-100">Search Cars</button>
      </div>
    </form>
  </section>

  <!-- Features Section -->
  <section class="features">
    <div class="container">
      <div class="row g-4">
        <div class="col-md-4">
          <div class="feature-card">
            <div class="feature-icon">
              <i class="bi bi-cpu"></i>
            </div>
            <h3>AI-Powered Search</h3>
            <p>Our intelligent algorithm matches you with the perfect car based on your preferences and needs.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="feature-card">
            <div class="feature-icon">
              <i class="bi bi-shield-check"></i>
            </div>
            <h3>Certified Vehicles</h3>
            <p>All our cars undergo rigorous inspection and come with comprehensive warranty coverage.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="feature-card">
            <div class="feature-icon">
              <i class="bi bi-cash-coin"></i>
            </div>
            <h3>Best Prices</h3>
            <p>Get competitive prices with transparent pricing and no hidden fees. We guarantee the best value.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Car Listings -->
  <section class="car-listings">
    <div class="container">
      <div class="section-title">
        <h2>Featured Vehicles</h2>
        <p>Browse our most popular cars available now</p>
      </div>
      <div class="row g-4">
        <!-- Car Card Example -->
        <div class="col-md-4">
          <div class="car-card">
            <img src="https://images.unsplash.com/photo-1610320259286-50d712d3ee0b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=60" alt="Car" class="car-img">
            <div class="car-body">
              <h5 class="car-title">BMW X5 2021</h5>
              <p class="car-price">$55,000</p>
              <div class="car-details">
                <div class="car-detail-item"><i class="bi bi-gear"></i> Automatic</div>
                <div class="car-detail-item"><i class="bi bi-fuel-pump"></i> Petrol</div>
                <div class="car-detail-item"><i class="bi bi-speedometer"></i> 10,000 km</div>
              </div>
              <button class="btn btn-primary-custom w-100">View Details</button>
            </div>
          </div>
        </div>
        <!-- Add more car cards here -->
      </div>
    </div>
  </section>

  <!-- Chatbot -->
  <div class="chatbot-container">
    <div class="chatbot-toggle" id="chatbotToggle"><i class="bi bi-chat-dots"></i></div>
    <div class="chatbot-window" id="chatbotWindow">
      <div class="chatbot-header">
        <h5 class="mb-0">Auto-KTON AI Assistant</h5>
        <button class="btn-close btn-close-white" id="chatbotClose"></button>
      </div>
      <div class="chatbot-messages" id="chatbotMessages"></div>
      <div class="chatbot-input">
        <input type="text" id="chatbotInput" placeholder="Type a message...">
        <button id="chatbotSend"><i class="bi bi-send-fill"></i></button>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer>
    <div class="container">
      <div class="row g-4">
        <div class="col-md-4">
          <h5>About Auto-KTON</h5>
          <p>Auto-KTON is your trusted marketplace for buying and selling cars with AI-powered search and certified vehicles.</p>
        </div>
        <div class="col-md-2 footer-links">
          <h6>Company</h6>
          <a href="#">About</a>
          <a href="#">Careers</a>
          <a href="#">Blog</a>
        </div>
        <div class="col-md-2 footer-links">
          <h6>Support</h6>
          <a href="#">Help Center</a>
          <a href="#">Contact Us</a>
          <a href="#">FAQs</a>
        </div>
        <div class="col-md-4">
          <h6>Follow Us</h6>
          <div class="social-links">
            <a href="#"><i class="bi bi-facebook"></i></a>
            <a href="#"><i class="bi bi-twitter"></i></a>
            <a href="#"><i class="bi bi-instagram"></i></a>
            <a href="#"><i class="bi bi-linkedin"></i></a>
          </div>
        </div>
      </div>
      <hr class="my-4">
      <p class="text-center mb-0">&copy; 2023 Auto-KTON. All rights reserved.</p>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
  <script>
    // Chatbot Toggle
    const chatbotToggle = document.getElementById('chatbotToggle');
    const chatbotWindow = document.getElementById('chatbotWindow');
    const chatbotClose = document.getElementById('chatbotClose');
    chatbotToggle.addEventListener('click', () => {
      chatbotWindow.style.display = 'flex';
    });
    chatbotClose.addEventListener('click', () => {
      chatbotWindow.style.display = 'none';
    });
    // Chatbot Send Message (dummy)
    const chatbotSend = document.getElementById('chatbotSend');
    const chatbotInput = document.getElementById('chatbotInput');
    const chatbotMessages = document.getElementById('chatbotMessages');
    chatbotSend.addEventListener('click', () => {
      const msg = chatbotInput.value.trim();
      if (msg !== '') {
        const userMsg = document.createElement('div');
        userMsg.classList.add('message', 'user');
        userMsg.innerHTML = `<div class="message-bubble">${msg}</div>`;
        chatbotMessages.appendChild(userMsg);
        chatbotInput.value = '';
        chatbotMessages.scrollTop = chatbotMessages.scrollHeight;
        setTimeout(() => {
          const botMsg = document.createElement('div');
          botMsg.classList.add('message');
          botMsg.innerHTML = `<div class="message-bubble">Hello! I am Auto-KTON AI. How can I assist you?</div>`;
          chatbotMessages.appendChild(botMsg);
          chatbotMessages.scrollTop = chatbotMessages.scrollHeight;
        }, 1000);
      }
    });
  </script>
</body>

</html>
