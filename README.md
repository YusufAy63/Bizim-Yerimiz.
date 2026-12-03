<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bizim Yerimiz — Dijital Anı Arşivi</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-deep: #090d16;
            --bg-card: #111827;
            --bg-card-hover: #1f2937;
            --accent: #818cf8;
            --accent-glow: rgba(129, 140, 248, 0.2);
            --text-main: #f3f4f6;
            --text-muted: #9ca3af;
            --border-color: rgba(255, 255, 255, 0.08);
            --bubble-yusuf: #312e81;
            --bubble-buglem: #1f2937;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: var(--bg-deep);
            color: var(--text-main);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* Yıldız Arka Plan Efekti */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background-image: 
                radial-gradient(2px 2px at 20px 30px, #ffffff, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 40px 70px, #818cf8, rgba(0,0,0,0)),
                radial-gradient(1px 1px at 90px 40px, #ffffff, rgba(0,0,0,0));
            background-repeat: repeat;
            background-size: 200px 200px;
            opacity: 0.3;
            z-index: 0;
        }

        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: rgba(9, 13, 22, 0.85);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border-color);
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.25rem;
            font-weight: 600;
            color: var(--text-main);
            letter-spacing: 0.5px;
        }

        nav {
            display: flex;
            gap: 1.5rem;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        .audio-toggle {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.3s;
        }

        .audio-toggle:hover {
            border-color: var(--accent);
            color: var(--accent);
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 1.5rem;
            position: relative;
            z-index: 1;
        }

        /* Hero Bölümü */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding-top: 5rem;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(2.5rem, 5vw, 4.5rem);
            font-weight: 600;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #fff 30%, var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p.subtitle {
            font-size: 1.1rem;
            color: var(--text-muted);
            max-width: 600px;
            line-height: 1.6;
            margin-bottom: 2rem;
        }

        .names {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            color: var(--accent);
            margin-bottom: 2.5rem;
            font-style: italic;
        }

        /* Canlı Sayaç */
        .counter-box {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.5rem 2rem;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1.5rem;
            margin-bottom: 3rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .counter-item div:first-child {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--accent);
            font-family: 'Playfair Display', serif;
        }

        .counter-item div:last-child {
            font-size: 0.8rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 0.2rem;
        }

        .btn-explore {
            display: inline-block;
            background: transparent;
            color: var(--text-main);
            border: 1px solid var(--accent);
            padding: 0.8rem 2rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
        }

        .btn-explore:hover {
            background: var(--accent);
            color: var(--bg-deep);
            box-shadow: 0 0 20px var(--accent-glow);
        }

        section {
            padding: 6rem 0;
            border-top: 1px solid var(--border-color);
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.2rem;
            text-align: center;
            margin-bottom: 3rem;
            color: var(--text-main);
        }

        /* Tarih Atlama Kutusu */
        .date-jump-container {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .date-select {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            padding: 0.75rem 1.25rem;
            border-radius: 12px;
            font-family: 'Plus Jakarta Sans', sans-serif;
            outline: none;
            cursor: pointer;
        }

        .date-select:focus {
            border-color: var(--accent);
        }

        /* Zaman Çizelgesi */
        .timeline {
            position: relative;
            padding-left: 2rem;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            width: 2px;
            background: var(--border-color);
        }

        .timeline-item {
            position: relative;
            margin-bottom: 3rem;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 2rem;
            transition: all 0.3s;
        }

        .timeline-item:hover {
            border-color: rgba(129, 140, 248, 0.4);
            transform: translateY(-3px);
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: calc(-2rem - 5px);
            top: 2rem;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--accent);
            box-shadow: 0 0 10px var(--accent);
        }

        .timeline-date {
            font-size: 0.85rem;
            color: var(--accent);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .timeline-title {
            font-family: 'Playfair Display', serif;
            font-size: 1.4rem;
            margin-bottom: 1rem;
        }

        .timeline-desc {
            color: var(--text-muted);
            line-height: 1.7;
            margin-bottom: 1rem;
        }

        .timeline-note {
            font-style: italic;
            font-size: 0.9rem;
            color: var(--text-main);
            background: rgba(129, 140, 248, 0.05);
            border-left: 3px solid var(--accent);
            padding: 0.75rem 1rem;
            border-radius: 0 8px 8px 0;
        }

        /* Özel Anılar Grid */
        .memories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.5rem;
        }

        .memory-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.5rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .memory-card:hover {
            background: var(--bg-card-hover);
            border-color: var(--accent);
            transform: translateY(-3px);
        }

        .memory-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.2rem;
            margin-bottom: 0.75rem;
            color: var(--accent);
        }

        .memory-card p {
            color: var(--text-muted);
            font-size: 0.9rem;
            line-height: 1.6;
        }

        /* Mesajlar */
        .chat-container {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 2rem;
            max-width: 700px;
            margin: 0 auto;
        }

        .chat-bubble {
            margin-bottom: 1.25rem;
            max-width: 80%;
            padding: 1rem 1.25rem;
            border-radius: 16px;
            font-size: 0.95rem;
            line-height: 1.5;
        }

        .chat-bubble.yusuf {
            background: var(--bubble-yusuf);
            margin-left: auto;
            border-bottom-right-radius: 4px;
        }

        .chat-bubble.buglem {
            background: var(--bubble-buglem);
            margin-right: auto;
            border-bottom-left-radius: 4px;
            border: 1px solid var(--border-color);
        }

        .chat-sender {
            font-size: 0.75rem;
            color: var(--text-muted);
            margin-bottom: 0.3rem;
            font-weight: 600;
        }

        /* Günlük Hayat Kartları */
        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .detail-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 1.5rem;
        }

        .detail-card h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
            color: var(--accent);
        }

        .detail-card p {
            color: var(--text-muted);
            font-size: 0.9rem;
            line-height: 1.5;
        }

        /* Defter Alanı */
        .notebook {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 2.5rem;
            text-align: center;
            max-width: 700px;
            margin: 0 auto;
            font-family: 'Playfair Display', serif;
            font-style: italic;
            font-size: 1.2rem;
            line-height: 1.8;
            color: var(--text-main);
        }

        footer {
            text-align: center;
            padding: 3rem 0;
            color: var(--text-muted);
            font-size: 0.85rem;
            border-top: 1px solid var(--border-color);
        }

        @media (max-width: 768px) {
            .counter-box {
                grid-template-columns: repeat(2, 1fr);
            }
            header {
                padding: 1rem;
            }
            nav {
                display: none;
            }
        }
    </style>
</head>
<body>

    <div class="stars"></div>

    <header>
        <div class="logo">Bizim Yerimiz</div>
        <nav>
            <a href="#hikaye">Hikâye</a>
            <a href="#anilar">Özel Anılar</a>
            <a href="#mesajlar">Mesajlar</a>
            <a href="#detaylar">Detaylar</a>
            <a href="#defter">Anı Defteri</a>
        </nav>
        <button class="audio-toggle" id="audioToggle">Müziği Başlat 🎵</button>
    </header>

    <div class="container">
        <!-- Hero Bölümü -->
        <section class="hero" id="anasayfa">
            <h1>Bizim Yerimiz</h1>
            <p class="subtitle">"Bazı anlar kısa sürer, ama insanın hafızasında uzun süre kalır."</p>
            <div class="names">Yusuf & Buğlem</div>

            <div class="counter-box" id="smartCounter">
                <div class="counter-item">
                    <div id="daysCount">0</div>
                    <div>Gün</div>
                </div>
                <div class="counter-item">
                    <div id="hoursCount">0</div>
                    <div>Saat</div>
                </div>
                <div class="counter-item">
                    <div id="minsCount">0</div>
                    <div>Dakika</div>
                </div>
                <div class="counter-item">
                    <div id="secsCount">0</div>
                    <div>Saniye</div>
                </div>
            </div>

            <a href="#hikaye" class="btn-explore">Hikâyemize Göz At</a>
        </section>

        <!-- Hikâye / Zaman Çizelgesi -->
        <section id="hikaye">
            <h2 class="section-title">Zaman Çizelgesi</h2>
            
            <div class="date-jump-container">
                <select class="date-select" id="dateJumpSelect" onchange="jumpToDate(this.value)">
                    <option value="">Tarihe Git...</option>
                </select>
            </div>

            <div class="timeline" id="timelineContainer">
                <!-- JavaScript ile dinamik doldurulacak -->
            </div>
        </section>

        <!-- Özel Anılar Bölümü -->
        <section id="anilar">
            <h2 class="section-title">Özel Anılar</h2>
            <div class="memories-grid" id="memoriesGrid">
                <!-- JavaScript ile dinamik doldurulacak -->
            </div>
        </section>

        <!-- Mesajlar Bölümü -->
        <section id="mesajlar">
            <h2 class="section-title">Seçilmiş Konuşmalar</h2>
            <div class="chat-container" id="chatContainer">
                <!-- JavaScript ile dinamik doldurulacak -->
            </div>
        </section>

        <!-- Günlük Hayat ve Küçük Detaylar -->
        <section id="detaylar">
            <h2 class="section-title">Günlük Detaylar & Tercihler</h2>
            <div class="details-grid" id="detailsGrid">
                <!-- JavaScript ile dinamik doldurulacak -->
            </div>
        </section>

        <!-- Anı Defteri -->
        <section id="defter">
            <h2 class="section-title">Anı Defteri</h2>
            <div class="notebook">
                "Bu arşiv; iki insanın yollarının kesiştiği, birlikte heyecanlar yaşadığı, farklı duyguları paylaştığı ve birbirini anlamaya çalıştığı gerçek bir yolculuğun dijital hatırasıdır. Her anı, hafızamızda bıraktığı izle değerlidir."
            </div>
        </section>
    </div>

    <footer>
        <p>Bizim Yerimiz — 29 Temmuz 2026'dan beri...</p>
    </footer>

    <script>
        const ARCHIVE_DATA = {
            startDate: new Date("2026-07-29T00:00:00"),
            timeline: [
                {
                    id: "t1",
                    date: "29 Temmuz 2026",
                    title: "İlk Başlangıç",
                    desc: "Ortak bir arkadaş aracılığıyla konuşmaya başlamamızın ilk adımı. Instagram üzerinden kurulan bağ ve ilk çekingen mesajlar.",
                    note: "Yusuf'un Buğlem'e yazarken yaşadığı ilk heyecan."
                },
                {
                    id: "t2",
                    date: "Ağustos 2026",
                    title: "Yakınlaşma ve İlk Heyecanlar",
                    desc: "Buğlem'in tatile gitmesi ve dershaneye ara vermesi. Sabah gönderilen 'iyi yolculuklar' mesajıyla derinleşen sohbetler ve flört döneminin başlangıcı.",
                    note: "Duyguların ilk kez açıkça ifade edilmesi ve boy/uyum tartışmaları."
                },
                {
                    id: "t3",
                    date: "27–29 Ağustos 2026",
                    title: "Tatil, Özlem ve Dönüş",
                    desc: "Duygular, güven ve gelecek üzerine uzun konuşmalar. Kuzey Yıldızı kolyesinin hikâyesi ve Urfa'ya dönüş yolculuğu.",
                    note: "Birbirimizin sesini duymak ve fotoğraflarını görmek istediğimiz günler."
                },
                {
                    id: "t4",
                    date: "30 Ağustos 2026",
                    title: "İlk Görüşmenin Arifesi",
                    desc: "Ertesi gün dershanede yeniden karşılaşacak olmanın yarattığı tatlı heyecan ve gece gönderilen uzun, sevgi dolu mesajlar.",
                    note: "Yarın göz göze gelme düşüncesiyle uykuya direnilen gece."
                },
                {
                    id: "t5",
                    date: "31 Ağustos 2026",
                    title: "Yeniden Yüz Yüze",
                    desc: "Tatil sonrası dershanede ilk yüz yüze karşılaşma, göz göze gelince yaşanan utangaçlık ve sonrasında mesajlarda bu anın konuşulması.",
                    note: "Sağlık sorunları nedeniyle değişen planlar."
                },
                {
                    id: "t6",
                    date: "1–6 Eylül 2026",
                    title: "Dershane Anıları ve Küçük Detaylar",
                    desc: "Yeşil elma sürprizi, dershane parkındaki bankta geçen sohbetler, sıcak ve soğuk ellerin kısa teması ve 45 saniyede 37 göz kırpma anısı.",
                    note: "Günlük koşturmacalar içinde birbirini görme çabaları."
                },
                {
                    id: "t7",
                    date: "7–13 Eylül 2026",
                    title: "Duygular ve Belirsizlik",
                    desc: "Buğlem'in romantik anlamda aynı duyguları hissetmediğini açıkça ifade etmesi. Yusuf'un umutları ile Buğlem'in temkinli duruşu arasındaki denge.",
                    note: "Bir ilişkinin yalnızca tek taraflı duygularla yürümeyeceği gerçeği."
                },
                {
                    id: "t8",
                    date: "16 Eylül 2026",
                    title: "Birlikte Oturulan Anın Mutluluğu",
                    desc: "Gün içinde birlikte geçirilen sessiz ama huzurlu anların hatırlandığında yüzlerde oluşturduğu tebessüm.",
                    note: "Küçük anların insana verdiği iç huzuru."
                },
                {
                    id: "t9",
                    date: "27–30 Eylül 2026",
                    title: "Güven, Kırgınlık ve Sınırlar",
                    desc: "Geçmişteki yanlış anlaşılmalar, sosyal medya, kıskançlık ve dinlemenin önemine dair derin konuşmalar.",
                    note: "Müdahale etmek yerine yalnızca dinlemeyi öğrenmek."
                },
                {
                    id: "t10",
                    date: "13–16 Ekim 2026",
                    title: "Önemli Dönüm Noktası ve Sınırlar",
                    desc: "Gelecek umutları karşısında Buğlem'in çizdiği net sınırlar. İletişimin azalması ve karşılıklı anlayış arayışı.",
                    note: "Zo
