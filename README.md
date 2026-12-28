<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thai-fit | إدارة الأكاديمية</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f3f5f9;color:#202b3c}
header{background:#111827;color:white;padding:22px;text-align:center}
header h1{margin:0;color:#f5bd32;font-size:28px}
header p{margin:8px 0 0;color:#ddd}
.container{max-width:1100px;margin:25px auto;padding:15px}
nav{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:20px}
button{border:0;padding:12px 18px;border-radius:9px;cursor:pointer;font-weight:bold}
nav button{background:#e2e8f0;color:#263449}
nav button.active,.primary{background:#e5ad25;color:#111}
.card{background:white;padding:20px;border-radius:13px;margin-bottom:18px;box-shadow:0 3px 12px #0000000d}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px}
.stat{text-align:center;background:white;padding:20px;border-radius:12px}
.stat strong{display:block;font-size:30px;color:#d49b12;margin-top:10px}
h2{margin-top:0}
input,select{width:100%;padding:12px;margin:7px 0 14px;border:1px solid #ddd;border-radius:8px;font-size:15px}
label{font-weight:bold}
form{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:5px 15px}
.form-action{grid-column:1/-1}
table{width:100%;border-collapse:collapse;min-width:600px}
th,td{padding:12px;border-bottom:1px solid #eee;text-align:right}
th{background:#f7f7f7}
.table-wrap{overflow-x:auto}
.danger{background:#fee2e2;color:#b91c1c;padding:8px 12px}
.success{color:#16803c;font-weight:bold}
.muted{color:#777}
.section{display:none}
.section.active{display:block}
footer{text-align:center;padding:25px;color:#777}
@media(max-width:600px){
.container{padding:10px}
header h1{font-size:23px}
nav button{flex:1;padding:10px 5px;font-size:13px}
.card{padding:14px}
}
</style>
</head>
<body>

<header>
<h1>🏆 Thai-fit Academy</h1>
<p>نظام إدارة الأكاديمية</p>
</header>

<div class="container">

<nav>
<button class="active" onclick="showSection('home',this)">الرئيسية</button>
<button onclick="showSection('students',this)">الطلاب</button>
<button onclick="showSection('trainers',this)">المدربون</button>
<button onclick="showSection('subscriptions',this)">الاشتراكات</button>
<button onclick="showSection('attendance',this)">الحضور والغياب</button>
</nav>

<section id="home" class="section active">
<div class="card">
<h2>مرحباً بك في Thai-fit 👋</h2>
<p>نظام متكامل لتنظيم وإدارة الأكاديمية والطلاب والمدربين.</p>
</div>
<div class="stats">
<div class="stat">👨‍🎓 الطلاب<strong id="studentCount">0</strong></div>
<div class="stat">🥋 المدربون<strong id="trainerCount">0</strong></div>
<div class="stat">💳 الاشتراكات<strong id="subscriptionCount">0</strong></div>
<div class="stat">✅ الحضور<strong id="attendanceCount">0</strong></div>
</div>
</section>

<section id="students" class="section">
<div class="card">
<h2>➕ تسجيل طالب جديد</h2>
<form id="studentForm">
<div>
<label>اسم الطالب</label>
<input id="studentName" required placeholder="اسم الطالب">
</div>
<div>
<label>رقم الهاتف</label>
<input id="studentPhone" type="tel" required placeholder="رقم الهاتف">
</div>
<div>
<label>العمر</label>
<input id="studentAge" type="number" min="1" required placeholder="العمر">
</div>
<div>
<label>نوع الاشتراك</label>
<select id="studentPlan">
<option>شهري</option>
<option>ربع سنوي</option>
<option>سنوي</option>
</select>
</div>
<div class="form-action">
<button class="primary">حفظ الطالب</button>
</div>
</form>
</div>
<div class="card">
<h2>قائمة الطلاب</h2>
<div class="table-wrap">
<table>
<thead><tr><th>الاسم</th><th>الهاتف</th><th>العمر</th><th>الاشتراك</th><th>حذف</th></tr></thead>
<tbody id="studentsList"></tbody>
</table>
</div>
</div>
</section>

<section id="trainers" class="section">
<div class="card">
<h2>➕ إضافة مدرب</h2>
<form id="trainerForm">
<div>
<label>اسم المدرب</label>
<input id="trainerName" required placeholder="اسم المدرب">
</div>
<div>
<label>رقم الهاتف</label>
<input id="trainerPhone" required placeholder="رقم الهاتف">
</div>
<div>
<label>التخصص</label>
<input id="trainerSpecialty" required placeholder="مثال: تايكوندو">
</div>
<div class="form-action">
<button class="primary">حفظ المدرب</button>
</div>
</form>
</div>
<div class="card">
<h2>قائمة المدربين</h2>
<div class="table-wrap">
<table>
<thead><tr><th>الاسم</th><th>الهاتف</th><th>التخصص</th><th>حذف</th></tr></thead>
<tbody id="trainersList"></tbody>
</table>
</div>
</div>
</section>

<section id="subscriptions" class="section">
<div class="card">
<h2>💳 تسجيل اشتراك</h2>
<form id="subscriptionForm">
<div>
<label>الطالب</label>
<select id="subscriptionStudent" required></select>
</div>
<div>
<label>نوع الاشتراك</label>
<select id="subscriptionType">
<option value="شهري">شهري</option>
<option value="ربع سنوي">ربع سنوي</option>
<option value="سنوي">سنوي</option>
</select>
</div>
<div>
<label>تاريخ البداية</label>
<input id="subscriptionStart" type="date" required>
</div>
<div>
<label>تاريخ الانتهاء</label>
<input id="subscriptionEnd" type="date" required>
</div>
<div class="form-action">
<button class="primary">حفظ الاشتراك</button>
</div>
</form>
</div>
<div class="card">
<h2>قائمة الاشتراكات</h2>
<div class="table-wrap">
<table>
<thead><tr><th>الطالب</th><th>النوع</th><th>البداية</th><th>الانتهاء</th><th>الحالة</th><th>حذف</th></tr></thead>
<tbody id="subscriptionsList"></tbody>
</table>
</div>
</div>
</section>

<section id="attendance" class="section">
<div class="card">
<h2>📋 تسجيل الحضور والغياب</h2>
<form id="attendanceForm">
<div>
<label>الطالب</label>
<select id="attendanceStudent" required></select>
</div>
<div>
<label>التاريخ</label>
<input id="attendanceDate" type="date" required>
</div>
<div>
<label>الحالة</label>
<select id="attendanceStatus">
<option value="حاضر">حاضر</option>
<option value="غائب">غائب</option>
</select>
</div>
<div class="form-action">
<button class="primary">تسجيل الحضور</button>
</div>
</form>
</div>
<div class="card">
<h2>سجل الحضور والغياب</h2>
<div class="table-wrap">
<table>
<thead><tr><th>الطالب</th><th>التاريخ</th><th>الحالة</th><th>حذف</th></tr></thead>
<tbody id="attendanceList"></tbody>
</table>
</div>
</div>
</section>

</div>

<footer>
©️ 2026 Thai-fit Academy | جميع الحقوق محفوظة
</footer>

<script>
const getData = key => {
try {
return JSON.parse(localStorage.getItem(key)) || [];
} catch {
return [];
}
};

let students = getData("thai_students");
let trainers = getData("thai_trainers");
let subscriptions = getData("thai_subscriptions");
let attendance = getData("thai_attendance");

function saveData(){
localStorage.setItem("thai_students",JSON.stringify(students));
localStorage.setItem("thai_trainers",JSON.stringify(trainers));
localStorage.setItem("thai_subscriptions",JSON.stringify(subscriptions));
localStorage.setItem("thai_attendance",JSON.stringify(attendance));
render();
}

function escapeHTML(value){
return String(value ?? "").replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}

function showSection(id,button){
document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
document.getElementById(id).classList.add("active");
button.classList.add("active");
}

function removeItem(type,id){
if(!confirm("هل أنت متأكد من الحذف؟"))return;
if(type==="student"){
students=students.filter(x=>x.id!==id);
subscriptions=subscriptions.filter(x=>x.studentId!==id);
attendance=attendance.filter(x=>x.studentId!==id);
}
if(type==="trainer")trainers=trainers.filter(x=>x.id!==id);
if(type==="subscription")subscriptions=subscriptions.filter(x=>x.id!==id);
if(type==="attendance")attendance=attendance.filter(x=>x.id!==id);
saveData();
}

function studentName(id){
const s=students.find(x=>x.id===id);
return s?s.name:"طالب محذوف";
}

document.getElementById("studentForm").addEventListener("submit",e=>{
e.preventDefault();
students.push({
id:Date.now(),
name:document.getElementById("studentName").value.trim(),
phone:document.getElementById("studentPhone").value.trim(),
age:document.getElementById("studentAge").value,
plan:document.getElementById("studentPlan").value
});
e.target.reset();
saveData();
alert("تم تسجيل الطالب بنجاح");
});

document.getElementById("trainerForm").addEventListener("submit",e=>{
e.preventDefault();
trainers.push({
id:Date.now(),
name:document.getElementById("trainerName").value.trim(),
phone:document.getElementById("trainerPhone").value.trim(),
specialty:document.getElementById("trainerSpecialty").value.trim()
});
e.target.reset();
saveData();
alert("تم إضافة المدرب بنجاح");
});

document.getElementById("subscriptionForm").addEventListener("submit",e=>{
e.preventDefault();
const studentId=Number(document.getElementById("subscriptionStudent").value);
if(!students.some(s=>s.id===studentId)){
alert("سجل الطالب أولاً");
return;
}
const start=document.getElementById("subscriptionStart").value;
const end=document.getElementById("subscriptionEnd").value;
if(end<start){
alert("تاريخ الانتهاء يجب أن يكون بعد البداية");
return;
}
subscriptions.push({
id:Date.now(),
studentId,
type:document.getElementById("subscriptionType").value,
start,end
});
e.target.reset();
saveData();
alert("تم حفظ الاشتراك");
});

document.getElementById("attendanceForm").addEventListener("submit",e=>{
e.preventDefault();
const studentId=Number(document.getElementById("attendanceStudent").value);
if(!students.some(s=>s.id===studentId)){
alert("سجل الطالب أولاً");
return;
}
attendance.push({
id:Date.now(),
studentId,
date:document.getElementById("attendanceDate").value,
status:document.getElementById("attendanceStatus").value
});
e.target.reset();
document.getElementById("attendanceDate").value=new Date().toISOString().slice(0,10);
saveData();
alert("تم تسجيل الحالة");
});

function render(){
document.getElementById("studentCount").textContent=students.length;
document.getElementById("trainerCount").textContent=trainers.length;
document.getElementById("subscriptionCount").textContent=subscriptions.length;
document.getElementById("attendanceCount").textContent=
attendance.filter(a=>a.status==="حاضر").length;

document.getElementById("studentsList").innerHTML=students.map(s=>`
<tr>
<td>${escapeHTML(s.name)}</td>
<td>${escapeHTML(s.phone)}</td>
<td>${escapeHTML(s.age)}</td>
<td>${escapeHTML(s.plan)}</td>
<td><button class="danger" onclick="removeItem('student',${s.id})">حذف</button></td>
</tr>`).join("") || '<tr><td colspan="5">لا يوجد طلاب حتى الآن</td></tr>';

document.getElementById("trainersList").innerHTML=trainers.map(t=>`
<tr>
<td>${escapeHTML(t.name)}</td>
<td>${escapeHTML(t.phone)}</td>
<td>${escapeHTML(t.specialty)}</td>
<td><button class="danger" onclick="removeItem('trainer',${t.id})">حذف</button></td>
</tr>`).join("") || '<tr><td colspan="4">لا يوجد مدربون حتى الآن</td></tr>';

const options=students.map(s=>`<option value="${s.id}">${escapeHTML(s.name)}</option>`).join("");
document.getElementById("subscriptionStudent").innerHTML=
'<option value="">اختر الطالب</option>'+options;
document.getElementById("attendanceStudent").innerHTML=
'<option value="">اختر الطالب</option>'+options;

document.getElementById("subscriptionsList").innerHTML=subscriptions.map(s=>{
const expired=s.end<new Date().toISOString().slice(0,10);
return `<tr>
<td>${escapeHTML(studentName(s.studentId))}</td>
<td>${escapeHTML(s.type)}</td>
<td>${escapeHTML(s.start)}</td>
<td>${escapeHTML(s.end)}</td>
<td class="${expired?'':'success'}">${expired?'منتهي':'نشط'}</td>
<td><button class="danger" onclick="removeItem('subscription',${s.id})">حذف</button></td>
</tr>`;
}).join("") || '<tr><td colspan="6">لا توجد اشتراكات</td></tr>';

document.getElementById("attendanceList").innerHTML=attendance.map(a=>`
<tr>
<td>${escapeHTML(studentName(a.studentId))}</td>
<td>${escapeHTML(a.date)}</td>
<td>${a.status==="حاضر"?'✅ حاضر':'❌ غائب'}</td>
<td><button class="danger" onclick="removeItem('attendance',${a.id})">حذف</button></td>
</tr>`).join("") || '<tr><td colspan="4">لا يوجد سجل حضور</td></tr>';
}

document.getElementById("attendanceDate").value=new Date().toISOString().slice(0,10);
render();
</script>

</body>
</html>
