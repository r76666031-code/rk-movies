# rk-movies
A simple movie website created using HTML, CSS, and JavaScript. Users can view movie trailers and browse movies.
<!DOCTYPE html>
<html>
<head>
    <title>RK Movies</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: black;
            color: white;
        }

        /* Navbar */
        .navbar {
            display: flex;
            justify-content: space-between;
            padding: 15px;
            background: black;
        }

        .logo {
            color: red;
            font-size: 22px;
            font-weight: bold;
        }

        .menu a {
            color: white;
            margin-left: 15px;
            text-decoration: none;
        }

        /* Hero */
        .hero {
            background: url('https://via.placeholder.com/800x300') no-repeat center;
            background-size: cover;
            padding: 100px;
            text-align: center;
        }

        .btn {
            padding: 10px 20px;
            background: red;
            border: none;
            color: white;
            cursor: pointer;
        }

        /* Movies */
        .movies {
            padding: 20px;
        }

        .movie-row {
            display: flex;
            overflow-x: auto;
        }

        .movie {
            margin: 10px;
            text-align: center;
        }

        .movie img {
            width: 150px;
            border-radius: 5px;
        }

        iframe {
            margin-top: 10px;
        }

        /* Footer */
        .footer {
            text-align: center;
            padding: 15px;
            background: black;
        }
    </style>
</head>

<body>

<!-- Navbar -->
<div class="navbar">
    <div class="logo">RK Movies</div>
    <div class="menu">
        <a href="#">Home</a>
        <a href="#">Movies</a>
    </div>
</div>

<!-- Hero -->
<div class="hero">
    <h1>Watch Movies 🎬</h1>
    <button class="btn" onclick="showMsg()">Explore</button>
</div>

<!-- Movies Section -->
<div class="movies">
    <h2>Popular Movies</h2>

    <div class="movie-row">

        <div class="movie">
            <img src="https://via.placeholder.com/150">
            <p>Movie 1</p>
            <iframe width="200" height="120"
            src="https://www.youtube.com/embed/dQw4w9WgXcQ">
            </iframe>
        </div>

        <div class="movie">
            <img src="https://via.placeholder.com/150">
            <p>Movie 2</p>
            <iframe width="200" height="120"
            src="https://www.youtube.com/embed/dQw4w9WgXcQ">
            </iframe>
        </div>

        <div class="movie">
            <img src="https://via.placeholder.com/150">
            <p>Movie 3</p>
            <iframe width="200" height="120"
            src="https://www.youtube.com/embed/dQw4w9WgXcQ">
            </iframe>
        </div>

    </div>
</div>

<!-- Footer -->
<div class="footer">
    <p>© 2026 RK Movies</p>
</div>

<script>
function showMsg() {
    alert("Welcome to RK Movies 🔥");
}
</script>

</body>
</html>
