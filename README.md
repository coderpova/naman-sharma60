# naman-sharma60
this is my 17th repository
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zepto Style UI</title>
    <style>
        :root {
            --zepto-purple: #3d0075;
            --zepto-pink: #ff3269;
            --bg-light: #f3f4f6;
            --text-dark: #1a1a1a;
            --white: #ffffff;
        }

        body {
            font-family: 'Inter', -apple-system, sans-serif;
            background-color: var(--white);
            margin: 0;
            color: var(--text-dark);
        }

        /* Top Header */
        header {
            background-color: var(--zepto-purple);
            color: white;
            padding: 12px 20px;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .header-content {
            display: flex;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            gap: 15px;
        }

        .brand { font-weight: 800; font-size: 26px; letter-spacing: -1px; }
        
        .delivery-info { flex: 1; font-size: 14px; }
        .delivery-info b { display: block; font-size: 16px; color: #ffeb3b; }

        .search-container {
            flex: 2;
            background: white;
            border-radius: 10px;
            padding: 10px 15px;
            color: #888;
            font-size: 14px;
        }

        /* Section Layout */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        h2 { font-size: 20px; margin-bottom: 15px; }

        /* Product Grid */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            gap: 20px;
        }

        .product-card {
            border: 1px solid #f0f0f0;
            border-radius: 12px;
            padding: 12px;
            transition: box-shadow 0.2s;
        }

        .product-card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.05); }

        .image-box {
            width: 100%;
            height: 120px;
            background: #f9f9f9;
            border-radius: 8px;
            margin-bottom: 10px;
            overflow: hidden;
        }

        .image-box iframe { width: 100%; height: 100%; border: none; }

        .time-tag {
            font-size: 10px;
            color: var(--zepto-pink);
            font-weight: 700;
            margin-bottom: 5px;
            display: block;
        }

        .product-name { font-size: 14px; font-weight: 500; height: 38px; overflow: hidden; }
        
        .price-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
        }

        .price { font-weight: 700; font-size: 16px; }

        .add-btn {
            border: 1px solid var(--zepto-pink);
            color: var(--zepto-pink);
            background: white;
            padding: 4px 18px;
            border-radius: 6px;
            font-weight: 700;
            font-size: 12px;
            cursor: pointer;
        }

        .add-btn:hover { background: var(--zepto-pink); color: white; }

    </style>
</head>
<body>

    <header>
        <div class="header-content">
            <div class="brand">zepto</div>
            <div class="delivery-info">
                Delivering to <b>Dadri, G.B. Nagar</b>
                10 Mins
            </div>
            <div class="search-container">Search for "Batteries" or "ICs"</div>
        </div>
    </header>

    <div class="container">
        <h2>Electronics Essentials</h2>
        
        <div class="product-grid">
            <div class="product-card">
                <span class="time-tag">9 MINS</span>
                <div class="image-box">
                    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ?controls=0"></iframe>
                </div>
                <div class="product-name">NE555 Timer IC (8-Pin DIP)</div>
                <div class="price-row">
                    <span class="price">₹12</span>
                    <button class="add-btn">ADD</button>
                </div>
            </div>

            <div class="product-card">
                <span class="time-tag">7 MINS</span>
                <div class="image-box">
                    <iframe src="https://www.youtube.com/embed/377pxMNUTwo?controls=0"></iframe>
                </div>
                <div class="product-name">9V Battery for Projects</div>
                <div class="price-row">
                    <span class="price">₹45</span>
                    <button class="add-btn">ADD</button>
                </div>
            </div>
        </div>
    </div>

</body>
</html>
