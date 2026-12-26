<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجري الإلكتروني - بيع وشراء</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary: #10b981;
            --danger: #ef4444;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: var(--bg); color: var(--text); padding-bottom: 50px; }
        
        /* الهيدر */
        header {
            background: var(--card); padding: 15px 5%; display: flex; justify-content: space-between;
            align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); position: sticky; top: 0; z-index: 100;
            flex-wrap: wrap; gap: 10px;
        }
        .logo { font-size: 1.5rem; font-weight: bold; color: var(--primary); }
        .nav-buttons { display: flex; gap: 10px; flex-wrap: wrap; }
        
        /* الأزرار */
        button {
            padding: 10px 18px; border: none; border-radius: 8px; cursor: pointer; font-weight: bold;
            transition: 0.2s; font-size: 0.95rem;
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-dark); }
        .btn-success { background: var(--secondary); color: white; }
        .btn-success:hover { opacity: 0.9; }
        .btn-danger { background: var(--danger); color: white; padding: 5px 10px; }
        .btn-outline { background: transparent; border: 2px solid var(--primary); color: var(--primary); }
        .btn-outline:hover { background: var(--primary); color: white; }

        /* شريط البحث والتصنيف */
        .controls {
            max-width: 1200px; margin: 20px auto; padding: 0 20px;
            display: flex; gap: 15px; flex-wrap: wrap;
        }
        .controls input, .controls select {
            padding: 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 1rem; flex: 1; min-width: 200px;
        }

        /* شبكة المنتجات */
        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
        .products-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 20px;
        }
        .product-card {
            background: var(--card); border-radius: 12px; overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05); display: flex; flex-direction: column; justify-content: space-between;
            transition: transform 0.2s;
        }
        .product-card:hover { transform: translateY(-5px); }
        .product-img { width: 100%; height: 200px; object-fit: cover; background: #e2e8f0; }
        .product-info { padding: 15px; }
        .product-cat { font-size: 0.8rem; color: #64748b; background: #f1f5f9; padding: 3px 8px; border-radius: 4px; }
        .product-title { font-size: 1.15rem; margin: 8px 0; font-weight: bold; }
        .product-price { font-size: 1.25rem; color: var(--secondary); font-weight: bold; margin-bottom: 12px; }
        .product-card button { width: 100%; }

        /* النوافذ المنبثقة (Modals) */
        .modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5); justify-content: center; align-items: center; z-index: 1000; padding: 20px;
        }
        .modal.active { display: flex; }
        .modal-content {
            background: var(--card); padding: 25px; border-radius: 12px; width: 100%; max-width: 450px;
            max-height: 90vh; overflow-y: auto; position: relative;
        }
        .close-btn {
            position: absolute; top: 15px; left: 15px; background: #e2e8f0; color: #333;
            width: 32px; height: 32px; border-radius: 50%; padding: 0; font-size: 1.2rem;
        }
        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-group input, .form-group select {
            width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 8px;
        }

        /* عناصر السلة */
        .cart-item {
            display: flex; justify-content: space-between; align-items: center;
            border-bottom: 1px solid #e2e8f0; padding: 10px 0; gap: 10px;
        }
        .cart-controls { display: flex; align-items: center; gap: 8px; }
        .cart-controls button { padding: 4px 10px; }
        .total-box { margin-top: 20px; font-size: 1.2rem; font-weight: bold; text-align: left; }

        /* إشعارات */
        .toast {
            position: fixed; bottom: 20px; right: 20px; background: #1e293b; color: white;
            padding: 12px 24px; border-radius: 8px; display: none; z-index: 2000; box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
    </style>
</head>
<body>

    <!-- الهيدر العلوي -->
    <header>
        <div class="logo">🛒 سوقنا الإلكتروني</div>
        <div class="nav-buttons">
            <button class="btn-outline" onclick="openModal('subscribeModal')">🔔 اشتراك في النشرة</button>
            <button class="btn-success" onclick="openModal('sellModal')">➕ بيع منتج جديد</button>
            <button class="btn-primary" onclick="openModal('cartModal')">🛍️ السلة (<span id="cartCount">0</span>)</button>
        </div>
    </header>

    <!-- البحث والتصفية -->
    <div class="controls">
        <input type="text" id="searchInput" placeholder="ابحث عن منتج..." onkeyup="filterProducts()">
        <select id="categoryFilter" onchange="filterProducts()">
            <option value="all">جميع الأقسام</option>
            <option value="إلكترونيات">إلكترونيات</option>
            <option value="ملابس">ملابس</option>
            <option value="أثاث ومنزل">أثاث ومنزل</option>
            <option value="أخرى">أخرى</option>
        </select>
    </div>

    <!-- عرض المنتجات -->
    <div class="container">
        <div class="products-grid" id="productsGrid"></div>
    </div>

    <!-- نافذة السلة -->
    <div class="modal" id="cartModal">
        <div class="modal-content">
            <button class="close-btn" onclick="closeModal('cartModal')">&times;</button>
            <h2 style="margin-bottom: 15px;">🛍️ سلة المشتريات</h2>
            <div id="cartItems"></div>
            <div class="total-box">الإجمالي: <span id="cartTotal">0</span> $</div>
            <button class="btn-success" style="width: 100%; margin-top: 15px;" onclick="checkout()">✅ إتمام الشراء الآن</button>
        </div>
    </div>

    <!-- نافذة بيع منتج (إضافة منتج) -->
    <div class="modal" id="sellModal">
        <div class="modal-content">
            <button class="close-btn" onclick="closeModal('sellModal')">&times;</button>
            <h2 style="margin-bottom: 15px;">➕ أعرض منتجك للبيع</h2>
            <form onsubmit="addNewProduct(event)">
                <div class="form-group">
                    <label>اسم المنتج</label>
                    <input type="text" id="prodName" required placeholder="مثال: هاتف ذكي، ساعة يد...">
                </div>
                <div class="form-group">
                    <label>السعر ($)</label>
                    <input type="number" id="prodPrice" required min="1" placeholder="مثال: 150">
                </div>
                <div class="form-group">
                    <label>القسم</label>
                    <select id="prodCategory">
                        <option value="إلكترونيات">إلكترونيات</option>
                        <option value="ملابس">ملابس</option>
                        <option value="أثاث ومنزل">أثاث ومنزل</option>
                        <option value="أخرى">أخرى</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>رابط الصورة (اختياري)</label>
                    <input type="url" id="prodImage" placeholder="https://example.com">
                </div>
                <button type="submit" class="btn-success" style="width: 100%;">نشر المنتج في المتجر</button>
            </form>
        </div>
    </div>

    <!-- نافذة الاشتراك -->
    <div class="modal" id="subscribeModal">
        <div class="modal-content">
            <button class="close-btn" onclick="closeModal('subscribeModal')">&times;</button>
            <h2 style="margin-bottom: 10px;">🔔 اشترك ليصلك كل جديد</h2>
            <p style="color: #64748b; margin-bottom: 15px;">احصل على إشعارات بأحدث العروض والمنتجات المضافة يومياً.</p>
            <form onsubmit="handleSubscribe(event)">
                <div class="form-group">
                    <label>الاسم</label>
                    <input type="text" id="subName" required placeholder="أدخل اسمك">
                </div>
                <div class="form-group">
                    <label>البريد الإلكتروني</label>
                    <input type="email" id="subEmail" required placeholder="name@example.com">
                </div>
                <button type="submit" class="btn-primary" style="width: 100%;">تأكيد الاشتراك</button>
            </form>
        </div>
    </div>

    <!-- رسالة الإشعارات -->
    <div class="toast" id="toast"></div>

    <script>
        // بيانات افتراضية للمتجر عند التشغيل لأول مرة
        const defaultProducts = [
            { id: 1, name: "سماعة رأس لاسلكية", price: 85, category: "إلكترونيات", image: "https://unsplash.com" },
            { id: 2, name: "ساعة ذكية رياضية", price: 120, category: "إلكترونيات", image: "https://unsplash.com" },
            { id: 3, name: "حقيبة ظهر عصرية", price: 45, category: "ملابس", image: "https://unsplash.com" },
