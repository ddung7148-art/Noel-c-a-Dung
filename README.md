<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cây Thông Noel — Gửi Gắm Lời Chúc Ấm Áp</title>

  <!-- Tải Tailwind CSS qua CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tải Google Fonts hỗ trợ tiếng Việt đẹp & ấm áp -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&display=swap"
    rel="stylesheet"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Playfair Display"', 'Georgia', 'serif'],
            sans: ['"Be Vietnam Pro"', 'system-ui', 'sans-serif'],
          },
          colors: {
            midnight: '#06111d',
            pine: '#0d3b2e',
            crimson: '#9e1b24',
            warmgold: '#f6c453',
            cream: '#fdf6e7',
          },
        },
      },
    };
  </script>

  <style>
    /* Thiết lập nền đêm đông sâu thẳm và chống tràn ngang */
    html,
    body {
      margin: 0;
      padding: 0;
      min-height: 100vh;
      overflow-x: hidden;
      background: radial-gradient(circle at 50% 18%, #132d46 0%, #091829 52%, #040b14 100%);
      color: #fdf6e7;
      font-family: 'Be Vietnam Pro', system-ui, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    /* Hiệu ứng ánh đèn bokeh mềm mại trên nền trời đêm */
    .ambient-glow {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      background:
        radial-gradient(circle at 22% 28%, rgba(246, 196, 83, 0.08) 0%, transparent 32%),
        radial-gradient(circle at 78% 24%, rgba(214, 56, 72, 0.08) 0%, transparent 34%),
        radial-gradient(circle at 50% 62%, rgba(255, 214, 128, 0.09) 0%, transparent 45%);
    }

    /* Canvas tuyết rơi phủ toàn màn hình không chặn thao tác */
    #snow-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 15;
      transition: opacity 0.4s ease;
    }

    #snow-canvas.hidden-snow {
      opacity: 0;
    }

    /* Khung chứa cây thông và các patch treo */
    .tree-stage {
      position: relative;
      width: 100%;
      max-width: 560px;
      aspect-ratio: 4 / 4.75;
      margin: 0 auto;
      user-select: none;
    }

    /* Hiệu ứng lấp lánh ngôi sao đỉnh cây */
    @keyframes starPulse {
      0%, 100% {
        transform: scale(1) rotate(0deg);
        filter: drop-shadow(0 0 12px rgba(255, 223, 120, 0.9)) drop-shadow(0 0 26px rgba(246, 196, 83, 0.65));
      }
      50% {
        transform: scale(1.09) rotate(4deg);
        filter: drop-shadow(0 0 18px rgba(255, 240, 175, 1)) drop-shadow(0 0 38px rgba(246, 196, 83, 0.9));
      }
    }

    .star-top-glow {
      transform-origin: 250px 76px;
      animation: starPulse 3.4s ease-in-out infinite;
    }

    /* Nhịp nháy nhẹ nhàng của các bóng đèn trên cây thông */
    @keyframes bulbTwinkle {
      0%, 100% {
        opacity: 1;
        transform: scale(1);
      }
      50% {
        opacity: 0.35;
        transform: scale(0.82);
      }
    }

    .bulb-twinkle {
      transform-box: fill-box;
      transform-origin: center;
      animation: bulbTwinkle var(--twinkle-dur, 2.4s) ease-in-out var(--twinkle-delay, 0s) infinite;
    }

    .lights-off .bulb-twinkle {
      animation: none;
      opacity: 0.28;
      transform: scale(0.85);
    }

    /* Hiệu ứng xuất hiện khi treo patch mới lên cây */
    @keyframes patchPopIn {
      0% {
        opacity: 0;
        transform: translate(-50%, -65%) scale(0.35) rotate(-14deg);
      }
      65% {
        opacity: 1;
        transform: translate(-50%, -48%) scale(1.12) rotate(3deg);
      }
      100% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1) rotate(var(--patch-rot, 0deg));
      }
    }

    /* Patch treo thu nhỏ trên cây thông */
    .tree-patch {
      position: absolute;
      transform: translate(-50%, -50%) rotate(var(--patch-rot, 0deg));
      transform-origin: center -14px;
      z-index: 20;
      cursor: pointer;
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.24s ease, z-index 0s;
      animation: patchPopIn 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .tree-patch:hover,
    .tree-patch:focus-visible,
    .tree-patch.is-selected {
      z-index: 40;
      transform: translate(-50%, -56%) scale(1.22) rotate(0deg);
      outline: none;
    }

    /* Dây treo nhỏ phía trên patch */
    .tree-patch::before {
      content: '';
      position: absolute;
      top: -11px;
      left: 50%;
      width: 2px;
      height: 11px;
      background: linear-gradient(to bottom, rgba(255, 232, 163, 0.9), rgba(246, 196, 83, 0.65));
      transform: translateX(-50%);
      border-radius: 999px;
      pointer-events: none;
    }

    /* Nút móc treo vàng ánh kim */
    .tree-patch::after {
      content: '';
      position: absolute;
      top: -14px;
      left: 50%;
      width: 6px;
      height: 6px;
      background: #ffd97d;
      border-radius: 50%;
      transform: translateX(-50%);
      box-shadow: 0 0 6px rgba(255, 217, 125, 0.9);
      pointer-events: none;
    }

    /* Các kiểu dáng màu sắc cho Patch */
    .patch-theme-crimson {
      background: linear-gradient(145deg, #b81d28 0%, #7d1119 100%);
      color: #fff6e5;
      border: 1.5px solid rgba(255, 215, 130, 0.78);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.22);
    }

    .patch-theme-pine {
      background: linear-gradient(145deg, #165b46 0%, #0a3326 100%);
      color: #f4fbf7;
      border: 1.5px solid rgba(246, 196, 83, 0.72);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.18);
    }

    .patch-theme-gold {
      background: linear-gradient(145deg, #f8cf6a 0%, #d69824 100%);
      color: #261604;
      border: 1.5px solid rgba(255, 248, 220, 0.9);
      box-shadow: 0 6px 18px rgba(246, 196, 83, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.55);
    }

    .patch-theme-cream {
      background: linear-gradient(145deg, #fffdf8 0%, #f1e3c6 100%);
      color: #361814;
      border: 1.5px solid rgba(180, 120, 42, 0.65);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.9);
    }

    /* Kính mờ ấm áp cho bảng điều khiển */
    .glass-card {
      background: rgba(11, 27, 45, 0.74);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(246, 196, 83, 0.22);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.42);
    }

    /* Thanh cuộn tinh tế */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: rgba(255, 255, 255, 0.03);
      border-radius: 999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(246, 196, 83, 0.35);
      border-radius: 999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(246, 196, 83, 0.55);
    }
  </style>
</head>
<body class="min-h-screen relative selection:bg-amber-400/30 selection:text-amber-100">
  <!-- Ánh sáng bokeh nền đêm đông -->
  <div class="ambient-glow" aria-hidden="true"></div>

  <!-- Canvas tuyết rơi nhẹ nhàng -->
  <canvas id="snow-canvas" aria-hidden="true"></canvas>

  <!-- Khung nội dung chính -->
  <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-7">
    <!-- Phần đầu trang & Công tắc hiệu ứng -->
    <header class="flex flex-col md:flex-row md:items-center md:justify-between gap-4 mb-6 sm:mb-8">
      <div>
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-400/15 border border-amber-300/30 text-amber-200 text-xs sm:text-sm font-medium mb-2">
          <span>✦</span>
          <span>Mùa Giáng Sinh Ấm Áp &amp; Sẻ Chia</span>
        </div>
        <h1 class="font-display text-3xl sm:text-4xl lg:text-[2.65rem] font-bold tracking-tight text-amber-50 leading-tight">
          Cây Thông Noel Lời Chúc
        </h1>
        <p class="text-slate-300 text-sm sm:text-base mt-1 max-w-2xl">
          Tạo một <span class="text-amber-300 font-medium">Patch lời chúc</span> mang dấu ấn riêng của bạn và treo lên tán cây thông. Chạm hoặc di chuột vào từng patch để đọc trọn vẹn yêu thương.
        </p>
      </div>

      <!-- Nhóm nút điều khiển hiệu ứng & hành động nhanh -->
      <div class="flex flex-wrap items-center gap-2.5 sm:gap-3 shrink-0">
        <button
          id="toggle-snow-btn"
          type="button"
          class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-medium bg-white/10 hover:bg-white/15 border border-amber-200/25 text-amber-100 transition cursor-pointer"
          aria-pressed="true"
        >
          <span id="snow-icon">❄️</span>
          <span id="snow-label">Tuyết rơi: Bật</span>
        </button>

        <button
          id="toggle-lights-btn"
          type="button"
          class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-medium bg-white/10 hover:bg-white/15 border border-amber-200/25 text-amber-100 transition cursor-pointer"
          aria-pressed="true"
        >
          <span id="lights-icon">✨</span>
          <span id="lights-label">Đèn nháy: Bật</span>
        </button>

        <button
          id="open-create-mobile-btn"
          type="button"
          class="lg:hidden inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-gradient-to-r from-red-600 to-rose-700 hover:from-red-500 hover:to-rose-600 text-amber-50 border border-amber-300/40 shadow-lg shadow-red-950/50 transition cursor-pointer"
        >
          <span>+</span>
          <span>Tạo Patch</span>
        </button>
      </div>
    </header>

    <!-- Thông báo trạng thái nhỏ (thay thế alert/confirm) -->
    <div
      id="toast-banner"
      role="status"
      aria-live="polite"
      class="hidden fixed bottom-5 right-5 z-50 max-w-sm px-4 py-3 rounded-2xl glass-card border border-amber-300/40 text-amber-50 text-sm shadow-2xl flex items-center gap-3 transition-all"
    >
      <span id="toast-icon" class="text-lg">🎄</span>
      <span id="toast-text" class="flex-1 leading-snug"></span>
    </div>

    <!-- Bố cục chính: Cây thông ở trung tâm + Bảng tạo Patch & Danh sách lời chúc -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">
      <!-- Cột trái / Trung tâm: Cây thông Noel tương tác -->
      <section class="lg:col-span-7 flex flex-col items-center">
        <div class="w-full glass-card rounded-3xl p-3 sm:p-6 relative overflow-hidden">
          <!-- Nhãn đếm số Patch trên cây -->
          <div class="flex items-center justify-between px-2 sm:px-3 mb-2">
            <div class="flex items-center gap-2 text-xs sm:text-sm text-amber-200/90">
              <span class="inline-block w-2.5 h-2.5 rounded-full bg-amber-300 animate-pulse"></span>
              <span>Đang treo <strong id="patch-count-badge" class="text-amber-300 font-semibold">0</strong> Patch lời chúc</span>
            </div>
            <span class="text-[11px] sm:text-xs text-slate-300/80">
              Nhấn vào Patch để xem chi tiết
            </span>
          </div>

          <!-- Khu vực cây thông SVG + Các Patch treo -->
          <div id="tree-stage" class="tree-stage">
            <!-- Cây thông Noel chi tiết với tán lá nhiều lớp, dải đèn nháy & ngôi sao đỉnh cây -->
            <svg
              id="christmas-tree-svg"
              viewBox="0 0 500 595"
              class="w-full h-full overflow-visible"
              role="img"
              aria-label="Cây thông Noel trang trí đèn lấp lánh và ngôi sao vàng trên đỉnh"
            >
              <defs>
                <!-- Gradient thân cây -->
                <linearGradient id="trunkGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#3a1d11" />
                  <stop offset="45%" stop-color="#693721" />
                  <stop offset="100%" stop-color="#2c150c" />
                </linearGradient>

                <!-- Gradient các tầng lá thông xanh đậm ấm áp -->
                <linearGradient id="foliageBack" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#14533c" />
                  <stop offset="100%" stop-color="#08261b" />
                </linearGradient>

                <linearGradient id="foliageFront" x1="15%" y1="0%" x2="85%" y2="100%">
                  <stop offset="0%" stop-color="#1e6f50" />
                  <stop offset="55%" stop-color="#124934" />
                  <stop offset="100%" stop-color="#09291d" />
                </linearGradient>

                <!-- Ánh sáng vàng ấm tỏa quanh cây -->
                <radialGradient id="treeAura" cx="50%" cy="52%" r="50%">
                  <stop offset="0%" stop-color="rgba(246, 196, 83, 0.22)" />
                  <stop offset="65%" stop-color="rgba(246, 196, 83, 0.05)" />
                  <stop offset="100%" stop-color="rgba(246, 196, 83, 0)" />
                </radialGradient>

                <!-- Gradient ngôi sao đỉnh cây -->
                <linearGradient id="starGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#fff4be" />
                  <stop offset="50%" stop-color="#f8c64e" />
                  <stop offset="100%" stop-color="#d88d18" />
                </linearGradient>

                <!-- Gradient lớp tuyết phủ trên nền đất -->
                <linearGradient id="snowGroundGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#eef7ff" />
                  <stop offset="100%" stop-color="#b8d4ec" />
                </linearGradient>
              </defs>

              <!-- Vầng sáng ấm áp phía sau cây thông -->
              <ellipse cx="250" cy="305" rx="205" ry="230" fill="url(#treeAura)" />

              <!-- Gò tuyết mùa đông bên dưới -->
              <path
                d="M 10 558 Q 130 532 250 546 Q 375 560 490 538 L 500 595 L 0 595 Z"
                fill="url(#snowGroundGrad)"
                opacity="0.92"
              />
              <ellipse cx="250" cy="548" rx="135" ry="14" fill="rgba(4, 14, 26, 0.35)" />

              <!-- Chậu gỗ / thân cây -->
              <rect x="218" y="476" width="64" height="68" rx="6" fill="url(#trunkGrad)" />
              <!-- Tuyết đọng nhẹ trên gốc cây -->
              <path
                d="M 188 534 Q 250 524 312 534 Q 318 548 302 552 L 198 552 Q 182 548 188 534 Z"
                fill="#f4f9ff"
              />

              <!-- Hộp quà trang trí nhỏ dưới gốc cây -->
              <g transform="translate(132, 502)">
                <rect x="0" y="10" width="42" height="36" rx="5" fill="#b91c28" stroke="#ffd880" stroke-width="1.2" />
                <rect x="17" y="10" width="8" height="36" fill="#f6c453" />
                <rect x="0" y="24" width="42" height="7" fill="#f6c453" />
                <path d="M21 10 C13 2, 6 5, 11 10 Z" fill="#f6c453" />
                <path d="M21 10 C29 2, 36 5, 31 10 Z" fill="#f6c453" />
              </g>
              <g transform="translate(324, 508)">
                <rect x="0" y="8" width="36" height="32" rx="5" fill="#145a43" stroke="#ffd880" stroke-width="1.2" />
                <rect x="14" y="8" width="8" height="32" fill="#f6c453" />
                <path d="M18 8 C11 1, 5 4, 10 8 Z" fill="#f6c453" />
                <path d="M18 8 C25 1, 31 4, 26 8 Z" fill="#f6c453" />
              </g>

              <!-- Lớp lá nền phía sau tạo chiều sâu -->
              <path
                d="M 250 96 L 138 228 L 166 232 L 106 318 L 142 322 L 76 418 L 122 422 L 58 498 L 442 498 L 378 422 L 424 418 L 358 322 L 394 318 L 334 232 L 362 228 Z"
                fill="url(#foliageBack)"
              />

              <!-- Tầng lá 4 (dưới cùng) -->
              <path
                d="M 250 326 L 84 494 Q 250 518 416 494 Z"
                fill="url(#foliageFront)"
              />
              <!-- Viền tuyết mảnh đọng trên tầng 4 -->
              <path
                d="M 156 422 Q 186 435 214 420 Q 248 438 286 419 Q 318 434 344 422"
                fill="none"
                stroke="#e8f4ff"
                stroke-width="4"
                stroke-linecap="round"
                opacity="0.72"
              />

              <!-- Tầng lá 3 -->
              <path
                d="M 250 246 L 108 402 Q 250 424 392 402 Z"
                fill="url(#foliageFront)"
              />
              <path
                d="M 176 326 Q 210 340 250 324 Q 290 340 324 326"
                fill="none"
                stroke="#e8f4ff"
                stroke-width="3.8"
                stroke-linecap="round"
                opacity="0.72"
              />

              <!-- Tầng lá 2 -->
              <path
                d="M 250 172 L 134 306 Q 250 326 366 306 Z"
                fill="url(#foliageFront)"
              />
              <path
                d="M 196 236 Q 225 248 250 234 Q 275 248 304 236"
                fill="none"
                stroke="#e8f4ff"
                stroke-width="3.5"
                stroke-linecap="round"
                opacity="0.75"
              />

              <!-- Tầng lá 1 (trên cùng) -->
              <path
                d="M 250 104 L 164 212 Q 250 228 336 212 Z"
                fill="url(#foliageFront)"
              />
              <path
                d="M 218 148 Q 250 160 282 148"
                fill="none"
                stroke="#e8f4ff"
                stroke-width="3.2"
                stroke-linecap="round"
                opacity="0.78"
              />

              <!-- Dây đèn vòng nhẹ nhàng quấn quanh cây -->
              <path
                d="M 212 162 Q 250 182 288 164"
                fill="none"
                stroke="rgba(255, 224, 130, 0.35)"
                stroke-width="1.8"
                stroke-dasharray="4 6"
              />
              <path
                d="M 182 242 Q 250 272 318 244"
                fill="none"
                stroke="rgba(255, 224, 130, 0.35)"
                stroke-width="2"
                stroke-dasharray="4 7"
              />
              <path
                d="M 152 332 Q 250 370 348 334"
                fill="none"
                stroke="rgba(255, 224, 130, 0.35)"
                stroke-width="2.2"
                stroke-dasharray="5 8"
              />
              <path
                d="M 122 426 Q 250 472 378 428"
                fill="none"
                stroke="rgba(255, 224, 130, 0.35)"
                stroke-width="2.4"
                stroke-dasharray="5 9"
              />

              <!-- Nhóm bóng đèn nháy lấp lánh trên cây -->
              <g id="tree-lights-group">
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.1s; --twinkle-delay: 0.1s;" cx="224" cy="168" r="4.5" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.7s; --twinkle-delay: 0.5s;" cx="252" cy="176" r="4.5" fill="#ff6b78" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.3s; --twinkle-delay: 0.9s;" cx="278" cy="168" r="4.5" fill="#8be9fd" />

                <circle class="bulb-twinkle" style="--twinkle-dur: 2.6s; --twinkle-delay: 0.2s;" cx="192" cy="248" r="5" fill="#ff7582" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.2s; --twinkle-delay: 0.7s;" cx="226" cy="258" r="5" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.9s; --twinkle-delay: 1.1s;" cx="262" cy="260" r="5" fill="#ffd166" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.4s; --twinkle-delay: 0.4s;" cx="298" cy="252" r="5" fill="#ff7582" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.8s; --twinkle-delay: 1.3s;" cx="320" cy="245" r="4.8" fill="#9bf6ff" />

                <circle class="bulb-twinkle" style="--twinkle-dur: 2.5s; --twinkle-delay: 0.3s;" cx="160" cy="338" r="5.5" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 3.1s; --twinkle-delay: 0.8s;" cx="198" cy="352" r="5.5" fill="#9bf6ff" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.2s; --twinkle-delay: 1.2s;" cx="242" cy="358" r="5.5" fill="#ff7582" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.7s; --twinkle-delay: 0.6s;" cx="288" cy="355" r="5.5" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.4s; --twinkle-delay: 1.4s;" cx="332" cy="342" r="5.5" fill="#ff7582" />

                <circle class="bulb-twinkle" style="--twinkle-dur: 2.8s; --twinkle-delay: 0.2s;" cx="128" cy="434" r="6" fill="#ff7582" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.3s; --twinkle-delay: 0.9s;" cx="174" cy="450" r="6" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.9s; --twinkle-delay: 0.4s;" cx="222" cy="458" r="6" fill="#9bf6ff" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.5s; --twinkle-delay: 1.1s;" cx="274" cy="459" r="6" fill="#ffe07d" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.1s; --twinkle-delay: 0.7s;" cx="324" cy="451" r="6" fill="#ff7582" />
                <circle class="bulb-twinkle" style="--twinkle-dur: 2.6s; --twinkle-delay: 1.5s;" cx="368" cy="435" r="6" fill="#ffe07d" />
              </g>

              <!-- Ngôi sao lấp lánh trên đỉnh cây -->
              <g class="star-top-glow">
                <polygon
                  points="250,42 261,66 287,69 268,87 273,113 250,100 227,113 232,87 213,69 239,66"
                  fill="url(#starGrad)"
                  stroke="#fffbe6"
                  stroke-width="2"
                  stroke-linejoin="round"
                />
                <circle cx="250" cy="76" r="5" fill="#ffffff" opacity="0.85" />
              </g>
            </svg>

            <!-- Các Patch lời chúc thu nhỏ treo trên cây sẽ được render động tại đây -->
            <div id="tree-patches-layer" class="absolute inset-0"></div>
          </div>

          <!-- Thẻ chi tiết Patch đang được chọn / xem -->
          <div
            id="selected-patch-card"
            class="mt-3 p-4 sm:p-5 rounded-2xl bg-slate-950/65 border border-amber-300/30 transition-all"
          >
            <div class="flex items-start justify-between gap-3">
              <div class="flex items-center gap-3">
                <div
                  id="detail-icon-box"
                  class="w-11 h-11 rounded-2xl flex items-center justify-center text-2xl bg-amber-400/15 border border-amber-300/30 shrink-0"
                >
                  ⭐
                </div>
                <div>
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="text-xs uppercase tracking-wider text-amber-300/80 font-semibold">Patch đang xem</span>
                    <span id="detail-theme-badge" class="text-[11px] px-2 py-0.5 rounded-full bg-white/10 text-amber-100"></span>
                  </div>
                  <h2 id="detail-sender" class="font-display text-lg sm:text-xl font-bold text-amber-50 mt-0.5">
                    Chọn một Patch trên cây thông
                  </h2>
                </div>
              </div>

              <button
                id="detail-delete-btn"
                type="button"
                class="hidden px-2.5 py-1.5 rounded-xl text-xs font-medium bg-rose-500/15 hover:bg-rose-500/30 text-rose-200 border border-rose-400/30 transition cursor-pointer"
                title="Gỡ patch này khỏi cây thông"
              >
                Gỡ patch
              </button>
            </div>

            <p id="detail-message" class="mt-3 text-sm sm:text-base text-slate-200 leading-relaxed italic">
              “Nhấn vào bất kỳ thẻ patch nhỏ nào treo trên cây thông Noel để đọc lời chúc ấm áp.”
            </p>
            <div id="detail-time" class="mt-2.5 text-xs text-slate-400"></div>
          </div>
        </div>
      </section>

      <!-- Cột phải: Bảng tạo Patch mới & Danh sách lời chúc -->
      <aside id="creator-panel" class="lg:col-span-5 flex flex-col gap-6">
        <!-- Form tạo Patch lời chúc -->
        <div class="glass-card rounded-3xl p-5 sm:p-6">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="font-display text-xl sm:text-2xl font-bold text-amber-50">
                Tạo Patch Lời Chúc
              </h2>
              <p class="text-xs sm:text-sm text-slate-300 mt-0.5">
                Lời chúc sẽ tự động thu nhỏ và treo lên cây thông.
              </p>
            </div>
            <button
              id="random-wish-btn"
              type="button"
              class="px-3 py-1.5 rounded-xl text-xs font-medium bg-amber-400/15 hover:bg-amber-400/25 text-amber-200 border border-amber-300/30 transition cursor-pointer shrink-0"
              title="Điền nhanh một lời chúc gợi ý"
            >
              🎲 Gợi ý
            </button>
          </div>

          <form id="patch-form" class="space-y-4" novalidate>
            <!-- Tên người gửi -->
            <div>
              <div class="flex items-center justify-between mb-1.5">
                <label for="sender-input" class="block text-xs sm:text-sm font-medium text-amber-100">
                  Tên người gửi <span class="text-rose-400">*</span>
                </label>
                <button
                  id="anonymous-btn"
                  type="button"
                  class="text-xs text-amber-300/90 hover:text-amber-200 underline underline-offset-2 cursor-pointer"
                >
                  Gửi ẩn danh
                </button>
              </div>
              <input
                id="sender-input"
                name="sender"
                type="text"
                maxlength="32"
                placeholder="Ví dụ: Minh Anh, Gia đình nhà Gấu..."
                class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/60 border border-amber-200/25 focus:border-amber-300 focus:ring-2 focus:ring-amber-400/20 text-sm text-amber-50 placeholder-slate-400 outline-none transition"
              />
            </div>

            <!-- Lời nhắn gửi -->
            <div>
              <div class="flex items-center justify-between mb-1.5">
                <label for="message-input" class="block text-xs sm:text-sm font-medium text-amber-100">
                  Lời chúc Giáng Sinh <span class="text-rose-400">*</span>
                </label>
                <span id="char-counter" class="text-xs text-slate-400">0/160</span>
              </div>
              <textarea
                id="message-input"
                name="message"
                rows="3"
                maxlength="160"
                placeholder="Chúc mọi người một mùa Giáng Sinh an lành, ấm áp và tràn ngập niềm vui..."
                class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/60 border border-amber-200/25 focus:border-amber-300 focus:ring-2 focus:ring-amber-400/20 text-sm text-amber-50 placeholder-slate-400 outline-none transition resize-none"
              ></textarea>
            </div>

            <!-- Kiểu dáng / Màu sắc Patch -->
            <div>
              <span class="block text-xs sm:text-sm font-medium text-amber-100 mb-2">
                Màu sắc &amp; kiểu dáng Patch
              </span>
              <div id="theme-selector" class="grid grid-cols-2 gap-2.5">
                <button
                  type="button"
                  data-theme="crimson"
                  class="theme-option flex items-center gap-2.5 p-2.5 rounded-xl border-2 border-amber-300 bg-white/10 text-left transition cursor-pointer"
                >
                  <span class="w-5 h-5 rounded-lg bg-gradient-to-br from-red-600 to-red-900 border border-amber-200/70 shrink-0"></span>
                  <span class="text-xs sm:text-sm font-medium text-amber-50">Đỏ nhung cổ điển</span>
                </button>

                <button
                  type="button"
                  data-theme="pine"
                  class="theme-option flex items-center gap-2.5 p-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-left transition cursor-pointer"
                >
                  <span class="w-5 h-5 rounded-lg bg-gradient-to-br from-emerald-700 to-emerald-950 border border-amber-200/70 shrink-0"></span>
                  <span class="text-xs sm:text-sm font-medium text-amber-50">Xanh thông rừng</span>
                </button>

                <button
                  type="button"
                  data-theme="gold"
                  class="theme-option flex items-center gap-2.5 p-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-left transition cursor-pointer"
                >
                  <span class="w-5 h-5 rounded-lg bg-gradient-to-br from-amber-300 to-amber-600 border border-amber-100 shrink-0"></span>
                  <span class="text-xs sm:text-sm font-medium text-amber-50">Vàng ánh kim</span>
                </button>

                <button
                  type="button"
                  data-theme="cream"
                  class="theme-option flex items-center gap-2.5 p-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-left transition cursor-pointer"
                >
                  <span class="w-5 h-5 rounded-lg bg-gradient-to-br from-amber-50 to-amber-200 border border-amber-700/40 shrink-0"></span>
                  <span class="text-xs sm:text-sm font-medium text-amber-50">Kem ấm áp</span>
                </button>
              </div>
            </div>

            <!-- Biểu tượng trang trí trên Patch -->
            <div>
              <span class="block text-xs sm:text-sm font-medium text-amber-100 mb-2">
                Biểu tượng trang trí
              </span>
              <div id="icon-selector" class="grid grid-cols-6 gap-2">
                <button type="button" data-icon="⭐" aria-label="Ngôi sao" class="icon-option py-2 rounded-xl text-lg bg-amber-400/20 border-2 border-amber-300 transition cursor-pointer">⭐</button>
                <button type="button" data-icon="❄️" aria-label="Bông tuyết" class="icon-option py-2 rounded-xl text-lg bg-white/5 hover:bg-white/10 border border-white/15 transition cursor-pointer">❄️</button>
                <button type="button" data-icon="❤️" aria-label="Trái tim" class="icon-option py-2 rounded-xl text-lg bg-white/5 hover:bg-white/10 border border-white/15 transition cursor-pointer">❤️</button>
                <button type="button" data-icon="🔔" aria-label="Chuông Giáng Sinh" class="icon-option py-2 rounded-xl text-lg bg-white/5 hover:bg-white/10 border border-white/15 transition cursor-pointer">🔔</button>
                <button type="button" data-icon="🎄" aria-label="Cây thông" class="icon-option py-2 rounded-xl text-lg bg-white/5 hover:bg-white/10 border border-white/15 transition cursor-pointer">🎄</button>
                <button type="button" data-icon="🎁" aria-label="Hộp quà" class="icon-option py-2 rounded-xl text-lg bg-white/5 hover:bg-white/10 border border-white/15 transition cursor-pointer">🎁</button>
              </div>
            </div>

            <!-- Xem trước Patch thu nhỏ trực tiếp -->
            <div class="pt-1">
              <div class="text-xs text-slate-300 mb-2">Xem trước Patch khi treo lên cây:</div>
              <div class="flex items-center justify-center py-4 px-3 rounded-2xl bg-slate-950/45 border border-dashed border-amber-300/25">
                <div
                  id="live-patch-preview"
                  class="patch-theme-crimson inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold max-w-[190px] transition-all"
                >
                  <span id="preview-icon">⭐</span>
                  <span id="preview-sender" class="truncate">Người gửi</span>
                </div>
              </div>
            </div>

            <!-- Thông báo lỗi biểu mẫu -->
            <p id="form-error" class="hidden text-xs sm:text-sm text-rose-300 bg-rose-950/50 border border-rose-400/30 rounded-xl px-3 py-2"></p>

            <!-- Nút gửi treo Patch -->
            <button
              type="submit"
              class="w-full py-3 px-5 rounded-2xl font-semibold text-sm sm:text-base bg-gradient-to-r from-red-600 via-rose-600 to-amber-600 hover:from-red-500 hover:to-amber-500 text-amber-50 border border-amber-200/40 shadow-lg shadow-red-950/50 transition transform active:scale-[0.99] cursor-pointer"
            >
              🎄 Treo Patch Lên Cây Thông
            </button>
          </form>
        </div>

        <!-- Danh sách tất cả lời chúc & lọc theo biểu tượng/màu -->
        <div class="glass-card rounded-3xl p-5 sm:p-6">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="font-display text-lg sm:text-xl font-bold text-amber-50">
                Danh Sách Lời Chúc
              </h2>
              <p class="text-xs text-slate-300">
                Duyệt nhanh các lời chúc đang treo trên cây.
              </p>
            </div>
            <button
              id="restore-samples-btn"
              type="button"
              class="px-3 py-1.5 rounded-xl text-xs font-medium bg-white/10 hover:bg-white/15 text-amber-200 border border-amber-200/20 transition cursor-pointer"
            >
              Khôi phục mẫu
            </button>
          </div>

          <!-- Bộ lọc biểu tượng -->
          <div id="filter-bar" class="flex items-center gap-1.5 overflow-x-auto pb-2 mb-3">
            <button
              type="button"
              data-filter="ALL"
              class="filter-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-amber-400 text-slate-950 shrink-0 transition cursor-pointer"
            >
              Tất cả
            </button>
            <button type="button" data-filter="⭐" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">⭐ Sao</button>
            <button type="button" data-filter="❄️" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">❄️ Tuyết</button>
            <button type="button" data-filter="❤️" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">❤️ Tim</button>
            <button type="button" data-filter="🔔" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">🔔 Chuông</button>
            <button type="button" data-filter="🎄" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">🎄 Thông</button>
            <button type="button" data-filter="🎁" class="filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer">🎁 Quà</button>
          </div>

          <!-- Danh sách các thẻ lời chúc -->
          <div id="wishes-list" class="space-y-2.5 max-h-[340px] overflow-y-auto pr-1 custom-scroll"></div>
        </div>
      </aside>
    </main>
  </div>

  <script>
    /**
     * Ứng dụng Cây Thông Noel Lời Chúc Giáng Sinh
     * - Quản lý trạng thái Patch lời chúc và lưu trữ qua localStorage
     * - Phân bố vị trí các Patch tự nhiên trên vùng tán lá cây thông theo tỷ lệ %
     * - Hiệu ứng tuyết rơi mượt mà trên HTML5 Canvas có hỗ trợ bật/tắt & co giãn màn hình
     */
    (function () {
      'use strict';

      const STORAGE_KEY = 'noel_tree_patches_v1';

      // Cấu hình nhãn tiếng Việt cho từng kiểu màu Patch
      const THEME_LABELS = {
        crimson: 'Đỏ nhung cổ điển',
        pine: 'Xanh thông rừng',
        gold: 'Vàng ánh kim',
        cream: 'Kem ấm áp',
      };

      // Các vị tríneo (theo % chiều rộng và chiều cao của khung cây thông) nằm gọn trong tán lá
      // Tầng 1 (trên): y ~ 27% - 33%
      // Tầng 2: y ~ 38% - 46%
      // Tầng 3: y ~ 51% - 60%
      // Tầng 4 (dưới): y ~ 65% - 76%
      const TREE_ANCHOR_SLOTS = [
        { x: 50, y: 28, rot: -3 },
        { x: 43, y: 34, rot: -6 },
        { x: 57, y: 34, rot: 5 },
        { x: 37, y: 42, rot: -7 },
        { x: 50, y: 41, rot: 2 },
        { x: 63, y: 42, rot: 6 },
        { x: 31, y: 52, rot: -8 },
        { x: 44, y: 51, rot: -4 },
        { x: 56, y: 52, rot: 4 },
        { x: 69, y: 52, rot: 8 },
        { x: 26, y: 65, rot: -9 },
        { x: 39, y: 64, rot: -3 },
        { x: 50, y: 66, rot: 0 },
        { x: 61, y: 64, rot: 4 },
        { x: 74, y: 65, rot: 9 },
        { x: 33, y: 74, rot: -5 },
        { x: 45, y: 75, rot: 2 },
        { x: 55, y: 75, rot: -2 },
        { x: 67, y: 74, rot: 6 },
        { x: 22, y: 77, rot: -10 },
        { x: 78, y: 77, rot: 10 },
      ];

      // Danh sách lời chúc mẫu ban đầu để cây thông có sức sống ngay khi mở trang
      const SAMPLE_PATCHES = [
        {
          id: 'sample-1',
          sender: 'Minh Anh',
          message: 'Chúc cả nhà mình một mùa Giáng Sinh an lành, ấm áp bên nhau và năm mới vạn sự như ý!',
          theme: 'crimson',
          icon: '🎄',
          createdAt: 'Đêm Giáng Sinh',
        },
        {
          id: 'sample-2',
          sender: 'Khánh Vy',
          message: 'Mong rằng ánh đèn lấp lánh mùa Noel sẽ mang đến thật nhiều bình yên và nụ cười cho bạn.',
          theme: 'gold',
          icon: '⭐',
          createdAt: 'Hôm nay',
        },
        {
          id: 'sample-3',
          sender: 'Hoàng Nam',
          message: 'Giáng Sinh vui vẻ nhé! Chúc mọi dự định của bạn đều nở hoa rực rỡ trong mùa đông này.',
          theme: 'pine',
          icon: '❄️',
          createdAt: 'Hôm nay',
        },
        {
          id: 'sample-4',
          sender: 'Ẩn danh',
          message: 'Gửi một cái ôm thật ấm áp đến những ai đang đọc lời chúc này. Chúc bạn luôn hạnh phúc!',
          theme: 'cream',
          icon: '❤️',
          createdAt: 'Vừa xong',
        },
        {
          id: 'sample-5',
          sender: 'Gia đình Phương Thảo',
          message: 'Tiếng chuông ngân vang mang theo may mắn, sức khỏe và niềm vui trọn vẹn đến mọi nhà.',
          theme: 'crimson',
          icon: '🔔',
          createdAt: 'Vừa xong',
        },
        {
          id: 'sample-6',
          sender: 'Tuấn Kiệt',
          message: 'Chúc bạn nhận được thật nhiều món quà bất ngờ và những khoảnh khắc đáng nhớ mùa Noel.',
          theme: 'pine',
          icon: '🎁',
          createdAt: 'Vừa xong',
        },
      ];

      // Các lời chúc gợi ý nhanh khi nhấn nút "Gợi ý"
      const RANDOM_SUGGESTIONS = [
        {
          sender: 'Người bạn mùa đông',
          message: 'Chúc bạn có một mùa Giáng Sinh ngọt ngào như ly socola nóng và ấm áp như ánh lửa hồng.',
          theme: 'cream',
          icon: '❄️',
        },
        {
          sender: 'Ngôi sao nhỏ',
          message: 'Chúc mọi điều ước dưới ánh sao Noel của bạn sớm trở thành hiện thực!',
          theme: 'gold',
          icon: '⭐',
        },
        {
          sender: 'Hội yêu Noel',
          message: 'Chúc bạn và gia đình sức khỏe dồi dào, bình an và ngập tràn tiếng cười suốt mùa lễ hội.',
          theme: 'crimson',
          icon: '🎄',
        },
      ];

      // Trạng thái ứng dụng
      let patches = [];
      let selectedPatchId = null;
      let activeFilter = 'ALL';
      let formTheme = 'crimson';
      let formIcon = '⭐';
      let snowEnabled = true;
      let lightsEnabled = true;
      let toastTimeout = null;

      // Tham chiếu các phần tử DOM
      const patchesLayer = document.getElementById('tree-patches-layer');
      const patchCountBadge = document.getElementById('patch-count-badge');
      const wishesListEl = document.getElementById('wishes-list');
      const filterBarEl = document.getElementById('filter-bar');

      const detailIconBox = document.getElementById('detail-icon-box');
      const detailThemeBadge = document.getElementById('detail-theme-badge');
      const detailSender = document.getElementById('detail-sender');
      const detailMessage = document.getElementById('detail-message');
      const detailTime = document.getElementById('detail-time');
      const detailDeleteBtn = document.getElementById('detail-delete-btn');

      const patchForm = document.getElementById('patch-form');
      const senderInput = document.getElementById('sender-input');
      const messageInput = document.getElementById('message-input');
      const charCounter = document.getElementById('char-counter');
      const formError = document.getElementById('form-error');
      const livePatchPreview = document.getElementById('live-patch-preview');
      const previewIcon = document.getElementById('preview-icon');
      const previewSender = document.getElementById('preview-sender');

      const snowCanvas = document.getElementById('snow-canvas');
      const toggleSnowBtn = document.getElementById('toggle-snow-btn');
      const snowIcon = document.getElementById('snow-icon');
      const snowLabel = document.getElementById('snow-label');

      const toggleLightsBtn = document.getElementById('toggle-lights-btn');
      const lightsIcon = document.getElementById('lights-icon');
      const lightsLabel = document.getElementById('lights-label');
      const treeLightsGroup = document.getElementById('tree-lights-group');

      /**
       * Hiển thị thông báo ngắn gọn ở góc màn hình
       */
      function showToast(text, icon = '🎄') {
        const banner = document.getElementById('toast-banner');
        const toastText = document.getElementById('toast-text');
        const toastIcon = document.getElementById('toast-icon');
        if (!banner || !toastText || !toastIcon) return;

        toastIcon.textContent = icon;
        toastText.textContent = text;
        banner.classList.remove('hidden');

        if (toastTimeout) clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
          banner.classList.add('hidden');
        }, 3000);
      }

      /**
       * Đọc danh sách Patch từ localStorage (có xử lý lỗi an toàn)
       */
      function loadPatchesFromStorage() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) {
            patches = SAMPLE_PATCHES.map((item, idx) => ({ ...item, slotIndex: idx }));
            savePatchesToStorage();
            return;
          }
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) {
            patches = parsed.map((item, idx) => ({
              id: String(item.id || `patch-${Date.now()}-${idx}`),
              sender: String(item.sender || 'Ẩn danh').slice(0, 32),
              message: String(item.message || '').slice(0, 160),
              theme: THEME_LABELS[item.theme] ? item.theme : 'crimson',
              icon: item.icon || '⭐',
              createdAt: item.createdAt || 'Vừa xong',
              slotIndex: typeof item.slotIndex === 'number' ? item.slotIndex : idx,
            }));
          } else {
            patches = SAMPLE_PATCHES.map((item, idx) => ({ ...item, slotIndex: idx }));
            savePatchesToStorage();
          }
        } catch (err) {
          console.error('Lỗi khi đọc dữ liệu Patch:', err);
          patches = SAMPLE_PATCHES.map((item, idx) => ({ ...item, slotIndex: idx }));
        }
      }

      /**
       * Lưu danh sách Patch vào localStorage
       */
      function savePatchesToStorage() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(patches));
        } catch (err) {
          console.error('Lỗi khi lưu dữ liệu Patch:', err);
        }
      }

      /**
       * Tìm vị trí treo phù hợp trên cây thông sao cho ít chồng chéo nhất
       */
      function pickBestSlotIndex() {
        const usedCounts = new Array(TREE_ANCHOR_SLOTS.length).fill(0);
        patches.forEach((p) => {
          if (typeof p.slotIndex === 'number' && p.slotIndex >= 0 && p.slotIndex < TREE_ANCHOR_SLOTS.length) {
            usedCounts[p.slotIndex] += 1;
          }
        });

        let minCount = Infinity;
        for (let i = 0; i < usedCounts.length; i++) {
          if (usedCounts[i] < minCount) minCount = usedCounts[i];
        }

        const candidates = [];
        for (let i = 0; i < usedCounts.length; i++) {
          if (usedCounts[i] === minCount) candidates.push(i);
        }

        return candidates[Math.floor(Math.random() * candidates.length)];
      }

      /**
       * Tính tọa độ (x%, y%) và độ nghiêng cho từng Patch trên cây thông
       */
      function getPatchCoords(patch, index) {
        const slotIdx =
          typeof patch.slotIndex === 'number' && patch.slotIndex >= 0 && patch.slotIndex < TREE_ANCHOR_SLOTS.length
            ? patch.slotIndex
            : index % TREE_ANCHOR_SLOTS.length;

        const base = TREE_ANCHOR_SLOTS[slotIdx];
        // Tạo độ lệch nhỏ ổn định theo id để nếu có nhiều patch cùng vị trí vẫn phân biệt được
        let hash = 0;
        for (let i = 0; i < patch.id.length; i++) {
          hash = (hash * 31 + patch.id.charCodeAt(i)) % 997;
        }
        const offsetX = ((hash % 7) - 3) * 0.65; // -1.95% đến +1.95%
        const offsetY = (((hash >> 3) % 5) - 2) * 0.75; // -1.5% đến +1.5%
        const rot = base.rot + (((hash >> 5) % 7) - 3);

        return {
          x: Math.max(16, Math.min(84, base.x + offsetX)),
          y: Math.max(25, Math.min(80, base.y + offsetY)),
          rot,
        };
      }

      /**
       * Render các Patch thu nhỏ lên cây thông
       */
      function renderTreePatches() {
        patchesLayer.innerHTML = '';
        patchCountBadge.textContent = String(patches.length);

        patches.forEach((patch, index) => {
          const coords = getPatchCoords(patch, index);
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = `tree-patch patch-theme-${patch.theme} inline-flex items-center gap-1 px-2 py-1 sm:px-2.5 sm:py-1 rounded-xl text-[11px] sm:text-xs font-semibold max-w-[104px] sm:max-w-[126px] ${
            patch.id === selectedPatchId ? 'is-selected ring-2 ring-amber-200' : ''
          }`;
          btn.style.left = `${coords.x}%`;
          btn.style.top = `${coords.y}%`;
          btn.style.setProperty('--patch-rot', `${coords.rot}deg`);
          btn.setAttribute('aria-label', `Patch của ${patch.sender}: ${patch.message}`);

          const iconSpan = document.createElement('span');
          iconSpan.className = 'text-xs sm:text-sm leading-none shrink-0';
          iconSpan.textContent = patch.icon;

          const nameSpan = document.createElement('span');
          nameSpan.className = 'truncate leading-none';
          nameSpan.textContent = patch.sender;

          btn.appendChild(iconSpan);
          btn.appendChild(nameSpan);

          // Xem chi tiết khi di chuột hoặc nhấn vào patch
          btn.addEventListener('mouseenter', () => {
            selectPatch(patch.id, false);
          });
          btn.addEventListener('click', (e) => {
            e.stopPropagation();
            selectPatch(patch.id, true);
          });

          patchesLayer.appendChild(btn);
        });
      }

      /**
       * Cập nhật thẻ xem chi tiết Patch đang chọn
       */
      function updateDetailCard() {
        const patch = patches.find((p) => p.id === selectedPatchId) || patches[patches.length - 1] || null;

        if (!patch) {
          detailIconBox.textContent = '🎄';
          detailThemeBadge.textContent = 'Trống';
          detailSender.textContent = 'Cây thông đang chờ lời chúc đầu tiên';
          detailMessage.textContent = 'Hãy điền biểu mẫu bên cạnh để treo Patch lời chúc đầu tiên lên cây thông nhé!';
          detailTime.textContent = '';
          detailDeleteBtn.classList.add('hidden');
          return;
        }

        selectedPatchId = patch.id;
        detailIconBox.textContent = patch.icon;
        detailThemeBadge.textContent = THEME_LABELS[patch.theme] || 'Giáng Sinh';
        detailSender.textContent = patch.sender;
        detailMessage.textContent = `“${patch.message}”`;
        detailTime.textContent = `Đã treo • ${patch.createdAt || 'Mùa Giáng Sinh'}`;
        detailDeleteBtn.classList.remove('hidden');
      }

      /**
       * Chọn một Patch để hiển thị chi tiết và làm nổi bật
       */
      function selectPatch(patchId, scrollOnMobile = false) {
        selectedPatchId = patchId;
        updateDetailCard();

        // Cập nhật trạng thái is-selected trên các nút patch
        const allPatchEls = patchesLayer.querySelectorAll('.tree-patch');
        allPatchEls.forEach((el) => el.classList.remove('is-selected', 'ring-2', 'ring-amber-200'));

        const idx = patches.findIndex((p) => p.id === patchId);
        if (idx !== -1 && allPatchEls[idx]) {
          allPatchEls[idx].classList.add('is-selected', 'ring-2', 'ring-amber-200');
        }

        if (scrollOnMobile && window.innerWidth < 1024) {
          document.getElementById('selected-patch-card')?.scrollIntoView({
            behavior: 'smooth',
            block: 'nearest',
          });
        }
      }

      /**
       * Render danh sách lời chúc theo bộ lọc hiện tại
       */
      function renderWishesList() {
        const filtered =
          activeFilter === 'ALL'
            ? [...patches].reverse()
            : [...patches].reverse().filter((p) => p.icon === activeFilter);

        wishesListEl.innerHTML = '';

        if (filtered.length === 0) {
          const emptyEl = document.createElement('div');
          emptyEl.className = 'text-center py-8 px-4 rounded-2xl bg-white/5 border border-white/10 text-slate-300 text-sm';
          emptyEl.textContent =
            activeFilter === 'ALL'
              ? 'Chưa có Patch nào trên cây thông. Hãy tạo lời chúc đầu tiên nhé!'
              : `Chưa có lời chúc nào dùng biểu tượng ${activeFilter}.`;
          wishesListEl.appendChild(emptyEl);
          return;
        }

        filtered.forEach((patch) => {
          const item = document.createElement('div');
          const isSelected = patch.id === selectedPatchId;
          item.className = `group p-3.5 rounded-2xl border transition cursor-pointer ${
            isSelected
              ? 'bg-amber-400/15 border-amber-300/50'
              : 'bg-slate-950/45 hover:bg-slate-950/70 border-white/10'
          }`;

          item.addEventListener('click', () => {
            selectPatch(patch.id, true);
            document.getElementById('tree-stage')?.scrollIntoView({
              behavior: 'smooth',
              block: 'nearest',
            });
          });

          const topRow = document.createElement('div');
          topRow.className = 'flex items-center justify-between gap-2';

          const leftInfo = document.createElement('div');
          leftInfo.className = 'flex items-center gap-2 min-w-0';

          const miniBadge = document.createElement('span');
          miniBadge.className = `patch-theme-${patch.theme} inline-flex items-center justify-center w-7 h-7 rounded-lg text-sm shrink-0`;
          miniBadge.textContent = patch.icon;

          const nameEl = document.createElement('span');
          nameEl.className = 'font-semibold text-sm text-amber-50 truncate';
          nameEl.textContent = patch.sender;

          leftInfo.appendChild(miniBadge);
          leftInfo.appendChild(nameEl);

          const delBtn = document.createElement('button');
          delBtn.type = 'button';
          delBtn.className = 'opacity-70 hover:opacity-100 px-2 py-1 rounded-lg text-xs text-rose-200 hover:bg-rose-500/20 transition cursor-pointer shrink-0';
          delBtn.textContent = 'Xóa';
          delBtn.setAttribute('aria-label', `Xóa patch của ${patch.sender}`);
          delBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            deletePatch(patch.id);
          });

          topRow.appendChild(leftInfo);
          topRow.appendChild(delBtn);

          const msgEl = document.createElement('p');
          msgEl.className = 'mt-2 text-xs sm:text-sm text-slate-200 leading-relaxed line-clamp-2';
          msgEl.textContent = patch.message;

          item.appendChild(topRow);
          item.appendChild(msgEl);
          wishesListEl.appendChild(item);
        });
      }

      /**
       * Xóa một Patch theo id
       */
      function deletePatch(patchId) {
        const target = patches.find((p) => p.id === patchId);
        if (!target) return;

        patches = patches.filter((p) => p.id !== patchId);
        if (selectedPatchId === patchId) {
          selectedPatchId = patches.length > 0 ? patches[patches.length - 1].id : null;
        }

        savePatchesToStorage();
        renderTreePatches();
        updateDetailCard();
        renderWishesList();
        showToast(`Đã gỡ Patch của "${target.sender}" khỏi cây thông.`, '🗑️');
      }

      /**
       * Đồng bộ giao diện xem trước Patch trực tiếp khi người dùng nhập liệu
       */
      function updateLivePreview() {
        const rawName = senderInput.value.trim();
        previewSender.textContent = rawName || 'Người gửi';
        previewIcon.textContent = formIcon;

        livePatchPreview.className = `patch-theme-${formTheme} inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold max-w-[190px] transition-all`;
        charCounter.textContent = `${messageInput.value.length}/160`;
      }

      /**
       * Thiết lập chọn màu sắc & biểu tượng cho Patch
       */
      function setupSelectors() {
        const themeButtons = document.querySelectorAll('.theme-option');
        themeButtons.forEach((btn) => {
          btn.addEventListener('click', () => {
            formTheme = btn.dataset.theme || 'crimson';
            themeButtons.forEach((b) => {
              const active = b.dataset.theme === formTheme;
              b.classList.toggle('border-2', active);
              b.classList.toggle('border-amber-300', active);
              b.classList.toggle('bg-white/10', active);
              b.classList.toggle('border', !active);
              b.classList.toggle('border-white/15', !active);
              b.classList.toggle('bg-white/5', !active);
            });
            updateLivePreview();
          });
        });

        const iconButtons = document.querySelectorAll('.icon-option');
        iconButtons.forEach((btn) => {
          btn.addEventListener('click', () => {
            formIcon = btn.dataset.icon || '⭐';
            iconButtons.forEach((b) => {
              const active = b.dataset.icon === formIcon;
              b.classList.toggle('border-2', active);
              b.classList.toggle('border-amber-300', active);
              b.classList.toggle('bg-amber-400/20', active);
              b.classList.toggle('border', !active);
              b.classList.toggle('border-white/15', !active);
              b.classList.toggle('bg-white/5', !active);
            });
            updateLivePreview();
          });
        });

        // Bộ lọc danh sách lời chúc
        filterBarEl.querySelectorAll('.filter-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            activeFilter = btn.dataset.filter || 'ALL';
            filterBarEl.querySelectorAll('.filter-btn').forEach((b) => {
              const isAct = b.dataset.filter === activeFilter;
              b.className = isAct
                ? 'filter-btn px-3 py-1.5 rounded-xl text-xs font-semibold bg-amber-400 text-slate-950 shrink-0 transition cursor-pointer'
                : 'filter-btn px-2.5 py-1.5 rounded-xl text-xs bg-white/10 hover:bg-white/15 text-amber-100 shrink-0 transition cursor-pointer';
            });
            renderWishesList();
          });
        });
      }

      /**
       * Xử lý gửi form tạo Patch mới
       */
      function setupFormEvents() {
        senderInput.addEventListener('input', () => {
          formError.classList.add('hidden');
          updateLivePreview();
        });

        messageInput.addEventListener('input', () => {
          formError.classList.add('hidden');
          updateLivePreview();
        });

        document.getElementById('anonymous-btn').addEventListener('click', () => {
          senderInput.value = 'Ẩn danh';
          formError.classList.add('hidden');
          updateLivePreview();
          senderInput.focus();
        });

        document.getElementById('random-wish-btn').addEventListener('click', () => {
          const sample = RANDOM_SUGGESTIONS[Math.floor(Math.random() * RANDOM_SUGGESTIONS.length)];
          senderInput.value = sample.sender;
          messageInput.value = sample.message;
          formTheme = sample.theme;
          formIcon = sample.icon;

          // Đồng bộ nút chọn theme & icon
          document.querySelector(`.theme-option[data-theme="${formTheme}"]`)?.click();
          document.querySelector(`.icon-option[data-icon="${formIcon}"]`)?.click();
          formError.classList.add('hidden');
          updateLivePreview();
          showToast('Đã điền lời chúc gợi ý ấm áp!', '✨');
        });

        patchForm.addEventListener('submit', (e) => {
          e.preventDefault();
          const sender = senderInput.value.trim();
          const message = messageInput.value.trim();

          if (!sender) {
            formError.textContent = 'Vui lòng nhập tên người gửi hoặc chọn "Gửi ẩn danh".';
            formError.classList.remove('hidden');
            senderInput.focus();
            return;
          }

          if (!message) {
            formError.textContent = 'Vui lòng nhập lời chúc Giáng Sinh trước khi treo Patch.';
            formError.classList.remove('hidden');
            messageInput.focus();
            return;
          }

          const now = new Date();
          const timeStr = now.toLocaleTimeString('vi-VN', {
            hour: '2-digit',
            minute: '2-digit',
          });

          const newPatch = {
            id: `patch-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
            sender,
            message,
            theme: formTheme,
            icon: formIcon,
            createdAt: `Lúc ${timeStr}`,
            slotIndex: pickBestSlotIndex(),
          };

          patches.push(newPatch);
          selectedPatchId = newPatch.id;
          savePatchesToStorage();

          renderTreePatches();
          updateDetailCard();
          renderWishesList();

          // Reset lời nhắn sau khi treo thành công
          messageInput.value = '';
          formError.classList.add('hidden');
          updateLivePreview();

          showToast(`Đã treo Patch của "${sender}" lên cây thông!`, newPatch.icon);

          if (window.innerWidth < 1024) {
            document.getElementById('tree-stage')?.scrollIntoView({
              behavior: 'smooth',
              block: 'center',
            });
          }
        });

        // Nút gỡ patch đang xem chi tiết
        detailDeleteBtn.addEventListener('click', () => {
          if (selectedPatchId) {
            deletePatch(selectedPatchId);
          }
        });

        // Nút khôi phục các lời chúc mẫu
        document.getElementById('restore-samples-btn').addEventListener('click', () => {
          const existingIds = new Set(patches.map((p) => p.id));
          let addedCount = 0;

          SAMPLE_PATCHES.forEach((sample, idx) => {
            if (!existingIds.has(sample.id)) {
              patches.unshift({ ...sample, slotIndex: idx % TREE_ANCHOR_SLOTS.length });
              addedCount += 1;
            }
          });

          if (addedCount === 0) {
            // Nếu người dùng đã xóa hết mẫu, khôi phục lại bộ mẫu đầy đủ
            patches = SAMPLE_PATCHES.map((item, idx) => ({ ...item, slotIndex: idx }));
            addedCount = SAMPLE_PATCHES.length;
          }

          selectedPatchId = patches[patches.length - 1]?.id || null;
          savePatchesToStorage();
          renderTreePatches();
          updateDetailCard();
          renderWishesList();
          showToast(`Đã khôi phục ${addedCount} Patch lời chúc mẫu!`, '🎄');
        });

        // Nút cuộn nhanh tới form tạo Patch trên điện thoại
        document.getElementById('open-create-mobile-btn')?.addEventListener('click', () => {
          document.getElementById('creator-panel')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
          setTimeout(() => senderInput.focus(), 350);
        });
      }

      /**
       * Thiết lập công tắc bật/tắt tuyết rơi và đèn nháy
       */
      function setupEffectToggles() {
        toggleSnowBtn.addEventListener('click', () => {
          snowEnabled = !snowEnabled;
          toggleSnowBtn.setAttribute('aria-pressed', String(snowEnabled));
          snowCanvas.classList.toggle('hidden-snow', !snowEnabled);
          snowIcon.textContent = snowEnabled ? '❄️' : '🌨️';
          snowLabel.textContent = snowEnabled ? 'Tuyết rơi: Bật' : 'Tuyết rơi: Tắt';
        });

        toggleLightsBtn.addEventListener('click', () => {
          lightsEnabled = !lightsEnabled;
          toggleLightsBtn.setAttribute('aria-pressed', String(lightsEnabled));
          treeLightsGroup?.classList.toggle('lights-off', !lightsEnabled);
          lightsIcon.textContent = lightsEnabled ? '✨' : '🕯️';
          lightsLabel.textContent = lightsEnabled ? 'Đèn nháy: Bật' : 'Đèn nháy: Tắt';
        });
      }

      /**
       * Hiệu ứng tuyết rơi nhẹ nhàng trên Canvas, tự động co giãn theo kích thước màn hình
       */
      function initSnowfall() {
        const ctx = snowCanvas.getContext('2d');
        if (!ctx) return;

        let width = 0;
        let height = 0;
        let flakes = [];

        function createFlakes() {
          const count = Math.min(85, Math.max(28, Math.floor((width * height) / 22000)));
          flakes = Array.from({ length: count }, () => ({
            x: Math.random() * width,
            y: Math.random() * height,
            r: 1.2 + Math.random() * 2.6,
            speedY: 0.45 + Math.random() * 1.15,
            swaySpeed: 0.008 + Math.random() * 0.015,
            swayAmp: 0.35 + Math.random() * 0.85,
            phase: Math.random() * Math.PI * 2,
            alpha: 0.35 + Math.random() * 0.55,
          }));
        }

        function handleResize() {
          const dpr = Math.min(window.devicePixelRatio || 1, 2);
          width = window.innerWidth;
          height = window.innerHeight;
          snowCanvas.width = Math.floor(width * dpr);
          snowCanvas.height = Math.floor(height * dpr);
          ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
          createFlakes();
        }

        function tick() {
          ctx.clearRect(0, 0, width, height);

          if (snowEnabled) {
            for (let i = 0; i < flakes.length; i++) {
              const f = flakes[i];
              f.y += f.speedY;
              f.phase += f.swaySpeed;
              f.x += Math.sin(f.phase) * f.swayAmp;

              if (f.y > height + 8) {
                f.y = -8;
                f.x = Math.random() * width;
              }
              if (f.x > width + 10) f.x = -10;
              if (f.x < -10) f.x = width + 10;

              ctx.beginPath();
              ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
              ctx.fillStyle = `rgba(255, 250, 240, ${f.alpha})`;
              ctx.fill();
            }
          }

          requestAnimationFrame(tick);
        }

        window.addEventListener('resize', handleResize);
        handleResize();
        requestAnimationFrame(tick);
      }

      // Khởi tạo ứng dụng khi tải trang xong
      window.addEventListener('DOMContentLoaded', () => {
        loadPatchesFromStorage();
        selectedPatchId = patches[patches.length - 1]?.id || null;

        setupSelectors();
        setupFormEvents();
        setupEffectToggles();
        updateLivePreview();

        renderTreePatches();
        updateDetailCard();
        renderWishesList();
        initSnowfall();
      });
    })();
  </script>
</body>
</html>v
