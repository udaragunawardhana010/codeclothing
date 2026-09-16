<!DOCTYPE html>
<html lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teen Clothing - Sri Lanka</title>
    <style>
        /* මූලික සැකසුම් (General Styles) */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
            background-color: var(--light-gray);
        }

        /* වර්ණ මාලාව (Color Variables) */
        :root {
            --main-blue: #003366;
            --main-yellow: #FFD700;
            --women-pink: #FF1493;
            --men-green: #008000;
            --white: #ffffff;
            --light-gray: #f4f4f4;
        }

        /* Navigation Bar */
        header {
            background-color: var(--main-blue);
            color: var(--main-yellow);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 90%;
            margin: auto;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            text-transform: uppercase;
            color: var(--main-yellow);
            text-decoration: none;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: bold;
            font-size: 16px;
        }

        nav a:hover {
            color: var(--main-yellow);
        }

        /* මුල් පිටුව (Hero Section - Blue & Yellow) */
        .hero {
            background-color: var(--main-blue);
            color: var(--main-yellow);
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            color: var(--white);
        }

        .hero span {
            color: var(--main-yellow);
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--white);
            max-width: 600px;
            margin-bottom: 30px;
        }

        .btn-main {
            background-color: var(--main-yellow);
            color: var(--main-blue);
            padding: 15px 30px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            transition: 0.3s;
        }

        .btn-main:hover {
            background-color: #fff;
        }

        /* ජංගම යෙදුම් ප්‍රවර්ධනය (App Promo) */
        .app-promo {
            text-align: center;
            padding: 40px 20px;
            background-color: var(--white);
            border-bottom: 3px solid var(--main-yellow);
        }

        .app-promo h2 {
            color: var(--main-blue);
            font-size: 2rem;
        }
        
        .app-links {
            margin-top: 20px;
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        .btn-app {
            padding: 12px 25px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 8px;
            color: var(--white);
            transition: background-color 0.3s;
        }

        .btn-app.google {
            background-color: #4285F4;
        }

        .btn-app.apple {
            background-color: #000000;
        }
        
        /* කාණ්ඩ තෝරාගැනීම (Category Selection) */
        .category-section {
            padding: 50px 0;
        }

        .category-section.women {
            background: linear-gradient(to right, #ffe6f2, #fff9c4);
            border-top: 5px solid var(--women-pink);
        }

        .category-header.women {
            color: var(--women-pink);
            text-align: center;
            margin-bottom: 30px;
        }

        .category-section.men {
            background: linear-gradient(to right, #e8f5e9, #fff9c4);
            border-top: 5px solid var(--men-green);
        }

        .category-header.men {
            color: var(--men-green);
            text-align: center;
            margin-bottom: 30px;
        }

        /* ඇඳුම් කාඩ්පත් (Product Grid) */
        .container {
            width: 90%;
            margin: auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            padding: 15px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s;
        }

        .product-image {
            width: 100%;
            height: 250px;
            background-color: #ddd;
            border-radius: 5px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #666;
        }
        
        .product-title {
            font-size: 1.1rem;
            margin: 10px 0;
            font-weight: bold;
        }

        .product-price {
            color: var(--main-blue);
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 15px;
            display: block;
        }

        .btn-whatsapp {
            display: inline-block;
            background-color: #25D366; 
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
        }
        
        /* --- අප ගැන කොටස (NEW ABOUT SECTION) --- */
        .about-section {
            padding: 60px 20px;
            text-align: center;
            background-color: var(--white);
            border-top: 3px solid var(--main-yellow);
        }
        .about-section h2 {
            color: var(--main-blue);
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        .about-content {
            max-width: 800px;
            margin: auto;
            text-align: left;
            line-height: 1.8;
            font-size: 1.1rem;
            color: #333;
        }
        .about-content p {
            margin-bottom: 15px;
        }
        .group-signature {
            margin-top: 30px;
            text-align: right;
            font-size: 1.2rem;
            color: var(--main-blue);
        }

        /* සමාජ මාධ්‍ය බෙදාගැනීම (Share Section) */
        .share-section {
            text-align: center;
            padding: 50px 20px;
            background-color: var(--light-gray);
            border-top: 2px solid #ddd;
        }

        .share-buttons {
            margin-top: 20px;
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .share-buttons button {
            padding: 12px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            color: white;
            transition: opacity 0.3s;
        }

        .share-buttons button:nth-child(1) { /* WhatsApp */
            background-color: #25D366;
        }

        .share-buttons button:nth-child(2) { /* Facebook */
            background-color: #1877F2;
        }

        .share-buttons button:nth-child(3) { /* Twitter/X */
            background-color: #1DA1F2;
        }
        
        /* සම්බන්ධ කරගැනීමට (Contact Section) */
        .contact-section {
            background-color: var(--main-blue);
            color: white;
            text-align: center;
            padding: 40px 20px;
        }

        .contact-number {
            font-size: 2rem;
            color: var(--main-yellow);
            font-weight: bold;
            margin: 20px 0;
        }

        footer {
            background-color: #002244;
            color: #aaa;
            text-align: center;
            padding: 15px;
            font-size: 0.9rem;
        }

        /* Mobile Responsive */
        @media (max-width: 600px) {
            .hero h1 { font-size: 2.5rem; }
            .nav-container { flex-direction: column; gap: 10px; }
            .app-links { flex-direction: column; }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <a href="#" class="logo">Teen Clothing</a>
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#women">Women</a></li>
                    <li><a href="#men">Men</a></li>
                    <li><a href="#about">About</a></li> <li><a href="#share">Share</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="home" class="hero">
        <h1>Teen <span>Clothing</span></h1>
        <p>නවීන පන්නයේ ශ්‍රී ලාංකික තාරුණ්‍යයේ විලාසිතා එකතුව. සාමාන්‍ය ගමනට බිමනට සහ උත්සව අවස්ථාවන්ට ගැලපෙන හොඳම ඇඳුම්.</p>
        <a href="#app" class="btn-main">Mobile App Download කරන්න</a>
    </section>
    
    <section id="app" class="app-promo">
        <h2>🛍️ ඔබගේ ඇඳුම් මිලදී ගැනීම තවත් පහසුයි!</h2>
        <p>අපගේ Mobile Application එක දැන්ම Download කර පහසුවෙන් ඇණවුම් කරන්න.</p>
        <div class="app-links">
            <a href="#" class="btn-app google">Google Play Store</a>
            <a href="#" class="btn-app apple">Apple App Store</a>
        </div>
    </section>

    <section id="women" class="category-section women">
        <h2 class="category-header women">Women's Collection (කාන්තා)</h2>
        <div class="container">
            <div class="product-card"><div class="product-image">Product Image 01</div><h3 class="product-title">Floral Casual Frock</h3><span class="product-price">Rs. 2,500.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Women%20Product%2001%20(Price%20Rs.%202500)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
            <div class="product-card"><div class="product-image">Product Image 02</div><h3 class="product-title">Teen Trendy Top</h3><span class="product-price">Rs. 1,800.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Women%20Product%2002%20(Price%20Rs.%201800)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
            <div class="product-card"><div class="product-image">Product Image 03</div><h3 class="product-title">Denim Jeans</h3><span class="product-price">Rs. 3,200.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Women%20Product%2003%20(Price%20Rs.%203200)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
        </div>
    </section>

    <section id="men" class="category-section men">
        <h2 class="category-header men">Men's Collection (පිරිමි)</h2>
        <div class="container">
            <div class="product-card"><div class="product-image">Product Image 01</div><h3 class="product-title">Printed T-Shirt</h3><span class="product-price">Rs. 1,500.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Men%20Product%2001%20(Price%20Rs.%201500)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
            <div class="product-card"><div class="product-image">Product Image 02</div><h3 class="product-title">Casual Shirt</h3><span class="product-price">Rs. 2,800.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Men%20Product%2002%20(Price%20Rs.%202800)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
            <div class="product-card"><div class="product-image">Product Image 03</div><h3 class="product-title">Cargo Pants</h3><span class="product-price">Rs. 3,500.00</span><a href="https://wa.me/94740465946?text=I%20want%20to%20buy%20Men%20Product%2003%20(Price%20Rs.%203500)" target="_blank" class="btn-whatsapp">WhatsApp Order</a></div>
        </div>
    </section>
    
    <section id="about" class="about-section">
        <h2>අප ගැන (About Us)</h2>
        <div class="about-content">
            <p>Teen Clothing යනු ශ්‍රී ලාංකික නව යෞවන විලාසිතා ක්ෂේත්‍රයේ නවමු වෙනසක් ඇති කිරීමේ අරමුණින් **2025** වර්ෂයේදී ආරම්භ කරන ලද ව්‍යාපාරයකි.</p>
            <p>මෙම ව්‍යාපාරයේ නිර්මාතෘවරයා වන <b>Udara Gunawardhana</b> මහතාගේ මූලිකත්වයෙන්, නවීන පන්නයේ උසස් තත්ත්වයේ ඇඳුම් සාධාරණ මිලට පාරිභෝගිකයා වෙත ගෙන ඒම අපගේ ප්‍රමුඛ අරමුණයි.</p>
            <p>අපගේ සියලුම ඇණවුම් සහ ක්‍රියාවලීන් කළමනාකරණය කරනු ලබන්නේ,</p>
            <p class="group-signature"><b>Gunawardane group</b></p>
        </div>
    </section>

    <section id="share" class="share-section">
        <h2>🔗 මෙම වෙබ් අඩවිය බෙදාගන්න (Share)</h2>
        <p>ඔබගේ මිතුරන් අතර අපගේ නවතම විලාසිතා බෙදාහරින්න.</p>
        <div class="share-buttons">
            <button onclick="shareLink('whatsapp')">💬 WhatsApp</button>
            <button onclick="shareLink('facebook')">📘 Facebook</button>
            <button onclick="shareLink('twitter')">🐦 X / Twitter</button>
        </div>
    </section>

    <section id="contact" class="contact-section">
        <h2>අපව අමතන්න (Contact Us)</h2>
        <p>ඇණවුම් භාරදීම සහ වැඩි විස්තර සඳහා අප අමතන්න.</p>
        <div class="contact-number">📞 074 046 5946</div>
        <a href="https://wa.me/94740465946" class="btn-main">Chat on WhatsApp</a>
    </section>

    <footer>
        <p>&copy; 2025 Teen Clothing Sri Lanka. All Rights Reserved.</p>
    </footer>

    <script>
        function shareLink(platform) {
            const url = encodeURIComponent(window.location.href); 
            const text = encodeURIComponent("Teen Clothing - නවතම ශ්‍රී ලාංකික තරුණ විලාසිතා බලන්න!");

            let shareUrl = "";

            if (platform === 'whatsapp') {
                shareUrl = `https://wa.me/?text=${text}%20${url}`;
            } else if (platform === 'facebook') {
                shareUrl = `https://www.facebook.com/sharer/sharer.php?u=${url}&quote=${text}`;
            } else if (platform === 'twitter') {
                shareUrl = `https://twitter.com/intent/tweet?text=${text}&url=${url}`;
            }

            if (shareUrl) {
                window.open(shareUrl, '_blank', 'width=600,height=400');
            }
        }
    </script>

</body>
</html>