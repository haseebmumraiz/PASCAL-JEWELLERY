# PASCAL-JEWELLERY
A JEWELLERY WEBSITE HTML,CSS,JAVASCRIPT
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product Details | Pascal Imitation Jewellery</title>
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.8.1/font/bootstrap-icons.css">
    <!-- Custom CSS -->
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <!-- Navigation Header -->
    <nav class="navbar navbar-expand-lg navbar-dark fixed-top">
        <div class="container">
            <a class="navbar-brand" href="index.html">
                <i class="bi bi-gem me-2"></i>PASCAL JEWELLERY
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="index.html">Home</a>
                    </li>
                    <li class="nav-item dropdown">
                        <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown">Brands</a>
                        <ul class="dropdown-menu">
                            <li><a class="dropdown-item" href="products.html?brand=aurora">Aurora Collection</a></li>
                            <li><a class="dropdown-item" href="products.html?brand=celestia">Celestia Premium</a></li>
                            <li><a class="dropdown-item" href="products.html?brand=velara">Velara Luxe</a></li>
                            <li><hr class="dropdown-divider"></li>
                            <li><a class="dropdown-item" href="products.html">All Brands</a></li>
                        </ul>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="products.html">Products</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="comparison.html">Compare</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="gallery.html">Gallery</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="about.html">About Us</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="contact.html">Contact</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Breadcrumb -->
    <div class="container mt-4">
        <nav aria-label="breadcrumb">
            <ol class="breadcrumb">
                <li class="breadcrumb-item"><a href="index.html">Home</a></li>
                <li class="breadcrumb-item"><a href="products.html">Products</a></li>
                <li class="breadcrumb-item active" id="productNameBreadcrumb">Product Details</li>
            </ol>
        </nav>
    </div>

    <!-- Product Details -->
    <section class="container mb-5">
        <div class="row">
            <!-- Product Images -->
            <div class="col-lg-6 mb-4">
                <div class="product-detail-img mb-3">
                    <img id="mainProductImage" src="" class="img-fluid rounded" alt="Product Image">
                </div>
                <div class="product-thumbnails d-flex justify-content-center flex-wrap">
                    <!-- Thumbnails will be added dynamically -->
                </div>
            </div>
            
            <!-- Product Info -->
            <div class="col-lg-6">
                <div class="brand-badge mb-3" id="productBrand"></div>
                <h1 id="productTitle" class="mb-3"></h1>
                <div class="rating-stars mb-3">
                    <i class="bi bi-star-fill text-warning"></i>
                    <i class="bi bi-star-fill text-warning"></i>
                    <i class="bi bi-star-fill text-warning"></i>
                    <i class="bi bi-star-fill text-warning"></i>
                    <i class="bi bi-star-half text-warning"></i>
                    <span class="text-muted ms-2">(48 customer reviews)</span>
                </div>
                
                <h2 class="price-tag mb-4" id="productPrice"></h2>
                
                <div class="product-features mb-4">
                    <h4>Key Features</h4>
                    <ul id="productFeatures"></ul>
                </div>
                
                <div class="mb-4">
                    <h4>Description</h4>
                    <p id="productDescription" class="text-muted"></p>
                </div>
                
                <div class="mb-4">
                    <h4>Specifications</h4>
                    <div class="row">
                        <div class="col-md-6">
                            <p><strong>Material:</strong> <span id="productMaterial"></span></p>
                            <p><strong>Stone Type:</strong> <span id="productStoneType"></span></p>
                        </div>
                        <div class="col-md-6">
                            <p><strong>Polish:</strong> <span id="productPolish"></span></p>
                            <p><strong>Luster Rating:</strong> <span id="productLuster"></span></p>
                        </div>
                    </div>
                </div>
                
                <div class="d-flex gap-3 mb-5">
                    <button class="btn btn-gold btn-lg flex-grow-1" id="addToComparison">
                        <i class="bi bi-shuffle me-2"></i>Add to Comparison
                    </button>
                    <button class="btn btn-outline-gold btn-lg">
                        <i class="bi bi-heart me-2"></i>Wishlist
                    </button>
                </div>
                
                <div class="alert alert-info">
                    <i class="bi bi-info-circle me-2"></i>
                    <strong>Free Shipping</strong> on orders above $200 | 
                    <strong>30-Day Return</strong> policy | 
                    <strong>Lifetime Warranty</strong> on craftsmanship
                </div>
            </div>
        </div>
        
        <!-- Related Products -->
        <div class="mt-5 pt-5 border-top">
            <div class="section-header">
                <h2>Related Products</h2>
                <p class="text-muted">You might also like these similar items</p>
            </div>
            
            <div class="row" id="relatedProducts">
                <!-- Related products will be loaded dynamically -->
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="row">
                <div class="col-lg-4 col-md-6 mb-4">
                    <h5>PASCAL JEWELLERY</h5>
                    <p>Manufacturers and suppliers of exquisite precious, semi-precious, and artificial jewelry since 1995. Crafting elegance for every occasion.</p>
                    <div class="social-icons mt-4">
                        <a href="#"><i class="bi bi-facebook"></i></a>
                        <a href="#"><i class="bi bi-instagram"></i></a>
                        <a href="#"><i class="bi bi-pinterest"></i></a>
                        <a href="#"><i class="bi bi-twitter"></i></a>
                    </div>
                </div>
                
                <div class="col-lg-2 col-md-6 mb-4">
                    <h5>Quick Links</h5>
                    <ul class="list-unstyled">
                        <li><a href="index.html">Home</a></li>
                        <li><a href="products.html">Products</a></li>
                        <li><a href="comparison.html">Compare</a></li>
                        <li><a href="gallery.html">Gallery</a></li>
                        <li><a href="about.html">About Us</a></li>
                    </ul>
                </div>
                
                <div class="col-lg-3 col-md-6 mb-4">
                    <h5>Our Brands</h5>
                    <ul class="list-unstyled">
                        <li><a href="products.html?brand=aurora">Aurora Collection</a></li>
                        <li><a href="products.html?brand=celestia">Celestia Premium</a></li>
                        <li><a href="products.html?brand=velara">Velara Luxe</a></li>
                        <li><a href="products.html">All Brands</a></li>
                    </ul>
                </div>
                
                <div class="col-lg-3 col-md-6 mb-4">
                    <h5>Contact Info</h5>
                    <ul class="list-unstyled">
                        <li class="mb-2"><i class="bi bi-geo-alt me-2"></i> 123 Jewel Street, Gem City</li>
                        <li class="mb-2"><i class="bi bi-telephone me-2"></i> (555) 123-4567</li>
                        <li class="mb-2"><i class="bi bi-envelope me-2"></i> info@pascaljewellery.com</li>
                        <li><i class="bi bi-clock me-2"></i> Mon-Sat: 10AM - 7PM</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 PASCAL IMITATION JEWELLERY. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Bootstrap JS with Popper -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
    <!-- jQuery -->
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    
    <!-- Product Details Script -->
    <script>
        // Product Data (same as products page)
        const products = [
            {
                id: 1,
                name: "Diamond Elegance Necklace",
                brand: "aurora",
                category: "precious",
                type: "necklaces",
                price: 249.99,
                image: "https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                images: [
                    "https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                    "https://images.unsplash.com/photo-1594576722512-582d5577dc56?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                    "https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
                ],
                description: "Exquisite diamond-cut stones with smooth polish and brilliant luster. Handcrafted with precision, this necklace features genuine diamond-cut stones set in premium 18K gold plating. The adjustable chain ensures perfect fit for any neckline.",
                features: ["Diamond-cut stones", "18K gold plating", "Adjustable chain", "Secure clasp", "Smooth polish", "Brilliant luster"],
                material: "18K Gold Plated Sterling Silver",
                stoneType: "Diamond-cut Zirconia",
                polish: "Mirror Finish",
                luster: "Excellent (9/10)",
                brandName: "Aurora Collection"
            },
            {
                id: 2,
                name: "Sapphire Dream Earrings",
                brand: "celestia",
                category: "semi-precious",
                type: "earrings",
                price: 189.99,
                image: "https://images.unsplash.com/photo-1515562141207-7a88fb7ce338?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                images: [
                    "https://images.unsplash.com/photo-1515562141207-7a88fb7ce338?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                    "https://images.unsplash.com/photo-1605100804763-247f67b3557e?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
                ],
                description: "Semi-precious sapphire stones with stunning clarity and elegant design. These earrings feature genuine sapphire stones set in sterling silver, providing exceptional quality with hypoallergenic properties.",
                features: ["Genuine sapphire", "Sterling silver", "Hypoallergenic", "Lightweight", "Secure screw-back", "Elegant design"],
                material: "Sterling Silver",
                stoneType: "Natural Sapphire",
                polish: "High Gloss",
                luster: "Very Good (8/10)",
                brandName: "Celestia Premium"
            },
            {
                id: 3,
                name: "Golden Radiance Bracelet",
                brand: "velara",
                category: "artificial",
                type: "bracelets",
                price: 129.99,
                image: "https://images.unsplash.com/photo-1602173574767-37ac01994b2a?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                images: [
                    "https://images.unsplash.com/photo-1602173574767-37ac01994b2a?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80",
                    "https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
                ],
                description: "Artificial gold-plated bracelet with intricate design and exceptional luster. Perfect for everyday wear, this bracelet combines style with comfort in a lightweight design.",
                features: ["Gold plating", "Adjustable size", "Intricate design", "Comfort fit", "Durable construction", "Water-resistant"],
                material: "Brass with Gold Plating",
                stoneType: "Cubic Zirconia",
                polish: "Satin Finish",
                luster: "Good (7/10)",
                brandName: "Velara Luxe"
            }
        ];

        $(document).ready(function() {
            // Get product ID from URL
            const urlParams = new URLSearchParams(window.location.search);
            const productId = parseInt(urlParams.get('id')) || 1;
            
            // Load product details
            loadProductDetails(productId);
            
            // Load related products
            loadRelatedProducts(productId);
            
            // Add to comparison functionality
            $('#addToComparison').on('click', function() {
                addToComparison(productId);
            });
            
            function loadProductDetails(id) {
                const product = products.find(p => p.id === id);
                if (!product) {
                    window.location.href = 'products.html';
                    return;
                }
                
                // Update page title
                document.title = `${product.name} | Pascal Imitation Jewellery`;
                
                // Update breadcrumb
                $('#productNameBreadcrumb').text(product.name);
                
                // Update product details
                $('#productTitle').text(product.name);
                $('#productPrice').text(`$${product.price.toFixed(2)}`);
                $('#productDescription').text(product.description);
                $('#productMaterial').text(product.material);
                $('#productStoneType').text(product.stoneType);
                $('#productPolish').text(product.polish);
                $('#productLuster').text(product.luster);
                
                // Update brand badge
                const brandClass = `badge-${product.brand}`;
                $('#productBrand').addClass(brandClass).text(product.brandName);
                
                // Update features list
                const featuresList = $('#productFeatures');
                featuresList.empty();
                product.features.forEach(feature => {
                    featuresList.append(`<li><i class="bi bi-check-circle text-success"></i> ${feature}</li>`);
                });
                
                // Update main image
                $('#mainProductImage').attr('src', product.image).attr('alt', product.name);
                
                // Update thumbnails
                const thumbnailsContainer = $('.product-thumbnails');
                thumbnailsContainer.empty();
                
                product.images.forEach((img, index) => {
                    const thumbnail = `
                        <img src="${img}" 
                             class="${index === 0 ? 'active' : ''}" 
                             alt="${product.name} - View ${index + 1}"
                             onclick="changeMainImage('${img}')">
                    `;
                    thumbnailsContainer.append(thumbnail);
                });
            }
            
            function loadRelatedProducts(currentProductId) {
                const currentProduct = products.find(p => p.id === currentProductId);
                if (!currentProduct) return;
                
                // Find related products (same category or brand)
                const related = products.filter(p => 
                    p.id !== currentProductId && 
                    (p.category === currentProduct.category || p.brand === currentProduct.brand)
                ).slice(0, 4); // Limit to 4 products
                
                const container = $('#relatedProducts');
                container.empty();
                
                if (related.length === 0) {
                    container.html(`
                        <div class="col-12 text-center py-3">
                            <p class="text-muted">No related products found</p>
                        </div>
                    `);
                    return;
                }
                
                related.forEach(product => {
                    const brandClass = `badge-${product.brand}`;
                    const productCard = `
                        <div class="col-lg-3 col-md-4 col-sm-6">
                            <div class="card product-card">
                                <img src="${product.image}" class="card-img-top" alt="${product.name}">
                                <div class="card-body">
                                    <div class="brand-badge ${brandClass}">${product.brandName}</div>
                                    <h6 class="card-title">${product.name}</h6>
                                    <p class="card-text small text-muted">${product.description.substring(0, 80)}...</p>
                                    <div class="d-flex justify-content-between align-items-center">
                                        <span class="price-tag">$${product.price.toFixed(2)}</span>
                                        <a href="product-detail.html?id=${product.id}" class="btn btn-outline-gold btn-sm">
                                            View
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    `;
                    container.append(productCard);
                });
            }
            
            function addToComparison(productId) {
                const product = products.find(p => p.id === productId);
                if (!product) return;
                
                // Get existing comparison items or initialize empty array
                let comparisonItems = JSON.parse(localStorage.getItem('comparisonItems')) || [];
                
                // Check if product already in comparison
                if (!comparisonItems.includes(productId)) {
                    if (comparisonItems.length >= 4) {
                        alert('Maximum 4 products can be compared at once. Please remove some items from comparison first.');
                        return;
                    }
                    
                    comparisonItems.push(productId);
                    localStorage.setItem('comparisonItems', JSON.stringify(comparisonItems));
                    
                    // Show success message
                    showAlert(`"${product.name}" added to comparison. Visit <a href="comparison.html" class="alert-link">Comparison Page</a> to view.`, 'success');
                } else {
                    showAlert('This product is already in your comparison list.', 'info');
                }
            }
            
            function showAlert(message, type) {
                const alert = `
                    <div class="alert alert-${type} alert-dismissible fade show position-fixed top-0 start-50 translate-middle-x mt-3" 
                         role="alert" style="z-index: 1060; width: 90%; max-width: 500px;">
                        ${message}
                        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                    </div>
                `;
                $('body').append(alert);
                
                // Auto remove after 5 seconds
                setTimeout(() => {
                    $('.alert').alert('close');
                }, 5000);
            }
        });
        
        // Global function to change main image
        window.changeMainImage = function(src) {
            $('#mainProductImage').attr('src', src);
            $('.product-thumbnails img').removeClass('active');
            $(`.product-thumbnails img[src="${src}"]`).addClass('active');
        };
    </script>
</body>
</html>
