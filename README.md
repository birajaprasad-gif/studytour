
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sambalpur Study Tour 2026 | Zoology Department</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--gold:#d8b46a;--bg:#090b10;--card:#151821}
body{background:var(--bg);color:#fff;font-family:Arial,sans-serif;line-height:1.6}
header{text-align:center;padding:55px 15px;background:linear-gradient(140deg,#272016,#090b10);border-bottom:1px solid #65502e}
.tag{color:var(--gold);letter-spacing:3px;font-size:11px;font-weight:bold}
h1{font-family:Georgia,serif;color:var(--gold);font-size:clamp(30px,7vw,50px);line-height:1.2;margin:18px 0}
header p{color:#ccc}
.container{max-width:950px;margin:auto;padding:22px 15px}
h2{color:var(--gold);font-family:Georgia,serif;font-size:24px;margin:32px 0 16px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:var(--card);border:1px solid #30333c;border-radius:13px;padding:18px}
.number{font-size:32px;color:var(--gold);font-weight:bold}
.small{color:#a7aab3;font-size:13px}
.progress{height:10px;background:#30333b;border-radius:20px;overflow:hidden;margin:15px 0}
.progress span{display:block;height:100%;background:var(--gold);transition:.3s}
.destination{background:var(--card);padding:15px;margin:12px 0;border-left:3px solid var(--gold);border-radius:8px}
.destination h3{color:var(--gold)}
.info p{padding:5px 0}
.info strong{color:var(--gold)}
.table-wrap{overflow-x:auto;background:var(--card);padding:8px;border-radius:12px}
table{width:100%;border-collapse:collapse;min-width:400px}
th,td{text-align:left;padding:12px;border-bottom:1px solid #30333b;font-size:14px}
th{color:var(--gold)}
.status{color:#70d99b;font-weight:bold;font-size:12px}
button{border:0;padding:11px 15px;border-radius:7px;background:var(--gold);font-weight:bold;cursor:pointer;margin:5px 3px}
.secondary{background:#343946;color:white}
.danger{background:#a43c3c;color:white}
input{width:100%;padding:12px;margin:8px 0;background:#090b10;border:1px solid #414653;border-radius:8px;color:white}
.admin{background:var(--card);border:1px solid #65502e;padding:20px;border-radius:13px;margin-top:35px}
.hidden{display:none}
footer{text-align:center;padding:35px 15px;margin-top:35px;border-top:1px solid #3a3428;color:#aaa;font-size:13px}
footer strong{color:var(--gold)}
a{color:var(--gold)}
.note{font-size:12px;color:#aaa;margin-top:12px}
@media(max-width:450px){.number{font-size:27px}.card{padding:13px}}
</style>
</head>

<body>

<header>
<div class="tag">DEPARTMENT OF ZOOLOGY</div>
<h1>SAMBALPUR<br>STUDY TOUR 2026</h1>
<p>Gopabandhu Choudhary Degree College</p>
<p>Ramchandrapur, Jajpur, Odisha</p>
<br>
<div class="tag">19 DECEMBER 2026</div>
</header>

<main class="container">

<h2>Tour Overview</h2>
<div class="grid">
<div class="card"><div class="number">41</div><div class="small">Total Seats</div></div>
<div class="card"><div class="number">8</div><div class="small">Lecturers & Staff Reserved</div></div>
<div class="card"><div class="number" id="booked">7</div><div class="small">Students Booked</div></div>
<div class="card"><div class="number" id="available">26</div><div class="small">Student Seats Available</div></div>
</div>

<h2>Student Seat Availability</h2>
<div class="card">
<div style="display:flex;justify-content:space-between">
<strong>Booking Progress</strong>
<strong id="percentage" style="color:var(--gold)">21%</strong>
</div>
<div class="progress"><span id="progress"></span></div>
<p class="small" id="progressText"></p>
</div>

<h2>Places to Visit</h2>
<div class="destination"><h3>01. Samaleswari Temple</h3><p class="small">A sacred destination dedicated to Maa Samaleswari.</p></div>
<div class="destination"><h3>02. Ghanteswari Temple</h3><p class="small">A famous spiritual destination of Odisha.</p></div>
<div class="destination"><h3>03. Zero Point</h3><p class="small">A scenic destination included in our tour.</p></div>
<div class="destination"><h3>04. Nehru Minar</h3><p class="small">An important sightseeing destination.</p></div>

<h2>Student Booking Register</h2>
<div class="card" style="margin-bottom:12px">
<strong>Confirmed Student List</strong>
<p class="small">Serial numbers update automatically.</p>
</div>
<div class="table-wrap">
<table>
<thead><tr><th>Sl. No.</th><th>Student Name</th><th>Status</th><th id="actionHeader" class="hidden">Action</th></tr></thead>
<tbody id="studentList"></tbody>
</table>
</div>

<h2>Tour Information</h2>
<div class="card info">
<p><strong>Tour Date:</strong> 19 December 2026</p>
<p><strong>Departure Date:</strong> 18 December 2026</p>
<p><strong>Departure Time:</strong> 5:00 PM – 10:00 PM</p>
<p><strong>Destination:</strong> Sambalpur, Odisha</p>
<p><strong>Tour Fee:</strong> ₹1,400 per student</p>
<p><strong>Total Seats:</strong> 41</p>
<p><strong>Staff Reserved:</strong> 8</p>
<p><strong>Student Seats:</strong> 33</p>
</div>

<div class="admin">
<h2 style="margin-top:0">Admin Panel</h2>
<p class="small">Only authorised administrator can manage bookings.</p>

<div id="loginArea">
<input type="password" id="password" placeholder="Enter Admin Password">
<button onclick="login()">Login</button>
</div>

<div id="adminArea" class="hidden">
<p style="color:#70d99b">Admin access granted.</p>
<input id="studentName" placeholder="Enter student's full name">
<button onclick="addStudent()">+ Add Student</button>
<button class="secondary" onclick="exportData()">Export Booking Data</button>
<button class="danger" onclick="logout()">Logout</button>
<p class="note">Use Remove beside a student's name to cancel a booking.</p>
</div>
<p class="note">Changes are saved in this browser. Export your data regularly.</p>
</div>

</main>

<footer>
<p>Organised by</p>
<strong>DEPARTMENT OF ZOOLOGY</strong>
<p>Gopabandhu Choudhary Degree College</p>
<br>
<p>Website Designed & Developed by</p>
<strong>Biraja Prasad Jena</strong>
<p>President, GC College</p>
<br>
<p>Instagram:
<a href="https://instagram.com/liskun01" target="_blank">@liskun01</a>
</p>
<br>
<p>© 2026 | Sambalpur Study Tour</p>
</footer>

<script>
const ADMIN_PASSWORD = "Liskun@#012";

const originalStudents = [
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
 const saved = localStorage.getItem("zoologyTourStudents");
 students = saved ? JSON.parse(saved) : [...originalStudents];
 if (!Array.isArray(students) || students.length > 33 ||
 students.some(s => typeof s !== "string")) {
  students = [...originalStudents];
 }
} catch(e) {
 students = [...originalStudents];
}

function saveData() {
 localStorage.setItem("zoologyTourStudents", JSON.stringify(students));
}

function updateWebsite() {
 const booked = students.length;
 const available = 33 - booked;
 const percentage = booked / 33 * 100;

 document.getElementById("booked").textContent = booked;
 document.getElementById("available").textContent = available;
 document.getElementById("percentage").textContent = Math.round(percentage) + "%";
 document.getElementById("progress").style.width = percentage + "%";
 document.getElementById("progressText").textContent =
 booked + " out of 33 student seats booked. " + available + " available.";

 const list = document.getElementById("studentList");
 list.innerHTML = "";

 const admin = sessionStorage.getItem("tourAdmin") === "yes";
 document.getElementById("actionHeader").classList.toggle("hidden", !admin);

 students.forEach((name, index) => {
  const tr = document.createElement("tr");

  const serial = document.createElement("td");
  serial.textContent = index + 1;

  const student = document.createElement("td");
  student.textContent = name;

  const status = document.createElement("td");
  status.className = "status";
  status.textContent = "BOOKED";

  tr.append(serial, student, status);

  if (admin) {
   const action = document.createElement("td");
   const btn = document.createElement("button");
   btn.className = "danger";
   btn.textContent = "Remove";
   btn.onclick = () => removeStudent(index);
   action.appendChild(btn);
   tr.appendChild(action);
  }

  list.appendChild(tr);
 });
}

function login() {
 const entered = document.getElementById("password").value;

 if (entered === ADMIN_PASSWORD) {
  sessionStorage.setItem("tourAdmin", "yes");
  document.getElementById("loginArea").classList.add("hidden");
  document.getElementById("adminArea").classList.remove("hidden");
  document.getElementById("password").value = "";
  updateWebsite();
 } else {
  alert("Incorrect password!");
 }
}

function logout() {
 sessionStorage.removeItem("tourAdmin");
 document.getElementById("loginArea").classList.remove("hidden");
 document.getElementById("adminArea").classList.add("hidden");
 updateWebsite();
}

function addStudent() {
 if (sessionStorage.getItem("tourAdmin") !== "yes") return;

 const input = document.getElementById("studentName");
 const name = input.value.trim();

 if (!name) return alert("Enter a student name.");
 if (students.length >= 33) return alert("All 33 student seats are booked!");
 if (students.some(s => s.toLowerCase() === name.toLowerCase()))
  return alert("Student already booked!");

 students.push(name);
 saveData();
 input.value = "";
 updateWebsite();
 alert("Student booking added successfully!");
}

function removeStudent(index) {
 if (sessionStorage.getItem("tourAdmin") !== "yes") return;

 if (confirm("Remove " + students[index] + " from the booking list?")) {
  students.splice(index, 1);
  saveData();
  updateWebsite();
 }
}

function exportData() {
 if (sessionStorage.getItem("tourAdmin") !== "yes") return;

 const data = {
  department: "Department of Zoology",
  college: "Gopabandhu Choudhary Degree College",
  tourDate: "19 December 2026",
  departureDate: "18 December 2026",
  fee: 1400,
  totalSeats: 41,
  staffReserved: 8,
  studentCapacity: 33,
  students: students,
  availableSeats: 33 - students.length
 };

 const blob = new Blob([JSON.stringify(data, null, 2)], {
  type: "application/json"
 });

 const url = URL.createObjectURL(blob);
 const a = document.createElement("a");
 a.href = url;
 a.download = "Sambalpur-Tour-Bookings.json";
 a.click();
 URL.revokeObjectURL(url);
}

updateWebsite();
</script>

</body>
</html>
