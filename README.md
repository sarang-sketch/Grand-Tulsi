# Hotel Grand Tulsi - Modern Multi-Page Website

A modern, elegant, and fully responsive website for **Hotel Grand Tulsi**, Nanded, Maharashtra.

## 🎯 Features

✅ **Fully Responsive** - Works perfectly on desktop, tablet, and mobile  
✅ **Modern Design** - Clean, elegant UI with smooth animations  
✅ **Multi-Page Structure** - Home, About, Rooms, Dining, Gallery, Events, Contact  
✅ **Interactive Elements** - Booking forms, testimonials slider, image galleries  
✅ **SEO Optimized** - Meta tags, JSON-LD schema, semantic HTML  
✅ **Performance** - Fast loading, optimized images, smooth scroll  
✅ **Accessibility** - Semantic HTML, ARIA labels, keyboard navigation  

---

## 📁 File Structure

```
tulsi/
├── index.html          # Home page
├── about.html          # About Us page
├── rooms.html          # Rooms listing (create based on template)
├── dining.html         # Restaurant & dining info (create based on template)
├── gallery.html        # Photo gallery (create based on template)
├── events.html         # Events & banquets (create based on template)
├── contact.html        # Contact form & map (create based on template)
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── README.md           # This file
└── images/             # Your hotel images (add your photos here)
```

---

## 🚀 Quick Start

1. **Replace all placeholders** marked with `{{PLACEHOLDER}}` throughout the HTML files
2. **Add your hotel images** to the `/images` folder
3. **Update social media links** in the footer
4. **Test the booking form** integration
5. **Deploy** to your web hosting

---

## 📝 Placeholders to Replace

Search for these placeholders across all HTML files and replace with actual values:

### Contact Information
- `{{PHONE}}` - Hotel phone number (e.g., "+91-XXXXXXXXXX")
- `{{EMAIL}}` - Hotel email address
- `{{WHATSAPP}}` - WhatsApp number with country code (e.g., "919876543210")
- `{{WEBSITE}}` - Your official website URL

### Social Media
- `{{FACEBOOK}}` - Facebook page URL
- `{{INSTAGRAM}}` - Instagram profile URL
- `{{YOUTUBE}}` - YouTube channel URL

### Hotel Information
- `{{CHECKIN_TIME}}` - Check-in time (e.g., "2:00 PM")
- `{{CHECKOUT_TIME}}` - Check-out time (e.g., "11:00 AM")
- `{{RESTAURANT_HOURS}}` - Restaurant operating hours (e.g., "7:00 AM - 11:00 PM")
- `{{PRICE}}` - Room pricing (add for each room type)
- `{{DISTANCE}}` - Distances to nearby attractions
- `{{starting_price}}` - Starting price for rooms

---

## 🖼️ Image Guidelines

### Required Images

1. **Hero/Header Images** (1920x1080px)
   - Hotel exterior (day & night)
   - Lobby entrance
   - Pool/amenities

2. **Room Photos** (800x600px minimum)
   - Executive Room
   - Royal Deluxe Room
   - Suite
   - Close-ups of bed, bathroom, amenities

3. **Dining** (800x600px)
   - Restaurant interior
   - Food dishes (at least 6-8 photos)
   - Bar area
   - Breakfast setup

4. **Events/Banquet** (800x600px)
   - Banquet hall (empty & setup)
   - Conference room
   - Wedding/event setup examples

5. **Gallery** (1200x800px)
   - Minimum 20-30 high-quality photos
   - Various aspects of the hotel

### Where to Add Images

Replace placeholder URLs in HTML:
- `https://via.placeholder.com/...` → Your actual image paths
- `src="images/your-image.jpg"`

---

## 🎨 Color Customization

Edit `styles.css` to change the color scheme:

```css
:root {
    --primary-color: #1a5f5f;      /* Main teal/green */
    --primary-dark: #0f3f3f;       /* Darker shade */
    --primary-light: #2a7f7f;      /* Lighter shade */
    --accent-color: #c9a961;       /* Gold accent */
    --accent-dark: #b89551;        /* Darker gold */
}
```

---

## 📱 Additional Pages Needed

Create these pages following the same structure as `index.html` and `about.html`:

### 1. `rooms.html`
- List all room types with photos
- Room specifications (size, bed type, amenities)
- Pricing table
- Booking links

### 2. `dining.html`
- Restaurant overview
- Menu (upload PDF or create HTML menu)
- Food gallery
- Operating hours
- Reservation button

### 3. `gallery.html`
- Photo grid with categories (Rooms, Dining, Events, Exterior)
- Lightbox functionality (already in script.js)
- Filter buttons

### 4. `events.html`
- Banquet hall capacities
- Event packages
- Photo gallery of past events
- Inquiry form
- Downloadable brochures

### 5. `contact.html`
- Contact form (name, email, phone, message, dates)
- Google Maps embed (already in about.html)
- Directions
- FAQ section

---

## 🔧 Technical Setup

### Booking Form Integration

The booking form in `index.html` currently shows an alert. To integrate with a real booking system:

1. **Option A: Third-Party Widget**
   ```html
   <!-- Replace booking form with -->
   <div id="booking-widget"></div>
   <script src="https://booking-service.com/widget.js"></script>
   ```

2. **Option B: Custom Backend**
   ```javascript
   // In script.js, update the booking form handler
   bookingForm.addEventListener('submit', async (e) => {
       e.preventDefault();
       const formData = new FormData(bookingForm);
       
       const response = await fetch('/api/bookings', {
           method: 'POST',
           body: JSON.stringify(Object.fromEntries(formData))
       });
       
       // Handle response
   });
   ```

3. **Option C: Email Integration**
   - Use services like EmailJS, Formspree, or Netlify Forms
   - No backend required

### Contact Form Integration

Similar to booking - use EmailJS or backend API.

### Google Maps API

The embedded map works without API key, but for advanced features:

1. Get API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Replace iframe with Maps JavaScript API
3. Add custom markers and info windows

---

## 📊 SEO & Analytics

### Google Analytics Setup

Add before closing `</head>` tag:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Google Search Console

1. Verify ownership with meta tag or HTML file
2. Submit sitemap.xml
3. Monitor search performance

### Meta Tags (Already Added)

- Title tags for each page
- Meta descriptions
- Open Graph tags for social sharing
- JSON-LD structured data

---

## 🌐 Deployment Options

### Option 1: Netlify (Recommended - FREE)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
cd tulsi
netlify deploy --prod
```

### Option 2: Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd tulsi
vercel --prod
```

### Option 3: GitHub Pages
1. Create GitHub repository
2. Push code to repo
3. Enable Pages in Settings
4. Your site: `https://username.github.io/repo-name`

### Option 4: Traditional Hosting
- Upload via FTP to shared hosting (Hostinger, Bluehost, etc.)
- Point domain to hosting
- Configure SSL certificate

---

## ✅ Pre-Launch Checklist

- [ ] Replace all `{{PLACEHOLDER}}` values
- [ ] Add high-quality hotel images
- [ ] Test booking form
- [ ] Test contact form
- [ ] Verify Google Maps shows correct location
- [ ] Add real room prices
- [ ] Upload menu PDF or create HTML menu
- [ ] Test on mobile devices
- [ ] Check all links work
- [ ] Verify phone/email click-to-call works
- [ ] Add favicon.ico
- [ ] Set up Google Analytics
- [ ] Submit to Google Search Console
- [ ] Test page load speed (use PageSpeed Insights)
- [ ] Verify all social media links
- [ ] Test WhatsApp button
- [ ] Check cross-browser compatibility

---

## 📞 Support & Customization

Need help customizing or adding features?

- **Add New Pages**: Copy structure from existing pages
- **Change Colors**: Edit CSS variables in `styles.css`
- **Add Animations**: Use CSS transitions or animation libraries
- **Integrate Booking System**: Contact your booking provider for widget code
- **Custom Features**: Modify `script.js`

---

## 📄 License

This website template is provided for Hotel Grand Tulsi. Feel free to customize as needed.

---

## 🎉 Features Included

### Home Page
- Hero slider with CTA buttons
- Quick facts section
- About preview
- Featured rooms
- Why choose us
- Booking form
- Testimonials slider
- Footer with all links

### About Page
- Hotel story and mission
- Amenities grid (12+ amenities)
- Location with Google Maps
- Nearby attractions
- Call-to-action section

### Design Features
- Smooth scroll
- Mobile-responsive hamburger menu
- Sticky header with scroll effect
- Fade-in animations on scroll
- Testimonial auto-slider
- WhatsApp float button
- Back-to-top button
- Form validation
- Gallery lightbox (ready for gallery page)

---

## 🔗 Resources

- [Google Fonts](https://fonts.google.com/) - Poppins & Merriweather
- [Font Awesome](https://fontawesome.com/) - Icons
- [Google Maps Embed](https://www.google.com/maps)
- [TinyPNG](https://tinypng.com/) - Image compression
- [PageSpeed Insights](https://pagespeed.web.dev/) - Performance testing

---

**Built with care for Hotel Grand Tulsi** 🏨

For questions or customization requests, update this README or create documentation as needed.
