<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>NEXORA | Build What's Next</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: #070914;
            color: white;
            overflow-x: hidden;
        }

        /* ================= NAVBAR ================= */

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            height: 72px;

            display: flex;
            align-items: center;
            justify-content: space-between;

            padding: 0 7%;

            background: rgba(7, 9, 20, 0.75);
            backdrop-filter: blur(18px);

            border-bottom: 1px solid rgba(255,255,255,0.08);

            z-index: 1000;
        }

        .logo {
            font-size: 25px;
            font-weight: 800;
            letter-spacing: 2px;
        }

        .logo span {
            color: #7c5cff;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav ul a {
            color: #b8bdd0;
            text-decoration: none;
            transition: 0.3s;
        }

        nav ul a:hover {
            color: white;
        }

        .nav-btn {
            padding: 10px 20px;
            border-radius: 25px;

            background: #7c5cff;
            color: white;

            text-decoration: none;
        }

        /* ================= HERO ================= */

        .hero {
            min-height: 100vh;

            display: flex;
            align-items: center;
            justify-content: center;

            text-align: center;

            padding: 130px 20px 80px;

            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 900px;
            position: relative;
            z-index: 5;
        }

        .badge {
            display: inline-block;

            padding: 9px 18px;

            border: 1px solid rgba(124,92,255,0.6);
            border-radius: 30px;

            color: #bcb3ff;

            margin-bottom: 25px;

            animation: fadeDown 1s ease;
        }

        .hero h1 {
            font-size: clamp(48px, 8vw, 90px);

            line-height: 1;

            margin-bottom: 25px;

            animation: fadeUp 1s ease;
        }

        .hero h1 span {
            color: #7c5cff;
        }

        .hero p {
            max-width: 680px;

            margin: auto;

            color: #949ab0;

            font-size: 19px;

            line-height: 1.8;

            animation: fadeUp 1.3s ease;
        }

        .hero-buttons {
            margin-top: 35px;

            display: flex;
            justify-content: center;

            gap: 15px;

            flex-wrap: wrap;
        }

        .btn {
            display: inline-block;

            padding: 14px 28px;

            border-radius: 30px;

            text-decoration: none;

            font-weight: bold;

            transition: 0.3s;
        }

        .primary {
            background: #7c5cff;
            color: white;
        }

        .secondary {
            border: 1px solid #34394d;
            color: white;
        }

        .btn:hover {
            transform: translateY(-5px);

            box-shadow: 0 15px 35px rgba(124,92,255,0.25);
        }

        /* ================= MOVING ORBS ================= */

        .orb {
            position: absolute;

            border-radius: 50%;

            filter: blur(80px);

            opacity: 0.35;

            pointer-events: none;
        }

        .orb-1 {
            width: 320px;
            height: 320px;

            background: #7c5cff;

            top: 5%;
            left: 3%;

            animation: floatOne 9s infinite alternate ease-in-out;
        }

        .orb-2 {
            width: 280px;
            height: 280px;

            background: #00d4ff;

            right: 5%;
            bottom: 5%;

            animation: floatTwo 11s infinite alternate ease-in-out;
        }

        .orb-3 {
            width: 180px;
            height: 180px;

            background: #ff4fd8;

            top: 45%;
            right: 25%;

            animation: floatThree 7s infinite alternate ease-in-out;
        }

        /* ================= SECTIONS ================= */

        section {
            padding: 100px 7%;
        }

        .section-title {
            text-align: center;

            max-width: 700px;

            margin: 0 auto 55px;
        }

        .section-title h2 {
            font-size: 42px;

            margin-bottom: 15px;
        }

        .section-title p {
            color: #9298aa;

            line-height: 1.7;
        }

        /* ================= CARDS ================= */

        .cards {
            display: grid;

            grid-template-columns: repeat(3, 1fr);

            gap: 25px;
        }

        .card {
            padding: 35px;

            background: rgba(255,255,255,0.035);

            border: 1px solid rgba(255,255,255,0.08);

            border-radius: 22px;

            transition: 0.4s;
        }

        .card:hover {
            transform: translateY(-10px);

            border-color: #7c5cff;

            background: rgba(124,92,255,0.07);
        }

        .icon {
            font-size: 45px;

            margin-bottom: 20px;
        }

        .card h3 {
            font-size: 24px;

            margin-bottom: 12px;
        }

        .card p {
            color: #9298aa;

            line-height: 1.7;
        }

        /* ================= PRODUCTS ================= */

        .products {
            display: grid;

            grid-template-columns: repeat(3, 1fr);

            gap: 25px;
        }

        .product {
            background: #0d1120;

            border: 1px solid #20263a;

            border-radius: 20px;

            overflow: hidden;

            transition: 0.4s;
        }

        .product:hover {
            transform: translateY(-8px);
        }

        .product-image {
            height: 200px;

            display: flex;
            align-items: center;
            justify-content: center;

            font-size: 65px;

            background: linear-gradient(
                135deg,
                #151b35,
                #0b0e1b
            );
        }

        .product-content {
            padding: 25px;
        }

        .product-content h3 {
            margin-bottom: 10px;
        }

        .product-content p {
            color: #9298aa;

            line-height: 1.6;
        }

        .price {
            margin: 18px 0;

            font-size: 23px;

            font-weight: bold;

            color: #8e7cff;
        }

        /* ================= STATS ================= */

        .stats {
            display: grid;

            grid-template-columns: repeat(4, 1fr);

            gap: 20px;
        }

        .stat {
            padding: 30px;

            text-align: center;

            background: rgba(255,255,255,0.035);

            border: 1px solid rgba(255,255,255,0.08);

            border-radius: 18px;
        }

        .stat h3 {
            font-size: 38px;

            color: #7c5cff;
        }

        .stat p {
            color: #9298aa;

            margin-top: 8px;
        }

        /* ================= CTA ================= */

        .cta {
            text-align: center;

            padding: 80px 20px;

            border-radius: 30px;

            background: linear-gradient(
                135deg,
                rgba(124,92,255,0.18),
                rgba(0,212,255,0.06)
            );

            border: 1px solid rgba(124,92,255,0.25);
        }

        .cta h2 {
            font-size: 45px;

            margin-bottom: 18px;
        }

        .cta p {
            max-width: 620px;

            margin: auto auto 30px;

            color: #9298aa;

            line-height: 1.7;
        }

        /* ================= FOOTER ================= */

        footer {
            padding: 40px 7%;

            display: flex;

            justify-content: space-between;

            align-items: center;

            flex-wrap: wrap;

            gap: 20px;

            border-top: 1px solid rgba(255,255,255,0.08);
        }

        footer p {
            color: #666c80;
        }

        /* ================= ANIMATIONS ================= */

        @keyframes fadeUp {

            from {
                opacity: 0;
                transform: translateY(30px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }

        }

        @keyframes fadeDown {

            from {
                opacity: 0;
                transform: translateY(-20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }

        }

        @keyframes floatOne {

            from {
                transform: translate(0,0);
            }

            to {
                transform: translate(130px,80px);
            }

        }

        @keyframes floatTwo {

            from {
                transform: translate(0,0);
            }

            to {
                transform: translate(-100px,-90px);
            }

        }

        @keyframes floatThree {

            from {
                transform: scale(1);
            }

            to {
                transform: scale(1.5) translate(-70px,70px);
            }

        }

        /* ================= MOBILE ================= */

        @media (max-width: 900px) {

            nav ul {
                display: none;
            }

            .cards,
            .products {
                grid-template-columns: 1fr;
            }

            .stats {
                grid-template-columns: repeat(2, 1fr);
            }

        }

        @media (max-width: 500px) {

            nav {
                padding: 0 20px;
            }

            section {
                padding: 70px 20px;
            }

            .hero h1 {
                font-size: 45px;
            }

            .hero p {
                font-size: 16px;
            }

            .stats {
                grid-template-columns: 1fr;
            }

            .cta h2 {
                font-size: 32px;
            }

        }

    </style>
</head>

<body>

    <!-- ================= NAVIGATION ================= -->

    <nav>

        <div class="logo">
            NEX<span>ORA</span>
        </div>

        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#vision">Vision</a></li>
            <li><a href="#products">Products</a></li>
            <li><a href="#about">About</a></li>
        </ul>

        <a href="#products" class="nav-btn">
            Explore
        </a>

    </nav>


    <!-- ================= HERO ================= -->

    <section class="hero" id="home">

        <div class="orb orb-1"></div>
        <div class="orb orb-2"></div>
        <div class="orb orb-3"></div>

        <div class="hero-content">

            <div class="badge">
                🚀 Build What's Next
            </div>

            <h1>
                Where the Next
                <span>Generation Builds.</span>
            </h1>

            <p>
                Discover modern digital products, creative resources,
                learning tools and technology designed to help you
                turn ideas into reality.
            </p>

            <div class="hero-buttons">

                <a href="#products" class="btn primary">
                    Explore Products
                </a>

                <a href="#vision" class="btn secondary">
                    Our Vision
                </a>

            </div>

        </div>

    </section>


    <!-- ================= VISION ================= -->

    <section id="vision">

        <div class="section-title">

            <h2>Create. Learn. Launch.</h2>

            <p>
                NEXORA is designed around three simple steps
                for turning ideas into real digital projects.
            </p>

        </div>

        <div class="cards">

            <div class="card">

                <div class="icon">🎨</div>

                <h3>Create</h3>

                <p>
                    Build websites, portfolios, UI designs
                    and digital products with modern resources.
                </p>

            </div>

            <div class="card">

                <div class="icon">🧠</div>

                <h3>Learn</h3>

                <p>
                    Learn coding, AI, design and digital skills
                    through practical projects and resources.
                </p>

            </div>

            <div class="card">

                <div class="icon">🚀</div>

                <h3>Launch</h3>

                <p>
                    Take your ideas from concept to website,
                    product, business or startup.
                </p>

            </div>

        </div>

    </section>


    <!-- ================= PRODUCTS ================= -->

    <section id="products">

        <div class="section-title">

            <h2>Featured Products</h2>

            <p>
                Ready-to-use digital resources for creators,
                developers and entrepreneurs.
            </p>

        </div>

        <div class="products">

            <div class="product">

                <div class="product-image">
                    🌐
                </div>

                <div class="product-content">

                    <h3>Business Website</h3>

                    <p>
                        A modern responsive website template
                        for small businesses.
                    </p>

                    <div class="price">
                        ₹499
                    </div>

                    <a href="#" class="btn primary">
                        View Product
                    </a>

                </div>

            </div>


            <div class="product">

                <div class="product-image">
                    🎨
                </div>

                <div class="product-content">

                    <h3>Portfolio Template</h3>

                    <p>
                        A professional portfolio template
                        for developers and creators.
                    </p>

                    <div class="price">
                        ₹299
                    </div>

                    <a href="#" class="btn primary">
                        View Product
                    </a>

                </div>

            </div>


            <div class="product">

                <div class="product-image">
                    🤖
                </div>

                <div class="product-content">

                    <h3>AI Starter Kit</h3>

                    <p>
                        Starter resources for creating
                        AI-powered digital projects.
                    </p>

                    <div class="price">
                        ₹699
                    </div>

                    <a href="#" class="btn primary">
                        View Product
                    </a>

                </div>

            </div>

        </div>

    </section>


    <!-- ================= STATS ================= -->

    <section>

        <div class="stats">

            <div class="stat">
                <h3>10+</h3>
                <p>Digital Products</p>
            </div>

            <div class="stat">
                <h3>5+</h3>
                <p>Learning Resources</p>
            </div>

            <div class="stat">
                <h3>100%</h3>
                <p>Creator Focus</p>
            </div>

            <div class="stat">
                <h3>24/7</h3>
                <p>Digital Access</p>
            </div>

        </div>

    </section>


    <!-- ================= ABOUT ================= -->

    <section id="about">

        <div class="cta">

            <h2>Have an idea?</h2>

            <p>
                Don't just imagine it. Create it, learn what you need,
                launch your project and build what's next.
            </p>

            <a href="#products" class="btn primary">
                Start Building
            </a>

        </div>

    </section>


    <!-- ================= FOOTER ================= -->

    <footer>

        <div class="logo">
            NEX<span>ORA</span>
        </div>

        <p>
            © 2026 NEXORA. Where the Next Generation Builds.
        </p>

    </footer>


    <script>

        // Smooth button interaction
        document.querySelectorAll('a[href="#"]').forEach(button => {

            button.addEventListener("click", function(event) {

                event.preventDefault();

                alert("Product page coming soon!");

            });

        });


        // Scroll reveal animation
        const elements = document.querySelectorAll(
            ".card, .product, .stat, .cta"
        );

        const observer = new IntersectionObserver(
            function(entries) {

                entries.forEach(function(entry) {

                    if (entry.isIntersecting) {

                        entry.target.style.opacity = "1";
                        entry.target.style.transform = "translateY(0)";

                    }

                });

            },
            {
                threshold: 0.15
            }
        );


        elements.forEach(function(element) {

            element.style.opacity = "0";
            element.style.transform = "translateY(30px)";
            element.style.transition = "0.7s ease";

            observer.observe(element);

        });

    </script>

</body>
</html>