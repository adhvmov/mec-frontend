# Shopwise E-commerce Frontend

## Technologies Used

- React 18
- CSS Modules (no external CSS libraries)
- Context API for state management
- Fetch API for data retrieval
- Responsive design principles



1. Clone the repository or extract the project files
2. Navigate to the project directory:
   ```bash
   cd mec_project
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm start
   ```


### Available Scripts

- `npm start` - Runs the app in development mode


## Project Structure

```
src/
├── components/
│   ├── Header/
│   │   ├── Header.js
│   │   └── Header.module.css
│   ├── HomePage/
│   │   ├── HomePage.js
│   │   └── HomePage.module.css
│   ├── ProductCard/
│   │   ├── ProductCard.js
│   │   └── ProductCard.module.css
│   ├── Cart/
│   │   ├── CartDropdown.js
│   │   └── CartDropdown.module.css
│   ├── HeroSection/
│   │   ├── HeroSection.js
│   │   └── HeroSection.module.css
│   └── FeaturesSection/
│       ├── FeaturesSection.js
│       └── FeaturesSection.module.css
├── context/
│   └── CartContext.js
├── App.js
├── App.css
├── index.js
└── index.css
```

## Features Overview

### 1. Product Display
- Fetches products from FakeStore API
- Displays product images, titles, prices, ratings, and descriptions
- Shows discount badges and original prices
- Responsive grid layout

### 2. Shopping Cart
- Add products to cart with quantity management
- Real-time cart count in header
- Cart dropdown with item details
- Remove items functionality
- Subtotal calculation


## API Integration

The project uses the FakeStore API (`https://fakestoreapi.com/products`) to fetch product data. The API provides:
- Product images
- Titles and descriptions
- Prices
- Ratings and review counts
- Categories

## Customization

### Styling
All styles are written using CSS Modules, making them scoped and maintainable. You can customize:
- Colors in the CSS variables
- Typography and spacing
- Component layouts
- Responsive breakpoints

### Functionality
- Add new product features
- Implement wishlist functionality
- Add product comparison
- Integrate with real payment systems
- Add user registration
