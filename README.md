<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Priyanshu Portfolio</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
scroll-behavior:smooth;
}

body{
background:#000;
color:white;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 10%;
background:#000;
position:fixed;
width:100%;
top:0;
z-index:100;
}

.logo{
font-size:28px;
color:#ff4b4b;
font-weight:bold;
}

nav a{
margin-left:30px;
text-decoration:none;
color:white;
font-size:16px;
transition:0.3s;
}

nav a:hover{
color:#ff4b4b;
}

section{
padding:100px 10%;
min-height:100vh;
}

.hero{
display:flex;
align-items:center;
justify-content:space-between;
}

.hero img{
width:100%;
max-width:400px;
border-radius:20px;
}

.hero-text h1{
font-size:48px;
}

.hero-text span{
color:#ff4b4b;
}

.hero-text p{
margin-top:15px;
line-height:1.6;
max-width:500px;
}

.btn{
margin-top:25px;
padding:12px 30px;
border:2px solid #ff4b4b;
color:#ff4b4b;
background:none;
border-radius:30px;
cursor:pointer;
}

.btn:hover{
background:#ff4b4b;
color:white;
}

.title{
font-size:36px;
margin-bottom:30px;
color:#ff4b4b;
}

.box-container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.box{
background:#111;
padding:30px;
border-radius:10px;
transition:0.3s;
}

.box:hover{
background:#ff4b4b;
color:white;
}

.contact input,
.contact textarea{
width:100%;
padding:12px;
margin-bottom:15px;
background:#111;
border:none;
color:white;
}

.contact input,
.contact textarea{
font-size:16px;
}

footer{
text-align:center;
padding:20px;
background:#111;
}

@media(max-width:768px){

.hero{
flex-direction:column;
text-align:center;
gap:30px;
}

.hero-text h1{
font-size:32px;
}

.hero-text h2{
font-size:22px;
}

}

@media(max-width:768px){

nav{
display:flex;
flex-wrap:wrap;
justify-content:center;
margin-top:10px;
}

nav a{
margin:10px;
font-size:14px;
}

header{
flex-direction:column;
}

}

@media(max-width:768px){

section{
padding:80px 5%;
}

.title{
font-size:28px;
}

}

</style>
</head>

<body>

<header>

<div class="logo">Priyanshu</div>

<nav>
<a href="#home">Home</a>
<a href="#services">Services</a>
<a href="#skills">Skills</a>
<a href="#education">Education</a>
<a href="#experience">Experience</a>
<a href="#contact">Contact</a>
</nav>

</header>


<section id="home" class="hero">

<img src="c:\Users\DELL\Desktop\alex.jpeg">

<div class="hero-text">

<h1>Hi, it's <span>Priyanshu</span></h1>

<h2>I'm a <span>Web Developer</span></h2>

<p>
I am a passionate software developer who loves building clean and efficient digital solutions. Alongside coding, I am also a boxer which teaches discipline and focus.
</p>

<button class="btn">Hire Me</button>

</div>

</section>


<section id="services">

<h2 class="title">Services</h2>

<div class="box-container">

<div class="box">
<h3>Web Developer</h3>
<p>A web developer builds and maintains websites that are fast, responsive, and user-friendly.
   They use technologies like HTML, CSS, JavaScript, and backend tools to create functional web applications.</p>
</div>

<div class="box">
<h3>Frontend Development</h3>
<p>A frontend developer creates the visual and interactive part of websites that users directly interact with.
    They focus on layout, responsiveness, performance, and smooth user experience using HTML, CSS, and JavaScript.</p>
</div>

<div class="box">
<h3>Software Engineer</h3>
<p>A software engineer designs, develops, and maintains software systems to solve real-world problems.
    They apply programming, algorithms, and system design to build scalable and efficient applications.</p>
</div>

<div class="box">
<h3>Digital Marketer</h3>
<p>A digital marketer promotes brands and products using online platforms like search engines, social media, and email marketing.
    Their goal is to increase traffic, engagement, and conversions.</p>
</div>

<div class="box">
<h3>UI/UX Designer</h3>
<p>A UI/UX designer focuses on designing clean and user-friendly interfaces.
    They research user behavior and create layouts that improve usability and overall user experience.</p>
</div>

<div class="box">
<h3>Backend Developer</h3>
<p>A backend developer works on the server side of applications, handling databases, APIs, and business logic.
    They ensure that the system runs securely, efficiently, and can handle large amounts of data.</p>
</div>

<div class="box">
<h3>Data Analyst</h3>
<p>A data analyst collects and analyzes data to find patterns and insights that help businesses make better decisions.
    They use tools like Excel, SQL, and Python to interpret complex data.</p>
</div>

</div>

</section>


<section id="skills">

<h2 class="title">Skills</h2>

<div class="box-container">

<div class="box">HTML</div>
<div class="box">CSS</div>
<div class="box">JavaScript</div>
<div class="box">C++</div>
<div class="box">Java</div>
<div class="box">Digital Marketing</div>
<div class="box">Boxing</div>
<div class="box">Good Communication</div>



</div>

</section>


<section id="education">

<h2 class="title">Education</h2>

<div class="box">

<h3>Secondary School Education (10th)</h3>

<p>Completed Secondary School Education with 74.69%, developing fundamental academic
    and problem-solving skills.</p>
<br><br>
<h3>Higher Secondary Education (12th – Commerce)</h3>

<p>Completed Higher Secondary Education in the Commerce stream with 79.78%,
    building a strong foundation in business studies, economics, and analytical thinking.</p>
<br><br>
    <h3>Bachelor of Computer Applications (BCA)</h3>

    <p>Currently pursuing a Bachelor of Computer Applications with a focus on programming, software development,
        and modern web technologies. Actively building practical skills in coding and web development.</p>
<br><br>
<h3>Diploma in Software Engineering</h3>

<p>Currently enrolled in a professional diploma program to strengthen technical knowledge in programming,
    software development, and real-world project building.</p>
<br><br>
</div>

</section>


<section id="experience">

<h2 class="title">Experience</h2>

<div class="box">

<h3>Web Developer</h3>

<p>Building personal and freelance websites using modern technologies.</p><br><br>

<h3>Networking & IT Support Experience (NSE – 2025)</h3>

<p>Worked for 3 months at NSE (January 2025) where I gained hands-on experience in networking and technical support.<br>
 My responsibilities included IP configuration, desktop installation and setup, changing MAC addresses of Cisco IP phones,<br>
 device troubleshooting, and dismantling hardware components. This experience strengthened my understanding of computer networking and system maintenance.</p>

</div>

</section>


<section id="contact" class="contact">

<h2 class="title">Contact</h2>

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Your Email">

<textarea rows="5" placeholder="Your Message"></textarea>

<button class="btn">Send Message</button>

</section>


<footer>

<p>© 2026 Priyanshu Portfolio</p>

</footer>

</body>
</html>
