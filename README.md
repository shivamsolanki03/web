<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>NovaBusiness | Grow Your Business</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: #f8fafc;
            color: #172033;
            line-height: 1.6;
        }

        /* NAVBAR */

        header {
            background: white;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
        }

        nav {
            max-width: 1200px;
            margin: auto;
            padding: 18px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 25px;
            font-weight: bold;
        }

        .logo span {
            color: #2563eb;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 30px;
        }

        nav ul li a {
            text-decoration: none;
            color: #172033;
            font-weight: 600;
            transition: 0.3s;
        }

        nav ul li a:hover {
            color: #2563eb;
        }

        .menu {
            display: none;
            font-size: 25px;
            cursor: pointer;
        }

        /* HERO */

        .hero {
            min-height: 90vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, #eff6ff, #ffffff);
        }

        .hero-container {
            max-width: 1200px;
            width: 100%;
            margin: auto;
            padding: 70px 25px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .hero h1 {
            font-size: 55px;
            line-height: 1.1;
            margin-bottom: 20px;
        }

        .hero h1 span {
            color: #2563eb;
        }

        .hero p {
            font-size: 18px;
            color: #64748b;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            padding: 14px 25px;
            background: #2563eb;
            color: white;
            text-decoration: none;
            border-radius: 8px;
            font-weight: bold;
            margin-right: 10px;
            transition: 0.3s;
        }

        .btn:hover {
            transform: translateY(-3px);
            background: #1d4ed8;
        }

        .btn-outline {
            background: transparent;
            color: #2563eb;
            border: 2px solid #2563eb;
        }

        .btn-outline:hover {
            color: white;
        }

        .hero-image {
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            height: 400px;
            border-radius: 25px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 80px;
            box-shadow: 0 20px 50px rgba(37,99,235,0.25);
        }

        /* COMMON */

        section {
            padding: 90px 25px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 38px;
            margin-bottom: 10px;
        }

        .section-title p {
            color: #64748b;
        }

        /* SERVICES */

        .services {
            background: white;
        }

        .service-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .service-card {
            padding: 35px 25px;
            background: #f8fafc;
            border-radius: 15px;
            text-align: center;
            transition: 0.3s;
        }

        .service-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.08);
        }

        .icon {
            width: 65px;
            height: 65px;
            margin: auto;
            margin-bottom: 20px;
            background: #dbeafe;
            color: #2563eb;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
        }

        .service-card h3 {
            margin-bottom: 10px;
        }

        .service-card p {
            color: #64748b;
        }

        /* ABOUT */

        .about-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-image {
            height: 350px;
            border-radius: 20px;
            background: #e2e8f0;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 80px;
        }

        .about-text h2 {
            font-size: 38px;
            margin-bottom: 20px;
        }

        .about-text p {
            color: #64748b;
            margin-bottom: 20px;
        }

        .stats {
            display: flex;
            gap: 35px;
            margin-top: 25px;
        }

        .stats h3 {
            font-size: 28px;
            color: #2563eb;
        }

        /* TESTIMONIALS */

        .testimonials {
            background: white;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .testimonial {
            padding: 30px;
            background: #f8fafc;
            border-radius: 15px;
        }

        .testimonial p {
            color: #64748b;
            margin-bottom: 20px;
        }

        .customer {
            font-weight: bold;
        }

        /* CONTACT */

        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-info h2 {
            font-size: 38px;
            margin-bottom: 20px;
        }

        .contact-info p {
            color: #64748b;
            margin-bottom: 15px;
        }

        .contact-form {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 14px;
            margin-bottom: 15px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            outline: none;
        }

        .contact-form textarea {
            height: 130px;
            resize: none;
        }

        .contact-form button {
            border: none;
            cursor: pointer;
        }

        /* FOOTER */

        footer {
            background: #0f172a;
            color: white;
            padding: 30px 25px;
            text-align: center;
        }

        footer p {
            color: #94a3b8;
        }

        /* WHATSAPP */

        .whatsapp {
            position: fixed;
            right: 20px;
            bottom: 20px;
            width: 60px;
            height: 60px;
            background: #25D366;
            color: white;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            text-decoration: none;
            font-size: 28px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
            z-index: 999;
        }

        /* MOBILE */

        @media(max-width: 768px) {

            nav ul {
                position: absolute;
                top: 70px;
                left: 0;
                width: 100%;
                background: white;
                flex-direction: column;
                text-align: center;
                padding: 20px;
                display: none;
            }

            nav ul.active {
                display: flex;
            }

            .menu {
                display: block;
            }

            .hero-container,
            .about-container,
            .contact-container {
                grid-template-columns: 1fr;
            }

            .hero {
                min-height: auto;
            }

            .hero h1 {
                font-size: 40px;
            }

            .hero-image {
                height: 280px;
            }

            .service-grid,
            .testimonial-grid {
                grid-template-columns: 1fr;
            }

            .stats {
                justify-content: space-between;
            }
        }
    </style>
</head>

<body>

    <!-- NAVBAR -->

    <header>
        <nav>

            <div class="logo">
                Nova<span>Business</span>
            </div>

            <div class="menu" onclick="toggleMenu()">
                ☰
            </div>

            <ul id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#reviews">Reviews</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

        </nav>
    </header>


    <!-- HERO -->

    <section class="hero" id="home">

        <div class="hero-container">

            <div>

                <h1>
                    Grow Your
                    <span>Business</span>
                    With Us
                </h1>

                <p>
                    We help small businesses build a strong
                    online presence and reach more customers.
                </p>

                <a href="#contact" class="btn">
                    Get Started
                </a>

                <a href="#services" class="btn btn-outline">
                    Our Services
                </a>

            </div>


            <div class="hero-image">
                🚀
            </div>

        </div>

    </section>


    <!-- SERVICES -->

    <section class="services" id="services">

        <div class="container">

            <div class="section-title">

                <h2>Our Services</h2>

                <p>
                    Professional solutions for your business
                </p>

            </div>


            <div class="service-grid">


                <div class="service-card">

                    <div class="icon">
                        🌐
                    </div>

                    <h3>Web Design</h3>

                    <p>
                        Modern and responsive websites
                        for your business.
                    </p>

                </div>


                <div class="service-card">

                    <div class="icon">
                        📱
                    </div>

                    <h3>Digital Marketing</h3>

                    <p>
                        Reach more customers through
                        digital marketing.
                    </p>

                </div>


                <div class="service-card">

                    <div class="icon">
                        📈
                    </div>

                    <h3>Business Growth</h3>

                    <p>
                        Strategies designed to help
                        your business grow.
                    </p>

                </div>

            </div>

        </div>

    </section>


    <!-- ABOUT -->

    <section id="about">

        <div class="container">

            <div class="about-container">


                <div class="about-image">
                    💼
                </div>


                <div class="about-text">

                    <h2>
                        We Help Businesses Grow
                    </h2>

                    <p>
                        Our goal is to help businesses
                        create a powerful online presence
                        and connect with their customers.
                    </p>

                    <p>
                        We provide simple, effective and
                        affordable digital solutions.
                    </p>


                    <div class="stats">

                        <div>
                            <h3>100+</h3>
                            <p>Clients</p>
                        </div>

                        <div>
                            <h3>5+</h3>
                            <p>Years</p>
                        </div>

                        <div>
                            <h3>98%</h3>
                            <p>Success</p>
                        </div>

                    </div>

                </div>

            </div>

        </div>

    </section>


    <!-- TESTIMONIALS -->

    <section class="testimonials" id="reviews">

        <div class="container">

            <div class="section-title">

                <h2>What Our Clients Say</h2>

                <p>
                    Feedback from our happy customers
                </p>

            </div>


            <div class="testimonial-grid">


                <div class="testimonial">

                    <p>
                        "Amazing service and very
                        professional team. Highly recommended!"
                    </p>

                    <div class="customer">
                        Rahul Sharma
                    </div>

                </div>


                <div class="testimonial">

                    <p>
                        "They helped us create a great
                        online presence for our business."
                    </p>

                    <div class="customer">
                        Priya Verma
                    </div>

                </div>


                <div class="testimonial">

                    <p>
                        "Very affordable and excellent
                        quality work."
                    </p>

                    <div class="customer">
                        Aman Gupta
                    </div>

                </div>

            </div>

        </div>

    </section>


    <!-- CONTACT -->

    <section id="contact">

        <div class="container">

            <div class="contact-container">


                <div class="contact-info">

                    <h2>
                        Let's Work Together
                    </h2>

                    <p>
                        Have a project in mind?
                        Contact us today.
                    </p>

                    <p>
                        📧 hello@example.com
                    </p>

                    <p>
                        📞 +91 98765 43210
                    </p>

                    <p>
                        📍 Bhopal, Madhya Pradesh
                    </p>

                </div>


                <form class="contact-form"
                      onsubmit="sendMessage(event)">

                    <input
                        type="text"
                        id="name"
                        placeholder="Your Name"
                        required
                    >

                    <input
                        type="email"
                        id="email"
                        placeholder="Your Email"
                        required
                    >

                    <input
                        type="text"
                        id="subject"
                        placeholder="Subject"
                        required
                    >

                    <textarea
                        id="message"
                        placeholder="Your Message"
                        required>
                    </textarea>

                    <button class="btn">
                        Send Message
                    </button>

                </form>

            </div>

        </div>

    </section>


    <!-- FOOTER -->

    <footer>

        <p>
            © 2026 NovaBusiness. All Rights Reserved.
        </p>

    </footer>


    <!-- WHATSAPP -->

    <a
        class="whatsapp"
        href="https://wa.me/919876543210"
        target="_blank"
        title="Chat on WhatsApp">

        ☎

    </a>


    <!-- JAVASCRIPT -->

    <script>

        function toggleMenu() {

            const nav =
                document.getElementById("navLinks");

            nav.classList.toggle("active");

        }


        function sendMessage(event) {

            event.preventDefault();

            const name =
                document.getElementById("name").value;

            alert(
                "Thank you " +
                name +
                "! Your message has been received."
            );

            event.target.reset();

        }

    </script>

</body>
</html>
