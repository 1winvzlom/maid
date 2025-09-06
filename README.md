<!DOCTYPE html>
<html lang="tg">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Магазини Ман</title>
  <style>
    body { 
      font-family: Arial, sans-serif; 
      background: rgba(255, 165, 0, 0.7); 
      margin: 0; 
      padding: 0; 
    }
    .container { width: 90%; margin: auto; padding: 20px; }
    .search-box { text-align:center; margin-bottom: 20px; }
    .search-box input { width: 60%; padding: 8px; font-size: 14px; border-radius: 6px; border: 1px solid #000; }
    .search-box button { padding: 8px 12px; font-size: 14px; border-radius: 6px; border: none; background: black; color: white; cursor: pointer; }

    .products { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin-top: 20px; }
    .product { border: 2px solid #000; border-radius: 12px; padding: 10px; text-align: center; background: #fff; cursor: pointer; position: relative; }
    .product img { width: 100%; height: 120px; object-fit: cover; border-radius: 8px; }
    .price { font-weight: bold; margin: 5px 0; }
    .name { font-size: 16px; margin-bottom: 5px; }

    .admin-toggle { position: fixed; top: 10px; right: 10px; width: 30px; height: 30px; background: rgba(255,165,0,0.7); color: white; border-radius: 50%; text-align: center; line-height: 30px; cursor: pointer; font-weight: bold; z-index: 100; }

    .login-box { display: none; position: fixed; top: 50px; right: 10px; border: 1px solid #000; border-radius: 6px; padding: 10px; background: rgba(255,165,0,0.7); font-size: 12px; text-align: center; z-index: 100; }
    .login-box input { width: 120px; padding: 4px; margin-bottom: 4px; font-size: 12px; }
    .login-box button { padding: 3px 6px; font-size: 12px; background: rgba(255,165,0,0.7); color: white; border: none; border-radius: 4px; cursor: pointer; }

    .admin-panel { display: none; margin-top: 20px; padding: 20px; border: 2px solid #000; background: rgba(255, 165, 0, 0.7); border-radius: 10px; }
    .admin-panel input, .admin-panel textarea { display: block; width: 100%; margin: 10px 0; padding: 10px; }
    .delete-btn { position: absolute; top: 5px; right: 5px; background: rgba(255, 165, 0, 0.7); color: white; border: none; border-radius: 4px; padding: 2px 6px; cursor: pointer; font-size: 12px; display: none; }

    .modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); justify-content: center; align-items: center; }
    .modal-content { background: #fff; padding: 20px; border-radius: 12px; width: 350px; text-align: center; position: relative; }
    .modal-content img { width: 100%; border-radius: 10px; }
    .modal h2 { margin: 10px 0; }
    .modal p { margin: 5px 0; }
    .modal .links { display: flex; flex-direction: column; align-items: flex-start; margin-top: 10px; text-align: left; }
    .modal .links a { display: flex; align-items: center; text-decoration: none; color: black; margin: 5px 0; }
    .modal .links img { width: 24px; margin-right: 8px; }
    .close-btn { position: absolute; top: 10px; right: 10px; background: red; color: #fff; border: none; border-radius: 50%; width: 25px; height: 25px; cursor: pointer; }
    .pdf-btn { margin-top: 15px; padding: 10px 15px; background: black; color: white; border: none; border-radius: 6px; cursor: pointer; }
  </style>
</head>
<body>
  <div class="container">
    <h1 style="text-align:center; color: rgba(0,0,0,0.7); font-weight: bold;">МАГАЗИНИ НАВИ МО</h1>
    
    <!-- Поиск -->
    <div class="search-box">
      <input type="text" id="searchInput" placeholder="Номи молро нависед...">
      <button onclick="searchProduct()">🔎 Ҷустуҷӯ</button>
    </div>

    <div class="products" id="products"></div>

    <div class="admin-toggle" onclick="toggleLogin()">⚙️</div>

    <div class="login-box" id="loginBox">
      <input type="password" id="password" placeholder="Парол">
      <button onclick="login()">OK</button>
    </div>

    <div class="admin-panel" id="admin">
      <h2>Илова кардани мол</h2>
      <input type="text" id="name" placeholder="Номи мол">
      <input type="text" id="price" placeholder="Нарх">
      <input type="file" id="image">
      <textarea id="desc" placeholder="Дар бораи мол..."></textarea>
      <input type="text" id="whatsapp" placeholder="Номер WhatsApp">
      <input type="text" id="instagram" placeholder="Instagram силка">
      <input type="text" id="tiktok" placeholder="TikTok силка">
      <button onclick="addProduct()">Илова кардан</button>
    </div>
  </div>

  <div class="modal" id="modal">
    <div class="modal-content">
      <button class="close-btn" onclick="closeModal()">×</button>
      <img id="mImg" src="">
      <h2 id="mName"></h2>
      <p id="mPrice"></p>
      <p id="mDesc"></p>
      <div class="links" id="mLinks"></div>
      <button class="pdf-btn" onclick="downloadPDF()">📄 PDF</button>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script>
    const ADMIN_PASS = "Habibul*2009";
    let currentProduct = {};
    let adminLoggedIn = false;
    let allProducts = [];

    function toggleLogin() {
      let box = document.getElementById("loginBox");
      box.style.display = box.style.display === "block" ? "none" : "block";
    }

    function login() {
      let pass = document.getElementById("password").value;
      if(pass === ADMIN_PASS) {
        document.getElementById("admin").style.display = "block";
        document.getElementById("loginBox").style.display = "none";
        adminLoggedIn = true;
        showDeleteButtons();
        alert("Парол дуруст! Админ панел кушода шуд.");
      } else {
        alert("Парол нодуруст аст!");
      }
    }

    function showDeleteButtons() {
      if(adminLoggedIn) {
        document.querySelectorAll(".delete-btn").forEach(btn => btn.style.display = "block");
      }
    }

    function addProduct() {
      let name = document.getElementById("name").value.toLowerCase();
      let price = document.getElementById("price").value;
      let desc = document.getElementById("desc").value;
      let whatsapp = document.getElementById("whatsapp").value;
      let instagram = document.getElementById("instagram").value;
      let tiktok = document.getElementById("tiktok").value;
      let imageFile = document.getElementById("image").files[0];

      let reader = new FileReader();
      reader.onload = function(e) {
        let imgSrc = e.target.result;

        let productDiv = document.createElement("div");
        productDiv.className = "product";
        productDiv.innerHTML = `
          <img src="${imgSrc}" alt="Акс">
          <div class="price">${price} сом</div>
          <div class="name">${name}</div>
          <button class="delete-btn" onclick="deleteProduct(this)">Удалить</button>
        `;
        if(adminLoggedIn) productDiv.querySelector(".delete-btn").style.display = "block";

        productDiv.onclick = function(e) {
          if(!e.target.classList.contains('delete-btn')){
            openModal({name, price, desc, whatsapp, instagram, tiktok, imgSrc});
          }
        };

        document.getElementById("products").appendChild(productDiv);
        allProducts.push({element: productDiv, name: name});
      };
      if(imageFile) reader.readAsDataURL(imageFile);
    }

    function deleteProduct(btn) {
      if(confirm("Оё шумо воқеан мехоҳед ин молро удал кунед?")) {
        let parent = btn.parentElement;
        allProducts = allProducts.filter(p => p.element !== parent);
        parent.remove();
      }
    }

    function searchProduct() {
      let query = document.getElementById("searchInput").value.toLowerCase();
      allProducts.forEach(p => {
        if(p.name.includes(query)) p.element.style.display = "block";
        else p.element.style.display = "none";
      });
    }

    function openModal(product) {
      currentProduct = product;
      document.getElementById("mImg").src = product.imgSrc;
      document.getElementById("mName").innerText = product.name;
      document.getElementById("mPrice").innerText = product.price + " сом";
      document.getElementById("mDesc").innerText = product.desc;

      let links = "";
      if(product.whatsapp) links += `<a href="https://wa.me/${product.whatsapp}" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/733/733585.png"> ${product.whatsapp}</a>`;
      if(product.instagram) links += `<a href="${product.instagram}" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png"> Instagram</a>`;
      if(product.tiktok) links += `<a href="${product.tiktok}" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/3046/3046121.png"> TikTok</a>`;
      document.getElementById("mLinks").innerHTML = links;

      document.getElementById("modal").style.display = "flex";
    }

    function closeModal() { document.getElementById("modal").style.display = "none"; }

    async function downloadPDF() {
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();
      doc.setFontSize(18); doc.text(currentProduct.name, 10, 20);
      doc.setFontSize(14); doc.text("Нарх: " + currentProduct.price + " сом", 10, 30);
      doc.text("Дар бораи мол:", 10, 40); doc.text(currentProduct.desc, 10, 50);
      let y = 70;
      if(currentProduct.whatsapp) { doc.text("WhatsApp: " + currentProduct.whatsapp, 10, y); y+=10; }
      if(currentProduct.instagram) { doc.text("Instagram: " + currentProduct.instagram, 10, y); y+=10; }
      if(currentProduct.tiktok) { doc.text("TikTok: " + currentProduct.tiktok, 10, y); }
      doc.save(currentProduct.name + ".pdf");
    }
  </script>
</body>
</html>
