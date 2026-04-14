<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>鲜朗猫粮 - 创新包装与积分活动</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/css/all.min.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.1/css/v4-shims.min.css" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#2D7D32',
                        secondary: '#81C784',
                        accent: '#FFB74D',
                        neutral: '#F5F5F5',
                        dark: '#263238'
                    },
                    fontFamily: {
                        inter: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto {
                content-visibility: auto;
            }
            .text-shadow {
                text-shadow: 0 2px 4px rgba(0,0,0,0.1);
            }
            .card-hover {
                transition: all 0.3s ease;
            }
            .card-hover:hover {
                transform: translateY(-5px);
                box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            }
        }
    </style>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        html {
            scroll-behavior: smooth;
        }
        
        body {
            font-family: 'Inter', sans-serif;
        }
        
        .hero-bg {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }
        
        .section-divider {
            height: 1px;
            background: linear-gradient(to right, transparent, #e0e0e0, transparent);
        }
        
        .step-number {
            background: linear-gradient(135deg, #2D7D32, #81C784);
        }
        
        .floating-animation {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }
        
        .pulse-animation {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body class="bg-white text-dark">
    <!-- 导航栏 -->
    <nav class="fixed top-0 w-full bg-white/90 backdrop-blur-sm shadow-sm z-50 transition-all duration-300" id="navbar">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fas fa-paw text-primary text-2xl"></i>
                <span class="text-xl font-bold text-primary">鲜朗猫粮</span>
            </div>
            
            <div class="hidden md:flex space-x-8">
                <a href="#packaging" class="text-gray-700 hover:text-primary transition-colors">包装设计</a>
                <a href="#points" class="text-gray-700 hover:text-primary transition-colors">积分获取</a>
                <a href="#rewards" class="text-gray-700 hover:text-primary transition-colors">积分奖励</a>
                <a href="#faq" class="text-gray-700 hover:text-primary transition-colors">常见问题</a>
            </div>
            
            <button class="md:hidden text-gray-700" id="mobile-menu-btn">
                <i class="fas fa-bars text-xl"></i>
            </button>
        </div>
        
        <!-- 移动端菜单 -->
        <div class="md:hidden hidden bg-white shadow-lg absolute w-full" id="mobile-menu">
            <div class="container mx-auto px-4 py-3 flex flex-col space-y-4">
                <a href="#packaging" class="text-gray-700 hover:text-primary transition-colors py-2">包装设计</a>
                <a href="#points" class="text-gray-700 hover:text-primary transition-colors py-2">积分获取</a>
                <a href="#rewards" class="text-gray-700 hover:text-primary transition-colors py-2">积分奖励</a>
                <a href="#faq" class="text-gray-700 hover:text-primary transition-colors py-2">常见问题</a>
            </div>
        </div>
    </nav>

    <!-- 英雄区域 - 第一张图片 -->
    <section class="hero-bg pt-24 pb-16 md:pt-32 md:pb-24">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-10 md:mb-0">
                    <h1 class="text-[clamp(2rem,5vw,3.5rem)] font-bold text-dark mb-4 text-shadow">
                        创新包装<br>
                        <span class="text-primary">环保养宠新体验</span>
                    </h1>
                    <p class="text-lg md:text-xl text-gray-600 mb-8 max-w-lg">
                        鲜朗猫粮推出全新可食用猫草种子纸包装，不仅环保可持续，还能让你和猫咪一起体验种植的乐趣。
                    </p>
                    <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#packaging" class="bg-primary hover:bg-primary/90 text-white font-medium py-3 px-8 rounded-lg transition-all shadow-lg hover:shadow-xl text-center">
                            了解包装设计
                        </a>
                        <a href="#points" class="bg-white hover:bg-gray-50 text-primary border border-primary font-medium py-3 px-8 rounded-lg transition-all shadow hover:shadow-md text-center">
                            查看积分活动
                        </a>
                    </div>
                </div>
                <div class="md:w-1/2 flex justify-center">
                    <div class="floating-animation">
                        <div class="bg-white rounded-2xl shadow-2xl p-6 max-w-md">
                            <div class="aspect-w-1 aspect-h-1 mb-4">
                                <!-- 第一张图片：核心包装展示 -->
                                <div class="w-full h-64 rounded-xl overflow-hidden">
                                    <img src="https://p6-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/f3e20bd10ab5499b9f326deee2bf8638.png~tplv-a9rns2rl98-image.png?lk3s=8e244e95&rcl=20260312190009304B346C2396D94AD3F0&rrcfp=dafada99&x-expires=2089537210&x-signature=MI9Sk9HArx4k2ihVvnh2E7%2F%2F48o%3D" 
                                         alt="鲜朗猫粮包装设计" 
                                         class="w-full h-full object-cover">
                                </div>
                            </div>
                            <h3 class="text-xl font-bold text-center mb-2">可食用猫草种子纸</h3>
                            <p class="text-gray-600 text-center">三层环保包装，中间层为可食用猫草种子纸</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 核心包装设计 - 第二张图片 -->
    <section id="packaging" class="py-16 md:py-24">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-dark mb-4">核心包装设计</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    我们采用创新的三层包装结构，既保证猫粮的新鲜度，又实现了环保可持续的理念
                </p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8 mb-16">
                <!-- 第一层 -->
                <div class="bg-neutral rounded-xl p-6 card-hover">
                    <div class="w-16 h-16 step-number rounded-full flex items-center justify-center text-white font-bold text-xl mb-6">
                        1
                    </div>
                    <h3 class="text-xl font-bold mb-4">可降解塑料外层</h3>
                    <p class="text-gray-600 mb-4">
                        第一层为可降解塑料材质，主要起到防水密封的作用，确保猫粮在运输和储存过程中保持新鲜。
                    </p>
                    <div class="flex items-center text-primary">
                        <i class="fas fa-shield-alt mr-2"></i>
                        <span class="font-medium">防水密封保护</span>
                    </div>
                </div>
                
                <!-- 第二层 -->
                <div class="bg-neutral rounded-xl p-6 card-hover">
                    <div class="w-16 h-16 step-number rounded-full flex items-center justify-center text-white font-bold text-xl mb-6">
                        2
                    </div>
                    <h3 class="text-xl font-bold mb-4">可食用猫草种子纸</h3>
                    <p class="text-gray-600 mb-4">
                        中间层为可食用猫草种子纸，含有猫草种子，用户可以按照说明种植，为猫咪提供新鲜的猫草。
                    </p>
                    <div class="flex items-center text-primary">
                        <i class="fas fa-seedling mr-2"></i>
                        <span class="font-medium">可种植猫草</span>
                    </div>
                </div>
                
                <!-- 第三层 -->
                <div class="bg-neutral rounded-xl p-6 card-hover">
                    <div class="w-16 h-16 step-number rounded-full flex items-center justify-center text-white font-bold text-xl mb-6">
                        3
                    </div>
                    <h3 class="text-xl font-bold mb-4">可降解塑料内层</h3>
                    <p class="text-gray-600 mb-4">
                        第三层同样为可降解塑料材质，与外层形成双重保护，确保猫粮的品质和新鲜度。
                    </p>
                    <div class="flex items-center text-primary">
                        <i class="fas fa-lock mr-2"></i>
                        <span class="font-medium">双重新鲜保护</span>
                    </div>
                </div>
            </div>
            
            <!-- 包装展示 - 插入第二张图片 -->
            <div class="bg-white rounded-2xl shadow-xl p-8 md:p-12">
                <div class="flex flex-col md:flex-row items-center">
                    <div class="md:w-1/2 mb-8 md:mb-0">
                        <h3 class="text-2xl font-bold mb-4">包装特色</h3>
                        <ul class="space-y-4">
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                                <span>三层环保包装设计，100%可降解材料</span>
                            </li>
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                                <span>中间层为可食用猫草种子纸，可种植出新鲜猫草</span>
                            </li>
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                                <span>积分激励活动印在包装袋上，扫码即可参与</span>
                            </li>
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-primary mt-1 mr-3"></i>
                                <span>防水密封设计，确保猫粮新鲜持久</span>
                            </li>
                        </ul>
                    </div>
                    <div class="md:w-1/2">
                        <!-- 第二张图片：包装细节展示 -->
                        <div class="bg-gradient-to-br from-secondary/20 to-primary/20 rounded-xl p-4 text-center">
                            <div class="w-full h-64 rounded-lg overflow-hidden mb-4">
                                <img src="https://p6-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/你的第二张图片URL.png~tplv-a9rns2rl98-image.png" 
                                     alt="鲜朗包装三层结构展示" 
                                     class="w-full h-full object-cover">
                            </div>
                            <h4 class="text-xl font-bold mb-2">鲜朗环保包装</h4>
                            <p class="text-gray-600">可食用猫草种子纸包装</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 积分获取 -->
    <section id="points" class="py-16 md:py-24 bg-neutral">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-dark mb-4">积分获取方式</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    通过简单的步骤即可获取积分，兑换丰富的奖励
                </p>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12">
                <!-- 扫码登录领积分 -->
                <div class="bg-white rounded-xl p-8 shadow-lg">
                    <div class="flex items-center mb-6">
                        <div class="w-12 h-12 bg-primary/10 rounded-lg flex items-center justify-center mr-4">
                            <i class="fas fa-qrcode text-primary text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold">扫码登录领积分</h3>
                    </div>
                    
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">1</div>
                            <p class="text-gray-700">在猫粮包装袋内侧找到鲜朗服务号二维码（二维码仅可使用一次）</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">2</div>
                            <p class="text-gray-700">使用微信扫描二维码，直接关注鲜朗服务号</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">3</div>
                            <p class="text-gray-700">在服务号主页点击"积分打卡"选项卡（位于"关于鲜朗"和"防伪查询"中间）</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">4</div>
                            <p class="text-gray-700">点击链接跳转页面，登录后即可查看"我的积分"、"我要打卡"、"积分激励"选项卡</p>
                        </div>
                    </div>
                    
                    <div class="mt-8 p-4 bg-primary/5 rounded-lg border border-primary/20">
                        <p class="text-sm text-gray-600">
                            <i class="fas fa-info-circle text-primary mr-2"></i>
                            首次扫码登录即可获得50积分奖励
                        </p>
                    </div>
                </div>
                
                <!-- 用户打卡领积分 -->
                <div class="bg-white rounded-xl p-8 shadow-lg">
                    <div class="flex items-center mb-6">
                        <div class="w-12 h-12 bg-secondary/10 rounded-lg flex items-center justify-center mr-4">
                            <i class="fas fa-camera text-secondary text-xl"></i>
                        </div>
                        <h3 class="text-xl font-bold">用户打卡领积分</h3>
                    </div>
                    
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-secondary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">1</div>
                            <p class="text-gray-700">在小程序内根据要求上传照片或视频</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-secondary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">2</div>
                            <p class="text-gray-700">第1天上传种子纸泡水的图片或视频，获得20积分</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-secondary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">3</div>
                            <p class="text-gray-700">第7天上传种子纸长成植物的图片或视频，获得50积分</p>
                        </div>
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-secondary rounded-full flex items-center justify-center text-white text-sm font-bold mr-4 mt-1">4</div>
                            <p class="text-gray-700">完成上传要求即可获得相应积分，积分实时到账</p>
                        </div>
                    </div>
                    
                    <div class="mt-8 p-4 bg-secondary/5 rounded-lg border border-secondary/20">
                        <p class="text-sm text-gray-600">
                            <i class="fas fa-lightbulb text-secondary mr-2"></i>
                            连续打卡7天可获得额外积分奖励和参与抽奖资格
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 积分使用与激励 - 第三张图片 -->
    <section id="rewards" class="py-16 md:py-24">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-dark mb-4">积分使用与激励</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    丰富的积分兑换选项和额外奖励，让你享受更多福利
                </p>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12 mb-16">
                <!-- 常规兑换 -->
                <div class="bg-white rounded-xl p-8 shadow-lg card-hover">
                    <div class="text-center mb-8">
                        <div class="w-16 h-16 bg-accent/10 rounded-full flex items-center justify-center mx-auto mb-4">
                            <i class="fas fa-tags text-accent text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold">常规兑换</h3>
                    </div>
                    
                    <div class="space-y-4">
                        <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                            <div class="flex items-center">
                                <i class="fas fa-ticket-alt text-accent mr-3"></i>
                                <span>优惠券</span>
                            </div>
                            <span class="font-medium">20积分</span>
                        </div>
                        <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                            <div class="flex items-center">
                                <i class="fas fa-shopping-bag text-accent mr-3"></i>
                                <span>猫粮试用装</span>
                            </div>
                            <span class="font-medium">50积分</span>
                        </div>
                        <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                            <div class="flex items-center">
                                <i class="fas fa-box text-accent mr-3"></i>
                                <span>正装猫粮</span>
                            </div>
                            <span class="font-medium">200积分</span>
                        </div>
                        <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                            <div class="flex items-center">
                                <i class="fas fa-gift text-accent mr-3"></i>
                                <span>宠物用品</span>
                            </div>
                            <span class="font-medium">800积分</span>
                        </div>
                    </div>
                    
                    <div class="mt-8 text-center">
                        <p class="text-sm text-gray-600">
                            积分兑换商品将在2-3个工作日内发货
                        </p>
                    </div>
                </div>
                
                <!-- 额外奖励 - 插入第三张图片 -->
                <div class="bg-white rounded-xl p-8 shadow-lg card-hover">
                    <div class="text-center mb-8">
                        <!-- 第三张图片：积分奖励展示 -->
                        <div class="w-full h-48 rounded-lg overflow-hidden mb-4">
                            <img src="https://p6-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/你的第三张图片URL.png~tplv-a9rns2rl98-image.png" 
                                 alt="积分奖励展示" 
                                 class="w-full h-full object-cover">
                        </div>
                        <h3 class="text-xl font-bold">额外奖励</h3>
                    </div>
                    
                    <div class="space-y-6">
                        <div class="p-4 border border-gray-200 rounded-lg">
                            <h4 class="font-bold mb-2">月度抽奖</h4>
                            <p class="text-gray-600 text-sm mb-3">每月抽取100名7天连续打卡用户</p>
                            <div class="flex items-center text-primary">
                                <i class="fas fa-gift mr-2"></i>
                                <span>200积分 + 猫粮试用装</span>
                            </div>
                        </div>
                        
                        <div class="p-4 border border-gray-200 rounded-lg">
                            <h4 class="font-bold mb-2">环保养宠大使积分赛</h4>
                            <p class="text-gray-600 text-sm mb-3">每月评选30名积分赛优胜者</p>
                            <div class="flex items-center text-primary">
                                <i class="fas fa-medal mr-2"></i>
                                <span>品牌定制奖牌 + 300积分 + 正装猫粮</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="mt-8 text-center">
                        <p class="text-sm text-gray-600">
                            活动每月1日开始，月底进行评选和抽奖
                        </p>
                    </div>
                </div>
            </div>
            
            <!-- 积分规则 -->
            <div class="bg-white rounded-xl p-8 shadow-lg">
                <h3 class="text-xl font-bold mb-6 text-center">积分规则说明</h3>
                <div class="grid md:grid-cols-3 gap-6">
                    <div class="text-center">
                        <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-3">
                            <i class="fas fa-plus text-primary"></i>
                        </div>
                        <h4 class="font-bold mb-2">积分获取</h4>
                        <p class="text-sm text-gray-600">扫码登录获得10积分，每日打卡获得20-50积分</p>
                    </div>
                    <div class="text-center">
                        <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-3">
                            <i class="fas fa-exchange-alt text-primary"></i>
                        </div>
                        <h4 class="font-bold mb-2">积分使用</h4>
                        <p class="text-sm text-gray-600">积分可兑换商品，有效期为获得后12个月</p>
                    </div>
                    <div class="text-center">
                        <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-3">
                            <i class="fas fa-shield-alt text-primary"></i>
                        </div>
                        <h4 class="font-bold mb-2">积分安全</h4>
                        <p class="text-sm text-gray-600">每个二维码仅可使用一次，积分不可转让或提现</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 常见问题 -->
    <section id="faq" class="py-16 md:py-24 bg-neutral">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-dark mb-4">常见问题</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">
                    关于包装和积分活动的常见问题解答
                </p>
            </div>
            
            <div class="max-w-3xl mx-auto">
                <div class="space-y-4">
                    <!-- FAQ 项目 -->
                    <div class="bg-white rounded-lg shadow">
                        <button class="faq-question w-full flex justify-between items-center p-6 text-left font-medium">
                            <span>猫草种子纸如何种植？</span>
                            <i class="fas fa-chevron-down text-gray-400 transition-transform"></i>
                        </button>
                        <div class="faq-answer hidden p-6 pt-0 text-gray-600 border-t border-gray-100">
                            <p>将种子纸从包装中取出，浸泡在水中2-3小时，然后放在湿润的土壤上，保持土壤湿润，放在阳光充足的地方，7-10天即可长出猫草。</p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-lg shadow">
                        <button class="faq-question w-full flex justify-between items-center p-6 text-left font-medium">
                            <span>积分可以转让给其他用户吗？</span>
                            <i class="fas fa-chevron-down text-gray-400 transition-transform"></i>
                        </button>
                        <div class="faq-answer hidden p-6 pt-0 text-gray-600 border-t border-gray-100">
                            <p>积分不可转让或提现，仅限本人使用。每个二维码仅可绑定一个账号，无法重复使用。</p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-lg shadow">
                        <button class="faq-question w-full flex justify-between items-center p-6 text-left font-medium">
                            <span>包装材料是否安全环保？</span>
                            <i class="fas fa-chevron-down text-gray-400 transition-transform"></i>
                        </button>
                        <div class="faq-answer hidden p-6 pt-0 text-gray-600 border-t border-gray-100">
                            <p>包装采用100%可降解材料，外层和内层为可降解塑料，中间层为可食用猫草种子纸，完全环保安全，对环境无污染。</p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-lg shadow">
                        <button class="faq-question w-full flex justify-between items-center p-6 text-left font-medium">
                            <span>积分兑换的商品如何发货？</span>
                            <i class="fas fa-chevron-down text-gray-400 transition-transform"></i>
                        </button>
                        <div class="faq-answer hidden p-6 pt-0 text-gray-600 border-t border-gray-100">
                            <p>积分兑换的商品将在2-3个工作日内发货，全国包邮。您可以在小程序中查看物流信息。</p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-lg shadow">
                        <button class="faq-question w-full flex justify-between items-center p-6 text-left font-medium">
                            <span>连续打卡中断了怎么办？</span>
                            <i class="fas fa-chevron-down text-gray-400 transition-transform"></i>
                        </button>
                        <div class="faq-answer hidden p-6 pt-0 text-gray-600 border-t border-gray-100">
                            <p>如果连续打卡中断，您可以重新开始打卡，但将失去当月连续打卡奖励的资格。建议您设置提醒，确保按时打卡。</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="bg-dark text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fas fa-paw text-secondary text-2xl"></i>
                        <span class="text-xl font-bold">鲜朗猫粮</span>
                    </div>
                    <p class="text-gray-400 mb-4">
                        致力于为猫咪提供健康、环保的优质猫粮，让每一只猫咪都能享受健康快乐的生活。
                    </p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition-colors">
                            <i class="fab fa-weixin text-xl"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white transition-colors">
                            <i class="fab fa-weibo text-xl"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white transition-colors">
                            <i class="fab fa-qq text-xl"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">产品服务</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">产品介绍</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">购买渠道</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">售后服务</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">防伪查询</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">关于我们</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">品牌故事</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">企业理念</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">新闻动态</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">招贤纳士</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-bold mb-4">联系我们</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li class="flex items-center">
                            <i class="fas fa-phone mr-2"></i>
                            <span>400-123-4567</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-envelope mr-2"></i>
                            <span>service@xianlang.com</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-map-marker-alt mr-2"></i>
                            <span>北京市朝阳区xxx大厦</span>
                        </li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-gray-400">
                <p>© 2024 鲜朗猫粮 版权所有 | 京ICP备12345678号</p>
            </div>
        </div>
    </footer>

    <!-- JavaScript -->
    <script>
        // 移动端菜单切换
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // 导航栏滚动效果
        const navbar = document.getElementById('navbar');
        
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('py-2', 'shadow');
                navbar.classList.remove('py-3');
            } else {
                navbar.classList.add('py-3');
                navbar.classList.remove('py-2', 'shadow');
            }
        });
        
        // FAQ 折叠效果
        const faqQuestions = document.querySelectorAll('.faq-question');
        
        faqQuestions.forEach(question => {
            question.addEventListener('click', () => {
                const answer = question.nextElementSibling;
                const icon = question.querySelector('i');
                
                answer.classList.toggle('hidden');
                icon.classList.toggle('rotate-180');
            });
        });
        
        // 平滑滚动
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // 关闭移动端菜单
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
    </script>
</body>
</html>