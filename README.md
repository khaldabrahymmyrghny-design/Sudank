<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مورغاني استور</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f2;
}

header {
    background: #075c38;
    color: white;
    padding: 25px;
    text-align: center;
    border-radius: 0 0 25px 25px;
}

.balance {
    background: white;
    margin: 20px;
    padding: 25px;
    border-radius: 18px;
    text-align: center;
    box-shadow: 0 3px 12px #ddd;
}

.balance h1 {
    color: #087744;
    font-size: 30px;
}

.container {
    padding: 20px;
}

input {
    width: 100%;
    padding: 14px;
    margin: 9px 0;
    border: 1px solid #ddd;
    border-radius: 10px;
    font-size: 16px;
}

button {
    width: 100%;
    padding: 14px;
    background: #087744;
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 17px;
    cursor: pointer;
}

h3 {
    color: #075c38;
}

#history {
    background: white;
    padding: 15px;
    border-radius: 12px;
    margin-top: 20px;
}

</style>
</head>

<body>

<header>
    <h2>مورغاني استور</h2>
    <p>خدمات التحويل المالي السوداني</p>
</header>

<div class="balance">
    <p>رصيدك الحالي</p>
    <h1 id="balance">100,000 SDG</h1>
</div>

<div class="container">

<h3>تحويل الأموال</h3>

<input type="text" id="receiver"
placeholder="رقم حساب المستلم">

<input type="number" id="amount"
placeholder="المبلغ بالجنيه السوداني">

<button onclick="transfer()">تأكيد التحويل</button>

<h3>سجل العمليات</h3>

<div id="history">
    لا توجد عمليات حتى الآن
</div>

</div>

<script>

let balance = 100000;

let transactions = [];

function transfer() {

    let receiver = document.getElementById("receiver").value;
    let amount = Number(document.getElementById("amount").value);

    if (!receiver || !Number.isFinite(amount) || amount <= 0) {
        alert("يرجى إدخال بيانات صحيحة");
        return;
    }

    if (amount > balance) {
        alert("الرصيد غير كافٍ");
        return;
    }

    balance -= amount;

    document.getElementById("balance").innerText =
        balance.toLocaleString("en-US") + " SDG";

    transactions.push(
        "تحويل تجريبي بقيمة " +
        amount.toLocaleString("en-US") +
        " جنيه إلى الحساب " + receiver
    );

    document.getElementById("history").innerHTML =
        transactions.map(item =>
            "<p>" + item + "</p>"
        ).join("");

    document.getElementById("receiver").value = "";
    document.getElementById("amount").value = "";

    alert("تم تسجيل التحويل التجريبي بنجاح");
}

</script>

</body>
</html>
