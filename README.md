<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Showroom Mô Tô Cao Cấp</title>
<section class="hero">
  <div class="hero-content">
    <h1>🏍️ MOTO WORLD - NƠI ĐAM MÊ BẮT ĐẦU!!!</h1>
    <p> CHƠI XE ĐỪNG ĐỂ BỊ XE CHƠI!!!</p>
    <a href="#shop" class="btn-hero">Khám phá ngay</a>
<!-- Nút mở chat -->
<button class="help-btn" onclick="toggleHelp()">💬 Hỗ trợ</button>

<!-- Hộp chat -->
<div id="chat-box">
  <div class="chat-header">
    <h3>Hỗ trợ khách hàng</h3>
    <button class="close" onclick="toggleHelp()">✖</button>
  </div>
  <div class="chat-body" id="chat-body">
    <div class="bot-msg">Xin chào! 👋 Tôi là trợ lý MotoWorld. Bạn cần giúp về xe hay giá cả?</div>
  </div>
  <div class="chat-footer">
    <input type="text" id="chat-input" placeholder="Nhập câu hỏi của bạn...">
    <button onclick="sendChat()">Gửi</button>
  </div>
</div>
    
  </div>
</div>
    
  </div>
</section>
<style>
  
  .hero {
  position: relative;
  width: 100%;
  height: 85vh;
 background-image :("https://lh3.googleusercontent.com/gg-dl/AJfQ9KQRtoiKni7l8GyP2PSDik7icdrWwB4MhTmDKQkX3cqDymz7Eo1FcYPhD3TzZ3bhnrrfwk_oHnNX_JSgYGVh1Y_oZEe0R3srW1oSywjclwmifMiAg4wInVopM1sof6Dow-78eoGfUMxZNCi_LLKRF3Xy_SoHeZUVxboKjTf9-Tggh2I-JQ=s1024-rj");
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  overflow: front;
}

.hero::after {
  content: "";
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(0, 0, 0, 0.5);
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
}

.hero h1 {
  font-size: 2.8rem;
  font-weight: 700;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.hero p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.btn-hero {
  background: #ff0000;
  padding: 0.8rem 2rem;
  color: white;
  border-radius: 50px;
  font-weight: 600;
  text-decoration: none;
  transition: 0.3s;
}

.btn-hero:hover {
  background: #d60000;
  transform: scale(1.05);
}

  body {font-family: Arial, sans-serif; background:#0d0d0d; color:#eee; margin:0;}
  header {text-align:center; padding:20px; background:#111; font-size:26px; letter-spacing:2px;}
  .controls {display:flex; flex-wrap:wrap; justify-content:center; background:#111; padding:10px; gap:10px;}
  select, input {padding:10px; border-radius:8px; border:none; font-size:16px;}
  input {width:250px;}
  .container {display:grid; grid-template-columns:repeat(auto-fit, minmax(300px,1fr)); gap:20px; padding:20px;}
  .bike-card {background:#1a1a1a; border-radius:12px; padding:15px; box-shadow:0 0 10px #000;}
  .bike-card img {width:400px; border-radius:10px;}
  .bike-card h3 {margin:10px 0 5px;}
  .price {color:#0ff;}
  button {background:#ff6600; color:white; border:none; padding:10px 15px; border-radius:8px; cursor:pointer;}
  button:hover {background:#ffaa00;}
  .tech {display:none; margin-top:10px; background:#111; padding:10px; border-radius:8px; font-size:14px;}
  .tech b {color:#0ff;}
  /* --- Nút tròn nhỏ góc phải --- */
.help-btn {
  position: fixed;
  bottom: 20px;
  right: 25px;
  background-color: #ff0000;
  color: white;
  border: none;
  border-radius: 50px;
  padding: 15px 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 10px rgba(0,0,0,0.3);
  transition: 0.3s;
  z-index: 1000;
}
.help-btn:hover {
  background-color: #d40000;
  transform: scale(1.05);
}

/* Nút mở chat */
.help-btn {
  position: fixed;
  bottom: 20px;
  right: 25px;
  background-color: #ff0000;
  color: white;
  border: none;
  border-radius: 50px;
  padding: 15px 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 10px rgba(0,0,0,0.3);
  transition: 0.3s;
  z-index: 1000;
}
.help-btn:hover {
  background-color: #d40000;
  transform: scale(1.05);
}

/* Hộp chat */
#chat-box {
  position: fixed;
  bottom: 80px;
  right: 25px;
  width: 300px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 0 15px rgba(0,0,0,0.3);
  display: none;
  flex-direction: column;
  overflow: hidden;
  z-index: 999;
}
.chat-header {
  background: #ff0000;
  color: white;
  padding: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.chat-header h3 {
  margin: 0;
  font-size: 16px;
}
.chat-header .close {
  background: transparent;
  color: white;
  font-size: 18px;
  border: none;
  cursor: pointer;
}
.chat-body {
  height: 250px;
  overflow-y: auto;
  padding: 10px;
  background: #f9f9f9;
  font-size: 14px;
}
.chat-body div {
  margin-bottom: 10px;
}
.bot-msg {
  background: #eee;
  color: #333;
  padding: 8px 10px;
  border-radius: 10px;
  max-width: 80%;
}
.user-msg {
  background: #ff0000;
  color: white;
  padding: 8px 10px;
  border-radius: 10px;
  max-width: 80%;
  margin-left: auto;
}
.chat-footer {
  display: flex;
  border-top: 1px solid #ddd;
}
.chat-footer input {
  flex: 1;
  padding: 10px;
  border: none;
  font-size: 14px;
}
.chat-footer button {
  background: #ff0000;
  color: white;
  border: none;
  padding: 0 15px;
  cursor: pointer;
}
</style>

<script>
function toggleHelp() {
  const chat = document.getElementById("chat-box");
  chat.style.display = chat.style.display === "flex" ? "none" : "flex";
}

function sendChat() {
  const input = document.getElementById("chat-input");
  const chatBody = document.getElementById("chat-body");
  const msg = input.value.trim();
  if (!msg) return;

  // Hiển thị tin nhắn người dùng
  const userMsg = document.createElement("div");
  userMsg.className = "user-msg";
  userMsg.textContent = msg;
  chatBody.appendChild(userMsg);

  // Cuộn xuống cuối
  chatBody.scrollTop = chatBody.scrollHeight;

  // Tạo phản hồi tự động
  let reply = "Cảm ơn bạn! Bộ phận hỗ trợ sẽ phản hồi sớm.";
  const lower = msg.toLowerCase();

  if (lower.includes("giá") || lower.includes("bao nhiêu"))
    reply = "Bạn có thể xem giá từng xe ngay trong danh mục hoặc cho tôi biết tên xe cụ thể nhé!";
  else if (lower.includes("liên hệ") || lower.includes("sđt"))
    reply = "Bạn có thể liên hệ qua hotline: 0786651431 hoặc email: lyhongan06@gmail.com.";
  else if (lower.includes("yamaha") || lower.includes("honda") || lower.includes("ducati"))
    reply = "Đây là các hãng xe chúng tôi phân phối chính thức tại Việt Nam.";
  else if (lower.includes("bảo hành"))
    reply = "Tất cả xe đều được bảo hành 2 năm hoặc 30.000km tùy điều kiện nào đến trước.";
  else if (lower.includes("test") || lower.includes("chạy thử"))
    reply = "Bạn có thể đăng ký lái thử tại showroom gần nhất. Hãy để lại tên xe bạn muốn test nhé.";

  // Hiển thị phản hồi bot
  setTimeout(() => {
    const botMsg = document.createElement("div");
    botMsg.className = "bot-msg";
    botMsg.textContent = reply;
    chatBody.appendChild(botMsg);
    chatBody.scrollTop = chatBody.scrollHeight;
  }, 600);

  input.value = "";
}
</script>
</script>
</style>
</head>
<body>

<header>🏍️ SHOWROOM MÔ TÔ TOÀN CẦU 🏁</header>
<div class="controls">
  <select id="brandFilter" onchange="filterBikes()">
    <option value="all">Tất cả hãng</option>
    <option value="Honda">Honda</option>
    <option value="Yamaha">Yamaha</option>
    <option value="Kawasaki">Kawasaki</option>
    <option value="Ducati">Ducati</option>
    <option value="Aprilia">Aprilia</option>
    <option value="Suzuki">Suzuki</option>
    <option value="KTM">KTM</option>
    <option value="Triumph">Triumph</option>
    <option value="BMW">BMW</option>
  </select>
  <input type="text" id="searchInput" placeholder="Tìm kiếm xe..." onkeyup="filterBikes()">
</div>

<div class="container" id="bikeContainer">
  <!-- Các xe sẽ được thêm ở các phần sau -->
</div>

<script>
  function toggleTech(id) {
    const tech = document.getElementById(id);
    tech.style.display = (tech.style.display === "block") ? "none" : "block";
  }

  function filterBikes() {
    const brand = document.getElementById("brandFilter").value.toLowerCase();
    const search = document.getElementById("searchInput").value.toLowerCase();
    const cards = document.querySelectorAll(".bike-card");

    cards.forEach(card => {
      const matchesBrand = brand === "all" || card.dataset.brand.toLowerCase() === brand;
      const matchesSearch = card.querySelector("h3").innerText.toLowerCase().includes(search);
      card.style.display = (matchesBrand && matchesSearch) ? "block" : "none";

    });
  }
</script>

</body>
</html>
  <!-- HONDA CBR150R -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://product.hstatic.net/200000728565/product/cbr-thethao-do_0e9a121b72d249169409995b7ca8998b.png" alt="CBR105R">
    <h3>Honda CBR150R</h3>
    <p class="price">Giá: 62 triệu VNĐ</p>
    <p> Một chiếc xe nhập môn cho anh em mới tập chơi sportbike. Dễ Chạy, dễ ngồi, giá cả dễ tiếp cận<p>  
    </p>Ưu điểm: Dễ Chạy, dễ ngồi, giá cả dễ tiếp cận, dễ bảo dưỡng, nhiều công nghệ</p>
    <p>Nhược điểm: dáng ngồi sportcity làm cho các anh em mau chán và dễ bán xe hơn</p>
    <button onclick="toggleTech('cbr150r')">Xem công nghệ</button>
    <div class="tech" id="cbr150r">
      <b>Động cơ:</b> 149cc DOHC, 6 cấp số, phun xăng điện tử PGM-FI.<br>
      <b>Công nghệ:</b> Slipper clutch, Assist clutch, DOHC hiệu suất cao.<br>
      <b>Khung & Treo:</b> Khung thép, phuộc USD Showa, mono-shock sau.<br>
      <b>Tiện ích:</b> ABS hai kênh, đồng hồ LCD, đèn LED toàn bộ.
    </div>
  </div>

  <!-- HONDA CBR250RR -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://boonsiewhonda.com.my/wp-content/uploads/2022/07/CBR250RR-red-1.png" alt="CBR250RR">
    <h3>Honda CBR250RR</h3>
    <p class="price">Giá: 189 triệu VNĐ</p>
    <p>Chiếc xe này chính là đàn anh của cbr150r</p>
    <p>Ưu điểm: sport hơn so với cbr150r tức dáng ngồi sẽ chồm hơn ghi đông sẽ thấp hơn cho bạn 1 khả năng núp gió đẹp hơn và 1 tư thế sẵn sàng tấn công!!!</p>
    <p>Nhược điểm: chỉ có 249 phân khối nên đem lại 1 công suất vừa đủ nhưng cũng không quá phấn khích so với phân khúc 300cc</p>
    <p>Chung quy lại đây là chiếc xe "nhỏ" xứng đáng cho anh em trải nghiệm</p>
    <button onclick="toggleTech('cbr250rr')">Xem công nghệ</button>
    <div class="tech" id="cbr250rr">
      <b>Động cơ:</b> 249cc DOHC song song, 8 van, 6 số, Ride-by-Wire.<br>
      <b>Công nghệ:</b> 3 chế độ lái, Quickshifter, Assist & Slipper Clutch.<br>
      <b>Treo:</b> Showa SFF-BP USD, Pro-Link sau.<br>
      <b>Tiện ích:</b> ABS, LED toàn xe, màn hình LCD thể thao.
    </div>
  </div>

  <!-- HONDA CBR500R -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://product.hstatic.net/1000404601/product/do_6c2b37598918451aa70f058e20aa208e.png" alt="CBR500R">
    <h3>Honda CBR500R</h3>
    <p class="price">Giá: 190 triệu VNĐ</p>
    <p>1 chiếc xe 2 xy lanh mang trong mình 471 phân khối từ phân khúc này đã được tính là phân khối lớn và mang lại cảm giác phấn khích cho người lái</p>
    <p>Ưu điểm: vì là sportcity nên sẽ dễ ngồi dễ lái tương tự như các chiếc xe sport bike mang tính city khác</p>
    <p>Nhược điểm: cũng vì là dáng sportcity nên ít ai chọn chiếc xe này, thêm nữa chiếc xe này cũng là "con ghẻ" của Honda nên dù có 500cc nhưng chỉ có 2 máy nên tiếng sẽ không được hay!!!</p>
    <button onclick="toggleTech('cbr500r')">Xem công nghệ</button>
    <div class="tech" id="cbr500r">
      <b>Động cơ:</b> 471cc DOHC, 8 van, song song 2 xi-lanh.<br>
      <b>Công nghệ:</b> PGM-FI, Slipper clutch, Assist clutch.<br>
      <b>Treo:</b> USD Showa 41mm, Pro-Link sau.<br>
      <b>Tiện ích:</b> ABS hai kênh, màn hình LCD, đèn LED, thiết kế supersport.
    </div>
  </div>

  <!-- HONDA CBR650R -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://powersports.honda.com/motorcycle/sport/-/media/products/family/cbr650r/panel-features/desktop/2025/2025-cbr650r-dohc-inline-four-engine.png" alt="CBR650R">
    <h3>Honda CBR650R</h3>
    <p class="price">Giá: 260 triệu VNĐ</p>
    <p>Chiếc xe bán chạy nhất nhà Honda, bán chạy hơn cả những chiếc 1000CC</p>
    <p>Ưu điểm: động cơ 4 máy mang lại âm thanh như những chiếc 1000cc, âm thanh vang dội đầy uy lực, dáng ngồi cũng là sportcity nên khá dễ ngồi, chiếc xe này sở hữu rất nhiều công nghệ và côing nghệ nổi tiếng trên chiếc xe vừa được ra mắt gần đây chính là E-clutch. Công nghệ này cho người đi khả năng sang số không cần bóp côn (Quickshifter) và khi đi đường đông ở số 1 và 2 thì không cần bóp nhả côn mà sẽ cứ chạy như 1 chiếc wave!</p>
    <p>Nhược điểm: ở bản trước 2025 thì sẽ sở hữu 1 chiếc đuôi cụt trông khá đù nhưng các tay chơi xe chọn vuốt chiếc đuôi ấy lại thành đuôi của CBR1000RR(phù hợp chở người ngồi sau) hoặc đuôi R1 góc cạnh và làm chiếc xe dài và lực hơn(chỉ phù hợp đi đơn hơn là chở người ngồi sau)</p>
    <button onclick="toggleTech('cbr650r')">Xem công nghệ</button>
    <div class="tech" id="cbr650r">
      <b>Động cơ:</b> 649cc DOHC, 16 van, 4 xi-lanh thẳng hàng.<br>
      <b>Công nghệ:</b> HSTC kiểm soát lực kéo, Slipper clutch.<br>
      <b>Treo:</b> USD Showa SFF-BP, phuộc đơn sau Pro-Link.<br>
      <b>Tiện ích:</b> ABS, đèn LED toàn bộ, TFT hiển thị mới 2025.
    </div>
  </div>

  <!-- HONDA CB500X -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://i2-vnexpress.vnecdn.net/2023/04/13/HondaCB500X20224jpg-1681355635.jpg?w=1200&h=0&q=100&dpr=1&fit=crop&s=0gLK2CrJXqN4m6U0q2hZgA" alt="CB500X">
    <h3>Honda CB500X</h3>
    <p class="price">Giá: 188 triệu VNĐ</p>
    <p>1 chiếc xe adventure(ADV) phân khúc vừa cho người tập chơi xe</p>
    <p>Ưu điểm: Chiếc xe gầm cao máy thoáng, sở hữu 1 dáng ngồi không khác gì nhưng chiếc wave mang lại khả năng xào chẻ cực lanh trong phố và đây cũng được làm xe đặc chủng cho các chú Cảnh Sát Giao Thông nước ta</p>
    <p>Nhược điểm: Vì là một chiếc xe ADV nên yên sẽ khá cao nên hơi kén người ngồi, khung sườn vẫn chưa chắc chắn so với các dòng ADV khác nhưng đã được khắc phụ ở chiếc NX500</p>
    <button onclick="toggleTech('cb500x')">Xem công nghệ</button>
    <div class="tech" id="cb500x">
      <b>Động cơ:</b> 471cc DOHC song song, 8 van.<br>
      <b>Công nghệ:</b> PGM-FI, Slipper clutch, kiểm soát lực kéo HSTC.<br>
      <b>Treo:</b> USD Showa 41mm, hành trình dài, Pro-Link sau.<br>
      <b>Tiện ích:</b> ABS, kính chắn gió, đồng hồ LCD.
    </div>
  </div>

  <!-- HONDA CB500F -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://dailymuabanxe.net/wp-content/uploads/2022/10/CB500F-2.jpg" alt="CB500F">
    <h3>Honda CB500F</h3>
    <p class="price">Giá: 170 triệu VNĐ</p>
    <p>Ưu điểm: Vị trí lái thoải mái, điều khiển dễ dàng, rất phù hợp cho đi phố và người mới tập do xe mang phong cách naked</p>
    <p>Nhược điểm: Vì là mẫu naked, nên khả năng chắn gió kém hơn xe fairing hoặc touring. 
Khi đi đường dài hoặc tốc độ cao, cảm giác gió lớn có thể gây mệt mỏi hơn, có nhận xét rằng phanh trước khá đơn giản (như đĩa đơn, nếu phiên bản cũ) và sẽ “kém” khi chạy nhanh, cua gấp</p>
    <button onclick="toggleTech('cb500f')">Xem công nghệ</button>
    <div class="tech" id="cb500f">
      <b>Động cơ:</b> 471cc DOHC, song song 2 xi-lanh.<br>
      <b>Công nghệ:</b> Slipper clutch, HSTC.<br>
      <b>Treo:</b> USD Showa 41mm, Pro-Link sau.<br>
      <b>Tiện ích:</b> ABS, màn hình LCD, đèn LED toàn bộ.
    </div>
  </div>

  <!-- HONDA CB650R -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://powersports.honda.com/street/standard/-/media/products/family/cb650r/2024/feature1-hero.jpg" alt="CB650R">
    <h3>Honda CB650R</h3>
    <p class="price">Giá: 255 triệu VNĐ</p>
    <p>Công nghệ và mọi ưu điểm đều như chiếc CBR650R ở trên và nhược điểm duy nhất ở chiếc xe này là tiếng không hay bằng CBR650R còn lại thì miễn chê!!!</p>
    <button onclick="toggleTech('cb650r')">Xem công nghệ</button>
    <div class="tech" id="cb650r">
      <b>Động cơ:</b> 649cc 4 xi-lanh DOHC, 16 van.<br>
      <b>Công nghệ:</b> HSTC, Assist & Slipper clutch.<br>
      <b>Treo:</b> USD Showa SFF-BP, Pro-Link sau.<br>
      <b>Tiện ích:</b> ABS, đồng hồ TFT mới, phong cách Neo Sport Café.
    </div>
  </div>

  <!-- HONDA CBR1000RR -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://cdn.chotot.com/AUahcLDIX6Qdk9a7gcvIr5P7ZOKQO1c2e-nS1ttySx4/preset:listing/plain/35292bb69f50d390b68c063ead3fc2d5-2945078857886044917.jpg" alt="CBR1000RR">
    <h3>Honda CBR1000RR</h3>
    <p class="price">Giá: 480 triệu VNĐ</p>
    <p>Đây là mẫu xe 1000 mang dáng thuần sport được mệnh danh là Con Bò Rừng(CBR) để canh trạnh với yamaha R1 qua nhiều năm</p>
    <p>Ưu điểm: Mạnh, nhiều công nghệ, khá hiền và mát so với phân khúc</p>
    <p>Nhược điểm: vì là xe của honda nên nước hậu xe mạnh và yếu nước đề</p>
    <button onclick="toggleTech('cbr1000rr')">Xem công nghệ</button>
    <div class="tech" id="cbr1000rr">
      <b>Động cơ:</b> 999cc DOHC, 4 xi-lanh, 189 mã lực.<br>
      <b>Công nghệ:</b> HSTC, ABS Pro, Wheelie Control.<br>
      <b>Treo:</b> Showa BPF & BFRC, phanh Brembo.<br>
      <b>Tiện ích:</b> TFT, Ride Modes, Launch Control.
    </div>
  </div>

  <!-- HONDA CBR1000RR-R -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://cdn-fastly.motorcycle.com/media/marketing_photos/2024/06/07/89059/social-44603218.jpg?size=1200x628" alt="CBR1000RR-R">
    <h3>Honda CBR1000RR-R Fireblade SP</h3>
    <p class="price">Giá: 1 tỷ 51 triệu VNĐ</p>
    <p>Chiếc xe này là con quái vật tốc độ mà Honda sinh ra với một sức mạnh dã man con ngan</p>
    <p>Ưu điểm: mang trong mình 214 "con ngựa" và công nghệ V-tech cho con quái vật 3R này một khả năng đâm hậu khủng khiếp. Một chiếc moto gp nhưng được tạo ra và chạy thương mại</p>
    <p>Nhược điểm: QUÁ ĐẮT!!!</p>
    <button onclick="toggleTech('fireblade')">Xem công nghệ</button>
    <div class="tech" id="fireblade">
      <b>Động cơ:</b>Công suất tối đa: 214 HP (160 kW) tại 14.500 vòng/phút, 999cc, Titan valves, Ram-Air, Quickshifter.<br>
      <b>Điện tử:</b> IMU 6 trục, HSTC, Wheelie, Launch, ABS Pro.<br>
      <b>Treo:</b> Öhlins Smart EC 2.0, Brembo Stylema.<br>
      <b>Khung:</b> Nhôm nhẹ, winglets khí động học.<br>
      <b>Tiện ích:</b> TFT màu, Ride modes, Honda app.
    </div>
  </div>

  <!-- HONDA CBR600RR -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://kellox.no/content/uploads/2023/11/24YM_CBR600RR_Studio_GrandPrixRed_R380_RFQ-1.jpeg" alt="CBR600RR">
    <h3>Honda CBR600RR</h3>
    <p class="price">Giá: 320 triệu VNĐ</p>
    <p>Chiếc xe này cũng là đối thủ cạnh tranh với cả R6</p>
    <p>Ưu điểm: Mạnh hơn CBR650r vì hơn về số vòng tua và 1 chữ R</p>
    <p>Nhược điểm: là xe date mới không nhập về việc nam và dáng ngồi thuần sport nên cũng sẽ không phù hợp với người mắc bệnh về cột sống, giá cả thì chắc chắn sẽ đắt ngang ngữa với CBR1000RR</p>
    <button onclick="toggleTech('cbr600rr')">Xem công nghệ</button>
    <div class="tech" id="cbr600rr">
      <b>Động cơ:</b> 599cc DOHC 4 xi-lanh, Ram-Air.<br>
      <b>Công nghệ:</b> IMU 6 trục, HSTC, Quickshifter, ABS Pro.<br>
      <b>Treo:</b> Showa Big Piston, Unit Pro-Link.<br>
      <b>Tiện ích:</b> TFT, chế độ lái, đèn LED.
    </div>
  </div>

  <!-- HONDA AFRICA TWIN -->
  <div class="bike-card" data-brand="Honda">
    <img src="https://powersports.honda.com/motorcycle/adventure/-/media/products/family/africa-twin/panel-features/desktop/2024/2024-africa-twin-1083cc-twin-cylinder-engine-update.png" alt="Africa Twin">
    <h3>Honda Africa Twin 1100L</h3>
    <p class="price">Giá: 720 triệu VNĐ</p>
    <p>Chiếc ADV được ra mắt gần đây của Honda và là đối thủ cạnh tranh với Tracer 09 của nhà Yamaha</p>
    <button onclick="toggleTech('africatwin')">Xem công nghệ</button>
    <div class="tech" id="africatwin">
      <b>Động cơ:</b> 1084cc SOHC, song song 2 xi-lanh.<br>
      <b>Công nghệ:</b> DCT hộp số tự động kép, HSTC, Wheelie, ABS Cornering.<br>
      <b>Treo:</b> Showa EERA bán chủ động.<br>
      <b>Tiện ích:</b> TFT 6.5", Apple CarPlay, Ride modes, Cruise control.
    </div>
  </div>
  <!-- YAMAHA R15V4 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2022/09/ymh-revzone-r15v4-2022-blue.png" alt="R15v4">
    <img src="https://media.vov.vn/sites/default/files/styles/large/public/2021-12/wlc-2022-yamaha-r15m-2-e1632798855639.jpg" alt="R15M">
    <h3>Yamaha R15 V4</h3>
    <p class="price">Giá:  78 triệu VNĐ / 85 triệu VNĐ (bản M)</p>
    <p>Đối thủ không đội trời chung với CBR150R của nhà Honda với biệt danh tiểu R1!</p>
    <p>Ưu điểm: mang dáng ngồi sport nên khi ngồi lên thì chỉ muốn đua! mang trong mình động ca 155cc và công nghệ VVA cho khả năng rút hậu tốt hơn so với cục máy thông thường, thiết kế góc cạnh và khí động học hơn đối thủ đến từ nhà Honda</p>
    <p>Nhược điểm: Không có ABS ở bản tiêu chuẩn nên sẽ hơi mất an toàn ở tốc độ cao, mang trong mình khá nhiều tai tiếng vì là xe nhập môn nên dễ tiếp cận làm cho các người chạy lầm tưởng mình đang đi phân khối lớn độ cây pô thật to nẹt pô ầm ĩ nhưng chạy chẳng được bao nhiêu. Để tránh gây tai tiếng đến chiếc xe và cả cộng đồng thì hãy chơi xe văn minh nhé các biker!!!</p>
    <button onclick="toggleTech('r15')">Xem công nghệ</button>
    <div class="tech" id="r15">
      <b>Động cơ:</b> 155cc VVA, SOHC, 6 cấp số.<br>
      <b>Công nghệ:</b> VVA, Assist & Slipper clutch, Quickshifter 1 chiều.<br>
      <b>Khung & Treo:</b> Deltabox, phuộc USD, monoshock sau.<br>
      <b>Tiện ích:</b> ABS ( bản M), full LED, LCD hiển thị thể thao.
    </div>
  </div>

  <!-- YAMAHA R3 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://ridermagazine.com/wp-content/uploads/2024/10/2025-YZF-R3-blue-static.jpg" alt="R3">
    <h3>Yamaha R3</h3>
    <p class="price">Giá: 132 triệu VNĐ</p>
    <P>Chiếc xe tầm trung cũng khá dễ cho người nhập môn</P>
    <p>Ưu điểm: Mang trong mình 321cc nên cảm giác khác là phấn khích cho người nhập môn và sẽ không bị mau chán </p>
    <p>Nhược điểm: Dáng ngồi sport city nên khi núp gió dáng sẽ khá xấu và xe ít công nghệ chỉ có ABS và A&S(nồi chống trượt)</p>
    <button onclick="toggleTech('r3')">Xem công nghệ</button>
    <div class="tech" id="r3">
      <b>Động cơ:</b> 321cc DOHC, 8 van, 2 xi-lanh.<br>
      <b>Công nghệ:</b> EFI, Slipper clutch, DOHC hiệu suất cao.<br>
      <b>Treo:</b> USD KYB, monoshock sau.<br>
      <b>Tiện ích:</b> ABS, đèn LED, bảng đồng hồ kỹ thuật số.
    </div>
  </div>

  <!-- YAMAHA R6 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://alobike.vn/uploads/Thong-tin-xe/yamaha-yzf-r6-2017.jpg" alt="R6">
    <h3>Yamaha R6</h3>
    <p class="price">Giá: 400 triệu VNĐ</p>
    <p>Chiếc xe được mệnh danh là ngựa hoang vì độ "hỗn" và cảm giác nó mang lại</p>
    <p>Ưu điểm: Mạnh, phấn khích, thuần sport mang lại khả năng núp gió rất tốt, nước đề cực bốc</p>
    <p>Nhược điểm: Nóng, đắt, và số lượng ít ở Việt Nam</p>
    <button onclick="toggleTech('r6')">Xem công nghệ</button>
    <div class="tech" id="r6">
      <b>Động cơ:</b> 599cc DOHC, 4 xi-lanh thẳng hàng.<br>
      <b>Công nghệ:</b> Ride-by-Wire, TCS, ABS Pro, Quickshifter.<br>
      <b>Treo:</b> KYB fully adjustable, phanh Brembo.<br>
      <b>Tiện ích:</b> Traction control, modes lái, thiết kế khí động học.
    </div>
  </div>

  <!-- YAMAHA R7 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://cdpcdn.dx1app.com/products/USA/YA/2025/MC/SPORT/YZF-R7/50/TEAM_YAMAHA_BLUE/2000000014.jpg" alt="R7">
    <h3>Yamaha R7</h3>
    <p class="price">Giá: 220 triệu VNĐ</p>
    <p>Chiếc xe chỉ dành cho ai có khả năng lái tốt!</p>
    <p>Ưu điểm: dáng ngồi sport, nước đề cực kỳ mạnh, thân hình góc cạnh thon gọn </p>
    <p>Nhược điểm: Vì là động cơ 2 máy nên chỉ có 11.000 rpm [round per minutes] (vòng tua máy), đề khá mạnh nhưng hậu sẽ đuối và tất nhiên là thua cả CBR650R, thêm nữa vì số "dài" nên khi đi phố ở Việt Nam nếu gặp đường đông thì sẽ gây ra tình trạng 'hốc xăng' nên nuôi chiếc xe này cũng khá là tốn kém anh em nên cân nhắc kỹ!</p>
    <button onclick="toggleTech('r7')">Xem công nghệ</button>
    <div class="tech" id="r7">
      <b>Động cơ:</b> 689cc CP2, DOHC 2 xi-lanh crossplane.<br>
      <b>Công nghệ:</b> Slipper clutch, Quickshifter, Ride-by-Wire.<br>
      <b>Treo:</b> KYB adjustable, khung nhẹ.<br>
      <b>Tiện ích:</b> ABS, full LED, LCD hiển thị thể thao.
    </div>
  </div>

  <!-- YAMAHA R9 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://i.ytimg.com/vi/HMpEe4_Gnd4/maxresdefault.jpg" alt="R9">
    <h3>Yamaha R9 (Concept 2025)</h3>
    <p class="price">Giá dự kiến: 380 triệu VNĐ</p>
    <p>Từ kỳ vọng thành thất vọng</p>
    <p>Ưu điểm: Nhiều công nghệ nước đề mạnh</p>
    <p>Nhược điểm: tương tự R7 là nước hậu khá yếu và thiết kế thì khá xấu chỉ thích cho người quan tâm đến sự an toàn vì chiếc xe này sở hữu full công nghệ mà một chiếc moto có</p>
    <button onclick="toggleTech('r9')">Xem công nghệ</button>
    <div class="tech" id="r9">
      <b>Động cơ:</b> 890cc CP3, crossplane 3 xi-lanh.<br>
      <b>Công nghệ:</b> IMU 6 trục, TCS, Wheelie, Slide, ABS Cornering.<br>
      <b>Treo:</b> KYB hàng hiệu, phanh Brembo.<br>
      <b>Tiện ích:</b> TFT màu, cruise control, Quickshifter 2 chiều, Launch Control.
    </div>
  </div>

  <!-- YAMAHA R1 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://i2-vnexpress.vnecdn.net/2024/09/22/2025yamahar1andr1m7-1726991189-5680-8374-1726991338.jpg?w=1200&h=0&q=100&dpr=1&fit=crop&s=VOjbvHcRAgmwJy733yAbOg" alt="R1">
    <h3>Yamaha R1</h3>
    <p class="price">Giá: 720 triệu VNĐ</p>
    <P>Được tung hô với cái tên đầy chết chóc: Rắn hổ</P>
    <p>Ưu điểm: Mang trong mình dòng máu của yamaha nên cũng sẽ có nước đề cực kỳ hỗn, một nước hậu khá ổn so với phân khúc 1000cc, thiết kế hầm hố và khí động học cho 1 góc lái sport nhất có thể</p>
    <p>Nhược điểm: vì nước đề hỗn nên sẽ không phù hợp cho người chưa biết rõ về xe hoặc có "nài" yếu</p>
    <button onclick="toggleTech('r1')">Xem công nghệ</button>
    <div class="tech" id="r1">
      <b>Động cơ:</b> 998cc CP4 crossplane, DOHC 16 van, 200 mã lực.<br>
      <b>Công nghệ:</b> IMU 6 trục, Traction, Slide, Lift, Brake control.<br>
      <b>Treo:</b> KYB full adjustable, phanh Brembo.<br>
      <b>Tiện ích:</b> TFT màu, quickshifter, ride modes, Launch control.
    </div>
  </div>

  <!-- YAMAHA R1M -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://vcdn1-vnexpress.vnecdn.net/2024/09/22/2025-yamaha-r1-and-r1m-9-4203-1726991338.jpg?w=460&h=0&q=100&dpr=2&fit=crop&s=Crw_C-Se7NWE9p6fjnbP4A" alt="R1M">
    <h3>Yamaha R1M</h3>
    <p class="price">Giá: 1.2 tỷ VNĐ </p>
    <p>R1 nhưng VIP hơn</p>
    <p>Ưu điểm: Tương tự như R1 nhưng VIP hơn nhờ có dàn áo hoàn toàn từ sợi cacbon nên xe sẽ nhẹ hơn đôi phần và chắc chắn là sẽ đi nhanh hơn!!!</p>
    <button onclick="toggleTech('r1m')">Xem công nghệ</button>
    <div class="tech" id="r1m">
      <b>Động cơ:</b> CP4 998cc, Titan valves, 200HP.<br>
      <b>Công nghệ:</b> IMU 6 trục, Ohlins ERS điện tử, Slide, Lift, Brake control.<br>
      <b>Khung:</b> Carbon fairing, khung Deltabox hợp kim magie.<br>
      <b>Tiện ích:</b> TFT màu, quickshifter, Launch Control, dữ liệu GPS.
    </div>
  </div>

  <!-- MT15 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://yamaha-motor.com.vn/wp/wp-content/uploads/2023/06/B8D9-Black-004-768x645.png" alt="MT15">
    <h3>Yamaha MT-15</h3>
    <p class="price">Giá: 78 triệu VNĐ </p>
    <p>Naked cho người nhập môn</p>
    <p>Ưu điểm: dễ ngồi dễ lái, máy mạnh và bốc so với phân khúc</p>
    <button onclick="toggleTech('mt15')">Xem công nghệ</button>
    <div class="tech" id="mt15">
      <b>Động cơ:</b> 155cc VVA, SOHC, 6 số.<br>
      <b>Công nghệ:</b> VVA, Assist & Slipper clutch.<br>
      <b>Treo:</b> USD, monoshock sau.<br>
      <b>Tiện ích:</b> ABS, LED, LCD thể thao.
    </div>
  </div>

  <!-- MT03 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2021/10/ymh-revzone-mt-03.png" alt="MT03">
    <h3>Yamaha MT-03</h3>
    <p class="price">Giá: 135 triệu VNĐ </p>
    <p>Ưu điểm: không quá nổi trội nhưng dễ ngồi dễ chạy so với R3</p>
    <p>Nhược điểm: giống R3 từ A->Ắ</p>
    <button onclick="toggleTech('mt03')">Xem công nghệ</button>
    <div class="tech" id="mt03">
      <b>Động cơ:</b> 321cc DOHC 2 xi-lanh.<br>
      <b>Công nghệ:</b> EFI, Slipper clutch.<br>
      <b>Treo:</b> USD KYB, monoshock sau.<br>
      <b>Tiện ích:</b> ABS, LED, LCD màn hình.
    </div>
  </div>

  <!-- MT07 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://i1-vnexpress.vnecdn.net/2023/04/03/2022-MTN690-MT07-PGD-EUR-STU-001-03-1-scaled.jpg?w=750&h=0&q=100&dpr=1&fit=crop&s=ukrDtahe7jEGFt1n9rZstg" alt="MT07">
    <h3>Yamaha MT-07</h3>
    <p class="price">Giá: 250 triệu VNĐ </p>
    <button onclick="toggleTech('mt07')">Xem công nghệ</button>
    <div class="tech" id="mt07">
      <b>Động cơ:</b> 689cc CP2 crossplane 2 xi-lanh.<br>
      <b>Công nghệ:</b> EFI, Slipper clutch.<br>
      <b>Treo:</b> KYB adjustable.<br>
      <b>Tiện ích:</b> ABS, LED, TFT, Ride modes.
    </div>
  </div>

  <!-- MT09 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2022/03/ymh-revzone-mt-09sp-iconic.png" alt="MT09">
    <h3>Yamaha MT-09</h3>
    <p class="price">Giá: 380 triệu VNĐ</p>
    <p>dễ chơi dễ chạy và mát tromg phân khúc</p>
    <button onclick="toggleTech('mt09')">Xem công nghệ</button>
    <div class="tech" id="mt09">
      <b>Động cơ:</b> 890cc CP3, DOHC 3 xi-lanh crossplane.<br>
      <b>Công nghệ:</b> IMU 6 trục, Traction, Slide, Wheelie Control.<br>
      <b>Treo:</b> KYB adjustable, phanh Brembo.<br>
      <b>Tiện ích:</b> TFT, Quickshifter 2 chiều, Ride modes.
    </div>
  </div>

  <!-- MT10 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2024/04/ymh-revzone-mt-10-2022-blue.png" alt="MT10">
    <h3>Yamaha MT-10 </h3>
    <p class="price">Giá: 460 triệu VNĐ</p>
    <p>Đứa con rơi của R1</p>
    <p>Ưu điểm: đẹp dễ chạy hơn so với các dòng naked khác, khá bốc</p>
    <p>Nhược điểm: chỉ yếu hơn R1 còn so trong phân khúc thì nó đã làm khá tốt</p>
    <button onclick="toggleTech('mt10')">Xem công nghệ</button>
    <div class="tech" id="mt10">
      <b>Động cơ:</b> 998cc CP4 crossplane.<br>
      <b>Công nghệ:</b> IMU 6 trục, Traction, Wheelie, ABS Cornering.<br>
      <b>Treo:</b> KYB full adjustable.<br>
      <b>Tiện ích:</b> TFT, Quickshifter, Cruise Control.
    </div>
  </div>

  <!-- MT10 SP -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2022/09/ymh-revzone-mt-10sp-2022.png" alt="MT10SP">
    <h3>Yamaha MT-10 SP</h3>
    <p class="price">Giá: 560 triệu VNĐ</button>
    <div class="tech" id="mt10sp">
      <b>Động cơ:</b> 998cc CP4 crossplane, 165 mã lực.<br>
      <b>Công nghệ:</b> Öhlins ERS 2.0 điện tử, IMU 6 trục, TCS, Slide, Brake Control.<br>
      <b>Tiện ích:</b> TFT màu, Quickshifter 2 chiều, Cruise, Ride modes.
    </div>
  </div>

  <!-- TRACER 09 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://images.medialinksonline.com/imagestream/7928707x600x440_FFFFFF_L_0.jpg" alt="Tracer09">
    <h3>Yamaha Tracer 09 </h3>
    <p class="price">Giá: 480 triệu</p>
    <button onclick="toggleTech('tracer9')">Xem công nghệ</button>
    <div class="tech" id="tracer9">
      <b>Động cơ:</b> 890cc CP3.<br>
      <b>Công nghệ:</b> Radar Cruise Control, IMU 6 trục, TCS, Slide, ABS Cornering.<br>
      <b>Treo:</b> KYB semi-active.<br>
      <b>Tiện ích:</b> TFT 7", Apple CarPlay, Quickshifter.
    </div>
  </div>

  <!-- XSR155 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2022/12/ymh-workshop-xsr-155-black-metallic-002.png" alt="XSR155">
    <h3>Yamaha XSR155</h3>
    <p class="price">Giá: 77 triệu VNĐ</p>
    <p>Ưu điểm: dáng ngồi classic nên nam nữ đều ngồi được khá là sang</p>
    <p>Nhược điểm: không quá nhiều công nghệ</p>
    <button onclick="toggleTech('xs155')">Xem công nghệ</button>
    <div class="tech" id="xs155">
      <b>Động cơ:</b> 155cc VVA, SOHC, 6 số.<br>
      <b>Công nghệ:</b> VVA, Slipper clutch.<br>
      <b>Treo:</b> USD, monoshock sau.<br>
      <b>Tiện ích:</b> ABS, LED, LCD cổ điển.
    </div>
  </div>

  <!-- XSR900 -->
  <div class="bike-card" data-brand="Yamaha">
    <img src="https://www.revzoneyamaha-motor.com.vn/wp-content/uploads/2023/07/ymh-revzone-2022_yam_xs850-35_eu_smx_stu_001_03.png" alt="XSR900">
    <h3>Yamaha XSR900</h3>
    <p class="price">Giá: 410 triệu VNĐ</p>
    <p>Ưu điểm: Tương tự như XSR155 là dễ ngồi dễ lái xe cũng không quá mạnh, rất lanh trong phố</p>
    <p>Nhược điểm: Vì xe có 3 máy nên tiếng xe dứt khoác thanh thoát hơn là hú và vang dài như động cơ 4 máy</p>
    <button onclick="toggleTech('xs900')">Xem công nghệ</button>
    <div class="tech" id="xs900">
      <b>Động cơ:</b> 890cc CP3 crossplane.<br>
      <b>Công nghệ:</b> IMU 6 trục, TCS, Wheelie, Slide, ABS Pro.<br>
      <b>Treo:</b> KYB adjustable, phanh Brembo.<br>
      <b>Tiện ích:</b> TFT màu, Quickshifter, Cruise, Retro style.
    </div>
  </div>
      <!-- ================= KAWASAKI ================= -->
  <div class="card" data-name="Kawasaki ZX-25R" data-brand="kawasaki">
    <img src="https://i2-vnexpress.vnecdn.net/2023/04/07/d6a68ba06c234a5da33e0b31bb4ca06djpg-1680857281.jpg?w=1200&h=0&q=100&dpr=1&fit=crop&s=uoB9IaoBrhQkaw2FowWmsQ" alt="ZX25R">
    <h3>Kawasaki Ninja ZX-25R</h3>
    <p><b>Giá:</b>  215 triệu VNĐ</p>
    <p>Chiếc xe không dành cho người đam mê tốc độ</p>
    <p>Ưu điểm: đâm hậu tốt máy hú, tiếng hay</p>
    <p>Nhược điểm: giá cao so với phân khúc, do động cơ 4 máy nên là khi chạy bth thì máy sẽ hú vang nhưng xe thì vẫn chưa thấy tới</p>
   <button onclick="toggleTech('ZX-25R')">Xem công nghệ</button>
    <div class="tech" id="ZX-25R">
      <b>Động cơ:</b> 249cc DOHC 4 xi-lanh, 46HP @15.500rpm.<br>
      <b>Điện tử:</b> Traction Control, Quickshifter 2 chiều, Power Mode.<br>
      <b>Treo:</b> Showa SFF-BP, phanh ABS 2 kênh.<br>
      <b>Tiện ích:</b> Màn LCD, đèn LED toàn bộ, 2 chế độ lái.
    </div>
  </div>

  <div class="card" data-name="Kawasaki ZX-6R" data-brand="kawasaki">
    <img src="https://kawasaki-global-admin.com/ContentStorage/CKM/Products/5314/92cd1be8-333a-4abe-ae0d-737ac3108be0.png?w=767" alt="ZX6R">
    <h3>Kawasaki Ninja ZX-6R</h3>
    <p><b>Giá:</b>  300 triệu VNĐ</p>
    <p> Chiếc xe gây tranh cãi</p>
    <p>Ưu điểm: Mạnh, đẹp, 4 máy hú tê tái, mang lại 1 cảm giác lái cực kỳ sướng và gây tranh cãi nhất vì vẫn chưa phân định được chiếc xe này nên nằm ở phân khúc 600cc hay 650/700cc</p>
    <p>Nhược điểm: gần như không có!</p>
    <button onclick="toggleTech('ZX-6R')">Xem công nghệ</button>
    <div class="tech" id="ZX-6R">
      <b>Động cơ:</b> 636cc DOHC, 128HP @13.500rpm.<br>
      <b>Điện tử:</b> Traction Control, Power Mode, Quickshifter.<br>
      <b>Treo:</b> Showa SFF-BP, phanh Nissin Radial.<br>
      <b>Tiện ích:</b> Màn TFT 4.3", kết nối Bluetooth, Ride Mode.
    </div>
  </div>

  <div class="card" data-name="Kawasaki ZX-10R" data-brand="kawasaki">
    <img src="https://i1-vnexpress.vnecdn.net/2023/04/07/d22b75ca-ebb4-4767-bad4-f1317048e839.jpg?w=750&h=0&q=100&dpr=1&fit=crop&s=k7x5PW-S9IhI4tmCTD_tAw" alt="ZX10R">
    <h3>Kawasaki Ninja ZX-10R</h3>
    <p><b>Giá:</b>  415 triệu VNĐ</p>
    <p>Ếch xanh</p>
    <p>Ưu điểm: mạnh mẽ, lực và hầm hố, dàn chân chắc chắn êm ái đối thủ đâm hậu với những "con bò" đến từ nhà Honda </p>
    <p>Nhược điểm: Tuy là đồ Nhật với nhau nhưng chi phí bảo dưỡng và link kiện sẽ chát hơn Honda và Yamaha</p>
    <button onclick="toggleTech('ZX-10R')">Xem công nghệ</button>
    <div class="tech" id="ZX-10R">
      <b>Động cơ:</b> 998cc 4 xi-lanh, 213HP @14.000rpm.<br>
      <b>Điện tử:</b> IMU 6 trục, Traction, Launch, Wheelie, ABS Cornering.<br>
      <b>Treo:</b> Showa BFF-BP, phanh Brembo M50.<br>
      <b>Tiện ích:</b> TFT, Cruise Control, Quickshifter 2 chiều.
    </div>
  </div>

  <div class="card" data-name="Kawasaki Z1000R" data-brand="kawasaki">
    <img src="https://kawasaki-global-admin.com/ContentStorage/KMV/Products/4905/a7973783-9ab6-448e-a04e-768785a34988.jpg?w=510&h=340&mode=crop" alt="Z1000R">
    <h3>Kawasaki Z1000R</h3>
    <p><b>Giá:</b> 330 triệu VNĐ</p>
    <p>Còn được biết đến với cái tên Z1000 thần thánh!</p>
    <p>Ưu điểm: dễ chạy, mạnh, và hot rần rần những năm 2016</p>
    <p>Nhược điểm: Linh kiện mắc và bảo dưỡng cũng thế</p>
   <button onclick="toggleTech('ZX1000R')">Xem công nghệ</button>
    <div class="tech" id="ZX1000R">
      <b>Động cơ:</b> 1043cc 4 xi-lanh, 142HP.<br>
      <b>Điện tử:</b> ABS, Slipper Clutch, Power Mode.<br>
      <b>Treo:</b> Showa BPF, phanh Brembo M50.<br>
      <b>Tiện ích:</b> Màn LCD, khung nhôm nhẹ.
    </div>
  </div>

  <div class="card" data-name="Kawasaki Ninja H2 Carbon" data-brand="kawasaki">
    <img src="https://news.webike.vn/wp-content/uploads/2021/07/17ZX1000X-US-GY2-LS-R.jpg" alt="H2 carbon">
    <h3>Kawasaki Ninja H2 carbon</h3>
    <p><b>Giá:</b>  760 triệu VNĐ</p>
    <p>H2 huyền thoại</p>
    <p>Ưu điểm: cực kỳ mạnh trong phân khúc 1000cc không ai đánh bại được nhờ có hệ thống Supercharged(siêu nạp)</p>
    <button onclick="toggleTech('H2 carbon')">Xem công nghệ</button>
    <div class="tech" id="H2 carbon">
      <b>Động cơ:</b> 998cc Supercharged, 231HP.<br>
      <b>Điện tử:</b> IMU 6 trục, Launch, Traction, Cornering ABS.<br>
      <b>Khung:</b> Trellis thép, cánh gió khí động.<br>
      <b>Tiện ích:</b> TFT, Quickshifter, Cruise Control.
    </div>
  </div>

  <div class="card" data-name="Kawasaki Ninja H2R" data-brand="kawasaki">
    <img src="https://kawasaki-global-admin.com/ContentStorage/KMV/Products/4915/cc471aa1-aa2d-4126-92c8-9ca6b9c6c005.png?w=675" alt="H2R">
    <h3>Kawasaki Ninja H2R</h3>
    <p><b>Giá:</b>  1.35 tỷ VNĐ</p>
    <p>quái bật trường đua</p>
    <p>Ưu điểm: nhờ hệ thống siêu nạp và tối ưu về thiết kể như loại bỏ xi nhan, đèn hậu, đèn trước, gương chiếu hậu cho xe khả năng chạy hơn 400km/h</p>
    <p>Nhược điểm: Tuy là xe chạy track nhưng ôm cua xe sẽ khá yêu so với moto gp và vì là xe cho trường đua nên là không được chạy thương mại</p>
    <button onclick="toggleTech('H2R')">Xem công nghệ</button>
    <div class="tech" id="H2R">
      <b>Động cơ:</b> 998cc Supercharged, 310HP (326HP Ram Air).<br>
      <b>Điện tử:</b> IMU 6 trục, Launch Control, Slide Control, ABS.<br>
      <b>Khung:</b> Trellis carbon, cánh gió khí động học đặc biệt.<br>
      <b>Tiện ích:</b> TFT, Quickshifter, Race Mode.
    </div>
  </div>

  <!-- ================= DUCATI ================= -->
  <div class="card" data-name="Ducati Panigale V4S" data-brand="ducati">
    <img src="https://giaxe.2banh.vn/dataupload/products/images/1672288862-f6e064145daba151cb2995c1cbb79d83.jpg" alt="Panigale V4S">
    <h3>Ducati Panigale V4S</h3>
    <p><b>Giá:</b>  945 triệu VNĐ</p>
    <p> Quỷ đỏ nước ý</p>
    <p>Ưu điểm: xe cực kỳ nhẹ, bốc, đâm hậu mạnh </p>
    <p>Nhược điểm: Ducati vừa đi vừa đẩy câu nói huyền thoại này được sinh ra do chiếc xe này cực kỳ nóng và gây ra hiện tượng tắt máy!</p>
    <button onclick="toggleTech('Ducati Panigale V4S')">Xem công nghệ</button>
    <div class="tech" id="Ducati Panigale V4S">
      <b>Động cơ:</b> 1103cc Desmosedici Stradale, 215HP.<br>
      <b>Điện tử:</b> IMU 6 trục, DTC EVO2, DWC, Slide, Quickshifter.<br>
      <b>Treo:</b> Showa BPF (V4), Ohlins (V4S).<br>
      <b>Tiện ích:</b> TFT 5", Race/Street Mode, Winglet khí động.
    </div>
  </div>

  <div class="card" data-name="Ducati Panigale V4R" data-brand="ducati">
    <img src="https://motosaigon.vn/wp-content/uploads/2022/10/ducati-panigale-v4-r-2023-gia-xe-motosaigon-41.jpg" alt="Panigale V4R">
    <h3>Ducati Panigale V4R</h3>
    <p><b>Giá:</b>  1.1 tỷ VNĐ</p>
    <p>Cũng là Ducati v4 nhưng mạnh hơn!!!</p>
    <button onclick="toggleTech('Ducati Panigale V4R')">Xem công nghệ</button>
    <div class="tech" id="Ducati Panigale V4R">
      <b>Động cơ:</b> 998cc V4 Superbike, 240.5HP @15.500rpm.<br>
      <b>Điện tử:</b> IMU 6 trục, DTC EVO3, DWC EVO, Slide, EBC EVO.<br>
      <b>Treo:</b> Ohlins NPX25/30, TTX36, phanh Brembo Stylema R.<br>
      <b>Tiện ích:</b> TFT, Launch Mode, Winglet carbon.
    </div>
  </div>

  <div class="card" data-name="Ducati Superleggera V4" data-brand="ducati">
    <img src="https://vcdn1-vnexpress.vnecdn.net/2020/02/09/2020-ducati-panigale-v4-superl-9612-8785-1581214632.jpg?w=460&h=0&q=100&dpr=2&fit=crop&s=SCqaZv8_1aaXhkhlTVN_2Q" alt="Superleggera V4">
    <h3>Ducati Superleggera V4</h3>
    <p><b>Giá:</b>  2.4 tỷ VNĐ </p>
    <p>Xe thì nhẹ nhưng phụ kiện thì nặng lắm nha!!!</p>
    <p>Ưu điểm: đẹp, mạnh, khí động học tốt</p>
    <p>Nhược điểm: Nóng và cực kỳ ĐẮT</p>
    <button onclick="toggleTech('Ducati Superleggera V4')">Xem công nghệ</button>
    <div class="tech" id="Ducati Superleggera V4">
      <b>Động cơ:</b> 998cc V4, 234HP Ram Air, khung carbon.<br>
      <b>Điện tử:</b> IMU 6 trục, DTC EVO3, DWC, EBC, Slide Control.<br>
      <b>Treo:</b> Ohlins NPX25/30, TTX36, phanh Brembo GP4-MS.<br>
      <b>Tiện ích:</b> TFT, chế độ Race Pro, khung & mâm carbon siêu nhẹ.
    </div>
  </div>

  <div class="card" data-name="Ducati Streetfighter V4S" data-brand="ducati">
    <img src="https://photo2.tinhte.vn/data/attachment-files/2024/12/8584595_ducati-streetfighter-v4-2025-cover.jpg" alt="Streetfighter V4S">
    <h3>Ducati Streetfighter V4S</h3>
    <p><b>Giá:</b>   900 triệu VNĐ</p>
    <p>Ưu điểm: dễ chạy hơn Panigale, phù hợp đi phố hơn</p>
    <p>Nhược điểm: muốn chở người thì phải làm yên sau</p>
    <button onclick="toggleTech('Ducati Streetfighter V4S')">Xem công nghệ</button>
    <div class="tech" id="Ducati Streetfighter V4S">
      <b>Động cơ:</b> Desmosedici Stradale V4 1103cc, 208HP, 123Nm, hộp số 6 cấp với Quickshifter EVO 2.<br>
    <b>Điện tử:</b> IMU 6 trục, Ducati Traction Control EVO 2, Slide Control, Wheelie Control EVO, Engine Brake Control EVO 2, Power Mode, Launch Control, ABS Cornering EVO.<br>
    <b>Treo:</b> Ohlins NIX30 & TTX36 Smart EC 2.0 bán chủ động.<br>
    <b>Khung & phanh:</b> Khung nhôm Front Frame, Brembo Stylema, đĩa kép 330mm, trọng lượng khô 178kg.<br>
    <b>Tiện ích:</b> Màn hình TFT 5", Riding Modes (Race, Sport, Wet), Winglets khí động học, Cruise Control, Lap Timer, đèn LED toàn phần, hệ thống làm mát hiệu năng cao.
  </div>
</div>
<!-- ================= SUZUKI ================= -->
<div class="card" data-name="Suzuki GSX-R1000R" data-brand="suzuki">
  <img src="https://www.carolenash.com/images/librariesprovider6/news-and-blogs/suzuki-gsx-r1000r-1.jpg?sfvrsn=6894aa26_0" alt="Suzuki GSX-R1000R">
  <h3>Suzuki GSX-R1000R</h3>
  <p><b>Giá:</b> 720.000.000 VNĐ</p>
  <p>Cá heo xanh</p>
  <p>Ưu điểm: dễ chơi và dễ nuôi hơn kawasaki</p>
  <p>Nhược điểm: kén người chơi do ngoại hình hơi xấu</p>
  <button onclick="toggleTech('Suzuki GSX-R1000R')">Xem công nghệ</button>
    <div class="tech" id="Suzuki GSX-R1000R">
    <b>Động cơ:</b> 999cc DOHC, 202HP, 4 xi-lanh thẳng hàng, SR-VVT.<br>
    <b>Điện tử:</b> IMU 6 trục, Traction Control 10 cấp, Launch Control, Quickshifter 2 chiều, ABS Cornering.<br>
    <b>Treo:</b> Showa BFF, BFRC Lite, phanh Brembo Monobloc.<br>
    <b>Tiện ích:</b> 3 Riding Modes, LCD Display, Slipper Clutch.
  </div>
</div>

<div class="card" data-name="Suzuki GSX-R600" data-brand="suzuki">
  <img src="https://cdn.yeuvohai.com/storage/temp/public/7c1/341/f52/suzuki-gsx-r600-2021-3__1440.jpg" alt="Suzuki GSX-R600">
  <h3>Suzuki GSX-R600</h3>
  <p><b>Giá:</b> 400.000.000 VNĐ</p>
<button onclick="toggleTech('Suzuki GSX-R600')">Xem công nghệ</button>
    <div class="tech" id="Suzuki GSX-R600">
    <b>Động cơ:</b> 599cc DOHC, 124HP, 4 xi-lanh.<br>
    <b>Điện tử:</b> 3 chế độ lái, ABS, Slipper Clutch.<br>
    <b>Treo:</b> Showa BPF, phuộc sau điều chỉnh đa điểm.<br>
    <b>Tiện ích:</b> LCD, đèn LED, thiết kế thể thao truyền thống.
  </div>
</div>

<div class="card" data-name="Suzuki Hayabusa" data-brand="suzuki">
  <img src="https://cdn.shopify.com/s/files/1/0672/4832/4873/files/suzuki-hayabusa-2023-coloris_1_-b72d2_480x480.jpg?v=1676212669" alt="Suzuki Hayabusa">
  <h3>Suzuki Hayabusa</h3>
  <p><b>Giá:</b> 850.000.000 VNĐ</p>
  <p>Thần Gió</p>
  <p>Ưu điểm: nhanh, hầm hố</p>
  <p>Nhược điểm: quá mạnh chỉ phù hợp cho đường thẳng</p>
  <button onclick="toggleTech('Suzuki Hayabusa')">Xem công nghệ</button>
    <div class="tech" id="Suzuki Hayabusa">
    <b>Động cơ:</b> 1340cc DOHC, 187HP, mô-men xoắn 150Nm.<br>
    <b>Điện tử:</b> IMU 6 trục, Motion Track ABS, Launch Control, Cruise Control, Power Mode, Traction Control, Wheelie Control.<br>
    <b>Treo:</b> KYB full adjustable, Brembo Stylema.<br>
    <b>Tiện ích:</b> TFT + Analog, Quickshifter, Hill Hold, Low RPM Assist.
  </div>
</div>

<!-- ================= KTM ================= -->
<div class="card" data-name="KTM 390 Duke" data-brand="ktm">
  <img src="https://media.vov.vn/sites/default/files/styles/large/public/2025-02/z6360637038150_2a12b6217c937c835d7a77c4694a2c55.jpg" alt="KTM 390 Duke">
  <h3>KTM 390 Duke</h3>
  <p><b>Giá:</b> 200.000.000 VNĐ</p>
   <button onclick="toggleTech('KTM 390 Duke')">Xem công nghệ</button>
    <div class="tech" id="KTM 390 Duke">
    <b>Động cơ:</b> 399cc DOHC, 44HP, xi-lanh đơn, Ride-by-wire.<br>
    <b>Điện tử:</b> ABS Cornering, Supermoto Mode, Quickshifter, Launch Control.<br>
    <b>Treo:</b> WP Apex, phanh ByBre.<br>
    <b>Tiện ích:</b> TFT, Bluetooth, Slipper Clutch, đèn LED full.
  </div>
</div>

<div class="card" data-name="KTM 890 Duke R" data-brand="ktm">
  <img src="https://cly.1cdn.vn/2022/03/09/2022-ktm-890-duke-gp-trinh-lang-the-thao-va-manh-me-kt3-1645929869-277-width660height440.jpg" alt="KTM 890 Duke R">
  <h3>KTM 890 Duke R</h3>
  <p><b>Giá:</b> 450.000.000 VNĐ</p>
  <button onclick="toggleTech('KTM 890 Duke R')">Xem công nghệ</button>
    <div class="tech" id="KTM 890 Duke R">
    <b>Động cơ:</b> 889cc LC8c, 121HP, 2 xi-lanh song song.<br>
    <b>Điện tử:</b> IMU 6 trục, Cornering ABS, MTC, Launch Control, Track Mode, Quickshifter 2 chiều.<br>
    <b>Treo:</b> WP Apex thể thao, phanh Brembo Stylema.<br>
    <b>Tiện ích:</b> TFT, 5 chế độ lái, Cruise Control.
  </div>
</div>

<div class="card" data-name="KTM 1290 Super Duke R" data-brand="ktm">
  <img src="https://xe360.com/uploads/forum/photo/od/ody/odyvnw97hdj1.jpg" alt="KTM 1290 Super Duke R">
  <h3>KTM 1290 Super Duke R</h3>
  <p><b>Giá:</b> 620.000.000 VNĐ</p>
<button onclick="toggleTech('KTM 1290 Super Duke R')">Xem công nghệ</button>
    <div class="tech" id="KTM 1290 Super Duke R">
    <b>Động cơ:</b> 1301cc V-Twin LC8, 180HP.<br>
    <b>Điện tử:</b> IMU 6 trục, Cornering MTC, Launch Control, Quickshifter, ABS Cornering, Supermoto Mode.<br>
    <b>Treo:</b> WP Apex top-spec.<br>
    <b>Tiện ích:</b> TFT, Cruise Control, Riding Modes, Track Mode, Keyless.
  </div>
</div>

<!-- ================= TRIUMPH ================= -->
<div class="card" data-name="Triumph Street Triple RS" data-brand="triumph">
  <img src="https://triumph-saigon.com/wp-content/uploads/2021/10/street-triple-765-rs-step-carousel-2-1410x793-1.jpg" alt="Triumph Street Triple RS">
  <h3>Triumph Street Triple RS</h3>
  <p><b>Giá:</b> 500.000.000 VNĐ</p>
  <button onclick="toggleTech('Triumph Street Triple RS')">Xem công nghệ</button>
    <div class="tech" id="Triumph Street Triple RS">
    <b>Động cơ:</b> 765cc 3 xi-lanh, 121HP, hộp số 6 cấp Quickshifter 2 chiều.<br>
    <b>Điện tử:</b> IMU 6 trục, 5 chế độ lái, ABS Cornering, Traction Control, Launch Control.<br>
    <b>Treo:</b> Showa BPF, Ohlins STX40.<br>
    <b>Tiện ích:</b> TFT màu, Cruise Control, Slipper Clutch, đèn LED.
  </div>
</div>

<div class="card" data-name="Triumph Speed Triple 1200 RS" data-brand="triumph">
  <img src="https://i1-vnexpress.vnecdn.net/2023/04/06/2021-Triumph-Speed-Triple-1200-RS-First-Look-naked-upright-streetfighter-motorcycle-10.jpg?w=750&h=0&q=100&dpr=1&fit=crop&s=qczuQ0Wmn3VKa-0pMSRwCw" alt="Speed Triple 1200 RS">
  <h3>Triumph Speed Triple 1200 RS</h3>
  <p><b>Giá:</b> 650.000.000 VNĐ</p>
 <button onclick="toggleTech('Triumph Speed Triple 1200 RS')">Xem công nghệ</button>
    <div class="tech" id="Triumph Speed Triple 1200 RS">
    <b>Động cơ:</b> 1160cc 3 xi-lanh, 180HP.<br>
    <b>Điện tử:</b> IMU 6 trục, Cornering ABS, TC, Launch Control, 5 chế độ lái.<br>
    <b>Treo:</b> Ohlins NIX30 & TTX36, Brembo Stylema.<br>
    <b>Tiện ích:</b> TFT 5", Bluetooth, Keyless, Cruise Control.
  </div>
</div>

<div class="card" data-name="Triumph Tiger 900 Rally Pro" data-brand="triumph">
  <img src="https://media.triumphmotorcycles.co.uk/image/upload/f_auto/q_auto:eco/sitecoremedialibrary/media-library/images/motorcycles/adventure-touring/my24/tiger%20900%202024/tiger%20900%20rally%20pro%20variant%20page/bikes-my24-tiger-900-rally-pro-sc2-1410x793.jpg" alt="Tiger 900 Rally Pro">
  <h3>Triumph Tiger 900 Rally Pro</h3>
  <p><b>Giá:</b> 570.000.000 VNĐ</p>
  <button onclick="toggleTech('Triumph Tiger 900 Rally Pro')">Xem công nghệ</button>
    <div class="tech" id="Triumph Tiger 900 Rally Pro">
    <b>Động cơ:</b> 888cc 3 xi-lanh, 94HP.<br>
    <b>Điện tử:</b> IMU 6 trục, Cornering ABS, TC, 6 chế độ lái, Hill Hold Control.<br>
    <b>Treo:</b> Showa 45mm, hành trình 240mm.<br>
    <b>Tiện ích:</b> TFT 7", Cruise Control, sưởi tay & yên, Bluetooth.
  </div>
</div>
<div class="card" data-name="BMW S1000RR 2018" data-brand="bmw">
  <img src="https://farm5.staticflickr.com/4284/35069599971_82b176edd9.jpg" alt="BMW S1000RR 2018">
  <h3>BMW S1000RR 2018</h3>
  <p><b>Giá:</b> 520.000.000 VNĐ</p>
  <p>Cá mập mắt lé</p>
  <p>Ưu điểm: BMW vừa đi vừa núp! mạnh dã man con ngan, đề hay hậu đều rất mạnh, tiếng máy rất hay</p>
  <P>Nhược điểm: Nóng và hay lỗi sên cam</P>
 <button onclick="toggleTech('BMW S1000RR 2018')">Xem công nghệ</button>
    <div class="tech" id="BMW S1000RR 2018">>
    <b>Động cơ:</b> 999cc DOHC, 199 mã lực, 4 xi-lanh thẳng hàng.<br>
    <b>Điện tử:</b> ABS Pro, DTC (Traction Control), Launch Control.<br>
    <b>Chế độ lái:</b> Rain, Sport, Race, Slick.<br>
    <b>Treo:</b> Showa BPF, giảm xóc sau tùy chỉnh đa điểm.<br>
    <b>Tiện ích:</b> Quickshifter 2 chiều, màn hình LCD, trọng lượng 208kg.
  </div>
</div>

<div class="card" data-name="BMW S1000RR 2025" data-brand="bmw">
  <img src="https://cdpcdn.dx1app.com/products/USA/BM/2025/MC/BMWS/S_1000_RR/50/LIGHT_WHITE_-_M_MOTORSPORT/2000000010.jpg" alt="BMW S1000RR 2025">
  <h3>BMW S1000RR 2025</h3>
  <p><b>Giá:</b> 670.000.000 VNĐ</p>
  <p>Cá Voi Sát Thủ</p>
  <p>Ưu điểm: tương tự như cá mạnh nhưng được làm mạnh hơn </p>
  <p>Nhược điểm: Nóng và hay bị sên cam</p>
  <button onclick="toggleTech('BMW S1000RR 2025')">Xem công nghệ</button>
    <div class="tech" id="BMW S1000RR 2025">
    <b>Động cơ:</b> 999cc ShiftCam, 210 mã lực @ 13.750rpm.<br>
    <b>Điện tử:</b> IMU 6 trục, Cornering ABS, Slide Control, DTC.<br>
    <b>Khí động học:</b> Winglet tạo lực ép 17.1kg ở 300km/h.<br>
    <b>Treo:</b> DDC điện tử (Dynamic Damping Control).<br>
    <b>Tiện ích:</b> Quickshifter, Pit Limiter, TFT 6.5” Bluetooth.
  </div>
</div>

<div class="card" data-name="BMW M1000RR" data-brand="bmw">
  <img src="https://dntt.mediacdn.vn/197608888129458176/2020/9/25/nh-1-1601020880824640206293.jpg" alt="BMW M1000RR">
  <h3>BMW M1000RR</h3>
  <p><b>Giá:</b> 920.000.000 VNĐ</p>
 <button onclick="toggleTech('BMW M1000RR')">Xem công nghệ</button>
    <div class="tech" id="BMW M1000RR">
      <p>M Performance</p>
      <p>Ưu điểm:mạnh hơn S1000RR và tiếng máy cực kỳ rát tai nhưng nghe khá đã</p>
      <p>Nhược điểm: Nóng và nặng ví</p>
    <b>Động cơ:</b> 999cc M Performance, 212 mã lực.<br>
    <b>Khí động học:</b> Carbon Winglet, khung nhẹ hơn 4kg.<br>
    <b>Điện tử:</b> IMU 6 trục, Slide/Wheelie Control, DTC Pro.<br>
    <b>Treo:</b> DDC M-spec, phanh M-Brembo, bánh M Carbon.<br>
    <b>Tiện ích:</b> Quickshifter, GPS Lap Timer, Race Pro Modes.
  </div>
</div>

<div class="card" data-name="BMW S1000R" data-brand="bmw">
  <img src="https://images5.1000ps.net/images_bikekat/2025/7-BMW/7592-S_1000_R/013-638659582672275066-bmw-s-1000-r.jpg?format=webp&quality=80&width=1200&height=790&bgcolor=rgba_39_42_44_0&mode=pad" alt="BMW S1000R">
  <h3>BMW S1000R</h3>
  <p><b>Giá:</b> 450.000.000 VNĐ</p>
 <button onclick="toggleTech('BMW S1000R')">Xem công nghệ</button>
    <div class="tech" id="BMW S1000R">
    <b>Động cơ:</b> 999cc Inline-4, 165 mã lực.<br>
    <b>Điện tử:</b> Traction Control DTC, ABS Pro, Wheelie Control.<br>
    <b>Tiện ích:</b> Dynamic ESA, Cruise Control, Quickshifter 2 chiều.<br>
    <b>Chế độ lái:</b> Rain, Road, Dynamic.<br>
    <b>Màn hình:</b> TFT 6.5” full color, kết nối điện thoại.
  </div>
</div>

<div class="card" data-name="BMW M1000R" data-brand="bmw">
  <img src="https://xedoisong.vn/uploads/user_4/2024/1-2024/8/bmw/xedoisong_bmw_m_1000_r_1.jpg" alt="BMW M1000R">
  <h3>BMW M1000R</h3>
  <p><b>Giá:</b> 680.000.000 VNĐ</p>
    <button onclick="toggleTech('BMW M1000R')">Xem công nghệ</button>
    <div class="tech" id="BMW M1000R">
    <b>Động cơ:</b> ShiftCam M-Spec, 210 mã lực.<br>
    <b>Khí động học:</b> Winglet tăng ổn định ở tốc cao.<br>
    <b>Điện tử:</b> IMU 6 trục, Slide/Wheelie/Launch Control.<br>
    <b>Treo:</b> DDC, phanh M, bánh Carbon M.<br>
    <b>Tiện ích:</b> Quickshifter, TFT 6.5”, 4 chế độ lái, Cruise Control.
  </div>
</div>
<!-- ======== APRILIA MOTORCYCLES ======== -->

<div class="card" data-name="Aprilia RSV4 Factory 1100" data-brand="aprilia">
  <img src="https://product.hstatic.net/200000449245/product/rsv4_nera_34dx_e07ae224cfb84b35be7941d039314490_master.jpg" alt="Aprilia RSV4 Factory 1100">
  <h3>Aprilia RSV4 Factory 1100</h3>
  <p><b>Giá:</b> 850.000.000 VNĐ</p>
  <button onclick="toggleTech('Aprilia-RSV4-Factory-1100')">Xem công nghệ</button>
  <div class="tech" id="Aprilia-RSV4-Factory-1100">
    <b>Động cơ:</b> V4 1099cc, 217 mã lực @ 13.000rpm.<br>
    <b>Điện tử:</b> APRC Suite (ATC, AWC, ALC, AEB, ACC).<br>
    <b>Khung sườn:</b> Nhôm đôi tinh chỉnh, gắp nhôm rỗng.<br>
    <b>Phuộc:</b> Öhlins Smart EC 2.0 điều chỉnh điện tử.<br>
    <b>Tiện ích:</b> TFT 5”, Cruise Control, Cornering ABS, Quickshifter 2 chiều.
  </div>
</div>

<div class="card" data-name="Aprilia RSV4 2025" data-brand="aprilia">
  <img src="https://www.cycleworld.com/resizer/A8vy5b2uNVDsB2jrxLRt2LpXOsY=/1440x0/smart/cloudfront-us-east-1.images.arcpublishing.com/octane/5E2HZXPU2NDGNA3PQGBQM3QYXM.jpg" alt="Aprilia RSV4 2025">
  <h3>Aprilia RSV4 2025</h3>
  <p><b>Giá:</b> 790.000.000 VNĐ</p>
  <button onclick="toggleTech('Aprilia-RSV4-2025')">Xem công nghệ</button>
  <div class="tech" id="Aprilia-RSV4-2025">
    <b>Động cơ:</b> 1099cc V4 65°, 217HP, hộp số 6 cấp Quickshift.<br>
    <b>Điện tử:</b> IMU 6 trục, APRC (traction, wheelie, launch, cruise, engine brake).<br>
    <b>Khí động học:</b> Winglet tích hợp thân xe, giảm lực cản gió.<br>
    <b>Treo:</b> Öhlins semi-active, Brembo Stylema caliper.<br>
    <b>Tiện ích:</b> TFT màu 5”, 6 chế độ lái, Cornering ABS.
  </div>
</div>

<div class="card" data-name="Aprilia Tuono V4 Factory" data-brand="aprilia">
  <img src="https://images.piaggio.com/aprilia/vehicles/ap6129900ebn00/ap6129900ebn03/ap6129900ebn03-01-m.png" alt="Aprilia Tuono V4 Factory">
  <h3>Aprilia Tuono V4 Factory</h3>
  <p><b>Giá:</b> 720.000.000 VNĐ</p>
  <button onclick="toggleTech('Aprilia-Tuono-V4-Factory')">Xem công nghệ</button>
  <div class="tech" id="Aprilia-Tuono-V4-Factory">
    <b>Động cơ:</b> 1077cc V4, 175 mã lực.<br>
    <b>Điện tử:</b> APRC thế hệ mới, IMU 6 trục, Cornering ABS.<br>
    <b>Treo:</b> Öhlins Smart EC 2.0 điều chỉnh tự động.<br>
    <b>Khung:</b> Nhôm đôi, gắp nhôm dạng đúc.<br>
    <b>Tiện ích:</b> Quickshifter 2 chiều, Cruise Control, TFT 5”.
  </div>
</div>

<div class="card" data-name="Aprilia RS660" data-brand="aprilia">
  <img src="https://product.hstatic.net/200000449245/product/019_rs_660_studio_dfa0f6baacbf47989e17427082240ca3.jpg" alt="Aprilia RS660">
  <h3>Aprilia RS660</h3>
  <p><b>Giá:</b> 400.000.000 VNĐ</p>
  <button onclick="toggleTech('Aprilia-RS660')">Xem công nghệ</button>
  <div class="tech" id="Aprilia-RS660">
    <b>Động cơ:</b> 659cc song song, 100 mã lực.<br>
    <b>Điện tử:</b> APRC (traction, wheelie, cruise, engine brake).<br>
    <b>Treo:</b> Kayaba 41mm USD, phuộc sau điều chỉnh preload & rebound.<br>
    <b>Khung:</b> Nhôm đôi siêu nhẹ, trọng lượng 183kg.<br>
    <b>Tiện ích:</b> Quickshifter, 5 chế độ lái, TFT 5”.
  </div>
</div>

<div class="card" data-name="Aprilia Tuono 660" data-brand="aprilia">
  <img src="https://wlassets.aprilia.com/wlassets/aprilia/master/Range/TUONO-660/family_page/2025/tab/Aprilia_Facelift_Tuono660-Factory_PDF_Tabs_900x675_Intera_1/original/Aprilia_Facelift_Tuono660-Factory_PDF_Tabs_900x675_Intera_1.png?1743158011730" alt="Aprilia Tuono 660">
  <h3>Aprilia Tuono 660</h3>
  <p><b>Giá:</b> 370.000.000 VNĐ</p>
  <button onclick="toggleTech('Aprilia-Tuono-660')">Xem công nghệ</button>
  <div class="tech" id="Aprilia-Tuono-660">
    <b>Động cơ:</b> 659cc parallel-twin, 95HP.<br>
    <b>Điện tử:</b> APRC, ABS Cornering, Ride-by-Wire.<br>
    <b>Treo:</b> Kayaba 41mm, giảm xóc sau điều chỉnh preload.<br>
    <b>Khung:</b> Nhôm đôi, gắp nhôm sau nhẹ.<br>
    <b>Tiện ích:</b> Quickshifter, 5 chế độ lái, màn hình TFT 5”.
  </div>
</div>
