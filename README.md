# cleankickss
At CleanKicks, we give your shoes a second life. From sneakers to formals, and every pair in between — we deep clean, restore, and refresh them with expert care and premium products.  No dust, no stains, no dullness — just fresh, crisp kicks ready to flex. Step out confident. Step out clean. CleanKicks — Stay Fresh, Every Step. 💧
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CleanKicks Shoe Cleaning</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; }
        header { background-color: #333; color: white; text-align: center; padding: 20px; }
        .hero { background-color: #e0f7fa; padding: 40px; text-align: center; font-size: 1.2em; }
        nav { background-color: #555; padding: 10px; text-align: center; }
        nav a { color: white; margin: 0 15px; text-decoration: none; }
        section { padding: 20px; max-width: 800px; margin: auto; }
        footer { background-color: #333; color: white; text-align: center; padding: 10px; }
        .service { border: 1px solid #ddd; padding: 10px; margin: 10px 0; background-color: white; }
        form { background-color: white; padding: 20px; border: 1px solid #ddd; }
        label { display: block; margin: 10px 0 5px; }
        input, select, textarea { width: 100%; padding: 8px; margin-bottom: 10px; }
        button { background-color: #007BFF; color: white; padding: 10px; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to CleanKicks Shoe Cleaning</h1>
        <p>Professional shoe cleaning services for all types of footwear.</p>
    </header>
    
    <section class="hero">
        <p>At CleanKicks, we give your shoes a second life.<br>
        From sneakers to formals, and every pair in between — we deep clean, restore, and refresh them with expert care and premium products.<br>
        No dust, no stains, no dullness — just fresh, crisp kicks ready to flex.<br>
        Step out confident. Step out clean.<br>
        CleanKicks — Stay Fresh, Every Step. 💧</p>
    </section>
    
    <nav>
        <a href="#services">Services</a>
        <a href="#pricing">Pricing</a>
        <a href="#pickup-delivery">Pickup & Delivery</a>
        <a href="#order">Order Now</a>
        <a href="#contact">Contact</a>
    </nav>
    
    <section id="services">
        <h2>Our Services</h2>
        <div class="service">
            <h3>1. Deep Cleaning</h3>
            <p>Thorough removal of dirt, stains, and odors from leather, suede, and canvas shoes using premium products.</p>
        </div>
        <div class="service">
            <h3>2. Restoration</h3>
            <p>Repair scuffs, polish, and restore shine to worn-out or damaged shoes for a like-new appearance.</p>
        </div>
        <div class="service">
            <h3>3. Normal Cleaning</h3>
            <p>Standard cleaning to remove surface dirt and refresh your shoes without deep treatment.</p>
        </div>
    </section>
    
    <section id="pricing">
        <h2>Pricing</h2>
        <ul>
            <li>Deep Cleaning: ₹199 per pair</li>
            <li>Restoration: ₹400 per pair</li>
            <li>Normal Cleaning: ₹159 per pair</li>
        </ul>
    </section>
    
    <section id="pickup-delivery">
        <h2>Pickup & Delivery</h2>
        <p>We offer convenient pickup and delivery services to make things easy for you.</p>
        <ul>
            <li><strong>Pickup and Orders:</strong> Monday to Thursday</li>
            <li><strong>Delivery:</strong> Friday to Saturday</li>
        </ul>
        <p>Contact us to schedule your pickup or place an order!</p>
    </section>
    
    <section id="order">
        <h2>Order Now</h2>
        <p>Ready to get your shoes cleaned? Fill out the form below and we'll handle the rest!</p>
        <form action="#" method="post">
            <label for="name">Your Name:</label>
            <input type="text" id="name" name="name" required>
            
            <label for="phone">Phone Number:</label>
            <input type="tel" id="phone" name="phone" required>
            
            <label for="email">Email (optional):</label>
            <input type="email" id="email" name="email">
            
            <label for="service">Select Service:</label>
            <select id="service" name="service" required>
                <option value="">Choose...</option>
                <option value="deep-cleaning">Deep Cleaning - ₹199</option>
                <option value="restoration">Restoration - ₹400</option>
                <option value="normal-cleaning">Normal Cleaning - ₹159</option>
            </select>
            
            <label for="quantity">Number of Pairs:</label>
            <input type="number" id="quantity" name="quantity" min="1" required>
            
            <label for="address">Pickup/Delivery Address:</label>
            <textarea id="address" name="address" rows="3" required></textarea>
            
            <label for="notes">Special Notes (e.g., shoe type or stains):</label>
            <textarea id="notes" name="notes" rows="3"></textarea>
            
            <button type="submit">Submit Order</button>
        </form>
    </section>
    
    <section id="testimonials">
        <h2>Customer Reviews</h2>
        <blockquote>"My sneakers look brand new! Highly recommend." – Jane D.</blockquote>
        <blockquote>"Fast and affordable service." – Mike S.</blockquote>
    </section>
    
    <section id="contact">
        <h2>Contact Us</h2>
        <p>Phone: [Your Phone Number]</p>
        <p>Email: [Your Email]</p>
        <p>Address: [Your Location]</p>
        <form action="#" method="post">
            <label for="name">Name:</label><br>
            <input type="text" id="name" name="name"><br>
            <label for="message">Message:</label><br>
            <textarea id="message" name="message"></textarea><br>
            <input type="submit" value="Send">
        </form>
    </section>
    
    <footer>
        <p>&copy; 2023 CleanKicks. All rights reserved.</p>
    </footer>
</body>
</html>
