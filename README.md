<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Союз Советских Социалистических Республик - Вечная Слава</title>
    <!-- Tailwind CSS for layout -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Playfair+Display:ital,wght@0,700;1,400&family=Rubik:wght@400;700;900&display=swap');
        
        body {
            font-family: 'Rubik', sans-serif;
            background-color: #0f0202;
            overflow-x: hidden;
        }

        /* Soviet constructivist gradients */
        .soviet-gradient {
            background: linear-gradient(135deg, #800000 0%, #b30000 50%, #e60000 100%);
        }

        .gold-glow {
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.8), 0 0 20px rgba(255, 215, 0, 0.5);
        }

        .red-glow {
            box-shadow: 0 0 15px rgba(230, 0, 0, 0.6);
        }

        /* Scanline effect */
        .scanlines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(
                rgba(18, 16, 16, 0) 50%, 
                rgba(0, 0, 0, 0.25) 50%
            ), linear-gradient(
                90deg,
                rgba(255, 0, 0, 0.06),
                rgba(0, 255, 0, 0.02),
                rgba(0, 0, 255, 0.06)
            );
            background-size: 100% 4px, 3px 100%;
            pointer-events: none;
            z-index: 999;
        }

        /* Constructivist border design */
        .constructivist-border {
            border: 8px double #ffd700;
            clip-path: polygon(0 0, 100% 0, 100% 90%, 95% 100%, 0 100%);
        }

        /* Star rotation animation */
        @keyframes rotate-star {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .spinning-star {
            animation: rotate-star 20s linear infinite;
        }
    </style>
</head>
<body class="text-gray-100 relative min-h-screen selection:bg-yellow-500 selection:text-red-900">

    <!-- CRT Screen Scanlines -->
    <div class="scanlines"></div>

    <!-- Background Space & Star Particle Field -->
    <canvas id="starfield" class="fixed top-0 left-0 w-full h-full -z-10 pointer-events-none opacity-40"></canvas>

    <!-- Main Container -->
    <div class="max-w-6xl mx-auto px-4 py-8 relative z-10">
        
        <!-- Top Slogan -->
        <div class="text-center mb-8 border-b-2 border-yellow-500 pb-4">
            <p class="text-xs md:text-sm tracking-[0.3em] text-yellow-500 font-bold uppercase">
                ☭ Пролетарии всех стран, соединяйтесь! ☭
            </p>
        </div>

        <!-- Hero Section -->
        <header class="text-center mb-12">
            <div class="inline-block mb-4 relative">
                <!-- Red/Gold Star -->
                <svg class="w-20 h-20 mx-auto text-yellow-500 spinning-star filter drop-shadow-[0_0_10px_rgba(255,215,0,0.8)]" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M12 .587l3.668 7.431 8.2 1.192-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.857 1.4-8.168L.132 9.21l8.2-1.192z"/>
                </svg>
                <div class="absolute inset-0 flex items-center justify-center pt-2">
                    <span class="text-red-800 font-bold text-xl">☭</span>
                </div>
            </div>

            <h1 class="text-3xl md:text-6xl font-black text-yellow-500 tracking-wider gold-glow mb-4 uppercase leading-none">
                Союз Советских Социалистических Республик
            </h1>
            <p class="text-lg md:text-2xl text-red-500 font-bold tracking-widest uppercase">
                СССР
            </p>
        </header>

        <!-- Image Showcase Section (png_1) -->
        <section class="mb-16 max-w-4xl mx-auto">
            <div class="constructivist-border bg-red-950 p-4 md:p-8 soviet-gradient relative overflow-hidden shadow-2xl">
                <!-- Constructivist stripes -->
                <div class="absolute -top-10 -left-10 w-40 h-10 bg-yellow-500 rotate-45 transform"></div>
                
                <h2 class="text-2xl md:text-3xl font-black text-yellow-400 mb-6 text-center tracking-widest flex items-center justify-center gap-2">
                    <span>★</span> ВЕЛИКИЕ ИСТОРИЧЕСКИЕ СВЕРШЕНИЯ <span>★</span>
                </h2>

                <!-- Core Image Container -->
                <div class="relative group">
                    <!-- Standard image tag linking to your png_1 file -->
                    <img id="soviet-hero-img" src="png_1" alt="Слава советского народа (png_1)" 
                         class="w-full h-auto object-cover rounded border-4 border-yellow-500 shadow-2xl transition duration-500 group-hover:scale-[1.01]"
                         onerror="showFallbackImage(this)">
                    
                    <div class="absolute bottom-0 left-0 right-0 bg-black/80 p-3 text-center border-t-2 border-yellow-500">
                        <p class="text-xs md:text-sm text-yellow-400 font-semibold tracking-wider">
                            Показ исторической иллюстрации: <span class="underline">png_1</span>
                        </p>
                    </div>
                </div>

                <p class="mt-6 text-sm md:text-base text-yellow-100 text-center leading-relaxed">
                    Трудом советского народа была выкована эта стальная земля. Под сиянием Красной Звезды мы победили голод, сокрушили фашизм и проложили путь к звёздам!
                </p>
            </div>
        </section>

        <!-- Interactive Web Audio Synth (USSR Anthem) -->
        <section class="mb-16 max-w-2xl mx-auto text-center">
            <div class="bg-black/80 border-2 border-yellow-500 p-6 rounded-lg red-glow">
                <h3 class="text-xl font-bold text-yellow-500 mb-2 tracking-wider">☭ Восьмибитный Электронный Гимн СССР ☭</h3>
                <p class="text-xs text-gray-400 mb-4">Синтезировано в реальном времени с помощью HTML5 Web Audio API. Нажмите кнопку ниже, чтобы услышать величественную мелодию!</p>
                
                <div class="flex justify-center gap-4">
                    <button id="btn-play" onclick="playAnthem()" class="px-6 py-3 bg-yellow-500 text-red-950 font-bold rounded hover:bg-yellow-400 transition transform hover:scale-105 active:scale-95 flex items-center gap-2">
                        <!-- Play Icon -->
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                        Играть Гимн
                    </button>
                    <button id="btn-stop" onclick="stopAnthem()" class="px-6 py-3 bg-red-700 text-white font-bold rounded hover:bg-red-600 transition transform hover:scale-105 active:scale-95 flex items-center gap-2 opacity-50 cursor-not-allowed" disabled>
                        <!-- Stop Icon -->
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>
                        Остановить
                    </button>
                </div>
                
                <div id="playback-status" class="mt-3 text-xs text-yellow-400/80 italic">Текущий статус: Готов к воспроизведению</div>
            </div>
        </section>

        <!-- Three Columns of Accomplishments -->
        <section class="grid md:grid-cols-3 gap-8 mb-16">
            
            <!-- Column 1 -->
            <div class="bg-red-950/40 border-l-4 border-yellow-500 p-6 hover:bg-red-900/30 transition">
                <div class="text-3xl mb-3">🚀</div>
                <h4 class="text-xl font-bold text-yellow-400 mb-2">Покорение космоса</h4>
                <p class="text-sm text-gray-300 leading-relaxed">
                    В 1957 году первый искусственный спутник Земли «Спутник-1» пронзил небеса. В 1961 году герой Юрий Гагарин совершил первый в истории полёт в космос, зажгя Красную Звезду среди звёзд.
                </p>
            </div>

            <!-- Column 2 -->
            <div class="bg-red-950/40 border-l-4 border-yellow-500 p-6 hover:bg-red-900/30 transition">
                <div class="text-3xl mb-3">🏭</div>
                <h4 class="text-xl font-bold text-yellow-400 mb-2">Индустриальное чудо</h4>
                <p class="text-sm text-gray-300 leading-relaxed">
                    За считанные пятилетки советские трудящиеся проявили невероятную волю, построив могучую индустриальную державу и показав беспрецедентные темпы развития.
                </p>
            </div>

            <!-- Column 3 -->
            <div class="bg-red-950/40 border-l-4 border-yellow-500 p-6 hover:bg-red-900/30 transition">
                <div class="text-3xl mb-3">🛡️</div>
                <h4 class="text-xl font-bold text-yellow-400 mb-2">Спасение цивилизации</h4>
                <p class="text-sm text-gray-300 leading-relaxed">
                    В годы Великой Отечественной войны советские воины сломили натиск фашизма своей несгибаемой волей и водрузили Знамя Победы над Рейхстагом в Берлине.
                </p>
            </div>

        </section>

        <!-- Quote Carousel -->
        <section class="mb-16 text-center max-w-3xl mx-auto">
            <div class="p-8 bg-gradient-to-r from-red-900/20 via-red-950/50 to-red-900/20 rounded-xl border border-yellow-500/30">
                <p class="text-yellow-500 text-2xl mb-4">“</p>
                <blockquote id="quote-text" class="text-lg md:text-xl italic font-semibold text-gray-200 mb-4 transition-all duration-500">
                    «Земля — колыбель разума, но нельзя вечно жить в колыбели.»
                </blockquote>
                <cite id="quote-author" class="text-sm text-yellow-500 font-bold block">— К. Э. Циолковский (Пионер космонавтики)</cite>
            </div>
        </section>

        <!-- Footer -->
        <footer class="text-center border-t border-yellow-500/30 pt-8 pb-12 text-sm text-gray-500">
            <p class="mb-2">☭ Ура! Слава великому советскому народу! ☭</p>
            <p class="text-xs">Синтез звука и визуализация выполнены в реальном времени с помощью чистого кода.</p>
        </footer>

    </div>

    <!-- Background Anim, Audio and Image Fallback -->
    <script>
        // ----------------- 1. Canvas Stars and Gold Dust Particles -----------------
        const canvas = document.getElementById('starfield');
        const ctx = canvas.getContext('2d');

        let particles = [];
        const maxParticles = 50;

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor() {
                this.reset();
            }
            reset() {
                this.x = Math.random() * canvas.width;
                this.y = canvas.height + Math.random() * 100;
                this.size = Math.random() * 3 + 1;
                this.speedY = -(Math.random() * 1.5 + 0.5);
                this.color = Math.random() > 0.3 ? '#ffd700' : '#ff3333';
                this.alpha = Math.random() * 0.5 + 0.2;
            }
            update() {
                this.y += this.speedY;
                if (this.y < -10) {
                    this.reset();
                }
            }
            draw() {
                ctx.save();
                ctx.globalAlpha = this.alpha;
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }

        for (let i = 0; i < maxParticles; i++) {
            particles.push(new Particle());
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animate);
        }
        animate();


        // ----------------- 2. Soviet Quote Rotator -----------------
        const quotes = [
            { text: "«Земля — колыбель разума, но нельзя вечно жить в колыбели.»", author: "— К. Э. Циолковский (Пионер космонавтики)" },
            { text: "«Пролетарии всех стран, соединяйтесь!»", author: "— Манифест Коммунистической партии" },
            { text: "«Главная сила в человеке — это сила духа.»", author: "— Юрий Гагарин" },
            { text: "«Искусство не должно быть украшением, оно должно быть боевым барабаном.»", author: "— Советский конструктивизм" }
        ];
        let currentQuoteIndex = 0;
        setInterval(() => {
            currentQuoteIndex = (currentQuoteIndex + 1) % quotes.length;
            const qText = document.getElementById('quote-text');
            const qAuth = document.getElementById('quote-author');
            
            qText.style.opacity = 0;
            qAuth.style.opacity = 0;
            
            setTimeout(() => {
                qText.innerText = quotes[currentQuoteIndex].text;
                qAuth.innerText = quotes[currentQuoteIndex].author;
                qText.style.opacity = 1;
                qAuth.style.opacity = 1;
            }, 500);
        }, 6000);


        // ----------------- 3. SVG High Quality Constructivist Fallback -----------------
        function showFallbackImage(imgElement) {
            console.log("Image 'png_1' not found locally. Loading beautiful constructivist SVG fallback.");
            const fallbackSvg = `data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 500" width="100%" height="100%"><rect width="100%" height="100%" fill="%23800000"/><g transform="translate(400, 250)"><path d="M-300,-150 L300,-150 L200,150 L-200,150 Z" fill="%23a00000" stroke="%23ffd700" stroke-width="5"/><circle r="100" fill="%23b30000" stroke="%23ffd700" stroke-width="4"/><path d="M0,-80 L23,-15 L88,-15 L35,23 L55,88 L0,48 L-55,88 L-35,23 L-88,-15 L-23,-15 Z" fill="%23ffd700"/><text x="0" y="150" font-family="sans-serif" font-weight="900" font-size="42" fill="%23ffd700" text-anchor="middle" letter-spacing="10">СССР</text><text x="0" y="190" font-family="sans-serif" font-weight="bold" font-size="16" fill="%23ffffff" text-anchor="middle">СЛАВА ГЕРОЯМ ТРУДА</text></g><line x1="50" y1="50" x2="750" y2="50" stroke="%23ffd700" stroke-width="2"/><line x1="50" y1="450" x2="750" y2="450" stroke="%23ffd700" stroke-width="2"/></svg>`;
            imgElement.src = fallbackSvg;
        }


        // ----------------- 4. Web Audio API Synth - Soviet Anthem -----------------
        let audioCtx = null;
        let melodyTimeout = null;
        let isPlaying = false;

        const anthemNotes = [
            { note: "G4", dur: 1 }, { note: "C5", dur: 1.5 }, { note: "G4", dur: 0.5 }, { note: "A4", dur: 1 }, { note: "B4", dur: 1 },
            { note: "E4", dur: 1.5 }, { note: "E4", dur: 0.5 }, { note: "A4", dur: 1 }, { note: "G4", dur: 0.5 }, { note: "F4", dur: 0.5 },
            { note: "G4", dur: 1.5 }, { note: "C4", dur: 0.5 }, { note: "C4", dur: 1 }, { note: "D4", dur: 1 }, { note: "E4", dur: 1.5 },
            { note: "F4", dur: 0.5 }, { note: "F4", dur: 1 }, { note: "G4", dur: 1 }, { note: "A4", dur: 2 },
            { note: "G4", dur: 1.5 }, { note: "E4", dur: 0.5 }, { note: "F4", dur: 1 }, { note: "G4", dur: 1 }, { note: "C5", dur: 2 },
            { note: "A4", dur: 1 }, { note: "F4", dur: 1 }, { note: "G4", dur: 1.5 }, { note: "E4", dur: 0.5 }, { note: "D4", dur: 1 },
            { note: "E4", dur: 1 }, { note: "F4", dur: 2 }, { note: "D4", dur: 1 }, { note: "B3", dur: 1 }, { note: "C4", dur: 1.5 },
            { note: "D4", dur: 0.5 }, { note: "E4", dur: 1 }, { note: "F4", dur: 1 }, { note: "G4", dur: 2 }, { note: "E4", dur: 1 },
            { note: "C4", dur: 1 }, { note: "D4", dur: 1.5 }, { note: "E4", dur: 0.5 }, { note: "F4", dur: 1 }, { note: "G4", dur: 1 },
            { note: "A4", dur: 3 }
        ];

        const noteFreqs = {
            "B3": 246.94, "C4": 261.63, "D4": 293.66, "E4": 329.63, "F4": 349.23, 
            "G4": 392.00, "A4": 440.00, "B4": 493.88, "C5": 523.25
        };

        function playAnthem() {
            if (isPlaying) return;
            isPlaying = true;

            document.getElementById('btn-play').classList.add('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-play').disabled = true;
            document.getElementById('btn-stop').classList.remove('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-stop').disabled = false;
            document.getElementById('playback-status').innerText = "Текущий статус: Звучит величественный гимн...";

            if (!audioCtx) {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            }

            let tempo = 550; // ms per beat
            let timeOffset = 0;

            function playNote(noteName, duration, startTime) {
                if (!isPlaying) return;

                const osc = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();

                osc.connect(gainNode);
                gainNode.connect(audioCtx.destination);

                osc.type = 'triangle'; // Retro synth vibe
                osc.frequency.setValueAtTime(noteFreqs[noteName], startTime);

                // Volume envelope to prevent popping
                gainNode.gain.setValueAtTime(0, startTime);
                gainNode.gain.linearRampToValueAtTime(0.25, startTime + 0.05);
                gainNode.gain.setValueAtTime(0.25, startTime + duration - 0.08);
                gainNode.gain.linearRampToValueAtTime(0, startTime + duration - 0.02);

                osc.start(startTime);
                osc.stop(startTime + duration);
            }

            const startTime = audioCtx.currentTime + 0.1;
            
            anthemNotes.forEach((item) => {
                const noteDuration = item.dur * (tempo / 1000);
                
                melodyTimeout = setTimeout(() => {
                    if (isPlaying) {
                        playNote(item.note, noteDuration, audioCtx.currentTime);
                    }
                }, timeOffset * 1000);

                timeOffset += noteDuration;
            });

            // Automatically reset when finished
            melodyTimeout = setTimeout(() => {
                stopAnthem();
            }, timeOffset * 1000 + 500);
        }

        function stopAnthem() {
            isPlaying = false;
            if (melodyTimeout) {
                clearTimeout(melodyTimeout);
            }
            
            if (audioCtx) {
                audioCtx.close().then(() => {
                    audioCtx = null;
                });
            }

            document.getElementById('btn-play').classList.remove('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-play').disabled = false;
            document.getElementById('btn-stop').classList.add('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-stop').disabled = true;
            document.getElementById('playback-status').innerText = "Текущий статус: Воспроизведение остановлено";
        }
    </script>
</body>
</html>
