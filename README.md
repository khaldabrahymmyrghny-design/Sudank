<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سوق وترويجات السودان</title>
    <style>
        body {
            font-family: Tahoma, Arial, sans-serif;
            background-color: #f1f5f9;
            color: #1e293b;
            margin: 0;
            padding: 0;
        }
        header {
            background: linear-gradient(135deg, #065f46, #10b981);
            color: white;
            padding: 25px 15px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        header h1 { margin: 0 0 8px 0; font-size: 24px; }
        header p { margin: 0; font-size: 14px; opacity: 0.9; }
        
        .container {
            max-width: 600px;
            margin: auto;
            padding: 15px;
        }
        
        /* قسم إضافة إعلان جديد */
        .add-box {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            margin-bottom: 25px;
            border-top: 4px solid #10b981;
        }
        .add-box h2 { margin-top: 0; font-size: 18px; color: #065f46; }
        input, textarea, select {
            width: 100%;
            padding: 10px;
            margin-bottom: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: inherit;
        }
        .submit-btn {
            background-color: #065f46;
            color: white;
            border: none;
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }

        /* بطاقات المنتجات المعروضة */
        .section-title { font-size: 20px; margin-bottom: 15px; color: #0f172a; }
        .product-card {
            background: white;
            border-radius: 12px;
            padding: 18px;
            margin-bottom: 15px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.06);
        }
        .badge {
            background: #dcfce7;
            color: #166534;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }
        .product-title { font-size: 18px; font-weight: bold; margin: 10px 0 5px; }
        .price { color: #059669; font-size: 17px; font-weight: bold; margin-bottom: 8px; }
        .desc { color: #475569; font-size: 14px; line-height: 1.5; margin-bottom: 15px; }
        .buy-btn {
            display: block;
            text-align: center;
            background: #25d366;
            color: white;
            text-decoration: none;
            padding: 10px;
            border-radius: 8px;
            font-weight: bold;
        }
    </style>
</head>
<body>

<header>
    <h1>🇸🇩 منصة ترويجات السودان</h1>
    <p>اعرض منتجاتك وخدماتك مجاناً وتواصل مع المشترين مباشرة</p>
</header>

<div class="container">

    <!-- نموذج يتيح للناس إرسال منتجاتهم إليك لعرضها -->
    <div class="add-box">
        <h2>📢 هل لديك منتج؟ أضف إعلانك الآن</h2>
        <input type="text" id="pName" placeholder="اسم المنتج أو الخدمة (مثال: عسل سدر طبيعي)">
        <input type="text" id="pPrice" placeholder="السعر بالجنيه السوداني (مثال: 25,000 جنيه)">
        <input type="text" id="pCity" placeholder="المدينة / الولاية (مثال: الدبة، بورتسودان، عطبرة)">
        <textarea id="pDesc" rows="2" placeholder="تفاصيل إضافية ورقم التواصل..."></textarea>
        <button class="submit-btn" onclick="sendAd()">إرسال الإعلان للنشر عبر واتساب</button>
    </div>

    <h2 class="section-title">🔥 أحدث العروض والمنتجات</h2>

    <!-- المنتج الأول (عدّل بياناته كما تشاء) -->
    <div class="product-card">
        <span class="badge">الدبة - الولاية الشمالية</span>
        <div class="product-title">تمور فاخرة إنتاج الموسم</div>
        <div class="price">السعر: 15,000 جنيه سوداني</div>
        <div class="desc">تمر ممتاز نظيف ومعبأ بعناية، متوفر التوصيل داخل المدينة وللولايات.</div>
        <a href="https://wa.meً، أريد الاستفسار عن عرض التمور في الموقع" class="buy-btn">اطلب الآن عبر واتساب</a>
    </div>

    <!-- المنتج الثاني (يمكنك تكرار هذا القالب لإضافة منتجات جديدة) -->
    <div class="product-card">
        <span class="badge">توصيل لكل الولايات</span>
        <div class="product-title">منظومة طاقة شمسية متكاملة</div>
        <div class="price">السعر: حسب الطلب</div>
        <div class="desc">ألواح شمسية وبطاريات عالية الجودة مع التركيب والضمان.</div>
        <a href="https://wa.meً، أريد الاستفسار عن منظومة الطاقة الشمسية" class="buy-btn">اطلب الآن عبر واتساب</a>
    </div>

</div>

<script>
    // ضع رقم واتسابك هنا مكان الأصفار (مع مفتاح السودان 249 وبدون علامة +)
    const myWhatsApp = "249964383253";

    function sendAd() {
        const name = document.getElementById("pName").value;
        const price = document.getElementById("pPrice").value;
        const city = document.getElementById("pCity").value;
        const desc = document.getElementById("pDesc").value;

        if (!name || !price) {
            alert("يرجى كتابة اسم المنتج والسعر أولاً!");
            return;
        }

        const message = `طلب نشر إعلان جديد في الموقع:%0A*المنتج:* ${name}%0A*السعر:* ${price}%0A*المدينة:* ${city}%0A*التفاصيل:* ${desc}`;
        window.open(`https://wa.me{myWhatsApp}?text=${message}`, "_blank");
    }
</script>

</body>
</html>

متجر سوداني
