
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b10">
<title>Sambalpur Study Tour 2026 | Department of Zoology</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Oriya:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#070a12;--panel:#141b2a;--gold:#e6bd70;
  --gold2:#ffe5aa;--text:#f8f7f2;--muted:#b7c0d0;
  --red:#ff6474;--green:#8ff0b0;--border:rgba(230,189,112,.30);
}
*{box-sizing:border-box;margin:0;padding:0}
html{width:100%;scroll-behavior:smooth}
body{
  width:100%;min-width:0;overflow-x:hidden;
  background:
    radial-gradient(ellipse at 12% 8%,rgba(53,75,126,.30),transparent 36%),
    radial-gradient(ellipse at 88% 30%,rgba(142,101,40,.15),transparent 34%),
    radial-gradient(ellipse at 50% 75%,rgba(35,64,105,.17),transparent 40%),
    linear-gradient(145deg,#080c17,#101725 48%,#080b13);
  background-attachment:fixed;color:var(--text);
  font-family:Arial,Helvetica,sans-serif;line-height:1.7;
}
img{max-width:100%;display:block}
button,input{font:inherit}
.container{width:min(100% - 28px,1050px);margin-inline:auto}

/* HEADER */
header{
  padding:34px 0 25px;text-align:center;
  border-bottom:1px solid var(--border);
  background:radial-gradient(ellipse at center top,rgba(230,189,112,.16),transparent 65%),linear-gradient(180deg,rgba(29,39,59,.96),rgba(8,12,22,.94));
  box-shadow:0 15px 50px rgba(0,0,0,.22);
}
.eyebrow{color:#f2cb81;letter-spacing:3px;font-size:12px;text-transform:uppercase;font-weight:bold}
h1{
  background:linear-gradient(110deg,#fff0c9,#e5b85f,#fff0c9);
  -webkit-background-clip:text;background-clip:text;color:transparent;
  text-shadow:0 5px 35px rgba(230,189,112,.14);
  font-size:clamp(28px,6vw,49px);line-height:1.15;
  margin:13px 0;letter-spacing:1.5px;
}
.subtitle{color:#d4dbea;font-size:14px}
.college{margin-top:9px;font-size:13px;color:#e2e7f0}
.section{padding:28px 0}
.section-title{font-size:23px;color:#ffe2a0;margin-bottom:7px;letter-spacing:.3px;text-shadow:0 2px 18px rgba(230,189,112,.16)}
.section-desc{color:#b9c5d8;font-size:13px;margin-bottom:19px}

/* MUSIC */
.music-section{
  margin:22px auto;padding:19px;border:1px solid var(--border);
  border-radius:18px;background:linear-gradient(125deg,rgba(36,47,68,.96),rgba(17,25,40,.96));
  box-shadow:0 12px 35px rgba(0,0,0,.24),inset 0 1px rgba(255,255,255,.05);
  display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap;
}
.music-info{display:flex;align-items:center;gap:13px;min-width:0}
.music-icon{
  width:46px;height:46px;flex:0 0 46px;border-radius:50%;
  display:grid;place-items:center;background:linear-gradient(145deg,#584324,#2c2418);
  color:#ffe5aa;font-size:22px;box-shadow:0 0 20px rgba(230,189,112,.15);
}
.music-info h3{font-size:16px;color:#ffe2a0}
.music-info p{font-size:12px;color:#c0cada}
audio{width:min(100%,310px);height:40px}

/* GALLERY */
.gallery{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.photo{overflow:hidden;border-radius:15px;border:1px solid var(--border);background:linear-gradient(145deg,#1a2435,#101725);box-shadow:0 8px 25px rgba(0,0,0,.24);min-width:0}
.photo img{width:100%;aspect-ratio:16/10;object-fit:cover;transition:transform .35s}
.photo:hover img{transform:scale(1.035)}
.photo p{padding:10px 12px;font-size:13px;color:#ffe2a0;font-weight:bold}

/* DETAILS */
.info-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.info-card{
  padding:18px;background:linear-gradient(145deg,rgba(31,44,65,.96),rgba(16,24,39,.96));
  border:1px solid var(--border);border-radius:15px;min-width:0;
  box-shadow:0 8px 25px rgba(0,0,0,.19),inset 0 1px rgba(255,255,255,.04);
}
.info-card small{color:#c5cddd;font-size:11px;text-transform:uppercase;letter-spacing:1.2px}
.info-card h3{color:#ffe3a5;font-size:18px;margin-top:5px;overflow-wrap:anywhere}

/* DESTINATIONS */
.places{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.place{
  padding:14px;background:linear-gradient(120deg,#202e45,#141e30);
  border:1px solid var(--border);border-radius:12px;color:#ffe2a0;
  font-size:14px;box-shadow:0 5px 18px rgba(0,0,0,.18);min-width:0;
}

/* COUNTDOWN */
.countdown-card{
  padding:22px;border:1px solid rgba(230,189,112,.40);border-radius:18px;
  background:radial-gradient(ellipse at top,rgba(230,189,112,.13),transparent 70%),linear-gradient(145deg,#1d2940,#101827);
  text-align:center;box-shadow:0 15px 40px rgba(0,0,0,.28);
}
.countdown-card h3{color:#ffe5aa;font-size:20px;margin-bottom:5px;text-shadow:0 0 15px rgba(230,189,112,.15)}
.countdown-card p{font-size:12px;color:#c5cfdf}
.countdown{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:9px;margin-top:20px}
.time-box{
  padding:15px 5px;border-radius:12px;background:linear-gradient(145deg,#101827,#080e19);
  border:1px solid rgba(230,189,112,.28);min-width:0;box-shadow:inset 0 1px rgba(255,255,255,.04);
}
.time-box strong{display:block;font-size:clamp(22px,5vw,35px);color:#ffe5aa;line-height:1.3;text-shadow:0 0 16px rgba(230,189,112,.2)}
.time-box span{font-size:10px;color:#c5cfdf;letter-spacing:1px;text-transform:uppercase}

/* ANNOUNCEMENTS */
.announcement-list{display:grid;gap:12px}
.announcement{
  padding:16px;border:1px solid rgba(230,189,112,.25);border-left:3px solid #e6bd70;
  border-radius:12px;background:linear-gradient(110deg,rgba(30,43,63,.96),rgba(17,26,42,.96));
  min-width:0;box-shadow:0 6px 20px rgba(0,0,0,.17);
}
.announcement h3{font-size:15px;color:#ffe2a0;margin-bottom:5px}
.announcement p{font-size:13px;color:#edf1f8;overflow-wrap:anywhere}
.announcement small{display:block;color:#c0cada;font-size:11px;margin-top:8px}

/* RULES */
.rules-list{display:flex!important;flex-direction:column!important;align-items:stretch!important;gap:13px;width:100%;min-width:0}
.rules-list .rule{
  display:flex!important;flex-direction:row!important;flex-wrap:nowrap!important;
  align-items:flex-start!important;justify-content:flex-start!important;
  width:100%!important;height:auto!important;min-height:0!important;max-height:none!important;min-width:0!important;
  padding:16px!important;margin:0!important;gap:13px!important;box-sizing:border-box!important;
  background:linear-gradient(135deg,#1b2b40,#111c2c);
  border:1px solid rgba(230,189,112,.30);border-radius:15px;color:#f0f3f9;
  font-size:14px;line-height:1.75;overflow:visible!important;white-space:normal!important;
  box-shadow:0 7px 22px rgba(0,0,0,.20);
}
.rules-list .rule-icon{
  display:flex!important;align-items:center;justify-content:center;
  flex:0 0 34px!important;width:34px!important;min-width:34px!important;height:34px!important;
  border-radius:50%;background:linear-gradient(145deg,#f5d99d,#c39449);
  color:#17120a;font-size:12px;font-weight:800;line-height:1;
}
.rules-list .rule-text{
  display:block!important;flex:1 1 auto!important;width:auto!important;min-width:0!important;
  max-width:100%!important;height:auto!important;margin:0!important;padding:0!important;
  color:#edf1f8;font-size:14px;line-height:1.75;white-space:normal!important;
  overflow:visible!important;overflow-wrap:break-word!important;word-break:normal!important;
  writing-mode:horizontal-tb!important;
}

/* SEATS */
.seat-card{padding:20px;background:linear-gradient(145deg,#1e2b41,#111b2c);border:1px solid var(--border);border-radius:17px;box-shadow:0 10px 28px rgba(0,0,0,.2)}
.progress-wrap{background:#29364b;height:10px;border-radius:20px;overflow:hidden;margin:12px 0}
.progress{width:0;height:100%;background:linear-gradient(90deg,#b6873d,#ffe5aa);transition:width .3s;box-shadow:0 0 12px rgba(244,217,156,.35)}
.seat-numbers{display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;font-size:13px;color:#d0d8e6}
.seat-numbers strong{color:#ffe2a0}

/* STUDENT TABLE */
.booking-table-wrap{width:100%;overflow-x:auto;border:1px solid var(--border);border-radius:14px;box-shadow:0 8px 25px rgba(0,0,0,.2)}
table{width:100%;border-collapse:collapse;min-width:290px}
th,td{text-align:left;padding:13px 12px;border-bottom:1px solid #344157;font-size:13px}
th{color:#ffe5aa;background:linear-gradient(100deg,#273650,#19263b)}
td.student-serial,td.student-name{color:var(--red);font-weight:600}
td.status{color:var(--green);font-weight:bold}
tr:last-child td{border-bottom:0}

/* ADMIN */
.admin{padding:20px;background:linear-gradient(145deg,#1e2b41,#111b2c);border:1px solid var(--border);border-radius:16px;box-shadow:0 8px 25px rgba(0,0,0,.2)}
.admin h3{color:#ffe2a0;margin-bottom:12px}
.field{width:100%;padding:12px 13px;background:#0b1220;border:1px solid #53617a;color:#fff;border-radius:9px;outline:none;margin-bottom:10px}
.field::placeholder{color:#9caac0}
.field:focus{border-color:#e6bd70;box-shadow:0 0 0 3px rgba(230,189,112,.12)}
.btn{border:0;border-radius:9px;padding:11px 16px;background:linear-gradient(120deg,#e6bd70,#ffe5aa);color:#17120a;font-weight:bold;cursor:pointer}
.btn.secondary{background:#35445c;color:#fff}
.btn.danger{background:#a43d4b;color:white}
.admin-actions{display:flex;gap:9px;flex-wrap:wrap}
.remove-btn{background:#963c48;color:white;border:0;padding:6px 9px;border-radius:6px;cursor:pointer;font-size:12px}
.hidden{display:none!important}
.note{font-size:12px;color:#c0cada;margin-top:10px}

/* INSTAGRAM STORY SHARE */
.story-share-card{
  position:relative;overflow:hidden;padding:23px;
  border:1px solid rgba(230,189,112,.42);border-radius:19px;
  background:
    radial-gradient(ellipse at top right,rgba(230,189,112,.18),transparent 55%),
    linear-gradient(145deg,#1e2b41,#0d1422);
  box-shadow:0 14px 35px rgba(0,0,0,.28);
}
.story-share-card:before{
  content:"";position:absolute;inset:9px;border:1px solid rgba(230,189,112,.16);
  border-radius:13px;pointer-events:none;
}
.story-share-content{position:relative;z-index:1;text-align:center}
.story-share-icon{
  width:55px;height:55px;margin:0 auto 12px;border-radius:17px;
  display:grid;place-items:center;font-size:27px;color:#ffe5aa;
  background:linear-gradient(145deg,#604a28,#292116);
  border:1px solid rgba(230,189,112,.4);
}
.story-share-card h3{color:#ffe5aa;font-size:21px;margin-bottom:5px}
.story-share-card p{color:#d0d8e6;font-size:13px}
.story-share-card .share-highlight{
  color:#eac77e;font-size:12px;font-weight:bold;letter-spacing:1.5px;
  margin:13px 0;
}
.story-share-btn{
  width:100%;margin-top:16px;padding:14px 18px;border:0;border-radius:11px;
  background:linear-gradient(110deg,#d9aa55,#ffe5aa);
  color:#17120a;font-size:14px;font-weight:800;cursor:pointer;
  box-shadow:0 8px 22px rgba(230,189,112,.18);
}
.story-share-btn:disabled{opacity:.65;cursor:wait}
.share-note{font-size:11px;color:#b9c5d8;margin-top:11px}
.share-preview{
  display:none;width:min(100%,270px);margin:18px auto 0;
  border:1px solid var(--border);border-radius:13px;overflow:hidden;
}
.share-preview img{width:100%;display:block}

/* INSTAGRAM PROFILE */
.instagram-link{
  display:inline-flex;align-items:center;gap:8px;margin-top:12px;padding:10px 17px;
  border:1px solid var(--border);border-radius:30px;color:#ffe5aa;
  text-decoration:none;font-weight:bold;transition:background .2s;background:rgba(230,189,112,.07);
}
.instagram-link:hover{background:rgba(230,189,112,.17)}

/* FOOTER */
footer{
  margin-top:30px;padding:25px 15px;text-align:center;border-top:1px solid var(--border);
  background:linear-gradient(180deg,rgba(17,25,40,.5),rgba(8,12,21,.98));
  color:#c0cada;font-size:12px;
}
footer strong{color:#ffe2a0}
footer a{color:#ffe2a0;text-decoration:none}

/* SPARKLES */
#sparkles{pointer-events:none}
.sparkle{
  position:fixed;z-index:0;pointer-events:none;color:rgba(255,225,160,.7);
  animation:twinkle 4s infinite ease-in-out;
}
@keyframes twinkle{0%,100%{opacity:.15;transform:scale(.7)}50%{opacity:.8;transform:scale(1.2)}}
main,header,footer{position:relative;z-index:1}

/* MOBILE */
@media(max-width:520px){
  .container{width:calc(100% - 28px)}
  header{padding:27px 0 21px}
  .music-section{padding:15px;display:block}
  .music-info{margin-bottom:12px}
  audio{width:100%}
  .gallery{gap:9px}
  .photo p{font-size:11px;padding:8px}
  .info-grid{gap:9px}
  .info-card{padding:13px}
  .info-card h3{font-size:15px}
  .places{gap:8px}
  .place{font-size:12px;padding:11px}
  .section{padding:22px 0}
  .section-title{font-size:20px}
  th,td{padding:11px 9px}
  .countdown{gap:6px}
  .time-box{padding:12px 3px}
  .time-box span{font-size:9px}
  .rules-list{gap:11px}
  .rules-list .rule{padding:14px!important;gap:11px!important}
  .rules-list .rule-icon{flex-basis:31px!important;width:31px!important;min-width:31px!important;height:31px!important}
  .rules-list .rule-text{font-size:13px;line-height:1.75}
  .admin{padding:15px}
  .btn{padding:10px 12px;font-size:13px}
  .story-share-card{padding:19px}
}
</style>
</head>

<body>
<div id="sparkles"></div>

<header>
  <div class="container">
    <p class="eyebrow">Department of Zoology Presents</p>
    <h1>SAMBALPUR<br>STUDY TOUR 2026</h1>
    <p class="subtitle">An unforgettable journey of learning, exploration and memories.</p>
    <p class="college">
      Gopabandhu Choudhary Degree College<br>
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
    <p>Countdown to Departure · 18 December 2026 · 9:00 PM</p>
    <div class="countdown">
      <div class="time-box"><strong id="days">00</strong><span>Days</span></div>
      <div class="time-box"><strong id="hours">00</strong><span>Hours</span></div>
      <div class="time-box"><strong id="minutes">00</strong><span>Minutes</span></div>
      <div class="time-box"><strong id="seconds">00</strong><span>Seconds</span></div>
    </div>
    <p id="countdownMessage" style="margin-top:15px">Counting down to our unforgettable journey!</p>
  </div>
</section>

<!-- ANNOUNCEMENTS -->
<section class="section">
  <h2 class="section-title">📢 Important Announcements</h2>
  <p class="section-desc">Please read all important tour updates carefully.</p>
  <div class="announcement-list">
    <div class="announcement">
      <h3>01. Final Tour Date Confirmed</h3>
      <p>The Department of Zoology Study Tour to Sambalpur is scheduled for 19 December 2026.</p>
      <small>Official Tour Update</small>
    </div>
    <div class="announcement">
      <h3>02. Departure Information</h3>
      <p>The bus departure is scheduled for 18 December 2026 at 9:00 PM. All participants must report on time.</p>
      <small>Important Travel Information</small>
    </div>
    <div class="announcement">
      <h3>03. Tour Fee</h3>
      <p>The finalized tour contribution is ₹1,400 per student. Students should complete their payment as instructed by the department.</p>
      <small>Department Notice</small>
    </div>
    <div class="announcement">
      <h3>04. Follow Tour Guidelines</h3>
      <p>Every participant must follow the instructions of the teachers and tour coordinators throughout the journey.</p>
      <small>For All Participants</small>
    </div>
  </div>
</section>

<!-- BUS PHOTOS -->
<section class="section">
  <h2 class="section-title">Our Tour Bus</h2>
  <p class="section-desc">A glimpse of the bus for our Sambalpur journey.</p>
  <div class="gallery">
    <div class="photo"><img src="PICNICBUS1.png" alt="Tour bus 1"><p>Bus Gallery — 01</p></div>
    <div class="photo"><img src="PICNICBUS2.jpg" alt="Tour bus 2"><p>Bus Gallery — 02</p></div>
    <div class="photo"><img src="PICNICBUS3.jpg" alt="Tour bus 3"><p>Bus Gallery — 03</p></div>
    <div class="photo"><img src="PICNICBUS4.jpg" alt="Tour bus 4"><p>Bus Gallery — 04</p></div>
  </div>
</section>

<!-- TOUR DETAILS -->
<section class="section">
  <h2 class="section-title">Tour Details</h2>
  <p class="section-desc">Important information about our annual study tour.</p>
  <div class="info-grid">
    <div class="info-card"><small>Tour Date</small><h3>19 December 2026</h3></div>
    <div class="info-card"><small>Departure</small><h3>18 December · 9:00 PM</h3></div>
    <div class="info-card"><small>Destination</small><h3>Sambalpur, Odisha</h3></div>
    <div class="info-card"><small>Tour Fee</small><h3>₹1,400</h3></div>
  </div>
</section>

<!-- DESTINATIONS -->
<section class="section">
  <h2 class="section-title">Places to Explore</h2>
  <p class="section-desc">Our planned destinations during the study tour.</p>
  <div class="places">
    <div class="place">✦ Samaleswari Temple</div>
    <div class="place">✦ Ghanteswari Temple</div>
    <div class="place">✦ Zero Point</div>
    <div class="place">✦ Nehru Minar</div>
  </div>
</section>

<!-- RULES -->
<section class="section">
  <h2 class="section-title">📋 Rules & Guidelines</h2>
  <p class="section-desc">Every participant is requested to follow these instructions.</p>
  <div class="rules-list">
    <div class="rule"><span class="rule-icon">01</span><span class="rule-text">All students must report at the designated departure point before 9:00 PM on 18 December 2026.</span></div>
    <div class="rule"><span class="rule-icon">02</span><span class="rule-text">Carry your college identity card and any necessary personal identification.</span></div>
    <div class="rule"><span class="rule-icon">03</span><span class="rule-text">Follow the instructions of the teachers and tour coordinators at all times.</span></div>
    <div class="rule"><span class="rule-icon">04</span><span class="rule-text">Maintain discipline and cooperate with fellow students throughout the journey.</span></div>
    <div class="rule"><span class="rule-icon">05</span><span class="rule-text">Do not leave the group or travel independently without permission.</span></div>
    <div class="rule"><span class="rule-icon">06</span><span class="rule-text">Keep the bus and all visiting places clean. Do not litter.</span></div>
    <div class="rule"><span class="rule-icon">07</span><span class="rule-text">Take care of your personal belongings, money and electronic devices.</span></div>
    <div class="rule"><span class="rule-icon">08</span><span class="rule-text">Respect local customs, religious places and public property.</span></div>
    <div class="rule"><span class="rule-icon">09</span><span class="rule-text">Inform a teacher or coordinator immediately if you face any problem or emergency.</span></div>
    <div class="rule"><span class="rule-icon">10</span><span class="rule-text">Be punctual at every destination and return to the bus at the instructed time.</span></div>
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
    <div class="progress-wrap"><div class="progress" id="progress"></div></div>
    <div class="seat-numbers">
      <span>Booked: <strong id="bookedCount">10</strong></span>
      <span>Available: <strong id="availableCount">23</strong></span>
    </div>
  </div>
</section>

<!-- STUDENT LIST -->
<section class="section">
  <h2 class="section-title">Confirmed Students</h2>
  <p class="section-desc">List of students who have booked their seats.</p>
  <div class="booking-table-wrap">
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

<!-- INSTAGRAM STORY SHARE -->
<section class="section">
  <div class="story-share-card">
    <div class="story-share-content">
      <div class="story-share-icon">◎</div>
      <h3>Share Our Journey</h3>
      <p>Let your friends know about the Sambalpur Study Tour 2026.</p>
      <p class="share-highlight">CREATE YOUR STORY · SHARE THE MEMORIES</p>
      <p>Create a premium bilingual story poster with our bus photo and tour details.</p>
      <button class="story-share-btn" id="storyShareButton" onclick="shareTourStory()">
        ◎ &nbsp; CREATE & SHARE STORY
      </button>
      <p class="share-note" id="shareMessage">After sharing to Instagram, add the website Link Sticker to make your Story clickable.</p>
      <div class="share-preview" id="sharePreview">
        <img id="sharePreviewImage" alt="Instagram story poster preview">
      </div>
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
      <input class="field" type="password" id="adminPassword" placeholder="Enter admin password">
      <button class="btn" onclick="login()">Login</button>
      <p class="note">Only authorized administrators should access this section.</p>
    </div>
    <div id="adminPanel" class="hidden">
      <h3>Manage Student Bookings</h3>
      <input class="field" id="studentName" type="text" placeholder="Enter student full name">
      <div class="admin-actions">
        <button class="btn" onclick="addStudent()">Add Booking</button>
        <button class="btn secondary" onclick="exportBookings()">Export JSON</button>
        <button class="btn danger" onclick="logout()">Logout</button>
      </div>
      <p class="note">Student serial numbers and seat availability update automatically.</p>
    </div>
  </div>
</section>

<!-- INSTAGRAM PROFILE -->
<section class="section" style="text-align:center">
  <h2 class="section-title">Website Designed By</h2>
  <p class="section-desc">Created with care by Biraja Prasad Jena · President, GC College</p>
  <a class="instagram-link" href="https://www.instagram.com/liskun01/" target="_blank" rel="noopener noreferrer">
    <span>◎</span> @liskun01
  </a>
</section>

</main>

<footer>
  <p>Made with care for our <strong>Department of Zoology</strong></p>
  <p>Gopabandhu Choudhary Degree College, Ramchandrapur</p>
  <p style="margin-top:10px">Website Designed by <strong>Biraja Prasad Jena</strong></p>
  <p>President, GC College</p>
  <p style="margin-top:12px">© 2026 Sambalpur Study Tour</p>
</footer>

<script>
const TOTAL_STUDENT_SEATS = 33;

/* CHANGE YOUR ADMIN PASSWORD BEFORE PUBLISHING */
const ADMIN_PASSWORD = "CHANGE_THIS_PASSWORD";
const STORAGE_KEY = "zoologyTourStudents";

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

let students;

try{
  const saved = localStorage.getItem(STORAGE_KEY);
  const parsed = saved ? JSON.parse(saved) : null;
  students = Array.isArray(parsed)
    ? parsed.filter(name => typeof name === "string").slice(0,TOTAL_STUDENT_SEATS)
    : [...initialStudents];
}catch{
  students = [...initialStudents];
}

let isAdmin = false;

function saveStudents(){
  localStorage.setItem(STORAGE_KEY,JSON.stringify(students));
}

function renderStudents(){
  const table = document.getElementById("studentTable");
  table.innerHTML = "";

  students.forEach((name,index) => {
    const tr = document.createElement("tr");
    const serial = document.createElement("td");
    serial.className = "student-serial";
    serial.textContent = index + 1;

    const studentName = document.createElement("td");
    studentName.className = "student-name";
    studentName.textContent = name;

    const status = document.createElement("td");
    status.className = "status";
    status.textContent = "BOOKED";

    const action = document.createElement("td");
    action.className = "admin-column" + (isAdmin ? "" : " hidden");

    if(isAdmin){
      const remove = document.createElement("button");
      remove.className = "remove-btn";
      remove.textContent = "Remove";
      remove.onclick = () => removeStudent(index);
      action.appendChild(remove);
    }

    tr.append(serial,studentName,status,action);
    table.appendChild(tr);
  });

  updateSeats();
}

function updateSeats(){
  const booked = students.length;
  document.getElementById("bookedCount").textContent = booked;
  document.getElementById("availableCount").textContent = TOTAL_STUDENT_SEATS - booked;
  document.getElementById("progress").style.width = (booked / TOTAL_STUDENT_SEATS * 100) + "%";
}

function login(){
  const password = document.getElementById("adminPassword").value;
  if(password === ADMIN_PASSWORD){
    isAdmin = true;
    document.getElementById("loginBox").classList.add("hidden");
    document.getElementById("adminPanel").classList.remove("hidden");
    renderStudents();
  }else{
    alert("Incorrect password!");
  }
}

function logout(){
  isAdmin = false;
  document.getElementById("loginBox").classList.remove("hidden");
  document.getElementById("adminPanel").classList.add("hidden");
  document.getElementById("adminPassword").value = "";
  renderStudents();
}

function addStudent(){
  if(!isAdmin) return;
  const input = document.getElementById("studentName");
  const name = input.value.trim();

  if(!name){alert("Please enter a student name.");return;}
  if(students.length >= TOTAL_STUDENT_SEATS){alert("All student seats are booked!");return;}
  if(students.some(s => s.toLowerCase() === name.toLowerCase())){
    alert("This student is already on the list.");return;
  }

  students.push(name);
  saveStudents();
  input.value = "";
  renderStudents();
}

function removeStudent(index){
  if(!isAdmin) return;
  if(confirm("Remove this student booking?")){
    students.splice(index,1);
    saveStudents();
    renderStudents();
  }
}

function exportBookings(){
  if(!isAdmin) return;

  const data = {
    tour:"Sambalpur Study Tour 2026",
    date:"19 December 2026",
    departure:"18 December 2026, 9:00 PM",
    students:students,
    booked:students.length,
    available:TOTAL_STUDENT_SEATS - students.length
  };

  const blob = new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "Sambalpur-Tour-Bookings.json";
  a.click();
  URL.revokeObjectURL(url);
}

renderStudents();

/* COUNTDOWN */

const departureDate = new Date("2026-12-18T21:00:00+05:30").getTime();

function updateCountdown(){
  const distance = departureDate - Date.now();

  if(distance <= 0){
    ["days","hours","minutes","seconds"].forEach(id => {
      document.getElementById(id).textContent = "00";
    });
    document.getElementById("countdownMessage").textContent =
      "Our Sambalpur journey has officially begun! Have a wonderful trip!";
    return;
  }

  const days = Math.floor(distance / (1000*60*60*24));
  const hours = Math.floor((distance % (1000*60*60*24)) / (1000*60*60));
  const minutes = Math.floor((distance % (1000*60*60)) / (1000*60));
  const seconds = Math.floor((distance % (1000*60)) / 1000);

  document.getElementById("days").textContent = String(days).padStart(2,"0");
  document.getElementById("hours").textContent = String(hours).padStart(2,"0");
  document.getElementById("minutes").textContent = String(minutes).padStart(2,"0");
  document.getElementById("seconds").textContent = String(seconds).padStart(2,"0");
}
updateCountdown();
setInterval(updateCountdown,1000);


/* PREMIUM BILINGUAL INSTAGRAM STORY POSTER */

const TOUR_WEBSITE = "https://birajaprasad-gif.github.io/studytour/";

function loadBusPhoto(){
  return new Promise((resolve,reject) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = () => reject(new Error(
      "Could not load PICNICBUS1.png. Make sure this image is uploaded to your GitHub repository."
    ));
    img.src = "PICNICBUS1.png";
  });
}

function drawCover(ctx,img,x,y,w,h){
  const imageRatio = img.width / img.height;
  const boxRatio = w / h;
  let sx=0,sy=0,sw=img.width,sh=img.height;

  if(imageRatio > boxRatio){
    sw = img.height * boxRatio;
    sx = (img.width-sw)/2;
  }else{
    sh = img.width / boxRatio;
    sy = (img.height-sh)/2;
  }
  ctx.drawImage(img,sx,sy,sw,sh,x,y,w,h);
}

function roundRect(ctx,x,y,w,h,r){
  ctx.beginPath();
  ctx.roundRect(x,y,w,h,r);
}

function drawCentered(ctx,text,x,y,font,color){
  ctx.font = font;
  ctx.fillStyle = color;
  ctx.textAlign = "center";
  ctx.textBaseline = "alphabetic";
  ctx.fillText(text,x,y);
}

function drawFit(ctx,text,x,y,maxWidth,font,color){
  ctx.font = font;
  let size = parseInt(font.match(/\d+/)?.[0] || "24",10);
  const family = font.replace(/bold\s+|normal\s+|\d+px\s*/g,"").trim() || "Arial";
  const weight = font.startsWith("bold") ? "bold" : "normal";

  while(ctx.measureText(text).width > maxWidth && size > 13){
    size -= 1;
    ctx.font = `${weight} ${size}px ${family}`;
  }

  ctx.fillStyle = color;
  ctx.textAlign = "center";
  ctx.textBaseline = "alphabetic";
  ctx.fillText(text,x,y);
}

function drawOdia(ctx,text,x,y,size,color="#fff0c9",weight=700){
  ctx.font = `${weight} ${size}px "Noto Sans Oriya", "Kalinga", sans-serif`;
  ctx.fillStyle = color;
  ctx.textAlign = "center";
  ctx.textBaseline = "alphabetic";
  ctx.fillText(text,x,y);
}

async function createStoryPoster(){
  const W = 1080;
  const H = 1920;
  const canvas = document.createElement("canvas");
  canvas.width = W;
  canvas.height = H;
  const ctx = canvas.getContext("2d");

  // Wait for the Odia font before drawing text.
  try{
    await document.fonts.load('700 28px "Noto Sans Oriya"');
    await document.fonts.ready;
  }catch(error){
    console.warn("Odia font could not be loaded. Using the device font instead.",error);
  }

  const bus = await loadBusPhoto();

  // Deep navy background
  const bg = ctx.createLinearGradient(0,0,W,H);
  bg.addColorStop(0,"#101d32");
  bg.addColorStop(.48,"#080e1a");
  bg.addColorStop(1,"#17243a");
  ctx.fillStyle = bg;
  ctx.fillRect(0,0,W,H);

  // Atmospheric golden light
  const glow = ctx.createRadialGradient(540,300,10,540,300,800);
  glow.addColorStop(0,"rgba(230,189,112,.27)");
  glow.addColorStop(1,"rgba(230,189,112,0)");
  ctx.fillStyle = glow;
  ctx.fillRect(0,0,W,H);

  // Subtle bottom glow
  const bottomGlow = ctx.createRadialGradient(540,1550,20,540,1550,650);
  bottomGlow.addColorStop(0,"rgba(230,189,112,.10)");
  bottomGlow.addColorStop(1,"rgba(230,189,112,0)");
  ctx.fillStyle = bottomGlow;
  ctx.fillRect(0,0,W,H);

  // Double premium frame
  ctx.strokeStyle = "rgba(230,189,112,.95)";
  ctx.lineWidth = 3;
  ctx.strokeRect(34,34,W-68,H-68);
  ctx.strokeStyle = "rgba(230,189,112,.35)";
  ctx.lineWidth = 1.5;
  ctx.strokeRect(51,51,W-102,H-102);

  // Corner decorations
  ctx.strokeStyle = "#e6bd70";
  ctx.lineWidth = 5;
  const corners = [
    [68,68,1,1],[W-68,68,-1,1],
    [68,H-68,1,-1],[W-68,H-68,-1,-1]
  ];
  corners.forEach(([x,y,dx,dy])=>{
    ctx.beginPath();
    ctx.moveTo(x,y+dy*75);
    ctx.lineTo(x,y);
    ctx.lineTo(x+dx*75,y);
    ctx.stroke();
  });

  /* ---------------- ENGLISH SECTION ---------------- */

  drawFit(ctx,"GOPABANDHU CHOUDHARY DEGREE COLLEGE",540,105,900,
    'bold 25px Arial',"#f4d99f");

  drawCentered(ctx,"DEPARTMENT OF ZOOLOGY",540,150,
    "bold 26px Arial","#ffffff");

  drawCentered(ctx,"THE GRAND",540,220,
    "bold 31px Arial","#d7dfeb");

  drawCentered(ctx,"SAMBALPUR",540,305,
    "bold 83px Arial","#fff0c9");

  drawCentered(ctx,"STUDY TOUR 2026",540,385,
    "bold 57px Arial","#e6bd70");

  drawCentered(ctx,"LEARNING  •  EXPLORATION  •  MEMORIES",540,425,
    "bold 19px Arial","#d9e1ee");

  // Bus photo with premium frame
  const px=85, py=455, pw=910, ph=350;

  ctx.save();
  roundRect(ctx,px,py,pw,ph,25);
  ctx.clip();
  drawCover(ctx,bus,px,py,pw,ph);

  const shade = ctx.createLinearGradient(0,py+180,0,py+ph);
  shade.addColorStop(0,"rgba(5,10,20,0)");
  shade.addColorStop(1,"rgba(5,10,20,.55)");
  ctx.fillStyle = shade;
  ctx.fillRect(px,py,pw,ph);
  ctx.restore();

  ctx.strokeStyle = "#e6bd70";
  ctx.lineWidth = 4;
  roundRect(ctx,px,py,pw,ph,25);
  ctx.stroke();

  // English tour information panel
  ctx.fillStyle = "rgba(230,189,112,.09)";
  roundRect(ctx,90,830,900,330,22);
  ctx.fill();

  ctx.strokeStyle = "rgba(230,189,112,.65)";
  ctx.lineWidth = 2;
  roundRect(ctx,90,830,900,330,22);
  ctx.stroke();

  drawCentered(ctx,"TOUR DATE",540,875,
    "bold 19px Arial","#d8c49c");

  drawCentered(ctx,"19 DECEMBER 2026",540,925,
    "bold 42px Arial","#ffe5aa");

  drawCentered(ctx,"DEPARTURE",540,975,
    "bold 18px Arial","#d8c49c");

  drawCentered(ctx,"18 DECEMBER  •  9:00 PM",540,1018,
    "bold 27px Arial","#ffffff");

  drawCentered(ctx,"EXPLORE SAMBALPUR",540,1080,
    "bold 25px Arial","#ffe5aa");

  // English destinations
  const englishDestinations = [
    ["SAMALESWARI TEMPLE",310,1120],
    ["GHANTESWARI TEMPLE",770,1120],
    ["ZERO POINT",310,1145],
    ["NEHRU MINAR",770,1145]
  ];

  englishDestinations.forEach(([name,x,y])=>{
    drawFit(ctx,"✦  "+name,x,y,410,"bold 18px Arial","#e8edf6");
  });

  /* ---------------- ODIA SECTION ---------------- */

  // Elegant divider separating the two languages
  ctx.strokeStyle = "rgba(230,189,112,.8)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(180,1200);
  ctx.lineTo(900,1200);
  ctx.stroke();

  // Odia college and department
  drawOdia(ctx,"ଗୋପବନ୍ଧୁ ଚୌଧୁରୀ ଡିଗ୍ରୀ କଲେଜ",540,1250,30,"#f4d99f",700);
  drawOdia(ctx,"ପ୍ରାଣୀ ବିଜ୍ଞାନ ବିଭାଗ",540,1295,27,"#ffffff",700);

  // Odia main headline
  drawOdia(ctx,"ସମ୍ବଲପୁର",540,1380,63,"#fff0c9",800);
  drawOdia(ctx,"ଶିକ୍ଷାମୂଳକ ଭ୍ରମଣ ୨୦୨୬",540,1430,36,"#e6bd70",700);

  drawOdia(ctx,"ଶିକ୍ଷା  •  ଅନୁସନ୍ଧାନ  •  ସ୍ମୃତି",540,1470,23,"#d9e1ee",600);

  // Odia tour details
  ctx.fillStyle = "rgba(230,189,112,.08)";
  roundRect(ctx,105,1490,870,190,18);
  ctx.fill();

  ctx.strokeStyle = "rgba(230,189,112,.45)";
  ctx.lineWidth = 1.5;
  roundRect(ctx,105,1490,870,190,18);
  ctx.stroke();

  drawOdia(ctx,"ଭ୍ରମଣ ତାରିଖ",540,1530,25,"#d8c49c",600);
  drawOdia(ctx,"୧୯ ଡିସେମ୍ବର ୨୦୨୬",540,1570,33,"#ffe5aa",800);

  drawOdia(ctx,"ପ୍ରସ୍ଥାନ  •  ୧୮ ଡିସେମ୍ବର  •  ରାତି ୯ଟା",540,1620,23,"#ffffff",600);

  drawOdia(ctx,"ସମ୍ବଲପୁରର ଦର୍ଶନୀୟ ସ୍ଥାନ",540,1715,27,"#ffe5aa",700);

  // Odia destinations in two columns
  drawOdia(ctx,"✦ ମା' ସମଲେଶ୍ୱରୀ ମନ୍ଦିର",310,1760,21,"#e8edf6",600);
  drawOdia(ctx,"✦ ଘଣ୍ଟେଶ୍ୱରୀ ମନ୍ଦିର",770,1760,21,"#e8edf6",600);

  drawOdia(ctx,"✦ ଜିରୋ ପଏଣ୍ଟ",310,1800,21,"#e8edf6",600);
  drawOdia(ctx,"✦ ନେହେରୁ ମିନାର",770,1800,21,"#e8edf6",600);

  // Instagram Link Sticker placeholder
  ctx.fillStyle = "rgba(230,189,112,.13)";
  roundRect(ctx,145,1820,790,75,17);
  ctx.fill();

  ctx.strokeStyle = "#e6bd70";
  ctx.lineWidth = 2.5;
  ctx.setLineDash([10,7]);
  roundRect(ctx,145,1820,790,75,17);
  ctx.stroke();
  ctx.setLineDash([]);

  drawCentered(ctx,"ADD INSTAGRAM LINK STICKER HERE",540,1850,
    "bold 17px Arial","#ffe5aa");

  drawOdia(ctx,"ଇନ୍‌ଷ୍ଟାଗ୍ରାମ୍ ଲିଙ୍କ୍ ଷ୍ଟିକର୍ ଏଠାରେ ଯୋଡ଼ନ୍ତୁ",540,1880,17,"#ffffff",600);

  // Website URL footer
  drawFit(ctx,"birajaprasad-gif.github.io/studytour/",540,1910,850,
    "bold 18px Arial","#ffe5aa");

  return new Promise((resolve,reject)=>{
    canvas.toBlob(blob=>{
      if(blob) resolve(blob);
      else reject(new Error("Could not export the poster image."));
    },"image/png");
  });
}

async function shareTourStory(){
  const button = document.getElementById("storyShareButton");
  const message = document.getElementById("shareMessage");
  const preview = document.getElementById("sharePreview");
  const previewImage = document.getElementById("sharePreviewImage");

  button.disabled = true;
  button.textContent = "CREATING YOUR POSTER...";
  message.textContent = "Preparing your premium English + Odia 9:16 Instagram Story...";

  try{
    const blob = await createStoryPoster();

    const file = new File(
      [blob],
      "Sambalpur-Study-Tour-Bilingual-Instagram-Story.png",
      {type:"image/png"}
    );

    const previewUrl = URL.createObjectURL(blob);
    previewImage.src = previewUrl;
    preview.style.display = "block";

    const shareData = {
      files:[file],
      title:"Sambalpur Study Tour 2026",
      text:"Sambalpur Study Tour 2026 | Department of Zoology\n" + TOUR_WEBSITE
    };

    if(navigator.share && navigator.canShare && navigator.canShare({files:[file]})){
      message.textContent = "Opening your phone's sharing menu...";
      await navigator.share(shareData);
      message.textContent =
        "Poster shared! In Instagram Stories, add a Link Sticker and paste: " + TOUR_WEBSITE;
    }else{
      downloadStory(blob);
      message.textContent =
        "Poster downloaded! Upload it to Instagram Stories, then add the Link Sticker with the tour website URL.";
    }

  }catch(error){
    if(error.name === "AbortError"){
      message.textContent = "Sharing cancelled. You can try again whenever you like.";
    }else{
      console.error(error);
      message.textContent = error.message || "Something went wrong while creating your poster.";
      alert(message.textContent);
    }
  }finally{
    button.disabled = false;
    button.innerHTML = "◎ &nbsp; CREATE & SHARE STORY";
  }
}

function downloadStory(blob){
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "Sambalpur-Study-Tour-Bilingual-Instagram-Story.png";
  document.body.appendChild(a);
  a.click();
  a.remove();
  setTimeout(()=>URL.revokeObjectURL(url),3000);
}

/* DECORATIVE SPARKLES */
const sparkleContainer = document.getElementById("sparkles");
for(let i=0;i<35;i++){
  const s = document.createElement("span");
  s.className = "sparkle";
  s.textContent = Math.random() > 0.5 ? "✦" : "✧";
  s.style.left = Math.random()*100 + "vw";
  s.style.top = Math.random()*100 + "vh";
  s.style.fontSize = (8 + Math.random()*9) + "px";
  s.style.animationDelay = Math.random()*4 + "s";
  sparkleContainer.appendChild(s);
}
</script>

</body>
</html>
