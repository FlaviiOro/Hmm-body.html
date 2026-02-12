<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Body of Fire | Igor Josifov</title>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600&family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #000;
            color: #fff;
            font-family: 'Montserrat', sans-serif;
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* --- Hero Section --- */
        .hero {
            position: relative;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #1a0e0e 0%, #0a0a0a 50%, #1a0e0e 100%);
            background-size: 200% 200%;
            animation: gradientShift 8s ease infinite;
        }

        @keyframes gradientShift {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }

        .hero-content {
            position: relative;
            z-index: 10;
            text-align: center;
            padding: 0 30px;
            max-width: 1000px;
        }

        .hero-title {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(48px, 10vw, 110px);
            font-weight: 300;
            letter-spacing: 12px;
            margin-bottom: 25px;
            text-transform: uppercase;
            background: linear-gradient(90deg, #ffd700, #ffed4e, #ffd700);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: shine 3s linear infinite;
        }

        @keyframes shine { to { background-position: 200% center; } }

        .hero-subtitle {
            font-size: clamp(16px, 2.5vw, 22px);
            font-weight: 300;
            letter-spacing: 5px;
            margin-bottom: 20px;
            color: #ddd;
        }

        .hero-location {
            font-size: clamp(12px, 1.8vw, 15px);
            letter-spacing: 3px;
            color: #ffd700;
            margin-bottom: 50px;
            text-transform: uppercase;
        }

        /* --- Story Section --- */
        .story {
            padding: 120px 30px;
            background: #0a0a0a;
            text-align: center;
        }

        .section-label {
            font-size: 10px;
            letter-spacing: 5px;
            color: #ffd700;
            margin-bottom: 25px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .story-title {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(32px, 5vw, 52px);
            font-weight: 300;
            margin-bottom: 50px;
            line-height: 1.4;
            color: #fff;
        }

        .story-text {
            max-width: 750px;
            margin: 0 auto 35px;
            font-size: clamp(15px, 2vw, 17px);
            line-height: 2;
            color: #bbb;
            font-weight: 300;
        }

        .highlight { color: #ffd700; font-weight: 400; }

        /* --- Video Section --- */
        .video-section {
            padding: 100px 30px;
            background: #050505;
        }

        .video-grid {
            max-width: 1100px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .video-container {
            position: relative;
            width: 100%;
            padding-bottom: 56.25%; /* 16:9 Aspect Ratio */
            background: #1a1a1a;
            border-radius: 4px;
            overflow: hidden;
            box-shadow: 0 8px 30px rgba(0,0,0,0.6);
            transition: transform 0.4s ease;
        }

        .video-container:hover {
            transform: scale(1.02);
            box-shadow: 0 12px 40px rgba(255, 215, 0, 0.2);
        }

        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        /* --- CTA Grid --- */
        .cta-section {
            padding: 120px 30px;
            background: linear-gradient(135deg, #1a0e0e 0%, #0a0a0a 100%);
            text-align: center;
        }

        .cta-grid {
            max-width: 900px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 18px;
        }

        .cta-button {
            padding: 28px 35px;
            border: 2px solid #ffd700;
            color: #ffd700;
            text-decoration: none;
            font-size: 12px;
            letter-spacing: 3px;
            text-transform: uppercase;
            font-weight: 600;
            transition: all 0.4s;
        }

        .cta-button:hover {
            background: #ffd700;
            color: #000;
        }

        .footer {
            padding: 70px 30px;
            text-align: center;
            border-top: 1px solid #1a1a1a;
            font-size: 11px;
            color: #777;
        }
    </style>
</head>
<body>

<section class="hero">
    <div class="hero-content">
        <h1 class="hero-title">Body of Fire</h1>
        <p class="hero-subtitle">The Unified Archive of Igor Josifov</p>
        <p class="hero-location">Embassy of Macedonia • Paris • Winter 2026</p>
    </div>
</section>

<section class="story">
    <div class="section-label">The Recovery</div>
    <h2 class="story-title">8 Years of Legal Silence. <br> 600 Works Reclaimed.</h2>
    <p class="story-text">
        Following a landmark legal victory in mid-2025, Igor Josifov has recovered his life's archive from the United States and Germany. 
        Currently in residence in <span class="highlight">Paris</span>, Josifov is executing a permanent mural commission for the <span class="highlight">Embassy of Macedonia</span>, while simultaneously exhibiting the recovered collection.
    </p>
    <p class="story-text">
        Utilizing his signature <span class="highlight">fire-reflection technique</span>, these works represent 25 years of exploring the human form through the lens of destruction and rebirth.
    </p>
</section>

<section class="video-section">
    <div class="section-label" style="text-align: center; margin-bottom: 60px;">The Process</div>
    <div class="video-grid">
        <div class="video-container">
            <iframe src="https://www.youtube.com/embed/Ic8WsaDs1IE" title="Taming Fire Technique" allowfullscreen></iframe>
        </div>
        <div class="video-container">
            <iframe src="https://www.youtube.com/embed/7gUQ9qDA9MU" title="Body of Fire - Exhibition" allowfullscreen></iframe>
        </div>
        <div class="video-container">
            <iframe src="https://www.youtube.com/embed/itHhjQbrFXg" title="Embassy Mural Work" allowfullscreen></iframe>
        </div>
    </div>
</section>

<section class="cta-section">
    <div class="cta-grid">
        <a href="mailto:info@igorjosifov.org" class="cta-button">Private Viewing Request</a>
        <a href="https://igorjosifov.org/art-collect-shop" class="cta-button">Collect Original Works</a>
        <a href="https://www.artfire.store/" class="cta-button">Edition Prints</a>
    </div>
</section>

<footer class="footer">
    <p>&copy; 2026 Igor Josifov Studio • San Francisco | Paris | Skopje</p>
</footer>

</body>
</html>
