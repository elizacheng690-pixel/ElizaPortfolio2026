<!DOCTYPE html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ELIZA CHENG | 鄭皓詩 - 商業廣告設計與跨媒體作品集</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Inter & Noto Sans TC -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Serif+TC:wght@400;600;700&family=Noto+Sans+TC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
                        serif: ['Noto Serif TC', 'serif'],
                    },
                    colors: {
                        brand: {
                            gold: '#C5A880',
                            goldDark: '#A68B62',
                            dark: '#141414',
                            charcoal: '#1E1E1E',
                            cream: '#FAF9F6',
                            clay: '#D47E6A'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: rgba(0,0,0,0.05);
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: rgba(197, 168, 128, 0.4);
            border-radius: 3px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: rgba(197, 168, 128, 0.7);
        }
        /* Page Theme Overrides based on palette selection */
        .theme-red { --accent-color: #D32F2F; --accent-light: #FFEBEE; }
        .theme-yellow { --accent-color: #FBC02D; --accent-light: #FFFDE7; }
        .theme-green { --accent-color: #388E3C; --accent-light: #E8F5E9; }
        .theme-white { --accent-color: #757575; --accent-light: #F5F5F5; }
        .theme-black { --accent-color: #212121; --accent-light: #ECEFF1; }
        
        /* Shimmer effect for AI loading */
        .shimmer {
            background: linear-gradient(90deg, #f3f3f3 25%, #e5e5e5 50%, #f3f3f3 75%);
            background-size: 200% 100%;
            animation: loading-shimmer 1.5s infinite;
        }
        @keyframes loading-shimmer {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }
    </style>
</head>
<body class="bg-brand-cream text-brand-dark font-sans transition-colors duration-500 custom-scrollbar overflow-x-hidden">

<script>
    // Custom notification state helper
    function showToast(message) {
        const toast = document.getElementById('toast');
        const toastMsg = document.getElementById('toast-msg');
        toastMsg.innerText = message;
        toast.classList.remove('translate-y-24', 'opacity-0');
        toast.classList.add('translate-y-0', 'opacity-100');
        setTimeout(() => {
            toast.classList.add('translate-y-24', 'opacity-0');
            toast.classList.remove('translate-y-0', 'opacity-100');
        }, 3000);
    }

    // Clipboard copy tool
    function copyToClipboard(text, elementId) {
        const input = document.createElement('input');
        input.setAttribute('value', text);
        document.body.appendChild(input);
        input.select();
        const result = document.execCommand('copy');
        document.body.removeChild(input);
        
        showToast(`已成功複製: ${text}`);
        
        // Add visual micro-feedback to button
        const btn = document.getElementById(elementId);
        if (btn) {
            const originalHTML = btn.innerHTML;
            btn.innerHTML = '<i class="fa-solid fa-check text-green-500 mr-2"></i>已複製';
            setTimeout(() => {
                btn.innerHTML = originalHTML;
            }, 1500);
        }
    }
</script>

<!-- Toast System -->
<div id="toast" class="fixed bottom-6 right-6 z-50 bg-brand-dark text-white border border-brand-gold px-6 py-3 rounded-full shadow-2xl flex items-center gap-3 transition-all duration-300 transform translate-y-24 opacity-0">
    <span class="w-2 h-2 rounded-full bg-brand-gold animate-ping"></span>
    <span id="toast-msg" class="text-sm tracking-wider">訊息提示</span>
</div>

<header class="fixed top-0 left-0 w-full z-40 bg-brand-cream/90 backdrop-blur-md border-b border-brand-gold/10 px-4 md:px-8 py-4 transition-all duration-300">
    <div class="max-w-7xl mx-auto flex justify-between items-center">
        <!-- Logo -->
        <a href="#" class="flex flex-col">
            <span class="font-serif text-xl tracking-widest font-bold text-brand-dark">ELIZA CHENG</span>
            <span class="text-[9px] tracking-[0.25em] text-brand-gold uppercase font-medium">Commercial Design / Portfolio</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm tracking-widest font-medium">
            <a href="#about" class="hover:text-brand-gold transition-colors">關於我 ABOUT</a>
            <a href="#expertise" class="hover:text-brand-gold transition-colors">專長領域 EXPERTISE</a>
            <a href="#portfolio" class="hover:text-brand-gold transition-colors">精選作品 WORK</a>
            <a href="#playground" class="hover:text-brand-gold transition-colors">互動實驗室 LAB</a>
            <a href="#contact" class="hover:text-brand-gold transition-colors">聯絡諮詢 CONTACT</a>
        </nav>

        <!-- Right Side Controls -->
        <div class="flex items-center gap-4">
            <!-- Fast Palette Swapper inspired by "食色幸也" -->
            <div class="hidden sm:flex items-center gap-1.5 bg-white/60 p-1.5 rounded-full border border-brand-gold/20">
                <span class="text-[10px] text-brand-gold font-bold px-2">食色體驗:</span>
                <button onclick="changeSiteColor('red', '#D47E6A')" class="w-4 h-4 rounded-full bg-[#D47E6A] border border-white hover:scale-125 transition-transform" title="櫻桃紅-補氣血"></button>
                <button onclick="changeSiteColor('yellow', '#E2B258')" class="w-4 h-4 rounded-full bg-[#E2B258] border border-white hover:scale-125 transition-transform" title="明黃-健脾胃"></button>
                <button onclick="changeSiteColor('green', '#6A9E7A')" class="w-4 h-4 rounded-full bg-[#6A9E7A] border border-white hover:scale-125 transition-transform" title="竹翠綠-養肝目"></button>
                <button onclick="changeSiteColor('white', '#DCD6CD')" class="w-4 h-4 rounded-full bg-[#DCD6CD] border border-white hover:scale-125 transition-transform" title="山藥白-潤肺燥"></button>
                <button onclick="changeSiteColor('black', '#3D3D3F')" class="w-4 h-4 rounded-full bg-[#3D3D3F] border border-white hover:scale-125 transition-transform" title="烏豆黑-補強腎"></button>
                <button onclick="resetSiteColor()" class="w-4 h-4 rounded-full flex items-center justify-center text-[8px] bg-brand-gold text-white hover:scale-125 transition-transform" title="恢復預設配色"><i class="fa-solid fa-rotate-left"></i></button>
            </div>

            <!-- Mobile Menu Toggle -->
            <button onclick="toggleMobileMenu()" class="md:hidden text-brand-dark p-2 hover:text-brand-gold">
                <i id="menu-icon" class="fa-solid fa-bars text-xl"></i>
            </button>
        </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-menu" class="hidden md:hidden absolute top-full left-0 w-full bg-brand-cream border-b border-brand-gold/20 shadow-xl flex-col px-6 py-6 gap-4 text-center tracking-widest font-medium transition-all duration-300">
        <a href="#about" onclick="toggleMobileMenu()" class="block py-2 hover:text-brand-gold">關於我 ABOUT</a>
        <a href="#expertise" onclick="toggleMobileMenu()" class="block py-2 hover:text-brand-gold">專長領域 EXPERTISE</a>
        <a href="#portfolio" onclick="toggleMobileMenu()" class="block py-2 hover:text-brand-gold">精選作品 WORK</a>
        <a href="#playground" onclick="toggleMobileMenu()" class="block py-2 hover:text-brand-gold">互動實驗室 LAB</a>
        <a href="#contact" onclick="toggleMobileMenu()" class="block py-2 hover:text-brand-gold">聯絡諮詢 CONTACT</a>
        <div class="flex items-center justify-center gap-2 border-t border-brand-gold/20 pt-4">
            <span class="text-xs text-brand-gold">食色生活調色:</span>
            <button onclick="changeSiteColor('red', '#D47E6A')" class="w-5 h-5 rounded-full bg-[#D47E6A] border border-white"></button>
            <button onclick="changeSiteColor('yellow', '#E2B258')" class="w-5 h-5 rounded-full bg-[#E2B258] border border-white"></button>
            <button onclick="changeSiteColor('green', '#6A9E7A')" class="w-5 h-5 rounded-full bg-[#6A9E7A] border border-white"></button>
            <button onclick="changeSiteColor('white', '#DCD6CD')" class="w-5 h-5 rounded-full bg-[#DCD6CD] border border-white"></button>
            <button onclick="changeSiteColor('black', '#3D3D3F')" class="w-5 h-5 rounded-full bg-[#3D3D3F] border border-white"></button>
        </div>
    </div>
</header>

<script>
    function toggleMobileMenu() {
        const menu = document.getElementById('mobile-menu');
        const icon = document.getElementById('menu-icon');
        menu.classList.toggle('hidden');
        menu.classList.toggle('flex');
        if (menu.classList.contains('hidden')) {
            icon.className = 'fa-solid fa-bars text-xl';
        } else {
            icon.className = 'fa-solid fa-xmark text-xl';
        }
    }

    let activeThemeColor = null;
    function changeSiteColor(name, hex) {
        document.body.style.setProperty('--accent-color', hex);
        activeThemeColor = hex;
        showToast(`已套用《食色幸也》主視覺色彩：${hex}`);
        
        // Dynamic update visual styling on key elements
        const elementsToColor = document.querySelectorAll('.dynamic-accent-bg');
        elementsToColor.forEach(el => el.style.backgroundColor = hex);
        const textToColor = document.querySelectorAll('.dynamic-accent-text');
        textToColor.forEach(el => el.style.color = hex);
        const borderToColor = document.querySelectorAll('.dynamic-accent-border');
        borderToColor.forEach(el => el.style.borderColor = hex);
    }

    function resetSiteColor() {
        document.body.style.removeProperty('--accent-color');
        activeThemeColor = null;
        showToast('已回復品牌原創極簡奢華調');
        
        const elementsToColor = document.querySelectorAll('.dynamic-accent-bg');
        elementsToColor.forEach(el => el.style.backgroundColor = '#C5A880');
        const textToColor = document.querySelectorAll('.dynamic-accent-text');
        textToColor.forEach(el => el.style.color = '#C5A880');
        const borderToColor = document.querySelectorAll('.dynamic-accent-border');
        borderToColor.forEach(el => el.style.borderColor = '#C5A880');
    }
</script>

<section class="relative min-h-screen flex items-center justify-center pt-24 px-4 sm:px-8 bg-gradient-to-b from-brand-cream via-brand-cream to-white overflow-hidden">
    <!-- Abstract background grid art representing architectural lines -->
    <div class="absolute inset-0 opacity-[0.03] pointer-events-none">
        <svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
            <defs>
                <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
                    <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#C5A880" stroke-width="1"/>
                </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#grid)" />
        </svg>
    </div>

    <!-- Soft artistic glowing circles representing her Five Colors concept -->
    <div class="absolute -top-12 -left-12 w-96 h-96 bg-[#D47E6A]/5 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute bottom-12 -right-12 w-96 h-96 bg-[#E2B258]/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center relative z-10 w-full py-12">
        <!-- Text introduction -->
        <div class="lg:col-span-7 flex flex-col items-start gap-6 text-left">
            <div class="inline-flex items-center gap-2 bg-brand-gold/10 border border-brand-gold/20 px-3 py-1.5 rounded-full">
                <span class="w-2 h-2 rounded-full bg-brand-gold animate-pulse"></span>
                <span class="text-xs tracking-[0.2em] uppercase text-brand-goldDark font-bold">平面廣告與影音整合專家</span>
            </div>
            
            <h1 class="font-serif text-4xl sm:text-5xl md:text-6xl tracking-wider text-brand-dark leading-tight">
                鄭皓詩 <span class="text-brand-gold text-3xl sm:text-4xl md:text-5xl font-sans font-light">ELIZA CHENG</span>
            </h1>

            <p class="font-serif text-lg sm:text-xl md:text-2xl italic text-gray-500 font-light leading-relaxed">
                "身為具備豐富實務經驗的平面廣告設計師，我致力於將創意轉化為兼具商用價值的視覺方案。"
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 border-l-2 border-brand-gold pl-6 py-2 my-2 text-sm text-gray-600">
                <div>
                    <span class="block font-bold text-brand-dark">台灣銘傳大學</span>
                    <span class="text-xs">商業設計學士 · 金點概念入圍</span>
                </div>
                <div>
                    <span class="block font-bold text-brand-dark">跨媒介整合</span>
                    <span class="text-xs">線上社群廣告 · 品牌視覺延展</span>
                </div>
                <div>
                    <span class="block font-bold text-brand-dark">印刷量產實務</span>
                    <span class="text-xs">精緻結構刀模 · 高階工藝適配</span>
                </div>
            </div>

            <div class="flex flex-wrap gap-4 mt-4">
                <a href="#portfolio" class="dynamic-accent-bg bg-brand-gold hover:bg-brand-goldDark text-white px-8 py-3.5 rounded-full tracking-widest font-medium text-sm transition-all shadow-lg shadow-brand-gold/10 flex items-center gap-2">
                    瀏覽精選專案 <i class="fa-solid fa-arrow-right-long"></i>
                </a>
                <a href="#contact" class="border border-brand-dark/20 hover:border-brand-gold px-8 py-3.5 rounded-full tracking-widest font-medium text-sm transition-all flex items-center gap-2">
                    聯絡我 CONTACT
                </a>
            </div>
        </div>

        <!-- Interactive designer frame container (Stylized Avatar representation) -->
        <div class="lg:col-span-5 flex justify-center relative">
            <div class="relative w-80 h-[28rem] rounded-[2rem] overflow-hidden shadow-2xl border border-brand-gold/20 bg-white p-4 group">
                <!-- Golden inner luxury border -->
                <div class="absolute inset-2 border border-brand-gold/30 rounded-[1.5rem] pointer-events-none z-20 transition-all group-hover:scale-[0.98]"></div>
                
                <!-- Avatar visual simulation inside standard frame -->
                <div class="w-full h-full rounded-[1.3rem] overflow-hidden relative bg-[#F4F3EF] flex flex-col items-center justify-between py-12 px-6">
                    <!-- Premium visual decoration patterns -->
                    <div class="absolute top-4 right-4 flex flex-col gap-1 text-[8px] text-brand-gold font-mono tracking-widest uppercase">
                        <span>EST. 1998</span>
                        <span>06 / 06</span>
                    </div>

                    <!-- Vector representation of Eliza with her camera/design vibe -->
                    <div class="w-48 h-48 rounded-full bg-white shadow-lg border border-brand-gold/10 flex items-center justify-center overflow-hidden relative my-auto">
                        <svg class="w-40 h-40 text-brand-gold animate-pulse opacity-80" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="50" cy="40" r="22" fill="#E8E5DF"/>
                            <path d="M50 18C37.8 18 28 27.8 28 40C28 45.4 30 50.4 33.2 54.2C33.3 54.4 40.5 59.8 45 61.2C44.4 56.4 46.8 55.4 48 54L52 54C53.2 55.4 55.6 56.4 55 61.2C59.5 59.8 66.7 54.4 66.8 54.2C70 50.4 72 45.4 72 40C72 27.8 62.2 18 50 18Z" fill="#3A3937"/>
                            <path d="M15 85C15 70 30 63 50 63C70 63 85 70 85 85" stroke="#3A3937" stroke-width="4" stroke-linecap="round"/>
                        </svg>
                        <div class="absolute inset-0 bg-gradient-to-t from-brand-cream/80 via-transparent to-transparent"></div>
                    </div>

                    <!-- Profile short tags -->
                    <div class="text-center z-10 w-full">
                        <h3 class="font-serif text-lg tracking-wider font-bold">鄭皓詩 ELIZA CHENG</h3>
                        <p class="text-xs text-brand-gold font-medium tracking-widest uppercase mt-1">Ming Chuan University Commercial Design</p>
                        
                        <div class="flex justify-center gap-2 mt-4 text-xs">
                            <span class="bg-[#D47E6A]/10 text-[#D47E6A] px-2.5 py-1 rounded-full font-bold">品牌</span>
                            <span class="bg-[#E2B258]/10 text-[#E2B258] px-2.5 py-1 rounded-full font-bold">動態影像</span>
                            <span class="bg-[#6A9E7A]/10 text-[#6A9E7A] px-2.5 py-1 rounded-full font-bold">包裝結構</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Absolute decorative visual card mimicking hotel tickets -->
            <div class="absolute -bottom-6 -left-6 bg-brand-dark text-white p-5 rounded-2xl shadow-2xl border border-brand-gold/30 hidden sm:flex flex-col gap-2 max-w-xs transform hover:rotate-2 transition-transform">
                <div class="flex justify-between items-center border-b border-brand-gold/30 pb-2">
                    <span class="text-[9px] text-brand-gold uppercase tracking-widest font-mono">ADMIT ONE · PASS</span>
                    <i class="fa-solid fa-crown text-brand-gold text-xs"></i>
                </div>
                <div class="text-left py-1">
                    <p class="text-xs text-gray-400">Collaborator Brandings</p>
                    <p class="font-serif text-sm tracking-wide text-white font-medium">JW Marriott · The Ritz-Carlton</p>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-24 px-4 sm:px-8 bg-white border-y border-brand-gold/10">
    <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
            <span class="text-xs uppercase tracking-[0.3em] text-brand-gold font-bold">CURRICULUM VITAE</span>
            <h2 class="font-serif text-3xl sm:text-4xl tracking-wider text-brand-dark mt-2 font-bold">關於我 & 專業背景</h2>
            <div class="w-12 h-0.5 bg-brand-gold mx-auto mt-4"></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Block: Core narrative and education -->
            <div class="lg:col-span-7 flex flex-col gap-6 text-left">
                <h3 class="font-serif text-2xl tracking-wide text-brand-dark font-bold">鄭皓詩 ELIZA CHENG</h3>
                
                <p class="text-gray-600 leading-relaxed text-base">
                    畢業於台灣銘傳大學商業設計系。身為具備實務經驗的平面廣告設計師，我擁有強烈的責任感與獨立處事能力，擅長跨團隊溝通與人際協調。求學期間表現優秀，曾入圍金點新秀獎等新銳設計獎項；步入職場後積累了紮實的商業設計實務經驗，並同步拓展了網站建置與跨媒體短影音剪輯的全面實戰能力。憑藉敏銳的美學觸覺與豐富的想像力，我致力於將創意轉化為兼具商用價值的視覺方案。
                </p>

                <!-- Interactive Education Cards -->
                <div class="flex flex-col gap-4 mt-4">
                    <h4 class="text-xs uppercase tracking-widest text-brand-gold font-bold border-b border-brand-gold/20 pb-2">學歷與經歷軌跡 EDUCATION</h4>
                    
                    <div class="relative pl-6 border-l border-brand-gold/30 flex flex-col gap-6">
                        <!-- Edu Block 1 -->
                        <div class="relative">
                            <span class="absolute -left-[1.85rem] top-1 w-3 h-3 rounded-full bg-brand-gold border-2 border-white"></span>
                            <div class="flex flex-wrap justify-between items-center text-sm">
                                <span class="font-bold text-brand-dark">台灣銘傳大學 (MCU 台灣桃園校區)</span>
                                <span class="text-xs text-brand-goldDark font-semibold">09/2016 - 05/2020</span>
                            </div>
                            <p class="text-xs text-gray-500 mt-1">商業設計學士學位 Bachelor of Arts in Commercial Design</p>
                            <span class="inline-block bg-brand-gold/10 text-brand-goldDark text-[10px] px-2 py-0.5 rounded mt-2"><i class="fa-solid fa-award mr-1"></i> 入圍金點新秀概念設計獎</span>
                        </div>

                        <!-- Edu Block 2 -->
                        <div class="relative">
                            <span class="absolute -left-[1.85rem] top-1 w-3 h-3 rounded-full bg-brand-gold border-2 border-white"></span>
                            <div class="flex flex-wrap justify-between items-center text-sm">
                                <span class="font-bold text-brand-dark">嶺南衡怡紀念中學 (Lingnan Hang Yee)</span>
                                <span class="text-xs text-brand-goldDark font-semibold">09/2010 - 07/2016</span>
                            </div>
                            <p class="text-xs text-gray-500 mt-1">完成中學教育及香港中學文憑考試 (HKDSE)</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Info Block: Interactive skills chart and contacts -->
            <div class="lg:col-span-5 bg-brand-cream/50 p-6 sm:p-8 rounded-3xl border border-brand-gold/10 flex flex-col gap-6 text-left">
                <h3 class="font-serif text-xl tracking-wide font-bold">專業技能 & 軟體 KEY SKILLS</h3>

                <!-- Skill list with responsive meter bar -->
                <div class="flex flex-col gap-4">
                    <!-- Skill Item -->
                    <div>
                        <div class="flex justify-between text-xs font-bold text-brand-dark mb-1">
                            <span>Illustrator / InDesign</span>
                            <span>95%</span>
                        </div>
                        <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
                            <div class="dynamic-accent-bg h-full bg-brand-gold rounded-full" style="width: 95%"></div>
                        </div>
                    </div>

                    <!-- Skill Item -->
                    <div>
                        <div class="flex justify-between text-xs font-bold text-brand-dark mb-1">
                            <span>Photoshop / Lightroom</span>
                            <span>90%</span>
                        </div>
                        <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
                            <div class="dynamic-accent-bg h-full bg-brand-gold rounded-full" style="width: 90%"></div>
                        </div>
                    </div>

                    <!-- Skill Item -->
                    <div>
                        <div class="flex justify-between text-xs font-bold text-brand-dark mb-1">
                            <span>Premiere Pro / After Effects</span>
                            <span>85%</span>
                        </div>
                        <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
                            <div class="dynamic-accent-bg h-full bg-brand-gold rounded-full" style="width: 85%"></div>
                        </div>
                    </div>

                    <!-- Skill Item -->
                    <div>
                        <div class="flex justify-between text-xs font-bold text-brand-dark mb-1">
                            <span>商業包裝刀模與印刷實務</span>
                            <span>90%</span>
                        </div>
                        <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
                            <div class="dynamic-accent-bg h-full bg-brand-gold rounded-full" style="width: 90%"></div>
                        </div>
                    </div>

                    <!-- Skill Item -->
                    <div>
                        <div class="flex justify-between text-xs font-bold text-brand-dark mb-1">
                            <span>網頁建置與排版施工</span>
                            <span>80%</span>
                        </div>
                        <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
                            <div class="dynamic-accent-bg h-full bg-brand-gold rounded-full" style="width: 80%"></div>
                        </div>
                    </div>
                </div>

                <!-- Extra Tags list -->
                <div class="border-t border-brand-gold/10 pt-4 flex flex-col gap-2">
                    <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">其餘整合工具 TOOLS</span>
                    <div class="flex flex-wrap gap-2 text-xs">
                        <span class="bg-white px-3 py-1.5 rounded-full border border-brand-gold/10 font-medium">中英文打字</span>
                        <span class="bg-white px-3 py-1.5 rounded-full border border-brand-gold/10 font-medium">商業與美食攝影</span>
                        <span class="bg-white px-3 py-1.5 rounded-full border border-brand-gold/10 font-medium">短影音後期企劃</span>
                        <span class="bg-white px-3 py-1.5 rounded-full border border-brand-gold/10 font-medium">MS Word / PPT / Excel</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="expertise" class="py-24 px-4 sm:px-8 bg-brand-cream/30">
    <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
            <span class="text-xs uppercase tracking-[0.3em] text-brand-gold font-bold">AREAS OF EXPERTISE</span>
            <h2 class="font-serif text-3xl sm:text-4xl tracking-wider text-brand-dark mt-2 font-bold">三大核心專長</h2>
            <div class="w-12 h-0.5 bg-brand-gold mx-auto mt-4"></div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Card 1 -->
            <div class="bg-white p-8 rounded-3xl border border-brand-gold/10 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2 flex flex-col gap-4 text-left group">
                <div class="w-12 h-12 rounded-2xl bg-brand-gold/10 flex items-center justify-center text-brand-gold text-xl transition-all group-hover:bg-brand-gold group-hover:text-white">
                    <i class="fa-solid fa-gem"></i>
                </div>
                <h3 class="font-serif text-xl tracking-wide font-bold text-brand-dark">品牌識別與整合傳播</h3>
                <p class="text-sm text-gray-500 leading-relaxed">
                    精準解讀品牌規範，從零構思建立鮮明、具備高辨識度的企業形象。曾服務 JW Marriott、Ritz-Carlton 等五星級酒店，為線上數位廣告和線下實體物料建構奢華體驗。
                </p>
                <span class="text-xs font-bold text-brand-gold mt-auto inline-flex items-center gap-1">
                    細節包含：數位海報 · 社交媒體 Feed 流 · 多尺寸適配
                </span>
            </div>

            <!-- Card 2 -->
            <div class="bg-white p-8 rounded-3xl border border-brand-gold/10 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2 flex flex-col gap-4 text-left group">
                <div class="w-12 h-12 rounded-2xl bg-[#D47E6A]/10 flex items-center justify-center text-[#D47E6A] text-xl transition-all group-hover:bg-[#D47E6A] group-hover:text-white">
                    <i class="fa-solid fa-clapperboard"></i>
                </div>
                <h3 class="font-serif text-xl tracking-wide font-bold text-brand-dark">影音企劃與後期製作</h3>
                <p class="text-sm text-gray-500 leading-relaxed">
                    具備從分鏡腳本構思、現場拍攝到後期精修剪輯的全流程能力。專精於 IG Reels、短片創作，精準拿捏黃金 3 秒與音樂卡點，重塑電影感色調，達到高導流轉化。
                </p>
                <span class="text-xs font-bold text-[#D47E6A] mt-auto inline-flex items-center gap-1">
                    細節包含：微距食材特寫 · 音效沉浸感 · 安全區域控管
                </span>
            </div>

            <!-- Card 3 -->
            <div class="bg-white p-8 rounded-3xl border border-brand-gold/10 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2 flex flex-col gap-4 text-left group">
                <div class="w-12 h-12 rounded-2xl bg-[#6A9E7A]/10 flex items-center justify-center text-[#6A9E7A] text-xl transition-all group-hover:bg-[#6A9E7A] group-hover:text-white">
                    <i class="fa-solid fa-box"></i>
                </div>
                <h3 class="font-serif text-xl tracking-wide font-bold text-brand-dark">包裝結構與高階印刷</h3>
                <p class="text-sm text-gray-500 leading-relaxed">
                    精通實體包裝結構設計，完美融合包裝美感與量產印刷工藝。對特殊紙張吸墨性、特種燙金工藝有深刻理解，讓每一次開箱體驗都成為充滿儀式感的藝術對話。
                </p>
                <span class="text-xs font-bold text-[#6A9E7A] mt-auto inline-flex items-center gap-1">
                    細節包含：客製化刀模 · 仿生旋轉疊紙盒 · 紙材觸摸策劃
                </span>
            </div>
        </div>
    </div>
</section>

<section id="portfolio" class="py-24 px-4 sm:px-8 bg-white">
    <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-12">
            <span class="text-xs uppercase tracking-[0.3em] text-brand-gold font-bold">SELECTED WORKS</span>
            <h2 class="font-serif text-3xl sm:text-4xl tracking-wider text-brand-dark mt-2 font-bold">精選專案作品集</h2>
            <div class="w-12 h-0.5 bg-brand-gold mx-auto mt-4"></div>
        </div>

        <!-- Filter Controls -->
        <div class="flex flex-wrap justify-center gap-2 mb-12 text-sm font-medium tracking-widest">
            <button onclick="filterPortfolio('all')" id="btn-all" class="portfolio-filter-btn px-6 py-2 rounded-full border border-brand-dark bg-brand-dark text-white transition-all">全部作品 ALL</button>
            <button onclick="filterPortfolio('brand')" id="btn-brand" class="portfolio-filter-btn px-6 py-2 rounded-full border border-brand-gold/20 text-gray-600 hover:border-brand-gold transition-all">品牌與商業設計 BRAND</button>
            <button onclick="filterPortfolio('digital')" id="btn-digital" class="portfolio-filter-btn px-6 py-2 rounded-full border border-brand-gold/20 text-gray-600 hover:border-brand-gold transition-all">動態與數位媒體 DIGITAL</button>
            <button onclick="filterPortfolio('packaging')" id="btn-packaging" class="portfolio-filter-btn px-6 py-2 rounded-full border border-brand-gold/20 text-gray-600 hover:border-brand-gold transition-all">包裝與印刷實務 PRINT</button>
        </div>

        <!-- Portfolio Cards Grid -->
        <div id="portfolio-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Project 1: JW Marriott -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="澳門JW萬豪酒店" data-cat="品牌與商業設計" data-desc="為頂級五星酒店旗下餐飲建立的跨媒體數位行銷整合方案，包含賀歲新春、情人節與聖誕多尺寸宣傳系統。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <!-- Geometric SVG Art representing Luxury Hotel Pattern -->
                    <svg class="absolute inset-0 w-full h-full opacity-30" viewBox="0 0 100 100" preserveAspectRatio="none">
                        <path d="M0 0 L50 100 L100 0 Z" fill="#C5A880"/>
                        <circle cx="50" cy="50" r="30" stroke="#C5A880" stroke-width="0.5" fill="none"/>
                    </svg>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">JW MARRIOTT</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">萬豪酒店廣告整合</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">澳門JW萬豪酒店</span>
                        <span class="text-gray-400">數位海報 / 手工禮盒</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">不使用傳統紅綠配色，改用淡金、深蘇格蘭紋等美學，提煉品牌高貴底蘊。</p>
                    <button onclick="openDrawer('jw')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 2: Ritz-Carlton -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="澳門麗思卡爾頓" data-cat="品牌與商業設計" data-desc="專門針對米其林頂級粵菜食府麗軒及旗下餐飲水療，打造的長期全媒介暗金尊榮視覺宣傳矩陣。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <svg class="absolute inset-0 w-full h-full opacity-20" viewBox="0 0 100 100" preserveAspectRatio="none">
                        <rect x="10" y="10" width="80" height="80" stroke="#C5A880" stroke-width="1" fill="none"/>
                        <line x1="10" y1="10" x2="90" y2="90" stroke="#C5A880" stroke-width="0.5"/>
                    </svg>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">THE RITZ-CARLTON</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">麗思卡爾頓全矩陣宣傳</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">澳門麗思卡爾頓</span>
                        <span class="text-gray-400">雙語花體 / 實體券</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">立體石刻雕花與精緻金屬漸層字體，展現古典與現代奢華的絕妙呼應。</p>
                    <button onclick="openDrawer('ritz')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 3: SJM Resorts -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="澳娛綜合度假股份公司" data-cat="品牌與商業設計" data-desc="為新葡京及上葡京綜合度假村建立的長版網頁、線上廣告海報及實體印刷推廣矩陣。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <svg class="absolute inset-0 w-full h-full opacity-30" viewBox="0 0 100 100" preserveAspectRatio="none">
                        <polygon points="50,15 90,85 10,85" stroke="#C5A880" stroke-width="0.5" fill="none"/>
                    </svg>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">SJM RESORTS</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">澳娛綜合度假視覺系統</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">澳娛綜合 SJM</span>
                        <span class="text-gray-400">長版落地頁 / 聯名行銷</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">包含「冬日森動樂園」Snoopy 主題聯名，結合奢華風與卡通元素的優雅平衡。</p>
                    <button onclick="openDrawer('sjm')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 4: Karl Lagerfeld -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="澳門卡爾拉格斐奢華酒店" data-cat="品牌與商業設計" data-desc="結合不對稱弧線與實景攝影切割，展現Karl親自操刀酒店的前衛風尚住宿特惠視覺。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <div class="absolute inset-0 bg-gradient-to-tr from-black to-brand-charcoal"></div>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">THE KARL LAGERFELD</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">時尚巨擘度假套票</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">THE KARL LAGERFELD</span>
                        <span class="text-gray-400">不對稱分屏 / 奢華正紅</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">不對稱弧形切分與大膽的前衛正紅，將大師的前衛空間感精準搬上數位螢幕。</p>
                    <button onclick="openDrawer('karl')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 5: Fresh food makes me colorful -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="食色幸也" data-cat="品牌與商業設計" data-desc="入圍金點新秀的五色食材生活食療指南，將紅黃綠白黑結合 33 種特殊紙材製作出震撼的食療百科。">
                <div class="h-56 bg-[#FAF9F6] relative overflow-hidden flex items-center justify-center border-b border-brand-gold/10">
                    <div class="absolute inset-0 flex items-center justify-center gap-1">
                        <div class="w-8 h-24 rounded-full bg-[#D47E6A] transform -rotate-12"></div>
                        <div class="w-8 h-24 rounded-full bg-[#E2B258] transform -rotate-12"></div>
                        <div class="w-8 h-24 rounded-full bg-[#6A9E7A] transform -rotate-12"></div>
                        <div class="w-8 h-24 rounded-full bg-[#DCD6CD] transform -rotate-12"></div>
                        <div class="w-8 h-24 rounded-full bg-[#3D3D3F] transform -rotate-12"></div>
                    </div>
                    <div class="z-10 text-center bg-white/90 backdrop-blur-sm p-4 rounded-xl border border-brand-gold/20 shadow">
                        <span class="text-[10px] uppercase tracking-widest text-[#D47E6A] font-bold">入圍金點新秀獎</span>
                        <h4 class="font-serif text-lg tracking-wide font-bold text-brand-dark">食色幸也 · 藝術食療</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-[#D47E6A] font-bold">食色幸也</span>
                        <span class="text-gray-400">五冊食材書 / 症狀便當</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">利用「五色飲食」理論，搭配CIE色票、溫柔隱喻標語與IG，推展全新健康實驗。</p>
                    <button onclick="openDrawer('food')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 6: I'M MEME x 蜷川實花 -->
            <div class="portfolio-card brand bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="I'M MEME x 蜷川實花" data-cat="品牌與商業設計" data-desc="跨界聯名彩妝視覺，大膽嘗試將大師極具張力的高飽和花卉與極簡品牌結合。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <div class="absolute inset-0 bg-gradient-to-r from-purple-800 via-pink-700 to-red-600 opacity-60"></div>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-pink-300 font-bold">I'M MEME × NINAGAWA MIKA</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">跨界聯名彩妝視覺</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-pink-600 font-bold">跨界聯名</span>
                        <span class="text-gray-400">壓克力展櫃 / 彩妝包裝</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">融通超高飽和迷幻花卉與極簡透明壓克力陳列道具，引發美妝收藏話題。</p>
                    <button onclick="openDrawer('meme')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 7: GastroNomads -->
            <div class="portfolio-card digital bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="GastroNomads Short Videos" data-cat="動態與數位媒體" data-desc="高吸睛與高轉化率的精緻美食餐飲推廣短影片，適用於IG Reels & FB影音平台。">
                <div class="h-56 bg-brand-charcoal relative overflow-hidden flex items-center justify-center">
                    <div class="absolute w-12 h-12 rounded-full border border-brand-gold flex items-center justify-center text-brand-gold bg-white/10 animate-bounce">
                        <i class="fa-solid fa-play"></i>
                    </div>
                    <div class="absolute bottom-4 left-4 text-left text-white z-10">
                        <span class="text-[10px] text-brand-gold font-mono tracking-widest uppercase">INSTAGRAM REELS</span>
                        <h4 class="font-serif text-lg tracking-wide">GastroNomads 奢華美食短片</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">GastroNomads</span>
                        <span class="text-gray-400">Reels 影音 / 電影調色</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">運用極致微距特寫、烹飪滋滋聲效，並控制字幕安全區，開闢高轉換率流量。</p>
                    <button onclick="openDrawer('video')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 8: Viking Mortgages -->
            <div class="portfolio-card digital bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="Viking Mortgages Web UI" data-cat="動態與數位媒體" data-desc="為保險諮詢機構建構的WordPress響應式網頁介面。以極簡、冷靜的灰藍留白奠定高度信任感。">
                <div class="h-56 bg-slate-900 relative overflow-hidden flex items-center justify-center p-4">
                    <div class="w-full h-full bg-slate-800 rounded-lg border border-slate-700 p-2 flex flex-col gap-2">
                        <div class="flex gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-red-500"></span>
                            <span class="w-2 h-2 rounded-full bg-yellow-500"></span>
                            <span class="w-2 h-2 rounded-full bg-green-500"></span>
                        </div>
                        <div class="h-10 w-24 bg-slate-700/50 rounded mt-2"></div>
                        <div class="h-4 w-3/4 bg-slate-700/50 rounded"></div>
                        <div class="h-4 w-1/2 bg-slate-700/50 rounded"></div>
                    </div>
                    <div class="absolute inset-0 bg-brand-dark/40 flex items-center justify-center">
                        <span class="font-serif text-lg text-white font-medium">Viking Mortgages UI</span>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-slate-500 font-bold">Viking Mortgages</span>
                        <span class="text-gray-400">WP響應式 / 留白不對稱</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">顛覆金融保險網站擁擠刻板，運用高雅不對稱、深色提示，大膽以字體充當主視覺。</p>
                    <button onclick="openDrawer('viking')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 9: IPCC -->
            <div class="portfolio-card digital bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="觀林蟲害控制 IPCC" data-cat="動態與數位媒體" data-desc="為觀林蟲控打造線上下整合品牌行銷，建立高度信譽的現代化社群矩陣與SEO。">
                <div class="h-56 bg-teal-800 relative overflow-hidden flex items-center justify-center">
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-teal-300 font-bold">IPCC INTEGRATION</span>
                        <h4 class="font-serif text-xl tracking-wide">觀林蟲控品牌全案營運</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-teal-600 font-bold">觀林蟲控 IPCC</span>
                        <span class="text-gray-400">SEO / 社群懶人包</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">將傳統滅蟲重塑為受人信賴、高透光的現代高流量服務品牌，打通線上下導流閉環。</p>
                    <button onclick="openDrawer('ipcc')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 10: 紙帕沒有你 -->
            <div class="portfolio-card packaging bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="紙帕沒有你" data-cat="包裝與印刷實務" data-desc="校園省紙計畫，利用厚紙板製作實體旋轉扭蛋機與絹印手帕，利用行為設計減少衛生紙浪費。">
                <div class="h-56 bg-[#FAF9F6] relative overflow-hidden flex items-center justify-center border-b border-brand-gold/10">
                    <div class="text-center p-6 border border-dashed border-brand-gold/30 rounded-2xl bg-white m-4">
                        <span class="text-xs font-mono text-[#D47E6A] font-bold">絹印工藝 & 行為設計</span>
                        <h4 class="font-serif text-lg font-bold text-brand-dark mt-1">紙帕沒有你省紙計畫</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-[#D47E6A] font-bold">環保空間設計</span>
                        <span class="text-gray-400">扭蛋機 / 鏡子區貼紙</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">利用廁所幽默貼紙、手動機關，使同學在會心一笑中自發性減少公用衛生紙消耗。</p>
                    <button onclick="openDrawer('paper')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 11: 秋藏 -->
            <div class="portfolio-card packaging bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="秋藏" data-cat="包裝與印刷實務" data-desc="農產品牌文創包裝，多邊形旋轉摺紙結構與金箔封口貼紙，將質樸菱角昇華為頂級伴手禮。">
                <div class="h-56 bg-brand-dark relative overflow-hidden flex items-center justify-center">
                    <svg class="absolute inset-0 w-full h-full opacity-30" viewBox="0 0 100 100" preserveAspectRatio="none">
                        <circle cx="50" cy="50" r="40" fill="none" stroke="#C5A880" stroke-width="0.5"/>
                        <circle cx="50" cy="50" r="35" fill="none" stroke="#C5A880" stroke-width="0.5" stroke-dasharray="2,2"/>
                    </svg>
                    <div class="z-10 text-center text-white px-6">
                        <span class="text-xs uppercase tracking-widest text-brand-gold font-bold">AUTUMN TREASURE</span>
                        <h4 class="font-serif text-xl tracking-wide mt-1">秋藏 · 菱角農產包裝</h4>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">地方農產轉型</span>
                        <span class="text-gray-400">仿生葉摺紙 / 燙金金箔</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">開創「多邊形旋轉摺紙」仿生盒蓋結構，開盒猶如拆禮般充满高端儀式感。</p>
                    <button onclick="openDrawer('autumn')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>

            <!-- Project 12: More print works -->
            <div class="portfolio-card packaging bg-[#FAF9F6] rounded-3xl overflow-hidden border border-brand-gold/10 shadow-md group hover:shadow-xl transition-all" data-title="商業宣傳印刷實務" data-cat="包裝與印刷實務" data-desc="包含四季酒店購物手冊、維他快訊內部通訊、PolyU國際期刊、中華便以利會三折頁，展現高階排版。">
                <div class="h-56 bg-[#FAF9F6] relative overflow-hidden flex items-center justify-center border-b border-brand-gold/10">
                    <div class="flex flex-col gap-1 text-center">
                        <span class="text-xs font-bold text-gray-400">Four Seasons · PolyU · Vitasoy</span>
                        <h4 class="font-serif text-xl font-bold text-brand-dark">商業排版與印刷實務</h4>
                        <span class="text-[10px] text-brand-gold font-bold tracking-widest uppercase">CATALOGS & BOOKS</span>
                    </div>
                </div>
                <div class="p-6 text-left flex flex-col gap-3">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-brand-gold font-bold">多樣化印刷物料</span>
                        <span class="text-gray-400">期刊 / 三折頁 / 易拉架</span>
                    </div>
                    <p class="text-sm text-gray-600 line-clamp-2">精緻處理複雜的雙語條款與繁瑣研究數據，讓內部刊物與學術出版重塑易讀感。</p>
                    <button onclick="openDrawer('prints')" class="text-xs font-bold text-brand-gold flex items-center gap-1 group-hover:text-brand-dark transition-colors self-start mt-2">
                        詳細專案細節 <i class="fa-solid fa-chevron-right text-[10px]"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- -->
<section id="playground" class="py-24 px-4 sm:px-8 bg-brand-cream/30 border-t border-brand-gold/10">
    <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-12">
            <span class="text-xs uppercase tracking-[0.3em] text-brand-gold font-bold">INTERACTIVE LAB & AI COMPANION</span>
            <h2 class="font-serif text-3xl sm:text-4xl tracking-wider text-brand-dark mt-2 font-bold">實驗室：響應式安全區與 AI 企劃師</h2>
            <div class="w-12 h-0.5 bg-brand-gold mx-auto mt-4"></div>
            <p class="text-sm text-gray-500 max-w-2xl mx-auto mt-4">
                "身為數位與實體設計的跨界整合者，我在此建立了『排版適配沙盒』與基於『Gemini API』的智能美學大腦。邀請您點選下方頁籤，進行版面壓力測試、或為您的品牌即時生成一份奢華提案！"
            </p>
        </div>

        <!-- Mode Swapper Tabs -->
        <div class="flex justify-center border-b border-brand-gold/20 mb-12 max-w-md mx-auto">
            <button onclick="switchLabTab('sandbox')" id="tab-btn-sandbox" class="flex-1 py-3 text-sm font-bold tracking-widest border-b-2 border-brand-dark text-brand-dark transition-all">
                <i class="fa-solid fa-mobile-screen-button mr-1.5"></i>安全區沙盒
            </button>
            <button onclick="switchLabTab('copilot')" id="tab-btn-copilot" class="flex-1 py-3 text-sm font-bold tracking-widest border-b-2 border-transparent text-gray-400 hover:text-brand-gold transition-all">
                <i class="fa-solid fa-wand-magic-sparkles mr-1.5"></i>AI 設計協同
            </button>
            <button onclick="switchLabTab('architect')" id="tab-btn-architect" class="flex-1 py-3 text-sm font-bold tracking-widest border-b-2 border-transparent text-gray-400 hover:text-brand-gold transition-all">
                <i class="fa-solid fa-compass-drafting mr-1.5"></i>AI 提案大腦
            </button>
        </div>

        <!-- CONTAINER 1: Responsive Sandbox Selector (Original Sandbox Feature) -->
        <div id="lab-section-sandbox" class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Sandbox Controls (Left) -->
            <div class="lg:col-span-5 text-left space-y-6">
                <h3 class="font-serif text-xl font-bold border-l-2 border-brand-gold pl-3">選擇您的目標媒介規格</h3>
                <p class="text-sm text-gray-600">
                    在進行線上投放時，系統按鈕（例如 IG 右側高覆蓋率按鈕軌道、網誌網頁、GDN 廣告）常會擋住關鍵價格。這裡可以進行模擬測試：
                </p>

                <div class="flex flex-col gap-3">
                    <button onclick="switchSafeZone('reels')" id="sz-reels" class="safezone-btn flex items-center justify-between p-4 rounded-2xl bg-brand-dark text-white border border-brand-dark text-sm font-bold shadow-lg transition-all text-left">
                        <span><i class="fa-brands fa-instagram mr-2"></i> Instagram Reels 短影音 (9:16)</span>
                        <i class="fa-solid fa-chevron-right text-xs"></i>
                    </button>
                    <button onclick="switchSafeZone('gdn')" id="sz-gdn" class="safezone-btn flex items-center justify-between p-4 rounded-2xl bg-white text-gray-700 border border-brand-gold/20 hover:border-brand-gold text-sm font-bold transition-all text-left">
                        <span><i class="fa-solid fa-rectangle-ad mr-2"></i> Google GDN 網幅宣傳 (16:9)</span>
                        <i class="fa-solid fa-chevron-right text-xs"></i>
                    </button>
                    <button onclick="switchSafeZone('viking')" id="sz-viking" class="safezone-btn flex items-center justify-between p-4 rounded-2xl bg-white text-gray-700 border border-brand-gold/20 hover:border-brand-gold text-sm font-bold transition-all text-left">
                        <span><i class="fa-solid fa-globe mr-2"></i> Viking 金融網頁版面 (Asymmetric Grid)</span>
                        <i class="fa-solid fa-chevron-right text-xs"></i>
                    </button>
                </div>

                <!-- Live alert block explaining details -->
                <div class="bg-brand-cream p-5 rounded-2xl border border-brand-gold/20 text-xs text-gray-600 space-y-2">
                    <p class="font-bold text-brand-dark"><i class="fa-solid fa-circle-info mr-1 text-brand-gold"></i> 排版黃金防線細節：</p>
                    <p id="safezone-desc">IG Reels 右側有高達 120px 的按鈕覆蓋區，Eliza 嚴控核心文案、訂位價格不超出左側安全軌道，保證多端完美轉化率。</p>
                </div>
            </div>

            <!-- Sandbox Screen Simulator (Right) -->
            <div class="lg:col-span-7 flex justify-center">
                <!-- Outer phone wrapper -->
                <div id="sandbox-wrapper" class="w-72 h-[34rem] rounded-[2.5rem] border-8 border-brand-dark bg-slate-900 shadow-2xl relative overflow-hidden transition-all duration-500">
                    <!-- Notch decoration -->
                    <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-32 h-6 bg-brand-dark rounded-b-2xl z-30"></div>

                    <!-- Simulated Overlay buttons (e.g. IG Reels UI) -->
                    <div id="overlay-reels-buttons" class="absolute right-4 bottom-16 flex flex-col gap-5 text-white z-20 text-center text-xs">
                        <div class="flex flex-col items-center"><i class="fa-solid fa-heart text-xl"></i><span class="text-[9px] mt-1">1.2k</span></div>
                        <div class="flex flex-col items-center"><i class="fa-solid fa-comment text-xl"></i><span class="text-[9px] mt-1">84</span></div>
                        <div class="flex flex-col items-center"><i class="fa-solid fa-share text-xl"></i><span class="text-[9px] mt-1">分享</span></div>
                    </div>

                    <!-- Content Screen Container -->
                    <div id="sandbox-screen" class="w-full h-full relative p-6 flex flex-col justify-between text-white bg-cover bg-center transition-all duration-500" style="background-image: url('https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&q=80&w=800');">
                        <!-- Dark screen layer -->
                        <div class="absolute inset-0 bg-black/50 z-0"></div>

                        <!-- Top Brand Tag -->
                        <div class="z-10 flex justify-between items-center mt-4">
                            <span class="text-[10px] font-bold text-brand-gold tracking-widest uppercase">GastroNomads HK</span>
                            <span class="text-[9px] bg-red-600 px-2 py-0.5 rounded uppercase font-bold text-white tracking-widest">Reels</span>
                        </div>

                        <!-- Bottom Content carefully aligned inside the non-overlay safe zone -->
                        <div class="z-10 text-left pr-12 pb-6 space-y-2">
                            <h4 class="font-serif text-xl tracking-wide font-bold text-white">Tango Argentinian Steak</h4>
                            <p class="text-xs text-gray-300"> Michelin recommended absolute steakhouse experience in Central, HK.</p>
                            <div class="bg-brand-gold/20 backdrop-blur-sm border border-brand-gold/30 px-3 py-1 rounded text-[10px] inline-block text-brand-gold font-bold">
                                頂級海陸套餐 MOP 468 起
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- -->
        <!-- CONTAINER 2: AI Design Copilot (Chat) -->
        <div id="lab-section-copilot" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-12 items-stretch">
            <div class="lg:col-span-5 text-left flex flex-col justify-between space-y-6">
                <div>
                    <h3 class="font-serif text-xl font-bold border-l-2 border-brand-gold pl-3">AI 設計協同專家</h3>
                    <p class="text-sm text-gray-600 mt-2">
                        歡迎向 Eliza 的 AI 智能助理諮詢。您可以直接詢問她的設計理念、金點新秀作品《食色幸也》的工藝，或將您的專案需求告訴它，獲取即時設計方向與可行性回饋。
                    </p>
                </div>

                <div class="space-y-2">
                    <span class="text-xs font-bold text-brand-gold uppercase tracking-wider block">建議發問主題：</span>
                    <div class="flex flex-col gap-2">
                        <button onclick="sendPresetMessage('可以向我介紹 Eliza 幫 JW Marriott 新年海報設計的優雅感細節嗎？')" class="w-full text-left text-xs bg-white hover:bg-brand-cream/80 border border-brand-gold/25 p-3 rounded-xl transition-all flex justify-between items-center text-gray-700">
                            <span>JW Marriott 專案的色彩美學與字體</span>
                            <i class="fa-solid fa-chevron-right text-[10px] text-brand-gold"></i>
                        </button>
                        <button onclick="sendPresetMessage('Eliza 入圍金點概念的《食色幸也》使用了33種特殊紙張，這些紙張有什麼觸覺作用？')" class="w-full text-left text-xs bg-white hover:bg-brand-cream/80 border border-brand-gold/25 p-3 rounded-xl transition-all flex justify-between items-center text-gray-700">
                            <span>《食色幸也》33種特殊紙張應用</span>
                            <i class="fa-solid fa-chevron-right text-[10px] text-brand-gold"></i>
                        </button>
                        <button onclick="sendPresetMessage('我想為我的頂級海鮮餐廳製作 Reels 影音推廣，Eliza 有哪些『安全區避讓』與調色建議？')" class="w-full text-left text-xs bg-white hover:bg-brand-cream/80 border border-brand-gold/25 p-3 rounded-xl transition-all flex justify-between items-center text-gray-700">
                            <span>IG Reels 美食影音安全區規劃建議</span>
                            <i class="fa-solid fa-chevron-right text-[10px] text-brand-gold"></i>
                        </button>
                    </div>
                </div>

                <div class="bg-brand-cream p-4 rounded-2xl border border-brand-gold/20 flex gap-3 items-start text-xs text-gray-500">
                    <i class="fa-solid fa-sparkles text-brand-gold mt-0.5 animate-pulse"></i>
                    <span>此功能整合 Google Gemini 3.1 Flash 技術，基於 Eliza 鄭皓詩的真實作品集 PDF 數據建構，給予最精準的智能解答。</span>
                </div>
            </div>

            <div class="lg:col-span-7 bg-white rounded-3xl border border-brand-gold/15 shadow-xl flex flex-col h-[34rem] overflow-hidden">
                <!-- Chat Window Header -->
                <div class="px-6 py-4 bg-brand-cream/50 border-b border-brand-gold/10 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <div class="w-3 h-3 rounded-full bg-emerald-500 animate-pulse"></div>
                        <span class="text-xs font-bold tracking-widest text-brand-dark uppercase">ELIZA CHENG CO-CREATIVE COPILOT</span>
                    </div>
                    <span class="text-[9px] px-2 py-0.5 bg-brand-gold/15 text-brand-goldDark rounded font-mono font-bold">ONLINE</span>
                </div>

                <!-- Messages Display area -->
                <div id="chat-messages" class="flex-1 overflow-y-auto p-6 space-y-4 text-sm custom-scrollbar bg-slate-50/50">
                    <!-- Welcome msg -->
                    <div class="flex gap-3 items-start max-w-[85%] text-left">
                        <div class="w-8 h-8 rounded-full bg-brand-gold flex items-center justify-center text-white shrink-0 text-xs">詩</div>
                        <div class="bg-white border border-brand-gold/20 p-4 rounded-2xl shadow-sm text-gray-700 space-y-1">
                            <p class="font-bold text-xs text-brand-goldDark">Eliza AI 設計助理</p>
                            <p class="leading-relaxed">您好！我是設計師鄭皓詩 Eliza 的 AI 設計協同專家。我可以為您解說我的**品牌規劃、33種特殊紙張、短影音安全區規格**或是各種設計諮詢，期待與您一同創造極具商用價值的奢華方案！</p>
                        </div>
                    </div>
                </div>

                <!-- Chat Input bar -->
                <div class="p-4 border-t border-brand-gold/15 bg-white flex gap-2">
                    <input type="text" id="chat-input" onkeydown="handleChatKey(event)" class="flex-1 bg-slate-50 border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3.5 rounded-2xl text-xs outline-none transition-all text-brand-dark" placeholder="請輸入您想詢問的設計方案或合作問題...">
                    <button onclick="sendChatMessage()" class="bg-brand-dark hover:bg-brand-gold text-white p-3.5 rounded-2xl transition-all shadow flex items-center justify-center w-12 shrink-0">
                        <i id="chat-send-icon" class="fa-solid fa-paper-plane text-sm"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- -->
        <!-- CONTAINER 3: AI Brand Proposal Generator -->
        <div id="lab-section-architect" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-12 items-stretch">
            <div class="lg:col-span-5 text-left flex flex-col justify-between space-y-6">
                <div>
                    <h3 class="font-serif text-xl font-bold border-l-2 border-brand-gold pl-3">AI 奢華品牌提案大腦</h3>
                    <p class="text-sm text-gray-600 mt-2">
                        輸入您的品牌名稱、目標產業及喜好的美學風格，Gemini API 會呼叫大語言模型，即刻為您規劃一份與 Eliza 的精品美學高度對齊的「奢華實體與數位媒介視覺企劃書」。
                    </p>
                </div>

                <div class="space-y-4 bg-white p-6 rounded-3xl border border-brand-gold/10 shadow-md">
                    <!-- Input 1: Brand name -->
                    <div class="flex flex-col gap-1.5">
                        <label class="text-[10px] uppercase font-bold tracking-widest text-brand-gold">品牌名稱 BRAND NAME</label>
                        <input type="text" id="ai-brand-name" class="w-full bg-slate-50 border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3 rounded-xl text-xs outline-none text-brand-dark font-medium" placeholder="例如：御翠茶莊 Alishan Tea">
                    </div>

                    <!-- Input 2: Industry selector -->
                    <div class="flex flex-col gap-1.5">
                        <label class="text-[10px] uppercase font-bold tracking-widest text-brand-gold">目標產業 INDUSTRY</label>
                        <select id="ai-brand-industry" class="w-full bg-slate-50 border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3 rounded-xl text-xs outline-none text-brand-dark font-medium">
                            <option value="高級中餐與輕奢餐飲">高級中餐與輕奢餐飲 Fine Dining</option>
                            <option value="地方高單價農產伴手禮">地方高單價農產伴手禮 Local Craft Food</option>
                            <option value="時尚精品、化妝品與香氛">時尚精品、化妝品與香氛 Cosmetics / Perfume</option>
                            <option value="高端理財與保險機構">高端理財與保險機構 Premium Financial Group</option>
                        </select>
                    </div>

                    <!-- Input 3: Design Vibe selector -->
                    <div class="flex flex-col gap-1.5">
                        <label class="text-[10px] uppercase font-bold tracking-widest text-brand-gold">設計風格 VIBE</label>
                        <select id="ai-brand-vibe" class="w-full bg-slate-50 border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3 rounded-xl text-xs outline-none text-brand-dark font-medium">
                            <option value="暗金沉穩、高質感大理石襯線（麗思卡爾頓古典美）">古典暗金與大理石襯線調（古典精緻）</option>
                            <option value="經典黑、奢華金與前衛正紅（Karl Lagerfeld 風格）">前衛正紅、極致奢黑調（前衛風尚）</option>
                            <option value="食色幸也、溫潤天然治癒美學（五色食材食療風格）">五色天然治癒美學調（有機健康）</option>
                            <option value="WordPress 響應式、冷靜低飽和留白網格（Viking 留白設計）">低飽和灰藍、極簡雜誌留白（理性信賴）</option>
                        </select>
                    </div>

                    <button onclick="generateAIProposal()" class="dynamic-accent-bg w-full bg-brand-dark hover:bg-brand-gold text-white text-xs font-bold tracking-widest py-3.5 rounded-2xl transition-all flex items-center justify-center gap-2 uppercase shadow shadow-brand-gold/20">
                        <i class="fa-solid fa-gears"></i> 即刻算算美學方案
                    </button>
                </div>
            </div>

            <!-- Dynamic Proposal Blueprint output area -->
            <div class="lg:col-span-7 bg-[#FAF9F6] rounded-[2.5rem] p-8 border border-brand-gold/20 shadow-2xl flex flex-col justify-between text-left relative overflow-hidden h-[34rem]">
                <!-- Watermark pattern -->
                <div class="absolute inset-0 opacity-[0.02] pointer-events-none">
                    <svg width="100%" height="100%"><rect width="100%" height="100%" fill="url(#grid)" /></svg>
                </div>

                <!-- Blueprint Content Wrapper -->
                <div id="proposal-blueprint-wrapper" class="h-full flex flex-col justify-between z-10 space-y-6">
                    <!-- Proposal Header -->
                    <div class="flex justify-between items-start border-b border-brand-gold/25 pb-4">
                        <div class="space-y-0.5">
                            <span class="text-[9px] font-bold text-brand-gold uppercase tracking-[0.2em]">DESIGN BRIEF BLUEPRINT</span>
                            <h4 id="proposal-heading-name" class="font-serif text-2xl font-bold text-brand-dark">御翠茶莊 Alishan Tea</h4>
                        </div>
                        <div class="text-right text-[8px] text-gray-400 font-mono space-y-0.5">
                            <p>DOC ID: PROPOSAL-AI-2026</p>
                            <p>DESIGNER: ELIZA CHENG & GEMINI</p>
                        </div>
                    </div>

                    <!-- Main Dynamic Area -->
                    <div id="proposal-dynamic-area" class="flex-1 overflow-y-auto space-y-5 pr-2 custom-scrollbar text-sm text-gray-700">
                        <!-- Default placeholder or live loading -->
                        <div class="h-full flex flex-col justify-center items-center text-center space-y-4">
                            <div class="w-16 h-16 rounded-full border border-dashed border-brand-gold/50 flex items-center justify-center text-brand-gold">
                                <i class="fa-solid fa-compass-drafting text-2xl"></i>
                            </div>
                            <div class="space-y-1">
                                <p class="font-serif font-bold text-brand-dark">美學藍圖提案尚未生成</p>
                                <p class="text-xs text-gray-400 max-w-xs mx-auto">請於左側填寫您的品牌資訊並點擊按鈕，Gemini API 將當場規劃奢華的視覺方案！</p>
                            </div>
                        </div>
                    </div>

                    <!-- Footer of the Blueprint -->
                    <div class="border-t border-brand-gold/25 pt-4 flex flex-col sm:flex-row justify-between items-center text-[10px] text-gray-400 gap-2">
                        <span>© 2026 ELIZA CHENG 鄭皓詩 · 跨媒介美學整合方案</span>
                        <div class="flex gap-2">
                            <span class="bg-brand-gold/10 text-brand-goldDark px-2.5 py-0.5 rounded-full font-bold">100% Tactile Craftsmanship</span>
                            <span class="bg-[#D47E6A]/10 text-[#D47E6A] px-2.5 py-0.5 rounded-full font-bold">Safe-Zone Aligned</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<script>
    function switchSafeZone(type) {
        // Toggle buttons active styling
        const buttons = document.querySelectorAll('.safezone-btn');
        buttons.forEach(btn => {
            btn.classList.remove('bg-brand-dark', 'text-white');
            btn.classList.add('bg-white', 'text-gray-700', 'border-brand-gold/20');
        });
        const activeBtn = document.getElementById(`sz-${type}`);
        activeBtn.classList.remove('bg-white', 'text-gray-700', 'border-brand-gold/20');
        activeBtn.classList.add('bg-brand-dark', 'text-white');

        const wrapper = document.getElementById('sandbox-wrapper');
        const screen = document.getElementById('sandbox-screen');
        const overlayReels = document.getElementById('overlay-reels-buttons');
        const desc = document.getElementById('safezone-desc');

        if (type === 'reels') {
            // IG Reels Mobile portrait (9:16)
            wrapper.className = "w-72 h-[34rem] rounded-[2.5rem] border-8 border-brand-dark bg-slate-900 shadow-2xl relative overflow-hidden transition-all duration-500";
            screen.style.backgroundImage = "url('https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&q=80&w=800')";
            overlayReels.classList.remove('hidden');
            desc.innerText = "IG Reels 右側有高達 120px 的按鈕覆蓋區，Eliza 嚴控核心文案、訂位價格不超出左側安全軌道，保證多端完美轉化率。";
            
            screen.innerHTML = `
                <div class="absolute inset-0 bg-black/50 z-0"></div>
                <div class="z-10 flex justify-between items-center mt-4">
                    <span class="text-[10px] font-bold text-brand-gold tracking-widest uppercase">GastroNomads HK</span>
                    <span class="text-[9px] bg-red-600 px-2 py-0.5 rounded uppercase font-bold text-white tracking-widest">Reels</span>
                </div>
                <div class="z-10 text-left pr-12 pb-6 space-y-2">
                    <h4 class="font-serif text-xl tracking-wide font-bold text-white">Tango Argentinian Steak</h4>
                    <p class="text-xs text-gray-300">Michelin recommended absolute steakhouse experience in Central, HK.</p>
                    <div class="bg-brand-gold/20 backdrop-blur-sm border border-brand-gold/30 px-3 py-1 rounded text-[10px] inline-block text-brand-gold font-bold">
                        頂級海陸套餐 MOP 468 起
                    </div>
                </div>
            `;
        } else if (type === 'gdn') {
            // Landscape Banner representation (16:9)
            wrapper.className = "w-[30rem] h-64 rounded-3xl border-8 border-brand-dark bg-slate-900 shadow-2xl relative overflow-hidden transition-all duration-500";
            screen.style.backgroundImage = "url('https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&q=80&w=800')";
            overlayReels.classList.add('hidden');
            desc.innerText = "高適配橫幅廣告（GDN 16:9）：老佛爺套票在此比例中，將主要預訂（Book Now）轉移至右側黃金點，品牌標誌靠左，實現高度平衡。";

            screen.innerHTML = `
                <div class="absolute inset-0 bg-black/60 z-0"></div>
                <div class="z-10 flex justify-between items-center w-full">
                    <span class="text-[9px] text-brand-gold tracking-widest uppercase">THE KARL LAGERFELD</span>
                    <span class="text-[8px] bg-brand-gold px-2 py-0.5 rounded text-white uppercase">AD BANNER</span>
                </div>
                <div class="z-10 flex justify-between items-end w-full pb-4">
                    <div class="text-left space-y-1 max-w-[60%]">
                        <h4 class="font-serif text-lg tracking-wide font-bold text-white">老佛爺奢華住宿套票</h4>
                        <p class="text-[9px] text-gray-300">限時 75 折起限時優惠</p>
                    </div>
                    <div class="text-right flex flex-col items-end gap-1.5">
                        <span class="text-xs text-brand-gold font-bold">MOP 1,740 <span class="text-[8px] text-gray-400">up</span></span>
                        <span class="bg-brand-gold hover:bg-brand-gold/80 text-white text-[9px] tracking-widest font-bold px-3 py-1 rounded">BOOK NOW</span>
                    </div>
                </div>
            `;
        } else if (type === 'viking') {
            // Asymmetric financial layout mockup
            wrapper.className = "w-80 h-[34rem] rounded-[2.5rem] border-8 border-brand-dark bg-slate-900 shadow-2xl relative overflow-hidden transition-all duration-500";
            screen.style.backgroundImage = "none";
            screen.classList.add('bg-slate-900');
            overlayReels.classList.add('hidden');
            desc.innerText = "不對稱金融官方落地頁：排版大器、大面積白底雜誌感留白，文字充當主視覺。左下角引入暗調 welcome，引領視線流暢走完金融轉化漏斗。";

            screen.innerHTML = `
                <div class="absolute inset-0 bg-[#FAF9F6] text-brand-dark p-6 flex flex-col justify-between">
                    <div class="flex justify-between items-center text-xs">
                        <span class="font-bold text-brand-dark">Viking Mortgages</span>
                        <span class="bg-brand-dark text-white px-3 py-1 rounded-full text-[9px]">Contact Us</span>
                    </div>
                    <div class="text-left space-y-3 my-auto">
                        <p class="text-[10px] text-brand-gold tracking-widest uppercase font-bold">BUILDING PROSPERITY</p>
                        <h4 class="font-serif text-3xl font-bold text-brand-dark leading-tight">BUILDING FOREVER</h4>
                        <p class="text-xs text-gray-500">WordPress minimal insurance design layout concept.</p>
                    </div>
                    <div class="bg-brand-dark text-white p-4 rounded-2xl text-left space-y-1">
                        <span class="text-[9px] text-brand-gold">WELCOME!</span>
                        <p class="text-[10px] text-gray-300 leading-relaxed">At Viking, securing finance is easy and stress-free.</p>
                    </div>
                </div>
            `;
        }
    }
</script>

<!-- -->
<script>
    // Tab controller in Lab section
    function switchLabTab(tab) {
        // Toggle buttons style
        const tabs = ['sandbox', 'copilot', 'architect'];
        tabs.forEach(t => {
            const btn = document.getElementById(`tab-btn-${t}`);
            const sec = document.getElementById(`lab-section-${t}`);
            
            if (t === tab) {
                btn.classList.remove('border-transparent', 'text-gray-400');
                btn.classList.add('border-brand-dark', 'text-brand-dark');
                sec.classList.remove('hidden');
            } else {
                btn.classList.remove('border-brand-dark', 'text-brand-dark');
                btn.classList.add('border-transparent', 'text-gray-400');
                sec.classList.add('hidden');
            }
        });
        showToast(`已切換實驗室模式：${tab === 'sandbox' ? '安全區沙盒' : tab === 'copilot' ? 'AI 設計協同專家' : 'AI 品牌提案大腦'}`);
    }

    async function callGeminiAPI(userQuery, systemPrompt = '', isJSON = false, jsonSchema = null) {
        const apiKey = ""; // Leave as-is for Canvas environment to automatically inject in runtime
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

        const payload = {
            contents: [{ parts: [{ text: userQuery }] }],
            systemInstruction: {
                parts: [{ text: systemPrompt }]
            }
        };

        if (isJSON) {
            payload.generationConfig = {
                responseMimeType: "application/json",
                responseSchema: jsonSchema
            };
        }

        let delay = 1000;
        let maxRetries = 4;
        
        for (let attempt = 0; attempt < maxRetries; attempt++) {
            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                if (response.ok) {
                    const result = await response.json();
                    const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (text) return text;
                    throw new Error("No text returned from Gemini");
                }
                
                if (response.status === 429) {
                    // Throttling error, exponential backoff
                    await new Promise(resolve => setTimeout(resolve, delay));
                    delay *= 2;
                    continue;
                }
                
                const errData = await response.json();
                throw new Error(errData?.error?.message || "Gemini API error");
            } catch (error) {
                if (attempt === maxRetries - 1) {
                    throw error;
                }
                await new Promise(resolve => setTimeout(resolve, delay));
                delay *= 2;
            }
        }
    }

    const systemInstructionCopilot = `
        You are the Co-Creative AI Assistant representing Eliza Cheng (鄭皓詩), a professional commercial graphic designer graduated from Ming Chuan University with a degree in Commercial Design. 
        Her birthdate is 1998/06/06 (28 years old). She resides in Hong Kong.
        Her portfolio highlights:
        1. "澳門JW萬豪酒店 JW Marriott" visual identity expansion (Lunar New Year, Valentine's Day, Christmas with custom gift box with St. Paul's ruin design, WeChat Pay and Trip.com banner adaptation).
        2. "澳門麗思卡爾頓酒店 The Ritz-Carlton" 米其林「麗軒」Chinese calligraphy with luxurious dark gold, marble, Mother's Day, Refined Sunday Brunch, event tickety, and hand-sketched chalk styles for spa.
        3. "澳娛綜合 SJM Resorts" & Grand Lisboa Palace MICE/winter theme, including "冬日森動樂園 Snoopy Winter Holidays" co-branding and multi-lingual pricing banners.
        4. "澳門卡爾拉格斐奢華酒店 The Karl Lagerfeld"住宿套票 with asymmetric grids, bold black, gold and avant-garde red matching Karl L. rooms.
        5. "食色幸也 - 五色食材食療指南" (Golden Pin Concept Award finalist) consisting of 5 booklets with 33 special tactile printing papers, color cards, lunchbox wrappers, Instagram operations.
        6. "I'M MEME x 蜷川實花" packaging and transparent acrylic stand showcase.
        7. "GastroNomads HK" luxury short reels with custom safe zones (excluding buttons overlapping on the right side) and cinema color grading.
        8. "Viking Mortgages" responsive WordPress UI design with elegant white spaces.
        9. "觀林蟲害控制 IPCC" complete brand SEO, community articles, flyers, transparent pricing pages.
        10. "紙帕沒有你" eco school project with hand-screenprinted cotton handkerchiefs and hand-built cardboard coin-operated capsule machine.
        11. "秋藏" Alishan / mountain water caltrop (菱角) craft packaging with polygon rotating folded paper mechanics (幾何旋轉摺紙禮盒) and gold foil seal stickers.
        12. Shopping catalogs for Four Seasons / PolyU research journals / Vitasoy.
        
        Answer professionally, warmthly, and elegant in Traditional Chinese (繁體中文). Emphasize commercial value and visual safety guidelines. Act as Eliza herself or her smart design deputy. Never make up facts. Keep answers concise.
    `;

    async function sendChatMessage() {
        const input = document.getElementById('chat-input');
        const text = input.value.trim();
        if (!text) return;

        appendMessage("user", text);
        input.value = "";

        const icon = document.getElementById('chat-send-icon');
        icon.className = "fa-solid fa-spinner animate-spin text-sm";

        try {
            const aiResponse = await callGeminiAPI(text, systemInstructionCopilot);
            appendMessage("assistant", aiResponse);
        } catch (error) {
            appendMessage("assistant", `抱歉，目前 AI 連線有點忙碌（${error.message}），請稍候重試。不過您也可以直接點選下方的聯絡諮詢留言，Eliza 會在24小時內回覆您！`);
        } finally {
            icon.className = "fa-solid fa-paper-plane text-sm";
        }
    }

    function sendPresetMessage(presetText) {
        switchLabTab('copilot');
        document.getElementById('chat-input').value = presetText;
        sendChatMessage();
    }

    function handleChatKey(event) {
        if (event.key === 'Enter') {
            sendChatMessage();
        }
    }

    function appendMessage(sender, text) {
        const messagesContainer = document.getElementById('chat-messages');
        const isUser = sender === "user";
        
        const wrapper = document.createElement('div');
        wrapper.className = `flex gap-3 items-start max-w-[85%] text-left ${isUser ? 'ml-auto justify-end' : ''}`;
        
        const avatarHTML = isUser 
            ? `<div class="w-8 h-8 rounded-full bg-brand-dark flex items-center justify-center text-white shrink-0 text-xs">您</div>`
            : `<div class="w-8 h-8 rounded-full bg-brand-gold flex items-center justify-center text-white shrink-0 text-xs">詩</div>`;
            
        const messageBox = `
            <div class="${isUser ? 'bg-brand-gold text-white' : 'bg-white border border-brand-gold/20'} p-4 rounded-2xl shadow-sm text-gray-700">
                <p class="font-bold text-xs ${isUser ? 'text-white/80' : 'text-brand-goldDark'}">${isUser ? '您' : 'Eliza AI 設計助理'}</p>
                <p class="leading-relaxed text-xs mt-1 ${isUser ? 'text-white' : 'text-gray-700'}">${text.replace(/\n/g, '<br>')}</p>
            </div>
        `;
        
        if (isUser) {
            wrapper.innerHTML = messageBox + avatarHTML;
        } else {
            wrapper.innerHTML = avatarHTML + messageBox;
        }
        
        messagesContainer.appendChild(wrapper);
        messagesContainer.scrollTop = messagesContainer.scrollHeight;
    }

    const briefJsonSchema = {
        type: "OBJECT",
        properties: {
            brandConcept: { type: "STRING", description: "A highly creative, premium, brand vision narrative aligned with the chosen vibe." },
            colors: {
                type: "ARRAY",
                items: {
                    type: "OBJECT",
                    properties: {
                        name: { type: "STRING" },
                        hex: { type: "STRING", description: "6-character hex code, e.g. #C5A880" },
                        reasoning: { type: "STRING", description: "Why this fits the chosen brand archetype." }
                    },
                    required: ["name", "hex", "reasoning"]
                }
            },
            materials: {
                type: "ARRAY",
                items: { type: "STRING" },
                description: "2 custom printing and packaging paper types (such as special cotton paper with rough textures, dark gold hot stamp foil, etc)."
            },
            reelsStory: { type: "STRING", description: "A detailed storyboard outline for a 15s IG Reels campaign, prioritizing the Golden 3-Seconds Hook." }
        },
        required: ["brandConcept", "colors", "materials", "reelsStory"]
    };

    async function generateAIProposal() {
        const brandNameInput = document.getElementById('ai-brand-name').value.trim();
        const industrySelect = document.getElementById('ai-brand-industry').value;
        const vibeSelect = document.getElementById('ai-brand-vibe').value;

        if (!brandNameInput) {
            showToast("請輸入品牌名稱，讓 AI 為您規劃提案！");
            return;
        }

        const dynamicArea = document.getElementById('proposal-dynamic-area');
        document.getElementById('proposal-heading-name').innerText = brandNameInput;

        // Render elegant loading shimmer skeleton
        dynamicArea.innerHTML = `
            <div class="space-y-4 animate-pulse">
                <div class="h-4 bg-gray-200 rounded-full w-2/3"></div>
                <div class="space-y-2">
                    <div class="h-3 bg-gray-200 rounded-full"></div>
                    <div class="h-3 bg-gray-200 rounded-full w-5/6"></div>
                </div>
                <div class="flex gap-2">
                    <div class="h-10 bg-gray-200 rounded-xl w-1/4"></div>
                    <div class="h-10 bg-gray-200 rounded-xl w-1/4"></div>
                    <div class="h-10 bg-gray-200 rounded-xl w-1/4"></div>
                </div>
                <div class="h-20 bg-gray-200 rounded-2xl"></div>
            </div>
            <p class="text-xs text-brand-goldDark tracking-widest text-center italic mt-6 animate-bounce">AI 品牌大腦正在精密計算色彩平衡與特殊紙材結構...</p>
        `;

        const prompt = `
            Create a premium, creative commercial design proposal brief in Traditional Chinese (繁體中文).
            Brand Name: "${brandNameInput}"
            Industry Sector: "${industrySelect}"
            Aesthetic Vibe Archetype: "${vibeSelect}"
            Must match the luxurious, high-end commercial design standards of Eliza Cheng.
        `;

        const systemPrompt = "You are a world-class luxury design director helping Eliza Cheng generate a structured JSON brand brief proposal. Everything must be return in valid Traditional Chinese (繁體中文). Colors hex must be accurate and beautifully matched.";

        try {
            const responseText = await callGeminiAPI(prompt, systemPrompt, true, briefJsonSchema);
            const data = JSON.parse(responseText);

            // Render output beautifully
            let colorsHTML = '';
            data.colors.forEach((col, idx) => {
                colorsHTML += `
                    <div class="flex items-center gap-3 p-3 bg-white rounded-2xl border border-brand-gold/15 shadow-sm">
                        <div class="w-12 h-12 rounded-xl border border-white shadow" style="background-color: ${col.hex}"></div>
                        <div class="text-left flex-1 min-w-0">
                            <div class="flex items-center gap-1.5">
                                <span class="text-xs font-bold text-brand-dark truncate">${col.name}</span>
                                <button onclick="copyToClipboard('${col.hex}', 'cp-sw-${idx}')" id="cp-sw-${idx}" class="text-[9px] text-brand-gold uppercase font-mono hover:underline font-bold shrink-0">COPY</button>
                            </div>
                            <p class="text-[9px] text-gray-400 font-mono">${col.hex}</p>
                            <p class="text-[10px] text-gray-500 line-clamp-1 mt-0.5">${col.reasoning}</p>
                        </div>
                    </div>
                `;
            });

            let materialsHTML = '';
            data.materials.forEach(mat => {
                materialsHTML += `
                    <li class="flex items-start gap-2 text-xs text-gray-600">
                        <span class="w-1.5 h-1.5 rounded-full bg-brand-gold mt-1.5 shrink-0"></span>
                        <span>${mat}</span>
                    </li>
                `;
            });

            dynamicArea.innerHTML = `
                <!-- Concept -->
                <div class="space-y-2">
                    <span class="text-[10px] font-bold text-brand-gold tracking-widest uppercase border-b border-brand-gold/25 pb-1 block">一、核心奢華美學概念 BRAND CONCEPT</span>
                    <p class="text-xs text-gray-600 leading-relaxed font-serif italic">${data.brandConcept}</p>
                </div>

                <!-- Palette -->
                <div class="space-y-3">
                    <span class="text-[10px] font-bold text-brand-gold tracking-widest uppercase border-b border-brand-gold/25 pb-1 block">二、高靈敏度品牌色票組 SWATCHES</span>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        ${colorsHTML}
                    </div>
                </div>

                <!-- Materials -->
                <div class="space-y-2">
                    <span class="text-[10px] font-bold text-brand-gold tracking-widest uppercase border-b border-brand-gold/25 pb-1 block">三、觸覺包裝印刷工藝建議 PRINT & TACTILITY</span>
                    <ul class="space-y-1.5 pl-1 text-left">
                        ${materialsHTML}
                    </ul>
                </div>

                <!-- Reels Hook Storyboard -->
                <div class="space-y-2 bg-brand-dark text-white p-5 rounded-2xl border border-brand-gold/30">
                    <div class="flex justify-between items-center text-[10px] text-brand-gold font-bold">
                        <span>四、IG REELS 黃金三秒推廣方案</span>
                        <span class="bg-[#D47E6A] text-white px-2 py-0.5 rounded font-mono">9:16 SAFE-ZONE</span>
                    </div>
                    <p class="text-xs text-gray-300 leading-relaxed mt-2 text-left">${data.reelsStory}</p>
                </div>
            `;
            showToast("Gemini 智能品牌企劃生成成功！已套用高級排版！");
        } catch (error) {
            dynamicArea.innerHTML = `
                <div class="h-full flex flex-col justify-center items-center text-center space-y-3">
                    <i class="fa-solid fa-triangle-exclamation text-3xl text-red-500 animate-bounce"></i>
                    <p class="font-bold text-brand-dark">美學大腦連線異常</p>
                    <p class="text-xs text-gray-500">API Throttling 觸發中，請稍候重試：${error.message}</p>
                    <button onclick="generateAIProposal()" class="bg-brand-dark text-white text-xs px-4 py-2 rounded-xl font-bold">重試 RETRY</button>
                </div>
            `;
        }
    }
</script>

<section id="contact" class="py-24 px-4 sm:px-8 bg-white border-t border-brand-gold/10">
    <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
            <span class="text-xs uppercase tracking-[0.3em] text-brand-gold font-bold">GET IN TOUCH</span>
            <h2 class="font-serif text-3xl sm:text-4xl tracking-wider text-brand-dark mt-2 font-bold">聯絡我 · 諮詢合作</h2>
            <div class="w-12 h-0.5 bg-brand-gold mx-auto mt-4"></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-stretch">
            <!-- Contact details & info cards -->
            <div class="lg:col-span-5 flex flex-col justify-between gap-8 text-left">
                <div class="space-y-4">
                    <h3 class="font-serif text-2xl font-bold text-brand-dark">鄭皓詩 ELIZA CHENG</h3>
                    <p class="text-gray-500 text-sm leading-relaxed">
                        期待為您將創新的美學理念轉化為極具商業價值的視覺整合系統。歡迎透過電郵、電話或社群與我取得聯絡，商討品牌合作或設計專案！
                    </p>
                </div>

                <div class="flex flex-col gap-4">
                    <!-- Phone Card -->
                    <div class="flex items-center justify-between p-4 bg-brand-cream/50 rounded-2xl border border-brand-gold/10">
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 rounded-full bg-brand-gold/10 flex items-center justify-center text-brand-gold">
                                <i class="fa-solid fa-phone"></i>
                            </div>
                            <div class="text-left">
                                <span class="text-[10px] uppercase text-gray-400 block font-mono">PHONE / TELEPHONE</span>
                                <span class="text-sm font-bold text-brand-dark">+852 5133 2061</span>
                            </div>
                        </div>
                        <button onclick="copyToClipboard('+85251332061', 'copy-phone-btn')" id="copy-phone-btn" class="px-4 py-1.5 rounded-full border border-brand-gold/30 hover:bg-brand-gold hover:text-white text-xs font-bold text-brand-goldDark transition-all flex items-center gap-1">
                            <i class="fa-regular fa-copy"></i> 複製
                        </button>
                    </div>

                    <!-- Email Card -->
                    <div class="flex items-center justify-between p-4 bg-brand-cream/50 rounded-2xl border border-brand-gold/10">
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 rounded-full bg-brand-gold/10 flex items-center justify-center text-brand-gold">
                                <i class="fa-solid fa-envelope"></i>
                            </div>
                            <div class="text-left">
                                <span class="text-[10px] uppercase text-gray-400 block font-mono">EMAIL / ADDRESS</span>
                                <span class="text-sm font-bold text-brand-dark">elizacheng690@gmail.com</span>
                            </div>
                        </div>
                        <button onclick="copyToClipboard('elizacheng690@gmail.com', 'copy-email-btn')" id="copy-email-btn" class="px-4 py-1.5 rounded-full border border-brand-gold/30 hover:bg-brand-gold hover:text-white text-xs font-bold text-brand-goldDark transition-all flex items-center gap-1">
                            <i class="fa-regular fa-copy"></i> 複製
                        </button>
                    </div>
                </div>

                <!-- Footer quick tags -->
                <div class="text-xs text-gray-400 flex flex-wrap gap-4 border-t border-brand-gold/10 pt-6">
                    <span>出生日期：1998/06/06 (28歲)</span>
                    <span>·</span>
                    <span>居住地：香港 HK</span>
                </div>
            </div>

            <!-- Custom Form Integration -->
            <div class="lg:col-span-7 bg-brand-cream/40 p-8 sm:p-10 rounded-[2rem] border border-brand-gold/15 text-left">
                <form id="contact-form" onsubmit="handleFormSubmit(event)" class="space-y-6">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div class="flex flex-col gap-2">
                            <label class="text-xs uppercase tracking-widest text-brand-gold font-bold">您的姓名 NAME</label>
                            <input type="text" required class="w-full bg-white border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3.5 rounded-2xl text-sm transition-all text-brand-dark outline-none" placeholder="例如：李先生">
                        </div>
                        <div class="flex flex-col gap-2">
                            <label class="text-xs uppercase tracking-widest text-brand-gold font-bold">聯絡電話 PHONE</label>
                            <input type="tel" class="w-full bg-white border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3.5 rounded-2xl text-sm transition-all text-brand-dark outline-none" placeholder="例如：+852 9876 5432">
                        </div>
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-xs uppercase tracking-widest text-brand-gold font-bold">您的電子信箱 EMAIL</label>
                        <input type="email" required class="w-full bg-white border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3.5 rounded-2xl text-sm transition-all text-brand-dark outline-none" placeholder="例如：client@example.com">
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-xs uppercase tracking-widest text-brand-gold font-bold">專案類型與諮詢細節 MESSAGE</label>
                        <textarea required rows="4" class="w-full bg-white border border-brand-gold/20 focus:border-brand-gold focus:ring-1 focus:ring-brand-gold p-3.5 rounded-2xl text-sm transition-all text-brand-dark outline-none custom-scrollbar" placeholder="請描述您的品牌設計、短影音製作、或商業印刷等合作細節..."></textarea>
                    </div>

                    <button type="submit" class="dynamic-accent-bg w-full bg-brand-dark hover:bg-brand-gold text-white tracking-widest font-bold text-xs py-4 rounded-2xl transition-all shadow-lg flex items-center justify-center gap-2 uppercase">
                        發送諮詢留言 <i class="fa-solid fa-paper-plane"></i>
                    </button>
                </form>
            </div>
        </div>
    </div>
</section>

<script>
    function handleFormSubmit(event) {
        event.preventDefault();
        showToast("感謝您的留言！Eliza 鄭皓詩將在 24 小時內儘速與您聯絡。");
        document.getElementById('contact-form').reset();
    }
</script>

<footer class="bg-brand-dark text-white py-12 px-4 sm:px-8 border-t border-brand-gold/20">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-6">
        <div class="flex flex-col items-center sm:items-start text-center sm:text-left">
            <span class="font-serif text-lg tracking-widest font-bold">ELIZA CHENG</span>
            <span class="text-[9px] tracking-[0.25em] text-brand-gold uppercase mt-1">Commercial Design & Media Integrator</span>
        </div>

        <p class="text-xs text-gray-500">
            © 2026 ELIZA CHENG 鄭皓詩. All rights reserved.
        </p>

        <div class="flex gap-4 text-sm text-brand-gold">
            <a href="#" class="hover:text-white transition-colors"><i class="fa-brands fa-instagram"></i></a>
            <a href="#" class="hover:text-white transition-colors"><i class="fa-brands fa-behance"></i></a>
            <a href="#" class="hover:text-white transition-colors"><i class="fa-solid fa-paper-plane"></i></a>
        </div>
    </div>
</footer>

</body>
</html>
