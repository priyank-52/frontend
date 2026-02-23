# frontend
<!DOCTYPE html>
<html>
<head>
    <title>Priyank Grocery Store</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #4CAF50, #2E7D32);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .card {
            background: white;
            width: 350px;
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
            padding: 25px;
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .shop-icon {
            font-size: 60px;
        }

        h2 {
            margin: 10px 0;
            color: #2E7D32;
        }

        p {
            color: #555;
            font-size: 14px;
        }

        .btn {
            display: inline-block;
            margin-top: 15px;
            padding: 10px 20px;
            background: #4CAF50;
            color: white;
            text-decoration: none;
            border-radius: 25px;
            transition: 0.3s;
        }

        .btn:hover {
            background: #2E7D32;
        }

        .contact {
            margin-top: 15px;
            font-size: 13px;
            color: #333;
        }
    </style>
</head>
<body>
    
</body>

    <div class="card">
        <div class="shop-icon">🛒</div>
        <h2>Priyank Grocery Store</h2>
        <p>Fresh vegetables, fruits, daily needs, and household items available at best prices.</p>
        
        <a href="#" class="btn">Order Now</a>

        <div class="contact">
            📍 Location: Your City<br>
            📞 Contact: 
        </div>
    </div>

</body>
</html>
