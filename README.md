# Flutter E-Commerce App

A comprehensive, responsive e-commerce application built with Flutter. Perfect for class presentations and learning Flutter development.

## Features

### 🏠 Home Screen
- **Search Bar**: Search for products by name, description, or category
- **Carousel Banners**: Auto-playing promotional banners showcasing current deals
- **Product Grid**: Responsive grid layout displaying all products
- **Featured Products**: Overview of all available products in the store

### 📂 Categories Screen
- **Category Filters**: Multiple categories including:
  - Electronics
  - Women's Clothing
  - Men's Clothing
  - Toys & Games
  - Home & Kitchen
  - Sports & Outdoors
  - Books
  - Beauty & Personal Care
  - Jewelry & Accessories
- **Filter Chips**: Easy-to-use category selection
- **Product Count**: Shows number of products in each category

### 🛒 Shopping Cart
- **Add/Remove Items**: Easy cart management
- **Quantity Controls**: Increase/decrease product quantities
- **Price Calculation**: Automatic subtotal and total calculation
- **Free Shipping**: Free shipping on orders over $50
- **Clear Cart**: Remove all items at once
- **Checkout**: Ready for payment integration

### 👤 Account Screen
- **User Profile**: Display user information
- **Order History**: View past orders
- **Settings**: Manage app preferences
- **Logout**: User authentication ready

### 🔍 Search Functionality
- **Real-time Search**: Instant results as you type
- **Multi-field Search**: Searches name, description, and category
- **Search Results Count**: Shows number of matching products

### 📱 Product Details
- **Product Images**: High-quality product photos
- **Pricing**: Regular and discounted prices
- **Ratings & Reviews**: Customer feedback display
- **Product Description**: Detailed product information
- **Add to Cart**: Direct cart management from detail page

### ⭐ Additional Features
- **Sale Badges**: Visual indicators for discounted items
- **Discount Calculations**: Automatic discount percentage display
- **Review System**: Customer reviews with ratings and dates
- **Responsive Design**: Works on all screen sizes (mobile, tablet, desktop)
- **Badge Notifications**: Cart item count in navigation
- **Hero Animations**: Smooth transitions between screens

## Product Catalog

The app includes **33 diverse products** across 9 categories:

- **Electronics**: Headphones, smartphones, smartwatches, keyboards, webcams
- **Women's Clothing**: Dresses, jackets, yoga pants, evening gowns, blouses
- **Men's Clothing**: Shirts, jeans, hoodies, blazers
- **Toys & Games**: Building blocks, RC cars, robot kits, puzzles
- **Home & Kitchen**: Coffee makers, cookware, blenders, air fryers
- **Sports & Outdoors**: Yoga mats, camping tents, dumbbells
- **Books**: Fiction, cookbooks
- **Beauty & Personal Care**: Skincare sets, hair dryers, makeup brushes
- **Jewelry & Accessories**: Necklaces, sunglasses, wallets

## Installation & Setup

### Prerequisites
- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Android Studio / VS Code with Flutter extensions
- Android Emulator or iOS Simulator

### Step 1: Install Flutter
If you haven't installed Flutter yet:

**Windows:**
```bash
# Download Flutter SDK from https://flutter.dev/docs/get-started/install/windows
# Extract to C:\src\flutter
# Add to PATH: C:\src\flutter\bin
```

**macOS/Linux:**
```bash
# Download Flutter SDK from https://flutter.dev/docs/get-started/install
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:`pwd`/flutter/bin"
```

Verify installation:
```bash
flutter doctor
```

### Step 2: Set Up the Project

1. **Navigate to project directory:**
```bash
cd flutter_ecommerce
```

2. **Install dependencies:**
```bash
flutter pub get
```

3. **Verify everything is working:**
```bash
flutter doctor -v
```

### Step 3: Run the App

**On Android Emulator:**
```bash
# Start an Android emulator first, then:
flutter run
```

**On iOS Simulator (macOS only):**
```bash
# Start iOS simulator first, then:
flutter run
```

**On Chrome (Web):**
```bash
flutter run -d chrome
```

**On specific device:**
```bash
# List available devices
flutter devices

# Run on specific device
flutter run -d <device-id>
```

## Project Structure

```
flutter_ecommerce/
├── lib/
│   ├── main.dart                      # App entry point
│   ├── models/
│   │   └── product.dart              # Product and Review models
│   ├── providers/
│   │   └── cart_provider.dart        # State management for cart
│   ├── data/
│   │   └── data_repository.dart      # Sample data and products
│   ├── screens/
│   │   ├── main_screen.dart          # Main navigation screen
│   │   ├── home_screen.dart          # Home with banners & products
│   │   ├── categories_screen.dart    # Category filtering
│   │   ├── cart_screen.dart          # Shopping cart
│   │   ├── account_screen.dart       # User account
│   │   ├── search_screen.dart        # Search functionality
│   │   └── product_detail_screen.dart # Product details & reviews
│   └── widgets/
│       ├── product_card.dart         # Reusable product card
│       └── search_bar_widget.dart    # Search bar component
└── pubspec.yaml                      # Dependencies
```

## Dependencies

- **flutter**: SDK
- **provider**: State management
- **carousel_slider**: Banner carousel
- **cached_network_image**: Image caching
- **flutter_rating_bar**: Star ratings
- **badges**: Cart badge notifications
- **intl**: Date formatting

## Responsive Design

The app automatically adapts to different screen sizes:

- **Mobile (< 600px)**: 2 columns
- **Tablet (600-900px)**: 3 columns
- **Desktop (900-1200px)**: 4 columns
- **Large Desktop (> 1200px)**: 5 columns

## Key Features for Presentation

### 1. **Clean Architecture**
- Separation of concerns (models, providers, screens, widgets)
- Reusable components
- Easy to maintain and extend

### 2. **State Management**
- Provider pattern for cart management
- Real-time updates across screens
- Efficient rebuilds

### 3. **User Experience**
- Smooth animations
- Instant feedback
- Loading states
- Error handling

### 4. **Professional UI**
- Material Design guidelines
- Consistent styling
- Intuitive navigation
- Visual hierarchy

## Common Issues & Solutions

### Issue: "Flutter command not found"
**Solution:** Add Flutter to your system PATH

### Issue: "Plugin not found"
**Solution:** Run `flutter pub get` in the project directory

### Issue: "Gradle build failed" (Android)
**Solution:** 
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

### Issue: "CocoaPods not installed" (iOS)
**Solution:**
```bash
sudo gem install cocoapods
cd ios
pod install
cd ..
```

## Extending the App

### Adding New Products
Edit `lib/data/data_repository.dart` and add products to `getAllProducts()` method.

### Adding New Categories
1. Add category to `getCategories()` in `data_repository.dart`
2. Add products with that category

### Customizing Colors
Edit the theme in `lib/main.dart`:
```dart
theme: ThemeData(
  primarySwatch: Colors.blue, // Change this
  // ... other theme properties
),
```

## Tips for Your Presentation

1. **Demo Flow**:
   - Start with home screen showing carousel
   - Navigate through categories
   - Search for a product
   - View product details and reviews
   - Add items to cart
   - Show cart management
   - Demonstrate responsive design by resizing window

2. **Highlight Features**:
   - Responsive grid layout
   - Real-time search
   - Cart badge updates
   - Sale price calculations
   - Review system
   - Smooth animations

3. **Talk About**:
   - Flutter's cross-platform capabilities
   - State management with Provider
   - Widget composition
   - Material Design principles

## Testing the App

```bash
# Run in debug mode for hot reload
flutter run

# Build for release
flutter build apk        # Android
flutter build ios        # iOS
flutter build web        # Web
```

## Performance

- Images are cached for faster loading
- Lazy loading for smooth scrolling
- Optimized rebuilds with Provider
- Minimal dependencies for smaller app size

## Future Enhancements

- User authentication
- Real backend integration
- Payment gateway
- Order tracking
- Wishlist functionality
- Product filtering by price, rating
- Dark mode
- Multi-language support

## License

This project is created for educational purposes.

## Support

For issues or questions:
1. Check the Flutter documentation: https://flutter.dev/docs
2. Review the code comments
3. Verify all dependencies are installed

---

**Built with Flutter** 💙

Good luck with your presentation! 🚀
