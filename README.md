    body {
        background: #fdfaf3;
        background-image: repeating-linear-gradient(45deg, rgba(200,170,140,0.03) 0px, rgba(200,170,140,0.03) 2px, transparent 2px, transparent 6px);
        font-family: 'Nothing You Could Do', 'La Belle Aurore', 'Courier New', cursive, sans-serif;
        color: #4e3e3a;
        padding: 2rem 1rem;
        line-height: 1.6;
        position: relative;
    }

    body::before {
        content: "";
        position: fixed;
        top: 0; left: 0; width: 100%; height: 100%;
        background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><filter id="noise"><feTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="1" stitchTiles="stitch"/></filter><rect width="100" height="100" filter="url(%23noise)" opacity="0.06"/></svg>');
        pointer-events: none;
        z-index: 999;
    }

    .page {
        max-width: 1000px;
        margin: 0 auto;
        background: rgba(255, 252, 240, 0.7);
        backdrop-filter: blur(1px);
        border: 1px solid #dccfc7;
        box-shadow: 10px 14px 18px -8px rgba(100, 70, 50, 0.1);
        padding: 2.2rem 2rem;
        border-radius: 3px 20px 3px 20px;
        position: relative;
        z-index: 2;
    }

    h1, h2 {
        font-family: 'Special Elite', 'La Belle Aurore', cursive;
        font-weight: 400;
        letter-spacing: 2px;
        text-transform: uppercase;
        font-size: 1.4rem;
        color: #785a4a;
        border-bottom: 1.5px dashed #b9a094;
        display: inline-block;
        padding-bottom: 0.2rem;
        margin-bottom: 1.5rem;
    }

    .handwritten {
        font-family: 'La Belle Aurore', cursive;
        font-size: 2.2rem;
        color: #91634e;
        text-shadow: 2px 2px 3px rgba(180, 130, 100, 0.1);
        margin-bottom: 0.2rem;
        border-bottom: none;
        text-transform: none;
        word-break: break-word;
    }

    .heart-emojis {
        font-size: 1.7rem;
        color: #b16262;
        margin: 0 5px;
    }

    .photo-gallery {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
        gap: 1.8rem 1.2rem;
        margin: 2.8rem 0 2.5rem;
        justify-items: center;
    }

    .polaroid {
        background: #fefaf0;
        padding: 0.8rem 0.8rem 1.8rem 0.8rem;
        box-shadow: 0 6px 12px rgba(120, 80, 60, 0.08), 0 2px 5px rgba(0,0,0,0.03);
        border: 1px solid #ede3db;
        transform: rotate(var(--rot, 0deg));
        transition: all 0.25s ease-in-out;
        width: 100%;
        max-width: 210px;
        border-radius: 1px 20px 1px 1px;
        display: flex;
        flex-direction: column;
        align-items: center;
        position: relative;
    }

    .polaroid:hover {
        transform: rotate(0deg) scale(1.03);
        box-shadow: 10px 16px 20px rgba(80, 50, 30, 0.12);
        border-color: #c4afa4;
    }

    .polaroid img {
        width: 100%;
        height: 170px;
        object-fit: cover;
        border: 1px solid #e7dbd1;
        border-radius: 1px;
        filter: sepia(0.45) contrast(0.93) brightness(1.04);
        transition: filter 0.3s;
        background-color: #f0e4d8;
    }

    .polaroid img:hover {
        filter: sepia(0.2) contrast(1.02);
    }

    .caption {
        margin-top: 0.7rem;
        font-family: 'Nothing You Could Do', cursive;
        font-size: 0.9rem;
        color: #775d53;
        letter-spacing: 1.2px;
        border-top: 0.5px dashed #cab9b1;
        padding-top: 0.6rem;
        width: 100%;
        text-align: center;
    }

    .polaroid:nth-child(1) { --rot: -1.3deg; }
    .polaroid:nth-child(2) { --rot: 2.4deg; }
    .polaroid:nth-child(3) { --rot: -2.8deg; }
    .polaroid:nth-child(4) { --rot: 1.8deg; }
    .polaroid:nth-child(5) { --rot: -1.9deg; }
    .polaroid:nth-child(6) { --rot: 3.1deg; }
    .polaroid:nth-child(7) { --rot: -2.2deg; }

    .love-letter {
        background: #fffcf7;
        border: 1px solid #ddd0c7;
        padding: 2.2rem 2rem;
        margin: 2.5rem 0 1.2rem;
        box-shadow: inset 0 0 18px #f1ebe6, 8px 8px 0 #e1d4cc40;
        font-family: 'Nothing You Could Do', 'La Belle Aurore', cursive;
        font-size: 1.25rem;
        color: #4a3832;
        border-radius: 2px 30px 2px 30px;
        position: relative;
        background-image: linear-gradient(to bottom, rgba(220,190,170,0.05), rgba(245,235,220,0.2));
        word-wrap: break-word;
    }

    .letter-head {
        display: flex;
        align-items: baseline;
        gap: 10px;
        color: #a66a5c;
        font-size: 1.7rem;
    }

    .letter-body {
        white-space: pre-wrap;
        line-height: 1.9;
        margin-top: 0.7rem;
        font-weight: 400;
        text-shadow: 0.4px 0.4px 0 rgba(255,255,255,0.8);
    }

    .letter-signature {
        margin-top: 1.8rem;
        text-align: right;
        font-size: 1.7rem;
        font-family: 'La Belle Aurore', cursive;
        color: #7a5547;
        border-top: 1px dashed #cbaaa0;
        padding-top: 1.1rem;
    }

    .music-box {
        background: #e7dbcf57;
        padding: 0.8rem 1.2rem;
        border-radius: 40px 8px 40px 8px;
        border: 1px solid #d1bcb0;
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 1rem;
        flex-wrap: wrap;
        backdrop-filter: blur(3px);
        color: #5b4440;
    }

    .music-icon {
        font-size: 1.6rem;
    }

    audio {
        opacity: 0.75;
        filter: sepia(0.6);
        width: 240px;
        height: 38px;
        border-radius: 50px;
    }

    .emoji-line {
        font-size: 1.7rem;
        word-spacing: 0.9rem;
        margin: 1.2rem 0 0.8rem;
        color: #aa7a6b;
        text-align: center;
    }

    .vintage-footer {
        margin-top: 2rem;
        text-align: center;
        color: #988078;
        font-size: 1rem;
        border-top: 1px dashed #ccb9b0;
        padding-top: 1.5rem;
    }

    @media (max-width: 650px) {
        .page { padding: 1.5rem 1rem; }
        .handwritten { font-size: 1.8rem; }
    }

    .pucchi-name {
        background: #ffe8e1;
        padding: 0.1rem 0.6rem;
        border-radius: 30px 6px 30px 6px;
        font-style: italic;
    }
    .puchuu-name {
        font-weight: bold;
        color: #7b5e55;
    }
    i, em { color: #a17061; }
    
    .error-message {
        display: none;
        color: #b16262;
        font-size: 0.8rem;
        margin-top: 0.3rem;
    }
    
    @keyframes fadeIn {
        0% { opacity: 0.5; transform: translateY(6px); }
        100% { opacity: 1; transform: translateY(0); }
    }
    .page { animation: fadeIn 2.2s ease; }
</style>
