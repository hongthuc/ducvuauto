<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Đức Vũ Auto - Phụ Kiện & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng | ducvuauto.com</title>
  <meta name="description" content="Đức Vũ Auto - 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng. Chuyên màn hình Android ô tô, Android Box, độ loa âm thanh, camera 360, cảm biến áp suất lốp, bọc ghế da, độ đèn bi Laser, phim cách nhiệt 3M chính hãng.">

  <!-- Meta Open Graph & Thumbnail khi chia sẻ link trang web (sử dụng logo Đức Vũ Auto) -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://ducvuauto.com/">
  <meta property="og:title" content="Đức Vũ Auto - Nội Thất & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng">
  <meta property="og:description" content="Lắp đặt màn hình Android, Camera 360, Độ đèn, Bọc ghế da, Phim cách nhiệt chính hãng tại 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng. Hotline: 0961.818.292">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w800">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w800">
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w200">

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#C8102E', /* Đỏ chủ đạo chuẩn logo ô tô */
              dark: '#9E0B22',
              light: '#FDE8EB',
            },
            carbon: {
              DEFAULT: '#16181D', /* Đen Carbon mạnh mẽ */
              light: '#23262E',
              muted: '#4B5563',
            },
            gold: {
              DEFAULT: '#D99B26',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Reset chuẩn chống vỡ layout và chống tràn viền ngang */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #F5F6F8;
      color: #1F2937;
      scroll-behavior: smooth;
    }

    /* Khung giao diện rộng 98% trên máy tính, 100% có đệm an toàn trên mobile */
    .dv-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .dv-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Thanh danh mục Desktop: chữ nhỏ gọn, viết liền không bao giờ gãy xuống dòng trong từng mục */
    .desktop-nav-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 2px 4px;
    }
    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }
    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap; /* Bắt buộc không xuống dòng bên trong tên danh mục */
      font-size: 11.5px;
      font-weight: 700;
      letter-spacing: 0.01em;
      text-transform: uppercase;
      padding: 10px 8px;
      color: #FFFFFF;
      transition: background-color 0.2s ease, color 0.2s ease;
      border-radius: 6px;
    }
    @media (min-width: 1440px) {
      .desktop-nav-link {
        font-size: 12px;
        padding: 10px 11px;
      }
    }
    .desktop-nav-link:hover,
    .desktop-nav-item:hover > .desktop-nav-link {
      background-color: rgba(255, 255, 255, 0.14);
      color: #FFD166;
    }

    /* Dropdown chuẩn Flatsome */
    .nav-dropdown {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 265px;
      background-color: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 3px solid #C8102E;
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.14);
      z-index: 90;
      padding: 8px 0;
    }
    .desktop-nav-item:hover .nav-dropdown {
      display: block;
    }
    .nav-dropdown a {
      display: block;
      padding: 8px 14px;
      font-size: 12.5px;
      font-weight: 500;
      color: #374151;
      transition: all 0.15s ease;
    }
    .nav-dropdown a:hover {
      background-color: #FEF2F2;
      color: #C8102E;
      padding-left: 18px;
    }

    /* Banner Slider chuẩn tỉ lệ 1920x1000 trên PC và 300x250 trên Mobile */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      max-width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: #16181D;
    }
    /* Trên điện thoại: tỉ lệ chuẩn 300x250 (6:5) */
    .hero-slide-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      max-height: 360px;
      overflow: hidden;
    }
    /* Trên máy tính bảng & máy tính: tỉ lệ chuẩn 1920x1000 */
    @media (min-width: 768px) {
      .hero-slide-box {
        aspect-ratio: 1920 / 1000;
        min-height: unset;
        max-height: 760px;
      }
    }
    .hero-slides-track {
      display: flex;
      width: 200%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }
    .hero-slide {
      position: relative;
      width: 50%;
      height: 100%;
      flex-shrink: 0;
      overflow: hidden;
    }

    /* Tiêu đề danh mục chuẩn Flatsome (Section Title) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 14px;
      gap: 8px;
      flex-wrap: wrap;
    }
    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 800;
      text-transform: uppercase;
      color: #16181D;
      padding-bottom: 8px;
      margin: 0;
      display: inline-flex;
      align-items: center;
      gap: 7px;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }
    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -2px;
      width: 100%;
      height: 3px;
      background-color: #C8102E;
      border-radius: 2px;
    }

    /* Thẻ sản phẩm Flatsome */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
      position: relative;
      height: 100%;
    }
    .flatsome-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 22px rgba(22, 24, 29, 0.09);
      border-color: #FCA5A5;
    }
    /* Badge giảm giá chuẩn Flatsome góc trái trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #C8102E;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 800;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(200, 16, 46, 0.35);
      line-height: 1;
    }
    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không bị thiếu chữ */
    .flatsome-product-name {
      font-size: 12px;
      line-height: 1.4;
      font-weight: 600;
      color: #1F2937;
      word-break: break-word;
      overflow-wrap: break-word;
    }
    @media (min-width: 768px) {
      .flatsome-product-name {
        font-size: 13px;
      }
    }

    /* Nút liên hệ nổi bên phải */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
    }
    .pulse-hotline {
      animation: pulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn nhưng vẫn cuộn mượt ở tab danh mục con mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-[#F5F6F8] text-gray-800 antialiased">

  <!-- =========================================================
       SECTION 1: HEADER (2 HÀNG - LOGO GỌN NHỎ, TÌM KIẾM, GIỎ HÀNG Ở HÀNG TRÊN; DANH MỤC Ở HÀNG DƯỚI)
       Không đặt nút Gọi ngay trên Header để tránh tràn viền
       ========================================================= -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">
    <!-- Hàng trên: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="border-b border-gray-100 bg-white">
      <div class="dv-container py-2 md:py-2.5">
        <div class="flex items-center justify-between gap-2 md:gap-4">

          <!-- Nút mở menu trên Mobile -->
          <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
            class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-carbon hover:bg-gray-100 shrink-0">
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <!-- Logo Đức Vũ Auto chỉnh gọn nhỏ -->
          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
            <img
              src="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w300"
              data-drive-id="18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh"
              onerror="handleDriveImgError(this, 'DUC VU AUTO')"
              alt="Logo Đức Vũ Auto"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded-md"
            >
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-sm md:text-base font-extrabold tracking-tight text-carbon group-hover:text-brand transition-colors">ĐỨC VŨ AUTO</span>
              <span class="text-[10px] font-medium text-gray-500">ducvuauto.com</span>
            </div>
          </a>

          <!-- Thanh tìm kiếm sản phẩm (hiển thị đẹp trên cả PC & Mobile) -->
          <div class="flex-1 max-w-xl mx-1 sm:mx-2 relative">
            <form id="searchForm" onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
              <input
                id="searchInput"
                type="text"
                placeholder="Tìm màn hình Android, camera 360, độ đèn..."
                autocomplete="off"
                class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand transition-all"
              >
              <button type="submit" aria-label="Tìm kiếm"
                class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand text-white flex items-center justify-center hover:bg-brand-dark transition-colors">
                <i class="fa-solid fa-magnifying-glass text-xs"></i>
              </button>
            </form>
            <!-- Kết quả tìm kiếm nhanh -->
            <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto">
            </div>
          </div>

          <!-- Nút Giỏ hàng -->
          <button id="cartBtn" type="button" onclick="openCartDrawer()"
            class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full bg-carbon text-white hover:bg-brand transition-colors shrink-0">
            <i class="fa-solid fa-cart-shopping text-sm"></i>
            <span class="hidden md:inline text-xs font-bold uppercase">Giỏ hàng</span>
            <span id="cartCountBadge"
              class="min-w-[18px] h-[18px] px-1 rounded-full bg-brand text-white text-[10px] font-extrabold flex items-center justify-center border border-white">0</span>
          </button>

        </div>
      </div>
    </div>

    <!-- Hàng dưới: Thanh Danh Mục Trang Web (Desktop - 1 hàng gọn đẹp, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-carbon border-b-2 border-brand w-full">
      <div class="dv-container">
        <ul class="desktop-nav-list py-0.5">
          <li class="desktop-nav-item">
            <a href="#trang-chu" class="desktop-nav-link">Trang chủ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">Giới thiệu</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#san-pham" class="desktop-nav-link">
              Sản phẩm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown">
              <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'all')">Màn hình &amp; Âm thanh</a>
              <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'all')">Camera &amp; Thiết bị an toàn</a>
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'all')">Nội thất &amp; Tiện nghi trong xe</a>
              <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'all')">Độ đèn &amp; Ngoại thất</a>
              <a href="#dich-vu-lap-dat">Dịch vụ lắp đặt &amp; Độ xe</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'all')" class="desktop-nav-link">
              Màn hình &amp; Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown">
              <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'man-hinh-android')">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
              <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'android-box')">Android Box ô tô</a>
              <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'do-loa-am-thanh')">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'all')" class="desktop-nav-link">
              Camera &amp; Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown">
              <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'camera-hanh-trinh')">Camera hành trình (Vietmap, 70mai...)</a>
              <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'camera-360')">Camera 360 độ ô tô</a>
              <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'ap-suat-lop')">Cảm biến áp suất lốp (TPMS)</a>
              <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'cam-bien-va-cham')">Cảm biến va chạm / Cảnh báo điểm mù</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'all')" class="desktop-nav-link">
              Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown">
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'boc-ghe-da')">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'tham-lot-san')">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'do-tran-sao')">Độ trần sao / Bọc trần da lộn</a>
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'cua-hit-cop-dien')">Cửa hít tự động / Cốp điện tự động</a>
              <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'smartkey')">Đề nổ từ xa Smartkey</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'all')" class="desktop-nav-link">
              Độ đèn &amp; Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown">
              <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'do-den-tang-sang')">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
              <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'led-noi-that')">Đèn LED nội thất (Ambient Light)</a>
              <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'phim-cach-nhiet')">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
              <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'phu-kien-trang-tri')">Phụ kiện trang trí (Vè che mưa, bệ bước, ốp chống trầy...)</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#dich-vu-lap-dat" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn nhanh trên Mobile (gọn đẹp, không tràn viền) -->
    <div class="lg:hidden bg-carbon border-b-2 border-brand w-full overflow-x-auto no-scrollbar">
      <div class="flex items-center gap-1.5 px-2.5 py-2 w-max">
        <a href="#trang-chu" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Trang chủ</a>
        <a href="#man-hinh-am-thanh" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Màn hình &amp; Âm thanh</a>
        <a href="#camera-an-toan" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Camera &amp; An toàn</a>
        <a href="#noi-that-tien-nghi" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Nội thất &amp; Tiện nghi</a>
        <a href="#do-den-ngoai-that" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Độ đèn &amp; Ngoại thất</a>
        <a href="#dich-vu-lap-dat" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Dịch vụ độ xe</a>
        <a href="#tin-tuc" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Tin tức</a>
        <a href="#lien-he" class="text-[11px] font-bold uppercase text-white bg-white/10 px-2.5 py-1.5 rounded-md whitespace-nowrap">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- Drawer Danh Mục Mobile (Accordion đầy đủ danh mục cha - con) -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/60 z-[95] hidden transition-opacity" onclick="closeMobileMenu()"></div>
  <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-[100] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-carbon text-white border-b-2 border-brand">
      <div class="flex items-center gap-2">
        <img src="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w200"
             data-drive-id="18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh"
             onerror="handleDriveImgError(this, 'LOGO')"
             alt="Logo Đức Vũ Auto" class="h-8 w-auto object-contain rounded">
        <span class="font-extrabold text-sm">ĐỨC VŨ AUTO</span>
      </div>
      <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-bold text-carbon hover:bg-red-50 hover:text-brand rounded-lg uppercase text-xs">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-bold text-carbon hover:bg-red-50 hover:text-brand rounded-lg uppercase text-xs">Giới thiệu</a>

      <!-- Accordion 1 -->
      <div class="border border-gray-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleMobileSub('mob-sub-1')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-carbon bg-gray-50 uppercase text-xs">
          <span>Màn hình &amp; Âm thanh</span>
          <i class="fa-solid fa-chevron-down text-[10px]"></i>
        </button>
        <div id="mob-sub-1" class="hidden bg-white px-3 py-1.5 space-y-1 text-xs border-t border-gray-100">
          <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'man-hinh-android'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Màn hình Android ô tô</a>
          <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'android-box'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Android Box ô tô</a>
          <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh', 'do-loa-am-thanh'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Độ loa &amp; Âm thanh</a>
        </div>
      </div>

      <!-- Accordion 2 -->
      <div class="border border-gray-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleMobileSub('mob-sub-2')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-carbon bg-gray-50 uppercase text-xs">
          <span>Camera &amp; Thiết bị an toàn</span>
          <i class="fa-solid fa-chevron-down text-[10px]"></i>
        </button>
        <div id="mob-sub-2" class="hidden bg-white px-3 py-1.5 space-y-1 text-xs border-t border-gray-100">
          <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'camera-hanh-trinh'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Camera hành trình (Vietmap, 70mai...)</a>
          <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'camera-360'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Camera 360 độ ô tô</a>
          <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'ap-suat-lop'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Cảm biến áp suất lốp (TPMS)</a>
          <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan', 'cam-bien-va-cham'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Cảm biến va chạm / Cảnh báo điểm mù</a>
        </div>
      </div>

      <!-- Accordion 3 -->
      <div class="border border-gray-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleMobileSub('mob-sub-3')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-carbon bg-gray-50 uppercase text-xs">
          <span>Nội thất &amp; Tiện nghi trong xe</span>
          <i class="fa-solid fa-chevron-down text-[10px]"></i>
        </button>
        <div id="mob-sub-3" class="hidden bg-white px-3 py-1.5 space-y-1 text-xs border-t border-gray-100">
          <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'boc-ghe-da'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Bọc ghế da ô tô</a>
          <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'tham-lot-san'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Thảm lót sàn (360, TPE, 5D/6D)</a>
          <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'do-tran-sao'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Độ trần sao / Bọc trần da lộn</a>
          <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'cua-hit-cop-dien'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Cửa hít tự động / Cốp điện tự động</a>
          <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi', 'smartkey'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Đề nổ từ xa Smartkey</a>
        </div>
      </div>

      <!-- Accordion 4 -->
      <div class="border border-gray-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleMobileSub('mob-sub-4')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-carbon bg-gray-50 uppercase text-xs">
          <span>Độ đèn &amp; Ngoại thất</span>
          <i class="fa-solid fa-chevron-down text-[10px]"></i>
        </button>
        <div id="mob-sub-4" class="hidden bg-white px-3 py-1.5 space-y-1 text-xs border-t border-gray-100">
          <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'do-den-tang-sang'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Độ đèn tăng sáng (Bi Laser, Bi LED)</a>
          <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'led-noi-that'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Đèn LED nội thất (Ambient Light)</a>
          <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'phim-cach-nhiet'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Dán phim cách nhiệt (3M, Llumar...)</a>
          <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that', 'phu-kien-trang-tri'); closeMobileMenu();" class="block py-1.5 text-gray-700 hover:text-brand">• Phụ kiện trang trí ngoại thất</a>
        </div>
      </div>

      <a href="#dich-vu-lap-dat" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-bold text-carbon hover:bg-red-50 hover:text-brand rounded-lg uppercase text-xs">Dịch vụ lắp đặt &amp; Độ xe</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-bold text-carbon hover:bg-red-50 hover:text-brand rounded-lg uppercase text-xs">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-bold text-carbon hover:bg-red-50 hover:text-brand rounded-lg uppercase text-xs">Liên hệ &amp; Báo giá</a>
    </div>

    <div class="p-3 border-t border-gray-100 bg-gray-50 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-carbon"><i class="fa-solid fa-location-dot text-brand mr-1.5"></i>490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng</p>
      <p class="font-bold text-brand"><i class="fa-solid fa-phone mr-1.5"></i>0961.818.292</p>
    </div>
  </aside>

  <!-- =========================================================
       MAIN CONTENT (RỘNG 98% TRÊN MÁY TÍNH, CHUẨN UX BUILDER FLATSOME)
       ========================================================= -->
  <main id="trang-chu" class="dv-container py-3 md:py-4 space-y-6 md:space-y-8">

    <!-- =========================================================
         SECTION 2: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         PC: 1920 x 1000 px | Mobile: 300 x 250 px
         Hình ảnh & chữ nằm trọn bên trong, cách xa viền banner, không thiếu chữ
         ========================================================= -->
    <section aria-label="Banner khuyến mãi Đức Vũ Auto" class="w-full">
      <div class="hero-slider-wrapper shadow-md" id="heroSlider"
           onmouseenter="pauseBanner()" onmouseleave="resumeBanner()">
        <div class="hero-slide-box">
          <div class="hero-slides-track" id="heroSlidesTrack">

            <!-- BANNER 1: TRUNG TÂM NÂNG CẤP & ĐỘ XE CHUYÊN NGHIỆP ĐỨC VŨ AUTO -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1=w1600"
                data-drive-id="1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1"
                onerror="handleDriveImgError(this, 'DUC VU AUTO DA NANG')"
                alt="Showroom Đức Vũ Auto Đà Nẵng"
                class="absolute inset-0 w-full h-full object-cover object-center"
              >
              <!-- Lớp phủ gradient giúp chữ nổi bật hoàn hảo trên cả PC & Mobile -->
              <div class="absolute inset-0 bg-gradient-to-r from-[#111318]/92 via-[#111318]/78 to-[#111318]/50"></div>

              <!-- Khung nội dung an toàn cách xa viền banner -->
              <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-12 md:px-20 lg:px-28">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                  <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-4">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FFD166]">
                      ĐỨC VŨ AUTO • 490 CÁCH MẠNG THÁNG 8, ĐÀ NẴNG
                    </p>
                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                      NÂNG CẤP NỘI THẤT &amp; ĐỒ CHƠI Ô TÔ CHÍNH HÃNG
                    </h1>
                    <p class="text-[11px] sm:text-sm md:text-base text-gray-200 leading-relaxed max-w-xl">
                      Chuyên màn hình Android Zestech, Teyes, Camera 360, Độ đèn Bi Laser, Bọc ghế da Nappa &amp; Phim cách nhiệt 3M bảo hành điện tử.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                      <a href="#bao-gia"
                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase transition-colors shadow-lg">
                        Nhận báo giá ngay <i class="fa-solid fa-arrow-right text-[10px]"></i>
                      </a>
                      <a href="#san-pham"
                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-xs md:text-sm font-bold uppercase transition-colors">
                        Xem sản phẩm
                      </a>
                    </div>
                  </div>
                  <!-- Khung hình minh họa sản phẩm nổi bật bên phải trên màn hình lớn -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[380px] aspect-[4/3] rounded-2xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/40 p-2">
                      <img
                        src="https://lh3.googleusercontent.com/d/1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv=w800"
                        data-drive-id="1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv"
                        onerror="handleDriveImgError(this, 'MAN HINH ANDROID')"
                        alt="Màn hình ô tô cao cấp Đức Vũ Auto"
                        class="w-full h-full object-contain rounded-xl bg-white"
                      >
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: DỊCH VỤ LẮP ĐẶT & ĐỘ XE TOÀN DIỆN -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1600"
                data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                onerror="handleDriveImgError(this, 'DICH VU DO XE')"
                alt="Dịch vụ lắp đặt và độ xe tại Đức Vũ Auto"
                class="absolute inset-0 w-full h-full object-cover object-center"
              >
              <div class="absolute inset-0 bg-gradient-to-r from-[#111318]/92 via-[#1C1417]/80 to-[#111318]/50"></div>

              <!-- Khung nội dung an toàn cách xa viền banner -->
              <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-12 md:px-20 lg:px-28">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                  <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-4">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FFD166]">
                      ƯU ĐÃI LẮP ĐẶT TRỌN GÓI • HOTLINE 0961.818.292
                    </p>
                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                      ĐỘ ĐÈN BI LASER, ÂM THANH &amp; CAMERA 360 CHUẨN ZIN
                    </h2>
                    <p class="text-[11px] sm:text-sm md:text-base text-gray-200 leading-relaxed max-w-xl">
                      Thi công cắm giắc zin 100%, không cắt trích dây điện, kỹ thuật viên giàu kinh nghiệm tại Cẩm Lệ, Đà Nẵng.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                      <a href="#do-den-ngoai-that"
                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase transition-colors shadow-lg">
                        Khám phá độ đèn <i class="fa-solid fa-bolt text-[10px]"></i>
                      </a>
                      <a href="#hinh-anh-thuc-te"
                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-xs md:text-sm font-bold uppercase transition-colors">
                        Ảnh thực tế
                      </a>
                    </div>
                  </div>
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[380px] aspect-[4/3] rounded-2xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/40 p-2">
                      <img
                        src="https://lh3.googleusercontent.com/d/1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm=w800"
                        data-drive-id="1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm"
                        onerror="handleDriveImgError(this, 'DO DEN BI LASER')"
                        alt="Đèn bi Laser Mini Xlight F+ Ultra"
                        class="w-full h-full object-contain rounded-xl bg-white"
                      >
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>

        <!-- Nút điều hướng trượt trái / phải -->
        <button type="button" onclick="prevBanner()" aria-label="Banner trước"
          class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand text-white flex items-center justify-center transition-colors">
          <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
        </button>
        <button type="button" onclick="nextBanner()" aria-label="Banner sau"
          class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand text-white flex items-center justify-center transition-colors">
          <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo vị trí Banner -->
        <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToBanner(0)" id="bannerDot0" aria-label="Banner 1"
            class="w-6 h-2 rounded-full bg-brand transition-all"></button>
          <button type="button" onclick="goToBanner(1)" id="bannerDot1" aria-label="Banner 2"
            class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SECTION 3: CAM KẾT DỊCH VỤ (GỌN NHẸ CHUẨN FLATSOME ICON BOX)
         ========================================================= -->
    <section class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4">
      <div class="bg-white rounded-xl p-3 md:p-4 border border-gray-200 flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-brand-light text-brand flex items-center justify-center shrink-0">
          <i class="fa-solid fa-shield-halved text-lg"></i>
        </div>
        <div class="min-w-0">
          <h3 class="text-xs md:text-sm font-bold text-carbon">Hàng Chính Hãng 100%</h3>
          <p class="text-[11px] text-gray-500">Bảo hành điện tử minh bạch</p>
        </div>
      </div>
      <div class="bg-white rounded-xl p-3 md:p-4 border border-gray-200 flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-brand-light text-brand flex items-center justify-center shrink-0">
          <i class="fa-solid fa-screwdriver-wrench text-lg"></i>
        </div>
        <div class="min-w-0">
          <h3 class="text-xs md:text-sm font-bold text-carbon">Lắp Đặt Cắm Giắc Zin</h3>
          <p class="text-[11px] text-gray-500">An toàn hệ thống điện xe</p>
        </div>
      </div>
      <div class="bg-white rounded-xl p-3 md:p-4 border border-gray-200 flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-brand-light text-brand flex items-center justify-center shrink-0">
          <i class="fa-solid fa-tags text-lg"></i>
        </div>
        <div class="min-w-0">
          <h3 class="text-xs md:text-sm font-bold text-carbon">Giá Niêm Yết Ưu Đãi</h3>
          <p class="text-[11px] text-gray-500">Không phát sinh chi phí ẩn</p>
        </div>
      </div>
      <div class="bg-white rounded-xl p-3 md:p-4 border border-gray-200 flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-brand-light text-brand flex items-center justify-center shrink-0">
          <i class="fa-solid fa-headset text-lg"></i>
        </div>
        <div class="min-w-0">
          <h3 class="text-xs md:text-sm font-bold text-carbon">Hỗ Trợ Kỹ Thuật 24/7</h3>
          <p class="text-[11px] text-gray-500">Tư vấn đúng nhu cầu xe</p>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SECTION 4: KHU VỰC SẢN PHẨM THEO DANH MỤC (CHUẨN FLATSOME)
         Mobile: 2 cột | Tablet: 3-4 cột | Desktop: 4-5 cột
         ========================================================= -->
    <div id="san-pham" class="space-y-7 md:space-y-9">

      <!-- DANH MỤC 1: MÀN HÌNH & ÂM THANH -->
      <section id="man-hinh-am-thanh" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
        <div class="flatsome-section-title">
          <h2><i class="fa-solid fa-display text-brand"></i> Màn Hình &amp; Âm Thanh</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5 max-w-full" data-filter-group="man-hinh-am-thanh">
            <button type="button" onclick="selectSubFilter('man-hinh-am-thanh', 'all')" data-sub="all"
              class="filter-btn active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap transition-colors">Tất cả</button>
            <button type="button" onclick="selectSubFilter('man-hinh-am-thanh', 'man-hinh-android')" data-sub="man-hinh-android"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Màn hình Android ô tô</button>
            <button type="button" onclick="selectSubFilter('man-hinh-am-thanh', 'android-box')" data-sub="android-box"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Android Box ô tô</button>
            <button type="button" onclick="selectSubFilter('man-hinh-am-thanh', 'do-loa-am-thanh')" data-sub="do-loa-am-thanh"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Độ loa &amp; Âm thanh</button>
          </div>
        </div>
        <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-2.5 md:gap-4"></div>
      </section>

      <!-- DANH MỤC 2: CAMERA & THIẾT BỊ AN TOÀN -->
      <section id="camera-an-toan" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
        <div class="flatsome-section-title">
          <h2><i class="fa-solid fa-video text-brand"></i> Camera &amp; Thiết Bị An Toàn</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5 max-w-full" data-filter-group="camera-an-toan">
            <button type="button" onclick="selectSubFilter('camera-an-toan', 'all')" data-sub="all"
              class="filter-btn active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap transition-colors">Tất cả</button>
            <button type="button" onclick="selectSubFilter('camera-an-toan', 'camera-hanh-trinh')" data-sub="camera-hanh-trinh"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Camera hành trình</button>
            <button type="button" onclick="selectSubFilter('camera-an-toan', 'camera-360')" data-sub="camera-360"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Camera 360 độ</button>
            <button type="button" onclick="selectSubFilter('camera-an-toan', 'ap-suat-lop')" data-sub="ap-suat-lop"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Áp suất lốp (TPMS)</button>
            <button type="button" onclick="selectSubFilter('camera-an-toan', 'cam-bien-va-cham')" data-sub="cam-bien-va-cham"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Cảm biến va chạm / Điểm mù</button>
          </div>
        </div>
        <div id="grid-camera-an-toan" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-2.5 md:gap-4"></div>
      </section>

      <!-- DANH MỤC 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
      <section id="noi-that-tien-nghi" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
        <div class="flatsome-section-title">
          <h2><i class="fa-solid fa-couch text-brand"></i> Nội Thất &amp; Tiện Nghi Trong Xe</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5 max-w-full" data-filter-group="noi-that-tien-nghi">
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'all')" data-sub="all"
              class="filter-btn active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap transition-colors">Tất cả</button>
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'boc-ghe-da')" data-sub="boc-ghe-da"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Bọc ghế da ô tô</button>
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'tham-lot-san')" data-sub="tham-lot-san"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Thảm lót sàn</button>
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'do-tran-sao')" data-sub="do-tran-sao"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Độ trần sao / Da lộn</button>
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'cua-hit-cop-dien')" data-sub="cua-hit-cop-dien"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Cửa hít / Cốp điện</button>
            <button type="button" onclick="selectSubFilter('noi-that-tien-nghi', 'smartkey')" data-sub="smartkey"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Đề nổ Smartkey</button>
          </div>
        </div>
        <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-2.5 md:gap-4"></div>
      </section>

      <!-- DANH MỤC 4: ĐỘ ĐÈN & NGOẠI THẤT -->
      <section id="do-den-ngoai-that" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
        <div class="flatsome-section-title">
          <h2><i class="fa-solid fa-lightbulb text-brand"></i> Độ Đèn &amp; Ngoại Thất</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5 max-w-full" data-filter-group="do-den-ngoai-that">
            <button type="button" onclick="selectSubFilter('do-den-ngoai-that', 'all')" data-sub="all"
              class="filter-btn active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap transition-colors">Tất cả</button>
            <button type="button" onclick="selectSubFilter('do-den-ngoai-that', 'do-den-tang-sang')" data-sub="do-den-tang-sang"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Độ đèn tăng sáng</button>
            <button type="button" onclick="selectSubFilter('do-den-ngoai-that', 'led-noi-that')" data-sub="led-noi-that"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Đèn LED nội thất</button>
            <button type="button" onclick="selectSubFilter('do-den-ngoai-that', 'phim-cach-nhiet')" data-sub="phim-cach-nhiet"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Dán phim cách nhiệt</button>
            <button type="button" onclick="selectSubFilter('do-den-ngoai-that', 'phu-kien-trang-tri')" data-sub="phu-kien-trang-tri"
              class="filter-btn px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap transition-colors">Phụ kiện trang trí</button>
          </div>
        </div>
        <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>

    </div>

    <!-- =========================================================
         SECTION 5: DỊCH VỤ LẮP ĐẶT & ĐỘ XE + GIỚI THIỆU CỬA HÀNG
         ========================================================= -->
    <section id="dich-vu-lap-dat" class="bg-white rounded-xl p-3.5 md:p-6 border border-gray-200 shadow-sm">
      <div class="flatsome-section-title">
        <h2><i class="fa-solid fa-car-burst text-brand"></i> Dịch Vụ Lắp Đặt &amp; Độ Xe Chuyên Nghiệp</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-6">
          <div class="rounded-xl overflow-hidden border border-gray-200 aspect-[16/10] bg-gray-100">
            <img
              src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1200"
              data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
              onerror="handleDriveImgError(this, 'DICH VU LAP DAT & DO XE')"
              alt="Dịch vụ lắp đặt và độ xe tại Đức Vũ Auto"
              class="w-full h-full object-cover"
            >
          </div>
        </div>
        <div class="lg:col-span-6 space-y-3.5">
          <h3 class="text-lg md:text-xl font-extrabold text-carbon">
            Quy Trình Thi Công Chuẩn Kỹ Thuật Tại Đức Vũ Auto
          </h3>
          <p class="text-sm text-gray-600 leading-relaxed">
            Đức Vũ Auto nhận tư vấn, lắp đặt và nâng cấp trọn gói cho tất cả các dòng xe từ Sedan, SUV, Bán tải đến Xe điện tại Đà Nẵng. Mọi hạng mục từ màn hình Android, âm thanh, camera 360, độ đèn bi Laser đến bọc ghế da đều được thực hiện bởi đội ngũ kỹ thuật viên tay nghề cao.
          </p>
          <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs md:text-sm text-gray-700">
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand"></i> Lắp đặt màn hình &amp; Android Box cắm giắc zin</li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand"></i> Căn chỉnh ánh sáng Bi Laser / Bi LED chuẩn đăng kiểm</li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand"></i> Phòng dán phim cách nhiệt 3M kín bụi tiêu chuẩn</li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand"></i> May đo bọc ghế da Nappa, độ trần sao thẩm mỹ</li>
          </ul>
          <div class="pt-1 flex flex-wrap gap-2.5">
            <a href="#bao-gia" class="px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs md:text-sm font-bold uppercase transition-colors">
              Đặt lịch lắp đặt
            </a>
            <a href="tel:0961818292" class="px-5 py-2.5 rounded-lg bg-carbon hover:bg-gray-800 text-white text-xs md:text-sm font-bold uppercase transition-colors">
              Tư vấn kỹ thuật: 0961.818.292
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SECTION 6: HÌNH ẢNH THI CÔNG THỰC TẾ (10 ẢNH THỰC TẾ KHÁCH HÀNG CUNG CẤP)
         ========================================================= -->
    <section id="hinh-anh-thuc-te" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
      <div class="flatsome-section-title">
        <h2><i class="fa-solid fa-camera-retro text-brand"></i> Hình Ảnh Lắp Đặt Thực Tế Tại Đức Vũ Auto</h2>
        <span class="text-xs text-gray-500 pb-1.5">Bấm vào ảnh để phóng to</span>
      </div>
      <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3"></div>
    </section>

    <!-- =========================================================
         SECTION 7: GIỚI THIỆU ĐỨC VŨ AUTO (VỚI ẢNH CỬA HÀNG THỰC TẾ)
         ========================================================= -->
    <section id="gioi-thieu" class="bg-white rounded-xl p-3.5 md:p-6 border border-gray-200 shadow-sm">
      <div class="flatsome-section-title">
        <h2><i class="fa-solid fa-store text-brand"></i> Giới Thiệu Về Đức Vũ Auto</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-7 space-y-3 order-2 lg:order-1">
          <h3 class="text-lg md:text-2xl font-extrabold text-carbon">
            ĐỨC VŨ AUTO — Trung Tâm Nội Thất &amp; Chăm Sóc Xe Chuyên Nghiệp Đà Nẵng
          </h3>
          <p class="text-sm text-gray-600 leading-relaxed">
            Tọa lạc tại <strong class="text-carbon">490 Cách Mạng Tháng 8, Quận Cẩm Lệ, TP. Đà Nẵng</strong>, <strong>Đức Vũ Auto (ducvuauto.com)</strong> là địa chỉ tin cậy được đông đảo chủ xe lựa chọn khi cần nâng cấp tiện nghi, tăng cường an toàn và làm đẹp cho xế yêu.
          </p>
          <p class="text-sm text-gray-600 leading-relaxed">
            Chúng tôi là đại lý phân phối chính hãng các thương hiệu hàng đầu thị trường như <strong>Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, Xlight, 3M, Kata, Kardo</strong>. Với không gian xưởng rộng rãi, trang thiết bị hiện đại và chế độ hậu mãi chu đáo, Đức Vũ Auto cam kết mang đến sự hài lòng tối đa trên từng chi tiết.
          </p>
          <div class="grid grid-cols-3 gap-2.5 pt-2">
            <div class="bg-gray-50 border border-gray-200 rounded-lg p-3 text-center">
              <div class="text-lg md:text-2xl font-extrabold text-brand">100%</div>
              <div class="text-[11px] font-medium text-gray-600">Sản phẩm chính hãng</div>
            </div>
            <div class="bg-gray-50 border border-gray-200 rounded-lg p-3 text-center">
              <div class="text-lg md:text-2xl font-extrabold text-brand">2.500+</div>
              <div class="text-[11px] font-medium text-gray-600">Xe đã nâng cấp</div>
            </div>
            <div class="bg-gray-50 border border-gray-200 rounded-lg p-3 text-center">
              <div class="text-lg md:text-2xl font-extrabold text-brand">24 Tháng</div>
              <div class="text-[11px] font-medium text-gray-600">Bảo hành tận tâm</div>
            </div>
          </div>
        </div>
        <div class="lg:col-span-5 order-1 lg:order-2">
          <div class="rounded-xl overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100 shadow-sm">
            <img
              src="https://lh3.googleusercontent.com/d/1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1=w1000"
              data-drive-id="1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1"
              onerror="handleDriveImgError(this, 'CUA HANG DUC VU AUTO')"
              alt="Cửa hàng Đức Vũ Auto 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng"
              class="w-full h-full object-cover"
            >
          </div>
          <p class="text-center text-xs text-gray-500 mt-2">
            Showroom Đức Vũ Auto — 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng
          </p>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SECTION 8: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM)
         ========================================================= -->
    <section id="tin-tuc" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
      <div class="flatsome-section-title">
        <h2><i class="fa-solid fa-newspaper text-brand"></i> Tin Tức &amp; Kinh Nghiệm Độ Xe</h2>
      </div>
      <div id="blogGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 md:gap-4"></div>
    </section>

    <!-- =========================================================
         SECTION 9: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ========================================================= -->
    <section id="bao-gia" class="bg-carbon text-white rounded-xl p-4 sm:p-6 md:p-8 shadow-md overflow-hidden">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-5 space-y-3">
          <h2 class="text-xl md:text-2xl font-extrabold uppercase text-white">
            Đăng Ký Nhận Báo Giá &amp; Tư Vấn Miễn Phí
          </h2>
          <p class="text-xs sm:text-sm text-gray-300 leading-relaxed">
            Để lại thông tin dòng xe và hạng mục bạn đang quan tâm, kỹ thuật viên <strong>Đức Vũ Auto</strong> sẽ liên hệ tư vấn cấu hình phù hợp nhất kèm báo giá ưu đãi trong vòng 5 phút.
          </p>
          <div class="space-y-2 pt-2 text-xs sm:text-sm text-gray-200">
            <p class="flex items-center gap-2.5"><i class="fa-solid fa-location-dot text-brand w-4 text-center"></i> 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng</p>
            <p class="flex items-center gap-2.5"><i class="fa-solid fa-phone text-brand w-4 text-center"></i> Hotline / Zalo: <strong class="text-white">0961.818.292</strong></p>
            <p class="flex items-center gap-2.5"><i class="fa-solid fa-clock text-brand w-4 text-center"></i> Giờ mở cửa: 07:30 – 18:30 (Thứ 2 – Chủ Nhật)</p>
          </div>
        </div>

        <div class="lg:col-span-7">
          <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="bg-white text-gray-800 rounded-xl p-4 sm:p-5 space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-gray-700 mb-1">Họ và tên *</label>
                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn"
                  class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
              </div>
              <div>
                <label class="block text-xs font-bold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                <input type="tel" id="qPhone" required placeholder="Ví dụ: 0961 818 292"
                  class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                <input type="text" id="qCar" placeholder="Ví dụ: Mazda CX-5 2023, VF3..."
                  class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
              </div>
              <div>
                <label class="block text-xs font-bold text-gray-700 mb-1">Hạng mục quan tâm</label>
                <select id="qService" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand bg-white">
                  <option value="Màn hình Android / Android Box">Màn hình Android / Android Box</option>
                  <option value="Độ loa & Âm thanh ô tô">Độ loa &amp; Âm thanh ô tô</option>
                  <option value="Camera hành trình / Camera 360">Camera hành trình / Camera 360</option>
                  <option value="Cảm biến áp suất lốp / Cảm biến va chạm">Cảm biến áp suất lốp / Cảm biến va chạm</option>
                  <option value="Bọc ghế da / Thảm lót sàn / Trần sao">Bọc ghế da / Thảm lót sàn / Trần sao</option>
                  <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít / Cốp điện / Smartkey</option>
                  <option value="Độ đèn Bi Laser / LED nội thất">Độ đèn Bi Laser / LED nội thất</option>
                  <option value="Dán phim cách nhiệt 3M / Phụ kiện">Dán phim cách nhiệt 3M / Phụ kiện</option>
                </select>
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold text-gray-700 mb-1">Nội dung yêu cầu</label>
              <textarea id="qNote" rows="2" placeholder="Nhập thêm yêu cầu hoặc sản phẩm cần báo giá..."
                class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
            </div>
            <button type="submit"
              class="w-full h-11 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm uppercase tracking-wide transition-colors shadow">
              <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi Yêu Cầu Báo Giá Ngay
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SECTION 10: GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ
         ========================================================= -->
    <section id="lien-he" class="bg-white rounded-xl p-3.5 md:p-5 border border-gray-200 shadow-sm">
      <div class="flatsome-section-title">
        <h2><i class="fa-solid fa-map-location-dot text-brand"></i> Bản Đồ Đường Đi &amp; Kết Nối Fanpage Đức Vũ Auto</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-5">

        <!-- Google Map 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng -->
        <div class="lg:col-span-7 flex flex-col">
          <div class="rounded-xl overflow-hidden border border-gray-200 w-full h-[300px] sm:h-[360px] bg-gray-100">
            <iframe
              title="Bản đồ Đức Vũ Auto - 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng"
              src="https://maps.google.com/maps?q=490%20C%C3%A1ch%20M%E1%BA%A1ng%20Th%C3%A1ng%208,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0; display:block;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
          <div class="mt-2.5 flex flex-wrap items-center justify-between gap-2 text-xs text-gray-600">
            <span><i class="fa-solid fa-location-dot text-brand mr-1"></i> <strong>Địa chỉ:</strong> 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng</span>
            <a href="https://www.google.com/maps/search/?api=1&query=490+C%C3%A1ch+M%E1%BA%A1ng+Th%C3%A1ng+8,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng"
               target="_blank" rel="noopener noreferrer"
               class="font-bold text-brand hover:underline">
              Mở chỉ đường Google Maps <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
            </a>
          </div>
        </div>

        <!-- Khung Fanpage Facebook Đức Vũ Auto ngoài trang chủ -->
        <div class="lg:col-span-5 flex flex-col">
          <div class="rounded-xl border border-gray-200 overflow-hidden bg-gray-50 flex flex-col h-full">
            <!-- Header Fanpage Card trực quan (hiển thị đẹp mọi lúc kể cả khi trình duyệt chặn iframe Facebook) -->
            <div class="relative h-32 bg-carbon overflow-hidden">
              <img
                src="https://lh3.googleusercontent.com/d/1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1=w800"
                data-drive-id="1caneotMQLot2YHFDnZFcSjcQEZ5mwsM1"
                onerror="handleDriveImgError(this, 'FANPAGE DUC VU AUTO')"
                alt="Ảnh bìa Fanpage Đức Vũ Auto"
                class="w-full h-full object-cover opacity-75"
              >
              <div class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/30 to-transparent"></div>
              <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                <img
                  src="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w200"
                  data-drive-id="18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh"
                  onerror="handleDriveImgError(this, 'DV')"
                  alt="Avatar Fanpage Đức Vũ Auto"
                  class="w-12 h-12 rounded-full border-2 border-white bg-white object-contain p-0.5 shrink-0"
                >
                <div class="min-w-0 text-white">
                  <h3 class="text-sm font-extrabold truncate">Đức Vũ Auto - Đà Nẵng</h3>
                  <p class="text-[11px] text-gray-200 truncate">Nội thất &amp; Đồ chơi ô tô chính hãng</p>
                </div>
              </div>
            </div>

            <!-- Nhúng Facebook Page Plugin + Nội dung tương tác -->
            <div class="p-3.5 flex-1 flex flex-col justify-between space-y-3 bg-white">
              <div class="w-full overflow-hidden rounded-lg border border-gray-100 bg-gray-50">
                <iframe
                  title="Fanpage Facebook Đức Vũ Auto"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100024740241871&tabs=timeline&width=480&height=175&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="100%"
                  height="175"
                  style="border:none; overflow:hidden; display:block;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                </iframe>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-2">
                <a href="https://www.facebook.com/profile.php?id=100024740241871"
                   target="_blank" rel="noopener noreferrer"
                   class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs font-bold transition-colors">
                  <i class="fa-brands fa-facebook text-sm"></i> Truy Cập Fanpage Facebook
                </a>
                <a href="https://zalo.me/0961818292"
                   target="_blank" rel="noopener noreferrer"
                   class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs font-bold transition-colors">
                  <i class="fa-solid fa-comment-dots text-sm"></i> Chat Zalo
                </a>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- =========================================================
       SECTION 11: FOOTER CHUẨN FLATSOME
       ========================================================= -->
  <footer class="bg-carbon text-gray-300 mt-8 border-t-4 border-brand w-full">
    <div class="dv-container py-8 md:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8 text-xs sm:text-sm">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh=w250"
              data-drive-id="18n1ZjYPJJxdRDCu0gii1J3z5nC3NhYMh"
              onerror="handleDriveImgError(this, 'DUC VU AUTO')"
              alt="Logo Đức Vũ Auto"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain"
            >
            <div>
              <div class="text-white font-extrabold text-base">ĐỨC VŨ AUTO</div>
              <div class="text-[11px] text-gray-400">ducvuauto.com</div>
            </div>
          </div>
          <p class="text-xs text-gray-400 leading-relaxed">
            Hệ thống nâng cấp phụ kiện, màn hình Android, âm thanh, camera 360, độ đèn, bọc ghế da và chăm sóc xe hơi chuyên nghiệp hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5">
          <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-brand mt-0.5"></i><span>490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng</span></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-phone text-brand"></i><a href="tel:0961818292" class="hover:text-white font-semibold">0961.818.292</a></li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-globe text-brand"></i><span>ducvuauto.com</span></li>
            <li class="flex items-center gap-2"><i class="fa-brands fa-facebook text-brand"></i><a href="https://www.facebook.com/profile.php?id=100024740241871" target="_blank" rel="noopener noreferrer" class="hover:text-white">Fanpage Đức Vũ Auto</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục sản phẩm -->
        <div class="space-y-2.5">
          <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Danh Mục Sản Phẩm</h4>
          <ul class="space-y-1.5 text-xs text-gray-300">
            <li><a href="#man-hinh-am-thanh" class="hover:text-white transition-colors">• Màn hình &amp; Âm thanh ô tô</a></li>
            <li><a href="#camera-an-toan" class="hover:text-white transition-colors">• Camera &amp; Thiết bị an toàn</a></li>
            <li><a href="#noi-that-tien-nghi" class="hover:text-white transition-colors">• Nội thất &amp; Tiện nghi trong xe</a></li>
            <li><a href="#do-den-ngoai-that" class="hover:text-white transition-colors">• Độ đèn &amp; Ngoại thất</a></li>
            <li><a href="#dich-vu-lap-dat" class="hover:text-white transition-colors">• Dịch vụ lắp đặt &amp; Độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 4: Chính sách -->
        <div class="space-y-2.5">
          <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Chính Sách &amp; Hỗ Trợ</h4>
          <ul class="space-y-1.5 text-xs text-gray-300">
            <li><a href="#bao-gia" class="hover:text-white transition-colors">• Chính sách bảo hành chính hãng</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition-colors">• Lắp đặt tận nơi khu vực Đà Nẵng</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition-colors">• Tư vấn kỹ thuật &amp; đặt lịch</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">• Kiến thức nâng cấp xe hơi</a></li>
          </ul>
        </div>

      </div>
    </div>
    <div class="bg-[#0F1115] py-3 border-t border-gray-800">
      <div class="dv-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <p>© 2026 <strong>Đức Vũ Auto (ducvuauto.com)</strong>. Bản quyền thuộc về Đức Vũ Auto Đà Nẵng.</p>
        <p>Địa chỉ: 490 Cách Mạng Tháng 8, Cẩm Lệ, Đà Nẵng • Hotline: 0961.818.292</p>
      </div>
    </div>
  </footer>

  <!-- =========================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       Tương thích hoàn hảo trên cả máy tính và điện thoại, không tràn viền
       ========================================================= -->
  <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Zalo -->
    <a href="https://zalo.me/0961818292" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo Đức Vũ Auto"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg p-1.5 md:pr-3.5 transition-all">
      <span class="w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/profile.php?id=100024740241871" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Đức Vũ Auto"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145DBF] text-white rounded-full shadow-lg p-1.5 md:pr-3.5 transition-all">
      <span class="w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-base"></i>
      </span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Hotline -->
    <a href="tel:0961818292" aria-label="Gọi Hotline 0961.818.292"
      class="pulse-hotline group flex items-center gap-2 bg-brand hover:bg-brand-dark text-white rounded-full shadow-xl p-1.5 md:pr-4 transition-all">
      <span class="w-9 h-9 md:w-10 md:h-10 rounded-full bg-white text-brand flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-base"></i>
      </span>
      <span class="hidden md:inline text-xs font-extrabold whitespace-nowrap">0961.818.292</span>
    </a>
  </div>

  <!-- =========================================================
       MODAL XEM CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW)
       ========================================================= -->
  <div id="productModal" class="fixed inset-0 bg-black/65 z-[110] hidden items-center justify-center p-3" onclick="closeProductModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[92vh] flex flex-col" onclick="event.stopPropagation()">
      <button type="button" onclick="closeProductModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand hover:text-white flex items-center justify-center transition-colors">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="productModalBody" class="p-4 sm:p-6 overflow-y-auto"></div>
    </div>
  </div>

  <!-- =========================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ========================================================= -->
  <div id="articleModal" class="fixed inset-0 bg-black/65 z-[110] hidden items-center justify-center p-3" onclick="closeArticleModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[92vh] flex flex-col" onclick="event.stopPropagation()">
      <button type="button" onclick="closeArticleModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand hover:text-white flex items-center justify-center transition-colors">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="articleModalBody" class="p-4 sm:p-6 overflow-y-auto"></div>
    </div>
  </div>

  <!-- =========================================================
       MODAL PHÓNG TO ẢNH THỰC TẾ (LIGHTBOX)
       ========================================================= -->
  <div id="lightboxModal" class="fixed inset-0 bg-black/85 z-[120] hidden items-center justify-center p-3" onclick="closeLightbox()">
    <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh"
      class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-brand text-white flex items-center justify-center text-lg">
      <i class="fa-solid fa-xmark"></i>
    </button>
    <div class="max-w-4xl w-full flex flex-col items-center" onclick="event.stopPropagation()">
      <img id="lightboxImg" src="" alt="Ảnh thực tế Đức Vũ Auto" class="max-h-[82vh] max-w-full object-contain rounded-xl shadow-2xl">
      <p id="lightboxCaption" class="text-white text-xs sm:text-sm font-medium mt-3 text-center"></p>
    </div>
  </div>

  <!-- =========================================================
       DRAWER GIỎ HÀNG FLATSOME
       ========================================================= -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/60 z-[105] hidden" onclick="closeCartDrawer()"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[110] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="px-4 py-3.5 bg-carbon text-white flex items-center justify-between border-b-2 border-brand">
      <h3 class="font-bold text-sm uppercase flex items-center gap-2">
        <i class="fa-solid fa-cart-shopping text-brand"></i> Giỏ Hàng Của Bạn
      </h3>
      <button type="button" onclick="closeCartDrawer()" class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-600">Tạm tính:</span>
        <span id="cartTotalPrice" class="text-base font-extrabold text-brand">0₫</span>
      </div>
      <div class="space-y-2">
        <input type="tel" id="cartCheckoutPhone" placeholder="Nhập SĐT để đặt hàng nhanh..."
          class="w-full h-9 px-3 text-xs border border-gray-300 rounded-lg focus:outline-none focus:border-brand bg-white">
        <button type="button" onclick="submitCartOrder()"
          class="w-full h-10 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs uppercase transition-colors">
          Đặt Hàng &amp; Nhận Lịch Lắp Đặt
        </button>
      </div>
    </div>
  </aside>

  <!-- =========================================================
       THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
       ========================================================= -->
  <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-[130] hidden">
    <div class="bg-carbon text-white px-4 py-2.5 rounded-xl shadow-2xl border border-brand flex items-center gap-2.5 text-xs sm:text-sm font-medium max-w-[92vw]">
      <i class="fa-solid fa-circle-check text-green-400"></i>
      <span id="toastMessage">Thao tác thành công!</span>
    </div>
  </div>

  <!-- =========================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM, BANNER 3S, LỌC DANH MỤC, GIỎ HÀNG
       ========================================================= -->
  <script>
    /* Hàm xử lý fallback ảnh Google Drive tự động đảm bảo hiển thị tốt nhất */
    function driveImgUrl(id, size = 800) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    function handleDriveImgError(imgEl, fallbackLabel) {
      const id = imgEl.getAttribute('data-drive-id');
      const step = parseInt(imgEl.getAttribute('data-err-step') || '0', 10);
      if (id && step === 0) {
        imgEl.setAttribute('data-err-step', '1');
        imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else {
        imgEl.onerror = null;
        const text = encodeURIComponent(fallbackLabel || 'Duc Vu Auto');
        imgEl.src = `https://placehold.co/600x450/16181D/FFFFFF?text=${text}`;
      }
    }

    /* Định dạng tiền tệ VNĐ chuẩn Flatsome */
    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    /* Tính % giảm giá */
    function calcDiscount(original, sale) {
      if (!original || original <= sale) return 0;
      return Math.round(((original - sale) / original) * 100);
    }

    /* ============================================================
       DỮ LIỆU TOÀN BỘ SẢN PHẨM ĐỨC VŨ AUTO (THEO ĐÚNG LINK & DANH MỤC)
       ============================================================ */
    const PRODUCTS = [
      // 1. MÀN HÌNH & ÂM THANH
      {
        id: 'p1',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        name: 'Màn Hình Z100 Zestech',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        originalPrice: 8400000,
        salePrice: 7400000,
        warranty: '24 tháng điện tử',
        desc: 'Màn hình Android Zestech Z100 chính hãng tích hợp ra lệnh giọng nói Kiki, bản đồ cảnh báo tốc độ, tự động cập nhật OTA và định vị xe từ xa.'
      },
      {
        id: 'p2',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        originalPrice: 4500000,
        salePrice: 2990000,
        warranty: '18 tháng chính hãng',
        desc: 'Màn hình DVD Android OledPro A3 Platinum tấm nền QLED sắc nét, thao tác mượt mà, giải trí đa phương tiện và tương thích lắp đặt zin cho nhiều dòng xe.'
      },
      {
        id: 'p3',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        name: 'Màn hình ô tô thông minh Gotech G3',
        driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        originalPrice: 6800000,
        salePrice: 5900000,
        warranty: '24 tháng 1 đổi 1',
        desc: 'Gotech G3 sở hữu trợ lý giọng nói thông minh Gotech GPT, kết nối sim 4G tốc độ cao, chia đôi màn hình tiện lợi và tích hợp camera lùi/360 dễ dàng.'
      },
      {
        id: 'p4',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        name: 'Màn Hình Teyes CC4 Pro',
        driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        originalPrice: 25990000,
        salePrice: 23990000,
        warranty: '24 tháng chính hãng',
        desc: 'Siêu phẩm màn hình Android Teyes CC4 Pro thế hệ cao cấp nhất với chip xử lý mạnh mẽ, màn hình độ phân giải siêu nét, hệ thống âm thanh DSP đỉnh cao.'
      },
      {
        id: 'p5',
        category: 'man-hinh-am-thanh',
        subCategory: 'android-box',
        subLabel: 'Android Box ô tô',
        name: 'Android Box Texpad TP650 Plus',
        driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        originalPrice: 7800000,
        salePrice: 6800000,
        warranty: '24 tháng chính hãng',
        desc: 'Android Box Texpad TP650 Plus biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ qua 1 dây cắm USB, giữ nguyên bảo hành hãng xe.'
      },
      {
        id: 'p6',
        category: 'man-hinh-am-thanh',
        subCategory: 'do-loa-am-thanh',
        subLabel: 'Độ loa & Âm thanh',
        name: 'Loa Sub ô tô Audison APBX 10DS',
        driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        originalPrice: 9500000,
        salePrice: 8500000,
        warranty: '24 tháng chính hãng',
        desc: 'Loa Sub hơi Audison APBX 10DS thương hiệu Ý cho dải trầm sâu lắng, uy lực, thiết kế thùng siêu gọn tối ưu không gian cốp xe.'
      },
      {
        id: 'p7',
        category: 'man-hinh-am-thanh',
        subCategory: 'do-loa-am-thanh',
        subLabel: 'Độ loa & Âm thanh',
        name: 'Loa cánh Rainbow SL C6.2',
        driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        originalPrice: 8200000,
        salePrice: 7400000,
        warranty: '24 tháng chính hãng',
        desc: 'Bộ loa cánh phân tần 2 đường tiếng Rainbow SL C6.2 công nghệ Đức, tái tạo giọng hát trong trẻo, chi tiết và âm trường rộng mở ngay trong khoang lái.'
      },

      // 2. CAMERA & THIẾT BỊ AN TOÀN
      {
        id: 'p8',
        category: 'camera-an-toan',
        subCategory: 'camera-hanh-trinh',
        subLabel: 'Camera hành trình',
        name: 'Camera hành trình Vietmap S720',
        driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        originalPrice: 3990000,
        salePrice: 3690000,
        warranty: '12 tháng chính hãng',
        desc: 'Vietmap S720 ghi hình kép trước 4K siêu nét và sau Full HD, thiết kế trụ nhỏ gọn giấu kính tinh tế, truyền tải video siêu tốc qua Wi-Fi 6.'
      },
      {
        id: 'p9',
        category: 'camera-an-toan',
        subCategory: 'camera-hanh-trinh',
        subLabel: 'Camera hành trình',
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        originalPrice: 3590000,
        salePrice: 3190000,
        warranty: '12 tháng chính hãng',
        desc: 'Camera hành trình 70mai A800SE ghi hình 4K HDR sắc nét cả ngày lẫn đêm, tích hợp GPS hiển thị tốc độ, cảnh báo ADAS và giám sát đỗ xe.'
      },
      {
        id: 'p10',
        category: 'camera-an-toan',
        subCategory: 'camera-360',
        subLabel: 'Camera 360 độ ô tô',
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        originalPrice: 11800000,
        salePrice: 9800000,
        warranty: '24 tháng chính hãng',
        desc: 'Hệ thống Camera 360 TexPad Zone 4 Plus với 4 mắt Sony siêu sáng, xóa bỏ hoàn toàn điểm mù xung quanh xe, tự động bật góc nhìn theo xi-nhan.'
      },
      {
        id: 'p11',
        category: 'camera-an-toan',
        subCategory: 'ap-suat-lop',
        subLabel: 'Cảm biến áp suất lốp (TPMS)',
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        originalPrice: 2800000,
        salePrice: 2400000,
        warranty: '24 tháng chính hãng',
        desc: 'Cảm biến áp suất lốp van trong TexPad TX900 theo dõi chính xác áp suất và nhiệt độ 4 bánh theo thời gian thực, cảnh báo sớm khi lốp non hơi hoặc quá nhiệt.'
      },
      {
        id: 'p12',
        category: 'camera-an-toan',
        subCategory: 'cam-bien-va-cham',
        subLabel: 'Cảm biến va chạm / Điểm mù',
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        originalPrice: 1850000,
        salePrice: 1500000,
        warranty: '18 tháng chính hãng',
        desc: 'Cảm biến lùi TexPad Zone 3 Sensor giúp phát hiện vật cản phía sau nhanh nhạy, cảnh báo bằng âm thanh và khoảng cách giúp lùi đỗ an toàn tuyệt đối.'
      },

      // 3. NỘI THẤT & TIỆN NGHI TRONG XE
      {
        id: 'p13',
        category: 'noi-that-tien-nghi',
        subCategory: 'boc-ghe-da',
        subLabel: 'Bọc ghế da ô tô',
        name: 'Bọc Ghế Da Ô Tô Nappa',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        originalPrice: 9500000,
        salePrice: 7900000,
        warranty: '36 tháng bong tróc',
        desc: 'Bọc ghế da Nappa cao cấp mềm mịn, thoáng khí, không mùi hôi, may đo chuẩn phom ghế zin từng dòng xe, nâng tầm sang trọng khoang nội thất.'
      },
      {
        id: 'p14',
        category: 'noi-that-tien-nghi',
        subCategory: 'boc-ghe-da',
        subLabel: 'Bọc ghế da ô tô',
        name: 'Bọc ghế da công nghiệp cho ô tô',
        driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        originalPrice: 6200000,
        salePrice: 5200000,
        warranty: '24 tháng sử dụng',
        desc: 'Bọc ghế da công nghiệp dày dặn, chống bám bẩn, dễ dàng vệ sinh, màu sắc phối theo yêu cầu chủ xe với mức chi phí cực kỳ hợp lý.'
      },
      {
        id: 'p15',
        category: 'noi-that-tien-nghi',
        subCategory: 'tham-lot-san',
        subLabel: 'Thảm lót sàn ô tô',
        name: 'Thảm Lót Sàn ô tô Kata',
        driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        originalPrice: 2290000,
        salePrice: 1990000,
        warranty: '18 tháng chính hãng',
        desc: 'Thảm lót sàn Kata chất liệu PVC nguyên sinh cao cấp chuẩn SGS Châu Âu, không mùi, chống thấm nước, cắt CNC vừa khít tuyệt đối từng dòng xe.'
      },
      {
        id: 'p16',
        category: 'noi-that-tien-nghi',
        subCategory: 'tham-lot-san',
        subLabel: 'Thảm lót sàn ô tô',
        name: 'Thảm lót sàn ô tô Kardo',
        driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        originalPrice: 2400000,
        salePrice: 2090000,
        warranty: '18 tháng chính hãng',
        desc: 'Thảm sàn khuôn đúc TPE Kardo viền cao chống tràn nước và bùn đất vượt trội, có khóa chốt chống trượt đảm bảo an toàn chân ga - chân phanh.'
      },
      {
        id: 'p17',
        category: 'noi-that-tien-nghi',
        subCategory: 'do-tran-sao',
        subLabel: 'Độ trần sao / Da lộn',
        name: 'Led trần sao rơi (360 bóng)',
        driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        originalPrice: 5500000,
        salePrice: 4500000,
        warranty: '18 tháng chính hãng',
        desc: 'Độ LED trần sao rơi 360 sợi quang lung linh phong cách xe siêu sang, tùy chỉnh đa màu sắc và hiệu ứng sao băng qua ứng dụng điện thoại.'
      },
      {
        id: 'p18',
        category: 'noi-that-tien-nghi',
        subCategory: 'cua-hit-cop-dien',
        subLabel: 'Cửa hít / Cốp điện',
        name: 'Cửa hít ô tô tự động Master Door',
        driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        originalPrice: 14500000,
        salePrice: 12500000,
        warranty: '36 tháng chính hãng',
        desc: 'Cửa hít tự động Master Door đóng cửa nhẹ nhàng, êm ái không gây tiếng ồn, trang bị cảm biến chống kẹt tay thông minh, lắp đặt chuẩn ngàm zin.'
      },
      {
        id: 'p19',
        category: 'noi-that-tien-nghi',
        subCategory: 'smartkey',
        subLabel: 'Đề nổ từ xa Smartkey',
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        originalPrice: 5200000,
        salePrice: 4400000,
        warranty: '24 tháng chính hãng',
        desc: 'Bộ đề nổ từ xa Smartkey DSmart giúp khởi động làm mát khoang xe từ xa, tự động khóa/mở cửa khi lại gần và nâng cấp nút bấm Start/Stop hiện đại.'
      },

      // 4. ĐỘ ĐÈN & NGOẠI THẤT
      {
        id: 'p20',
        category: 'do-den-ngoai-that',
        subCategory: 'do-den-tang-sang',
        subLabel: 'Độ đèn tăng sáng',
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        originalPrice: 10500000,
        salePrice: 9200000,
        warranty: '24 tháng chính hãng',
        desc: 'Bi Laser Mini Xlight F+ Ultra kích thước nhỏ gọn 1.8 inch tương thích cho các dòng xe chóa hẹp, ánh sáng cos bám đường sắc nét và pha laser chiếu xa vượt trội.'
      },
      {
        id: 'p21',
        category: 'do-den-ngoai-that',
        subCategory: 'led-noi-that',
        subLabel: 'Đèn LED nội thất',
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        originalPrice: 4200000,
        salePrice: 3500000,
        warranty: '18 tháng chính hãng',
        desc: 'Hệ thống LED viền nội thất Ambient Light V3 64 màu chạy đuổi mượt mà, điều khiển qua App điện thoại, tạo không gian lái đẳng cấp về đêm.'
      },
      {
        id: 'p22',
        category: 'do-den-ngoai-that',
        subCategory: 'phim-cach-nhiet',
        subLabel: 'Dán phim cách nhiệt',
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        originalPrice: 3800000,
        salePrice: 3200000,
        warranty: '10 năm điện tử 3M',
        desc: 'Phim cách nhiệt 3M Crystalline CR20 quang học 200 lớp độc quyền, cản tia UV đến 99.9%, giảm chói tối ưu và cách nhiệt vượt trội dưới nắng gắt miền Trung.'
      },
      {
        id: 'p23',
        category: 'do-den-ngoai-that',
        subCategory: 'phu-kien-trang-tri',
        subLabel: 'Phụ kiện trang trí',
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        originalPrice: 650000,
        salePrice: 490000,
        warranty: '12 tháng sử dụng',
        desc: 'Bộ vè che mưa nhựa ABS cao cấp phối viền Inox sáng bóng dành riêng cho Chevrolet Aveo (2011-2025), ngăn nước mưa hắt khi hé kính và tăng nét thể thao.'
      }
    ];

    /* 10 ẢNH THI CÔNG THỰC TẾ TẠI ĐỨC VŨ AUTO */
    const REAL_GALLERY = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công nâng cấp nội thất ô tô tại Đức Vũ Auto' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Lắp đặt màn hình Android thông minh chuẩn giắc zin' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Nâng cấp thiết bị an toàn & hỗ trợ lái xe' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Thi công độ đèn tăng sáng căn chỉnh chuẩn kỹ thuật' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Hoàn thiện nội thất & tiện nghi khoang lái' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Nâng cấp phụ kiện cao cấp tại Đức Vũ Auto Đà Nẵng' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Kiểm tra & bàn giao xe hoàn thiện cho khách hàng' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Thi công tỉ mỉ bởi đội ngũ kỹ thuật viên Đức Vũ Auto' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Lắp đặt hoàn chỉnh phụ kiện chính hãng' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Dự án nâng cấp xe thực tế tại 490 Cách Mạng Tháng 8' }
    ];

    /* BÀI VIẾT TIN TỨC TRANG CHỦ */
    const ARTICLES = [
      {
        id: 'a1',
        title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp: Nên chọn Zestech, Teyes hay OledPro?',
        date: '08/12/2026',
        category: 'Tư vấn màn hình',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        excerpt: 'So sánh chi tiết cấu hình, độ mượt, tính năng ra lệnh giọng nói và mức giá giữa các dòng màn hình Android bán chạy nhất hiện nay.',
        content: 'Khi nâng cấp màn hình Android cho ô tô, chủ xe cần cân nhắc nhu cầu sử dụng thực tế và ngân sách. Nếu bạn muốn tối ưu chi phí dưới 3 triệu đồng, OledPro A3 Platinum là lựa chọn hợp lý. Phân khúc tầm trung 6 - 8 triệu nổi bật với Gotech G3 và Zestech Z100 nhờ hệ sinh thái cảnh báo phạt nguội và giọng nói Kiki cực nhạy. Với chủ xe yêu cầu cấu hình đỉnh cao, âm thanh DSP chuyên sâu thì Teyes CC4 Pro chính là lựa chọn đẳng cấp nhất. Tất cả đều được Đức Vũ Auto lắp đặt cắm giắc zin 100%.'
      },
      {
        id: 'a2',
        title: 'Có nên độ đèn Bi Laser Mini cho xe chóa hẹp? Lưu ý quan trọng để qua đăng kiểm',
        date: '04/12/2026',
        category: 'Độ đèn tăng sáng',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        excerpt: 'Đèn Bi Laser Mini Xlight F+ Ultra giải quyết triệt để tình trạng đèn zin tối mờ mà vẫn giữ đường cắt chống chói văn minh.',
        content: 'Nhiều dòng xe đời mới sử dụng chóa đèn thiết kế hẹp khiến việc lắp bi kích thước 3.0 inch gặp khó khăn. Sự ra đời của Bi Laser Mini như Xlight F+ Ultra (1.8 inch) giúp giữ nguyên thẩm mỹ chóa đèn zin, tăng độ sáng gấp nhiều lần và có đường cắt ánh sáng phẳng, không gây chói mắt xe đối diện. Tại Đức Vũ Auto, kỹ thuật viên luôn căn chỉnh bằng bảng canh laser chuẩn xác để đảm bảo an toàn khi đi đêm và thuận tiện đăng kiểm.'
      },
      {
        id: 'a3',
        title: 'Dán phim cách nhiệt 3M Crystalline tại Đà Nẵng: Cách phân biệt hàng chính hãng',
        date: '29/11/2026',
        category: 'Phim cách nhiệt',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        excerpt: 'Nắng nóng miền Trung khiến khoang xe hấp thụ nhiệt lớn. Tìm hiểu thông số phim 3M CR20 và cách tra cứu bảo hành điện tử chính hãng.',
        content: 'Phim cách nhiệt 3M Crystalline sử dụng công nghệ quang học 200 lớp phi kim loại giúp cản nhiệt cao mà không gây cản sóng GPS hay thẻ thu phí tự động. Để đảm bảo dán đúng phim 3M chính hãng, khách hàng nên kiểm tra logo 3M ẩn trên phim, đo thông số trực tiếp bằng máy test tia hồng ngoại/UV trước khi thi công và nhận mã bảo hành điện tử 10 năm ngay sau khi hoàn thiện tại Đức Vũ Auto.'
      },
      {
        id: 'a4',
        title: 'Top 5 phụ kiện an toàn nên lắp ngay khi mới nhận xe ô tô',
        date: '21/11/2026',
        category: 'Kinh nghiệm lái xe',
        driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        excerpt: 'Camera hành trình, cảm biến áp suất lốp TPMS, camera 360, thảm lót sàn và phim cách nhiệt là bộ 5 trang bị thiết yếu cho mọi chủ xe mới.',
        content: 'Ngay sau khi nhận xe mới, thay vì lắp dàn trải, chủ xe nên ưu tiên 5 trang bị thiết thực nhất: 1) Camera hành trình (Vietmap S720 / 70mai A800SE) bảo vệ quyền lợi khi tham gia giao thông; 2) Cảm biến áp suất lốp TexPad TX900 phòng tránh nổ lốp; 3) Dán phim cách nhiệt chống nóng bảo vệ nội thất; 4) Thảm lót sàn Kata/Kardo giữ sàn sạch sẽ không mùi; 5) Camera 360 hoặc cảm biến lùi hỗ trợ đỗ xe trong phố đông.'
      }
    ];

    /* Trạng thái lọc danh mục con & Giỏ hàng */
    const activeFilters = {
      'man-hinh-am-thanh': 'all',
      'camera-an-toan': 'all',
      'noi-that-tien-nghi': 'all',
      'do-den-ngoai-that': 'all'
    };

    let cart = [];

    /* Render 1 thẻ sản phẩm chuẩn Flatsome */
    function createProductCardHTML(p) {
      const discount = calcDiscount(p.originalPrice, p.salePrice);
      return `
        <article class="flatsome-product-card group">
          ${discount > 0 ? `<div class="flatsome-sale-badge">-${discount}%</div>` : ''}
          <div class="relative aspect-square w-full bg-white p-2.5 flex items-center justify-center overflow-hidden cursor-pointer border-b border-gray-100"
               onclick="openProductModal('${p.id}')">
            <img
              src="${driveImgUrl(p.driveId, 600)}"
              data-drive-id="${p.driveId}"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              alt="${p.name}"
              loading="lazy"
              class="w-full h-full object-contain group-hover:scale-105 transition-transform duration-300"
            >
          </div>
          <div class="p-2.5 md:p-3 flex flex-col flex-1 justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 font-medium uppercase tracking-wide mb-1">${p.subLabel}</p>
              <h3 class="flatsome-product-name cursor-pointer hover:text-brand transition-colors"
                  onclick="openProductModal('${p.id}')">
                ${p.name}
              </h3>
            </div>
            <div class="space-y-2 pt-1">
              <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                <span class="text-xs sm:text-sm font-extrabold text-brand">${formatVND(p.salePrice)}</span>
                ${p.originalPrice > p.salePrice ? `<span class="text-[10px] sm:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
              </div>
              <div class="grid grid-cols-2 gap-1.5">
                <button type="button" onclick="openProductModal('${p.id}')"
                  class="py-1.5 px-1.5 rounded-lg border border-gray-200 hover:border-carbon text-carbon text-[11px] font-bold transition-colors text-center">
                  Chi tiết
                </button>
                <button type="button" onclick="addToCart('${p.id}')"
                  class="py-1.5 px-1.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] font-bold transition-colors text-center">
                  <i class="fa-solid fa-cart-plus mr-0.5"></i> Chọn
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /* Render danh sách sản phẩm cho từng danh mục */
    function renderCategoryGrid(catId) {
      const container = document.getElementById(`grid-${catId}`);
      if (!container) return;
      const sub = activeFilters[catId] || 'all';
      const filtered = PRODUCTS.filter(p => p.category === catId && (sub === 'all' || p.subCategory === sub));
      container.innerHTML = filtered.map(createProductCardHTML).join('');
    }

    /* Chọn bộ lọc danh mục con */
    function selectSubFilter(catId, subId) {
      activeFilters[catId] = subId;
      const group = document.querySelector(`[data-filter-group="${catId}"]`);
      if (group) {
        group.querySelectorAll('.filter-btn').forEach(btn => {
          const isMatch = btn.getAttribute('data-sub') === subId;
          btn.classList.toggle('bg-brand', isMatch);
          btn.classList.toggle('text-white', isMatch);
          btn.classList.toggle('bg-gray-100', !isMatch);
          btn.classList.toggle('text-gray-700', !isMatch);
        });
      }
      renderCategoryGrid(catId);
    }

    /* Render 10 ảnh thực tế */
    function renderRealGallery() {
      const grid = document.getElementById('realGalleryGrid');
      if (!grid) return;
      grid.innerHTML = REAL_GALLERY.map((item, idx) => `
        <button type="button" onclick="openLightbox(${idx})"
          class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-gray-200 bg-gray-100 focus:outline-none">
          <img
            src="${driveImgUrl(item.id, 600)}"
            data-drive-id="${item.id}"
            onerror="handleDriveImgError(this, 'ANH THUC TE ${idx + 1}')"
            alt="${item.title}"
            loading="lazy"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
          >
          <div class="absolute inset-0 bg-black/0 group-hover:bg-black/30 transition-colors flex items-center justify-center">
            <span class="opacity-0 group-hover:opacity-100 w-9 h-9 rounded-full bg-white/90 text-carbon flex items-center justify-center transition-opacity">
              <i class="fa-solid fa-magnifying-glass-plus text-sm"></i>
            </span>
          </div>
        </button>
      `).join('');
    }

    /* Render danh mục bài viết trang chủ */
    function renderBlogs() {
      const grid = document.getElementById('blogGrid');
      if (!grid) return;
      grid.innerHTML = ARTICLES.map(a => `
        <article class="bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition-shadow cursor-pointer"
                 onclick="openArticleModal('${a.id}')">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden border-b border-gray-100">
            <img
              src="${driveImgUrl(a.driveId, 600)}"
              data-drive-id="${a.driveId}"
              onerror="handleDriveImgError(this, 'TIN TUC')"
              alt="${a.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            >
          </div>
          <div class="p-3.5 flex flex-col flex-1 justify-between space-y-2">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[11px] text-gray-400">
                <span class="font-semibold text-brand">${a.category}</span>
                <span><i class="fa-regular fa-calendar mr-1"></i>${a.date}</span>
              </div>
              <h3 class="text-xs sm:text-sm font-bold text-carbon leading-snug hover:text-brand transition-colors">
                ${a.title}
              </h3>
              <p class="text-xs text-gray-600 leading-relaxed line-clamp-3">
                ${a.excerpt}
              </p>
            </div>
            <span class="text-xs font-bold text-brand inline-flex items-center gap-1 pt-1">
              Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    /* ============================================================
       BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI
       ============================================================ */
    let currentBanner = 0;
    const totalBanners = 2;
    let bannerTimer = null;

    function updateBannerUI() {
      const track = document.getElementById('heroSlidesTrack');
      if (track) {
        track.style.transform = `translateX(-${currentBanner * 50}%)`;
      }
      for (let i = 0; i < totalBanners; i++) {
        const dot = document.getElementById(`bannerDot${i}`);
        if (dot) {
          dot.className = i === currentBanner
            ? 'w-6 h-2 rounded-full bg-brand transition-all'
            : 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
        }
      }
    }

    function nextBanner() {
      currentBanner = (currentBanner + 1) % totalBanners;
      updateBannerUI();
    }

    function prevBanner() {
      currentBanner = (currentBanner - 1 + totalBanners) % totalBanners;
      updateBannerUI();
    }

    function goToBanner(idx) {
      currentBanner = idx;
      updateBannerUI();
      resetBannerTimer();
    }

    function startBannerTimer() {
      stopBannerTimer();
      bannerTimer = setInterval(nextBanner, 3000); // Tự trượt đúng 3 giây
    }

    function stopBannerTimer() {
      if (bannerTimer) {
        clearInterval(bannerTimer);
        bannerTimer = null;
      }
    }

    function resetBannerTimer() {
      startBannerTimer();
    }

    function pauseBanner() { stopBannerTimer(); }
    function resumeBanner() { startBannerTimer(); }

    /* Hỗ trợ vuốt cảm ứng cho Banner trên điện thoại */
    let touchStartX = 0;
    const sliderEl = document.getElementById('heroSlider');
    if (sliderEl) {
      sliderEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
        stopBannerTimer();
      }, { passive: true });
      sliderEl.addEventListener('touchend', e => {
        const diff = touchStartX - e.changedTouches[0].screenX;
        if (Math.abs(diff) > 40) {
          if (diff > 0) nextBanner();
          else prevBanner();
        }
        startBannerTimer();
      }, { passive: true });
    }

    /* ============================================================
       TÌM KIẾM SẢN PHẨM NHANH TRÊN HEADER
       ============================================================ */
    const searchInput = document.getElementById('searchInput');
    const searchDropdown = document.getElementById('searchDropdown');

    function renderSearchResults(keyword) {
      const q = keyword.trim().toLowerCase();
      if (!q) {
        searchDropdown.classList.add('hidden');
        return;
      }
      const matched = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) || p.subLabel.toLowerCase().includes(q)
      );
      if (matched.length === 0) {
        searchDropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}".</div>`;
      } else {
        searchDropdown.innerHTML = matched.slice(0, 7).map(p => `
          <div onclick="openProductModal('${p.id}'); searchDropdown.classList.add('hidden');"
               class="flex items-center gap-3 p-2.5 hover:bg-gray-50 cursor-pointer border-b border-gray-100 last:border-0">
            <img src="${driveImgUrl(p.driveId, 200)}" data-drive-id="${p.driveId}"
                 onerror="handleDriveImgError(this, 'SP')"
                 alt="${p.name}" class="w-11 h-11 rounded-lg object-contain bg-white border border-gray-200 p-0.5 shrink-0">
            <div class="min-w-0 flex-1">
              <div class="text-xs font-bold text-carbon leading-snug">${p.name}</div>
              <div class="flex items-center gap-2 mt-0.5">
                <span class="text-xs font-extrabold text-brand">${formatVND(p.salePrice)}</span>
                <span class="text-[10px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
              </div>
            </div>
          </div>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    }

    searchInput.addEventListener('input', e => renderSearchResults(e.target.value));
    document.addEventListener('click', e => {
      if (!e.target.closest('#searchForm') && !e.target.closest('#searchDropdown')) {
        searchDropdown.classList.add('hidden');
      }
    });

    function handleSearchSubmit(e) {
      e.preventDefault();
      renderSearchResults(searchInput.value);
    }

    /* ============================================================
       MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT & LIGHTBOX
       ============================================================ */
    function openProductModal(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const discount = calcDiscount(p.originalPrice, p.salePrice);
      const modal = document.getElementById('productModal');
      const body = document.getElementById('productModalBody');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-center">
          <div class="relative bg-gray-50 border border-gray-200 rounded-xl p-4 aspect-square flex items-center justify-center">
            ${discount > 0 ? `<div class="flatsome-sale-badge">-${discount}%</div>` : ''}
            <img src="${driveImgUrl(p.driveId, 800)}" data-drive-id="${p.driveId}"
                 onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
                 alt="${p.name}" class="w-full h-full object-contain">
          </div>
          <div class="space-y-3">
            <span class="text-[11px] font-bold uppercase text-brand">${p.subLabel}</span>
            <h3 class="text-base sm:text-lg font-extrabold text-carbon leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5">
              <span class="text-xl font-extrabold text-brand">${formatVND(p.salePrice)}</span>
              ${p.originalPrice > p.salePrice ? `<span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="bg-gray-50 rounded-lg p-3 text-xs space-y-1.5 border border-gray-200">
              <p><i class="fa-solid fa-shield-halved text-brand mr-1.5"></i><strong>Bảo hành:</strong> ${p.warranty}</p>
              <p><i class="fa-solid fa-wrench text-brand mr-1.5"></i><strong>Lắp đặt:</strong> Miễn phí công lắp tại 490 Cách Mạng Tháng 8, Đà Nẵng</p>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                class="py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase transition-colors">
                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ
              </button>
              <a href="https://zalo.me/0961818292" target="_blank" rel="noopener noreferrer"
                class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs font-bold uppercase text-center transition-colors">
                Tư vấn qua Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticleModal(articleId) {
      const a = ARTICLES.find(x => x.id === articleId);
      if (!a) return;
      const modal = document.getElementById('articleModal');
      const body = document.getElementById('articleModalBody');
      body.innerHTML = `
        <div class="space-y-3.5">
          <div class="flex items-center gap-3 text-xs text-gray-500">
            <span class="font-bold text-brand uppercase">${a.category}</span>
            <span>•</span>
            <span>${a.date}</span>
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-carbon leading-snug">${a.title}</h3>
          <div class="rounded-xl overflow-hidden border border-gray-200 aspect-[16/9] bg-gray-100">
            <img src="${driveImgUrl(a.driveId, 900)}" data-drive-id="${a.driveId}"
                 onerror="handleDriveImgError(this, 'TIN TUC')"
                 alt="${a.title}" class="w-full h-full object-cover">
          </div>
          <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
          <div class="pt-2 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs text-gray-500">Cần tư vấn trực tiếp? Gọi <strong>0961.818.292</strong></span>
            <a href="#bao-gia" onclick="closeArticleModal()"
              class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold uppercase">Nhận báo giá</a>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('articleModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openLightbox(idx) {
      const item = REAL_GALLERY[idx];
      if (!item) return;
      const img = document.getElementById('lightboxImg');
      const cap = document.getElementById('lightboxCaption');
      img.setAttribute('data-drive-id', item.id);
      img.setAttribute('data-err-step', '0');
      img.onerror = function () { handleDriveImgError(this, 'ANH THUC TE'); };
      img.src = driveImgUrl(item.id, 1400);
      cap.textContent = item.title;
      const modal = document.getElementById('lightboxModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightboxModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ============================================================
       GIỎ HÀNG (CART DRAWER)
       ============================================================ */
    function addToCart(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...p, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${p.name}" vào giỏ hàng!`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalQty;
      document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

      const container = document.getElementById('cartItemsContainer');
      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-400 space-y-2">
            <i class="fa-solid fa-cart-shopping text-3xl"></i>
            <p class="text-xs">Giỏ hàng của bạn đang trống.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 bg-gray-50 rounded-xl border border-gray-200 items-center">
          <img src="${driveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}"
               onerror="handleDriveImgError(this, 'SP')"
               alt="${item.name}" class="w-14 h-14 object-contain bg-white rounded-lg border border-gray-200 p-1 shrink-0">
          <div class="min-w-0 flex-1">
            <h4 class="text-xs font-bold text-carbon leading-snug">${item.name}</h4>
            <div class="text-xs font-extrabold text-brand mt-0.5">${formatVND(item.salePrice)}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)"
                class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-bold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)"
                class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function submitCartOrder() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi đặt hàng!');
        return;
      }
      const phone = document.getElementById('cartCheckoutPhone').value.trim();
      if (!phone || phone.length < 9) {
        showToast('Vui lòng nhập số điện thoại hợp lệ để Đức Vũ Auto liên hệ!');
        document.getElementById('cartCheckoutPhone').focus();
        return;
      }
      cart = [];
      document.getElementById('cartCheckoutPhone').value = '';
      updateCartUI();
      closeCartDrawer();
      showToast(`Đã gửi đơn hàng thành công! Đức Vũ Auto sẽ gọi lại số ${phone} ngay.`);
    }

    /* ============================================================
       MOBILE MENU DRAWER & FORM BÁO GIÁ & TOAST
       ============================================================ */
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    if (mobileMenuBtn) {
      mobileMenuBtn.addEventListener('click', () => {
        document.getElementById('mobileMenuOverlay').classList.remove('hidden');
        document.getElementById('mobileMenuDrawer').classList.remove('-translate-x-full');
      });
    }

    function closeMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.add('hidden');
      document.getElementById('mobileMenuDrawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      e.target.reset();
      showToast(`Cảm ơn ${name}! Yêu cầu báo giá (SĐT: ${phone}) đã gửi đến Đức Vũ Auto.`);
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      const txt = document.getElementById('toastMessage');
      txt.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    /* KHỞI TẠO TOÀN BỘ GIAO DIỆN KHI TẢI TRANG */
    window.addEventListener('DOMContentLoaded', () => {
      renderCategoryGrid('man-hinh-am-thanh');
      renderCategoryGrid('camera-an-toan');
      renderCategoryGrid('noi-that-tien-nghi');
      renderCategoryGrid('do-den-ngoai-that');
      renderRealGallery();
      renderBlogs();
      updateCartUI();
      startBannerTimer();
    });
  </script>
</body>
</html>
