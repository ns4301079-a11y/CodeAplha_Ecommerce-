<!DOCTYPE html>
<html>

<head>
  <title>My E-Commerce Store</title>

  <style>
    body{
      font-family: Arial;
      background:#f5f5f5;
      text-align:center;
      padding:20px;
    }

    h1{
      color:#333;
    }

    .product{
      background:white;
      padding:20px;
      margin:20px;
      border-radius:10px;
      display:inline-block;
      width:220px;
      box-shadow:0 0 10px gray;
    }

    button{
      background:blue;
      color:white;
      border:none;
      padding:10px;
      border-radius:5px;
      cursor:pointer;
      margin-top:10px;
    }

    #cart{
      background:white;
      padding:20px;
      margin-top:30px;
      border-radius:10px;
      box-shadow:0 0 10px gray;
    }

    li{
      margin:10px;
    }

  </style>

</head>

<body>

  <h1>🛒 My E-Commerce Store</h1>

  <!-- Products -->

  <div class="product">
    <h2>Shoes</h2>
    <p>₹999</p>
    <button onclick="addToCart({name:'Shoes',price:999})">
      Add to Cart
    </button>
  </div>

  <div class="product">
    <h2>Watch</h2>
    <p>₹1499</p>
    <button onclick="addToCart({name:'Watch',price:1499})">
      Add to Cart
    </button>
  </div>

  <!-- Cart -->

  <div id="cart">
    <h2>Cart Items</h2>

    <ul id="cartItems"></ul>

    <h3 id="total">Total: ₹0</h3>

    <button onclick="checkout()">Checkout</button>

  </div>

  <script>

    let cart = [];

    function addToCart(product){
      cart.push(product);
      displayCart();
    }

    function displayCart(){

      let cartItems =
      document.getElementById("cartItems");

      cartItems.innerHTML = "";

      let total = 0;

      cart.forEach((item,index)=>{

        total += item.price;

        let li =
        document.createElement("li");

        li.innerHTML = `
          ${item.name} - ₹${item.price}
          <button onclick="removeItem(${index})">
            Remove
          </button>
        `;

        cartItems.appendChild(li);

      });

      document.getElementById("total")
      .innerText = "Total: ₹" + total;

    }

    function removeItem(index){
      cart.splice(index,1);
      displayCart();
    }

    function checkout(){
      if(cart.length === 0){
        alert("Cart is empty!");
      } else {
        alert("Order placed successfully 🎉");
        cart = [];
        displayCart();
      }
    }

  </script>

</body>

</html>