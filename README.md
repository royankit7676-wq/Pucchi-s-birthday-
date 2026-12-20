<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pucchi & Puchuu · vintage birthday</title>
    <!-- aesthetic font: handwritten & old-style -->
    <link href="https://fonts.googleapis.com/css2?family=La+Belle+Aurore&family=Nothing+You+Could+Do&family=Special+Elite&display=swap" rel="stylesheet">
    <!-- font awesome for cute emojis -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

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
</head>
<body>
    <div class="page">

        <!-- VINTAGE MUSIC PLAYER -->
        <div class="music-box">
            <span class="music-icon"><i class="fas fa-gramophone"></i> 🎵📻</span>
            <span style="font-family: 'Special Elite'; margin: 0 5px;">birthday song</span>
            <audio controls autoplay loop>
                <source src="happy-birthday.mp3" type="audio/mpeg">
                <source src="https://files.freemusicarchive.org/storage-freemusicarchive-org/music/no_curator/Scott_Gratton/Retro_Classics/Scott_Gratton_-_03_-_Swing_Swing_Paradise.mp3" type="audio/mpeg">
                Your browser doesn't support the vintage audio element. 🎼
            </audio>
            <span style="margin-left: 5px;">🎶🎧</span>
        </div>
        
        <!-- HEADER with her beautiful name -->
        <div style="display: flex; align-items: baseline; gap: 10px; flex-wrap: wrap;">
            <h1 class="handwritten"> 
                <span class="pucchi-name">🎂 Pucchi 🎂</span>
            </h1>
            <span class="heart-emojis">✨🎈✨</span>
        </div>
        <p style="font-size: 1.3rem; color: #846158; margin-top: -0.3rem;">
            <i class="fas fa-birthday-cake"></i> happy birthday to my girl, my crush, my forever . . . 
        </p>
        
        <!-- ============ 📸 7 PHOTOS OF PUCCHI ============ -->
        <div class="photo-gallery">
            <div class="polaroid">
                <img src="photo1.jpg" 
                     alt="Pucchi - First memory"
                     onerror="this.onerror=null; this.src='https://placekitten.com/220/180?random=11'; this.nextElementSibling.style.display='block';">
                <div class="caption">🎂 our beginning · 1st.jpg</div>
                <div class="error-message">🌸</div>
            </div>
            
            <div class="polaroid">
                <img src="photo2.jpg" 
                     alt="Pucchi - photo6"
                     onerror="this.onerror=null; this.src='https://placekitten.com/220/181?random=26'; this.nextElementSibling.style.display='block';">
                <div class="caption">🌼 photo6.jpg · birthday girl</div>
                <div class="error-message">✨</div>
            </div>
            
            <div class="polaroid">
                <img src="photo3.jpg" 
                     alt="Pucchi smile"
                     onerror="this.onerror=null; this.src='https://placekitten.com/218/180?random=31'; this.nextElementSibling.style.display='block';">
                <div class="caption">🌷 pucchi · sunshine</div>
                <div class="error-message">💫</div>
            </div>
            
            <div class="polaroid">
                <img src="photo4.jpg" 
                     alt="Pucchi dreamy"
                     onerror="this.onerror=null; this.src='https://placekitten.com/221/179?random=44'; this.nextElementSibling.style.display='block';">
                <div class="caption">🍂 fifteen years ago</div>
                <div class="error-message">🌙</div>
            </div>
            
            <div class="polaroid">
                <img src="photo5.jpg" 
                     alt="Pucchi soft"
                     onerror="this.onerror=null; this.src='https://placekitten.com/219/182?random=55'; this.nextElementSibling.style.display='block';">
                <div class="caption">☕️ 5 months gf</div>
                <div class="error-message">💕</div>
            </div>
            
            <div class="polaroid">
                <img src="photo6.jpg" 
                     alt="Pucchi vintage"
                     onerror="this.onerror=null; this.src='https://placekitten.com/222/178?random=63'; this.nextElementSibling.style.display='block';">
                <div class="caption">🕰️ those eyes</div>
                <div class="error-message">👀</div>
            </div>
            
            <div class="polaroid">
                <img src="photo7.jpg" 
                     alt="Pucchi love"
                     onerror="this.onerror=null; this.src='https://placekitten.com/217/183?random=77'; this.nextElementSibling.style.display='block';">
                <div class="caption">🤍 my crush, my girl</div>
                <div class="error-message">💖</div>
            </div>
        </div>
        
        <!-- EMOJI DIVIDER -->
        <div class="emoji-line">
            🎂 • 🎁 • 🎈 • 🕯️ • 💌 • 💕
        </div>
        
        <!-- 💖 HAND-WRITTEN BIRTHDAY LETTER for Pucchi 💖 -->
        <div class="love-letter">
            <div class="letter-head">
                <span>🎂🎉</span> Happy Birthday, my dearest Pucchi! 
                <span>🎉🎂</span>
            </div>
            <div class="letter-body">
                Today the world celebrates the day you were born — and I celebrate the day my heart found its favourite person. Two years ago, I called you my crush, silently, every single day. And now, five months of you being my girlfriend, and my heart still races like it's that very first day. 🎈

                Pucchi, your name itself sounds like warm candlelight and birthday candles. You've turned my ordinary days into vintage love letters. Every photo of yours — 1st, photo6, and every candid frame — holds a universe I want to live in. 🌙

                On your birthday, I want to give you all the stars in this sepia sky. You are the poetry I never knew how to write, the melody I always hummed. I promise to always look at you the way I did when you were just my crush — except now, I get to hold your hand and wish you happy birthday every year. 🤍

                May this year bring you endless joy, soft smiles, and everything your heart desires. I love you more than all the vintage memories we've made and all the ones we're yet to create.

                Happy Birthday, Pucchi! 🎂💖  
                Forever yours,  
                Puchuu    
            </div>
            <div class="letter-signature">
                <i class="fas fa-crown"></i> your Puchuu 🌹✍️
            </div>
        </div>
        
        <!-- FOOTER -->
        <div class="vintage-footer">
            <span style="font-size: 1.5rem;">🎂🎁🎈</span> <br/>
            made with vintage soul & endless love — for Pucchi, from Puchuu <br/>
            <span style="font-family: 'La Belle Aurore';"> happy birthday · 5 months + infinity </span> 
            <span style="font-size: 1.3rem;">✨🍃</span>
        </div>
    </div>

    <!-- JavaScript to ensure ALL images show and handle fallbacks properly -->
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            console.log("🎂 Vintage birthday website loaded for Pucchi 💖");
            
            const images = document.querySelectorAll('.polaroid img');
            
            images.forEach((img, index) => {
                img.addEventListener('error', function imageErrorHandler(e) {
                    console.log(`Fixing image ${index + 1} that failed to load`);
                    
                    const fallbackImages = [
                        'https://images.unsplash.com/photo-1522673607200-164d1b6ce486?w=400',
                        'https://images.unsplash.com/photo-1516589091380-5d8e87df6999?w=400',
                        'https://images.unsplash.com/photo-1469334031218-e382a71b716b?w=400',
                        'https://images.unsplash.com/photo-1509785307050-d4066910ec1d?w=400',
                        'https://images.unsplash.com/photo-1494774157365-9e04c6720e47?w=400',
                        'https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?w=400',
                        'https://images.unsplash.com/photo-1506097425191-7ad538b29cef?w=400'
                    ];
                    
                    if (!this.src.includes('unsplash')) {
                        this.src = fallbackImages[index] || fallbackImages[0];
                        this.alt = `Pucchi - vintage birthday memory ${index + 1}`;
                    }
                    
                    this.style.backgroundColor = '#f5e6df';
                    this.style.padding = '1rem';
                });
                
                if (!img.complete || img.naturalHeight === 0) {
                    img.dispatchEvent(new Event('error'));
                }
            });
            
            const audio = document.querySelector('audio');
            if (audio) {
                audio.volume = 0.3;
                
                document.body.addEventListener('click', function playAudio() {
                    audio.play().catch(e => console.log('Audio play delayed'));
                    document.body.removeEventListener('click', playAudio);
                }, { once: true });
            }
        });
    </script>
</body>
</html>
