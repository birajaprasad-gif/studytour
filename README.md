
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080d18">
<title>Sambalpur Study Tour 2026 | Department of Zoology</title>

<style>
:root{
  --bg:#080d18;
  --panel:#111c2c;
  --panel2:#18263a;
  --gold:#e6c17c;
  --gold2:#fff0c9;
  --text:#f5f4ef;
  --muted:#aab7c9;
  --green:#8ee6b0;
  --red:#ff7b88;
  --border:rgba(230,193,124,.24);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:
    radial-gradient(ellipse at 15% 5%,#263c5c 0%,transparent 35%),
    radial-gradient(ellipse at 90% 35%,#44331e 0%,transparent 28%),
    linear-gradient(150deg,#080d18,#101b2b 55%,#080d18);
  color:var(--text);
  font-family:Arial,Helvetica,sans-serif;
  line-height:1.7;
  overflow-x:hidden;
}
img{width:100%;display:block}
button,input{font:inherit}
a{color:inherit}
.container{width:min(1100px,calc(100% - 30px));margin:auto}

/* NAVIGATION */
nav{
  position:sticky;top:0;z-index:20;
  background:rgba(8,13,24,.91);
  backdrop-filter:blur(15px);
  border-bottom:1px solid var(--border);
}
.nav-inner{
  display:flex;align-items:center;justify-content:space-between;
  gap:15px;padding:13px 0;
}
.brand{font-weight:900;color:var(--gold);font-size:15px;letter-spacing:1px}
.nav-links{display:flex;gap:17px;flex-wrap:wrap}
.nav-links a{
  text-decoration:none;font-size:12px;color:#d8dfeb;
}
.nav-links a:hover{color:var(--gold)}

/* HERO */
.hero{
  min-height:540px;
  display:flex;align-items:center;text-align:center;
  position:relative;overflow:hidden;
  background:
    linear-gradient(180deg,rgba(5,10,20,.18),rgba(5,10,20,.90)),
    url("PICNICBUS1.png") center 55%/cover no-repeat;
  border-bottom:1px solid var(--border);
}
.hero-content{width:100%;padding:95px 0 85px;position:relative;z-index:1}
.eyebrow{
  color:var(--gold);font-size:12px;
  letter-spacing:4px;font-weight:bold;
  text-transform:uppercase;
}
.hero h1{
  font-family:Georgia,serif;
  font-size:clamp(39px,8vw,83px);
  line-height:1.05;
  margin:20px 0;
  color:var(--gold2);
  text-shadow:0 5px 30px #000;
}
.hero h1 span{color:var(--gold)}
.hero-desc{color:#e0e5ef;font-size:15px}
.college-name{color:#fff;font-size:13px;margin-top:18px}
.hero-badge{
  display:inline-block;margin-top:25px;
  padding:10px 22px;border:1px solid var(--gold);
  border-radius:30px;color:var(--gold2);
  background:rgba(10,16,28,.7);
  font-size:12px;letter-spacing:1px;
}

/* COMMON */
section{padding:55px 0}
.section-heading{text-align:center;margin-bottom:30px}
.section-heading small{
  color:var(--gold);letter-spacing:3px;
  font-size:11px;text-transform:uppercase;
}
.section-heading h2{
  font-family:Georgia,serif;
  font-size:clamp(27px,5vw,38px);
  color:var(--gold2);margin:5px 0;
}
.section-heading p{font-size:13px;color:var(--muted)}
.gold-line{
  width:65px;height:2px;
  background:var(--gold);margin:13px auto;
}
.card{
  background:linear-gradient(145deg,rgba(29,45,67,.96),rgba(15,25,41,.98));
  border:1px solid var(--border);
  border-radius:17px;
  box-shadow:0 12px 35px rgba(0,0,0,.23);
}

/* COUNTDOWN */
.countdown-card{
  padding:30px 18px;text-align:center;
  background:
    radial-gradient(ellipse at top,rgba(230,193,124,.16),transparent 70%),
    linear-gradient(145deg,#1b2b42,#101a2a);
}
.countdown-card h3{
  color:var(--gold2);font-family:Georgia,serif;
  font-size:24px;
}
.countdown-card p{font-size:12px;color:var(--muted)}
.timer{
  display:grid;grid-template-columns:repeat(4,1fr);
  gap:12px;max-width:650px;margin:25px auto 15px;
}
.timer-box{
  padding:17px 5px;border-radius:12px;
  background:#080f1c;border:1px solid var(--border);
}
.timer-box strong{
  display:block;font-size:clamp(25px,5vw,42px);
  color:var(--gold2);line-height:1.3;
}
.timer-box span{
  color:var(--muted);font-size:10px;
  text-transform:uppercase;letter-spacing:1px;
}

/* MUSIC */
.music-card{
  display:flex;align-items:center;justify-content:space-between;
  gap:20px;flex-wrap:wrap;padding:20px;
}
.music-card h3{color:var(--gold2);font-size:17px}
.music-card p{font-size:12px;color:var(--muted)}
audio{width:min(100%,330px)}

/* DETAILS */
.details-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:14px;
}
.detail{
  padding:22px 14px;text-align:center;
}
.detail-icon{font-size:25px;color:var(--gold)}
.detail small{
  display:block;color:var(--muted);
  font-size:10px;letter-spacing:1px;
  text-transform:uppercase;margin-top:9px;
}
.detail h3{font-size:16px;color:var(--gold2);margin-top:5px}

/* GALLERY */
.gallery{
  display:grid;grid-template-columns:repeat(2,minmax(0,1fr));
  gap:17px;
}
.gallery-item{overflow:hidden}
.gallery-item img{
  aspect-ratio:16/10;object-fit:cover;
  transition:transform .5s;
}
.gallery-item:hover img{transform:scale(1.05)}
.gallery-item p{
  padding:13px;color:var(--gold2);
  font-size:13px;font-weight:bold;
}

/* DESTINATIONS */
.destination-grid{
  display:grid;grid-template-columns:repeat(2,1fr);gap:15px;
}
.destination{
  padding:25px 18px;display:flex;align-items:center;gap:15px;
}
.destination-icon{
  width:45px;height:45px;flex-shrink:0;
  display:grid;place-items:center;
  border-radius:13px;background:rgba(230,193,124,.13);
  color:var(--gold);font-size:21px;
}
.destination h3{font-size:15px;color:var(--gold2)}
.destination p{font-size:11px;color:var(--muted)}

/* ANNOUNCEMENTS */
.announcements{display:grid;gap:13px}
.announcement{
  padding:18px 20px;
  border-left:3px solid var(--gold);
}
.announcement h3{font-size:15px;color:var(--gold2)}
.announcement p{font-size:13px;color:#e2e7ef;margin-top:4px}
.announcement small{font-size:10px;color:var(--muted)}

/* RULES */
.rules{display:grid;gap:12px}
.rule{
  display:flex;gap:14px;align-items:flex-start;
  padding:15px 17px;
}
.rule-number{
  flex:0 0 34px;height:34px;border-radius:50%;
  display:grid;place-items:center;
  background:linear-gradient(145deg,#ffe6b1,#c39a51);
  color:#17120a;font-weight:bold;font-size:11px;
}
.rule p{font-size:13px;color:#e8edf5}

/* SEATS */
.seat-card{padding:24px}
.seat-grid{
  display:grid;grid-template-columns:repeat(3,1fr);
  gap:10px;text-align:center;
}
.seat-stat{
  padding:16px 5px;border-radius:12px;
  background:#0b1423;border:1px solid var(--border);
}
.seat-stat strong{
  display:block;font-size:27px;color:var(--gold2);
}
.seat-stat span{font-size:10px;color:var(--muted)}
.progress-track{
  height:11px;background:#29384c;
  border-radius:20px;overflow:hidden;margin:22px 0 12px;
}
.progress{
  height:100%;width:0%;
  background:linear-gradient(90deg,#b78943,#ffe5a7);
  transition:width .4s;
}
.seat-note{text-align:center;color:var(--muted);font-size:12px}

/* STUDENT LIST */
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:300px}
th,td{
  padding:14px;text-align:left;
  border-bottom:1px solid #33445a;font-size:13px;
}
th{color:var(--gold2);background:#263750}
td.student-name{color:#fff;font-weight:bold}
td.status{color:var(--green);font-weight:bold}
tr:last-child td{border:0}
.student-count{
  padding:14px 18px;color:var(--gold2);
  font-size:13px;border-bottom:1px solid var(--border);
}

/* SHARE */
.share-card{
  padding:35px 20px;text-align:center;
  background:
    radial-gradient(ellipse at top,rgba(230,193,124,.17),transparent 70%),
    linear-gradient(145deg,#25364f,#101a2a);
}
.share-icon{font-size:42px;color:var(--gold)}
.share-card h3{
  font-family:Georgia,serif;font-size:26px;color:var(--gold2);
}
.share-card p{color:var(--muted);font-size:13px}
.btn{
  display:inline-block;border:0;border-radius:9px;
  padding:13px 21px;margin-top:17px;
  background:linear-gradient(110deg,#c99c51,#ffe7ae);
  color:#17120a;font-weight:800;cursor:pointer;
  text-decoration:none;font-size:13px;
}
.btn.secondary{background:#33445c;color:#fff}
.btn.danger{background:#a43d4b;color:#fff}
.btn:disabled{opacity:.6;cursor:wait}

/* ADMIN */
.admin{padding:22px}
.admin h3{color:var(--gold2);margin-bottom:13px}
.field{
  display:block;width:100%;padding:13px;
  border-radius:9px;border:1px solid #52617a;
  background:#0a1322;color:#fff;margin-bottom:12px;
}
.field:focus{outline:1px solid var(--gold)}
.admin-actions{display:flex;gap:9px;flex-wrap:wrap}
.admin-actions .btn{margin-top:0}
.remove-btn{
  padding:6px 10px;border:0;border-radius:6px;
  background:#a43d4b;color:#fff;cursor:pointer;
}
.note{font-size:11px;color:var(--muted);margin-top:12px}
.hidden{display:none!important}

/* FOOTER */
footer{
  padding:35px 15px;text-align:center;
  background:#070c15;border-top:1px solid var(--border);
}
footer h3{font-family:Georgia,serif;color:var(--gold2)}
footer p{font-size:12px;color:var(--muted);margin-top:5px}
footer a{color:var(--gold);text-decoration:none}

/* MOBILE */
@media(max-width:700px){
  .nav-links{gap:10px}
  .nav-links a{font-size:10px}
  .details-grid{grid-template-columns:repeat(2,1fr)}
  .timer{gap:6px}
  .timer-box{padding:12px 3px}
}
@media(max-width:430px){
  .brand{font-size:12px}
  .nav-links{gap:7px}
  .hero{min-height:450px}
  .hero-content{padding:70px 0}
  .gallery{gap:9px}
  .gallery-item p{font-size:11px;padding:9px}
  .destination-grid{gap:9px}
  .destination{padding:14px 10px;gap:9px}
  .destination-icon{width:35px;height:35px;font-size:16px}
  .destination h3{font-size:12px}
  .seat-card,.admin{padding:15px}
  .seat-stat strong{font-size:22px}
  section{padding:39px 0}
}
</style>
</head>

<body>

<!-- NAVIGATION -->
<nav>
<div class="container nav-inner">
  <div class="brand">ZOOLOGY · 2026</div>
  <div class="nav-links">
    <a href="#home">Home</a>
    <a href="#details">Details</a>
    <a href="#places">Places</a>
    <a href="#students">Students</a>
    <a href="#admin">Admin</a>
  </div>
</div>
</nav>

<!-- HERO -->
<header class="hero" id="home">
<div class="container hero-content">
  <p class="eyebrow">Department of Zoology Presents</p>
  <h1>SAMBALPUR<br><span>STUDY TOUR</span><br>2026</h1>
  <p class="hero-desc">An unforgettable journey of learning, exploration and memories.</p>
  <p class="college-name">
    GOPABANDHU CHOUDHARY DEGREE COLLEGE<br>
    RAMCHANDRAPUR, JAJPUR, ODISHA
  </p>
  <div class="hero-badge">19 DECEMBER 2026 · SAMBALPUR</div>
</div>
</header>

<main class="container">

<!-- MUSIC -->
<section>
<div class="card music-card">
  <div>
    <h3>♫ Tour Memories Music</h3>
    <p>Enjoy the music during your website visit.</p>
  </div>
  <audio controls preload="metadata">
    <source src="Songg1.mp3" type="audio/mpeg">
  </audio>
</div>
</section>

<!-- COUNTDOWN -->
<section>
<div class="card countdown-card">
  <h3>Our Journey Begins Soon</h3>
  <p>Departure · 18 December 2026 · 9:00 PM</p>
  <div class="timer">
    <div class="timer-box"><strong id="days">00</strong><span>Days</span></div>
    <div class="timer-box"><strong id="hours">00</strong><span>Hours</span></div>
    <div class="timer-box"><strong id="minutes">00</strong><span>Minutes</span></div>
    <div class="timer-box"><strong id="seconds">00</strong><span>Seconds</span></div>
  </div>
  <p id="countdownMessage">Counting down to our unforgettable journey!</p>
</div>
</section>

<!-- DETAILS -->
<section id="details">
<div class="section-heading">
  <small>Essential Information</small>
  <h2>Tour Details</h2>
  <div class="gold-line"></div>
  <p>Everything you need to know about our journey.</p>
</div>
<div class="details-grid">
  <div class="card detail">
    <div class="detail-icon">📅</div>
    <small>Tour Date</small>
    <h3>19 December 2026</h3>
  </div>
  <div class="card detail">
    <div class="detail-icon">🚌</div>
    <small>Departure</small>
    <h3>18 Dec · 9 PM</h3>
  </div>
  <div class="card detail">
    <div class="detail-icon">📍</div>
    <small>Destination</small>
    <h3>Sambalpur</h3>
  </div>
  <div class="card detail">
    <div class="detail-icon">₹</div>
    <small>Tour Contribution</small>
    <h3>₹1,400</h3>
  </div>
</div>
</section>

<!-- ANNOUNCEMENTS -->
<section>
<div class="section-heading">
  <small>Stay Updated</small>
  <h2>Important Announcements</h2>
  <div class="gold-line"></div>
</div>
<div class="announcements">
  <div class="card announcement">
    <h3>01 · Final Tour Date Confirmed</h3>
    <p>The Department of Zoology Study Tour to Sambalpur is scheduled for 19 December 2026.</p>
    <small>Official Tour Update</small>
  </div>
  <div class="card announcement">
    <h3>02 · Departure Information</h3>
    <p>Bus departure is scheduled for 18 December 2026 at 9:00 PM. All participants must report on time.</p>
    <small>Travel Information</small>
  </div>
  <div class="card announcement">
    <h3>03 · Tour Fee</h3>
    <p>The finalized tour contribution is ₹1,400 per student.</p>
    <small>Department Notice</small>
  </div>
  <div class="card announcement">
    <h3>04 · Follow Tour Guidelines</h3>
    <p>Every participant must follow the instructions of the teachers and tour coordinators.</p>
    <small>For All Participants</small>
  </div>
</div>
</section>

<!-- BUS GALLERY -->
<section>
<div class="section-heading">
  <small>Our Travel Experience</small>
  <h2>Our Tour Bus</h2>
  <div class="gold-line"></div>
  <p>A glimpse of our journey.</p>
</div>
<div class="gallery">
  <div class="card gallery-item">
    <img src="PICNICBUS1.png" alt="Tour bus 1">
    <p>BUS GALLERY · 01</p>
  </div>
  <div class="card gallery-item">
    <img src="PICNICBUS2.jpg" alt="Tour bus 2">
    <p>BUS GALLERY · 02</p>
  </div>
  <div class="card gallery-item">
    <img src="PICNICBUS3.jpg" alt="Tour bus 3">
    <p>BUS GALLERY · 03</p>
  </div>
  <div class="card gallery-item">
    <img src="PICNICBUS4.jpg" alt="Tour bus 4">
    <p>BUS GALLERY · 04</p>
  </div>
</div>
</section>

<!-- DESTINATIONS -->
<section id="places">
<div class="section-heading">
  <small>Discover Odisha</small>
  <h2>Places to Explore</h2>
  <div class="gold-line"></div>
  <p>Our planned destinations during the study tour.</p>
</div>
<div class="destination-grid">
  <div class="card destination">
    <div class="destination-icon">✦</div>
    <div><h3>Samaleswari Temple</h3><p>Spiritual heritage</p></div>
  </div>
  <div class="card destination">
    <div class="destination-icon">✦</div>
    <div><h3>Ghanteswari Temple</h3><p>Historic destination</p></div>
  </div>
  <div class="card destination">
    <div class="destination-icon">✦</div>
    <div><h3>Zero Point</h3><p>Scenic exploration</p></div>
  </div>
  <div class="card destination">
    <div class="destination-icon">✦</div>
    <div><h3>Nehru Minar</h3><p>Tour experience</p></div>
  </div>
</div>
</section>

<!-- RULES -->
<section>
<div class="section-heading">
  <small>Important Instructions</small>
  <h2>Rules & Guidelines</h2>
  <div class="gold-line"></div>
  <p>Every participant must follow these instructions.</p>
</div>
<div class="rules">
  <div class="card rule"><span class="rule-number">01</span><p>All students must report at the designated departure point before 9:00 PM on 18 December 2026.</p></div>
  <div class="card rule"><span class="rule-number">02</span><p>Carry your college identity card and necessary personal identification.</p></div>
  <div class="card rule"><span class="rule-number">03</span><p>Follow the instructions of teachers and tour coordinators at all times.</p></div>
  <div class="card rule"><span class="rule-number">04</span><p>Maintain discipline and cooperate with fellow students throughout the journey.</p></div>
  <div class="card rule"><span class="rule-number">05</span><p>Do not leave the group or travel independently without permission.</p></div>
  <div class="card rule"><span class="rule-number">06</span><p>Keep the bus and visiting places clean. Do not litter.</p></div>
  <div class="card rule"><span class="rule-number">07</span><p>Take care of your personal belongings, money and electronic devices.</p></div>
  <div class="card rule"><span class="rule-number">08</span><p>Respect local customs, religious places and public property.</p></div>
  <div class="card rule"><span class="rule-number">09</span><p>Inform a teacher or coordinator immediately if you face any problem or emergency.</p></div>
  <div class="card rule"><span class="rule-number">10</span><p>Be punctual at every destination and return to the bus at the instructed time.</p></div>
</div>
</section>

<!-- SEAT AVAILABILITY -->
<section>
<div class="section-heading">
  <small>Booking Information</small>
  <h2>Seat Availability</h2>
  <div class="gold-line"></div>
  <p>Student booking status.</p>
</div>
<div class="card seat-card">
  <div class="seat-grid">
    <div class="seat-stat"><strong>41</strong><span>Total Seats</span></div>
    <div class="seat-stat"><strong>08</strong><span>Staff Reserved</span></div>
    <div class="seat-stat"><strong>33</strong><span>Student Seats</span></div>
  </div>
  <div class="progress-track">
    <div class="progress" id="progress"></div>
  </div>
  <div class="seat-grid">
    <div class="seat-stat"><strong id="bookedCount">10</strong><span>Booked</span></div>
    <div class="seat-stat"><strong id="availableCount">23</strong><span>Available</span></div>
    <div class="seat-stat"><strong>33</strong><span>Student Capacity</span></div>
  </div>
  <p class="seat-note" style="margin-top:15px">Student seats are limited to 33 participants.</p>
</div>
</section>

<!-- STUDENTS -->
<section id="students">
<div class="section-heading">
  <small>Confirmed Participants</small>
  <h2>Our Students</h2>
  <div class="gold-line"></div>
  <p>Confirmed student booking list.</p>
</div>
<div class="card table-wrap">
  <div class="student-count">
    CONFIRMED STUDENTS · <strong id="studentTotal">10</strong>
  </div>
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

<!-- SHARE -->
<section>
<div class="card share-card">
  <div class="share-icon">◎</div>
  <h3>Share Our Journey</h3>
  <p>Let your friends know about our Sambalpur Study Tour 2026.</p>
  <p style="color:var(--gold);margin-top:10px">LEARNING · EXPLORATION · MEMORIES</p>
  <button class="btn" onclick="shareTour()">SHARE TOUR WEBSITE</button>
  <p id="shareMessage" style="margin-top:12px"></p>
</div>
</section>

<!-- ADMIN -->
<section id="admin">
<div class="section-heading">
  <small>Authorized Access</small>
  <h2>Admin Panel</h2>
  <div class="gold-line"></div>
  <p>Booking management.</p>
</div>
<div class="card admin">
  <div id="loginBox">
    <h3>Administrator Login</h3>
    <input class="field" type="password" id="adminPassword" placeholder="Enter admin password">
    <button class="btn" onclick="login()">LOGIN</button>
    <p class="note">Administrator access only.</p>
  </div>

  <div id="adminPanel" class="hidden">
    <h3>Manage Student Bookings</h3>
    <input class="field" id="studentName" type="text" placeholder="Enter student full name">
    <div class="admin-actions">
      <button class="btn" onclick="addStudent()">ADD BOOKING</button>
      <button class="btn secondary" onclick="exportBookings()">EXPORT JSON</button>
      <button class="btn danger" onclick="resetStudents()">RESET LIST</button>
      <button class="btn secondary" onclick="logout()">LOGOUT</button>
    </div>
    <p class="note">Changes made here are saved only in this browser. They are not shared with other visitors.</p>
  </div>
</div>
</section>

<!-- DESIGNER -->
<section style="text-align:center">
<div class="section-heading">
  <small>Creative Credits</small>
  <h2>Website Designed By</h2>
  <div class="gold-line"></div>
  <p>Biraja Prasad Jena · President, GC College</p>
  <a href="https://www.instagram.com/liskun01/"
     target="_blank" rel="noopener noreferrer"
     class="btn">◎ &nbsp; @liskun01</a>
</div>
</section>

</main>

<footer>
  <h3>SAMBALPUR STUDY TOUR 2026</h3>
  <p>Department of Zoology</p>
  <p>Gopabandhu Choudhary Degree College</p>
  <p>Ramchandrapur, Jajpur, Odisha</p>
  <p style="margin-top:15px">Website Designed by <strong>Biraja Prasad Jena</strong></p>
  <p>President, GC College</p>
  <p style="margin-top:15px">© 2026 · All Rights Reserved</p>
</footer>

<script>
// ======================================
// STUDENT BOOKING MANAGEMENT
// ======================================

const TOTAL_STUDENT_SEATS = 33;
const STORAGE_KEY = "zoologyTourStudents";

// Change this password before publishing.
const ADMIN_PASSWORD = "CHANGE_THIS_PASSWORD";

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

// Public visitors always start with the same 10 names.
let students = [...initialStudents];
let isAdmin = false;

// Administrator's own browser can restore local edits.
try {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    const parsed = JSON.parse(saved);
    if (Array.isArray(parsed)) {
      students = parsed
        .filter(name => typeof name === "string" && name.trim())
        .filter((name, i, arr) =>
          arr.findIndex(s => s.toLowerCase() === name.toLowerCase()) === i
        )
        .slice(0, TOTAL_STUDENT_SEATS);
    }
  }
} catch (error) {
  students = [...initialStudents];
}

function saveStudents() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
}

function renderStudents() {
  const table = document.getElementById("studentTable");
  table.innerHTML = "";

  students.forEach((name, index) => {
    const tr = document.createElement("tr");

    const serial = document.createElement("td");
    serial.textContent = index + 1;

    const studentName = document.createElement("td");
    studentName.className = "student-name";
    studentName.textContent = name;

    const status = document.createElement("td");
    status.className = "status";
    status.textContent = "✓ BOOKED";

    const action = document.createElement("td");
    action.className = "admin-column" + (isAdmin ? "" : " hidden");

    if (isAdmin) {
      const remove = document.createElement("button");
      remove.className = "remove-btn";
      remove.textContent = "Remove";
      remove.onclick = () => removeStudent(index);
      action.appendChild(remove);
    }

    tr.append(serial, studentName, status, action);
    table.appendChild(tr);
  });

  document.getElementById("studentTotal").textContent = students.length;
  updateSeats();
}

function updateSeats() {
  const booked = students.length;
  document.getElementById("bookedCount").textContent = booked;
  document.getElementById("availableCount").textContent =
    TOTAL_STUDENT_SEATS - booked;

  document.getElementById("progress").style.width =
    (booked / TOTAL_STUDENT_SEATS * 100) + "%";
}

function login() {
  const password = document.getElementById("adminPassword").value;

  if (password === ADMIN_PASSWORD) {
    isAdmin = true;
    document.getElementById("loginBox").classList.add("hidden");
    document.getElementById("adminPanel").classList.remove("hidden");
    renderStudents();
  } else {
    alert("Incorrect password!");
  }
}

function logout() {
  isAdmin = false;
  document.getElementById("loginBox").classList.remove("hidden");
  document.getElementById("adminPanel").classList.add("hidden");
  document.getElementById("adminPassword").value = "";
  renderStudents();
}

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

  if (students.some(s => s.toLowerCase() === name.toLowerCase())) {
    alert("This student is already on the list.");
    return;
  }

  students.push(name);
  saveStudents();
  input.value = "";
  renderStudents();
}

function removeStudent(index) {
  if (!isAdmin) return;

  if (confirm("Remove this student booking?")) {
    students.splice(index, 1);
    saveStudents();
    renderStudents();
  }
}

function resetStudents() {
  if (!isAdmin) return;

  if (confirm("Reset the list to the original 10 confirmed students?")) {
    students = [...initialStudents];
    saveStudents();
    renderStudents();
  }
}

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
    [JSON.stringify(data, null, 2)],
    {type:"application/json"}
  );

  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "Sambalpur-Tour-Bookings.json";
  a.click();
  URL.revokeObjectURL(url);
}

renderStudents();

// ======================================
// DEPARTURE COUNTDOWN
// ======================================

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

  const days = Math.floor(distance / 86400000);
  const hours = Math.floor((distance % 86400000) / 3600000);
  const minutes = Math.floor((distance % 3600000) / 60000);
  const seconds = Math.floor((distance % 60000) / 1000);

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
setInterval(updateCountdown, 1000);

// ======================================
// SHARE WEBSITE
// ======================================

async function shareTour() {
  const website = "https://birajaprasad-gif.github.io/studytour/";
  const message =
    "Sambalpur Study Tour 2026 | Department of Zoology\n" + website;

  try {
    if (navigator.share) {
      await navigator.share({
        title: "Sambalpur Study Tour 2026",
        text: message,
        url: website
      });
    } else if (navigator.clipboard) {
      await navigator.clipboard.writeText(message);
      document.getElementById("shareMessage").textContent =
        "Tour website link copied successfully!";
    } else {
      document.getElementById("shareMessage").textContent =
        "Visit: " + website;
    }
  } catch (error) {
    if (error.name !== "AbortError") {
      document.getElementById("shareMessage").textContent =
        "Unable to share. Please copy the website address.";
    }
  }
}
</script>

</body>
</html>
