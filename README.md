<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>KARAM Donair & Shawarma | Authentic Lebanese Cuisine</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap" rel="stylesheet">
  <style>
      /* Custom scroll behavior for smooth navigation */
      html { scroll-behavior: smooth; }
      /* Using Playfair Display for headers for an elegant, authentic touch */
      .font-playfair { font-family: 'Playfair Display', serif; }
      /* Using Inter for body text */
      .font-inter { font-family: 'Inter', sans-serif; }

      /* Custom animation for the logo */
      @keyframes pulse-rotate {
          0% { transform: scale(1) rotate(0deg); }
          50% { transform: scale(1.05) rotate(1deg); }
          100% { transform: scale(1) rotate(0deg); }
      }
      .animate-pulse-rotate {
          animation: pulse-rotate 4s infinite ease-in-out;
      }

      /* Styling for the logo images in the Order Section to ensure proper display */
      .order-logo {
          width: 80px; /* Consistent size for logos */
          height: 80px;
          object-fit: contain; /* Ensures the whole logo is visible without distortion */
          margin-bottom: 8px;
      }
  </style>
  <!-- Tailwind Configuration with Custom Colors -->
  <script>
      tailwind.config = {
          theme: {
              extend: {
                  colors: {
                      'karam-primary': '#fb844c', /* Energetic Orange */
                      'karam-secondary': '#d68103', /* Rich Dark Orange */
                      'karam-accent': '#ffbd59', /* Bright Gold/Yellow */
                      'karam-dark': '#7a4a00', /* Dark Brown Text/Accents */
                      'karam-green': '#008a1d', /* Fresh Green for Garnish/Accents */
                  },
              },
          },
      }
  </script>
</head>
<body class="font-inter bg-gray-50 text-karam-dark">

  <!-- Primary Order Link -->
  <script>
      const skipTheDishesLink = "https://www.skipthedishes.com/karam-donair-and-shawarma-mckenzie-lake";
  </script>

  <!-- Header & Navigation -->
  <header class="sticky top-0 z-50 bg-white/95 shadow-md backdrop-blur-sm">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-center justify-between h-20">
              <!-- Logo/Branding -->
              <a href="#" class="flex-shrink-0 flex items-center">
                  <img src="https://public.youware.com/image/b2491270-ce0f-4c82-b076-9f5fef436d6f/rl8hc6xw4w.png"
                       alt="KARAM Donair & Shawarma Logo"
                       class="h-12 w-auto mr-3 animate-pulse-rotate">
              </a>

              <!-- Desktop Navigation -->
              <nav class="hidden md:flex space-x-8">
                  <a href="#home" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Home</a>
                  <a href="#order" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Order Now</a>
                  <a href="#menu" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Menu</a>
                  <a href="#gallery" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Gallery</a>
                  <a href="#about" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Our Story</a>
                  <a href="#contact" class="text-lg font-medium text-karam-dark hover:text-karam-primary transition duration-150">Contact</a>
              </nav>

              <!-- Order Now Button (Primary link is SkipTheDishes) -->
              <a href="https://www.skipthedishes.com/karam-donair-and-shawarma-mckenzie-lake" target="_blank" class="hidden md:block bg-karam-primary hover:bg-karam-secondary text-white font-bold py-2 px-6 rounded-full shadow-lg transition duration-300 transform hover:scale-105">
                  Order Online (YALLA!)
              </a>

              <!-- Mobile Menu Button (Hamburger) -->
              <button id="menu-button" class="md:hidden p-2 text-karam-dark focus:outline-none">
                  <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
              </button>
          </div>
      </div>

      <!-- Mobile Menu (Hidden by default) -->
      <div id="mobile-menu" class="hidden md:hidden bg-white shadow-lg border-t border-karam-accent">
          <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3 flex flex-col items-start">
              <a href="#home" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Home</a>
              <a href="#order" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Order Now</a>
              <a href="#menu" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Menu</a>
              <a href="#gallery" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Gallery</a>
              <a href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Our Story</a>
              <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-karam-dark hover:bg-karam-accent/30" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Contact</a>
              <a href="https://www.skipthedishes.com/karam-donair-and-shawarma-mckenzie-lake" target="_blank" class="mt-2 w-full text-center bg-karam-primary text-white font-bold py-2 rounded-full" onclick="document.getElementById('mobile-menu').classList.add('hidden')">Order Online (YALLA!)</a>
          </div>
      </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="bg-karam-accent/20 py-20 sm:py-32 overflow-hidden">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-12">
          <!-- Text Content -->
          <div class="md:w-1/2 text-center md:text-left">
              <h1 class="text-5xl sm:text-7xl font-playfair font-extrabold text-karam-secondary leading-tight">
                  Forget Everything Else. <span class="text-karam-primary">Lebanese Food Fix</span> Starts Now.
              </h1>
              <p class="mt-4 text-xl sm:text-2xl text-karam-dark/80 font-inter">
                  We don't just make food, we make an experience. Signature Donair & Shawarma so good, your Teta (Grandma) might ask for the recipe. (She won't get it.)
              </p>
              <div class="mt-8 space-y-4 sm:space-y-0 sm:space-x-6">
                  <a href="#order" class="inline-block bg-karam-primary hover:bg-karam-secondary text-white font-bold text-xl py-3 px-8 rounded-full shadow-xl transition duration-300 transform hover:scale-105">
                      Order Online Now!
                  </a>
                  <a href="#menu" class="inline-block bg-white border-2 border-karam-primary text-karam-primary font-bold text-xl py-3 px-8 rounded-full shadow-lg transition duration-300 hover:bg-karam-primary/10">
                      View Menu
                  </a>
              </div>
          </div>
          <!-- Image (Logo as focal point) -->
          <div class="md:w-1/3">
              <img src="https://public.youware.com/image/df3982d5-ad1d-446b-a2e4-08ac9fe4f03c/xc47nqtsfx.png"
                   alt="KARAM Donair & Shawarma Logo"
                   class="w-full h-auto rounded-xl shadow-2xl transform rotate-3 hover:rotate-0 transition duration-500 max-w-sm mx-auto animate-pulse-rotate">
          </div>
      </div>
  </section>

  <!-- ORDER SECTION (Logos updated) -->
  <section id="order" class="py-16 bg-karam-dark/5">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-4xl font-playfair font-extrabold text-karam-dark mb-4">
              Start Your Order
          </h2>
          <p class="text-lg text-karam-dark/80 mb-8">
              Choose your preferred platform below for delivery or pickup.
          </p>
          <div class="flex flex-wrap justify-center gap-6">
              <!-- SkipTheDishes: Delivery & Pickup -->
              <a href="https://www.skipthedishes.com/karam-donair-and-shawarma-mckenzie-lake" target="_blank" class="flex flex-col items-center justify-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition duration-300 border-b-4 border-karam-primary w-40 sm:w-56">
                  <img src="https://public.youware.com/image/2a768c8f-5faf-434b-97bf-53afb2a42a54/tytpze1yh6.png" alt="SkipTheDishes Logo" class="order-logo">
                  <span class="font-bold text-xl text-karam-dark mt-2">SkipTheDishes</span>
                  <span class="text-xs text-gray-500">Delivery & Pickup</span>
              </a>
              <!-- UberEats: Delivery & Pickup -->
              <a href="https://www.ubereats.com/ca/store/karam-donair-%26-shawarma/HV70__NVUMqIF8XrpEycdw?srsltid=AfmBOop-ARnOtaDriILPgeCYOYCodqrootqkhqPMhLGHLnuqJDOqmmZS" target="_blank" class="flex flex-col items-center justify-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition duration-300 border-b-4 border-karam-green w-40 sm:w-56">
                  <img src="https://public.youware.com/image/91de9467-ce2b-40e9-90c6-6714a32db271/51huwqm6x1.png" alt="UberEats Logo" class="order-logo">
                  <span class="font-bold text-xl text-karam-dark mt-2">UberEats</span>
                  <span class="text-xs text-gray-500">Delivery & Pickup</span>
              </a>
              <!-- Clover: Pickup Only -->
              <a href="https://www.clover.com/online-ordering/karam-donair--shawarma-calgary?srsltid=AfmBOoqLy6Xa8FOY1OC4SfHrLtkbeWxJyB7cio1z8z_nhTnCxpu3OTHr" target="_blank" class="flex flex-col items-center justify-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition duration-300 border-b-4 border-karam-accent w-40 sm:w-56">
                  <img src="https://public.youware.com/image/7890392e-322b-4c54-8db1-3beb1719a35b/l78282v9rt.png" alt="Clover Logo" class="order-logo">
                  <span class="font-bold text-xl text-karam-dark mt-2">Clover</span>
                  <span class="text-xs text-karam-primary font-semibold">Pickup Only</span>
              </a>
          </div>
      </div>
  </section>

  <!-- Menu Section (UPDATED ORDER: Family Feasts moved up; Gluten Free moved down) -->
  <section id="menu" class="py-16 sm:py-24 bg-white">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-4xl sm:text-5xl font-playfair font-extrabold text-center text-karam-secondary mb-16">
              Menu
          </h2>

          <!-- Menu Grid: 6 boxes total, 3 columns wide -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">

              <!-- BOX 1: WRAPS -->
              <div class="p-6 bg-karam-accent/10 rounded-xl shadow-lg border-b-4 border-karam-primary">
                  <h3 class="text-3xl font-playfair font-bold text-karam-secondary mb-6 border-b pb-2 border-karam-primary/30">
                      Wraps
                  </h3>
                  <!-- Combo detail updated -->
                  <p class="text-karam-green font-bold mb-4 text-lg">Combo: Small Fries +can pop: +$5.99</p>
                  <div class="space-y-6">
                      <!-- Beef Donair Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Beef Donair Wrap</h4>
                              <p class="text-sm text-gray-600">Perfectly spiced beef.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S: $9.99</p>
                              <p>M: $12.99</p>
                              <p>L: $15.99</p>
                          </div>
                      </div>

                      <!-- Chicken Shawarma Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Chicken Shawarma Wrap</h4>
                              <p class="text-sm text-gray-600">Marinated chicken, slow-cooked.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S: $10.50</p>
                              <p>M:$13.99</p>
                              <p>L: $15.99</p>
                          </div>
                      </div>

                      <!-- Mix Meats Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Mix Meats Wrap</h4>
                              <p class="text-sm text-gray-600">Beef and Chicken combination.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S: $10.99</p>
                              <p>M:$13.99</p>
                              <p>L:$15.99</p>
                          </div>
                      </div>

                      <!-- Beef Kabab Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Beef Kabab Wrap</h4>
                              <p class="text-sm text-gray-600">Grilled marinated ground beef skewer.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S:$13.50</p>
                              <p>L:$16.50</p>
                          </div>
                      </div>

                      <!-- Taouk Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Taouk Wrap</h4>
                              <p class="text-sm text-gray-600">Grilled marinated chicken breast skewer.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S:$13.50</p>
                              <p>L:$16.50</p>
                          </div>
                      </div>

                      <!-- Kafta Wrap -->
                      <div class="flex justify-between border-b border-karam-dark/10 pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Kafta Wrap</h4>
                              <p class="text-sm text-gray-600">Grilled seasoned ground beef skewer.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S:$13.50</p>
                              <p>L:$16.50</p>
                          </div>
                      </div>

                      <!-- Falafel Wrap -->
                      <div class="flex justify-between pb-3">
                          <div class="flex flex-col">
                              <h4 class="text-xl font-bold text-karam-dark">Falafel Wrap (Veg.)</h4>
                              <p class="text-sm text-gray-600">Crispy, house-made chickpeas patties.</p>
                          </div>
                          <div class="text-right text-karam-secondary font-semibold">
                              <p>S:$11.99</p>
                              <p>L:$13.99</p>
                          </div>
                      </div>
                  </div>
              </div>

              <!-- BOX 2: PLATES (INDIVIDUAL) -->
              <div class="p-6 bg-karam-secondary/10 rounded-xl shadow-lg border-b-4 border-karam-accent">
                  <h3 class="text-3xl font-playfair font-bold text-karam-dark mb-6 border-b pb-2 border-karam-accent/30">
                      Plates
                  </h3>
                  <!-- Updated Plate Description -->
                  <p class="text-karam-primary font-bold mb-4 text-lg">
                      Served with bed of Rice, Hummus, Salad, Pita, and 2 Sauce. (For single person)
                  </p>
                  <div class="space-y-6">
                      <!-- Beef Donair Plate -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Beef Donair Plate</h4>
                          <span class="text-karam-primary font-extrabold">$20.99</span>
                      </div>

                      <!-- Chicken Shawarma Plate -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Chicken Shawarma Plate</h4>
                          <span class="text-karam-primary font-extrabold">$20.99</span>
                      </div>

                      <!-- Mix Meat Plate (Price fixed) -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Mix Meat Plate</h4>
                          <span class="text-karam-primary font-extrabold">$22.99</span>
                      </div>

                      <!-- Kafta Plate -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Kafta Plate</h4>
                          <span class="text-karam-primary font-extrabold">$22.99</span>
                      </div>

                      <!-- Taouk Plate -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Taouk Plate</h4>
                          <span class="text-karam-primary font-extrabold">$23.99</span>
                      </div>

                      <!-- Beef Kabab Plate -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <h4 class="text-xl font-bold text-karam-dark">Beef Kabab Plate</h4>
                          <span class="text-karam-primary font-extrabold">$24.99</span>
                      </div>

                      <!-- Mix BBQ Plate (Title and description updated/merged) -->
                      <div class="pb-3 border-b border-karam-dark/10">
                          <div class="flex justify-between items-center">
                              <h4 class="text-xl font-bold text-karam-dark">Mix BBQ Plate</h4>
                              <span class="text-karam-primary font-extrabold">$25.99</span>
                          </div>
                          <p class="text-sm text-gray-600 mt-1">
                              Includes Beef Kabab, Taouk, and Kafta skewer (one each).
                          </p>
                      </div>

                      <!-- Falafel Plate (Vegetarian) -->
                      <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Falafel Plate (Vegetarian)</h4>
                          <span class="text-karam-primary font-extrabold">$19.99</span>
                      </div>
                  </div>
              </div>

              <!-- BOX 3: FAMILY FEASTS (MOVED UP - now after Plates) -->
              <div class="p-6 bg-karam-secondary/10 rounded-xl shadow-lg border-b-4 border-karam-dark">
                  <h3 class="text-3xl font-playfair font-bold text-karam-dark mb-6 border-b pb-2 border-karam-dark/30">
                      Family Feasts
                  </h3>

                  <h4 class="text-xl font-bold text-karam-dark mb-2">Platters for 3ppl</h4>
                  <p class="text-sm text-karam-primary italic mb-4">
                      Come with Rice and/or Fries, Hummus, Salad, Pita Bread and 2 Sauces of your choice.
                  </p>

                  <div class="space-y-6">
                      <!-- Platter 3: Shawarma/Donair -->
                      <div class="bg-karam-accent/20 p-3 rounded-lg">
                          <div class="flex justify-between items-start">
                              <h5 class="text-xl font-bold text-karam-dark">Beef Donair and/or Chicken Shawarma Platter (500g)</h5>
                              <span class="text-karam-green font-extrabold text-xl ml-4">$49.99</span>
                          </div>
                      </div>

                      <!-- Platter 3: BBQ -->
                      <div class="bg-karam-accent/20 p-3 rounded-lg">
                          <div class="flex justify-between items-start">
                              <h5 class="text-xl font-bold text-karam-dark">BBQ Platter (600g)</h5>
                              <span class="text-karam-green font-extrabold text-xl ml-4">$59.99</span>
                          </div>
                          <p class="text-sm text-karam-dark/80 mt-1">2 Kafta, 2 Taouk, 2 Kabab.</p>
                      </div>

                      <h4 class="text-xl font-bold text-karam-dark mb-2 pt-4 border-t border-karam-dark/20">Platters for 5ppl</h4>

                      <!-- Platter 5: Shawarma -->
                      <div class="bg-karam-primary/20 p-3 rounded-lg">
                          <div class="flex justify-between items-start">
                              <h5 class="text-xl font-bold text-karam-dark">Shawarma Platter</h5>
                              <span class="text-karam-green font-extrabold text-xl ml-4">$79.99</span>
                          </div>
                          <p class="text-sm text-karam-dark/80 mt-1">
                              Donair and Shawarma with Rice and/or Fries, Hummus, Salad, Pita bread, 2 Sauce of your choice + 5 Baklava.
                          </p>
                      </div>

                      <!-- Platter 5: BBQ -->
                      <div class="bg-karam-primary/20 p-3 rounded-lg">
                          <div class="flex justify-between items-start">
                              <h5 class="text-xl font-bold text-karam-dark">BBQ Platter</h5>
                              <span class="text-karam-green font-extrabold text-xl ml-4">$89.99</span>
                          </div>
                          <p class="text-sm text-karam-dark/80 mt-1">
                              3 Kabab, 3 Taouk, 4 Kafta with Rice and/or Fries, Hummus, Salad, Pita bread, 2 Sauce of your choice + 5 Baklava.
                          </p>
                      </div>

                      <!-- Platter 5: Wraps -->
                      <div class="bg-karam-primary/20 p-3 rounded-lg">
                          <div class="flex justify-between items-start">
                              <h5 class="text-xl font-bold text-karam-dark">5 Wraps Platter</h5>
                              <span class="text-karam-green font-extrabold text-xl ml-4">$84.99</span>
                          </div>
                          <p class="text-sm text-karam-dark/80 mt-1">
                              5 Medium Wraps of your choice with Salad, French Fries, Hummus and 5 Baklava.
                          </p>
                      </div>
                  </div>
              </div>

              <!-- BOX 4: GLUTEN FREE WRAPS & PLATES (MOVED DOWN) -->
              <div class="p-6 bg-karam-green/10 rounded-xl shadow-lg border-b-4 border-karam-green">
                  <h3 class="text-3xl font-playfair font-bold text-karam-green mb-6 border-b pb-2 border-karam-green/30">
                      Gluten Free
                  </h3>
                  <!-- Wrap title cleaned up -->
                  <p class="text-karam-dark font-bold mb-4 text-lg">Wraps (GF Pita available):</p>
                  <div class="space-y-4">
                      <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Chicken Wrap</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$13.99</span>
                      </div>
                      <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Donair Wrap</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$13.99</span>
                      </div>
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-4">
                          <h4 class="text-xl font-bold text-karam-dark">Mix Meats Wrap</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$14.99</span>
                      </div>
                  </div>

                  <!-- Plate description added, weights removed -->
                  <p class="text-karam-dark font-bold mt-6 mb-4 text-lg">
                      Plates:
                      <span class="block font-normal text-sm text-gray-600 mt-1">Served with bed of Rice, Hummus, Salad, GF Pita, and 2 Sauce. Dedicated options for dietary needs.</span>
                  </p>
                  <div class="space-y-4">
                       <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Chicken Plate</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$24.99</span>
                      </div>
                      <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Donair Plate</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$24.99</span>
                      </div>
                      <div class="flex justify-between items-center">
                          <h4 class="text-xl font-bold text-karam-dark">Mix Meats Plate</h4>
                          <span class="text-karam-secondary font-extrabold text-xl">$25.99</span>
                      </div>
                  </div>
              </div>

              <!-- BOX 5: SALADS & DESSERT -->
              <div class="p-6 bg-karam-accent/10 rounded-xl shadow-lg border-b-4 border-karam-green">
                  <h3 class="text-3xl font-playfair font-bold text-karam-green mb-6 border-b pb-2 border-karam-green/30">
                      Salads & Dessert
                  </h3>
                  <div class="space-y-6">
                      <!-- House Salad -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">House Salad</p>
                          <span class="font-semibold text-karam-secondary">$7.99</span>
                      </div>
                      <!-- Donair Salad -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">Donair Salad</p>
                          <span class="font-semibold text-karam-secondary">$13.99</span>
                      </div>
                      <!-- Shawarma Salad -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">Shawarma Salad</p>
                          <span class="font-semibold text-karam-secondary">$14.50</span>
                      </div>

                      <!-- Dessert: Baklava (MOVED HERE) -->
                      <div class="flex justify-between items-center bg-karam-secondary/20 p-3 rounded-lg mt-6">
                          <p class="text-xl text-karam-dark font-bold">Baklava</p>
                          <div class="text-right">
                              <span class="text-karam-primary font-extrabold text-xl">$1.50 Each</span>
                              <p class="text-sm text-karam-dark/80">Buy Five, Get One Free</p>
                          </div>
                      </div>
                  </div>
              </div>

              <!-- BOX 6: SIDES (UPDATED POUTINE) -->
              <div class="p-6 bg-karam-primary/10 rounded-xl shadow-lg border-b-4 border-karam-secondary">
                  <h3 class="text-3xl font-playfair font-bold text-karam-secondary mb-6 border-b pb-2 border-karam-secondary/30">
                      Sides
                  </h3>
                  <div class="space-y-6">
                      <!-- Hummus -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">Hummus</p>
                          <span class="font-semibold text-karam-dark">$7.99</span>
                      </div>
                       <!-- Pita Bread -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">Pita Bread (Pack of 5)</p>
                          <span class="font-semibold text-karam-dark">$3.99</span>
                      </div>
                      <!-- French Fries -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">French Fries</p>
                          <span class="font-semibold text-karam-dark">S: $5.50/L: $7.99</span>
                      </div>
                      <!-- Poutine (Updated) -->
                      <div class="pb-3 border-b border-karam-dark/10">
                          <div class="flex justify-between items-center">
                              <p class="text-xl text-karam-dark">Poutine</p>
                              <span class="font-semibold text-karam-dark">S: $6.99 / L: $10.99</span>
                          </div>
                          <p class="text-sm text-karam-secondary/80 mt-1 font-medium">
                              Add Donair or Shawarma +$4.50
                          </p>
                      </div>
                      <!-- Falafel -->
                      <div class="flex justify-between items-center border-b border-karam-dark/10 pb-3">
                          <p class="text-xl text-karam-dark">6 pcs Falafel</p>
                          <span class="font-semibold text-karam-dark">$7.99</span>
                      </div>
                  </div>
              </div>

          </div>

          <div class="mt-12 text-center text-sm text-gray-500 italic">
              <p>Dedicated options for dietary needs.</p>
          </div>
      </div>
  </section>

  <!-- About Section (UPDATED HISTORY) -->
  <section id="about" class="py-16 sm:py-24 bg-karam-secondary/10">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <div class="flex items-center justify-center gap-4 mb-8">
              <img src="https://public.youware.com/image/a8701e21-2261-481c-b853-2a076121d5c4/axkswpa8vq.png" alt="Vintage Lebanese spice tin" class="w-28 h-28 sm:w-36 sm:h-36 rounded-full object-cover shadow-lg border-2 border-white/60" loading="lazy">
              <h2 class="text-4xl sm:text-5xl font-playfair font-extrabold text-karam-primary">
                  A Legacy of Lebanese Flavor
              </h2>
          </div>
          <p class="text-lg text-karam-dark leading-relaxed">
              We're proudly a Lebanese family business, established in Calgary in 2023, but our roots go much deeper. The Owner brought authentic Middle Eastern flavors to Canada, running a beloved pizza and donair place in Halifax since 1994. KARAM literally means Generosity, and that's our entire business model. We guarantee authenticity and a full stomach. Yalla, what are you waiting for? Come eat like you're family!
          </p>
          <div class="mt-12">
              <img src="https://public.youware.com/image/0f13517f-7ccb-493d-8fb0-48e58200fc91/8627i9q1ci.webp" alt="Lebanese family sharing a feast together" class="mx-auto w-full max-w-lg rounded-3xl shadow-2xl border-4 border-white/60 object-cover" loading="lazy">
          </div>
      </div>
  </section>

  <!-- Contact & Location Section -->
  <section id="contact" class="py-16 sm:py-24 bg-white">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">

          <!-- Contact Info -->
          <div class="p-8 bg-karam-accent/10 rounded-xl shadow-lg border-l-4 border-karam-primary">
              <h3 class="text-3xl font-playfair font-bold text-karam-secondary mb-6">
                  Get in Touch
              </h3>
              <div class="space-y-6 text-lg">
                  <p class="flex items-center">
                      <span class="text-karam-primary mr-3">📞</span>
                      <span class="font-semibold">Phone:</span>
                      <span class="ml-2"> (825) 540-1166</span>
                  </p>
                  <p class="flex items-start">
                      <span class="text-karam-primary mr-3">📧</span>
                      <span class="font-semibold mr-2">Email:</span>
                      <!-- Ensures email wraps properly on small screens -->
                      <span class="break-words break-all whitespace-normal max-w-full">karamdonair.shawarma@gmail.com</span>
                  </p>
                  <p class="flex items-start">
                      <span class="text-karam-primary mr-3">📍</span>
                      <span class="font-semibold">Location:</span>
                      <span class="ml-2">16658 McKenzie Lake Blvd SE Calgary</span>
                  </p>
              </div>

              <div class="mt-8">
                  <h4 class="text-xl font-bold text-karam-dark mb-4">Hours of Operation:</h4>
                  <p class="text-karam-dark/80">
                      <span class="font-bold">Mon - Thur:</span> 11:00 AM - 8:30 PM
                  </p>
                  <p class="text-karam-dark/80">
                      <span class="font-bold">Fri - Sat:</span> 11:00 AM - 9:00 PM
                  </p>
                  <p class="text-karam-dark/80">
                      <span class="font-bold">Sunday:</span> 3:30 PM - 8:00 PM
                  </p>
              </div>
          </div>
      </div>
  </section>

  <!-- Footer -->
  <footer class="bg-karam-secondary text-white py-12">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <div class="mb-6 space-x-6">
              <!-- Added actual social media links (assuming placeholder structure) -->
              <a href="https://www.facebook.com/KaramDonairShawarma/" target="_blank" class="hover:text-karam-accent transition duration-150">Facebook</a>
              <a href="https://www.instagram.com/karam.donair.shawarma/" target="_blank" class="hover:text-karam-accent transition duration-150">Instagram</a>
              <a href="https://www.skipthedishes.com/karam-donair-and-shawarma-mckenzie-lake" target="_blank" class="hover:text-karam-accent transition duration-150">Order Online</a>
          </div>
          <p class="text-sm">
              &copy; 2023 KARAM Donair & Shawarma. All rights reserved. | Designed by Sophie El-cheikh.
          </p>
      </div>
  </footer>

  <!-- JavaScript for Mobile Menu Toggle -->
  <script>
      document.getElementById('menu-button').addEventListener('click', function() {
          const mobileMenu = document.getElementById('mobile-menu');
          mobileMenu.classList.toggle('hidden');
      });
  </script>
</body>
</html>
