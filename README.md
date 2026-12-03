# Dribble
Case Study: Dribble Clone
Date:
AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.

DESIGN STEPS:
Step 1:
Clone the repository from GitHub.

Step 2:
Create Django Admin project.

Step 3:
Create a New App under the Django Admin project.

Step 4:
Design a navigation bar with links: Inspiration, Find Work, Learn Design, Go Pro, Sign In, Sign Up.

Step 5:
Add a catchy headline with a search bar.

Step 6:
Use <div> containers for each dribbble shot thumbnail.

Step 7:
Include designer name and likes count below each image.

Step 8:
Include text like “Find your next design inspiration” with a button (“Join Dribbble” or “Explore”).

Step 9:
Create a footer with your name and register number.

Step 10:
Publish the website in the LocalHost.

PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dribbble Clone</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-light bg-white">
        <div class="container">
            <a class="navbar-brand fw-bold text-danger fs-3" href="#">dribbble</a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse" data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">
                <ul class="navbar-nav me-auto ms-3">
                    <li class="nav-item">
                        <a class="nav-link" href="#">Explore</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Hire a Designer</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Find Jobs</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Blog</a>
                    </li>
                </ul>

                <a href="#" class="btn btn-outline-dark me-2">Log in</a>
                <a href="#" class="btn btn-danger rounded-pill">Sign up</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="container text-center py-5">
        <span class="badge bg-warning text-dark mb-3">
            Discover Creative Work
        </span>

        <h1 class="display-4 fw-bold">
            Discover the World's <br>
            Top Designers
        </h1>

        <p class="text-secondary mt-3">
            Explore creative designs, find inspiration and connect
            with talented designers around the world.
        </p>

        <div class="row justify-content-center mt-4">
            <div class="col-md-7">
                <div class="input-group">
                    <input type="text" class="form-control rounded-start-pill"
                        placeholder="Search for designs...">
                    <button class="btn btn-danger rounded-end-pill">
                        Search
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Category Section -->
    <section class="container text-center mb-5">
        <h3 class="fw-bold mb-4">Explore Categories</h3>

        <div class="d-flex flex-wrap justify-content-center gap-2">
            <button class="btn btn-outline-secondary rounded-pill">All</button>
            <button class="btn btn-outline-secondary rounded-pill">Web Design</button>
            <button class="btn btn-outline-secondary rounded-pill">UI/UX</button>
            <button class="btn btn-outline-secondary rounded-pill">Animation</button>
            <button class="btn btn-outline-secondary rounded-pill">Branding</button>
            <button class="btn btn-outline-secondary rounded-pill">Illustration</button>
        </div>
    </section>

    <!-- Popular Designs Section -->
    <section class="container mb-5">
        <h3 class="fw-bold mb-4">Popular Designs</h3>

        <div class="row g-4">

            <div class="col-sm-6 col-lg-3">
                <div class="card border-0 shadow-sm">
                    <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=500"
                        class="card-img-top" alt="Web Design">
                    <div class="card-body">
                        <h5 class="card-title">Website Design</h5>
                        <p class="card-text text-secondary">
                            Modern and creative website layouts.
                        </p>
                        <span class="badge bg-danger">Web Design</span>
                    </div>
                </div>
            </div>

            <div class="col-sm-6 col-lg-3">
                <div class="card border-0 shadow-sm">
                    <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=500"
                        class="card-img-top" alt="Creative Design">
                    <div class="card-body">
                        <h5 class="card-title">Creative Branding</h5>
                        <p class="card-text text-secondary">
                            Beautiful branding and graphic designs.
                        </p>
                        <span class="badge bg-primary">Branding</span>
                    </div>
                </div>
            </div>

            <div class="col-sm-6 col-lg-3">
                <div class="card border-0 shadow-sm">
                    <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?w=500"
                        class="card-img-top" alt="UI Design">
                    <div class="card-body">
                        <h5 class="card-title">Mobile UI Design</h5>
                        <p class="card-text text-secondary">
                            Simple and attractive mobile interfaces.
                        </p>
                        <span class="badge bg-success">UI/UX</span>
                    </div>
                </div>
            </div>

            <div class="col-sm-6 col-lg-3">
                <div class="card border-0 shadow-sm">
                    <img src="https://images.unsplash.com/photo-1557683316-973673baf926?w=500"
                        class="card-img-top" alt="Illustration">
                    <div class="card-body">
                        <h5 class="card-title">Digital Artwork</h5>
                        <p class="card-text text-secondary">
                            Colorful illustrations and artwork.
                        </p>
                        <span class="badge bg-warning text-dark">Art</span>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Call to Action Section -->
    <section class="container text-center bg-light rounded-4 py-5 mb-5">
        <h2 class="fw-bold">Share Your Creative Work</h2>
        <p class="text-secondary">
            Join a community of designers and showcase your talent.
        </p>
        <a href="#" class="btn btn-danger rounded-pill px-4">
            Get Started
        </a>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-4">
        <h4 class="fw-bold">dribbble</h4>
        <p>Discover creativity. Share inspiration.</p>
        <hr class="mx-auto w-50">
        <p class="mb-0">
            Created by R S Sashwath | © 2026 All Rights Reserved
        </p>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```
OUTPUT:




<img width="795" height="659" alt="image" src="https://github.com/user-attachments/assets/6cbe5960-aea2-4dd6-b816-d49e81c4c792" />





<img width="788" height="662" alt="image" src="https://github.com/user-attachments/assets/aae7a0e0-44c3-41d9-b3da-0326b741ea7e" />





RESULT:
The project for responsive web design in creating a clone of dribble.com is completed successfully.
