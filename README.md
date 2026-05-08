<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Auth Portal</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            height: 100vh;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            position: relative;
        }

        /* Heart animations */
        .heart {
            position: absolute;
            font-size: 8rem;
            color: #10b981;
            opacity: 0.8;
            animation: float 6s ease-in-out infinite;
        }

        .heart.top-right {
            top: 15%;
            right: 10%;
            transform: rotate(-15deg);
        }

        .heart.bottom-right {
            bottom: 20%;
            right: 15%;
            transform: rotate(15deg);
            animation-delay: -3s;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(-15deg); }
            50% { transform: translateY(-20px) rotate(-15deg); }
        }

        .container {
            text-align: center;
            background: rgba(255, 255, 255, 0.95);
            padding: 3rem 2rem;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            max-width: 400px;
            width: 90%;
        }

        h1 {
            font-size: 2.5rem;
            color: #1f2937;
            margin-bottom: 2rem;
            font-weight: 300;
        }

        .btn {
            display: block;
            width: 100%;
            padding: 1rem 2rem;
            margin: 1rem 0;
            font-size: 1.2rem;
            font-weight: 600;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            text-align: center;
        }

        .btn-login {
            background: linear-gradient(45deg, #10b981, #059669);
            color: white;
            box-shadow: 0 10px 25px rgba(16, 185, 129, 0.4);
        }

        .btn-login:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(16, 185, 129, 0.6);
        }

        .btn-signup {
            background: linear-gradient(45deg, #3b82f6, #1d4ed8);
            color: white;
            box-shadow: 0 10px 25px rgba(59, 130, 246, 0.4);
        }

        .btn-signup:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(59, 130, 246, 0.6);
        }

        /* Login Page Styles */
        .form-container {
            max-width: 400px;
            width: 90%;
            margin: 0 auto;
            padding: 2rem;
        }

        .form-group {
            margin-bottom: 1.5rem;
            text-align: left;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #374151;
            font-weight: 500;
        }

        .form-group input {
            width: 100%;
            padding: 1rem;
            border: 2px solid #e5e7eb;
            border-radius: 12px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus {
            outline: none;
            border-color: #10b981;
            box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.1);
        }

        .back-btn {
            background: rgba(255, 255, 255, 0.9);
            color: #6b7280;
            border: 2px solid #e5e7eb;
            margin-bottom: 1rem;
        }

        .back-btn:hover {
            background: #f9fafb;
            color: #374151;
        }

        .submit-btn {
            background: linear-gradient(45deg, #10b981, #059669);
            color: white;
            font-size: 1.1rem;
            font-weight: 600;
            box-shadow: 0 10px 25px rgba(16, 185, 129, 0.4);
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 35px rgba(16, 185, 129, 0.6);
        }
    </style>
</head>
<body>
    <!-- Main Page -->
    <div id="main-page">
        <div class="heart top-right">💚</div>
        <div class="heart bottom-right">💚</div>
        
        <div class="container">
            <h1>Welcome</h1>
            <a href="#login-page" class="btn btn-login" onclick="showPage('login-page')">Login</a>
            <a href="#signup-page" class="btn btn-signup" onclick="showPage('signup-page')">Sign Up</a>
        </div>
    </div>

    <!-- Login Page -->
    <div id="login-page" class="page hidden">
        <div class="form-container">
            <a href="#" class="btn back-btn" onclick="showPage('main-page')">← Back</a>
            <h2 style="text-align: center; margin-bottom: 2rem; color: #1f2937;">Login</h2>
            
            <form>
                <div class="form-group">
                    <label for="login-email">Email</label>
                    <input type="email" id="login-email" required>
                </div>
                <div class="form-group">
                    <label for="login-password">Password</label>
                    <input type="password" id="login-password" required>
                </div>
                <button type="submit" class="btn btn-login submit-btn w-100">Login</button>
            </form>
        </div>
    </div>

    <!-- Signup Page -->
    <div id="signup-page" class="page hidden">
        <div class="form-container">
            <a href="#" class="btn back-btn" onclick="showPage('main-page')">← Back</a>
            <h2 style="text-align: center; margin-bottom: 2rem; color: #1f2937;">Sign Up</h2>
            
            <form>
                <div class="form-group">
                    <label for="signup-name">Full Name</label>
                    <input type="text" id="signup-name" required>
                </div>
                <div class="form-group">
                    <label for="signup-email">Email</label>
                    <input type="email" id="signup-email" required>
                </div>
                <div class="form-group">
                    <label for="signup-password">Password</label>
                    <input type="password" id="signup-password" required>
                </div>
                <button type="submit" class="btn btn-login submit-btn w-100">Sign Up</button>
            </form>
        </div>
    </div>

    <script>
        function showPage(pageId) {
            // Hide all pages
            const pages = document.querySelectorAll('.page, #main-page');
            pages.forEach(page => {
                page.classList.add('hidden');
            });
            
            // Show selected page
            document.getElementById(pageId).classList.remove('hidden');
            
            // Smooth scroll to top
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Form submissions (demo)
        document.querySelectorAll('form').forEach(form => {
            form.addEventListener('submit', function(e) {
                e.preventDefault();
                alert('Form submitted! (Demo)');
            });
        });
    </script>

    <style>
        .hidden {
            display: none !important;
        }
        
        .page {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 2rem 1rem;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }
    </style>
</body>
</html>
