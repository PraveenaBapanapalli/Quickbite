# QuickBite - Food Delivery Application

A modern, responsive food delivery web application built with **HTML5**, **CSS3**, and **Bootstrap 5**. This project provides a complete user interface for ordering food from multiple restaurants with a smooth and intuitive experience.

## 🎯 Features

### Main Website (index.html)
- **Hero Section**: Attractive landing page with search functionality
- **Featured Dishes Menu**: 8 different food items with badges (Popular, Trending, Best Seller, New, etc.)
- **Popular Restaurants**: 6 restaurant cards with ratings and delivery times
- **Customer Reviews**: 6 customer testimonials with 5-star ratings
- **Why Choose Us**: 4 feature boxes highlighting key benefits
- **Promotional Section**: Special offer banner for new users
- **Responsive Navigation**: Sticky navbar with smooth scrolling

### Authentication Pages
- **Login Page** (login.html): Email/password login with social login options
- **Sign Up Page** (signup.html): User registration with password strength indicator

### Key Functionalities
- ✅ Add to Cart functionality
- ✅ Cart management (view, clear, update quantities)
- ✅ Search dishes by name
- ✅ Filter restaurants
- ✅ Sort by price and rating
- ✅ Promo code validation
- ✅ Delivery time calculation
- ✅ User authentication with local storage
- ✅ Password strength validation
- ✅ Responsive design for all devices

## 📁 Project Structure

```
praveena project/
├── index.html          # Main landing page
├── login.html          # Login page
├── signup.html         # Sign up page
├── styles.css          # Main stylesheet
└── script.js           # JavaScript functionality
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No backend server required (frontend only)

### Installation

1. **Download/Clone the project**
   ```bash
   # Copy all files to your desired location
   ```

2. **Open in Browser**
   - Double-click `index.html` to open in your default browser
   - Or right-click and select "Open with" your preferred browser

3. **No Installation Required**
   - All dependencies (Bootstrap, Bootstrap Icons) are loaded from CDN
   - Works offline after initial load

## 🎨 Design Features

### Color Scheme
- **Primary Color**: `#DC3545` (Red) - Action buttons and highlights
- **Secondary Color**: `#667eea` (Purple) - Gradients and accents
- **Dark Color**: `#2c3e50` (Dark Blue) - Text and headers
- **Light Color**: `#f8f9fa` (Light Gray) - Backgrounds

### Responsive Breakpoints
- **Desktop**: Full layout with all features
- **Tablet** (768px): Optimized 2-column layout
- **Mobile** (576px): Single column with touch-friendly buttons

### Components Used
- Bootstrap 5 Grid System
- Bootstrap Icons (60+ icons)
- Custom CSS animations and transitions
- Flexbox and CSS Grid layouts

## 📝 Usage Guide

### For Users

1. **Browse Dishes & Restaurants**
   - Scroll through featured dishes with prices and badges
   - View popular restaurants with ratings and delivery times

2. **Add Items to Cart**
   - Click "Add" button on any dish
   - Items are saved to cart (using browser session storage)

3. **Create Account**
   - Click "Sign Up" button
   - Fill in required details
   - Password strength indicator guides you
   - Verify you accept terms and conditions

4. **Login**
   - Use your email and password
   - Option to remember me for future visits
   - Social login placeholders available

5. **Use Promo Codes**
   - Valid codes: `QUICKBITE50` (50% off), `QUICKBITE25` (25% off), `WELCOME10` (10% off), `FRIDAY20` (20% off)

### For Developers

#### Add New Dishes
```html
<div class="col-md-6 col-lg-3">
    <div class="dish-card">
        <div class="dish-image">
            <img src="your-image-url" alt="Dish Name">
            <span class="badge bg-success position-absolute">Tag</span>
        </div>
        <div class="dish-info p-3">
            <h5>Dish Name</h5>
            <p class="text-muted small">Description</p>
            <div class="d-flex justify-content-between align-items-center">
                <span class="h5 mb-0">₹Price</span>
                <button class="btn btn-sm btn-danger"><i class="bi bi-cart-plus"></i> Add</button>
            </div>
        </div>
    </div>
</div>
```

#### JavaScript API Reference

**Add to Cart**
```javascript
addToCart(dishName, price);
```

**Apply Promo Code**
```javascript
applyPromoCode('QUICKBITE50'); // Returns discount info or null
```

**Get Cart Summary**
```javascript
getCartSummary(); // Returns { items, itemCount, total }
```

**Search Dishes**
```javascript
searchDishes('pizza'); // Case-insensitive search
```

**Validate Promo Code**
```javascript
validatePromoCode('QUICKBITE50'); // Returns discount percentage or null
```

## 🔧 Customization

### Change Primary Color
Edit `styles.css`:
```css
:root {
    --primary-color: #YOUR-COLOR;
}
```

### Add New Restaurant
Follow the same structure as existing restaurant cards in the "Restaurants Section"

### Modify Delivery Time
Edit `script.js`:
```javascript
function calculateDeliveryTime(restaurantTime) {
    const baseTime = 30; // Change this value
    // ...
}
```

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔐 Security Notes

- **Important**: This is a frontend-only prototype
- User data is stored in browser's localStorage (not secure for real apps)
- Passwords are not hashed (use proper backend authentication in production)
- All form validations are client-side only

## 📊 Performance

- **Lightweight**: ~150KB total (including CDN resources)
- **Fast Loading**: Optimized images and lazy loading ready
- **Smooth Animations**: Hardware-accelerated CSS transforms
- **Mobile Optimized**: Touch-friendly buttons and responsive layout

## 🎯 Future Enhancements

- [ ] Backend API integration
- [ ] Real payment gateway
- [ ] Order tracking system
- [ ] User profile management
- [ ] Wishlist/Favorites feature
- [ ] Real-time notifications
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Accessibility (WCAG) improvements

## 📄 File Descriptions

### index.html (250 lines)
Main landing page with:
- Navigation bar with sticky positioning
- Hero section with search
- 8 featured dishes with cards
- 4 feature highlights
- 6 popular restaurants
- 6 customer reviews
- Promotional banner
- Complete footer with links

### styles.css (450 lines)
Comprehensive styling with:
- CSS variables for colors
- Responsive grid layouts
- Card hover animations
- Gradient backgrounds
- Mobile-first approach
- Smooth transitions
- Custom scrollbar styling

### script.js (280 lines)
Interactive functionality:
- Cart management system
- Search and filter functions
- Promo code validation
- Smooth scroll behavior
- Form validation helpers
- Local storage integration
- Notification system

### login.html (180 lines)
Authentication interface:
- Email/password form
- Remember me checkbox
- Forgot password link
- Social login buttons
- Form validation
- User feedback alerts

### signup.html (220 lines)
Registration interface:
- Full name, phone, email input
- Password strength indicator
- Address field
- Terms & conditions checkbox
- Real-time password validation
- Social signup options

## 🤝 Contributing

Feel free to fork, modify, and improve this project. It's perfect for:
- Learning web development
- Portfolio projects
- Practice with HTML/CSS/Bootstrap
- Starting point for real food delivery app

## 📞 Support

For issues or suggestions, please refer to the code comments throughout the project.

## 📄 License

This project is open source and available for educational purposes.

---

**Made with ❤️ using HTML5, CSS3, and Bootstrap 5**

Last Updated: December 2025
