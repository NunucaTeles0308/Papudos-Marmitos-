#código do aplicativo

<!DOCTYPE html>
<html lang="pt-BR" class="dark" id="htmlRoot">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Papudos Marmitos | Taverna Viking & Frutos do Mar</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        viking: {
                            bg: '#0B1E33',       // Azul Oceânico Profundo e Elegante
                            card: '#132F4C',     // Azul Rúnico Nobre
                            elevated: '#1D446E', // Azul Aço Iluminado
                            accent: '#2B629B',   // Azul Destaque
                            silver: '#BAE6FD',   // Azul Gelo Prateado
                            brightSilver: '#F0F9FF',
                            highlight: '#93C5FD',
                            eco: '#34D399',      // Verde Esmeralda Sustentável
                            ocean: '#38BDF8',    // Azul Oceano Vibrante
                            gold: '#FBBF24'      // Dourado Viking
                        }
                    },
                    fontFamily: {
                        cinzel: ['Cinzel', 'serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        html {
            font-size: 16px;
            transition: font-size 0.2s ease-in-out;
        }
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #0B1E33;
            color: #F0F9FF;
            background-image: radial-gradient(circle at 50% 0%, rgba(56, 189, 248, 0.12) 0%, transparent 65%);
        }
        .font-cinzel { font-family: 'Cinzel', serif; }
        .silver-border {
            border: 1px solid rgba(186, 230, 253, 0.22);
            box-shadow: 0 8px 30px -4px rgba(0, 0, 0, 0.45), inset 0 0 15px rgba(186, 230, 253, 0.04);
        }
        .silver-border-glow:hover, .silver-border-glow:focus-within {
            border-color: rgba(240, 249, 255, 0.75);
            box-shadow: 0 0 28px rgba(56, 189, 248, 0.35);
            transform: translateY(-2px);
        }
        /* Modo Alto Contraste para Acessibilidade */
        body.high-contrast {
            background-color: #000000 !important;
            background-image: none !important;
            color: #FFFFFF !important;
        }
        body.high-contrast * {
            border-color: #FFFFFF !important;
            box-shadow: none !important;
        }
        body.high-contrast header,
        body.high-contrast section > div,
        body.high-contrast button,
        body.high-contrast input,
        body.high-contrast select {
            background-color: #000000 !important;
            color: #FFFF00 !important;
        }
        body.high-contrast button {
            outline: 2px solid #FFFFFF !important;
        }

        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #0B1E33; }
        ::-webkit-scrollbar-thumb { background: #1D446E; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #38BDF8; }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-viking-ocean selection:text-viking-bg">

    <!-- NOTIFICAÇÃO TOAST ELEGANTE (Substitui alert()) -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none max-w-sm w-full px-4"></div>

    <!-- BARRA DE NAVEGAÇÃO & ACESSIBILIDADE UNIVERSAL -->
    <header class="w-full bg-viking-card/95 backdrop-blur-md border-b border-viking-silver/20 sticky top-0 z-40 px-4 py-3" role="banner">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
            
            <!-- Identidade da Marca -->
            <div class="flex items-center gap-3 cursor-pointer group" onclick="navigateTo('dashboard')">
                <div class="w-11 h-11 rounded-full bg-gradient-to-br from-viking-elevated to-viking-bg silver-border flex items-center justify-center text-viking-ocean group-hover:scale-105 transition-transform">
                    <i data-lucide="fish" class="w-6 h-6"></i>
                </div>
                <div>
                    <h1 class="font-cinzel font-bold text-lg md:text-xl text-viking-brightSilver tracking-wider flex items-center gap-2">
                        PAPUDOS MARMITOS
                    </h1>
                    <span class="text-[11px] text-viking-ocean font-semibold flex items-center gap-1">
                        <i data-lucide="waves" class="w-3 h-3"></i> Taverna Viking & Frutos do Mar Refinados
                    </span>
                </div>
            </div>

            <!-- Controles de Acessibilidade e Ações Rápidas -->
            <nav aria-label="Acessibilidade e Navegação" class="flex items-center gap-2 flex-wrap">
                
                <!-- 1. Controle de Tamanho das Letras (A- / A / A+) -->
                <div class="flex items-center bg-viking-bg/90 silver-border rounded-xl p-1" role="group" aria-label="Tamanho das Letras">
                    <button type="button" onclick="changeFontSize(-1)" title="Diminuir Letra (A-)" class="px-2.5 py-1 text-xs font-extrabold text-viking-silver hover:bg-viking-elevated hover:text-white rounded-lg transition-all">A-</button>
                    <button type="button" onclick="resetFontSize()" title="Tamanho Padrão (A)" class="px-2.5 py-1 text-xs font-extrabold text-viking-silver hover:bg-viking-elevated hover:text-white rounded-lg transition-all">A</button>
                    <button type="button" onclick="changeFontSize(1)" title="Aumentar Letra (A+)" class="px-2.5 py-1 text-xs font-extrabold text-viking-silver hover:bg-viking-elevated hover:text-white rounded-lg transition-all">A+</button>
                </div>

                <!-- 2. Intérprete / Leitor de Voz -->
                <button type="button" id="btnVoiceToggle" onclick="toggleVoiceReadout()" title="Ativar ou Desativar Leitor de Voz" class="flex items-center gap-1.5 px-3 py-2 text-xs font-bold rounded-xl bg-viking-elevated silver-border hover:bg-viking-accent text-viking-brightSilver transition-all">
                    <i data-lucide="volume-2" class="w-4 h-4 text-viking-ocean"></i>
                    <span id="voiceStatusText">Voz: OFF</span>
                </button>

                <!-- 3. Alto Contraste -->
                <button type="button" id="btnContrastToggle" onclick="toggleHighContrast()" title="Alternar Alto Contraste" class="flex items-center gap-1.5 px-3 py-2 text-xs font-bold rounded-xl bg-viking-elevated silver-border hover:bg-viking-accent text-viking-brightSilver transition-all">
                    <i data-lucide="eye" class="w-4 h-4 text-viking-silver"></i>
                    <span class="hidden md:inline">Contraste</span>
                </button>

                <!-- Pontos Guardião dos Mares -->
                <button type="button" onclick="navigateTo('pact')" title="Seus Pontos Anti-Desperdício" class="flex items-center gap-1.5 px-3 py-2 text-xs font-bold rounded-xl bg-viking-eco/15 border border-viking-eco/40 text-viking-eco hover:bg-viking-eco/25 transition-all">
                    <i data-lucide="award" class="w-4 h-4"></i>
                    <span id="headerPointsBadge">150 pts</span>
                </button>

                <!-- Painel Gestor -->
                <button type="button" onclick="navigateTo('adminPanel')" title="Visão do Proprietário / Gerência" class="flex items-center gap-1.5 px-3 py-2 text-xs font-bold rounded-xl bg-viking-gold/15 border border-viking-gold/40 text-viking-gold hover:bg-viking-gold/25 transition-all">
                    <i data-lucide="bar-chart-3" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Painel Gestor</span>
                </button>

                <!-- Carrinho Barquinho Drakkar -->
                <button type="button" onclick="toggleDrakkarDrawer()" id="btnDrakkarCart" title="Abrir Sacola Drakkar" class="relative p-2.5 rounded-xl bg-viking-elevated silver-border hover:bg-viking-accent transition-all">
                    <i data-lucide="anchor" class="w-5 h-5 text-viking-silver"></i>
                    <span id="drakkarBadge" class="absolute -top-1.5 -right-1.5 bg-viking-ocean text-viking-bg font-extrabold text-[10px] w-5 h-5 rounded-full flex items-center justify-center shadow">0</span>
                </button>
            </nav>
        </div>
    </header>

    <!-- CONTEÚDO PRINCIPAL -->
    <main id="mainAppContainer" class="max-w-6xl mx-auto w-full p-4 md:p-6 flex-grow flex flex-col justify-center" role="main">

        <!-- TELA 1: LOGIN E PRIMEIRO CADASTRO -->
        <section id="screenAuth" class="w-full max-w-md mx-auto space-y-6">
            <div class="bg-viking-card p-6 md:p-8 rounded-3xl silver-border shadow-2xl relative overflow-hidden">
                <div class="text-center space-y-2 mb-6">
                    <div class="w-16 h-16 rounded-2xl bg-viking-elevated silver-border flex items-center justify-center mx-auto text-viking-ocean mb-3">
                        <i data-lucide="fish" class="w-9 h-9"></i>
                    </div>
                    <h2 id="authCardTitle" class="font-cinzel text-2xl font-bold tracking-wider text-viking-brightSilver">Papudos Marmitos</h2>
                    <p id="authCardSubtitle" class="text-xs text-viking-highlight">Entre com seu CPF e senha para acessar o salão e os pratos de frutos do mar</p>
                </div>

                <!-- FORMULÁRIO DE LOGIN -->
                <form id="formLogin" onsubmit="handleLoginSubmit(event)" class="space-y-4">
                    <div class="space-y-1.5">
                        <label for="loginCPF" class="block text-xs font-semibold text-viking-silver">CPF do Cliente</label>
                        <div class="relative">
                            <input type="text" id="loginCPF" required placeholder="000.000.000-00" maxlength="14" oninput="formatCPFInput(this)" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl pl-10 pr-3 py-2.5 text-sm text-white focus:outline-none focus:border-viking-ocean">
                            <i data-lucide="id-card" class="w-4 h-4 text-viking-highlight absolute left-3.5 top-3"></i>
                        </div>
                    </div>
                    <div class="space-y-1.5">
                        <label for="loginPassword" class="block text-xs font-semibold text-viking-silver">Senha</label>
                        <div class="relative">
                            <input type="password" id="loginPassword" required placeholder="••••••••" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl pl-10 pr-3 py-2.5 text-sm text-white focus:outline-none focus:border-viking-ocean">
                            <i data-lucide="lock" class="w-4 h-4 text-viking-highlight absolute left-3.5 top-3"></i>
                        </div>
                    </div>
                    <button type="submit" class="w-full py-3 bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver/40 text-viking-brightSilver font-cinzel font-bold text-sm tracking-widest rounded-xl transition-all flex items-center justify-center gap-2 shadow-lg">
                        <span>Entrar na Taverna</span>
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>

                    <button type="button" onclick="quickDemoLogin()" class="w-full py-2.5 bg-viking-eco/15 hover:bg-viking-eco/25 border border-viking-eco/40 text-viking-eco text-xs font-bold rounded-xl transition-all flex items-center justify-center gap-1.5">
                        <i data-lucide="zap" class="w-3.5 h-3.5"></i> Acesso Direto (Demonstração)
                    </button>

                    <div class="text-center pt-2">
                        <button type="button" onclick="switchToRegister()" class="text-xs text-viking-ocean hover:text-white underline font-semibold transition-colors">
                            Não possui cadastro?? Cadastrar-se aqui!!
                        </button>
                    </div>
                </form>

                <!-- FORMULÁRIO DE PRIMEIRO CADASTRO -->
                <form id="formRegister" onsubmit="handleRegisterSubmit(event)" class="space-y-4 hidden">
                    <div class="space-y-1.5">
                        <label for="regCPF" class="block text-xs font-semibold text-viking-silver">CPF</label>
                        <div class="relative">
                            <input type="text" id="regCPF" required placeholder="000.000.000-00" maxlength="14" oninput="formatCPFInput(this)" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl pl-10 pr-3 py-2.5 text-sm text-white focus:outline-none focus:border-viking-ocean">
                            <i data-lucide="id-card" class="w-4 h-4 text-viking-highlight absolute left-3.5 top-3"></i>
                        </div>
                    </div>
                    <div class="space-y-1.5">
                        <label for="regPhone" class="block text-xs font-semibold text-viking-silver">Telefone / WhatsApp</label>
                        <div class="relative">
                            <input type="text" id="regPhone" required placeholder="(13) 99999-9999" oninput="formatPhoneInput(this)" maxlength="15" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl pl-10 pr-3 py-2.5 text-sm text-white focus:outline-none focus:border-viking-ocean">
                            <i data-lucide="phone" class="w-4 h-4 text-viking-highlight absolute left-3.5 top-3"></i>
                        </div>
                    </div>
                    <div class="space-y-1.5">
                        <label for="regPassword" class="block text-xs font-semibold text-viking-silver">Criar Senha</label>
                        <div class="relative">
                            <input type="password" id="regPassword" required placeholder="••••••••" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl pl-10 pr-3 py-2.5 text-sm text-white focus:outline-none focus:border-viking-ocean">
                            <i data-lucide="lock" class="w-4 h-4 text-viking-highlight absolute left-3.5 top-3"></i>
                        </div>
                    </div>
                    <button type="submit" class="w-full py-3 bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver/40 text-viking-brightSilver font-cinzel font-bold text-sm tracking-widest rounded-xl transition-all flex items-center justify-center gap-2 shadow-lg">
                        <span>Finalizar Primeiro Cadastro</span>
                        <i data-lucide="shield-check" class="w-4 h-4"></i>
                    </button>
                    <div class="text-center pt-2">
                        <button type="button" onclick="switchToLogin()" class="text-xs text-viking-silver hover:text-white underline font-semibold">
                            Já possui cadastro? Voltar para o Login
                        </button>
                    </div>
                </form>
            </div>
        </section>

        <!-- TELA 2: DASHBOARD PRINCIPAL -->
        <section id="screenDashboard" class="space-y-8 hidden">
            
            <div class="bg-viking-card/90 p-6 md:p-8 rounded-3xl silver-border relative overflow-hidden">
                <div class="max-w-3xl mx-auto text-center space-y-3">
                    <span class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-full bg-viking-ocean/15 text-viking-ocean border border-viking-ocean/30 text-xs font-bold uppercase tracking-wider">
                        <i data-lucide="fish" class="w-3.5 h-3.5"></i> Especialidade em Frutos do Mar • Pescados Frescos • Sustentabilidade
                    </span>
                    <h2 class="font-cinzel text-2xl md:text-4xl font-extrabold text-viking-brightSilver tracking-wide">
                        Papudos Marmitos & Frutos do Mar
                    </h2>
                    <p class="text-xs sm:text-sm text-viking-highlight leading-relaxed">
                        Desfrute dos melhores pratos de frutos do mar da região, preparados com maestria artesanal e rigoroso compromisso com a preservação dos oceanos e o combate ao desperdício.
                    </p>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 max-w-2xl mx-auto mt-6 text-center text-xs">
                    <div class="bg-viking-bg/80 p-3 rounded-2xl border border-viking-silver/15">
                        <span class="text-viking-highlight block">Marmitas Eco Entregues</span>
                        <strong id="dashMarmitas" class="text-viking-eco text-base font-bold">142 un.</strong>
                    </div>
                    <div class="bg-viking-bg/80 p-3 rounded-2xl border border-viking-silver/15">
                        <span class="text-viking-highlight block">Plástico Evitado no Mar</span>
                        <strong class="text-viking-ocean text-base font-bold">28,4 kg</strong>
                    </div>
                    <div class="col-span-2 sm:col-span-1 bg-viking-bg/80 p-3 rounded-2xl border border-viking-silver/15">
                        <span class="text-viking-highlight block">Seus Pontos Guardião</span>
                        <strong id="dashPoints" class="text-viking-gold text-base font-bold">150 pts</strong>
                    </div>
                </div>
            </div>

            <!-- 4 PILARES DE NAVEGAÇÃO -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- 1. Cardápio de Frutos do Mar -->
                <button type="button" onclick="navigateTo('menu')" class="group p-6 bg-viking-card hover:bg-viking-elevated rounded-2xl silver-border silver-border-glow text-left transition-all duration-300 flex flex-col justify-between h-52">
                    <div class="space-y-2.5">
                        <div class="w-11 h-11 rounded-xl bg-viking-elevated group-hover:bg-viking-accent silver-border flex items-center justify-center text-viking-ocean">
                            <i data-lucide="fish" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-cinzel text-lg font-bold text-viking-brightSilver">Frutos do Mar</h3>
                        <p class="text-xs text-viking-highlight leading-relaxed">Salmão grelhado, polvo, camarões flambados e pratos imperiais exclusivos.</p>
                    </div>
                    <span class="text-xs font-bold text-viking-ocean flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                        Ver Pratos <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </span>
                </button>

                <!-- 2. Reserva de Mesas -->
                <button type="button" onclick="navigateTo('tables')" class="group p-6 bg-viking-card hover:bg-viking-elevated rounded-2xl silver-border silver-border-glow text-left transition-all duration-300 flex flex-col justify-between h-52">
                    <div class="space-y-2.5">
                        <div class="w-11 h-11 rounded-xl bg-viking-elevated group-hover:bg-viking-accent silver-border flex items-center justify-center text-viking-silver">
                            <i data-lucide="calendar-check" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-cinzel text-lg font-bold text-viking-brightSilver">Reserva de Mesas</h3>
                        <p class="text-xs text-viking-highlight leading-relaxed">Garanta seu trono com Pré-Pedido Inteligente para eliminar sobras na cozinha.</p>
                    </div>
                    <span class="text-xs font-bold text-viking-silver flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                        Reservar Mesa <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </span>
                </button>

                <!-- 3. Delivery de Marmitas -->
                <button type="button" onclick="navigateTo('delivery')" class="group p-6 bg-viking-card hover:bg-viking-elevated rounded-2xl silver-border silver-border-glow text-left transition-all duration-300 flex flex-col justify-between h-52">
                    <div class="space-y-2.5">
                        <div class="w-11 h-11 rounded-xl bg-viking-elevated group-hover:bg-viking-accent silver-border flex items-center justify-center text-viking-eco">
                            <i data-lucide="bike" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-cinzel text-lg font-bold text-viking-brightSilver">Delivery Marmitas</h3>
                        <p class="text-xs text-viking-highlight leading-relaxed">Marmitas marinhas sob medida em embalagens biodegradáveis de algas.</p>
                    </div>
                    <span class="text-xs font-bold text-viking-eco flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                        Pedir Entrega <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </span>
                </button>

                <!-- 4. Reserva de Pratos -->
                <button type="button" onclick="navigateTo('dishReserve')" class="group p-6 bg-viking-card hover:bg-viking-elevated rounded-2xl silver-border silver-border-glow text-left transition-all duration-300 flex flex-col justify-between h-52">
                    <div class="space-y-2.5">
                        <div class="w-11 h-11 rounded-xl bg-viking-elevated group-hover:bg-viking-accent silver-border flex items-center justify-center text-viking-gold">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-cinzel text-lg font-bold text-viking-brightSilver">Reserva de Pratos</h3>
                        <p class="text-xs text-viking-highlight leading-relaxed">Encomende banquetes de mariscos e lagostas com antecedência.</p>
                    </div>
                    <span class="text-xs font-bold text-viking-gold flex items-center gap-1 group-hover:translate-x-1 transition-transform">
                        Agendar Prato <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </span>
                </button>
            </div>

            <!-- ALERTA AMBIENTAL & DESPERDÍCIO -->
            <div class="bg-gradient-to-r from-viking-card to-viking-elevated/80 p-6 rounded-3xl border border-viking-eco/40 flex flex-col md:flex-row items-center justify-between gap-5">
                <div class="flex items-start gap-4">
                    <div class="w-12 h-12 rounded-2xl bg-viking-eco/20 border border-viking-eco/40 flex items-center justify-center text-viking-eco shrink-0 mt-1">
                        <i data-lucide="shield-alert" class="w-6 h-6"></i>
                    </div>
                    <div class="space-y-1">
                        <span class="text-[11px] font-extrabold text-viking-eco uppercase tracking-wider">Compromisso com os Mares & Combate ao Desperdício</span>
                        <h4 class="font-cinzel font-bold text-base md:text-lg text-white">Prato Limpo Gera Desconto • Desperdício Gera Taxa Ambiental</h4>
                        <p class="text-xs text-viking-highlight leading-relaxed max-w-2xl">
                            Valorizamos cada pescado artesanal. Quem consome sem desperdício ganha <strong class="text-viking-eco">Pontos Guardião dos Mares</strong> para descontos reais. Sobras excessivas no prato geram <strong class="text-amber-300">taxa educativa de +25%</strong> revertida para limpeza de praias.
                        </p>
                    </div>
                </div>
                <button type="button" onclick="navigateTo('pact')" class="px-5 py-3 bg-viking-eco text-viking-bg font-extrabold text-xs rounded-xl hover:brightness-110 transition-all shrink-0 shadow-lg">
                    Conhecer Regras & Pontos
                </button>
            </div>
        </section>

        <!-- TELA 3: CARDÁPIO DE FRUTOS DO MAR -->
        <section id="screenMenu" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-viking-gold flex items-center gap-1.5 mb-1">
                        <i data-lucide="crown" class="w-3.5 h-3.5"></i> Alta Gastronomia Marinha • Chef da Taverna
                    </span>
                    <h2 class="font-cinzel text-2xl md:text-3xl font-bold text-viking-brightSilver">Cardápio Imperial de Frutos do Mar</h2>
                    <p class="text-xs text-viking-highlight">Pratos autorais empratados com perfeição, pescados nobres frescos e zero desperdício</p>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Início
                </button>
            </div>

            <!-- Filtros por Categoria de Frutos do Mar -->
            <div class="flex flex-wrap gap-2" id="menuCategoryFilters">
                <button type="button" onclick="filterSeafoodCategory('todos')" data-cat="todos" class="cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-ocean text-viking-bg transition-all shadow">Todos os Pratos</button>
                <button type="button" onclick="filterSeafoodCategory('crustaceos')" data-cat="crustaceos" class="cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-card border border-viking-silver/25 text-viking-silver hover:bg-viking-elevated transition-all">Lagostas & Camarões</button>
                <button type="button" onclick="filterSeafoodCategory('pescados')" data-cat="pescados" class="cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-card border border-viking-silver/25 text-viking-silver hover:bg-viking-elevated transition-all">Pescados Nobres</button>
                <button type="button" onclick="filterSeafoodCategory('moluscos')" data-cat="moluscos" class="cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-card border border-viking-silver/25 text-viking-silver hover:bg-viking-elevated transition-all">Polvo, Vieiras & Paellas</button>
            </div>

            <div id="menuItemsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- TELA 4: RESERVA DE MESAS -->
        <section id="screenTables" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Reserva de Mesas e Tronos</h2>
                    <p class="text-xs text-viking-highlight">Planejamento inteligente para zerar o desperdício na cozinha</p>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Início
                </button>
            </div>

            <form onsubmit="handleTableReservation(event)" class="bg-viking-card p-6 md:p-8 rounded-3xl silver-border space-y-5 max-w-xl mx-auto">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                        <label for="tableDate" class="block text-xs font-semibold text-viking-silver">Data do Banquete</label>
                        <input type="date" id="tableDate" required class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl px-3 py-2.5 text-xs text-white">
                    </div>
                    <div class="space-y-1.5">
                        <label for="tableTime" class="block text-xs font-semibold text-viking-silver">Horário</label>
                        <select id="tableTime" required class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl px-3 py-2.5 text-xs text-white">
                            <option value="12:30">12:30 - Almoço dos Navegadores</option>
                            <option value="19:30">19:30 - Banquete Noturno de Frutos do Mar</option>
                            <option value="21:00">21:00 - Ceia Valhalla</option>
                        </select>
                    </div>
                </div>
                <div class="space-y-1.5">
                    <label for="tableGuests" class="block text-xs font-semibold text-viking-silver">Quantidade de Guerreiros (Lugares)</label>
                    <select id="tableGuests" required class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl px-3 py-2.5 text-xs text-white">
                        <option value="2">Mesa para 2 Guerreiros</option>
                        <option value="4" selected>Mesa para 4 Guerreiros (Clã)</option>
                        <option value="6">Mesa para 6 Guerreiros (Esquadra)</option>
                        <option value="10">Mesa Real (Até 10 Guerreiros)</option>
                    </select>
                </div>
                <div class="p-4 rounded-2xl bg-viking-eco/10 border border-viking-eco/30 flex items-start gap-3">
                    <input type="checkbox" id="tablePreOrder" checked class="w-4 h-4 mt-0.5 accent-emerald-400">
                    <label for="tablePreOrder" class="text-xs cursor-pointer leading-relaxed">
                        <strong class="text-viking-eco block">Ativar Pré-Pedido Inteligente (+40 Pontos Guardião)</strong>
                        <span class="text-viking-highlight">Garante a quantidade exata de pescados frescos, evitando sobras e protegendo os estoques marinhos.</span>
                    </label>
                </div>
                <button type="submit" class="w-full py-3.5 bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver/40 text-viking-brightSilver font-cinzel font-bold text-sm tracking-widest rounded-xl transition-all shadow-lg flex items-center justify-center gap-2">
                    <i data-lucide="anchor" class="w-4 h-4"></i>
                    <span>Adicionar Reserva ao Barquinho</span>
                </button>
            </form>
        </section>

        <!-- TELA 5: DELIVERY DE MARMITAS DE FRUTOS DO MAR -->
        <section id="screenDelivery" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <span class="text-[11px] font-bold text-viking-eco flex items-center gap-1.5 mb-1">
                        <i data-lucide="leaf" class="w-3.5 h-3.5"></i> Embalagens Biodegradáveis de Algas • Zero Plástico nos Oceanos
                    </span>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Delivery Drakkar (Marmitas de Frutos do Mar)</h2>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Início
                </button>
            </div>

            <div class="bg-viking-card p-5 rounded-2xl silver-border grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
                <div class="md:col-span-7 space-y-1.5">
                    <label for="deliveryAddress" class="block text-xs font-semibold text-viking-silver">Endereço de Entrega</label>
                    <input type="text" id="deliveryAddress" value="Av. Bartolomeu de Gusmão, 120 - Santos" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl px-3 py-2.5 text-xs text-white">
                </div>
                <div class="md:col-span-5 space-y-1.5">
                    <label for="deliveryZone" class="block text-xs font-semibold text-viking-silver">Modalidade de Entrega Sustentável</label>
                    <select id="deliveryZone" onchange="updateDeliveryFee()" class="w-full bg-viking-bg border border-viking-silver/30 rounded-xl px-3 py-2.5 text-xs text-white">
                        <option value="5.00">Bike Elétrica Eco (Até 4km) — R$ 5,00</option>
                        <option value="8.50">Rota Urbana Compartilhada — R$ 8,50</option>
                        <option value="0.00">Retirada na Taverna (Zero Emissão) — Grátis</option>
                    </select>
                </div>
            </div>

            <div id="deliveryItemsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- TELA 6: RESERVA DE PRATOS -->
        <section id="screenDishReserve" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Reserva Antecipada de Pratos Especiais</h2>
                    <p class="text-xs text-viking-highlight">Encomende pratos de frutos do mar com antecedência para otimizar insumos e ganhar pontos</p>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Início
                </button>
            </div>
            <div id="dishReserveGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- TELA 7: PACTO ANTI-DESPERDÍCIO & PONTOS -->
        <section id="screenPact" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-viking-eco">ODS 12 & ODS 14 • Educação Ambiental</span>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Pacto Anti-Desperdício & Pontos Guardião dos Mares</h2>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Início
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="bg-viking-card p-6 rounded-3xl border border-amber-400/50 space-y-3">
                    <div class="flex items-center gap-3">
                        <div class="w-11 h-11 rounded-xl bg-amber-500/20 text-amber-300 flex items-center justify-center shrink-0">
                            <i data-lucide="alert-triangle" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-cinzel text-base font-bold text-white">Taxa por Desperdício (+25%)</h3>
                    </div>
                    <p class="text-xs sm:text-sm text-viking-highlight leading-relaxed">
                        Oferecemos marmitas e pratos em porções medidas para que você saboreie sem excessos. Caso ocorra desperdício injustificado de alimentos no prato, aplica-se uma <strong class="text-amber-300">taxa de conscientização de +25%</strong>, destinada 100% à limpeza de praias e proteção da vida marinha.
                    </p>
                </div>

                <div class="bg-viking-card p-6 rounded-3xl border border-viking-eco/50 space-y-3">
                    <div class="flex items-center gap-3">
                        <div class="w-11 h-11 rounded-xl bg-viking-eco/20 text-viking-eco flex items-center justify-center shrink-0">
                            <i data-lucide="award" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-cinzel text-base font-bold text-white">Pontos Guardião dos Mares</h3>
                    </div>
                    <p class="text-xs sm:text-sm text-viking-highlight leading-relaxed">
                        Cada pedido com prato limpo (<strong class="text-viking-eco">+50 pts</strong>), reserva antecipada (<strong class="text-viking-ocean">+40 pts</strong>) ou entrega ecológica acumula pontos convertidos em <strong class="text-white">descontos diretos em reais</strong> no fechamento da sua sacola!
                    </p>
                </div>
            </div>

            <div class="bg-viking-card p-6 rounded-3xl silver-border flex flex-col sm:flex-row items-center justify-between gap-4">
                <div>
                    <span class="text-xs text-viking-highlight">Seu Saldo Disponível para Descontos:</span>
                    <p id="pactBalance" class="font-cinzel text-2xl font-bold text-viking-eco">150 Pontos (Equivale a R$ 22,50 OFF)</p>
                </div>
                <button type="button" onclick="completeEcoQuiz()" class="px-5 py-3 rounded-xl bg-viking-eco text-viking-bg font-extrabold text-xs hover:brightness-110 transition-all flex items-center gap-2 shadow-lg">
                    <i data-lucide="sparkles" class="w-4 h-4"></i> Assinar Compromisso Oceânico (+50 pts)
                </button>
            </div>
        </section>

        <!-- TELA 8: CHECKOUT & PAGAMENTO -->
        <section id="screenCheckout" class="space-y-6 hidden max-w-2xl mx-auto w-full">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Finalização do Pedido</h2>
                    <p class="text-xs text-viking-highlight">Auditoria anti-desperdício, resgate de pontos e pagamento</p>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar
                </button>
            </div>

            <div class="bg-viking-card p-6 rounded-3xl silver-border space-y-5 text-xs">
                <h3 class="font-cinzel text-sm font-bold text-white">Simulação de Consumo Consciente</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <label class="p-3.5 rounded-2xl bg-viking-bg/80 border border-viking-eco/40 flex items-start gap-2.5 cursor-pointer">
                        <input type="radio" name="wasteAudit" value="clean" checked onchange="setWasteStatus('clean')" class="mt-0.5 accent-emerald-400">
                        <div>
                            <strong class="text-viking-eco block">Consumo Integral (Zero Sobras)</strong>
                            <span class="text-viking-highlight">Ganha +50 Pontos Guardião dos Mares!</span>
                        </div>
                    </label>
                    <label class="p-3.5 rounded-2xl bg-viking-bg/80 border border-amber-400/40 flex items-start gap-2.5 cursor-pointer">
                        <input type="radio" name="wasteAudit" value="wasted" onchange="setWasteStatus('wasted')" class="mt-0.5 accent-amber-400">
                        <div>
                            <strong class="text-amber-300 block">Simular Desperdício (+25% Taxa)</strong>
                            <span class="text-viking-highlight">Taxa revertida ao Fundo Oceânico.</span>
                        </div>
                    </label>
                </div>

                <div class="pt-3 border-t border-viking-silver/15 flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <span class="text-viking-silver font-semibold block">Usar Pontos Guardião dos Mares:</span>
                        <span class="text-[11px] text-viking-highlight">Cada 10 pontos = R$ 1,50 de desconto</span>
                    </div>
                    <button type="button" onclick="toggleUsePoints()" id="btnPointsToggle" class="px-3.5 py-2 rounded-xl bg-viking-eco/20 border border-viking-eco/40 text-viking-eco font-bold transition-all">
                        Aplicar Desconto de Pontos
                    </button>
                </div>

                <div class="space-y-2 pt-3 border-t border-viking-silver/15">
                    <label class="block text-xs font-semibold text-viking-silver">Forma de Pagamento:</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="selectPayment('PIX')" id="payPIX" class="py-2.5 rounded-xl bg-viking-elevated border border-viking-ocean text-white font-bold">PIX Instantâneo</button>
                        <button type="button" onclick="selectPayment('Cartão')" id="payCartão" class="py-2.5 rounded-xl bg-viking-bg border border-viking-silver/20 text-viking-highlight font-bold">Cartão</button>
                        <button type="button" onclick="selectPayment('Na Taverna')" id="payNa Taverna" class="py-2.5 rounded-xl bg-viking-bg border border-viking-silver/20 text-viking-highlight font-bold">No Local</button>
                    </div>
                </div>

                <div class="space-y-2 pt-3 border-t border-viking-silver/20 text-sm">
                    <div class="flex justify-between text-viking-highlight text-xs">
                        <span>Subtotal dos Itens:</span>
                        <span id="chkSubtotal">R$ 0,00</span>
                    </div>
                    <div id="chkDeliveryRow" class="flex justify-between text-viking-ocean text-xs">
                        <span>Entrega Sustentável:</span>
                        <span id="chkDeliveryFee">+ R$ 5,00</span>
                    </div>
                    <div id="chkWasteRow" class="flex justify-between text-amber-300 text-xs font-bold hidden">
                        <span>Taxa Desperdício (+25%):</span>
                        <span id="chkWasteFee">+ R$ 0,00</span>
                    </div>
                    <div id="chkPointsRow" class="flex justify-between text-viking-eco text-xs font-bold hidden">
                        <span>Desconto Pontos Guardião:</span>
                        <span id="chkPointsDiscount">- R$ 0,00</span>
                    </div>
                    <div class="flex justify-between font-bold text-white pt-2 border-t border-viking-silver/20 text-base">
                        <span>Total a Pagar:</span>
                        <span id="chkTotal" class="font-cinzel text-lg text-viking-ocean">R$ 0,00</span>
                    </div>
                </div>

                <button type="button" onclick="processOrder()" class="w-full py-3.5 bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver text-viking-brightSilver font-cinzel font-bold text-sm tracking-widest rounded-xl transition-all shadow-lg">
                    Confirmar Pedido & Selar Compromisso
                </button>
            </div>
        </section>

        <!-- TELA 9: PAINEL GERENCIAL DO PROPRIETÁRIO (ADMIN) -->
        <section id="screenAdminPanel" class="space-y-6 hidden">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-viking-silver/20 pb-4">
                <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-viking-gold">Visão Executiva do Restaurante</span>
                    <h2 class="font-cinzel text-2xl font-bold text-viking-brightSilver">Painel de Gerenciamento & Impacto Ambiental</h2>
                </div>
                <button type="button" onclick="navigateTo('dashboard')" class="px-3.5 py-2 rounded-xl bg-viking-elevated silver-border text-xs font-bold flex items-center gap-1.5 hover:bg-viking-accent">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Voltar ao Salão
                </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-viking-card p-5 rounded-2xl silver-border">
                    <span class="text-xs text-viking-highlight">Faturamento Hoje</span>
                    <p id="adminRevenue" class="font-cinzel text-2xl font-bold text-white mt-1">R$ 1.542,80</p>
                    <span class="text-[11px] text-viking-eco font-semibold">+22% vs semana passada</span>
                </div>
                <div class="bg-viking-card p-5 rounded-2xl silver-border">
                    <span class="text-xs text-viking-highlight">Pratos & Marmitas Servidos</span>
                    <p id="adminMarmitas" class="font-cinzel text-2xl font-bold text-viking-eco mt-1">168 un.</p>
                    <span class="text-[11px] text-viking-highlight">100% frutos do mar frescos</span>
                </div>
                <div class="bg-viking-card p-5 rounded-2xl silver-border">
                    <span class="text-xs text-viking-highlight">Índice Prato Limpo</span>
                    <p class="font-cinzel text-2xl font-bold text-white mt-1">97,8%</p>
                    <span class="text-[11px] text-viking-eco font-semibold">Excelente conscientização</span>
                </div>
                <div class="bg-viking-card p-5 rounded-2xl silver-border">
                    <span class="text-xs text-viking-highlight">Fundo Preservação Oceânica</span>
                    <p id="adminOceanFund" class="font-cinzel text-2xl font-bold text-viking-ocean mt-1">R$ 312,40</p>
                    <span class="text-[11px] text-viking-highlight">Repasse direto à limpeza costeira</span>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <div class="lg:col-span-7 bg-viking-card p-5 rounded-2xl silver-border space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="font-cinzel font-bold text-sm text-white">Fluxo de Pedidos, Delivery & Reservas</h3>
                        <span class="px-2.5 py-0.5 rounded-full bg-viking-eco/20 text-viking-eco text-[10px] font-bold">Ao Vivo</span>
                    </div>
                    <div id="adminOrdersList" class="space-y-2.5 max-h-72 overflow-y-auto pr-1"></div>
                </div>
                <div class="lg:col-span-5 bg-viking-card p-5 rounded-2xl silver-border space-y-4">
                    <h3 class="font-cinzel font-bold text-sm text-white">Pescados & Insumos Salvos do Desperdício (kg)</h3>
                    <div class="h-60 w-full">
                        <canvas id="tccChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- RODAPÉ INSTITUCIONAL -->
    <footer class="w-full bg-viking-card/80 border-t border-viking-silver/15 py-4 px-4 text-center text-xs text-viking-highlight mt-8">
        <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
            <span><strong>Papudos Marmitos</strong> — Taverna Viking & Frutos do Mar Refinados</span>
            <span>ODS 12 (Consumo Responsável) & ODS 14 (Vida na Água) • Economia Local</span>
        </div>
    </footer>

    <!-- SACOLA DRAKKAR LATERAL (CARRINHO) -->
    <div id="drakkarDrawer" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden transition-opacity" onclick="toggleDrakkarDrawer()">
        <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-viking-card border-l border-viking-silver/30 p-6 flex flex-col justify-between shadow-2xl" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between border-b border-viking-silver/20 pb-4">
                <div class="flex items-center gap-2">
                    <i data-lucide="anchor" class="w-6 h-6 text-viking-ocean"></i>
                    <h3 class="font-cinzel font-bold text-lg text-viking-brightSilver">Sacola Drakkar</h3>
                </div>
                <button type="button" onclick="toggleDrakkarDrawer()" class="p-1.5 rounded-lg hover:bg-viking-elevated text-viking-highlight">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div id="drakkarItemsList" class="flex-grow my-4 overflow-y-auto space-y-3 pr-1"></div>

            <div class="border-t border-viking-silver/20 pt-4 space-y-3">
                <div class="p-3 rounded-xl bg-viking-bg/80 border border-viking-eco/30 text-[11px] text-viking-highlight leading-relaxed">
                    <strong class="text-viking-eco block mb-0.5">Compromisso com o Mar:</strong>
                    Consumo sem desperdício rende +50 Pontos Guardião. Sobras geram taxa educativa de +25%.
                </div>
                <div class="space-y-1 text-xs">
                    <div class="flex justify-between text-viking-highlight">
                        <span>Subtotal:</span>
                        <span id="drakkarSubtotal">R$ 0,00</span>
                    </div>
                    <div class="flex justify-between text-viking-ocean">
                        <span>Entrega Sustentável:</span>
                        <span id="drakkarDeliveryCost">R$ 5,00</span>
                    </div>
                    <div class="flex justify-between text-base font-bold text-white pt-1">
                        <span>Total:</span>
                        <span id="drakkarTotal" class="font-cinzel text-lg">R$ 0,00</span>
                    </div>
                </div>
                <button type="button" onclick="goToCheckout()" class="w-full py-3 bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver/40 text-viking-brightSilver font-cinzel font-bold text-sm rounded-xl transition-all flex items-center justify-center gap-2">
                    <span>Ir para Pagamento</span>
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                </button>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT COMPLETO E TESTADO -->
    <script>
        let currentUser = null;
        let drakkarCart = [];
        let userGuardianPoints = 150;
        let deliveryFee = 5.00;
        let usePointsDiscount = false;
        let wasteAuditStatus = 'clean';
        let selectedPaymentMethod = 'PIX';
        let totalRevenue = 1542.80;
        let marmitasDelivered = 168;
        let totalOceanFund = 312.40;

        let currentFontPx = 16;
        let voiceReaderEnabled = false;
        let highContrastEnabled = false;
        let activeSeafoodFilter = 'todos';

        // CATÁLOGO DE ALTA GASTRONOMIA FRANCESA & MARINHA (PREÇOS ACESSÍVEIS & FOTOS HD)
        const catalogDatabase = [
            { 
                id: 1, 
                type: 'menu',
                category: 'crustaceos',
                badge: 'Haute Cuisine • Chef',
                name: 'Homard Thermidor Gratiné de Valhalla', 
                price: 68.90, 
                desc: 'Cauda inteira de lagosta fresca escalfada no court-bouillon, gratinada com molho velouté de conhaque, mostarda Dijon e gruyère maturado, acompanhada de risoto cremoso de limão siciliano.', 
                image: 'https://images.unsplash.com/photo-1559737558-2f5a35f4523b?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 2, 
                type: 'menu',
                category: 'moluscos',
                badge: 'Assinatura Francesa',
                name: 'Coquilles Saint-Jacques Poêlées & Beurre Blanc', 
                price: 54.90, 
                desc: 'Vieiras canadenses frescas seladas na manteiga noisette com crosta dourada perfeita, servidas sobre mousseline aveludada de mandioquinha, emulsão beurre blanc de champanhe e caviar.', 
                image: 'https://images.unsplash.com/photo-1626645738196-c2a7c87a8f58?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 3, 
                type: 'menu',
                category: 'moluscos',
                badge: 'Clássico do Chef',
                name: 'Poulpe Grillé à la Braise & Sauce Vierge', 
                price: 52.90, 
                desc: 'Tentáculo de polvo cozido em baixa temperatura e finalizado na brasa, empratado com batatas confitadas, emulsão de açafrão espanhol, redução de balsâmico envelhecido e brotos orgânicos.', 
                image: 'https://images.unsplash.com/photo-1544025162-d76694265947?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 9, 
                type: 'menu',
                category: 'pescados',
                badge: 'Pesca Nobre',
                name: 'Bar Sauvage en Croûte d’Herbes & Aspargos', 
                price: 46.90, 
                desc: 'Lombo alto de robalo selvagem assado ao ponto perfeito com crosta crocante de ervas finas e amêndoas, servido com aspargos verdes grelhados e redução cítrica.', 
                image: 'https://images.unsplash.com/photo-1467003909585-2f8a72700288?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 10, 
                type: 'menu',
                category: 'crustaceos',
                badge: 'Irresistível',
                name: 'Risotto Noir aux Gambas Flambées', 
                price: 49.90, 
                desc: 'Arroz arbóreo mantecato em bisque intenso de crustáceos e tinta de lula artesanal, coroado com camarões rosa pistola flambados no conhaque, tomates confit e tuile crocante.', 
                image: 'https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 11, 
                type: 'menu',
                category: 'moluscos',
                badge: 'Para Compartilhar',
                name: 'Grand Plateau Impérial dos Mares do Norte', 
                price: 64.90, 
                desc: 'Seleção nobre de lagostins grelhados, mexilhões frescos ao vinho branco, anéis de lula dourados e camarões rosa sobre arroz caldoso de açafrão com apresentação impecável.', 
                image: 'https://images.unsplash.com/photo-1534080564583-6be75777b70a?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 4, 
                type: 'delivery', 
                badge: 'Embalagem Biodegradável',
                name: 'Menu Gourmet: Saumon Mi-Cuit & Risotto Citron', 
                price: 32.90, 
                desc: 'Posta alta de salmão selada com interior suculento, acompanhada de risoto cremoso de limão siciliano, amêndoas laminadas tostadas e legumes torneados.', 
                image: 'https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 5, 
                type: 'delivery', 
                badge: 'Embalagem Biodegradável',
                name: 'Menu Gourmet: Moqueca Gastronômica de Camarões', 
                price: 34.90, 
                desc: 'Camarões rosa selecionados e postas de robalo cozidos lentamente em emulsão de coco fresco, dendê artesanal suave, arroz de coco perfumado e farofa crocante.', 
                image: 'https://images.unsplash.com/photo-1534939561126-855b8675edd7?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 6, 
                type: 'delivery', 
                badge: 'Porção Medida Eco',
                name: 'Menu Gourmet: Linguini Noir aux Palourdes & Gambas', 
                price: 29.90, 
                desc: 'Massa artesanal negra salteada com vôngoles frescos, camarões rosa, vinho branco seco, alho confitado e raspas frescas de limão siciliano.', 
                image: 'https://images.unsplash.com/photo-1563379926898-05f4575a45d8?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 7, 
                type: 'reserve', 
                badge: 'Banquete Exclusivo',
                name: 'Plateau Royal de Fruits de Mer (Para 2 a 3)', 
                price: 94.90, 
                desc: 'Banquete monumental sob reserva: lagostas grelhadas, camarões pistola, patas de caranguejo, mexilhões gratinados, lulas crocantes e trio de molhos clássicos franceses.', 
                image: 'https://images.unsplash.com/photo-1615141982883-c7ad0e69fd62?w=1200&auto=format&fit=crop&q=95' 
            },
            { 
                id: 8, 
                type: 'reserve', 
                badge: 'Sob Encomenda',
                name: 'Bouillabaisse Royale de Odin (Para 2)', 
                price: 78.90, 
                desc: 'Clássica caldeirada francesa preparada sob pré-pedido com garoupa nobre, lagostins, mariscos frescos e camarões em caldo aromático de açafrão e erva-doce, com rouille e croutons.', 
                image: 'https://images.unsplash.com/photo-1553659971-f01207815844?w=1200&auto=format&fit=crop&q=95' 
            }
        ];

        const adminOrders = [
            { id: 'DEL-402', customer: 'Bjorn Ironside', items: '2x Marmita Drakkar Marítima', total: 85.80, status: 'Bike Eco em Rota' },
            { id: 'RES-209', customer: 'Lagertha Shieldmaiden', items: 'Banquete Imperial (Para 2)', total: 169.00, status: 'Confirmada (Pré-Pedido)' },
            { id: 'DEL-401', customer: 'Floki Vilgerðarson', items: '1x Salmão Grelhado dos Fiordes', total: 68.90, status: 'Entregue (Prato Limpo)' }
        ];

        window.onload = function() {
            renderAllGrids();
            updatePointsUI();
            if (typeof lucide !== 'undefined') lucide.createIcons();
            initChart();
            setupVoiceFocusListener();
        };

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            if (!container) return;
            const toast = document.createElement('div');
            const colors = type === 'success' ? 'bg-viking-card border-viking-eco text-viking-eco' : 'bg-viking-card border-viking-ocean text-viking-brightSilver';
            toast.className = `pointer-events-auto p-3.5 rounded-2xl border ${colors} shadow-2xl text-xs font-semibold flex items-center gap-2.5 transition-all duration-300`;
            toast.innerHTML = `<i data-lucide="${type === 'success' ? 'check-circle-2' : 'info'}" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            if (typeof lucide !== 'undefined') lucide.createIcons();
            speakText(message);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        function changeFontSize(delta) {
            currentFontPx = Math.min(22, Math.max(13, currentFontPx + delta * 1.5));
            document.documentElement.style.fontSize = currentFontPx + 'px';
            showToast(`Tamanho da fonte ajustado para ${Math.round((currentFontPx / 16) * 100)}%`);
        }

        function resetFontSize() {
            currentFontPx = 16;
            document.documentElement.style.fontSize = '16px';
            showToast('Tamanho da fonte restaurado para o padrão (100%)');
        }

        function toggleVoiceReadout() {
            voiceReaderEnabled = !voiceReaderEnabled;
            const statusText = document.getElementById('voiceStatusText');
            const btn = document.getElementById('btnVoiceToggle');
            if (statusText) statusText.textContent = voiceReaderEnabled ? 'Voz: ON' : 'Voz: OFF';
            if (btn) {
                btn.classList.toggle('border-viking-ocean', voiceReaderEnabled);
                btn.classList.toggle('bg-viking-accent', voiceReaderEnabled);
            }
            if (voiceReaderEnabled) {
                speakText('Intérprete de voz ativado. Passe o cursor ou clique nos pratos para ouvir a descrição.');
                showToast('Intérprete de Voz ATIVADO', 'success');
            } else {
                if ('speechSynthesis' in window) window.speechSynthesis.cancel();
                showToast('Intérprete de Voz DESATIVADO');
            }
        }

        function speakText(text) {
            if (!voiceReaderEnabled || !('speechSynthesis' in window)) return;
            window.speechSynthesis.cancel();
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'pt-BR';
            utterance.rate = 1.05;
            window.speechSynthesis.speak(utterance);
        }

        function setupVoiceFocusListener() {
            document.addEventListener('mouseover', (e) => {
                if (!voiceReaderEnabled) return;
                const target = e.target.closest('button, a, h1, h2, h3');
                if (target && target.innerText) {
                    speakText(target.innerText.trim());
                }
            });
        }

        function toggleHighContrast() {
            highContrastEnabled = !highContrastEnabled;
            document.body.classList.toggle('high-contrast', highContrastEnabled);
            showToast(highContrastEnabled ? 'Modo Alto Contraste Ativado' : 'Modo Alto Contraste Desativado');
        }

        function switchToRegister() {
            document.getElementById('formLogin').classList.add('hidden');
            document.getElementById('formRegister').classList.remove('hidden');
            document.getElementById('authCardTitle').textContent = 'Primeiro Cadastro';
            document.getElementById('authCardSubtitle').textContent = 'Preencha CPF, telefone e crie sua senha de acesso';
            speakText('Tela de primeiro cadastro aberta.');
        }

        function switchToLogin() {
            document.getElementById('formRegister').classList.add('hidden');
            document.getElementById('formLogin').classList.remove('hidden');
            document.getElementById('authCardTitle').textContent = 'Papudos Marmitos';
            document.getElementById('authCardSubtitle').textContent = 'Entre com seu CPF e senha para acessar o salão e os pratos de frutos do mar';
        }

        function handleLoginSubmit(event) {
            event.preventDefault();
            const cpf = document.getElementById('loginCPF').value;
            currentUser = { cpf, name: 'Guerreiro(a) Valhalla' };
            showToast('Bem-vindo de volta à Taverna Papudos Marmitos!', 'success');
            navigateTo('dashboard');
        }

        function handleRegisterSubmit(event) {
            event.preventDefault();
            const cpf = document.getElementById('regCPF').value;
            const phone = document.getElementById('regPhone').value;
            currentUser = { cpf, phone, name: 'Novo Guerreiro(a)' };
            showToast('Cadastro concluído com sucesso! Você ganhou 150 Pontos Guardião.', 'success');
            navigateTo('dashboard');
        }

        function quickDemoLogin() {
            currentUser = { cpf: '123.456.789-00', name: 'Visitante Demonstração' };
            showToast('Modo Demonstração ativado! Explore todas as funções.', 'success');
            navigateTo('dashboard');
        }

        function formatCPFInput(input) {
            let v = input.value.replace(/\D/g, '').slice(0, 11);
            if (v.length > 9) v = v.replace(/^(\d{3})(\d{3})(\d{3})(\d{2})/, '$1.$2.$3-$4');
            else if (v.length > 6) v = v.replace(/^(\d{3})(\d{3})(\d{1,3})/, '$1.$2.$3');
            else if (v.length > 3) v = v.replace(/^(\d{3})(\d{1,3})/, '$1.$2');
            input.value = v;
        }

        function formatPhoneInput(input) {
            let v = input.value.replace(/\D/g, '').slice(0, 11);
            if (v.length > 6) v = v.replace(/^(\d{2})(\d{5})(\d{0,4})/, '($1) $2-$3');
            else if (v.length > 2) v = v.replace(/^(\d{2})(\d{0,5})/, '($1) $2');
            input.value = v;
        }

        function navigateTo(screenId) {
            const screens = ['screenAuth', 'screenDashboard', 'screenMenu', 'screenTables', 'screenDelivery', 'screenDishReserve', 'screenPact', 'screenCheckout', 'screenAdminPanel'];
            screens.forEach(id => {
                const el = document.getElementById(id);
                if (el) el.classList.add('hidden');
            });
            const targetId = 'screen' + screenId.charAt(0).toUpperCase() + screenId.slice(1);
            const target = document.getElementById(targetId);
            if (target) {
                target.classList.remove('hidden');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
            if (screenId === 'adminPanel') renderAdminPanel();
            if (typeof lucide !== 'undefined') lucide.createIcons();
        }

        function renderAllGrids() {
            renderGridByType('menu', 'menuItemsGrid', 'Pedir no Salão', activeSeafoodFilter);
            renderGridByType('delivery', 'deliveryItemsGrid', 'Pedir Delivery Eco');
            renderGridByType('reserve', 'dishReserveGrid', 'Reservar Prato');
        }

        function filterSeafoodCategory(category) {
            activeSeafoodFilter = category;
            document.querySelectorAll('.cat-btn').forEach(btn => {
                const isSelected = btn.getAttribute('data-cat') === category;
                btn.className = isSelected
                    ? 'cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-ocean text-viking-bg transition-all shadow'
                    : 'cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-viking-card border border-viking-silver/25 text-viking-silver hover:bg-viking-elevated transition-all';
            });
            renderGridByType('menu', 'menuItemsGrid', 'Pedir no Salão', category);
            if (typeof lucide !== 'undefined') lucide.createIcons();
        }

        function renderGridByType(type, containerId, btnLabel, categoryFilter = 'todos') {
            const grid = document.getElementById(containerId);
            if (!grid) return;
            let items = catalogDatabase.filter(i => i.type === type);
            if (type === 'menu' && categoryFilter !== 'todos') {
                items = items.filter(i => i.category === categoryFilter);
            }
            grid.innerHTML = items.map(item => `
                <div class="bg-viking-card rounded-3xl silver-border overflow-hidden flex flex-col justify-between group hover:border-viking-ocean/70 hover:shadow-[0_12px_35px_rgba(56,189,248,0.2)] transition-all duration-300">
                    <div>
                        <div class="h-64 overflow-hidden relative bg-viking-bg">
                            <img src="${item.image}" alt="${item.name}" loading="lazy" onerror="this.onerror=null;this.src='https://placehold.co/1200x800/132F4C/BAE6FD?text=Alta+Gastronomia+Marinha';" class="w-full h-full object-cover object-center brightness-105 contrast-105 group-hover:scale-105 transition-transform duration-700">
                            <div class="absolute inset-0 bg-gradient-to-t from-viking-card via-transparent to-black/20 opacity-75"></div>
                            <span class="absolute top-3.5 left-3.5 bg-viking-bg/90 backdrop-blur-md text-viking-gold border border-viking-gold/40 px-3 py-1 rounded-full text-[10px] font-extrabold uppercase tracking-wider shadow">
                                ${item.badge || 'Alta Gastronomia'}
                            </span>
                            <span class="absolute bottom-3 right-3.5 bg-viking-card/95 backdrop-blur-md text-viking-eco border border-viking-eco/40 px-3.5 py-1.5 rounded-xl font-cinzel font-bold text-sm shadow-lg">
                                R$ ${item.price.toFixed(2).replace('.', ',')}
                            </span>
                        </div>
                        <div class="p-5 space-y-2">
                            <h4 class="font-cinzel font-bold text-lg text-white leading-snug group-hover:text-viking-ocean transition-colors">${item.name}</h4>
                            <p class="text-xs text-viking-highlight leading-relaxed">${item.desc}</p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-2 flex items-center justify-between gap-3">
                        <span class="text-[11px] text-viking-eco font-semibold flex items-center gap-1">
                            <i data-lucide="award" class="w-3.5 h-3.5"></i> +50 pts Prato Limpo
                        </span>
                        <button type="button" onclick="addToDrakkar(${item.id})" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-viking-elevated to-viking-accent hover:brightness-110 border border-viking-silver/40 text-white text-xs font-bold flex items-center gap-1.5 transition-all shadow">
                            <i data-lucide="plus" class="w-3.5 h-3.5"></i> ${btnLabel}
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function toggleDrakkarDrawer() {
            const drawer = document.getElementById('drakkarDrawer');
            if (drawer) drawer.classList.toggle('hidden');
            renderDrakkarItems();
        }

        function addToDrakkar(itemId) {
            const item = catalogDatabase.find(i => i.id === itemId);
            if (!item) return;
            const existing = drakkarCart.find(i => i.id === itemId);
            if (existing) existing.qty += 1;
            else drakkarCart.push({ ...item, qty: 1 });

            updateDrakkarBadge();
            renderDrakkarItems();
            showToast(`${item.name} adicionado à Sacola Drakkar!`, 'success');
        }

        function updateDrakkarBadge() {
            const badge = document.getElementById('drakkarBadge');
            if (badge) badge.textContent = drakkarCart.reduce((s, i) => s + i.qty, 0);
        }

        function updateDeliveryFee() {
            const zone = document.getElementById('deliveryZone');
            if (zone) deliveryFee = parseFloat(zone.value);
            renderDrakkarItems();
            updateCheckoutTotals();
        }

        function renderDrakkarItems() {
            const list = document.getElementById('drakkarItemsList');
            if (!list) return;

            if (drakkarCart.length === 0) {
                list.innerHTML = `<div class="text-center py-12 space-y-2"><i data-lucide="anchor" class="w-8 h-8 text-viking-highlight/50 mx-auto"></i><p class="text-xs text-viking-highlight">Sua sacola está vazia. Escolha pratos de frutos do mar ou reserve uma mesa!</p></div>`;
                document.getElementById('drakkarSubtotal').textContent = 'R$ 0,00';
                document.getElementById('drakkarDeliveryCost').textContent = `R$ ${deliveryFee.toFixed(2).replace('.', ',')}`;
                document.getElementById('drakkarTotal').textContent = 'R$ 0,00';
                if (typeof lucide !== 'undefined') lucide.createIcons();
                return;
            }

            let subtotal = 0;
            const hasFoodOrDelivery = drakkarCart.some(i => i.type !== 'tableReservation');
            const effectiveDelivery = hasFoodOrDelivery ? deliveryFee : 0;

            list.innerHTML = drakkarCart.map((item, idx) => {
                subtotal += item.price * item.qty;
                const subtitleText = item.type === 'tableReservation'
                    ? `${item.desc} • Cortesia (R$ 0,00)`
                    : `Qtd: ${item.qty} × R$ ${item.price.toFixed(2).replace('.', ',')}`;
                return `
                    <div class="flex items-center justify-between bg-viking-elevated/80 p-3 rounded-xl border ${item.type === 'tableReservation' ? 'border-viking-ocean/50' : 'border-viking-silver/20'}">
                        <div class="pr-2">
                            <h5 class="text-xs font-bold text-white flex items-center gap-1.5">
                                ${item.type === 'tableReservation' ? '<i data-lucide="calendar-check" class="w-3.5 h-3.5 text-viking-ocean shrink-0"></i>' : ''}
                                <span>${item.name}</span>
                            </h5>
                            <span class="text-[11px] text-viking-highlight block mt-0.5">${subtitleText}</span>
                        </div>
                        <button type="button" onclick="removeFromDrakkar(${idx})" title="Remover item" class="p-1.5 rounded-lg text-red-400 hover:bg-viking-bg transition-colors shrink-0">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </div>
                `;
            }).join('');

            document.getElementById('drakkarSubtotal').textContent = `R$ ${subtotal.toFixed(2).replace('.', ',')}`;
            document.getElementById('drakkarDeliveryCost').textContent = effectiveDelivery > 0 ? `+ R$ ${effectiveDelivery.toFixed(2).replace('.', ',')}` : 'R$ 0,00';
            document.getElementById('drakkarTotal').textContent = `R$ ${(subtotal + effectiveDelivery).toFixed(2).replace('.', ',')}`;
            if (typeof lucide !== 'undefined') lucide.createIcons();
        }

        function removeFromDrakkar(index) {
            drakkarCart.splice(index, 1);
            updateDrakkarBadge();
            renderDrakkarItems();
        }

        function goToCheckout() {
            if (drakkarCart.length === 0) {
                showToast('Adicione pelo menos um item à sacola antes de finalizar.');
                return;
            }
            toggleDrakkarDrawer();
            navigateTo('checkout');
            updateCheckoutTotals();
        }

        function setWasteStatus(status) {
            wasteAuditStatus = status;
            updateCheckoutTotals();
        }

        function toggleUsePoints() {
            usePointsDiscount = !usePointsDiscount;
            const btn = document.getElementById('btnPointsToggle');
            if (btn) {
                btn.textContent = usePointsDiscount ? 'Remover Desconto de Pontos' : 'Aplicar Desconto de Pontos';
                btn.className = usePointsDiscount
                    ? 'px-3.5 py-2 rounded-xl bg-viking-eco text-viking-bg font-extrabold text-xs'
                    : 'px-3.5 py-2 rounded-xl bg-viking-eco/20 border border-viking-eco/40 text-viking-eco font-bold text-xs';
            }
            updateCheckoutTotals();
        }

        function selectPayment(method) {
            selectedPaymentMethod = method;
            ['PIX', 'Cartão', 'Na Taverna'].forEach(m => {
                const el = document.getElementById('pay' + m);
                if (el) {
                    el.className = m === method
                        ? 'py-2.5 rounded-xl bg-viking-elevated border border-viking-ocean text-white font-bold'
                        : 'py-2.5 rounded-xl bg-viking-bg border border-viking-silver/20 text-viking-highlight font-bold';
                }
            });
        }

        function updateCheckoutTotals() {
            const subtotal = drakkarCart.reduce((s, i) => s + i.price * i.qty, 0);
            const hasFoodOrDelivery = drakkarCart.some(i => i.type !== 'tableReservation');
            const effectiveDelivery = hasFoodOrDelivery ? deliveryFee : 0;
            const wasteFee = wasteAuditStatus === 'wasted' ? subtotal * 0.25 : 0;
            const maxDiscount = (userGuardianPoints / 10) * 1.50;
            const pointsDiscount = usePointsDiscount ? Math.min(subtotal, maxDiscount) : 0;
            const total = Math.max(0, subtotal + effectiveDelivery + wasteFee - pointsDiscount);

            document.getElementById('chkSubtotal').textContent = `R$ ${subtotal.toFixed(2).replace('.', ',')}`;
            document.getElementById('chkDeliveryFee').textContent = effectiveDelivery > 0 ? `+ R$ ${effectiveDelivery.toFixed(2).replace('.', ',')}` : 'R$ 0,00 (Apenas Reserva)';

            const wasteRow = document.getElementById('chkWasteRow');
            if (wasteFee > 0) {
                wasteRow.classList.remove('hidden');
                document.getElementById('chkWasteFee').textContent = `+ R$ ${wasteFee.toFixed(2).replace('.', ',')}`;
            } else {
                wasteRow.classList.add('hidden');
            }

            const pointsRow = document.getElementById('chkPointsRow');
            if (pointsDiscount > 0) {
                pointsRow.classList.remove('hidden');
                document.getElementById('chkPointsDiscount').textContent = `- R$ ${pointsDiscount.toFixed(2).replace('.', ',')}`;
            } else {
                pointsRow.classList.add('hidden');
            }

            document.getElementById('chkTotal').textContent = `R$ ${total.toFixed(2).replace('.', ',')}`;
        }

        function processOrder() {
            const subtotal = drakkarCart.reduce((s, i) => s + i.price * i.qty, 0);
            const hasFoodOrDelivery = drakkarCart.some(i => i.type !== 'tableReservation');
            const effectiveDelivery = hasFoodOrDelivery ? deliveryFee : 0;
            const wasteFee = wasteAuditStatus === 'wasted' ? subtotal * 0.25 : 0;
            const maxDiscount = (userGuardianPoints / 10) * 1.50;
            const pointsDiscount = usePointsDiscount ? Math.min(subtotal, maxDiscount) : 0;
            const total = Math.max(0, subtotal + effectiveDelivery + wasteFee - pointsDiscount);

            if (usePointsDiscount) {
                const usedPts = Math.ceil((pointsDiscount / 1.50) * 10);
                userGuardianPoints = Math.max(0, userGuardianPoints - usedPts);
            }
            if (wasteAuditStatus === 'clean') {
                userGuardianPoints += 50;
            }

            totalRevenue += total;
            marmitasDelivered += drakkarCart.filter(i => i.type !== 'tableReservation').reduce((s, i) => s + i.qty, 0);
            totalOceanFund += (total * 0.05) + wasteFee;

            adminOrders.unshift({
                id: 'PED-' + Math.floor(500 + Math.random() * 400),
                customer: currentUser ? currentUser.name : 'Cliente Web',
                items: drakkarCart.map(i => i.type === 'tableReservation' ? `${i.name} (${i.desc})` : `${i.qty}x ${i.name}`).join(', '),
                total: total,
                status: `${selectedPaymentMethod} • ${wasteAuditStatus === 'clean' ? 'Prato Limpo' : 'Taxa Eco +25%'}`
            });

            drakkarCart = [];
            usePointsDiscount = false;
            updateDrakkarBadge();
            updatePointsUI();
            showToast('Pedido e reservas confirmados com sucesso! Obrigado por preservar os oceanos.', 'success');
            navigateTo('dashboard');
        }

        function handleTableReservation(event) {
            event.preventDefault();
            const guests = document.getElementById('tableGuests').value;
            const date = document.getElementById('tableDate').value;
            const time = document.getElementById('tableTime').value;
            const preOrder = document.getElementById('tablePreOrder').checked;

            const formattedDate = date ? date.split('-').reverse().join('/') : 'Data agendada';
            const reservationItem = {
                id: 'table-' + Date.now(),
                type: 'tableReservation',
                name: `Reserva de Mesa (${guests} Guerreiros)`,
                price: 0,
                qty: 1,
                desc: `${formattedDate} às ${time}${preOrder ? ' • Pré-Pedido Ativo' : ''}`
            };

            drakkarCart.push(reservationItem);
            updateDrakkarBadge();
            renderDrakkarItems();

            if (preOrder) userGuardianPoints += 40;
            updatePointsUI();

            adminOrders.unshift({
                id: 'MES-' + Math.floor(100 + Math.random() * 899),
                customer: currentUser ? currentUser.name : 'Convidado',
                items: `Mesa ${guests} lug. (${formattedDate} às ${time})`,
                total: 0,
                status: preOrder ? 'No Barquinho (+40 pts)' : 'No Barquinho'
            });

            showToast('Reserva de mesa adicionada ao Barquinho Drakkar!', 'success');
            toggleDrakkarDrawer();
        }

        function completeEcoQuiz() {
            userGuardianPoints += 50;
            updatePointsUI();
            showToast('Compromisso Oceânico assinado! +50 Pontos Guardião na sua conta.', 'success');
        }

        function updatePointsUI() {
            const reais = ((userGuardianPoints / 10) * 1.50).toFixed(2).replace('.', ',');
            document.getElementById('headerPointsBadge').textContent = `${userGuardianPoints} pts`;
            document.getElementById('dashPoints').textContent = `${userGuardianPoints} pts`;
            document.getElementById('dashMarmitas').textContent = `${marmitasDelivered} un.`;
            document.getElementById('pactBalance').textContent = `${userGuardianPoints} Pontos (Equivale a R$ ${reais} OFF)`;
        }

        function renderAdminPanel() {
            document.getElementById('adminRevenue').textContent = `R$ ${totalRevenue.toFixed(2).replace('.', ',')}`;
            document.getElementById('adminMarmitas').textContent = `${marmitasDelivered} un.`;
            document.getElementById('adminOceanFund').textContent = `R$ ${totalOceanFund.toFixed(2).replace('.', ',')}`;

            const list = document.getElementById('adminOrdersList');
            if (list) {
                list.innerHTML = adminOrders.map(o => `
                    <div class="p-3 rounded-xl bg-viking-bg/80 border border-viking-silver/15 flex flex-wrap items-center justify-between gap-2 text-xs">
                        <div>
                            <strong class="text-white">${o.id}</strong> • <span class="text-viking-silver">${o.customer}</span>
                            <p class="text-[11px] text-viking-highlight">${o.items}</p>
                        </div>
                        <span class="px-2.5 py-1 rounded-lg bg-viking-elevated text-viking-eco font-bold text-[10px]">${o.status}</span>
                    </div>
                `).join('');
            }
        }

        function initChart() {
            const canvas = document.getElementById('tccChart');
            if (!canvas || typeof Chart === 'undefined') return;
            new Chart(canvas.getContext('2d'), {
                type: 'bar',
                data: {
                    labels: ['Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb', 'Dom'],
                    datasets: [{
                        label: 'Pescados Salvos (kg)',
                        data: [20, 24, 28, 32, 38, 45, 41],
                        backgroundColor: '#38BDF8',
                        borderRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { ticks: { color: '#93C5FD' }, grid: { display: false } },
                        y: { ticks: { color: '#93C5FD' }, grid: { color: 'rgba(147, 197, 253, 0.1)' } }
                    }
                }
            });
        }
    </script>
</body>
</html>
