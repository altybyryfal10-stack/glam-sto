<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Glam — متجر الملابس الشتوية</title>  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet" />  
  <style>  
    :root {  
      --burgundy: #6d1628;  
      --burgundy-dark: #4f0e1c;  
      --burgundy-soft: #f7ecee;  
      --burgundy-border: #e5c9cf;  
      --bg: #faf7f7;  
      --card: #ffffff;  
      --text: #24171a;  
      --muted: #6e5c61;  
      --line: #eadfe2;  
      --success: #1f7a4c;  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
      font-family: 'Tajawal', sans-serif;  
    }  
  
    body {  
      background: #ece4e6;  
      color: var(--text);  
      font-size: 12.5px;  
      line-height: 1.55;  
      min-height: 100vh;  
      display: flex;  
      justify-content: center;  
      align-items: flex-start;  
      padding: 14px 10px 28px;  
    }  
  
    .app-shell {  
      width: 100%;  
      max-width: 430px;  
      background: var(--bg);  
      border-radius: 24px;  
      box-shadow: 0 14px 36px rgba(79, 14, 28, 0.16);  
      border: 1px solid var(--burgundy-border);  
      overflow: hidden;  
      min-height: 760px;  
      display: flex;  
      flex-direction: column;  
      position: relative;  
    }  
  
    .screen {  
      display: none;  
      flex: 1;  
      flex-direction: column;  
      padding-bottom: 72px;  
      animation: fadeIn 0.2s ease;  
    }  
  
    .screen.active {  
      display: flex;  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(4px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  
    /* شاشة البداية Splash */  
    .splash-screen {  
      padding-bottom: 24px;  
      justify-content: space-between;  
      background: linear-gradient(180deg, #fffdfd 0%, #f8eef0 100%);  
      text-align: center;  
      padding-inline: 22px;  
      padding-top: 44px;  
    }  
  
    .brand-logo-box {  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      gap: 6px;  
      margin-top: 24px;  
    }  
  
    .hanger-icon {  
      width: 58px;  
      height: 58px;  
      border-radius: 18px;  
      background: var(--burgundy-soft);  
      border: 1px solid var(--burgundy-border);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      color: var(--burgundy);  
    }  
  
    .brand-name {  
      font-size: 26px;  
      font-weight: 800;  
      color: var(--burgundy);  
      letter-spacing: 0.5px;  
    }  
  
    .splash-tagline {  
      font-size: 13px;  
      font-weight: 700;  
      color: var(--text);  
      margin-top: 10px;  
    }  
  
    .splash-sub {  
      font-size: 11px;  
      color: var(--muted);  
      max-width: 260px;  
      margin: 6px auto 0;  
    }  
  
    .splash-preview-strip {  
      display: grid;  
      grid-template-columns: repeat(3, 1fr);  
      gap: 8px;  
      margin: 24px 0;  
    }  
  
    .splash-mini-card {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 12px;  
      padding: 6px;  
    }  
  
    .splash-mini-card img {  
      width: 100%;  
      height: 76px;  
      object-fit: contain;  
      border-radius: 8px;  
      background: #fdfafa;  
    }  
  
    .splash-mini-card span {  
      display: block;  
      font-size: 10px;  
      font-weight: 700;  
      color: var(--burgundy);  
      margin-top: 4px;  
    }  
  
    .btn-primary {  
      width: 100%;  
      background: var(--burgundy);  
      color: #fff;  
      border: none;  
      border-radius: 12px;  
      padding: 10px 14px;  
      font-size: 12px;  
      font-weight: 700;  
      cursor: pointer;  
      transition: 0.18s;  
    }  
  
    .btn-primary:hover {  
      background: var(--burgundy-dark);  
    }  
  
    .btn-outline {  
      width: 100%;  
      background: #fff;  
      color: var(--burgundy);  
      border: 1px solid var(--burgundy);  
      border-radius: 12px;  
      padding: 9px 14px;  
      font-size: 11.5px;  
      font-weight: 700;  
      cursor: pointer;  
      transition: 0.18s;  
    }  
  
    .btn-outline:hover {  
      background: var(--burgundy-soft);  
    }  
  
    /* شاشة تسجيل الدخول */  
    .auth-screen {  
      padding: 24px 20px 28px;  
      justify-content: center;  
      background: #fff;  
    }  
  
    .auth-card {  
      background: var(--bg);  
      border: 1px solid var(--line);  
      border-radius: 18px;  
      padding: 18px 16px;  
    }  
  
    .auth-title {  
      text-align: center;  
      font-size: 14px;  
      font-weight: 800;  
      color: var(--burgundy);  
      margin-bottom: 14px;  
    }  
  
    .field-group {  
      margin-bottom: 10px;  
    }  
  
    .field-label {  
      display: block;  
      font-size: 10.5px;  
      font-weight: 700;  
      color: var(--text);  
      margin-bottom: 4px;  
    }  
  
    .input-control {  
      width: 100%;  
      padding: 8px 10px;  
      border-radius: 10px;  
      border: 1px solid var(--line);  
      background: #fff;  
      font-size: 11.5px;  
      color: var(--text);  
      outline: none;  
    }  
  
    .input-control:focus {  
      border-color: var(--burgundy);  
    }  
  
    .divider-or {  
      display: flex;  
      align-items: center;  
      gap: 8px;  
      margin: 12px 0;  
      color: var(--muted);  
      font-size: 10.5px;  
    }  
  
    .divider-or::before,  
    .divider-or::after {  
      content: "";  
      flex: 1;  
      height: 1px;  
      background: var(--line);  
    }  
  
    .social-row {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 8px;  
      margin-bottom: 8px;  
    }  
  
    .social-btn {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 10px;  
      padding: 8px;  
      font-size: 11px;  
      font-weight: 700;  
      color: var(--text);  
      cursor: pointer;  
    }  
  
    .social-btn:hover {  
      border-color: var(--burgundy);  
      color: var(--burgundy);  
    }  
  
    /* الهيدر العلوي */  
    .top-header {  
      background: var(--burgundy);  
      color: #fff;  
      padding: 11px 14px;  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      position: sticky;  
      top: 0;  
      z-index: 20;  
    }  
  
    .header-brand {  
      font-size: 15px;  
      font-weight: 800;  
      letter-spacing: 0.4px;  
    }  
  
    .header-page-title {  
      font-size: 12.5px;  
      font-weight: 700;  
    }  
  
    .icon-btn {  
      background: rgba(255, 255, 255, 0.14);  
      color: #fff;  
      border: none;  
      border-radius: 9px;  
      padding: 5px 8px;  
      font-size: 11px;  
      font-weight: 700;  
      cursor: pointer;  
      position: relative;  
    }  
  
    .badge-count {  
      background: #fff;  
      color: var(--burgundy);  
      border-radius: 999px;  
      padding: 0 5px;  
      font-size: 10px;  
      font-weight: 800;  
      margin-right: 3px;  
    }  
  
    .content-pad {  
      padding: 12px 13px;  
      display: flex;  
      flex-direction: column;  
      gap: 12px;  
    }  
  
    .search-box {  
      width: 100%;  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 11px;  
      padding: 8px 11px;  
      font-size: 11.5px;  
      color: var(--text);  
      outline: none;  
    }  
  
    .search-box:focus {  
      border-color: var(--burgundy);  
    }  
  
    /* البانر */  
    .hero-banner {  
      background: linear-gradient(135deg, var(--burgundy) 0%, #8e233a 100%);  
      color: #fff;  
      border-radius: 15px;  
      padding: 14px;  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      gap: 10px;  
    }  
  
    .hero-banner h2 {  
      font-size: 14px;  
      font-weight: 800;  
      margin-bottom: 4px;  
    }  
  
    .hero-banner p {  
      font-size: 10.5px;  
      opacity: 0.92;  
      margin-bottom: 8px;  
    }  
  
    .hero-cta {  
      background: #fff;  
      color: var(--burgundy);  
      border: none;  
      border-radius: 9px;  
      padding: 6px 11px;  
      font-size: 10.5px;  
      font-weight: 800;  
      cursor: pointer;  
    }  
  
    .hero-badge-box {  
      background: rgba(255, 255, 255, 0.14);  
      border: 1px solid rgba(255, 255, 255, 0.25);  
      border-radius: 12px;  
      padding: 8px 10px;  
      text-align: center;  
      font-size: 10px;  
      font-weight: 700;  
      min-width: 78px;  
    }  
  
    .section-head {  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      margin-bottom: 6px;  
    }  
  
    .section-title {  
      font-size: 12px;  
      font-weight: 800;  
      color: var(--text);  
    }  
  
    .link-btn {  
      background: none;  
      border: none;  
      color: var(--burgundy);  
      font-size: 11px;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    /* الأقسام الأفقية */  
    .cats-strip {  
      display: grid;  
      grid-template-columns: repeat(5, 1fr);  
      gap: 6px;  
    }  
  
    .cat-pill {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 11px;  
      padding: 7px 4px;  
      text-align: center;  
      cursor: pointer;  
      transition: 0.15s;  
    }  
  
    .cat-pill.active,  
    .cat-pill:hover {  
      border-color: var(--burgundy);  
      background: var(--burgundy-soft);  
    }  
  
    .cat-pill span {  
      display: block;  
      font-size: 10px;  
      font-weight: 700;  
      color: var(--text);  
    }  
  
    /* شبكة المنتجات */  
    .products-grid {  
      display: grid;  
      grid-template-columns: repeat(2, 1fr);  
      gap: 9px;  
    }  
  
    .product-card {  
      background: var(--card);  
      border: 1px solid var(--line);  
      border-radius: 13px;  
      padding: 8px;  
      display: flex;  
      flex-direction: column;  
      justify-content: space-between;  
      cursor: pointer;  
      transition: 0.15s;  
      position: relative;  
    }  
  
    .product-card:hover {  
      border-color: var(--burgundy);  
      transform: translateY(-1px);  
    }  
  
    .fav-mini-btn {  
      position: absolute;  
      top: 7px;  
      left: 7px;  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 50%;  
      width: 24px;  
      height: 24px;  
      font-size: 11px;  
      color: var(--burgundy);  
      cursor: pointer;  
      z-index: 2;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
    }  
  
    .product-img-wrap {  
      width: 100%;  
      height: 116px;  
      background: #fdfafa;  
      border-radius: 10px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      overflow: hidden;  
      margin-bottom: 7px;  
    }  
  
    .product-img-wrap img {  
      max-width: 100%;  
      max-height: 100%;  
      object-fit: contain;  
    }  
  
    .product-cat-tag {  
      font-size: 9.5px;  
      color: var(--burgundy);  
      font-weight: 700;  
    }  
  
    .product-name {  
      font-size: 11px;  
      font-weight: 700;  
      color: var(--text);  
      margin: 2px 0 4px;  
    }  
  
    .product-bottom {  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      gap: 4px;  
    }  
  
    .product-price {  
      font-size: 11.5px;  
      font-weight: 800;  
      color: var(--burgundy);  
    }  
  
    .mini-add-btn {  
      background: var(--burgundy);  
      color: #fff;  
      border: none;  
      border-radius: 7px;  
      padding: 4px 7px;  
      font-size: 10px;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    /* صفحة الفئات */  
    .categories-grid {  
      display: grid;  
      grid-template-columns: repeat(2, 1fr);  
      gap: 10px;  
    }  
  
    .category-box {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 14px;  
      padding: 10px;  
      text-align: center;  
      cursor: pointer;  
      transition: 0.15s;  
    }  
  
    .category-box:hover {  
      border-color: var(--burgundy);  
      background: var(--burgundy-soft);  
    }  
  
    .category-box img {  
      width: 100%;  
      height: 92px;  
      object-fit: contain;  
      border-radius: 10px;  
      background: #fdfafa;  
      margin-bottom: 6px;  
    }  
  
    .category-box h3 {  
      font-size: 12px;  
      font-weight: 800;  
      color: var(--burgundy);  
    }  
  
    .category-box p {  
      font-size: 10px;  
      color: var(--muted);  
    }  
  
    /* صفحة تفاصيل المنتج */  
    .detail-card {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 15px;  
      padding: 12px;  
    }  
  
    .detail-img-box {  
      width: 100%;  
      height: 225px;  
      background: #fdfafa;  
      border: 1px solid var(--line);  
      border-radius: 12px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      padding: 8px;  
      margin-bottom: 10px;  
    }  
  
    .detail-img-box img {  
      max-width: 100%;  
      max-height: 100%;  
      object-fit: contain;  
    }  
  
    .detail-top-row {  
      display: flex;  
      align-items: flex-start;  
      justify-content: space-between;  
      gap: 8px;  
      margin-bottom: 6px;  
    }  
  
    .detail-title {  
      font-size: 13.5px;  
      font-weight: 800;  
      color: var(--text);  
    }  
  
    .detail-price {  
      font-size: 13.5px;  
      font-weight: 800;  
      color: var(--burgundy);  
      white-space: nowrap;  
    }  
  
    .option-block {  
      margin: 10px 0;  
    }  
  
    .option-label {  
      font-size: 11px;  
      font-weight: 700;  
      color: var(--text);  
      margin-bottom: 6px;  
      display: block;  
    }  
  
    .colors-list {  
      display: flex;  
      flex-wrap: wrap;  
      gap: 7px;  
    }  
  
    .color-chip {  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      padding: 5px 9px;  
      border-radius: 999px;  
      border: 1px solid var(--line);  
      background: #fff;  
      font-size: 10.5px;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    .color-chip.selected {  
      border-color: var(--burgundy);  
      background: var(--burgundy-soft);  
      color: var(--burgundy);  
    }  
  
    .color-dot {  
      width: 12px;  
      height: 12px;  
      border-radius: 50%;  
      border: 1px solid rgba(0, 0, 0, 0.2);  
    }  
  
    .sizes-list {  
      display: flex;  
      gap: 6px;  
    }  
  
    .size-btn {  
      padding: 5px 10px;  
      border-radius: 8px;  
      border: 1px solid var(--line);  
      background: #fff;  
      font-size: 10.5px;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    .size-btn.selected {  
      background: var(--burgundy);  
      color: #fff;  
      border-color: var(--burgundy);  
    }  
  
    .notes-box {  
      background: var(--bg);  
      border-radius: 10px;  
      padding: 8px 10px;  
      font-size: 10.5px;  
      color: var(--muted);  
      margin: 10px 0 12px;  
    }  
  
    .notes-box li {  
      margin-right: 14px;  
      margin-bottom: 3px;  
    }  
  
    /* صفحة إتمام الطلب والسلة */  
    .cart-item-card {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 12px;  
      padding: 9px;  
      display: flex;  
      gap: 9px;  
      align-items: center;  
    }  
  
    .cart-item-card img {  
      width: 56px;  
      height: 64px;  
      object-fit: contain;  
      background: #fdfafa;  
      border-radius: 8px;  
      border: 1px solid var(--line);  
      padding: 2px;  
    }  
  
    .cart-item-info {  
      flex: 1;  
    }  
  
    .cart-item-name {  
      font-size: 11px;  
      font-weight: 800;  
      color: var(--text);  
    }  
  
    .cart-item-meta {  
      font-size: 10px;  
      color: var(--muted);  
      margin: 2px 0;  
    }  
  
    .qty-controls {  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      margin-top: 4px;  
    }  
  
    .qty-btn {  
      width: 22px;  
      height: 22px;  
      border-radius: 6px;  
      border: 1px solid var(--line);  
      background: var(--bg);  
      font-size: 11px;  
      font-weight: 800;  
      cursor: pointer;  
      color: var(--burgundy);  
    }  
  
    .summary-card {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 13px;  
      padding: 11px 12px;  
    }  
  
    .summary-row {  
      display: flex;  
      justify-content: space-between;  
      font-size: 11px;  
      margin-bottom: 6px;  
      color: var(--text);  
    }  
  
    .summary-row.total {  
      border-top: 1px dashed var(--line);  
      padding-top: 7px;  
      margin-top: 6px;  
      margin-bottom: 0;  
      font-size: 12.5px;  
      font-weight: 800;  
      color: var(--burgundy);  
    }  
  
    .payment-options {  
      display: grid;  
      grid-template-columns: repeat(2, 1fr);  
      gap: 7px;  
      margin-top: 6px;  
    }  
  
    .pay-chip {  
      border: 1px solid var(--line);  
      background: #fff;  
      border-radius: 10px;  
      padding: 8px;  
      text-align: center;  
      font-size: 11px;  
      font-weight: 700;  
      cursor: pointer;  
    }  
  
    .pay-chip.selected {  
      border-color: var(--burgundy);  
      background: var(--burgundy-soft);  
      color: var(--burgundy);  
    }  
  
    /* صفحة نجاح الطلب */  
    .success-box {  
      background: #fff;  
      border: 1px solid var(--line);  
      border-radius: 16px;  
      padding: 22px 16px;  
      text-align: center;  
      margin-top: 12px;  
    }  
  
    .check-circle {  
      width: 58px;  
      height: 58px;  
      border-radius: 50%;  
      background: var(--burgundy-soft);  
      border: 2px solid var(--burgundy);  
      color: var(--burgundy);  
      font-size: 26px;  
      font-weight: 800;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      margin: 0 auto 12px;  
    }  
  
    .order-number-badge {  
      display: inline-block;  
      background: var(--burgundy-soft);  
      color: var(--burgundy);  
      font-size: 11px;  
      font-weight: 800;  
      padding: 4px 10px;  
      border-radius: 999px;  
      margin: 8px 0 12px;  
    }  
  
    /* الشريط السفلي */  
    .bottom-nav {  
      position: fixed;  
      bottom: 0;  
      left: 50%;  
      transform: translateX(-50%);  
      width: 100%;  
      max-width: 430px;  
      background: #fff;  
      border-top: 1px solid var(--line);  
      display: none;  
      grid-template-columns: repeat(4, 1fr);  
      padding: 6px 4px;  
      z-index: 30;  
    }  
  
    .bottom-nav.visible {  
      display: grid;  
    }  
  
    .nav-tab {  
      background: none;  
      border: none;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      gap: 2px;  
      font-size: 10px;  
      font-weight: 700;  
      color: var(--muted);  
      cursor: pointer;  
      position: relative;  
      padding: 3px 0;  
    }  
  
    .nav-tab.active {  
      color: var(--burgundy);  
    }  
  
    .nav-tab span.icon {  
      font-size: 14px;  
    }  
  
    .nav-dot {  
      position: absolute;  
      top: 1px;  
      right: 26%;  
      background: var(--burgundy);  
      color: #fff;  
      font-size: 9px;  
      padding: 0 4px;  
      border-radius: 99px;  
    }  
  
    .toast {  
      position: fixed;  
      bottom: 78px;  
      left: 50%;  
      transform: translateX(-50%);  
      background: var(--burgundy-dark);  
      color: #fff;  
      padding: 7px 14px;  
      border-radius: 999px;  
<div dir="rtl">            font-size: 11px;</div>  
      font-weight: 700;  
      z-index: 50;  
      display: none;  
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);  
    }  
  
    .toast.show {  
      display: block;  
    }  
  
    .empty-state {  
      text-align: center;  
      padding: 28px 14px;  
      background: #fff;  
      border: 1px dashed var(--line);  
      border-radius: 14px;  
      color: var(--muted);  
      font-size: 11.5px;  
    }  
  </style>  
</head>  
<body>  
  <div class="app-shell">  
  
    <!-- 1. صفحة البداية -->  
    <section id="screen-splash" class="screen splash-screen active">  
      <div>  
        <div class="brand-logo-box">  
          <div class="hanger-icon">  
            <svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">  
              <path d="M12 6a2 2 0 1 0-2-2" />  
              <path d="M12 8L3 15a1.5 1.5 0 0 0 .9 2.7h16.2a1.5 1.5 0 0 0 .9-2.7L12 8Z" />  
            </svg>  
          </div>  
          <div class="brand-name">Glam</div>  
        </div>  
  
        <p class="splash-tagline">لأنك تستحق الدفء</p>  
        <p class="splash-sub">تشكيلة شتوية مختارة من البلوفرات، الجاكيتات، الهودي، البلايز، والسويترات.</p>  
  
        <div class="splash-preview-strip">  
          <div class="splash-mini-card">  
            <img src="https://i.postimg.cc/8z6q9w2L/sweater-deer.jpg" alt="سويترات" onerror="this.src='https://placehold.co/120x120/f7ecee/6d1628?text=Glam'" />  
            <span>سويترات</span>  
          </div>  
          <div class="splash-mini-card">  
            <img src="https://i.postimg.cc/28m7x3kP/blouse-burgundy.jpg" alt="بلايز" onerror="this.src='https://placehold.co/120x120/f7ecee/6d1628?text=Glam'" />  
            <span>بلايز</span>  
          </div>  
          <div class="splash-mini-card">  
            <img src="https://i.postimg.cc/4d9n2v1R/jacket-saudi.jpg" alt="جاكيتات" onerror="this.src='https://placehold.co/120x120/f7ecee/6d1628?text=Glam'" />  
            <span>جاكيتات</span>  
          </div>  
        </div>  
      </div>  
  
      <div style="display:flex; flex-direction:column; gap:8px;">  
        <button class="btn-primary" onclick="goToScreen('screen-login')">تسجيل الدخول</button>  
        <button class="btn-outline" onclick="enterAsGuest()">تصفح المتجر كزائر</button>  
      </div>  
    </section>  
  
    <!-- 2. صفحة تسجيل الدخول -->  
    <section id="screen-login" class="screen auth-screen">  
      <div class="auth-card">  
        <div class="brand-name" style="text-align:center; font-size:21px; margin-bottom:2px;">Glam</div>  
        <div class="auth-title">مرحباً بك في متجر Glam</div>  
  
        <form onsubmit="handleLoginSubmit(event)">  
          <div class="field-group">  
            <label class="field-label">البريد الإلكتروني</label>  
            <input type="email" class="input-control" placeholder="example@glam.sa" required />  
          </div>  
          <div class="field-group">  
            <label class="field-label">كلمة المرور</label>  
            <input type="password" class="input-control" placeholder="••••••••" required />  
          </div>  
          <button type="submit" class="btn-primary" style="margin-top:4px;">تسجيل الدخول</button>  
        </form>  
  
        <div class="divider-or">أو</div>  
  
        <div class="social-row">  
          <button type="button" class="social-btn" onclick="enterAsGuest()"> Apple</button>  
          <button type="button" class="social-btn" onclick="enterAsGuest()">G Google</button>  
        </div>  
  
        <button type="button" class="btn-outline" onclick="enterAsGuest()">تسجيل دخول كزائر</button>  
      </div>  
    </section>  
  
    <!-- 3. الصفحة الرئيسية -->  
    <section id="screen-home" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goToScreen('screen-categories')">☰ الأقسام</button>  
        <span class="header-brand">Glam</span>  
        <button class="icon-btn" onclick="goToScreen('screen-checkout')">  
          🛒 <span class="badge-count" id="header-cart-count">0</span>  
        </button>  
      </header>  
  
      <div class="content-pad">  
        <input  
          type="text"  
          id="home-search-input"  
          class="search-box"  
          placeholder="🔍 ابحث عن منتج شتوي..."  
          oninput="renderHomeProducts()"  
        />  
  
        <div class="hero-banner">  
          <div>  
            <h2>شتاء أدفأ مع Glam</h2>  
            <p>قطع مختارة بعناية لأجواء الشتاء بألوان وخامات مريحة.</p>  
            <button class="hero-cta" onclick="goToScreen('screen-categories')">تصفح الفئات</button>  
          </div>  
          <div class="hero-badge-box">  
            <div>تشكيلة الشتاء</div>  
            <div style="font-size:14px; font-weight:800; margin-top:2px;">Glam</div>  
          </div>  
        </div>  
  
        <div>  
          <div class="section-head">  
            <span class="section-title">الأقسام</span>  
            <button class="link-btn" onclick="goToScreen('screen-categories')">المزيد ←</button>  
          </div>  
          <div class="cats-strip" id="home-cats-strip"></div>  
        </div>  
  
        <div>  
          <div class="section-head">  
            <span class="section-title" id="home-products-heading">المنتجات الشتوية</span>  
            <button class="link-btn" id="reset-filter-btn" style="display:none;" onclick="resetCategoryFilter()">عرض الكل</button>  
          </div>  
          <div class="products-grid" id="home-products-grid"></div>  
        </div>  
      </div>  
    </section>  
  
    <!-- 4. صفحة الفئات -->  
    <section id="screen-categories" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goToScreen('screen-home')">← رجوع</button>  
        <span class="header-page-title">الفئات</span>  
        <button class="icon-btn" onclick="goToScreen('screen-checkout')">  
          🛒 <span class="badge-count" id="cat-cart-count">0</span>  
        </button>  
      </header>  
  
      <div class="content-pad">  
        <input  
          type="text"  
          id="cat-search-input"  
          class="search-box"  
          placeholder="🔍 ابحث في الفئات أو المنتجات..."  
          oninput="renderCategoriesPage()"  
        />  
        <div class="categories-grid" id="categories-page-grid"></div>  
      </div>  
    </section>  
  
    <!-- 5. صفحة تفاصيل المنتج -->  
    <section id="screen-product" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goBackFromProduct()">← رجوع</button>  
        <span class="header-page-title">تفاصيل المنتج</span>  
        <button class="icon-btn" onclick="goToScreen('screen-checkout')">  
          🛒 <span class="badge-count" id="detail-cart-count">0</span>  
        </button>  
      </header>  
  
      <div class="content-pad" id="product-detail-container"></div>  
    </section>  
  
    <!-- 6. صفحة المفضلة -->  
    <section id="screen-favorites" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goToScreen('screen-home')">← الرئيسية</button>  
        <span class="header-page-title">المفضلة</span>  
        <span style="font-size:11px;" id="fav-count-label">0</span>  
      </header>  
  
      <div class="content-pad">  
        <div class="products-grid" id="favorites-grid"></div>  
      </div>  
    </section>  
  
    <!-- 7. صفحة إتمام الطلب (السلة + العنوان + الدفع) -->  
    <section id="screen-checkout" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goToScreen('screen-home')">← رجوع</button>  
        <span class="header-page-title">إتمام الطلب</span>  
        <span style="font-size:11px;">Glam</span>  
      </header>  
  
      <div class="content-pad" id="checkout-container"></div>  
    </section>  
  
    <!-- 8. صفحة نجاح الطلب -->  
    <section id="screen-success" class="screen">  
      <header class="top-header">  
        <span style="width:45px;"></span>  
        <span class="header-page-title">تأكيد الطلب</span>  
        <span style="width:45px;"></span>  
      </header>  
  
      <div class="content-pad">  
        <div class="success-box">  
          <div class="check-circle">✓</div>  
          <h2 style="font-size:15px; font-weight:800; color:var(--burgundy);">تم إتمام الطلب بنجاح</h2>  
          <p style="font-size:12px; font-weight:700; color:var(--text); margin-top:4px;">شكراً لاختيارك متجر Glam</p>  
          <div class="order-number-badge" id="confirmed-order-id">رقم الطلب: #GL-1048</div>  
          <p style="font-size:11px; color:var(--muted); margin-bottom:14px;" id="confirmed-order-summary"></p>  
          <button class="btn-primary" onclick="backToHomeAfterOrder()">العودة للرئيسية</button>  
        </div>  
      </div>  
    </section>  
  
    <!-- 9. صفحة حسابي -->  
    <section id="screen-account" class="screen">  
      <header class="top-header">  
        <button class="icon-btn" onclick="goToScreen('screen-home')">← الرئيسية</button>  
        <span class="header-page-title">حسابي</span>  
        <span style="font-size:11px;">Glam</span>  
      </header>  
  
      <div class="content-pad">  
        <div class="summary-card">  
          <div style="font-size:13px; font-weight:800; color:var(--burgundy); margin-bottom:4px;" id="account-user-name">حساب زائر — Glam</div>  
          <div style="font-size:11px; color:var(--muted);">متجر الملابس الشتوية • مشروع التقنية الرقمية</div>  
        </div>  
  
        <div class="summary-card">  
          <div class="section-title" style="margin-bottom:8px;">الطلبات السابقة</div>  
          <div id="orders-history-list" style="font-size:11px; color:var(--muted);">لا توجد طلبات مسجلة بعد.</div>  
        </div>  
  
        <button class="btn-outline" onclick="goToScreen('screen-splash')">العودة لشاشة البداية</button>  
      </div>  
    </section>  
  
    <!-- الشريط السفلي الثابت -->  
    <nav class="bottom-nav" id="bottom-nav">  
      <button class="nav-tab active" data-target="screen-home" onclick="goToScreen('screen-home')">  
        <span class="icon">🏠</span>  
        <span>الرئيسية</span>  
      </button>  
      <button class="nav-tab" data-target="screen-favorites" onclick="goToScreen('screen-favorites')">  
        <span class="icon">♡</span>  
        <span>المفضلة</span>  
      </button>  
      <button class="nav-tab" data-target="screen-checkout" onclick="goToScreen('screen-checkout')">  
        <span class="nav-dot" id="nav-cart-badge">0</span>  
        <span class="icon">🛒</span>  
        <span>السلة</span>  
      </button>  
      <button class="nav-tab" data-target="screen-account" onclick="goToScreen('screen-account')">  
        <span class="icon">👤</span>  
        <span>حسابي</span>  
      </button>  
    </nav>  
  
    <div class="toast" id="toast"></div>  
  </div>  
  
  <script>  
    const CATEGORIES = [  
      { id: "بلوفرات", name: "بلوفرات", desc: "هودي مطبوع شتوي", thumb: "https://i.postimg.cc/7Y5n8m3L/pullover-grey.jpg" },  
      { id: "جاكيتات", name: "جاكيتات", desc: "جاكيت وكارديجان شتوي", thumb: "https://i.postimg.cc/4d9n2v1R/jacket-saudi.jpg" },  
      { id: "هودي", name: "هودي", desc: "هودي سادة بعدة ألوان", thumb: "https://i.postimg.cc/L5s2p9wK/hoodie-navy.jpg" },  
      { id: "بلايز", name: "بلايز", desc: "بلايز شتوية أنيقة", thumb: "https://i.postimg.cc/28m7x3kP/blouse-burgundy.jpg" },  
      { id: "سويترات", name: "سويترات", desc: "سويترات صوف دافئة", thumb: "https://i.postimg.cc/8z6q9w2L/sweater-deer.jpg" }  
    ];  
  
    const PRODUCTS = [  
      {  
        id: "pullover-printed",  
        category: "بلوفرات",  
        name: "بلوفر شتوي مطبوع فاخر",  
        price: 159,  
        sizes: ["S", "M", "L", "XL"],  
        colors: [  
          { name: "رمادي غامق", hex: "#4a4b4d", img: "https://i.postimg.cc/7Y5n8m3L/pullover-grey.jpg" },  
          { name: "أسود", hex: "#1f1f21", img: "https://i.postimg.cc/G2k9n4xM/pullover-black.jpg" }  
        ],  
        notes: [  
          "خامة قطنية شتوية مريحة بطباعة أمامية وخلفية.",  
          "متوفر بلونين: رمادي غامق وأسود."  
        ]  
      },  
      {  
        id: "jacket-saudi",  
        category: "جاكيتات",  
        name: "جاكيت بسحاب LOST IN SAUDI",  
        price: 179,  
        sizes: ["S", "M", "L", "XL"],  
        colors: [  
          { name: "رمادي غامق", hex: "#494a4c", img: "https://i.postimg.cc/4d9n2v1R/jacket-saudi.jpg" }  
        ],  
        notes: [  
          "جاكيت بسحاب كامل وجيب أمامي مع طبعة نخيل وعبارة.",  
          "مناسب للأجواء الشتوية اليومية."  
        ]  
      },  
      {  
        id: "jacket-swan",  
        category: "جاكيتات",  
        name: "كارديجان كحلي بنقشة بجع",  
        price: 149,  
        sizes: ["S", "M", "L"],  
        colors: [  
          { name: "كحلي", hex: "#1e2a44", img: "https://i.postimg.cc/9Q3v7x8N/cardigan-swan.jpg" }  
        ],  
        notes: [  
          "كارديجان محبوك بأزرار أمامية ونقشة بجعتين بيضاء.",  
          "قصة مريحة ومناسبة للتنسيق اليومي."  
        ]  
      },  
      {  
        id: "hoodie-plain",  
        category: "هودي",  
        name: "هودي شتوي سادة مريح",  
        price: 129,  
        sizes: ["S", "M", "L", "XL"],  
        colors: [  
          { name: "كحلي مغسول", hex: "#282e4a", img: "https://i.postimg.cc/L5s2p9wK/hoodie-navy.jpg" },  
          { name: "رمادي فاتح", hex: "#c6c8cc", img: "https://i.postimg.cc/mD4w8k2B/hoodie-lightgrey.jpg" }  
        ],  
        notes: [  
          "هودي سادة بجيب أمامي وقبعة مزدوجة.",  
          "اختر اللون الكحلي المغسول أو الرمادي الفاتح."  
        ]  
      },  
      {  
        id: "blouse-denim-collar",  
        category: "بلايز",  
        name: "بلوزة رمادية بياقة جينز",  
        price: 139,  
        sizes: ["S", "M", "L"],  
        colors: [  
          { name: "رمادي وجينز داكن", hex: "#4a4d52", img: "https://i.postimg.cc/3x7p2m9L/blouse-denim.jpg" }  
        ],  
        notes: [  
          "بلوزة شتوية ناعمة بياقة وأساور جينز داكنة.",  
          "تصميم أنيق وسهل التنسيق."  
        ]  
      },  
      {  
        id: "blouse-striped",  
        category: "بلايز",  
        name: "بلوزة مخططة بياقة بولو",  
        price: 135,  
        sizes: ["S", "M", "L"],  
        colors: [  
          { name: "أزرق سماوي وبيج", hex: "#7c96b0", img: "https://i.postimg.cc/fR2n6k8T/blouse-striped.jpg" }  
        ],  
        notes: [  
          "نسيج شتوي مخطط بأزرق سماوي وبيج مع أزرار أمامية.",  
          "مريحة وخفيفة للارتداء اليومي."  
        ]  
      },  
      {  
        id: "blouse-burgundy",  
        category: "بلايز",  
        name: "بلوزة عنابية مضلعة بأزرار",  
        price: 145,  
        sizes: ["S", "M", "L"],  
        colors: [  
          { name: "عنابي", hex: "#6d1628", img: "https://i.postimg.cc/28m7x3kP/blouse-burgundy.jpg" }  
        ],  
        notes: [  
          "بلوزة مضلعة بلون عنابي أنيق مع ياقة عريضة وأزرار.",  
          "تنسجم مع هوية متجر Glam الشتوية."  
        ]  
      },  
      {  
        id: "sweater-deer",  
        category: "سويترات",  
        name: "سويتر بني منقط بنقشة غزال",  
        price: 155,  
        sizes: ["S", "M", "L", "XL"],  
        colors: [  
          { name: "بني منقط", hex: "#543828", img: "https://i.postimg.cc/8z6q9w2L/sweater-deer.jpg" }  
        ],  
        notes: [  
          "سويتر شتوي دافئ باللون البني المنقط مع نقشة غزال.",  
          "خامة ناعمة ومناسبة لأيام البرد."  
        ]  
      },  
      {  
        id: "sweater-navy-floral",  
        category: "سويترات",  
        name: "سويتر كحلي بياقة عالية وزهور",  
        price: 159,  
        sizes: ["S", "M", "L"],  
        colors: [  
          { name: "كحلي وزهور زرقاء", hex: "#1b2640", img: "https://i.postimg.cc/7L8k3m5P/sweater-floral.jpg" }  
        ],  
        notes: [  
          "سويتر كحلي بياقة عالية ونقشة زهور زرقاء فاتحة.",  
          "دفء مثالي وتفاصيل جذابة للشتاء."  
        ]  
      }  
    ];  
  
    const state = {  
      currentScreen: "screen-splash",  
      previousScreen: "screen-home",  
      selectedCategory: null,  
      selectedProductId: PRODUCTS[0].id,  
      selectedColorIndex: 0,  
      selectedSize: "M",  
      selectedPayment: "مدى",  
      cart: [  
        {  
          productId: "hoodie-plain",  
          name: "هودي شتوي سادة مريح",  
          price: 129,  
          color: "رمادي فاتح",  
          size: "M",  
          qty: 1,  
          img: "https://i.postimg.cc/mD4w8k2B/hoodie-lightgrey.jpg"  
        }  
      ],  
      favorites: ["blouse-burgundy", "sweater-deer"],  
      orders: [],  
      userLabel: "حساب زائر — Glam"  
    };  
  
    const DELIVERY_FEE = 15;  
  
    function showToast(msg) {  
      const el = document.getElementById("toast");  
      el.textContent = msg;  
      el.classList.add("show");  
      clearTimeout(window._toastTimer);  
      window._toastTimer = setTimeout(() => el.classList.remove("show"), 1900);  
    }  
  
    function updateBadges() {  
      const totalQty = state.cart.reduce((sum, item) => sum + item.qty, 0);  
      ["header-cart-count", "cat-cart-count", "detail-cart-count", "nav-cart-badge"].forEach((id) => {  
        const el = document.getElementById(id);  
        if (el) el.textContent = totalQty;  
      });  
      const favLabel = document.getElementById("fav-count-label");  
      if (favLabel) favLabel.textContent = state.favorites.length + " عناصر";  
    }  
  
    function goToScreen(screenId) {  
      if (state.currentScreen === "screen-product" && screenId !== "screen-product") {  
        // عادي  
      } else if (screenId === "screen-product") {  
        state.previousScreen = state.currentScreen;  
      }  
  
      document.querySelectorAll(".screen").forEach((s) => s.classList.remove("active"));  
      const target = document.getElementById(screenId);  
      if (target) target.classList.add("active");  
      state.currentScreen = screenId;  
  
      const nav = document.getElementById("bottom-nav");  
      const showNavScreens = ["screen-home", "screen-categories", "screen-product", "screen-favorites", "screen-checkout", "screen-account"];  
      if (showNavScreens.includes(screenId)) {  
        nav.classList.add("visible");  
      } else {  
        nav.classList.remove("visible");  
      }  
  
      document.querySelectorAll(".nav-tab").forEach((tab) => {  
        tab.classList.toggle("active", tab.dataset.target === screenId);  
      });  
  
      if (screenId === "screen-home") renderHome();  
      if (screenId === "screen-categories") renderCategoriesPage();  
      if (screenId === "screen-product") renderProductDetail();  
      if (screenId === "screen-favorites") renderFavorites();  
      if (screenId === "screen-checkout") renderCheckout();  
      if (screenId === "screen-account") renderAccount();  
  
      updateBadges();  
      window.scrollTo({ top: 0, behavior: "smooth" });  
    }  
  
    function goBackFromProduct() {  
      const backTo = state.previousScreen && state.previousScreen !== "screen-product" ? state.previousScreen : "screen-home";  
      goToScreen(backTo);  
    }  
  
    function handleLoginSubmit(e) {  
      e.preventDefault();  
      const emailInput = e.target.querySelector('input[type="email"]');  
      state.userLabel = emailInput && emailInput.value ? emailInput.value : "عضو Glam";  
      showToast("تم تسجيل الدخول بنجاح");  
      goToScreen("screen-home");  
    }  
  
    function enterAsGuest() {  
      state.userLabel = "حساب زائر — Glam";  
      goToScreen("screen-home");  
    }  
  
    function renderHome() {  
      const strip = document.getElementById("home-cats-strip");  
      strip.innerHTML = CATEGORIES.map((cat) => {  
        const isActive = state.selectedCategory === cat.id;  
        return `  
          <div class="cat-pill ${isActive ? "active" : ""}" onclick="selectCategoryFromHome('${cat.id}')">  
            <span>${cat.name}</span>  
          </div>  
        `;  
      }).join("");  
  
      const resetBtn = document.getElementById("reset-filter-btn");  
      const heading = document.getElementById("home-products-heading");  
      if (state.selectedCategory) {  
        resetBtn.style.display = "inline-block";  
        heading.textContent = "قسم: " + state.selectedCategory;  
      } else {  
        resetBtn.style.display = "none";  
        heading.textContent = "المنتجات الشتوية";  
      }  
  
      renderHomeProducts();  
    }  
  
    function selectCategoryFromHome(catId) {  
      state.selectedCategory = state.selectedCategory === catId ? null : catId;  
      renderHome();  
    }  
  
    function resetCategoryFilter() {  
      state.selectedCategory = null;  
      renderHome();  
    }  
  
    function renderHomeProducts() {  
      const grid = document.getElementById("home-products-grid");  
      const query = (document.getElementById("home-search-input")?.value || "").trim().toLowerCase();  
  
      const filtered = PRODUCTS.filter((p) => {  
        const matchCat = !state.selectedCategory || p.category === state.selectedCategory;  
        const matchSearch = !query || p.name.toLowerCase().includes(query) || p.category.toLowerCase().includes(query);  
        return matchCat && matchSearch;  
      });  
  
      if (!filtered.length) {  
        grid.innerHTML = `<div class="empty-state" style="grid-column: 1 / -1;">لا توجد منتجات مطابقة لبحثك.</div>`;  
        return;  
      }  
  
      grid.innerHTML = filtered.map((p) => {  
        const firstImg = p.colors[0].img;  
        const isFav = state.favorites.includes(p.id);  
        return `  
          <div class="product-card" onclick="openProductDetail('${p.id}')">  
            <button type="button" class="fav-mini-btn" onclick="event.stopPropagation(); toggleFavorite('${p.id}')" title="المفضلة">  
              ${isFav ? "♥" : "♡"}  
            </button>  
            <div class="product-img-wrap">  
              <img src="${firstImg}" alt="${p.name}" onerror="this.src='https://placehold.co/180x180/f7ecee/6d1628?text=Glam'" />  
            </div>  
            <div>  
              <div class="product-cat-tag">${p.category}</div>  
              <div class="product-name">${p.name}</div>  
              <div class="product-bottom">  
                <span class="product-price">${p.price} ر.س</span>  
                <button type="button" class="mini-add-btn" onclick="event.stopPropagation(); quickAddToCart('${p.id}')">+ أضف</button>  
              </div>  
            </div>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function renderCategoriesPage() {  
      const grid = document.getElementById("categories-page-grid");  
      const query = (document.getElementById("cat-search-input")?.value || "").trim().toLowerCase();  
  
      const cats = CATEGORIES.filter((c) => !query || c.name.toLowerCase().includes(query) || c.desc.toLowerCase().includes(query));  
      grid.innerHTML = cats.map((c) => {  
        const count = PRODUCTS.filter((p) => p.category === c.id).length;  
        return `  
          <div class="category-box" onclick="openCategoryInHome('${c.id}')">  
            <img src="${c.thumb}" alt="${c.name}" onerror="this.src='https://placehold.co/150x120/f7ecee/6d1628?text=Glam'" />  
            <h3>${c.name}</h3>  
            <p>${c.desc} (${count})</p>  
          </div>  
        `;  
      }).join("");  
    }  
  
    function openCategoryInHome(catId) {  
      state.selectedCategory = catId;  
      goToScreen("screen-home");  
    }  
  
    function openProductDetail(productId) {  
      state.selectedProductId = productId;  
      state.selectedColorIndex = 0;  
      const prod = PRODUCTS.find((p) => p.id === productId);  
      state.selectedSize = prod && prod.sizes.includes("M") ? "M" : prod.sizes[0];  
      goToScreen("screen-product");  
    }  
  
    function renderProductDetail() {  
      const container = document.getElementById("product-detail-container");  
      const prod = PRODUCTS.find((p) => p.id === state.selectedProductId) || PRODUCTS[0];  
      const activeColor = prod.colors[state.selectedColorIndex] || prod.colors[0];  
      const isFav = state.favorites.includes(prod.id);  
  
      container.innerHTML = `  
        <div class="detail-card">  
          <div class="detail-img-box">  
            <img id="detail-main-img" src="${activeColor.img}" alt="${prod.name}" onerror="this.src='https://placehold.co/260x260/f7ecee/6d1628?text=Glam'" />  
          </div>  
  
          <div class="detail-top-row">  
            <div>  
              <div class="product-cat-tag">${prod.category}</div>  
              <div class="detail-title">${prod.name}</div>  
            </div>  
            <div class="detail-price">${prod.price} ر.س</div>  
          </div>  
  
          <div class="option-block">  
            <span class="option-label">اللون: <strong style="color:var(--burgundy);">${activeColor.name}</strong></span>  
            <div class="colors-list">  
              ${prod.colors.map((col, idx) => `  
                <button  
                  type="button"  
                  class="color-chip ${idx === state.selectedColorIndex ? "selected" : ""}"  
                  onclick="selectProductColor(${idx})"  
                >  
                  <span class="color-dot" style="background:${col.hex};"></span>  
                  <span>${col.name}</span>  
                </button>  
              `).join("")}  
            </div>  
          </div>  
  
          <div class="option-block">  
            <span class="option-label">المقاس:</span>  
            <div class="sizes-list">  
              ${prod.sizes.map((sz) => `  
                <button  
                  type="button"  
                  class="size-btn ${sz === state.selectedSize ? "selected" : ""}"  
                  onclick="selectProductSize('${sz}')"  
                >${sz}</button>  
              `).join("")}  
            </div>  
          </div>  
  
          <ul class="notes-box">  
            ${prod.notes.map((n) => `<li>${n}</li>`).join("")}  
          </ul>  
  
          <div style="display:flex; gap:8px;">  
            <button type="button" class="btn-primary" style="flex:1;" onclick="addSelectedProductToCart()">أضف إلى السلة</button>  
            <button type="button" class="btn-outline" style="width:auto; padding:0 12px;" onclick="toggleFavorite('${prod.id}')">  
              ${isFav ? "♥" : "♡"}  
            </button>  
          </div>  
        </div>  
      `;  
    }  
  
    function selectProductColor(idx) {  
      state.selectedColorIndex = idx;  
      renderProductDetail();  
    }  
  
    function selectProductSize(sz) {  
      state.selectedSize = sz;  
      renderProductDetail();  
    }  
  
    function addSelectedProductToCart() {  
      const prod = PRODUCTS.find((p) => p.id === state.selectedProductId) || PRODUCTS[0];  
      const activeColor = prod.colors[state.selectedColorIndex] || prod.colors[0];  
      pushToCart({  
        productId: prod.id,  
        name: prod.name,  
        price: prod.price,  
        color: activeColor.name,  
        size: state.selectedSize,  
        qty: 1,  
        img: activeColor.img  
      });  
      showToast("تمت إضافة المنتج إلى السلة");  
    }  
  
    function quickAddToCart(productId) {  
      const prod = PRODUCTS.find((p) => p.id === productId);  
      if (!prod) return;  
      const col = prod.colors[0];  
      const sz = prod.sizes.includes("M") ? "M" : prod.sizes[0];  
      pushToCart({  
        productId: prod.id,  
        name: prod.name,  
        price: prod.price,  
        color: col.name,  
        size: sz,  
        qty: 1,  
        img: col.img  
      });  
      showToast("تمت الإضافة إلى السلة");  
    }  
  
    function pushToCart(item) {  
      const existing = state.cart.find(  
        (c) => c.productId === item.productId && c.color === item.color && c.size === item.size  
      );  
      if (existing) {  
        existing.qty += item.qty;  
      } else {  
        state.cart.push(item);  
      }  
      updateBadges();  
    }  
  
    function toggleFavorite(productId) {  
      const idx = state.favorites.indexOf(productId);  
      if (idx > -1) {  
        state.favorites.splice(idx, 1);  
        showToast("تمت الإزالة من المفضلة");  
      } else {  
        state.favorites.push(productId);  
        showToast("تمت الإضافة إلى المفضلة");  
      }  
      updateBadges();  
      if (state.currentScreen === "screen-home") renderHomeProducts();  
      if (state.currentScreen === "screen-favorites") renderFavorites();  
      if (state.currentScreen === "screen-product") renderProductDetail();  
    }  
  
    function renderFavorites() {  
      const grid = document.getElementById("favorites-grid");  
      const favProducts = PRODUCTS.filter((p) => state.favorites.includes(p.id));  
      if (!favProducts.length) {  
        grid.innerHTML = `<div class="empty-state" style="grid-column: 1 / -1;">لا توجد منتجات في المفضلة حالياً.</div>`;  
        return;  
      }  
      grid.innerHTML = favProducts.map((p) => `  
        <div class="product-card" onclick="openProductDetail('${p.id}')">  
          <button type="button" class="fav-mini-btn" onclick="event.stopPropagation(); toggleFavorite('${p.id}')">♥</button>  
          <div class="product-img-wrap">  
            <img src="${p.colors[0].img}" alt="${p.name}" onerror="this.src='https://placehold.co/180x180/f7ecee/6d1628?text=Glam'" />  
          </div>  
          <div>  
            <div class="product-cat-tag">${p.category}</div>  
            <div class="product-name">${p.name}</div>  
            <div class="product-bottom">  
              <span class="product-price">${p.price} ر.س</span>  
              <button type="button" class="mini-add-btn" onclick="event.stopPropagation(); quickAddToCart('${p.id}')">+ أضف</button>  
            </div>  
          </div>  
        </div>  
      `).join("");  
    }  
  
    function renderCheckout() {  
      const container = document.getElementById("checkout-container");  
      if (!state.cart.length) {  
        container.innerHTML = `  
          <div class="empty-state">  
            <p style="margin-bottom:10px;">السلة فارغة حالياً.</p>  
            <button class="btn-primary" style="max-width:190px; margin:0 auto;" onclick="goToScreen('screen-home')">تصفح المنتجات</button>  
          </div>  
        `;  
        return;  
      }  
  
      const subtotal = state.cart.reduce((sum, item) => sum + item.price * item.qty, 0);  
      const total = subtotal + DELIVERY_FEE;  
  
      const itemsHtml = state.cart.map((item, idx) => `  
        <div class="cart-item-card">  
          <img src="${item.img}" alt="${item.name}" onerror="this.src='https://placehold.co/80x80/f7ecee/6d1628?text=Glam'" />  
          <div class="cart-item-info">  
            <div class="cart-item-name">${item.name}</div>  
            <div class="cart-item-meta">اللون: ${item.color} • المقاس: ${item.size}</div>  
            <div class="product-price">${item.price * item.qty} ر.س</div>  
            <div class="qty-controls">  
              <button type="button" class="qty-btn" onclick="changeCartQty(${idx}, -1)">-</button>  
              <span style="font-size:11px; font-weight:700;">${item.qty}</span>  
              <button type="button" class="qty-btn" onclick="changeCartQty(${idx}, 1)">+</button>  
              <button type="button" class="link-btn" style="margin-right:8px; font-size:10px;" onclick="removeCartItem(${idx})">حذف</button>  
            </div>  
          </div>  
        </div>  
      `).join("");  
  
      const payments = ["مدى", "Apple Pay", "بطاقة ائتمانية", "الدفع عند الاستلام"];  
  
      container.innerHTML = `  
        <div style="display:flex; flex-direction:column; gap:8px;">  
          ${itemsHtml}  
        </div>  
  
        <div class="summary-card">  
          <div class="summary-row"><span>المجموع الفرعي:</span><span>${subtotal} ر.س</span></div>  
          <div class="summary-row"><span>رسوم التوصيل:</span><span>${DELIVERY_FEE} ر.س</span></div>  
          <div class="summary-row total"><span>المجموع الكلي:</span><span>${total} ر.س</span></div>  
        </div>  
  
        <form id="checkout-form" class="summary-card" onsubmit="submitOrder(event)">  
          <div class="section-title" style="margin-bottom:8px;">العنوان وبيانات التوصيل</div>  
  
          <div class="field-group">  
            <label class="field-label">الاسم الكامل</label>  
            <input type="text" id="cust-name" class="input-control" placeholder="اكتب اسمك" required />  
          </div>  
  
          <div class="field-group">  
            <label class="field-label">رقم الجوال</label>  
            <input type="tel" id="cust-phone" class="input-control" placeholder="05xxxxxxxx" required />  
          </div>  
  
          <div class="field-group">  
            <label class="field-label">المدينة والحي والشارع</label>  
            <input type="text" id="cust-address" class="input-control" placeholder="مثال: مكة / الجموم — الحي والشارع" required />  
          </div>  
  
          <div class="field-group" style="margin-top:10px;">  
            <label class="field-label">طريقة الدفع</label>  
            <div class="payment-options">  
              ${payments.map((pay) => `  
                <div class="pay-chip ${state.selectedPayment === pay ? "selected" : ""}" onclick="selectPayment('${pay}')">${pay}</div>  
              `).join("")}  
            </div>  
          </div>  
  
          <button type="submit" class="btn-primary" style="margin-top:12px;">تأكيد الطلب (${total} ر.س)</button>  
        </form>  
      `;  
    }  
  
    function changeCartQty(idx, delta) {  
      const item = state.cart[idx];  
      if (!item) return;  
      item.qty += delta;  
      if (item.qty <= 0) state.cart.splice(idx, 1);  
      updateBadges();  
      renderCheckout();  
    }  
  
    function removeCartItem(idx) {  
      state.cart.splice(idx, 1);  
      updateBadges();  
      renderCheckout();  
    }  
  
    function selectPayment(pay) {  
      state.selectedPayment = pay;  
      renderCheckout();  
    }  
  
    function submitOrder(e) {  
      e.preventDefault();  
      const name = document.getElementById("cust-name").value.trim();  
      const address = document.getElementById("cust-address").value.trim();  
      const subtotal = state.cart.reduce((sum, item) => sum + item.price * item.qty, 0);  
      const total = subtotal + DELIVERY_FEE;  
      const orderId = "#GL-" + Math.floor(1000 + Math.random() * 9000);  
  
      state.orders.unshift({  
        id: orderId,  
        name,  
        address,  
        payment: state.selectedPayment,  
        total  
      });  
  
      document.getElementById("confirmed-order-id").textContent = "رقم الطلب: " + orderId;  
      document.getElementById("confirmed-order-summary").textContent =  
        `المستلم: ${name} • العنوان: ${address} • الدفع: ${state.selectedPayment} • الإجمالي: ${total} ر.س`;  
  
      state.cart = [];  
      updateBadges();  
      goToScreen("screen-success");  
    }  
  
    function backToHomeAfterOrder() {  
      state.selectedCategory = null;  
      goToScreen("screen-home");  
    }  
  
    function renderAccount() {  
      document.getElementById("account-user-name").textContent = state.userLabel;  
      const list = document.getElementById("orders-history-list");  
      if (!state.orders.length) {  
        list.textContent = "لا توجد طلبات مسجلة بعد.";  
        return;  
      }  
      list.innerHTML = state.orders.map((o) => `  
        <div style="padding:7px 0; border-bottom:1px solid var(--line);">  
          <strong style="color:var(--burgundy);">${o.id}</strong> — ${o.total} ر.س (${o.payment})<br/>  
          <span>العنوان: ${o.address}</span>  
        </div>  
      `).join("");  
    }  
  
    updateBadges();  
  </script>  
</body>  
</html>  
