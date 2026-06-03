# online-fashion-show
This is a Webpage created by me for the college project on online fashion show using HTML JavaScript and CSS in the program 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Online Fashion Show</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4f4f4;
}

/* Navigation Bar */
nav{
    background:black;
    color:white;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 40px;
    position:sticky;
    top:0;
}

nav h2{
    color:#ff4081;
}

nav ul{
    display:flex;
    list-style:none;
}

nav ul li{
    margin:0 15px;
}

nav ul li a{
    color:white;
    text-decoration:none;
}

nav ul li a:hover{
    color:#ff4081;
}

#search{
    padding:8px;
    border-radius:5px;
    border:none;
}

/* Hero Section */
.hero{
    height:90vh;
    background:url('https://images.unsplash.com/photo-1529139574466-a303027c1d8b?w=1200')
    center/cover;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    color:white;
    text-align:center;
}

.hero h1{
    font-size:50px;
}

.hero button{
    margin-top:20px;
    padding:12px 25px;
    background:#ff4081;
    border:none;
    color:white;
    cursor:pointer;
    border-radius:5px;
}

/* Sections */
section{
    padding:50px;
}

h2{
    text-align:center;
    margin-bottom:30px;
}

/* Gallery */
.gallery{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
}

.card{
    width:280px;
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
    transition:0.3s;
}

.card:hover{
    transform:scale(1.05);
}

.card img{
    width:100%;
    height:350px;
    object-fit:cover;
}

.card h3{
    text-align:center;
    padding:15px;
}

/* Feedback Form */
form{
    max-width:500px;
    margin:auto;
    display:flex;
    flex-direction:column;
}

form input,
form textarea{
    padding:12px;
    margin:10px 0;
}

form button{
    padding:12px;
    background:black;
    color:white;
    border:none;
    cursor:pointer;
}

/* Footer */
footer{
    background:black;
    color:white;
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<nav>
    <h2>Fashion Show</h2>

    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#trending">Trending</a></li>
        <li><a href="#feedback">Feedback</a></li>
    </ul>

    <input type="text" id="search" placeholder="Search Fashion">
</nav>

<section class="hero" id="home">
    <h1>Online Fashion Show</h1>
    <p>Explore Latest Fashion Trends</p>
    <button onclick="showMessage()">Explore Collection</button>
</section>

<section id="gallery">
    <h2>Fashion Gallery</h2>

    <div class="gallery">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1496747611176-843222e1e57c?w=500">
            <h3>Summer Collection</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=500">
            <h3>Winter Collection</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=500">
            <h3>Party Wear</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=500">
            <h3>Traditional Wear</h3>
        </div>

    </div>
</section>

<section id="trending">
    <h2>Trending Fashion</h2>

    <div class="gallery">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=500">
            <h3>Street Style</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1495385794356-15371f348c31?w=500">
            <h3>Formal Wear</h3>
        </div>

    </div>
</section>

<section id="feedback">
    <h2>Feedback Form</h2>

    <form id="feedbackForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea rows="5" placeholder="Enter Feedback"></textarea>
        <button type="submit">Submit Feedback</button>
    </form>
</section>

<footer>
    <h3>Online Fashion Show Project</h3>
    <p>Created Using HTML, CSS and JavaScript</p>
</footer>

<script>
// Explore Button
function showMessage(){
    alert("Welcome to the Fashion Collection!");
}

// Feedback Form
document.getElementById("feedbackForm")
.addEventListener("submit", function(e){
    e.preventDefault();
    alert("Thank you for your feedback!");
    this.reset();
});

// Search Function
document.getElementById("search")
.addEventListener("keyup", function(){

    let value = this.value.toLowerCase();

    let cards = document.querySelectorAll(".card");

    cards.forEach(card => {

        let text = card.innerText.toLowerCase();

        if(text.includes(value)){
            card.style.display = "block";
        } else {
            card.style.display = "none";
        }

    });

});
</script>

</body>
</html>
