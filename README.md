
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b10">
<title>Sambalpur Study Tour 2026 | Zoology Department</title>

<style>
:root{
  --bg:#080b10;
  --panel:#111720;
  --gold:#d8b56d;
  --gold2:#f4d99c;
  --text:#f1f3f6;
  --muted:#9ba4b0;
  --red:#ff5964;
  --green:#8ff0b0;
  --border:rgba(216,181,109,.23);
}
*{box-sizing:border-box;margin:0;padding:0}
html{width:100%;scroll-behavior:smooth}
body{
  width:100%;
  min-width:0;
  overflow-x:hidden;
  background:var(--bg);
  color:var(--text);
  font-family:Arial,Helvetica,sans-serif;
  line-height:1.6;
}
img{max-width:100%;display:block}
button,input{font:inherit}
.container{
  width:min(100% - 32px,1050px);
  margin-inline:auto;
}
header{
  padding:34px 0 25px;
  text-align:center;
  border-bottom:1px solid var(--border);
  background:linear-gradient(180deg,#171c25,#080b10);
}
.eyebrow{
  color:var(--gold);
  letter-spacing:3px;
  font-size:12px;
  text-transform:uppercase;
}
h1{
  color:var(--gold2);
  font-size:clamp(28px,6vw,49px);
  line-height:1.15;
  margin:13px 0;
  letter-spacing:1px;
}
.subtitle{color:var(--muted);font-size:14px}
.college{
  margin-top:9px;
  font-size:13px;
  color:#d4d9df;
}
.music-section{
  margin:22px auto;
  padding:19px;
  border:1px solid var(--border);
  border-radius:18px;
  background:linear-gradient(135deg,#171d27,#0e131b);
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:16px;
  flex-wrap:wrap;
}
.music-info{display:flex;align-items:center;gap:13px}
.music-icon{
  width:46px;height:46px;border-radius:50%;
  display:grid;place-items:center;
  background:#2a2418;color:var(--gold2);
  font-size:22px;
}
.music-info h3{font-size:16px;color:var(--gold2)}
.music-info p{font-size:12px;color:var(--muted)}
audio{width:min(100%,310px);height:40px}
.section{padding:28px 0}
.section-title{
  font-size:23px;
  color:var(--gold2);
  margin-bottom:7px;
}
.section-desc{color:var(--muted);font-size:13px;margin-bottom:19px}
.gallery{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:14px;
}
.photo{
  overflow:hidden;
  border-radius:15px;
  border:1px solid var(--border);
  background:var(--panel);
}
.photo img{
  width:100%;
  aspect-ratio:16/10;
  object-fit:cover;
  transition:transform .35s ease;
}
.photo:hover img{transform:scale(1.035)}
.photo p{
  padding:10px 12px;
  font-size:13px;
  color:var(--gold2);
}
.info-grid{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:13px;
}
.info-card{
  padding:18px;
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:15px;
  min-width:0;
}
.info-card small{color:var(--muted);font-size:11px;text-transform:uppercase;letter-spacing:1px}
.info-card h3{color:var(--gold2);font-size:18px;margin-top:5px;overflow-wrap:anywhere}
.places{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:10px;
}
.place{
  padding:14px;
  background:#121923;
  border:1px solid var(--border);
  border-radius:12px;
  color:#e8d3a8;
  font-size:14px;
}
.progress-wrap{
  background:#202733;
  height:10px;
  border-radius:20px;
  overflow:hidden;
  margin:12px 0;
}
.progress{
  width:0;height:100%;
  background:linear-gradient(90deg,#a77b35,#f4d99c);
  transition:width .3s;
}
.seat-card{
  padding:20px;
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:17px;
}
.seat-numbers{
  display:flex;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:8px;
  font-size:13px;
  color:var(--muted);
}
.seat-numbers strong{color:var(--gold2)}
.booking-table-wrap{
  width:100%;
  overflow-x:auto;
  border:1px solid var(--border);
  border-radius:14px;
}
table{width:100%;border-collapse:collapse;min-width:290px}
th,td{
  text-align:left;
  padding:13px 12px;
  border-bottom:1px solid #28313d;
  font-size:13px;
}
th{color:var(--gold2);background:#171e29}
td.student-serial,td.student-name{color:var(--red);font-weight:600}
td.status{color:var(--green);font-weight:bold}
tr:last-child td{border-bottom:0}
.admin{
  padding:20px;
  background:#111720;
  border:1px solid var(--border);
  border-radius:16px;
}
.admin h3{color:var(--gold2);margin-bottom:12px}
.field{
  width:100%;
  padding:12px 13px;
  background:#080d14;
  border:1px solid #394453;
  color:white;
  border-radius:9px;
  outline:none;
  margin-bottom:10px;
}
.field:focus{border-color:var(--gold)}
.btn{
  border:0;
  border-radius:9px;
  padding:11px 16px;
  background:var(--gold);
  color:#15110a;
  font-weight:bold;
  cursor:pointer;
}
.btn.secondary{background:#283443;color:#fff}
.btn.danger{background:#792d36;color:white}
.btn:active{opacity:.8}
.admin-actions{display:flex;gap:9px;flex-wrap:wrap}
.remove-btn{
  background:#702d36;color:white;border:0;
  padding:6px 9px;border-radius:6px;cursor:pointer;
  font-size:12px;
}
.hidden{display:none!important}
.note{font-size:12px;color:var(--muted);margin-top:10px}
footer{
  margin-top:30px;
  padding:25px 15px;
  text-align:center;
  border-top:1px solid var(--border);
  color:var(--muted);
  font-size:12px;
}
footer strong{color:var(--gold2)}
footer a{color:var(--gold2);text-decoration:none}
.sparkle{
  position:fixed;
  z-index:0;
  pointer-events:none;
  color:rgba(244,217,156,.55);
  animation:twinkle 4s infinite ease-in-out;
}
@keyframes twinkle{
  0%,100%{opacity:.15;transform:scale(.7)}
  50%{opacity:.8;transform:scale(1.2)}
}
main,header,footer{position:relative;z-index:1}
@media(max-width:520px){
  .container{width:calc(100% - 28px)}
  header{padding:27px 0 21px}
  .music-section{padding:15px}
  audio{width:100%}
  .music-section{display:block}
  .music-info{margin-bottom:12px}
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
    <p class="college">Gopabandhu Choudhary Degree College<br>Ramchandrapur, Jajpur, Odisha</p>
  </div>
</header>

<main class="container">

  <!-- MUSIC PLAYER -->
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

  <!-- BUS PHOTO GALLERY -->
  <section class="section">
    <h2 class="section-title">Our Tour Bus</h2>
    <p class="section-desc">A glimpse of the bus for our Sambalpur journey.</p>

    <div class="gallery">
      <div class="photo">
        <img src="PICNICBUS1.png" alt="Tour bus photo 1">
        <p>Bus Gallery — 01</p>
      </div>
      <div class="photo">
        <img src="PICNICBUS2.jpg" alt="Tour bus photo 2">
        <p>Bus Gallery — 02</p>
      </div>
      <div class="photo">
        <img src="PICNICBUS3.jpg" alt="Tour bus photo 3">
        <p>Bus Gallery — 03</p>
      </div>
      <div class="photo">
        <img src="PICNICBUS4.jpg" alt="Tour bus photo 4">
        <p>Bus Gallery — 04</p>
      </div>
    </div>
  </section>

  <!-- TOUR DETAILS -->
  <section class="section">
    <h2 class="section-title">Tour Details</h2>
    <p class="section-desc">Important information about our annual study tour.</p>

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
    <p class="section-desc">Our planned destinations during the study tour.</p>
    <div class="places">
      <div class="place">✦ Samaleswari Temple</div>
      <div class="place">✦ Ghanteswari Temple</div>
      <div class="place">✦ Zero Point</div>
      <div class="place">✦ Nehru Minar</div>
    </div>
  </section>

  <!-- SEAT COUNTER -->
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
        <span>Booked: <strong id="bookedCount">7</strong></span>
        <span>Available: <strong id="availableCount">26</strong></span>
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

  <!-- ADMIN PANEL -->
  <section class="section">
    <h2 class="section-title">Admin Panel</h2>
    <p class="section-desc">Authorized booking management.</p>

    <div class="admin">
      <div id="loginBox">
        <h3>Admin Login</h3>
        <input class="field" type="password" id="adminPassword"
          placeholder="Enter admin password">
        <button class="btn" onclick="login()">Login</button>
        <p class="note">Only authorized administrators should access this section.</p>
      </div>

      <div id="adminPanel" class="hidden">
        <h3>Manage Student Bookings</h3>
        <input class="field" id="studentName"
          type="text" placeholder="Enter student full name">
        <div class="admin-actions">
          <button class="btn" onclick="addStudent()">Add Booking</button>
          <button class="btn secondary" onclick="exportBookings()">Export JSON</button>
          <button class="btn danger" onclick="logout()">Logout</button>
        </div>
        <p class="note">Student serial numbers and seat availability update automatically.</p>
      </div>
    </div>
  </section>

</main>

<footer>
  <p>Made with care for our <strong>Department of Zoology</strong></p>
  <p>Gopabandhu Choudhary Degree College, Ramchandrapur</p>
  <p style="margin-top:10px">Website Designed by <strong>Biraja Prasad Jena</strong></p>
  <p>President, GC College</p>
  <p style="margin-top:8px"><a href="https://instagram.com/liskun01" target="_blank">@liskun01</a></p>
  <p style="margin-top:12px">© 2026 Sambalpur Study Tour</p>
</footer>

<script>
const TOTAL_STUDENT_SEATS = 33;

/* Change this to your own admin password before publishing.
   Note: A password in a public HTML file is not secure. */
const ADMIN_PASSWORD = "CHANGE_THIS_PASSWORD";

const STORAGE_KEY = "zoologyTourStudents";

const initialStudents = [
  "Sudhruti Ray",
  "Sradha Suman Jena",
  "Pramod Kumar Pradhan",
  "Madhusmita Behera",
  "Puja Rani Baral",
  "Smitarani Das",
  "Arpita Sahoo"
];

let students;

try {
  const saved = localStorage.getItem(STORAGE_KEY);
  const parsed = saved ? JSON.parse(saved) : null;
  students = Array.isArray(parsed)
    ? parsed.filter(name => typeof name === "string").slice(0, TOTAL_STUDENT_SEATS)
    : [...initialStudents];
} catch {
  students = [...initialStudents];
}

let isAdmin = false;

function saveStudents(){
  localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
}

function renderStudents(){
  const table = document.getElementById("studentTable");
  table.innerHTML = "";

  students.forEach((name,index)=>{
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
      remove.onclick = ()=>removeStudent(index);
      action.appendChild(remove);
    }

    tr.append(serial,studentName,status,action);
    table.appendChild(tr);
  });

  updateSeats();
}

function updateSeats(){
  const booked = students.length;
  const available = TOTAL_STUDENT_SEATS - booked;

  document.getElementById("bookedCount").textContent = booked;
  document.getElementById("availableCount").textContent = available;

  document.getElementById("progress").style.width =
    (booked / TOTAL_STUDENT_SEATS * 100) + "%";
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
  if(!isAdmin)return;

  const input = document.getElementById("studentName");
  const name = input.value.trim();

  if(!name){
    alert("Please enter a student name.");
    return;
  }

  if(students.length >= TOTAL_STUDENT_SEATS){
    alert("All student seats are booked!");
    return;
  }

  if(students.some(s=>s.toLowerCase()===name.toLowerCase())){
    alert("This student is already on the list.");
    return;
  }

  students.push(name);
  saveStudents();
  input.value = "";
  renderStudents();
}

function removeStudent(index){
  if(!isAdmin)return;

  if(confirm("Remove this student booking?")){
    students.splice(index,1);
    saveStudents();
    renderStudents();
  }
}

function exportBookings(){
  if(!isAdmin)return;

  const data = {
    tour:"Sambalpur Study Tour 2026",
    date:"19 December 2026",
    students:students,
    booked:students.length,
    available:TOTAL_STUDENT_SEATS-students.length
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

renderStudents();

/* Decorative sparkles */
const sparkleContainer = document.getElementById("sparkles");

for(let i=0;i<35;i++){
  const s = document.createElement("span");
  s.className = "sparkle";
  s.textContent = Math.random() > .5 ? "✦" : "✧";
  s.style.left = Math.random()*100 + "vw";
  s.style.top = Math.random()*100 + "vh";
  s.style.fontSize = (8+Math.random()*9) + "px";
  s.style.animationDelay = Math.random()*4 + "s";
  sparkleContainer.appendChild(s);
}
</script>

</body>
</html>
