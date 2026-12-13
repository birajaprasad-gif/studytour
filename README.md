
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080d19">

<title>Sambalpur Study Tour 2026 | Department of Zoology</title>

<style>
:root {
    --bg: #080d19;
    --panel: #17283d;
    --gold: #e6bd70;
    --gold-light: #ffe5aa;
    --text: #f8f7f2;
    --muted: #b7c0d0;
    --red: #ff6474;
    --green: #80d9a7;
    --border: rgba(230,189,112,.35);
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    background:
        radial-gradient(ellipse at 10% 5%,rgba(53,75,126,.3),transparent 35%),
        radial-gradient(ellipse at 90% 30%,rgba(142,101,40,.15),transparent 35%),
        linear-gradient(145deg,#080c17,#101b2d 50%,#080b13);
    background-attachment: fixed;
    color: var(--text);
    font-family: Arial, Helvetica, sans-serif;
    line-height: 1.7;
    overflow-x: hidden;
}

.container {
    width: min(100% - 28px,1050px);
    margin: auto;
}

button, input {
    font: inherit;
}

header {
    padding: 38px 0 30px;
    text-align: center;
    border-bottom: 1px solid var(--border);
    background: linear-gradient(180deg,#1b2941,#080d19);
}

.eyebrow {
    color: var(--gold-light);
    letter-spacing: 3px;
    font-size: 12px;
    font-weight: bold;
}

h1 {
    font-size: clamp(29px,6vw,52px);
    line-height: 1.2;
    margin: 14px 0;
    letter-spacing: 1px;
    background: linear-gradient(110deg,#fff0c9,#e5b85f,#fff0c9);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}

.subtitle {
    color: #d4dbea;
    font-size: 14px;
}

.college {
    margin-top: 10px;
    font-size: 13px;
    color: #e2e7f0;
}

.section {
    padding: 28px 0;
}

.section-title {
    font-size: 23px;
    color: var(--gold-light);
    margin-bottom: 7px;
    border-bottom: 1px solid rgba(255,255,255,.5);
    padding-bottom: 10px;
}

.section-desc {
    color: var(--muted);
    font-size: 13px;
    margin: 15px 0 19px;
}

/* MUSIC */

.music-section {
    margin: 22px auto;
    padding: 19px;
    border: 1px solid var(--border);
    border-radius: 18px;
    background: linear-gradient(125deg,#24334d,#111b2d);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
}

.music-info {
    display: flex;
    align-items: center;
    gap: 13px;
}

.music-icon {
    width: 46px;
    height: 46px;
    display: grid;
    place-items: center;
    border-radius: 50%;
    background: #604a28;
    color: var(--gold-light);
    font-size: 22px;
}

.music-info h3 {
    color: var(--gold-light);
    font-size: 16px;
}

.music-info p {
    font-size: 12px;
    color: var(--muted);
}

audio {
    width: min(100%,310px);
}

/* COUNTDOWN */

.countdown-card {
    padding: 23px;
    border: 1px solid var(--border);
    border-radius: 18px;
    background: linear-gradient(145deg,#1d2940,#101827);
    text-align: center;
}

.countdown-card h3 {
    color: var(--gold-light);
    font-size: 21px;
}

.countdown-card p {
    color: var(--muted);
    font-size: 12px;
}

.countdown {
    display: grid;
    grid-template-columns: repeat(4,minmax(0,1fr));
    gap: 9px;
    margin-top: 20px;
}

.time-box {
    padding: 15px 5px;
    border-radius: 12px;
    background: #0b1423;
    border: 1px solid var(--border);
}

.time-box strong {
    display: block;
    font-size: clamp(22px,5vw,35px);
    color: var(--gold-light);
}

.time-box span {
    font-size: 10px;
    color: var(--muted);
    letter-spacing: 1px;
}

/* ANNOUNCEMENTS */

.announcement-list {
    display: grid;
    gap: 12px;
}

.announcement {
    padding: 17px;
    border: 1px solid var(--border);
    border-left: 4px solid var(--gold);
    border-radius: 13px;
    background: linear-gradient(110deg,#1e2d44,#111b2c);
}

.announcement h3 {
    font-size: 15px;
    color: var(--gold-light);
    margin-bottom: 5px;
}

.announcement p {
    font-size: 13px;
    color: #edf1f8;
}

.announcement small {
    display: block;
    color: var(--muted);
    font-size: 11px;
    margin-top: 8px;
}

/* BUS GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 14px;
}

.photo {
    overflow: hidden;
    border-radius: 15px;
    border: 1px solid var(--border);
    background: #172338;
}

.photo img {
    width: 100%;
    aspect-ratio: 16/10;
    object-fit: cover;
}

.photo p {
    padding: 10px 12px;
    color: var(--gold-light);
    font-size: 13px;
    font-weight: bold;
}

/* TOUR DETAILS */

.info-grid {
    display: grid;
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 13px;
}

.info-card {
    padding: 18px;
    background: linear-gradient(145deg,#1f2c41,#101827);
    border: 1px solid var(--border);
    border-radius: 15px;
}

.info-card small {
    color: var(--muted);
    font-size: 11px;
    letter-spacing: 1px;
}

.info-card h3 {
    color: var(--gold-light);
    font-size: 18px;
    margin-top: 5px;
}

.places {
    display: grid;
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 10px;
}

.place {
    padding: 15px;
    background: linear-gradient(120deg,#202e45,#141e30);
    border: 1px solid var(--border);
    border-radius: 12px;
    color: var(--gold-light);
    font-size: 14px;
}

/* RULES - FIXED */

.rules {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
    width: 100%;
    height: auto !important;
    max-height: none !important;
    overflow: visible !important;
}

.rule {
    display: flex;
    align-items: center;
    gap: 16px;
    width: 100%;
    height: auto !important;
    min-height: 105px !important;
    max-height: none !important;
    overflow: visible !important;
    padding: 20px;
    background: linear-gradient(135deg,#1b3047,#101c2e);
    border: 1px solid rgba(217,183,119,.4);
    border-radius: 20px;
    box-shadow: 0 8px 22px rgba(0,0,0,.2);
}

.rule-number {
    flex: 0 0 48px;
    width: 48px;
    height: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    background: linear-gradient(145deg,#f6e4bd,#c49a58);
    color: #142033;
    font-size: 14px;
    font-weight: 800;
}

.rule p {
    flex: 1;
    min-width: 0;
    display: block;
    height: auto !important;
    max-height: none !important;
    overflow: visible !important;
    white-space: normal;
    color: #f0f2f7;
    font-size: 14px;
    line-height: 1.8;
    margin: 0;
}

/* SEAT AVAILABILITY */

.seat-card {
    padding: 20px;
    background: linear-gradient(145deg,#1e2b41,#111b2c);
    border: 1px solid var(--border);
    border-radius: 17px;
}

.progress-wrap {
    background: #29364b;
    height: 11px;
    border-radius: 20px;
    overflow: hidden;
    margin: 13px 0;
}

.progress {
    height: 100%;
    background: linear-gradient(90deg,#b6873d,#ffe5aa);
    transition: width .3s;
}

.seat-numbers {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
    font-size: 13px;
    color: #d0d8e6;
}

.seat-numbers strong {
    color: var(--gold-light);
}

/* CONFIRMED STUDENTS - FIXED */

.student-summary {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-bottom: 15px;
    padding: 20px;
    background: linear-gradient(110deg,#1c2c43,#111b2c);
    border: 1px solid var(--border);
    border-radius: 20px;
}

.student-summary span {
    font-size: 12px;
    color: var(--muted);
    font-weight: bold;
    letter-spacing: .5px;
}

.student-summary strong {
    display: block;
    color: var(--gold-light);
    font-size: 27px;
    margin-top: 5px;
}

.table-wrap {
    display: block;
    width: 100%;
    max-width: 100%;
    overflow-x: auto;
    border: 1px solid rgba(217,183,119,.4);
    border-radius: 20px;
    background: linear-gradient(145deg,#17283d,#0d1929);
    box-shadow: 0 12px 30px rgba(0,0,0,.25);
}

table {
    display: table;
    width: 100% !important;
    min-width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
}

th {
    padding: 16px 12px;
    background: linear-gradient(110deg,#283b54,#18283d);
    color: var(--gold-light);
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 1px;
    text-align: left;
    border: 1px solid rgba(255,255,255,.15);
}

td {
    padding: 15px 12px;
    border: 1px solid #dce0e5;
    background: #f5f7fa;
    color: #172338;
    font-size: 13px;
    text-align: left;
    overflow-wrap: anywhere;
}

th:nth-child(1),td:nth-child(1) {
    width: 17%;
}

th:nth-child(2),td:nth-child(2) {
    width: 53%;
}

th:nth-child(3),td:nth-child(3) {
    width: 30%;
}

td:first-child {
    color: #d6a84e;
    font-weight: 800;
}

td.student-name {
    color: #ff536a !important;
    font-weight: 800;
    letter-spacing: .2px;
}

td.status {
    color: #59c78b !important;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1px;
}

tbody tr:hover td {
    background: #eaf0f7;
}

/* STORY */

.story-share-card {
    padding: 25px;
    border: 1px solid var(--border);
    border-radius: 19px;
    background: linear-gradient(145deg,#1e2b41,#0d1422);
    text-align: center;
}

.story-share-icon {
    width: 55px;
    height: 55px;
    margin: 0 auto 12px;
    border-radius: 17px;
    display: grid;
    place-items: center;
    font-size: 27px;
    color: var(--gold-light);
    background: #604a28;
}

.story-share-card h3 {
    color: var(--gold-light);
    font-size: 21px;
}

.story-share-card p {
    color: #d0d8e6;
    font-size: 13px;
}

.share-highlight {
    color: var(--gold) !important;
    margin: 13px 0;
    font-weight: bold;
}

.story-share-btn {
    width: 100%;
    margin-top: 16px;
    padding: 14px;
    border: 0;
    border-radius: 11px;
    background: linear-gradient(110deg,#d9aa55,#ffe5aa);
    color: #17120a;
    font-weight: 800;
    cursor: pointer;
}

.story-share-btn:disabled {
    opacity: .65;
}

.share-note {
    font-size: 11px !important;
    margin-top: 11px;
}

.share-preview {
    display: none;
    width: min(100%,270px);
    margin: 18px auto;
}

.share-preview img {
    width: 100%;
    border-radius: 12px;
}

/* ADMIN */

.admin {
    padding: 20px;
    background: linear-gradient(145deg,#1e2b41,#111b2c);
    border: 1px solid var(--border);
    border-radius: 16px;
}

.admin h3 {
    color: var(--gold-light);
    margin-bottom: 12px;
}

.field {
    width: 100%;
    padding: 12px;
    background: #0b1220;
    border: 1px solid #53617a;
    color: white;
    border-radius: 9px;
    margin-bottom: 10px;
}

.field:focus {
    outline: 1px solid var(--gold);
}

.btn {
    border: 0;
    border-radius: 9px;
    padding: 11px 16px;
    background: linear-gradient(120deg,#e6bd70,#ffe5aa);
    color: #17120a;
    font-weight: bold;
    cursor: pointer;
}

.btn.secondary {
    background: #35445c;
    color: white;
}

.btn.danger {
    background: #a43d4b;
    color: white;
}

.admin-actions {
    display: flex;
    gap: 9px;
    flex-wrap: wrap;
}

.remove-btn {
    background: #963c48;
    color: white;
    border: 0;
    padding: 6px 9px;
    border-radius: 6px;
    cursor: pointer;
}

.hidden {
    display: none !important;
}

.note {
    font-size: 12px;
    color: var(--muted);
    margin-top: 10px;
}

.instagram-link {
    display: inline-flex;
    margin-top: 12px;
    padding: 10px 17px;
    border: 1px solid var(--border);
    border-radius: 30px;
    color: var(--gold-light);
    text-decoration: none;
    font-weight: bold;
}

footer {
    margin-top: 30px;
    padding: 25px 15px;
    text-align: center;
    border-top: 1px solid var(--border);
    background: #080d19;
    color: var(--muted);
    font-size: 12px;
}

footer strong {
    color: var(--gold-light);
}

.sparkle {
    position: fixed;
    z-index: 0;
    pointer-events: none;
    color: rgba(255,225,160,.7);
    animation: twinkle 4s infinite ease-in-out;
}

@keyframes twinkle {
    0%,100% {
        opacity: .15;
        transform: scale(.7);
    }
    50% {
        opacity: .8;
        transform: scale(1.2);
    }
}

main,header,footer {
    position: relative;
    z-index: 1;
}

/* MOBILE RESPONSIVE */

@media(max-width:600px) {
    .container {
        width: calc(100% - 28px);
    }

    header {
        padding: 27px 0 21px;
    }

    .music-section {
        display: block;
        padding: 15px;
    }

    .music-info {
        margin-bottom: 12px;
    }

    audio {
        width: 100%;
    }

    .section {
        padding: 22px 0;
    }

    .section-title {
        font-size: 20px;
    }

    .gallery {
        gap: 9px;
    }

    .photo p {
        font-size: 11px;
        padding: 8px;
    }

    .info-grid {
        gap: 9px;
    }

    .info-card {
        padding: 13px;
    }

    .info-card h3 {
        font-size: 15px;
    }

    .places {
        gap: 8px;
    }

    .place {
        font-size: 12px;
        padding: 11px;
    }

    .rules {
        grid-template-columns: 1fr;
        gap: 13px;
    }

    .rule {
        min-height: 100px !important;
        padding: 17px;
        gap: 13px;
    }

    .rule-number {
        flex-basis: 42px;
        width: 42px;
        height: 42px;
    }

    .rule p {
        font-size: 13px;
    }

    .countdown {
        gap: 6px;
    }

    .time-box {
        padding: 12px 3px;
    }

    .time-box span {
        font-size: 9px;
    }

    .student-summary {
        padding: 15px;
    }

    .student-summary strong {
        font-size: 23px;
    }

    th,td {
        padding: 12px 8px;
        font-size: 11px;
    }

    .admin {
        padding: 15px;
    }

    .btn {
        padding: 10px 12px;
        font-size: 13px;
    }

    .story-share-card {
        padding: 19px;
    }
}
</style>
</head>

<body>

<div id="sparkles"></div>

<header>
    <div class="container">
        <p class="eyebrow">Department of Zoology Presents</p>

        <h1>SAMBALPUR<br>STUDY TOUR 2026</h1>

        <p class="subtitle">
            An unforgettable journey of learning, exploration and memories.
        </p>

        <p class="college">
            Gopabandhu Choudhury Degree College<br>
            Ramchandrapur, Jajpur, Odisha
        </p>
    </div>
</header>

<main class="container">

<!-- MUSIC -->

<section class="music-section">
    <div class="music-info">
        <div class="music-icon">♫</div>
        <div>
            <h3>Tour Memories — Music</h3>
            <p>Enjoy the music while exploring our tour website.</p>
        </div>
    </div>

    <audio controls preload="metadata">
        <source src="Songg1.mp3" type="audio/mpeg">
        Your browser does not support audio.
    </audio>
</section>

<!-- COUNTDOWN -->

<section class="section">
    <div class="countdown-card">
        <h3>Our Journey Begins Soon!</h3>
        <p>Departure · 18 December 2026 · 9:00 PM</p>

        <div class="countdown">
            <div class="time-box">
                <strong id="days">00</strong>
                <span>Days</span>
            </div>

            <div class="time-box">
                <strong id="hours">00</strong>
                <span>Hours</span>
            </div>

            <div class="time-box">
                <strong id="minutes">00</strong>
                <span>Minutes</span>
            </div>

            <div class="time-box">
                <strong id="seconds">00</strong>
                <span>Seconds</span>
            </div>
        </div>

        <p id="countdownMessage" style="margin-top:15px">
            Counting down to our unforgettable journey!
        </p>
    </div>
</section>

<!-- ANNOUNCEMENTS -->

<section class="section">
    <h2 class="section-title">📢 Important Announcements</h2>
    <p class="section-desc">
        Please read all important tour updates carefully.
    </p>

    <div class="announcement-list">

        <div class="announcement">
            <h3>01. Final Tour Date Confirmed</h3>
            <p>
                The Department of Zoology Study Tour to Sambalpur
                is scheduled for 19 December 2026.
            </p>
            <small>Official Tour Update</small>
        </div>

        <div class="announcement">
            <h3>02. Departure Information</h3>
            <p>
                The bus departure is scheduled for 18 December 2026
                at 9:00 PM. All participants must report on time.
            </p>
            <small>Important Travel Information</small>
        </div>

        <div class="announcement">
            <h3>03. Tour Fee</h3>
            <p>
                The finalized tour contribution is ₹1,400 per student.
            </p>
            <small>Department Notice</small>
        </div>

        <div class="announcement">
            <h3>04. Follow Tour Guidelines</h3>
            <p>
                Every participant must follow the instructions
                of teachers and tour coordinators.
            </p>
            <small>For All Participants</small>
        </div>

    </div>
</section>

<!-- BUS GALLERY -->

<section class="section">
    <h2 class="section-title">Our Tour Bus</h2>
    <p class="section-desc">
        A glimpse of the bus for our Sambalpur journey.
    </p>

    <div class="gallery">
        <div class="photo">
            <img src="PICNICBUS1.png" alt="Tour bus 1">
            <p>Bus Gallery — 01</p>
        </div>

        <div class="photo">
            <img src="PICNICBUS2.jpg" alt="Tour bus 2">
            <p>Bus Gallery — 02</p>
        </div>

        <div class="photo">
            <img src="PICNICBUS3.jpg" alt="Tour bus 3">
            <p>Bus Gallery — 03</p>
        </div>

        <div class="photo">
            <img src="PICNICBUS4.jpg" alt="Tour bus 4">
            <p>Bus Gallery — 04</p>
        </div>
    </div>
</section>

<!-- TOUR DETAILS -->

<section class="section">
    <h2 class="section-title">Tour Details</h2>
    <p class="section-desc">
        Important information about our annual study tour.
    </p>

    <div class="info-grid">

        <div class="info-card">
            <small>Tour Date</small>
            <h3>19 December 2026</h3>
        </div>

        <div class="info-card">
            <small>Departure</small>
            <h3>18 December · 9:00 PM</h3>
        </div>

        <div class="info-card">
            <small>Destination</small>
            <h3>Sambalpur, Odisha</h3>
        </div>

        <div class="info-card">
            <small>Tour Fee</small>
            <h3>₹1,400</h3>
        </div>

    </div>
</section>

<!-- DESTINATIONS -->

<section class="section">
    <h2 class="section-title">Places to Explore</h2>
    <p class="section-desc">
        Our planned destinations during the study tour.
    </p>

    <div class="places">
        <div class="place">✦ Samaleswari Temple</div>
        <div class="place">✦ Ghanteswari Temple</div>
        <div class="place">✦ Zero Point</div>
        <div class="place">✦ Nehru Minar</div>
    </div>
</section>

<!-- RULES -->

<section class="section">
    <h2 class="section-title">📋 Rules & Regulations</h2>

    <p class="section-desc">
        Every participant is requested to follow these instructions.
    </p>

    <div class="rules">

        <div class="rule">
            <span class="rule-number">01</span>
            <p>
                All students must report at the designated departure
                point before 9:00 PM on 18 December 2026.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">02</span>
            <p>
                Carry your college identity card and any necessary
                personal identification.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">03</span>
            <p>
                Follow the instructions of teachers and tour
                coordinators at all times.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">04</span>
            <p>
                Maintain discipline and cooperate with fellow
                students throughout the journey.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">05</span>
            <p>
                Do not leave the group or travel independently
                without permission.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">06</span>
            <p>
                Keep the bus and all visiting places clean.
                Do not litter.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">07</span>
            <p>
                Take care of your personal belongings, money
                and electronic devices.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">08</span>
            <p>
                Respect local customs, religious places
                and public property.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">09</span>
            <p>
                Inform a teacher or coordinator immediately
                if you face any problem or emergency.
            </p>
        </div>

        <div class="rule">
            <span class="rule-number">10</span>
            <p>
                Be punctual at every destination and return
                to the bus at the instructed time.
            </p>
        </div>

    </div>
</section>

<!-- SEAT AVAILABILITY -->

<section class="section">
    <h2 class="section-title">Seat Availability</h2>
    <p class="section-desc">Student booking status.</p>

    <div class="seat-card">

        <div class="seat-numbers">
            <span>Total seats: <strong>41</strong></span>
            <span>Staff reserved: <strong>8</strong></span>
            <span>Student seats: <strong>33</strong></span>
        </div>

        <div class="progress-wrap">
            <div class="progress" id="progress"></div>
        </div>

        <div class="seat-numbers">
            <span>Booked: <strong id="bookedCount">10</strong></span>
            <span>Available: <strong id="availableCount">23</strong></span>
        </div>

    </div>
</section>

<!-- CONFIRMED STUDENTS -->

<section class="section">
    <h2 class="section-title">Confirmed Students</h2>

    <p class="section-desc">
        The following <span id="confirmedTotal">10</span>
        students have confirmed their bookings.
    </p>

    <div class="student-summary">

        <div>
            <span>CONFIRMED BOOKINGS</span>
            <strong id="summaryCount">10 / 33</strong>
        </div>

        <div>
            <span>AVAILABLE STUDENT SEATS</span>
            <strong id="summaryAvailable">23</strong>
        </div>

    </div>

    <div class="table-wrap">
        <table>
            <thead>
                <tr>
                    <th>Sl. No.</th>
                    <th>Student Name</th>
                    <th>Status</th>
                    <th class="admin-column hidden">Action</th>
                </tr>
            </thead>

            <tbody id="studentTable"></tbody>
        </table>
    </div>
</section>

<!-- INSTAGRAM STORY -->

<section class="section">
    <div class="story-share-card">

        <div class="story-share-icon">◎</div>

        <h3>Share Our Journey</h3>

        <p>
            Let your friends know about the Sambalpur Study Tour 2026.
        </p>

        <p class="share-highlight">
            CREATE YOUR STORY · SHARE THE MEMORIES
        </p>

        <p>
            Create a premium story poster with our bus photo
            and tour details.
        </p>

        <button
            class="story-share-btn"
            id="storyShareButton"
            onclick="shareTourStory()">
            ◎ CREATE & SHARE STORY
        </button>

        <p class="share-note" id="shareMessage">
            Add the website Link Sticker to make your Instagram Story clickable.
        </p>

        <div class="share-preview" id="sharePreview">
            <img id="sharePreviewImage" alt="Story preview">
        </div>

    </div>
</section>

<!-- ADMIN PANEL -->

<section class="section">
    <h2 class="section-title">Admin Panel</h2>
    <p class="section-desc">Authorized booking management.</p>

    <div class="admin">

        <div id="loginBox">
            <h3>Admin Login</h3>

            <input
                class="field"
                type="password"
                id="adminPassword"
                placeholder="Enter admin password">

            <button class="btn" onclick="login()">Login</button>

            <p class="note">
                Only authorized administrators should access this section.
            </p>
        </div>

        <div id="adminPanel" class="hidden">
            <h3>Manage Student Bookings</h3>

            <input
                class="field"
                id="studentName"
                type="text"
                placeholder="Enter student full name">

            <div class="admin-actions">
                <button class="btn" onclick="addStudent()">
                    Add Booking
                </button>

                <button class="btn secondary" onclick="exportBookings()">
                    Export JSON
                </button>

                <button class="btn danger" onclick="logout()">
                    Logout
                </button>
            </div>

            <p class="note">
                Student serial numbers and seat availability update automatically.
            </p>
        </div>

    </div>
</section>

<!-- DESIGNER -->

<section class="section" style="text-align:center">
    <h2 class="section-title">Website Designed By</h2>

    <p class="section-desc">
        Created with care by Biraja Prasad Jena · President, GC College
    </p>

    <a
        class="instagram-link"
        href="https://www.instagram.com/liskun01/"
        target="_blank"
        rel="noopener noreferrer">
        ◎ @liskun01
    </a>
</section>

</main>

<footer>
    <p>Made with care for our <strong>Department of Zoology</strong></p>

    <p>
        Gopabandhu Choudhary Degree College,
        Ramchandrapur
    </p>

    <p style="margin-top:10px">
        Website Designed by <strong>Biraja Prasad Jena</strong>
    </p>

    <p>President, GC College</p>

    <p style="margin-top:12px">
        © 2026 Sambalpur Study Tour
    </p>
</footer>

<script>

/* ==================================
   TOUR CONFIGURATION
================================== */

const TOTAL_STUDENT_SEATS = 33;

/*
   IMPORTANT:
   Change this password before using the admin panel.
   This frontend password is not secure for a public website.
*/
const ADMIN_PASSWORD = "CHANGE_THIS_PASSWORD";

/*
   New storage key:
   This prevents the old saved list of 8 students
   from overriding the initial list of 10.
*/
const STORAGE_KEY = "zoologyTourStudents_v3";

/* ==================================
   INITIAL CONFIRMED STUDENTS
================================== */

const initialStudents = [
    "Sudhruti Ray",
    "Sradha Suman Jena",
    "Pramod Kumar Pradhan",
    "Madhusmita Behera",
    "Puja Rani Baral",
    "Smitarani Das",
    "Arpita Sahoo",
    "Manisha Mallick",
    "Jyotiranjan Das",
    "Biraja Prasad Jena"
];

let students = [...initialStudents];
let isAdmin = false;

/* LOAD SAVED STUDENTS */

try {
    const saved = localStorage.getItem(STORAGE_KEY);

    if (saved) {
        const parsed = JSON.parse(saved);

        if (Array.isArray(parsed)) {
            students = parsed
                .filter(name => typeof name === "string")
                .slice(0,TOTAL_STUDENT_SEATS);
        }
    }
} catch(error) {
    console.log("Using default student list.");
}

/* SAVE STUDENTS */

function saveStudents() {
    localStorage.setItem(
        STORAGE_KEY,
        JSON.stringify(students)
    );
}

/* ==================================
   RENDER STUDENT TABLE
================================== */

function renderStudents() {

    const table = document.getElementById("studentTable");

    table.innerHTML = "";

    students.forEach((name,index) => {

        const tr = document.createElement("tr");

        const serial = document.createElement("td");
        serial.textContent = index + 1;

        const studentName = document.createElement("td");
        studentName.className = "student-name";
        studentName.textContent = name;

        const status = document.createElement("td");
        status.className = "status";
        status.textContent = "BOOKED";

        const action = document.createElement("td");
        action.className = "admin-column";

        if (!isAdmin) {
            action.classList.add("hidden");
        } else {
            const remove = document.createElement("button");

            remove.className = "remove-btn";
            remove.textContent = "Remove";

            remove.onclick = function() {
                removeStudent(index);
            };

            action.appendChild(remove);
        }

        tr.appendChild(serial);
        tr.appendChild(studentName);
        tr.appendChild(status);
        tr.appendChild(action);

        table.appendChild(tr);
    });

    updateSeats();
}

/* ==================================
   UPDATE SEATS
================================== */

function updateSeats() {

    const booked = students.length;
    const available = TOTAL_STUDENT_SEATS - booked;

    document.getElementById("bookedCount").textContent = booked;

    document.getElementById("availableCount").textContent = available;

    document.getElementById("summaryCount").textContent =
        booked + " / " + TOTAL_STUDENT_SEATS;

    document.getElementById("summaryAvailable").textContent =
        available;

    document.getElementById("confirmedTotal").textContent =
        booked;

    document.getElementById("progress").style.width =
        (booked / TOTAL_STUDENT_SEATS * 100) + "%";
}

/* ==================================
   ADMIN LOGIN
================================== */

function login() {

    const password =
        document.getElementById("adminPassword").value;

    if (
        password === ADMIN_PASSWORD &&
        ADMIN_PASSWORD !== "CHANGE_THIS_PASSWORD"
    ) {

        isAdmin = true;

        document.getElementById("loginBox")
            .classList.add("hidden");

        document.getElementById("adminPanel")
            .classList.remove("hidden");

        renderStudents();

    } else {

        alert(
            "Incorrect password or admin password not configured."
        );
    }
}

/* ==================================
   ADMIN LOGOUT
================================== */

function logout() {

    isAdmin = false;

    document.getElementById("loginBox")
        .classList.remove("hidden");

    document.getElementById("adminPanel")
        .classList.add("hidden");

    document.getElementById("adminPassword").value = "";

    renderStudents();
}

/* ==================================
   ADD STUDENT
================================== */

function addStudent() {

    if (!isAdmin) return;

    const input = document.getElementById("studentName");

    const name = input.value.trim();

    if (!name) {
        alert("Please enter a student name.");
        return;
    }

    if (students.length >= TOTAL_STUDENT_SEATS) {
        alert("All student seats are booked!");
        return;
    }

    const alreadyExists = students.some(
        student => student.toLowerCase() === name.toLowerCase()
    );

    if (alreadyExists) {
        alert("This student is already on the list.");
        return;
    }

    students.push(name);

    saveStudents();

    input.value = "";

    renderStudents();
}

/* ==================================
   REMOVE STUDENT
================================== */

function removeStudent(index) {

    if (!isAdmin) return;

    const confirmed = confirm(
        "Are you sure you want to remove this student booking?"
    );

    if (confirmed) {

        students.splice(index,1);

        saveStudents();

        renderStudents();
    }
}

/* ==================================
   EXPORT BOOKINGS
================================== */

function exportBookings() {

    if (!isAdmin) return;

    const data = {
        tour: "Sambalpur Study Tour 2026",
        date: "19 December 2026",
        departure: "18 December 2026, 9:00 PM",
        students: students,
        booked: students.length,
        available: TOTAL_STUDENT_SEATS - students.length
    };

    const blob = new Blob(
        [JSON.stringify(data,null,2)],
        {type:"application/json"}
    );

    const url = URL.createObjectURL(blob);

    const a = document.createElement("a");

    a.href = url;
    a.download = "Sambalpur-Tour-Bookings.json";

    a.click();

    URL.revokeObjectURL(url);
}

/* INITIAL TABLE */

renderStudents();

/* ==================================
   COUNTDOWN
================================== */

const departureDate =
    new Date("2026-12-18T21:00:00+05:30").getTime();

function updateCountdown() {

    const distance = departureDate - Date.now();

    if (distance <= 0) {

        ["days","hours","minutes","seconds"].forEach(id => {
            document.getElementById(id).textContent = "00";
        });

        document.getElementById("countdownMessage").textContent =
            "Our Sambalpur journey has officially begun! Have a wonderful trip!";

        return;
    }

    const days = Math.floor(
        distance / (1000 * 60 * 60 * 24)
    );

    const hours = Math.floor(
        (distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)
    );

    const minutes = Math.floor(
        (distance % (1000 * 60 * 60)) / (1000 * 60)
    );

    const seconds = Math.floor(
        (distance % (1000 * 60)) / 1000
    );

    document.getElementById("days").textContent =
        String(days).padStart(2,"0");

    document.getElementById("hours").textContent =
        String(hours).padStart(2,"0");

    document.getElementById("minutes").textContent =
        String(minutes).padStart(2,"0");

    document.getElementById("seconds").textContent =
        String(seconds).padStart(2,"0");
}

updateCountdown();

setInterval(updateCountdown,1000);

/* ==================================
   INSTAGRAM STORY POSTER
================================== */

const TOUR_WEBSITE =
    "https://birajaprasad-gif.github.io/studytour/";

function loadBusPhoto() {

    return new Promise((resolve,reject) => {

        const img = new Image();

        img.onload = () => resolve(img);

        img.onerror = () => reject(
            new Error(
                "Could not load PICNICBUS1.png. Check your repository."
            )
        );

        img.src = "PICNICBUS1.png";
    });
}

function drawCover(ctx,img,x,y,w,h) {

    const imageRatio = img.width / img.height;
    const boxRatio = w / h;

    let sx = 0;
    let sy = 0;
    let sw = img.width;
    let sh = img.height;

    if (imageRatio > boxRatio) {

        sw = img.height * boxRatio;
        sx = (img.width - sw) / 2;

    } else {

        sh = img.width / boxRatio;
        sy = (img.height - sh) / 2;
    }

    ctx.drawImage(
        img,
        sx,sy,sw,sh,
        x,y,w,h
    );
}

function roundRect(ctx,x,y,w,h,r) {

    ctx.beginPath();

    ctx.roundRect(x,y,w,h,r);
}

function drawCentered(ctx,text,x,y,font,color) {

    ctx.font = font;
    ctx.fillStyle = color;
    ctx.textAlign = "center";

    ctx.fillText(text,x,y);
}

async function createStoryPoster() {

    const W = 1080;
    const H = 1920;

    const canvas = document.createElement("canvas");

    canvas.width = W;
    canvas.height = H;

    const ctx = canvas.getContext("2d");

    const bus = await loadBusPhoto();

    const bg = ctx.createLinearGradient(0,0,W,H);

    bg.addColorStop(0,"#101d32");
    bg.addColorStop(.48,"#080e1a");
    bg.addColorStop(1,"#17243a");

    ctx.fillStyle = bg;
    ctx.fillRect(0,0,W,H);

    const glow = ctx.createRadialGradient(
        540,300,10,
        540,300,800
    );

    glow.addColorStop(0,"rgba(230,189,112,.27)");
    glow.addColorStop(1,"rgba(230,189,112,0)");

    ctx.fillStyle = glow;
    ctx.fillRect(0,0,W,H);

    ctx.strokeStyle = "rgba(230,189,112,.95)";
    ctx.lineWidth = 3;
    ctx.strokeRect(34,34,W-68,H-68);

    ctx.strokeStyle = "rgba(230,189,112,.35)";
    ctx.lineWidth = 1.5;
    ctx.strokeRect(51,51,W-102,H-102);

    drawCentered(
        ctx,
        "GOPABANDHU CHOUDHARY DEGREE COLLEGE",
        540,125,
        "bold 25px Arial",
        "#f4d99f"
    );

    drawCentered(
        ctx,
        "DEPARTMENT OF ZOOLOGY",
        540,172,
        "bold 27px Arial",
        "#ffffff"
    );

    drawCentered(
        ctx,
        "THE GRAND",
        540,275,
        "bold 37px Arial",
        "#d7dfeb"
    );

    drawCentered(
        ctx,
        "SAMBALPUR",
        540,370,
        "bold 91px Arial",
        "#fff0c9"
    );

    drawCentered(
        ctx,
        "STUDY TOUR",
        540,460,
        "bold 79px Arial",
        "#e6bd70"
    );

    drawCentered(
        ctx,
        "2026",
        540,535,
        "bold 55px Arial",
        "#fff0c9"
    );

    ctx.strokeStyle = "rgba(230,189,112,.8)";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(180,570);
    ctx.lineTo(900,570);
    ctx.stroke();

    drawCentered(
        ctx,
        "LEARNING • EXPLORATION • MEMORIES",
        540,615,
        "bold 23px Arial",
        "#d9e1ee"
    );

    const px = 85;
    const py = 665;
    const pw = 910;
    const ph = 500;

    ctx.save();

    roundRect(ctx,px,py,pw,ph,27);
    ctx.clip();

    drawCover(ctx,bus,px,py,pw,ph);

    ctx.restore();

    ctx.strokeStyle = "#e6bd70";
    ctx.lineWidth = 4;

    roundRect(ctx,px,py,pw,ph,27);
    ctx.stroke();

    drawCentered(
        ctx,
        "OUR JOURNEY. OUR MEMORIES.",
        540,1215,
        "bold 29px Arial",
        "#ffe5aa"
    );

    drawCentered(
        ctx,
        "TOUR DATE",
        540,1290,
        "bold 21px Arial",
        "#d8c49c"
    );

    drawCentered(
        ctx,
        "19 DECEMBER 2026",
        540,1350,
        "bold 47px Arial",
        "#ffe5aa"
    );

    drawCentered(
        ctx,
        "DEPARTURE • 18 DECEMBER • 9:00 PM",
        540,1400,
        "bold 24px Arial",
        "#ffffff"
    );

    drawCentered(
        ctx,
        "EXPLORE SAMBALPUR",
        540,1480,
        "bold 30px Arial",
        "#ffe5aa"
    );

    const destinations = [
        ["SAMALESWARI TEMPLE",310,1540],
        ["GHANTESWARI TEMPLE",770,1540],
        ["ZERO POINT",310,1590],
        ["NEHRU MINAR",770,1590]
    ];

    ctx.font = "bold 21px Arial";
    ctx.fillStyle = "#e8edf6";
    ctx.textAlign = "center";

    destinations.forEach(item => {
        ctx.fillText(
            "✦ " + item[0],
            item[1],
            item[2]
        );
    });

    ctx.fillStyle = "rgba(230,189,112,.12)";

    roundRect(ctx,125,1640,830,155,24);
    ctx.fill();

    ctx.strokeStyle = "#e6bd70";
    ctx.lineWidth = 3;
    ctx.setLineDash([12,9]);

    roundRect(ctx,125,1640,830,155,24);
    ctx.stroke();

    ctx.setLineDash([]);

    drawCentered(
        ctx,
        "TAP HERE TO EXPLORE",
        540,1700,
        "bold 33px Arial",
        "#ffe5aa"
    );

    drawCentered(
        ctx,
        "ADD INSTAGRAM LINK STICKER HERE",
        540,1750,
        "bold 21px Arial",
        "#ffffff"
    );

    drawCentered(
        ctx,
        "OFFICIAL TOUR WEBSITE",
        540,1820,
        "bold 21px Arial",
        "#d8c49c"
    );

    drawCentered(
        ctx,
        "birajaprasad-gif.github.io/studytour/",
        540,1860,
        "bold 22px Arial",
        "#ffe5aa"
    );

    return new Promise((resolve,reject) => {

        canvas.toBlob(blob => {

            if (blob) {
                resolve(blob);
            } else {
                reject(new Error("Could not export the poster image."));
            }

        },"image/png");
    });
}

/* ==================================
   SHARE STORY
================================== */

async function shareTourStory() {

    const button =
        document.getElementById("storyShareButton");

    const message =
        document.getElementById("shareMessage");

    button.disabled = true;
    button.textContent = "CREATING YOUR POSTER...";

    try {

        const blob = await createStoryPoster();

        const file = new File(
            [blob],
            "Sambalpur-Study-Tour-Instagram-Story.png",
            {type:"image/png"}
        );

        const previewUrl = URL.createObjectURL(blob);

        document.getElementById("sharePreviewImage").src =
            previewUrl;

        document.getElementById("sharePreview").style.display =
            "block";

        const shareData = {
            files: [file],
            title: "Sambalpur Study Tour 2026",
            text:
                "Sambalpur Study Tour 2026 | Department of Zoology\n" +
                TOUR_WEBSITE
        };

        if (
            navigator.share &&
            navigator.canShare &&
            navigator.canShare({files:[file]})
        ) {

            message.textContent = "Opening sharing menu...";

            await navigator.share(shareData);

            message.textContent =
                "Poster shared! Add an Instagram Link Sticker with the tour website URL.";

        } else {

            downloadStory(blob);

            message.textContent =
                "Poster downloaded! Upload it to Instagram Stories and add the website Link Sticker.";
        }

    } catch(error) {

        if (error.name === "AbortError") {

            message.textContent =
                "Sharing cancelled. You can try again.";

        } else {

            message.textContent =
                error.message || "Something went wrong.";
        }

    } finally {

        button.disabled = false;

        button.textContent =
            "◎ CREATE & SHARE STORY";
    }
}

function downloadStory(blob) {

    const url = URL.createObjectURL(blob);

    const a = document.createElement("a");

    a.href = url;

    a.download =
        "Sambalpur-Study-Tour-Instagram-Story.png";

    document.body.appendChild(a);

    a.click();

    a.remove();

    setTimeout(() => {
        URL.revokeObjectURL(url);
    },3000);
}

/* ==================================
   DECORATIVE SPARKLES
================================== */

const sparkleContainer =
    document.getElementById("sparkles");

for (let i=0; i<35; i++) {

    const sparkle = document.createElement("span");

    sparkle.className = "sparkle";

    sparkle.textContent =
        Math.random() > .5 ? "✦" : "✧";

    sparkle.style.left =
        Math.random()*100 + "vw";

    sparkle.style.top =
        Math.random()*100 + "vh";

    sparkle.style.fontSize =
        (8 + Math.random()*9) + "px";

    sparkle.style.animationDelay =
        Math.random()*4 + "s";

    sparkleContainer.appendChild(sparkle);
}

</script>

</body>
</html>
