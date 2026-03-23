
⸻

✅ TASK 2 CHECKLIST – Greenfield Local Hub

⸻

🧱 1. Project Setup

☐ Create project folder structure
☐ Create core files:
	•	index.html
	•	products.html
	•	basket.html
	•	orders.html
	•	app.js
	•	style.css

☐ Link CSS + JS correctly

<link rel="stylesheet" href="style.css">
<script src="app.js"></script>


⸻

👤 2. User Registration & Login

☐ Create registration form
☐ Validate inputs (no empty fields)
☐ Store user data
☐ Create login system
☐ Redirect user after login

🔑 Code Snippet (Register/Login)

function register() {
  let user = regUser.value;
  let pass = regPass.value;

  if (!user || !pass) {
    alert("Fill all fields");
    return;
  }

  localStorage.setItem(user, pass);
}

function login() {
  let storedPass = localStorage.getItem(logUser.value);

  if (storedPass === logPass.value) {
    localStorage.setItem("loggedInUser", logUser.value);
    window.location.href = "products.html";
  } else {
    alert("Invalid login");
  }
}

☐ Screenshot:
	•	Successful register
	•	Failed login
	•	Successful login

⸻

🛍 3. Product Browsing Page

☐ Create product list (hardcoded JSON)
☐ Display products dynamically
☐ Show:
	•	Name
	•	Price
	•	Description

📦 Code Snippet (Product Data)

let products = [
  {id: 1, name: "Apples", price: 2, stock: 10},
  {id: 2, name: "Milk", price: 1.5, stock: 5}
];

🖥 Display Products

function loadProducts() {
  let container = document.getElementById("products");

  products.forEach(p => {
    container.innerHTML += `
      <div>
        <h3>${p.name}</h3>
        <p>£${p.price}</p>
        <button onclick="addToBasket(${p.id})">Add</button>
      </div>
    `;
  });
}

☐ Screenshot product page

⸻

🧺 4. Basket System

☐ Add items to basket
☐ Store basket in LocalStorage
☐ Display basket items
☐ Calculate total

🧺 Add to Basket

function addToBasket(id) {
  let basket = JSON.parse(localStorage.getItem("basket")) || [];
  basket.push(id);
  localStorage.setItem("basket", JSON.stringify(basket));
}

💰 Calculate Total

function getTotal() {
  let basket = JSON.parse(localStorage.getItem("basket")) || [];
  let total = 0;

  basket.forEach(id => {
    let product = products.find(p => p.id === id);
    total += product.price;
  });

  return total;
}

☐ Screenshot basket + total

⸻

📦 5. Order System

☐ Create “Place Order” button
☐ Save order to LocalStorage
☐ Clear basket after order

📥 Place Order

function placeOrder() {
  let basket = JSON.parse(localStorage.getItem("basket")) || [];
  let orders = JSON.parse(localStorage.getItem("orders")) || [];

  orders.push({
    user: localStorage.getItem("loggedInUser"),
    items: basket,
    date: new Date().toLocaleString()
  });

  localStorage.setItem("orders", JSON.stringify(orders));
  localStorage.removeItem("basket");
}

☐ Screenshot order placed

⸻

📜 6. Order History

☐ Display previous orders
☐ Filter by logged-in user

📄 Show Orders

function loadOrders() {
  let orders = JSON.parse(localStorage.getItem("orders")) || [];
  let user = localStorage.getItem("loggedInUser");

  let userOrders = orders.filter(o => o.user === user);

  userOrders.forEach(o => {
    console.log(o);
  });
}

☐ Screenshot order history

⸻

⭐ 7. Loyalty Points (HIGH MARK FEATURE)

☐ Add points per order
☐ Store points per user
☐ Display points

🎯 Loyalty Points

function addPoints(amount) {
  let user = localStorage.getItem("loggedInUser");
  let points = parseInt(localStorage.getItem(user + "_points")) || 0;

  points += amount;
  localStorage.setItem(user + "_points", points);
}

☐ Screenshot points increasing

⸻

📊 8. Stock Control (HIGH MARK)

☐ Reduce stock when order placed
☐ Prevent ordering if out of stock

if (product.stock <= 0) {
  alert("Out of stock");
  return;
}


⸻

🧑‍🌾 9. Producer Features (OPTIONAL TOP BAND)

☐ Add product form
☐ Update stock
☐ View orders

⸻

🧪 10. Testing Evidence

☐ Use your test plan
☐ Record:
	•	Expected result
	•	Actual result
	•	Pass/Fail

📊 Example Table Entry

Test	Expected	Result	Status
Login valid	Redirect	Works	Pass
Empty register	Error	Works	Pass


⸻

📸 11. Screenshots

☐ Login/Register
☐ Product page
☐ Basket
☐ Order placed
☐ Order history
☐ Loyalty system

⸻

📝 12. Evaluation (TOP BAND)

☐ Strengths (functionality, usability)
☐ Weaknesses (security, scalability)
☐ Improvements (database, UI, security)
☐ Link back to requirements

⸻

🧠 Final Tip (Important for Marks)

Every feature you build:
➡️ LINK IT BACK to your Task 1 design
➡️ SHOW EVIDENCE (screenshots + testing)
➡️ EXPLAIN decisions (in the log)
