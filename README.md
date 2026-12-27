<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Quảng Cáo Nguyễn Dũng - Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng | quangcaonguyendung.com</title>
  <meta name="description" content="Quảng Cáo Nguyễn Dũng chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED ma trận, Neon Sign, mặt dựng Alu tại Ngũ Hành Sơn, Đà Nẵng. Hotline: 0935.426.416." />

  <!-- Meta Thumbnail chia sẻ link trang web (sử dụng Logo Quảng Cáo Nguyễn Dũng) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangcaonguyendung.com/" />
  <meta property="og:site_name" content="Quảng Cáo Nguyễn Dũng" />
  <meta property="og:title" content="Quảng Cáo Nguyễn Dũng - Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng" />
  <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu uy tín tại Ngũ Hành Sơn, Đà Nẵng. Hotline: 0935.426.416." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w1000" />
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w1000" />
  <meta property="og:image:alt" content="Logo Quảng Cáo Nguyễn Dũng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Quảng Cáo Nguyễn Dũng - quangcaonguyendung.com" />
  <meta name="twitter:description" content="Thiết kế & thi công bảng hiệu quảng cáo chuyên nghiệp tại Ngũ Hành Sơn, Đà Nẵng - 0935.426.416" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w256" />

  <!-- Google Fonts: Inter chuẩn Flatsome hiện đại, rõ nét tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3B75',     // Xanh dương đậm chủ đạo nhận diện bảng hiệu
              dark: '#07274F',        // Xanh navy đậm
              light: '#EBF3FC',       // Nền xanh nhạt
              accent: '#D92626',      // Đỏ nổi bật theo tông logo quảng cáo
              accentHover: '#B91C1C',
              gold: '#F59E0B',        // Vàng đồng điểm nhấn
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo tuyệt đối không tràn viền ngang, không lệch phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #1e293b;
      background-color: #f8fafc;
      scroll-behavior: smooth;
    }

    /* Container chuẩn 98% màn hình trên máy tính, gọn đẹp trên điện thoại */
    .nd-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .nd-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Banner đúng tỷ lệ: Mobile 300x250 | Desktop 1920x1000 */
    .nd-banner-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #07274F;
    }
    @media (min-width: 768px) {
      .nd-banner-stage {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Menu dropdown mượt mà chuẩn Flatsome */
    .nav-dropdown-parent {
      position: relative;
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      pointer-events: none;
    }
    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Tiêu đề section kiểu Flatsome UX Builder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 8px;
      margin-bottom: 16px;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
    }
    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #0B3B75;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes ringPulse {
      0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(217, 38, 38, 0.55); }
      70% { transform: scale(1.04); box-shadow: 0 0 0 12px rgba(217, 38, 38, 0); }
      100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(217, 38, 38, 0); }
    }
    .hotline-pulse {
      animation: ringPulse 2.2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt nếu cần */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">

  <!-- ========================================================= -->
  <!-- HEADER CHUẨN FLATSOME 2 HÀNG (KHÔNG CÓ NÚT GỌI NGAY)     -->
  <!-- ========================================================= -->
  <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
    <!-- HÀNG TRÊN: Logo (gọn nhỏ) + Tìm kiếm + Giỏ hàng -->
    <div class="nd-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-100 shrink-0 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Quảng cáo Nguyễn Dũng (chỉnh gọn nhỏ) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w400"
            data-fallback="https://lh3.googleusercontent.com/d/1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui"
            alt="Logo Quảng Cáo Nguyễn Dũng"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
            onerror="handleImgError(this, 'NGUYỄN DŨNG')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold text-brand-primary tracking-tight uppercase">Quảng Cáo Nguyễn Dũng</span>
            <span class="text-[11px] text-slate-500 font-medium">quangcaonguyendung.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm / dịch vụ -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-4">
          <form id="headerSearchForm" class="relative flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15 transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition"
            >
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 105.5 5.5a7.5 7.5 0 0011.15 11.15z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Nút Giỏ hàng / Dự toán báo giá (KHÔNG có nút Gọi ngay trên Header) -->
        <button
          id="openCartBtn"
          type="button"
          class="relative flex items-center gap-2 px-3 sm:px-3.5 h-9 sm:h-10 rounded-full border border-slate-200 bg-white hover:border-brand-primary hover:bg-brand-light/50 text-slate-800 shrink-0 transition"
          aria-label="Giỏ hàng dự toán"
        >
          <svg class="w-5 h-5 text-brand-primary" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="hidden md:inline text-xs font-semibold text-slate-700">Giỏ hàng</span>
          <span
            id="cartCountBadge"
            class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-accent rounded-full"
          >0</span>
        </button>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh Danh Mục Máy Tính (Viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng) -->
    <nav class="hidden lg:block w-full bg-brand-primary text-white border-t border-brand-dark/30">
      <div class="nd-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 m-0 p-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Dịch vụ / Loại bảng hiệu -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              <span>Dịch vụ / Loại bảng hiệu</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Mega dropdown gọn đẹp -->
            <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[760px] max-w-[94vw] bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 p-5 z-50">
              <div class="grid grid-cols-3 gap-5 text-left">
                <div>
                  <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Alu</a></li>
                  </ul>
                  <a href="#cat-led" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mt-4 mb-2 hover:text-brand-accent">Bảng hiệu đèn LED & Điện tử</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn LED vẫy</a></li>
                  </ul>
                  <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mt-4 mb-2 hover:text-brand-accent">Mặt dựng & Trang trí nội ngoại thất</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                  <div class="mt-4 p-3 rounded-lg bg-brand-light border border-brand-primary/15">
                    <p class="text-[11px] font-semibold text-brand-primary mb-1">Tư vấn & Khảo sát tận nơi</p>
                    <p class="text-[11px] text-slate-600 leading-relaxed">Xưởng gia công trực tiếp tại Ngũ Hành Sơn, Đà Nẵng — Báo giá nhanh, thi công đúng tiến độ.</p>
                  </div>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown: Dự án đã làm -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              <span>Dự án đã làm</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục rút gọn trên Mobile (vuốt ngang mượt, không làm tràn trang) -->
    <div class="lg:hidden w-full bg-brand-primary text-white border-t border-brand-dark/30">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-1.5">
        <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap bg-white/10 hover:bg-white/20">Trang chủ</a>
        <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Giới thiệu</a>
        <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Dự án</a>
        <a href="#bang-gia" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ========================================================= -->
  <!-- DRAWER MENU CHO ĐIỆN THOẠI (Đầy đủ danh mục con)         -->
  <!-- ========================================================= -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 z-50 bg-slate-900/50 hidden transition-opacity"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 z-50 h-full w-[82%] max-w-[320px] bg-white shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-primary text-white">
      <span class="text-sm font-bold uppercase tracking-wide">Danh mục trang web</span>
      <button id="closeMobileDrawerBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg flex items-center justify-center hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-4 space-y-3 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block font-semibold text-slate-800 py-1.5 border-b border-slate-100">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block font-semibold text-slate-800 py-1.5 border-b border-slate-100">GIỚI THIỆU</a>

      <div class="border-b border-slate-100 pb-2">
        <a href="#dich-vu" class="mobile-nav-link block font-semibold text-brand-primary py-1.5">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
        <div class="pl-3 mt-1 space-y-1.5 text-xs text-slate-600">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1 hover:text-brand-primary">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1 hover:text-brand-primary">• Bảng hiệu hộp đèn</a>
          <a href="#cat-led" class="mobile-nav-link block py-1 hover:text-brand-primary">• Bảng hiệu đèn LED & Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1 hover:text-brand-primary">• Mặt dựng & Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <div class="border-b border-slate-100 pb-2">
        <a href="#du-an" class="mobile-nav-link block font-semibold text-brand-primary py-1.5">DỰ ÁN ĐÃ LÀM</a>
        <div class="pl-3 mt-1 space-y-1.5 text-xs text-slate-600">
          <a href="#du-an" class="mobile-nav-link block py-1 hover:text-brand-primary">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
          <a href="#du-an" class="mobile-nav-link block py-1 hover:text-brand-primary">• Hộp đèn / LED vẫy</a>
          <a href="#du-an" class="mobile-nav-link block py-1 hover:text-brand-primary">• Backdrop lễ tân / Văn phòng</a>
          <a href="#du-an" class="mobile-nav-link block py-1 hover:text-brand-primary">• Chữ nổi nghệ thuật / Neon Sign</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block font-semibold text-slate-800 py-1.5 border-b border-slate-100">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block font-semibold text-slate-800 py-1.5 border-b border-slate-100">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block font-semibold text-slate-800 py-1.5">LIÊN HỆ</a>
    </div>
    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <p class="font-bold text-brand-primary">QUẢNG CÁO NGUYỄN DŨNG</p>
      <p>Địa chỉ: Ngũ Hành Sơn, Đà Nẵng</p>
      <p>Hotline: <a href="tel:0935426416" class="font-bold text-brand-accent">0935.426.416</a></p>
    </div>
  </aside>

  <!-- ========================================================= -->
  <!-- MAIN CONTENT                                              -->
  <!-- ========================================================= -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ======================================================= -->
    <!-- BANNER SLIDER 2 ẢNH TỰ TRƯỢT 3 GIÂY                     -->
    <!-- Tỷ lệ: Desktop 1920x1000 px | Mobile 300x250 px         -->
    <!-- Chữ nổi bật, cách xa viền, nằm gọn 100% trong banner    -->
    <!-- ======================================================= -->
    <section class="nd-container pt-2 sm:pt-3 pb-4">
      <div id="heroSlider" class="nd-banner-stage rounded-xl shadow-md select-none">
        <!-- Track chứa 2 slide có kích thước bằng nhau tuyệt đối -->
        <div id="heroSliderTrack" class="flex w-full h-full transition-transform duration-700 ease-in-out">

          <!-- BANNER 1 -->
          <div class="relative w-full h-full shrink-0 overflow-hidden bg-gradient-to-br from-[#07274F] via-[#0B3B75] to-[#134E9B] flex items-center">
            <!-- Họa tiết ánh sáng nhẹ nằm hoàn toàn trong khung -->
            <div class="absolute inset-0 pointer-events-none">
              <div class="absolute -top-16 -right-16 w-56 h-56 md:w-[460px] md:h-[460px] rounded-full bg-amber-400/15 blur-3xl"></div>
              <div class="absolute -bottom-16 -left-16 w-48 h-48 md:w-[420px] md:h-[420px] rounded-full bg-red-500/15 blur-3xl"></div>
            </div>

            <!-- Vùng nội dung an toàn cách xa 4 viền banner (px-8 py-6 trên mobile, px-20 py-14 trên máy tính) -->
            <div class="relative z-10 w-full h-full flex items-center justify-between gap-3 md:gap-10 px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
              <!-- Cột chữ nổi bật -->
              <div class="w-full md:w-[58%] flex flex-col justify-center text-white">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300 mb-1.5 sm:mb-3">
                  Quảng Cáo Nguyễn Dũng • Đà Nẵng
                </p>
                <h1 class="text-[15px] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold leading-snug lg:leading-tight tracking-tight mb-2 sm:mb-4 drop-shadow">
                  THIẾT KẾ & THI CÔNG BẢNG HIỆU CHUYÊN NGHIỆP
                </h1>
                <p class="text-[11px] sm:text-sm lg:text-lg text-blue-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                  Chữ nổi Mica, Inox 304, Hộp đèn hút nổi, Đèn LED ma trận & Mặt dựng Alu. Gia công trực tiếp tại xưởng Ngũ Hành Sơn — Bền đẹp, đúng tiến độ.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#form-bao-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm lg:text-base font-bold shadow-lg transition">
                    Nhận báo giá ngay
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white text-[11px] sm:text-sm lg:text-base font-semibold backdrop-blur-sm transition">
                    Xem danh mục
                  </a>
                </div>
              </div>

              <!-- Khung hình ảnh thực tế nằm gọn bên trong banner (chỉ hiển thị từ md trở lên để mobile 300x250 không bao giờ bị thiếu chữ) -->
              <div class="hidden md:grid md:w-[40%] grid-cols-2 gap-3 lg:gap-4 items-center">
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl">
                  <img
                    src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                    alt="Chữ nổi mica vàng viền inox"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Chữ nổi Mica')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl translate-y-4">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                    alt="Chữ nổi inox vàng đồng 304"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Chữ nổi Inox 304')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl -translate-y-2">
                  <img
                    src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                    alt="Thi công tấm Alu"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Mặt dựng Alu')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl translate-y-2">
                  <img
                    src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                    alt="Đèn Neon Sign LED"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Neon Sign LED')"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="relative w-full h-full shrink-0 overflow-hidden bg-gradient-to-br from-[#7F1D1D] via-[#991B1B] to-[#0B3B75] flex items-center">
            <!-- Họa tiết ánh sáng -->
            <div class="absolute inset-0 pointer-events-none">
              <div class="absolute -top-16 -left-16 w-56 h-56 md:w-[440px] md:h-[440px] rounded-full bg-amber-300/15 blur-3xl"></div>
              <div class="absolute -bottom-16 -right-16 w-56 h-56 md:w-[460px] md:h-[460px] rounded-full bg-blue-400/20 blur-3xl"></div>
            </div>

            <!-- Vùng nội dung an toàn cách xa 4 viền banner -->
            <div class="relative z-10 w-full h-full flex items-center justify-between gap-3 md:gap-10 px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
              <!-- Cột chữ nổi bật -->
              <div class="w-full md:w-[58%] flex flex-col justify-center text-white">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-amber-300 mb-1.5 sm:mb-3">
                  Xưởng Sản Xuất Trực Tiếp • Giá Gốc
                </p>
                <h2 class="text-[15px] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold leading-snug lg:leading-tight tracking-tight mb-2 sm:mb-4 drop-shadow">
                  THI CÔNG TRỌN GÓI SPA, CAFE, SHOWROOM & CÔNG TY
                </h2>
                <p class="text-[11px] sm:text-sm lg:text-lg text-rose-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                  Ưu đãi giảm đến 15% khi đặt thi công trọn gói mặt dựng Alu, hộp đèn LED & backdrop lễ tân. Khảo sát tận nơi tại Đà Nẵng — Hotline: 0935.426.416.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-amber-400 hover:bg-amber-300 text-slate-900 text-[11px] sm:text-sm lg:text-base font-bold shadow-lg transition">
                    Xem bảng giá ưu đãi
                  </a>
                  <a href="#du-an" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white text-[11px] sm:text-sm lg:text-base font-semibold backdrop-blur-sm transition">
                    Dự án đã thi công
                  </a>
                </div>
              </div>

              <!-- Khung hình ảnh thực tế nằm gọn bên trong banner -->
              <div class="hidden md:grid md:w-[40%] grid-cols-2 gap-3 lg:gap-4 items-center">
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl">
                  <img
                    src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1yrluJrYy9eBha9EyjVqXCHSfitifufGi"
                    alt="Bảng Quảng Cáo Spa"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Bảng Hiệu Spa')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl translate-y-4">
                  <img
                    src="https://drive.google.com/thumbnail?id=1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC"
                    alt="Bảng hiệu Quán Cafe"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Bảng Hiệu Cafe')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl -translate-y-2">
                  <img
                    src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                    alt="Backdrop Quầy Lễ Tân"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Backdrop Lễ Tân')"
                  />
                </div>
                <div class="bg-white/10 p-2 rounded-xl border border-white/20 backdrop-blur-sm shadow-xl translate-y-2">
                  <img
                    src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600"
                    data-fallback="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                    alt="Quán sữa chua cô Tây"
                    class="w-full aspect-[4/3] object-cover rounded-lg"
                    onerror="handleImgError(this, 'Dự án mặt dựng')"
                  />
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng Trái / Phải gọn sát viền, không đè chữ -->
        <button
          id="bannerPrev"
          type="button"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button
          id="bannerNext"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Chấm chỉ báo slide -->
        <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" data-slide="0" aria-label="Slide 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
          <button type="button" data-slide="1" aria-label="Slide 2" class="banner-dot w-2 h-2 rounded-full bg-white/50 hover:bg-white/80 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- DANH MỤC NHANH TRÊN TRANG CHỦ (Chữ nhỏ gọn chuẩn UX)    -->
    <!-- ======================================================= -->
    <section class="nd-container pb-5">
      <div class="bg-white rounded-xl border border-slate-200 p-3 sm:p-4 shadow-sm">
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2 sm:gap-2.5">
          <a href="#cat-chu-noi" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Bảng hiệu chữ nổi
          </a>
          <a href="#cat-hop-den" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Bảng hiệu hộp đèn
          </a>
          <a href="#cat-led" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Đèn LED & Điện tử
          </a>
          <a href="#cat-mat-dung" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Mặt dựng & Nội thất
          </a>
          <a href="#cat-nganh-nghe" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Theo ngành nghề
          </a>
          <a href="#du-an" class="flex items-center justify-center text-center px-2.5 py-2 rounded-lg bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-[11px] sm:text-xs font-semibold text-slate-700 transition">
            Dự án đã làm
          </a>
        </div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- KẾT QUẢ TÌM KIẾM (Ẩn mặc định, hiện khi khách tìm)      -->
    <!-- ======================================================= -->
    <section id="searchResultSection" class="nd-container pb-6 hidden">
      <div class="bg-white rounded-xl border border-brand-primary/30 p-4 shadow-sm">
        <div class="flex items-center justify-between border-b border-slate-200 pb-2.5 mb-4">
          <h2 id="searchResultTitle" class="text-sm sm:text-base font-bold text-brand-primary uppercase">Kết quả tìm kiếm</h2>
          <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-brand-accent hover:underline">Xóa tìm kiếm</button>
        </div>
        <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- GIỚI THIỆU NGẮN GỌN CHUẨN FLATSOME                      -->
    <!-- ======================================================= -->
    <section id="gioi-thieu" class="nd-container pb-7">
      <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
          <div class="lg:col-span-7 space-y-2.5">
            <span class="text-[11px] font-bold uppercase tracking-wider text-brand-accent">Giới thiệu đơn vị</span>
            <h2 class="text-lg sm:text-2xl font-extrabold text-brand-primary leading-snug">
              Quảng Cáo Nguyễn Dũng — Đồng Hành Nâng Tầm Thương Hiệu Tại Đà Nẵng
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Với xưởng sản xuất và gia công trực tiếp đặt tại <strong>Ngũ Hành Sơn, Đà Nẵng</strong>, <strong>Quảng Cáo Nguyễn Dũng (quangcaonguyendung.com)</strong> chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục: bảng hiệu chữ nổi Mica, Inox 304, chữ Tôn sơn tĩnh điện, hộp đèn hút nổi, LED ma trận, Neon Sign nghệ thuật và ốp mặt dựng Aluminium.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">500+</p>
                <p class="text-[11px] text-slate-500">Công trình thực tế</p>
              </div>
              <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">100%</p>
                <p class="text-[11px] text-slate-500">Gia công tại xưởng</p>
              </div>
              <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">12-24 Tháng</p>
                <p class="text-[11px] text-slate-500">Bảo hành tận nơi</p>
              </div>
              <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-accent">Miễn Phí</p>
                <p class="text-[11px] text-slate-500">Khảo sát & Tư vấn</p>
              </div>
            </div>
          </div>
          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                data-fallback="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                alt="Thi công bảng hiệu Quảng cáo Nguyễn Dũng Đà Nẵng"
                class="w-full aspect-[16/10] object-cover"
                onerror="handleImgError(this, 'Quảng Cáo Nguyễn Dũng')"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- KHU VỰC DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME GRID)  -->
    <!-- Chia 2 cột trên điện thoại, 4 cột trên máy tính         -->
    <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, không thiếu chữ    -->
    <!-- % giảm giá ở góc trái bên trên                          -->
    <!-- ======================================================= -->
    <div id="dich-vu" class="nd-container space-y-7 pb-8">

      <!-- 1. BẢNG HIỆU CHỮ NỔI -->
      <section id="cat-chu-noi" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Bảng hiệu chữ nổi</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Yêu cầu báo giá &rarr;</a>
        </div>
        <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 2. BẢNG HIỆU HỘP ĐÈN -->
      <section id="cat-hop-den" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Bảng hiệu hộp đèn</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Yêu cầu báo giá &rarr;</a>
        </div>
        <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 3. BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
      <section id="cat-led" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Bảng hiệu đèn LED & Điện tử</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Yêu cầu báo giá &rarr;</a>
        </div>
        <div id="grid-led" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 4. MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
      <section id="cat-mat-dung" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Mặt dựng & Trang trí nội ngoại thất</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Yêu cầu báo giá &rarr;</a>
        </div>
        <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 5. DỊCH VỤ THEO NGÀNH NGHỀ -->
      <section id="cat-nganh-nghe" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Dịch vụ theo ngành nghề</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Yêu cầu báo giá &rarr;</a>
        </div>
        <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 6. DỰ ÁN ĐÃ LÀM -->
      <section id="du-an" class="bg-white rounded-xl border border-slate-200 p-3.5 sm:p-5 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Dự án đã làm</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary shrink-0 ml-2">Tư vấn công trình &rarr;</a>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

    </div>

    <!-- ======================================================= -->
    <!-- BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME                       -->
    <!-- ======================================================= -->
    <section id="bang-gia" class="nd-container pb-8">
      <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Bảng giá thi công tham khảo</h2>
          <span class="text-[11px] sm:text-xs text-slate-500">Đơn vị: VNĐ</span>
        </div>

        <div class="overflow-x-auto rounded-lg border border-slate-200">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="py-2.5 px-3 sm:px-4 font-semibold">Hạng mục bảng hiệu</th>
                <th class="py-2.5 px-3 sm:px-4 font-semibold">Quy cách / Chất liệu</th>
                <th class="py-2.5 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica / Viền Inox</td>
                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Mica Đài Loan 3mm, uốn nổi chân, có/không LED chiếu sáng</td>
                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">950.000đ - 1.650.000đ / m²</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Inox 304 (Vàng/Trắng)</td>
                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Inox 304 chống gỉ sét, cắt laser uốn hông sắc nét</td>
                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">2.600.000đ - 3.800.000đ / m²</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / Hút nổi Mica</td>
                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung sắt mạ kẽm, đèn LED bên trong, bạt 3M / Mica hút nổi</td>
                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">550.000đ - 1.350.000đ / bộ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Biển LED ma trận / Neon Sign</td>
                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Module LED ngoài trời chống nước, nguồn 5V/12V chính hãng</td>
                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.450.000đ - 4.500.000đ / m²</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng Alu & Vách CNC</td>
                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Alu Triều Chen / Alcorest ngoài trời 3mm, khung thép hộp</td>
                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">580.000đ - 950.000đ / m²</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="mt-3 text-[11px] sm:text-xs text-slate-500">
          * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và yêu cầu vật tư cụ thể. Liên hệ Hotline <a href="tel:0935426416" class="font-bold text-brand-primary">0935.426.416</a> để được khảo sát và báo giá chính xác nhất.
        </p>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- DANH MỤC CÁC BÀI VIẾT TRANG CHỦ / TIN TỨC               -->
    <!-- ======================================================= -->
    <section id="tin-tuc" class="nd-container pb-8">
      <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Tin tức & Kinh nghiệm làm bảng hiệu</h2>
          <div class="hidden sm:flex items-center gap-1.5">
            <button type="button" data-news-cat="all" class="news-filter-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand-primary text-white">Tất cả</button>
            <button type="button" data-news-cat="Kinh nghiệm" class="news-filter-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200">Kinh nghiệm</button>
            <button type="button" data-news-cat="Xu hướng" class="news-filter-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200">Xu hướng</button>
            <button type="button" data-news-cat="Báo giá" class="news-filter-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200">Báo giá</button>
          </div>
        </div>
        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- FORM YÊU CẦU & BÁO GIÁ + FANPAGE + GOOGLE MAPS TRANG CHỦ -->
    <!-- ======================================================= -->
    <section id="lien-he" class="nd-container pb-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

        <!-- CỘT TRÁI: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
        <div id="form-bao-gia" class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flatsome-section-title">
              <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Form yêu cầu & Báo giá</h2>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 mb-4">
              Để lại thông tin bên dưới, kỹ thuật viên <strong>Quảng Cáo Nguyễn Dũng</strong> sẽ gọi lại tư vấn mẫu và gửi báo giá chi tiết trong 15 phút.
            </p>

            <form id="quoteForm" class="space-y-3">
              <div>
                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn..." class="w-full h-10 px-3 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand-primary" />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0935.xxx.xxx" class="w-full h-10 px-3 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand-primary" />
                </div>
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu cần làm</label>
                  <select id="qService" class="w-full h-10 px-3 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand-primary">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Alu)</option>
                    <option value="Bảng hiệu hộp đèn / Hút nổi / LED vẫy">Bảng hiệu hộp đèn / Hút nổi / LED vẫy</option>
                    <option value="Biển LED ma trận / Neon Sign / Màn hình LED">Biển LED ma trận / Neon Sign</option>
                    <option value="Ốp mặt dựng Alu / Vách CNC / Tranh 3D">Ốp mặt dựng Alu / Vách CNC</option>
                    <option value="Trọn gói Spa / Cafe / Shop / Công ty">Trọn gói Spa / Cafe / Shop / Công ty</option>
                  </select>
                </div>
              </div>
              <div>
                <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến & Địa chỉ thi công</label>
                <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m tại Ngũ Hành Sơn, Đà Nẵng" class="w-full h-10 px-3 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand-primary" />
              </div>
              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Mô tả ý tưởng, màu sắc hoặc yêu cầu khảo sát tận nơi..." class="w-full p-3 text-sm bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand-primary"></textarea>
              </div>
              <button type="submit" class="w-full h-11 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-sm font-bold uppercase tracking-wide shadow transition">
                Gửi yêu cầu báo giá miễn phí
              </button>
            </form>

            <!-- Thông báo gửi thành công ngay trong trang -->
            <div id="quoteSuccessBox" class="hidden mt-3 p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium">
              Cảm ơn bạn đã gửi yêu cầu! Quảng Cáo Nguyễn Dũng đã tiếp nhận thông tin và sẽ liên hệ qua số điện thoại của bạn trong thời gian sớm nhất.
            </div>
          </div>
        </div>

        <!-- CỘT GIỮA: GOOGLE MAPS NGŨ HÀNH SƠN, ĐÀ NẴNG TRÊN TRANG CHỦ -->
        <div class="lg:col-span-4 bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Bản đồ chỉ đường</h2>
          </div>
          <p class="text-xs text-slate-600 mb-3">
            <strong>Địa chỉ xưởng:</strong> Ngũ Hành Sơn, Thành phố Đà Nẵng • <strong>SĐT:</strong> 0935.426.416
          </p>
          <div class="flex-1 min-h-[270px] w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <iframe
              title="Bản đồ Quảng Cáo Nguyễn Dũng - Ngũ Hành Sơn, Đà Nẵng"
              src="https://maps.google.com/maps?q=Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=13&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full min-h-[270px] border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
          <a
            href="https://www.google.com/maps/search/?api=1&query=Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-3 inline-flex items-center justify-center gap-1.5 w-full py-2 rounded-lg bg-slate-100 hover:bg-brand-light text-brand-primary text-xs font-semibold transition"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            Mở chỉ đường trên Google Maps
          </a>
        </div>

        <!-- CỘT PHẢI: FANPAGE FACEBOOK TRÊN TRANG CHỦ -->
        <div class="lg:col-span-3 bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">Fanpage Facebook</h2>
          </div>

          <!-- Giao diện hộp Fanpage Facebook trực quan, luôn hiển thị đẹp ngay cả khi chặn cookie bên thứ 3 -->
          <div class="flex-1 flex flex-col rounded-lg overflow-hidden border border-slate-200 bg-white">
            <!-- Cover Fanpage -->
            <div class="relative h-32 w-full bg-brand-primary overflow-hidden">
              <img
                src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w600"
                data-fallback="https://lh3.googleusercontent.com/d/1yrluJrYy9eBha9EyjVqXCHSfitifufGi"
                alt="Ảnh bìa Fanpage Quảng Cáo Nguyễn Dũng"
                class="w-full h-full object-cover opacity-75"
                onerror="handleImgError(this, 'Fanpage Nguyễn Dũng')"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
              <div class="absolute top-2.5 left-2.5 right-2.5 flex items-center gap-2.5">
                <img
                  src="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w200"
                  data-fallback="https://lh3.googleusercontent.com/d/1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui"
                  alt="Avatar Fanpage"
                  class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                  onerror="handleImgError(this, 'ND')"
                />
                <div class="min-w-0 text-white">
                  <p class="text-xs font-bold leading-tight truncate">Quảng Cáo Nguyễn Dũng</p>
                  <p class="text-[11px] text-slate-200 truncate">Ngũ Hành Sơn • Đà Nẵng</p>
                  <p class="text-[10px] text-blue-200 mt-0.5">2.8K lượt thích • 3.1K theo dõi</p>
                </div>
              </div>
              <div class="absolute bottom-2 left-2.5 right-2.5 flex items-center justify-between gap-2">
                <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 px-2.5 py-1 rounded bg-white text-slate-800 text-[11px] font-bold hover:bg-slate-100 shadow">
                  <svg class="w-3.5 h-3.5 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24"><path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/></svg>
                  Thích Trang
                </a>
                <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 px-2.5 py-1 rounded bg-[#1877F2] text-white text-[11px] font-bold hover:bg-blue-700 shadow">
                  Nhắn tin
                </a>
              </div>
            </div>

            <!-- Bài đăng mới trên Fanpage -->
            <div class="p-3 space-y-2.5 flex-1 bg-slate-50 text-xs text-slate-600">
              <div class="bg-white p-2.5 rounded-lg border border-slate-200 space-y-1.5">
                <div class="flex items-center justify-between">
                  <span class="font-bold text-slate-800 text-[11px]">Quảng Cáo Nguyễn Dũng</span>
                  <span class="text-[10px] text-slate-400">Vừa cập nhật</span>
                </div>
                <p class="text-[11px] leading-relaxed">
                  Hoàn thiện thi công bảng hiệu chữ nổi Inox vàng đồng 304 và mặt dựng Alu tại Ngũ Hành Sơn, Đà Nẵng. Nhận khảo sát & thiết kế mẫu miễn phí!
                </p>
                <div class="grid grid-cols-2 gap-1.5 pt-1">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w300"
                    data-fallback="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                    alt="Công trình chữ nổi inox"
                    class="w-full aspect-square object-cover rounded"
                    onerror="handleImgError(this, 'Inox 304')"
                  />
                  <img
                    src="https://drive.google.com/thumbnail?id=1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb&sz=w300"
                    data-fallback="https://lh3.googleusercontent.com/d/1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb"
                    alt="Công trình hộp đèn"
                    class="w-full aspect-square object-cover rounded"
                    onerror="handleImgError(this, 'Hộp đèn LED')"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- ========================================================= -->
  <!-- FOOTER CHUẨN FLATSOME                                     -->
  <!-- ========================================================= -->
  <footer class="w-full bg-brand-dark text-slate-200 border-t-4 border-brand-accent">
    <div class="nd-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5 bg-white/95 p-2 rounded-lg w-fit">
            <img
              src="https://drive.google.com/thumbnail?id=1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1o5sd1ASgUbtqWuEyOW-7IzJViRWx-Hui"
              alt="Logo Quảng Cáo Nguyễn Dũng"
              class="h-8 w-auto object-contain"
              onerror="handleImgError(this, 'NGUYỄN DŨNG')"
            />
          </div>
          <p class="font-bold text-white uppercase">QUẢNG CÁO NGUYỄN DŨNG</p>
          <p class="text-slate-300 leading-relaxed text-xs">
            Chuyên thiết kế, gia công và thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox, hộp đèn, đèn LED ma trận, mặt dựng Alu chuyên nghiệp tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Thông tin liên hệ -->
        <div class="space-y-2">
          <h3 class="text-xs sm:text-sm font-bold uppercase text-white border-b border-white/15 pb-1.5 mb-2">Thông tin liên hệ</h3>
          <p class="text-xs text-slate-300"><strong>Website:</strong> quangcaonguyendung.com</p>
          <p class="text-xs text-slate-300"><strong>Địa chỉ:</strong> Ngũ Hành Sơn, Đà Nẵng</p>
          <p class="text-xs text-slate-300"><strong>Hotline / Zalo:</strong> <a href="tel:0935426416" class="text-amber-300 font-bold hover:underline">0935.426.416</a></p>
          <p class="text-xs text-slate-300"><strong>Giờ làm việc:</strong> 07:30 - 20:00 (Thứ 2 - Chủ Nhật)</p>
        </div>

        <!-- Cột 3: Danh mục dịch vụ -->
        <div class="space-y-2">
          <h3 class="text-xs sm:text-sm font-bold uppercase text-white border-b border-white/15 pb-1.5 mb-2">Dịch vụ chính</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#cat-chu-noi" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica / Inox / Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex / Hút nổi</a></li>
            <li><a href="#cat-led" class="hover:text-amber-300 transition">Bảng hiệu đèn LED & Điện tử</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-300 transition">Ốp mặt dựng Alu & Vách ngăn CNC</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-300 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div class="space-y-2">
          <h3 class="text-xs sm:text-sm font-bold uppercase text-white border-b border-white/15 pb-1.5 mb-2">Hỗ trợ khách hàng</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thi công bảng hiệu</a></li>
            <li><a href="#du-an" class="hover:text-amber-300 transition">Dự án đã thực hiện</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức & Kinh nghiệm</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Yêu cầu khảo sát & báo giá</a></li>
          </ul>
        </div>
      </div>
    </div>
    <div class="w-full bg-[#051B38] py-3 text-center text-[11px] sm:text-xs text-slate-400 px-3">
      © 2026 <strong>quangcaonguyendung.com</strong> — Quảng Cáo Nguyễn Dũng, Ngũ Hành Sơn, Đà Nẵng. Hotline: 0935.426.416.
    </div>
  </footer>

  <!-- ========================================================= -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE         -->
  <!-- Tương thích hoàn hảo trên máy tính & điện thoại           -->
  <!-- ========================================================= -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0935426416"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Nhắn tin Zalo Quảng Cáo Nguyễn Dũng"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white px-3 py-2 sm:px-3.5 sm:py-2.5 rounded-full shadow-lg transition-all"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Quảng Cáo Nguyễn Dũng"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1360C4] text-white px-3 py-2 sm:px-3.5 sm:py-2.5 rounded-full shadow-lg transition-all"
    >
      <svg class="w-6 h-6 shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
      </svg>
      <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0935426416"
      aria-label="Gọi Hotline 0935.426.416"
      class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white px-3 py-2 sm:px-4 sm:py-2.5 rounded-full shadow-xl transition-all"
    >
      <svg class="w-5 h-5 sm:w-5 sm:h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="text-xs sm:text-sm font-extrabold tracking-tight pr-0.5">0935.426.416</span>
    </a>
  </div>

  <!-- ========================================================= -->
  <!-- MODAL XEM NHANH SẢN PHẨM (FLATSOME QUICK VIEW)            -->
  <!-- ========================================================= -->
  <div id="productModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-3 sm:p-4">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl border border-slate-200 max-h-[90vh] flex flex-col">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-50">
        <h3 id="pmCategory" class="text-xs font-bold uppercase text-brand-primary">Chi tiết sản phẩm</h3>
        <button id="closeProductModal" type="button" class="w-8 h-8 rounded-lg hover:bg-slate-200 flex items-center justify-center text-slate-600">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-4 sm:p-5 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
        <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
          <span id="pmBadge" class="absolute top-2 left-2 z-10 px-2 py-0.5 rounded-full bg-brand-accent text-white text-xs font-bold"></span>
          <img id="pmImg" src="" alt="" class="w-full aspect-square object-cover" />
        </div>
        <div class="space-y-3">
          <h4 id="pmTitle" class="text-base sm:text-lg font-bold text-slate-800 leading-snug"></h4>
          <p id="pmSub" class="text-xs text-slate-500 font-medium"></p>
          <div class="flex items-baseline gap-2.5 pt-1">
            <span id="pmSalePrice" class="text-lg font-extrabold text-brand-accent"></span>
            <span id="pmOldPrice" class="text-xs text-slate-400 line-through"></span>
          </div>
          <p id="pmDesc" class="text-xs sm:text-sm text-slate-600 leading-relaxed"></p>
          <div class="pt-2 flex flex-col gap-2">
            <button id="pmAddToCartBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase transition">
              Thêm vào giỏ dự toán
            </button>
            <a href="tel:0935426416" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-center text-xs sm:text-sm font-bold uppercase transition">
              Gọi tư vấn: 0935.426.416
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODAL ĐỌC BÀI VIẾT TIN TỨC                                -->
  <!-- ========================================================= -->
  <div id="newsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-3 sm:p-4">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl border border-slate-200 max-h-[88vh] flex flex-col">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-50">
        <span id="nmCategory" class="text-xs font-bold uppercase text-brand-primary">Tin tức</span>
        <button id="closeNewsModal" type="button" class="w-8 h-8 rounded-lg hover:bg-slate-200 flex items-center justify-center text-slate-600">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-4 sm:p-6 overflow-y-auto space-y-3">
        <h3 id="nmTitle" class="text-base sm:text-xl font-bold text-slate-900 leading-snug"></h3>
        <p id="nmDate" class="text-xs text-slate-400"></p>
        <img id="nmImg" src="" alt="" class="w-full aspect-[16/9] object-cover rounded-lg border border-slate-200" />
        <div id="nmBody" class="text-xs sm:text-sm text-slate-700 leading-relaxed space-y-2.5 pt-1"></div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- DRAWER GIỎ HÀNG DỰ TOÁN (CHUẨN FLATSOME)                  -->
  <!-- ========================================================= -->
  <div id="cartOverlay" class="fixed inset-0 z-50 bg-slate-900/50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 z-50 h-full w-[88%] max-w-[380px] bg-white shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-primary text-white">
      <span class="text-sm font-bold uppercase">Giỏ hàng / Dự toán bảng hiệu</span>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3 text-xs sm:text-sm"></div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span>Tạm tính:</span>
        <span id="cartTotalPrice" class="text-brand-accent text-base">0₫</span>
      </div>
      <button id="checkoutQuoteBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold uppercase transition">
        Gửi yêu cầu báo giá giỏ hàng
      </button>
    </div>
  </aside>

  <!-- Toast thông báo nhỏ gọn (thay thế hoàn toàn alert) -->
  <div id="toastBox" class="fixed top-20 right-4 z-50 hidden max-w-xs bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-lg shadow-xl border border-white/10"></div>

  <!-- ========================================================= -->
  <!-- JAVASCRIPT XỬ LÝ DỮ LIỆU, SLIDER, GIỎ HÀNG & TƯƠNG TÁC   -->
  <!-- ========================================================= -->
  <script>
    /**
     * Hàm xử lý lỗi tải ảnh thông minh cho Google Drive:
     * Bước 1: Chuyển sang link lh3.googleusercontent.com/d/ID
     * Bước 2: Nếu vẫn lỗi, hiển thị ảnh placeholder đẹp mang tên sản phẩm
     */
    function handleImgError(imgEl, label) {
      try {
        const step = Number(imgEl.dataset.errStep || 0);
        if (step === 0 && imgEl.dataset.fallback) {
          imgEl.dataset.errStep = '1';
          imgEl.src = imgEl.dataset.fallback;
          return;
        }
        imgEl.onerror = null;
        const safeText = encodeURIComponent(label || 'Quảng Cáo Nguyễn Dũng');
        imgEl.src = `https://placehold.co/600x480/0B3B75/FFFFFF?text=${safeText}`;
      } catch (e) {
        imgEl.onerror = null;
      }
    }

    /** Tạo URL ảnh Google Drive chuẩn độ nét cao */
    function gdriveUrl(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
    }
    function gdriveFallback(id) {
      return `https://lh3.googleusercontent.com/d/${id}`;
    }

    /** Định dạng tiền tệ VNĐ kiểu Flatsome */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * DANH SÁCH ĐẦY ĐỦ SẢN PHẨM & DỰ ÁN THEO ĐÚNG YÊU CẦU NGƯỜI DÙNG
     */
    const PRODUCTS = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'cn-1',
        group: 'chu-noi',
        categoryLabel: 'Bảng hiệu chữ nổi',
        subType: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 1450000,
        salePrice: 1250000,
        discount: 14,
        unit: '/ m²',
        desc: 'Mặt chữ Mica Đài Loan màu vàng nổi bật kết hợp viền Inox vàng gương 304 uốn nổi sắc nét, tích hợp đèn LED hắt sáng mặt cực sang trọng cho cửa hàng và showroom.'
      },
      {
        id: 'cn-2',
        group: 'chu-noi',
        categoryLabel: 'Bảng hiệu chữ nổi',
        subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3200000,
        salePrice: 2850000,
        discount: 11,
        unit: '/ m²',
        desc: 'Gia công từ Inox 304 vàng đồng cao cấp, chống oxy hóa tuyệt đối ngoài trời tại khí hậu biển Đà Nẵng. Độ bóng gương sang trọng, bền màu theo năm tháng.'
      },
      {
        id: 'cn-3',
        group: 'chu-noi',
        categoryLabel: 'Bảng hiệu chữ nổi',
        subType: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 1800000,
        salePrice: 1550000,
        discount: 14,
        unit: '/ m²',
        desc: 'Chữ nổi tôn mạ kẽm cắt CNC và phủ sơn tĩnh điện bền màu, chuyên dùng cho bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng và trung tâm thương mại.'
      },
      {
        id: 'cn-4',
        group: 'chu-noi',
        categoryLabel: 'Bảng hiệu chữ nổi',
        subType: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1150000,
        salePrice: 980000,
        discount: 15,
        unit: '/ m²',
        desc: 'Chữ nổi Aluminium nhẹ, cứng cáp, chịu nắng mưa tốt và tối ưu chi phí thi công. Dễ dàng kết hợp gắn LED hoặc lắp trực tiếp lên nền mặt dựng Alu.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'hd-1',
        group: 'hop-den',
        categoryLabel: 'Bảng hiệu hộp đèn',
        subType: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 750000,
        salePrice: 650000,
        discount: 13,
        unit: '/ m²',
        desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex / bạt 3M xuyên sáng sắc nét, chiếu sáng đều ban đêm, chi phí tiết kiệm và thi công nhanh chóng.'
      },
      {
        id: 'hd-2',
        group: 'hop-den',
        categoryLabel: 'Bảng hiệu hộp đèn',
        subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1350000,
        salePrice: 1150000,
        discount: 15,
        unit: '/ bộ',
        desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cmx60cm, viền khung nhôm định hình sơn tĩnh điện, in UV sắc nét kèm đèn LED siêu sáng tiết kiệm điện.'
      },
      {
        id: 'hd-3',
        group: 'hop-den',
        categoryLabel: 'Bảng hiệu hộp đèn',
        subType: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1200000,
        salePrice: 1050000,
        discount: 13,
        unit: '/ bộ',
        desc: 'Hộp đèn siêu mỏng (tranh điện) dày chỉ 1.5 - 2cm, ánh sáng LED dẫn sáng mịn màng, dễ dàng thay thế nội dung menu, poster cho quán cafe, spa và trung tâm.'
      },
      {
        id: 'hd-4',
        group: 'hop-den',
        categoryLabel: 'Bảng hiệu hộp đèn',
        subType: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1600000,
        salePrice: 1380000,
        discount: 14,
        unit: '/ bộ',
        desc: 'Hộp đèn LED vẫy 2 mặt thu hút người đi đường từ xa cả ngày lẫn đêm, hiệu ứng nhấp nháy nổi bật, chống nước chuẩn ngoài trời.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'led-1',
        group: 'led',
        categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
        subType: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 2200000,
        salePrice: 1950000,
        discount: 11,
        unit: '/ m²',
        desc: 'Biển LED ma trận chạy chữ đa màu (P10 ngoài trời), thay đổi nội dung quảng cáo và chương trình khuyến mãi linh hoạt ngay trên điện thoại Wi-Fi.'
      },
      {
        id: 'led-2',
        group: 'led',
        categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
        subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1500000,
        salePrice: 1290000,
        discount: 14,
        unit: '/ bộ',
        desc: 'Uốn chữ nghệ thuật và logo bằng dây LED Neon Silicon dẻo 12V an toàn, không tỏa nhiệt, ánh sáng rực rỡ tạo góc check-in ấn tượng cho quán cafe, bar, studio.'
      },
      {
        id: 'led-3',
        group: 'led',
        categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
        subType: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 12500000,
        salePrice: 10900000,
        discount: 13,
        unit: '/ m²',
        desc: 'Màn hình LED trình chiếu hình ảnh và video sắc nét chuẩn HD ngoài trời & trong nhà (P3, P4, P5), độ sáng cao, vận hành ổn định 24/7.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'md-1',
        group: 'mat-dung',
        categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
        subType: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm ALu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 720000,
        salePrice: 620000,
        discount: 14,
        unit: '/ m²',
        desc: 'Ốp mặt dựng tấm Alu ngoài trời phẳng đẹp, đường ron sắc nét, kết cấu khung thép hộp chống gỉ chắc chắn giúp mặt tiền công trình hiện đại và bền vững.'
      },
      {
        id: 'md-2',
        group: 'mat-dung',
        categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
        subType: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1300000,
        salePrice: 1120000,
        discount: 14,
        unit: '/ m²',
        desc: 'Cắt khắc CNC họa tiết nghệ thuật sắc sảo trên tấm Pima, MDF, Alu hoặc Mica. Giải pháp phân chia không gian tinh tế cho văn phòng, spa và nhà ở.'
      },
      {
        id: 'md-3',
        group: 'mat-dung',
        categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
        subType: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 450000,
        salePrice: 380000,
        discount: 16,
        unit: '/ m²',
        desc: 'In UV tranh dán tường 3D khổ lớn sắc nét, màu sắc sống động, thi công trọn gói decal mờ dán kính văn phòng và tranh trang trí showroom.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'nn-1',
        group: 'nganh-nghe',
        categoryLabel: 'Dịch vụ theo ngành nghề',
        subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 5500000,
        salePrice: 4800000,
        discount: 13,
        unit: '/ gói',
        desc: 'Thiết kế và thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện phong cách sang trọng với nền Alu kết hợp chữ nổi Inox vàng gương & ánh sáng hắt chân đẳng cấp.'
      },
      {
        id: 'nn-2',
        group: 'nganh-nghe',
        categoryLabel: 'Dịch vụ theo ngành nghề',
        subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 4600000,
        salePrice: 3950000,
        discount: 14,
        unit: '/ gói',
        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng ấn tượng, tối ưu nhận diện cả ban ngày và buổi tối với hộp đèn hút nổi, chữ nổi có đèn và Neon Sign.'
      },
      {
        id: 'nn-3',
        group: 'nganh-nghe',
        categoryLabel: 'Dịch vụ theo ngành nghề',
        subType: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 5200000,
        salePrice: 4500000,
        discount: 13,
        unit: '/ gói',
        desc: 'Mẫu bảng hiệu Shop thời trang, Showroom hiện đại, làm nổi bật phong cách thương hiệu, kết hợp đèn rọi và chữ nổi sắc nét giúp thu hút khách hàng ghé thăm.'
      },
      {
        id: 'nn-4',
        group: 'nganh-nghe',
        categoryLabel: 'Dịch vụ theo ngành nghề',
        subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 3800000,
        salePrice: 3300000,
        discount: 13,
        unit: '/ gói',
        desc: 'Thi công bảng hiệu công ty, biển chức danh, biển tên công ty Inox ăn mòn và bảng hiệu nhà xưởng chuẩn quy chuẩn nhận diện doanh nghiệp.'
      },

      // 6. Dự án đã làm
      {
        id: 'da-1',
        group: 'du-an',
        categoryLabel: 'Dự án đã làm',
        subType: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        oldPrice: 6800000,
        salePrice: 5900000,
        discount: 13,
        unit: '/ dự án',
        desc: 'Dự án hoàn thiện trọn gói bảng hiệu mặt tiền và ốp mặt dựng Alu nổi bật cho Quán sữa chua cô Tây — thi công nhanh gọn, thẩm mỹ cao.'
      },
      {
        id: 'da-2',
        group: 'du-an',
        categoryLabel: 'Dự án đã làm',
        subType: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        oldPrice: 7500000,
        salePrice: 6600000,
        discount: 12,
        unit: '/ dự án',
        desc: 'Công trình hộp đèn và LED vẫy sắc nét đạt tiêu chuẩn nhận diện thương hiệu quốc tế cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        group: 'du-an',
        categoryLabel: 'Dự án đã làm',
        subType: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        oldPrice: 5400000,
        salePrice: 4750000,
        discount: 12,
        unit: '/ dự án',
        desc: 'Thi công vách Backdrop quầy lễ tân kết hợp bộ chữ logo nổi sáng đèn tinh tế, tạo dấu ấn chuyên nghiệp ngay từ khu vực đón tiếp khách hàng.'
      },
      {
        id: 'da-4',
        group: 'du-an',
        categoryLabel: 'Dự án đã làm',
        subType: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        oldPrice: 4200000,
        salePrice: 3650000,
        discount: 13,
        unit: '/ dự án',
        desc: 'Gia công bộ chữ nổi nghệ thuật và đèn trang trí thẩm mỹ, đường cắt sắc sảo, ánh sáng hài hòa nâng tầm không gian thương hiệu.'
      }
    ];

    /**
     * DỮ LIỆU DANH MỤC CÁC BÀI VIẾT TRÊN TRANG CHỦ
     */
    const NEWS_POSTS = [
      {
        id: 'news-1',
        category: 'Kinh nghiệm',
        date: '18/12/2026',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho bảng hiệu ngoài trời tại Đà Nẵng?',
        excerpt: 'So sánh độ bền, khả năng chống muối biển và chi phí giữa chữ nổi Mica viền Inox và chữ Inox 304 nguyên khối.',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        body: [
          'Tại khu vực ven biển như Ngũ Hành Sơn, Sơn Trà hay trung tâm Đà Nẵng, điều kiện thời tiết nắng gió và hơi muối đòi hỏi vật liệu làm bảng hiệu phải có độ bền cao.',
          'Chữ nổi Inox 304 (vàng gương, vàng đồng, trắng xước) nổi bật với khả năng chống gỉ sét vượt trội, mang lại vẻ đẹp sang trọng cho Spa, Khách sạn và Showroom.',
          'Trong khi đó, chữ nổi Mica mặt vàng viền Inox hoặc Mica sáng mặt lại đa dạng màu sắc hơn, phát sáng cực nổi bật vào ban đêm và có mức chi phí tối ưu cho Quán Cafe, Shop thời trang.'
        ]
      },
      {
        id: 'news-2',
        category: 'Xu hướng',
        date: '12/12/2026',
        title: 'Top 5 mẫu hộp đèn hút nổi & LED vẫy giúp quán Cafe tăng lượng khách buổi tối',
        excerpt: 'Khám phá những kiểu dáng hộp đèn mica hút nổi chữ nhật 40x60cm, tròn và đèn LED vẫy thu hút ánh nhìn từ xa.',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        body: [
          'Đối với các cửa hàng nằm trong tuyến phố đông đúc, biển vẫy vuông góc với mặt tiền đóng vai trò quyết định để người đi đường nhận ra thương hiệu từ khoảng cách 50-100m.',
          'Hộp đèn hút nổi Mica 40cmx60cm với ánh sáng đều 2 mặt kết hợp khung nhôm gọn gàng đang là lựa chọn hàng đầu nhờ tính thẩm mỹ cao và độ bền lâu dài.',
          'Quảng Cáo Nguyễn Dũng nhận thiết kế file in UV và gia công lấy nhanh theo đúng bộ nhận diện của từng quán.'
        ]
      },
      {
        id: 'news-3',
        category: 'Báo giá',
        date: '05/12/2026',
        title: 'Kinh nghiệm dự trù chi phí ốp mặt dựng Alu và làm bảng hiệu trọn gói không phát sinh',
        excerpt: 'Hướng dẫn cách đo đạc sơ bộ diện tích mặt tiền, chọn độ dày tấm Alu phù hợp và quy trình báo giá minh bạch.',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        body: [
          'Để tối ưu ngân sách làm bảng hiệu mặt tiền, chủ đầu tư nên phân biệt rõ tấm Alu trong nhà (PE) và Alu ngoài trời (PVDF) có lớp nhôm dày từ 0.21mm trở lên.',
          'Ngoài phần nền mặt dựng, việc bố trí mật độ chữ nổi và hệ thống nguồn LED chống nước chất lượng sẽ giúp bảng hiệu vận hành ổn định, hạn chế chi phí bảo trì về sau.',
          'Liên hệ Quảng Cáo Nguyễn Dũng qua Hotline 0935.426.416 để được khảo sát tận nơi và nhận báo giá trọn gói rõ ràng từng hạng mục.'
        ]
      },
      {
        id: 'news-4',
        category: 'Kinh nghiệm',
        date: '28/11/2026',
        title: 'Thiết kế Backdrop quầy lễ tân văn phòng chuyên nghiệp tạo ấn tượng với đối tác',
        excerpt: 'Cách kết hợp vách ốp hiện đại, vách CNC và bộ chữ logo nổi hắt sáng chân cho khu vực lễ tân doanh nghiệp.',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        body: [
          'Khu vực quầy lễ tân chính là bộ mặt đầu tiên khách hàng và đối tác nhìn thấy khi bước vào văn phòng công ty.',
          'Một Backdrop lễ tân đẹp cần cân đối tỷ lệ logo, lựa chọn tông màu đồng bộ với nội thất và sử dụng ánh sáng đèn LED hắt chân dịu mắt để tạo chiều sâu.',
          'Chúng tôi nhận thiết kế phối cảnh 2D/3D trực quan trước khi gia công lắp đặt hoàn thiện tại công trình.'
        ]
      }
    ];

    /**
     * TẠO THẺ SẢN PHẨM CHUẨN THEME FLATSOME
     * - % giảm giá ở góc trái bên trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ không bị cắt chữ hay tràn viền
     * - Giá gốc gạch ngang + giá khuyến mãi nổi bật
     */
    function createProductCardHTML(item) {
      return `
        <article class="group bg-white rounded-lg border border-slate-200/90 hover:border-brand-primary/40 hover:shadow-md transition flex flex-col overflow-hidden h-full">
          <!-- Khung ảnh tỷ lệ vuông gọn gàng + badge % giảm giá góc trái bên trên -->
          <div class="relative w-full aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-accent text-white text-[11px] sm:text-xs font-extrabold shadow">
              -${item.discount}%
            </span>
            <img
              src="${gdriveUrl(item.driveId)}"
              data-fallback="${gdriveFallback(item.driveId)}"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
            />
          </div>

          <!-- Nội dung thẻ sản phẩm chuẩn Flatsome -->
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] text-slate-400 uppercase tracking-tight leading-snug break-words mb-1">
                ${item.subType}
              </p>
              <h3
                onclick="openProductModal('${item.id}')"
                class="text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug break-words whitespace-normal cursor-pointer mb-2"
              >
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 border-t border-slate-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-[14px] font-bold text-brand-accent">${formatVND(item.salePrice)}</span>
                <span class="text-[10px] text-slate-400">${item.unit}</span>
              </div>
              <button
                type="button"
                onclick="addToCart('${item.id}')"
                class="w-full py-1.5 px-2 rounded bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white text-[11px] sm:text-xs font-semibold transition"
              >
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /** Render toàn bộ các nhóm sản phẩm & dự án lên trang chủ */
    function renderAllProductSections() {
      const groupMap = {
        'chu-noi': 'grid-chu-noi',
        'hop-den': 'grid-hop-den',
        'led': 'grid-led',
        'mat-dung': 'grid-mat-dung',
        'nganh-nghe': 'grid-nganh-nghe',
        'du-an': 'grid-du-an'
      };

      Object.keys(groupMap).forEach(groupKey => {
        const container = document.getElementById(groupMap[groupKey]);
        if (!container) return;
        const items = PRODUCTS.filter(p => p.group === groupKey);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });
    }

    /** Render danh mục bài viết trang chủ */
    function renderNews(category = 'all') {
      const grid = document.getElementById('newsGrid');
      if (!grid) return;
      const list = category === 'all' ? NEWS_POSTS : NEWS_POSTS.filter(n => n.category === category);
      grid.innerHTML = list.map(post => `
        <article
          onclick="openNewsModal('${post.id}')"
          class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/40 hover:shadow-md overflow-hidden cursor-pointer flex flex-col transition"
        >
          <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${gdriveUrl(post.driveId)}"
              data-fallback="${gdriveFallback(post.driveId)}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              onerror="handleImgError(this, 'Tin Tức')"
            />
          </div>
          <div class="p-3 flex-1 flex flex-col justify-between space-y-2">
            <div>
              <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1">
                <span class="font-semibold text-brand-primary">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">${post.excerpt}</p>
            </div>
            <span class="text-xs font-semibold text-brand-primary inline-block pt-1">Đọc tiếp &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    // =========================================================
    // BANNER SLIDER TỰ TRƯỢT 3 GIÂY (3000ms) + HỖ TRỢ VUỐT
    // =========================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let bannerTimer = null;

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      const track = document.getElementById('heroSliderTrack');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2', 'bg-white/50');
          dot.classList.add('w-6', 'bg-white');
        } else {
          dot.classList.remove('w-6', 'bg-white');
          dot.classList.add('w-2', 'bg-white/50');
        }
      });
    }

    function startBannerAutoSlide() {
      stopBannerAutoSlide();
      bannerTimer = setInterval(() => {
        goToSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopBannerAutoSlide() {
      if (bannerTimer) {
        clearInterval(bannerTimer);
        bannerTimer = null;
      }
    }

    function initBannerSlider() {
      const slider = document.getElementById('heroSlider');
      const prevBtn = document.getElementById('bannerPrev');
      const nextBtn = document.getElementById('bannerNext');

      if (prevBtn) {
        prevBtn.addEventListener('click', () => {
          goToSlide(currentSlide - 1);
          startBannerAutoSlide();
        });
      }
      if (nextBtn) {
        nextBtn.addEventListener('click', () => {
          goToSlide(currentSlide + 1);
          startBannerAutoSlide();
        });
      }
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToSlide(Number(dot.dataset.slide));
          startBannerAutoSlide();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên điện thoại
      let touchStartX = 0;
      if (slider) {
        slider.addEventListener('mouseenter', stopBannerAutoSlide);
        slider.addEventListener('mouseleave', startBannerAutoSlide);
        slider.addEventListener('touchstart', (e) => {
          touchStartX = e.changedTouches[0].clientX;
          stopBannerAutoSlide();
        }, { passive: true });
        slider.addEventListener('touchend', (e) => {
          const diff = e.changedTouches[0].clientX - touchStartX;
          if (Math.abs(diff) > 40) {
            goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
          }
          startBannerAutoSlide();
        }, { passive: true });
      }

      goToSlide(0);
      startBannerAutoSlide();
    }

    // =========================================================
    // GIỎ HÀNG DỰ TOÁN & THÔNG BÁO TOAST
    // =========================================================
    let cart = [];
    let toastTimer = null;

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ dự toán`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(c => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      if (badge) badge.textContent = totalCount;
      if (totalEl) totalEl.textContent = formatVND(totalMoney);

      if (!list) return;
      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 text-slate-400 space-y-2">
            <p class="font-medium text-slate-500">Giỏ hàng dự toán đang trống.</p>
            <p class="text-xs">Hãy chọn mẫu bảng hiệu bạn quan tâm để ước tính chi phí nhanh.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white items-center">
          <img
            src="${gdriveUrl(item.driveId)}"
            data-fallback="${gdriveFallback(item.driveId)}"
            alt="${item.name}"
            class="w-14 h-14 rounded object-cover shrink-0 border border-slate-100"
            onerror="handleImgError(this, 'SP')"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.salePrice)} <span class="font-normal text-slate-400">${item.unit}</span></p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 flex items-center justify-center font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-bold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 flex items-center justify-center font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }
    function closeCart() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    // =========================================================
    // MODAL XEM NHANH SẢN PHẨM & ĐỌC TIN TỨC
    // =========================================================
    let currentModalProductId = null;

    function openProductModal(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      currentModalProductId = p.id;
      document.getElementById('pmCategory').textContent = p.categoryLabel;
      document.getElementById('pmBadge').textContent = `-${p.discount}%`;
      const img = document.getElementById('pmImg');
      img.dataset.errStep = '0';
      img.dataset.fallback = gdriveFallback(p.driveId);
      img.src = gdriveUrl(p.driveId);
      img.alt = p.name;
      img.onerror = function() { handleImgError(this, p.name); };
      document.getElementById('pmTitle').textContent = p.name;
      document.getElementById('pmSub').textContent = p.subType;
      document.getElementById('pmSalePrice').textContent = `${formatVND(p.salePrice)} ${p.unit}`;
      document.getElementById('pmOldPrice').textContent = formatVND(p.oldPrice);
      document.getElementById('pmDesc').textContent = p.desc;

      const modal = document.getElementById('productModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openNewsModal(newsId) {
      const post = NEWS_POSTS.find(n => n.id === newsId);
      if (!post) return;
      document.getElementById('nmCategory').textContent = post.category;
      document.getElementById('nmTitle').textContent = post.title;
      document.getElementById('nmDate').textContent = `Đăng ngày ${post.date} • Quảng Cáo Nguyễn Dũng`;
      const img = document.getElementById('nmImg');
      img.dataset.errStep = '0';
      img.dataset.fallback = gdriveFallback(post.driveId);
      img.src = gdriveUrl(post.driveId);
      img.alt = post.title;
      img.onerror = function() { handleImgError(this, 'Tin Tức'); };
      document.getElementById('nmBody').innerHTML = post.body.map(par => `<p>${par}</p>`).join('');

      const modal = document.getElementById('newsModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeNewsModal() {
      const modal = document.getElementById('newsModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================
    // TÌM KIẾM SẢN PHẨM TRÊN HEADER
    // =========================================================
    function handleSearch(keyword) {
      const kw = keyword.trim().toLowerCase();
      const sec = document.getElementById('searchResultSection');
      const grid = document.getElementById('searchResultGrid');
      const title = document.getElementById('searchResultTitle');

      if (!kw) {
        sec.classList.add('hidden');
        return;
      }

      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(kw) ||
        p.subType.toLowerCase().includes(kw) ||
        p.categoryLabel.toLowerCase().includes(kw)
      );

      title.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matches.length} sản phẩm)`;
      if (matches.length === 0) {
        grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng gọi 0935.426.416 để được tư vấn theo yêu cầu riêng.</p>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }
      sec.classList.remove('hidden');
      sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    // =========================================================
    // KHỞI TẠO TOÀN BỘ ỨNG DỤNG KHI TRANG TẢI XONG
    // =========================================================
    window.onload = function () {
      try {
        renderAllProductSections();
        renderNews('all');
        renderCart();
        initBannerSlider();

        // Mobile Drawer Menu
        const mobileDrawer = document.getElementById('mobileDrawer');
        const mobileOverlay = document.getElementById('mobileDrawerOverlay');
        const openMobileMenu = () => {
          mobileOverlay.classList.remove('hidden');
          mobileDrawer.classList.remove('-translate-x-full');
        };
        const closeMobileMenu = () => {
          mobileOverlay.classList.add('hidden');
          mobileDrawer.classList.add('-translate-x-full');
        };
        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('closeMobileDrawerBtn').addEventListener('click', closeMobileMenu);
        mobileOverlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(link => {
          link.addEventListener('click', closeMobileMenu);
        });

        // Giỏ hàng
        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        document.getElementById('cartOverlay').addEventListener('click', closeCart);
        document.getElementById('checkoutQuoteBtn').addEventListener('click', () => {
          if (cart.length === 0) {
            showToast('Vui lòng chọn ít nhất 1 mẫu bảng hiệu trước khi gửi báo giá.');
            return;
          }
          const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
          const noteEl = document.getElementById('qNote');
          if (noteEl) {
            noteEl.value = `Yêu cầu báo giá các mẫu đã chọn: ${summary}`;
          }
          closeCart();
          document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
          showToast('Đã điền danh sách mẫu vào Form báo giá!');
        });

        // Modal sản phẩm & tin tức
        document.getElementById('closeProductModal').addEventListener('click', closeProductModal);
        document.getElementById('productModal').addEventListener('click', (e) => {
          if (e.target.id === 'productModal') closeProductModal();
        });
        document.getElementById('pmAddToCartBtn').addEventListener('click', () => {
          if (currentModalProductId) {
            addToCart(currentModalProductId);
            closeProductModal();
          }
        });

        document.getElementById('closeNewsModal').addEventListener('click', closeNewsModal);
        document.getElementById('newsModal').addEventListener('click', (e) => {
          if (e.target.id === 'newsModal') closeNewsModal();
        });

        // Lọc danh mục bài viết
        document.querySelectorAll('.news-filter-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            document.querySelectorAll('.news-filter-btn').forEach(b => {
              b.classList.remove('bg-brand-primary', 'text-white');
              b.classList.add('bg-slate-100', 'text-slate-600');
            });
            btn.classList.remove('bg-slate-100', 'text-slate-600');
            btn.classList.add('bg-brand-primary', 'text-white');
            renderNews(btn.dataset.newsCat);
          });
        });

        // Tìm kiếm
        document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
          e.preventDefault();
          handleSearch(document.getElementById('headerSearchInput').value);
        });
        document.getElementById('clearSearchBtn').addEventListener('click', () => {
          document.getElementById('headerSearchInput').value = '';
          document.getElementById('searchResultSection').classList.add('hidden');
        });

        // Form yêu cầu & báo giá
        document.getElementById('quoteForm').addEventListener('submit', (e) => {
          e.preventDefault();
          document.getElementById('quoteSuccessBox').classList.remove('hidden');
          e.target.reset();
          showToast('Gửi yêu cầu báo giá thành công!');
        });
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    };
  </script>
</body>
</html>
