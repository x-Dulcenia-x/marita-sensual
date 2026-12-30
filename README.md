<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MARITA (1526613604) • Perfil Oficial</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Playfair Display para toques sensuales y elegantes -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,700;1,400;1,600&display=swap" rel="stylesheet">
    <!-- Font Awesome para iconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        rositaClaro: '#ffe4ec',
                        rositaMedio: '#ffc2d4',
                        rositaIntenso: '#ff8fab',
                        vinoOscuro: '#3d081b',
                        borgona: '#590d22',
                        carmesi: '#800f2f',
                    }
                }
            }
        }
    </script>
    <style>
        /* Fondo degradado rosita sensual y suave */
        body {
            background: linear-gradient(135deg, #ffe5ec 0%, #ffc2d1 45%, #ffb3c6 100%);
            color: #3d081b;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Anillo degradado estilo Instagram Stories */
        .story-ring {
            background: linear-gradient(45deg, #ff0a54, #ff477e, #ff85a1, #fbb1bd, #c9184a);
            padding: 4px;
            border-radius: 9999px;
            box-shadow: 0 10px 25px -5px rgba(128, 15, 47, 0.35);
            transition: transform 0.3s ease;
        }
        .story-ring:hover {
            transform: scale(1.03);
        }

        /* Efecto cristal rosado con alto contraste */
        .glass-pink {
            background: rgba(255, 240, 245, 0.72);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(128, 15, 47, 0.18);
            box-shadow: 0 8px 32px rgba(89, 13, 34, 0.12);
        }

        /* Canvas de lluvia por encima sin bloquear clics */
        #rainCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            pointer-events: none;
            z-index: 40;
            transition: opacity 0.6s ease;
        }

        /* Variaciones estéticas sutiles para las 10 fotos usando la misma imagen protagonista */
        .filter-1 { filter: contrast(1.05) saturate(1.1); object-position: center top; }
        .filter-2 { filter: sepia(0.15) hue-rotate(-15deg) saturate(1.25) contrast(1.08); object-position: center 20%; transform: scale(1.08); }
        .filter-3 { filter: brightness(1.04) contrast(1.12) saturate(1.15); object-position: left center; transform: scale(1.12); }
        .filter-4 { filter: hue-rotate(-10deg) saturate(1.3) contrast(1.05); object-position: right center; transform: scale(1.1); }
        .filter-5 { filter: contrast(1.15) brightness(0.97) saturate(1.2); object-position: center 35%; transform: scale(1.15); }
        .filter-6 { filter: sepia(0.2) hue-rotate(-20deg) brightness(1.03); object-position: center bottom; transform: scale(1.06); }
        .filter-7 { filter: saturate(1.35) contrast(1.08); object-position: 30% 20%; transform: scale(1.14); }
        .filter-8 { filter: brightness(1.05) hue-rotate(-8deg) saturate(1.2); object-position: 70% 25%; transform: scale(1.12); }
        .filter-9 { filter: contrast(1.18) saturate(1.1); object-position: center 15%; transform: scale(1.18); }
        .filter-10 { filter: sepia(0.12) saturate(1.28) contrast(1.1); object-position: center center; }

        /* Animación de corazón al dar doble clic */
        @keyframes popHeart {
            0% { transform: scale(0); opacity: 0; }
            50% { transform: scale(1.3); opacity: 1; }
            100% { transform: scale(1); opacity: 0; }
        }
        .heart-burst {
            animation: popHeart 0.8s ease-out forwards;
        }
    </style>
</head>
<body class="antialiased selection:bg-[#800f2f] selection:text-white flex flex-col justify-between">

    <!-- Lienzo para el efecto de lluvia -->
    <canvas id="rainCanvas"></canvas>

    <!-- Notificación flotante tipo toast (reemplazo elegante de alert) -->
    <div id="toastNotification" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-300 glass-pink px-5 py-3 rounded-2xl text-vinoOscuro font-medium text-sm flex items-center gap-2.5 shadow-xl">
        <i class="fa-solid fa-heart text-[#c9184a]"></i>
        <span id="toastMessage">Acción realizada</span>
    </div>

    <!-- Barra superior estilo Instagram -->
    <nav class="sticky top-0 z-30 glass-pink border-b border-[#800f2f]/15 px-4 py-3">
        <div class="max-w-4xl mx-auto flex items-center justify-between">
            <div class="flex items-center gap-2">
                <i class="fa-brands fa-instagram text-2xl text-[#800f2f]"></i>
                <span class="font-serif italic font-bold text-xl tracking-wide text-vinoOscuro">Marita Espacio</span>
            </div>
            
            <!-- Botón Principal para Activar / Desactivar Lluvia -->
            <button id="toggleRainBtn" onclick="toggleRain()" class="cursor-pointer flex items-center gap-2 px-4 py-2 rounded-full font-semibold text-xs sm:text-sm transition-all duration-300 bg-[#800f2f] text-[#ffe5ec] hover:bg-[#590d22] shadow-md hover:shadow-lg active:scale-95">
                <i id="rainIcon" class="fa-solid fa-cloud-rain animate-bounce"></i>
                <span id="rainBtnText">Desactivar Lluvia</span>
            </button>
        </div>
    </nav>

    <!-- Contenedor Principal del Perfil -->
    <main class="relative z-20 max-w-4xl w-full mx-auto px-4 pt-8 pb-12 flex-grow">
        
        <!-- Cabecera del Perfil -->
        <header class="glass-pink rounded-3xl p-6 sm:p-8 mb-8">
            <div class="flex flex-col md:flex-row items-center md:items-start gap-6 md:gap-10">
                
                <!-- Foto de Perfil Circular -->
                <div class="relative flex-shrink-0">
                    <div class="story-ring w-32 h-32 sm:w-40 sm:h-40">
                        <div class="w-full h-full rounded-full overflow-hidden bg-[#ffb3c6] border-2 border-[#ffe5ec]">
                            <img 
                                src="https://xatimg.com/image/MjxtztH9qgVR.png" 
                                alt="MARITA (1526613604)" 
                                class="w-full h-full object-cover"
                                onerror="this.onerror=null;this.src='https://placehold.co/400x400/ffb3c6/3d081b?text=MARITA';"
                            >
                        </div>
                    </div>
                    <!-- Insignia flotante sensual -->
                    <span class="absolute bottom-1 right-2 bg-[#800f2f] text-[#ffe5ec] text-xs px-2.5 py-0.5 rounded-full font-medium shadow-md border border-[#ffe5ec]">
                        Online 💋
                    </span>
                </div>

                <!-- Información de Usuario y Biografía -->
                <div class="flex-1 text-center md:text-left">
                    <!-- Nombre + Insignia de Verificada -->
                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 mb-3">
                        <h1 class="text-xl sm:text-2xl font-bold tracking-tight text-vinoOscuro">
                            MARITA (1526613604)
                        </h1>
                        <!-- Icono oficial de cuenta verificada -->
                        <span title="Perfil Oficial Verificado" class="inline-flex items-center justify-center text-[#0095f6] bg-white rounded-full w-6 h-6 shadow-sm">
                            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                                <path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10S17.5 2 12 2zm-1.9 14.7L6 12.6l1.5-1.5 2.6 2.6 6.4-6.4 1.5 1.5-7.9 7.9z"/>
                            </svg>
                        </span>
                    </div>

                    <!-- Estadísticas estilo Instagram -->
                    <div class="flex items-center justify-center md:justify-start gap-6 sm:gap-8 my-4 py-2.5 px-4 rounded-2xl bg-[#ffb3c6]/40 border border-[#800f2f]/10 inline-flex">
                        <div class="text-center">
                            <span class="block font-bold text-lg text-vinoOscuro">10</span>
                            <span class="text-xs font-medium text-borgona uppercase tracking-wider">Publicaciones</span>
                        </div>
                        <div class="h-6 w-px bg-[#800f2f]/20"></div>
                        <div class="text-center">
                            <span id="followersCount" class="block font-bold text-lg text-vinoOscuro">14.8K</span>
                            <span class="text-xs font-medium text-borgona uppercase tracking-wider">Seguidores</span>
                        </div>
                        <div class="h-6 w-px bg-[#800f2f]/20"></div>
                        <div class="text-center">
                            <span class="block font-bold text-lg text-vinoOscuro">328</span>
                            <span class="text-xs font-medium text-borgona uppercase tracking-wider">Seguidos</span>
                        </div>
                    </div>

                    <!-- Descripción Bonita, Sensual y Sencilla -->
                    <div class="space-y-1.5 text-vinoOscuro max-w-lg mx-auto md:mx-0">
                        <p class="font-serif italic font-semibold text-base sm:text-lg text-[#800f2f]">
                            Dulce tentación en cada mirada ✨💋
                        </p>
                        <p class="text-sm sm:text-base leading-relaxed font-normal text-vinoOscuro">
                            Entre gotas de lluvia y suspiros suaves... Viviendo sin prisa, seduciendo con el alma y dejando huella donde piso 🌸🔥
                        </p>
                    </div>

                    <!-- Botones de Acción del Perfil -->
                    <div class="mt-5 flex flex-wrap items-center justify-center md:justify-start gap-3">
                        <button id="followBtn" onclick="toggleFollow()" class="cursor-pointer px-6 py-2.5 rounded-xl font-semibold text-sm bg-[#c9184a] text-white hover:bg-[#a4133c] transition shadow-md active:scale-95">
                            Seguir
                        </button>
                        <button onclick="sendKiss()" class="cursor-pointer px-5 py-2.5 rounded-xl font-semibold text-sm bg-[#ffe5ec] text-vinoOscuro border border-[#800f2f]/25 hover:bg-[#ffc2d1] transition shadow-sm active:scale-95">
                            Enviar Beso 💋
                        </button>
                        <button onclick="copyProfileId()" class="cursor-pointer px-4 py-2.5 rounded-xl font-semibold text-sm bg-[#ffe5ec] text-vinoOscuro border border-[#800f2f]/25 hover:bg-[#ffc2d1] transition shadow-sm active:scale-95" title="Copiar ID de Xat">
                            <i class="fa-regular fa-copy mr-1"></i> ID: 1526613604
                        </button>
                    </div>
                </div>
            </div>

            <!-- Historias Destacadas (Highlights) -->
            <div class="mt-8 pt-6 border-t border-[#800f2f]/15 flex items-center justify-around sm:justify-start sm:gap-8 overflow-x-auto pb-1">
                <div onclick="showToast('Viendo destacada: Secretos 💋')" class="cursor-pointer flex flex-col items-center gap-1.5 group flex-shrink-0">
                    <div class="w-16 h-16 rounded-full p-0.5 bg-gradient-to-tr from-[#800f2f] to-[#ff758f] group-hover:scale-105 transition">
                        <img src="https://xatimg.com/image/MjxtztH9qgVR.png" alt="Secretos" class="w-full h-full object-cover rounded-full border-2 border-[#ffe5ec] filter-2">
                    </div>
                    <span class="text-xs font-semibold text-vinoOscuro">Secretos 💋</span>
                </div>
                <div onclick="showToast('Viendo destacada: Noches 🌙')" class="cursor-pointer flex flex-col items-center gap-1.5 group flex-shrink-0">
                    <div class="w-16 h-16 rounded-full p-0.5 bg-gradient-to-tr from-[#800f2f] to-[#ff758f] group-hover:scale-105 transition">
                        <img src="https://xatimg.com/image/MjxtztH9qgVR.png" alt="Noches" class="w-full h-full object-cover rounded-full border-2 border-[#ffe5ec] filter-5">
                    </div>
                    <span class="text-xs font-semibold text-vinoOscuro">Noches 🌙</span>
                </div>
                <div onclick="showToast('Viendo destacada: Lluvia 🌧️')" class="cursor-pointer flex flex-col items-center gap-1.5 group flex-shrink-0">
                    <div class="w-16 h-16 rounded-full p-0.5 bg-gradient-to-tr from-[#800f2f] to-[#ff758f] group-hover:scale-105 transition">
                        <img src="https://xatimg.com/image/MjxtztH9qgVR.png" alt="Lluvia" class="w-full h-full object-cover rounded-full border-2 border-[#ffe5ec] filter-7">
                    </div>
                    <span class="text-xs font-semibold text-vinoOscuro">Lluvia 🌧️</span>
                </div>
                <div onclick="showToast('Viendo destacada: Deseos ✨')" class="cursor-pointer flex flex-col items-center gap-1.5 group flex-shrink-0">
                    <div class="w-16 h-16 rounded-full p-0.5 bg-gradient-to-tr from-[#800f2f] to-[#ff758f] group-hover:scale-105 transition">
                        <img src="https://xatimg.com/image/MjxtztH9qgVR.png" alt="Deseos" class="w-full h-full object-cover rounded-full border-2 border-[#ffe5ec] filter-9">
                    </div>
                    <span class="text-xs font-semibold text-vinoOscuro">Deseos ✨</span>
                </div>
            </div>
        </header>

        <!-- Separador de Pestañas estilo Instagram -->
        <div class="flex items-center justify-center gap-8 border-t border-[#800f2f]/20 mb-6 pt-3">
            <div class="flex items-center gap-2 text-xs font-bold tracking-widest uppercase text-[#800f2f] border-t-2 border-[#800f2f] -mt-3.5 pt-3">
                <i class="fa-solid fa-table-cells"></i>
                <span>Galería Sensual (10)</span>
            </div>
        </div>

        <!-- Cuadrícula de 10 Fotos -->
        <section id="galleryGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-2 gap-6">
            <!-- Las 10 tarjetas se renderizan dinámicamente desde JavaScript para máxima limpieza e interactividad -->
        </section>

    </main>

    <!-- Modal para ver publicación ampliada -->
    <div id="photoModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-[#2b0512]/75 backdrop-blur-sm">
        <div class="glass-pink rounded-3xl max-w-2xl w-full overflow-hidden shadow-2xl border border-[#ffe5ec]/40 animate-fadeIn">
            <div class="flex items-center justify-between px-5 py-3.5 border-b border-[#800f2f]/15 bg-[#ffe5ec]/80">
                <div class="flex items-center gap-2.5">
                    <img src="https://xatimg.com/image/MjxtztH9qgVR.png" alt="Marita" class="w-8 h-8 rounded-full object-cover border border-[#800f2f]">
                    <span class="font-bold text-sm text-vinoOscuro">MARITA (1526613604)</span>
                    <i class="fa-solid fa-circle-check text-[#0095f6] text-xs"></i>
                </div>
                <button onclick="closeModal()" class="cursor-pointer w-8 h-8 rounded-full flex items-center justify-center text-vinoOscuro hover:bg-[#ffb3c6] transition">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            
            <div class="relative aspect-square max-h-[60vh] w-full overflow-hidden bg-[#ffb3c6]">
                <img id="modalImage" src="" alt="Foto de Marita" class="w-full h-full object-cover">
                <!-- Frase superpuesta también en el modal -->
                <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-[#2b0512]/90 via-[#3d081b]/60 to-transparent p-6 pt-12 text-center">
                    <p id="modalOverlayQuote" class="font-serif italic text-lg sm:text-xl text-[#ffe5ec] drop-shadow-md leading-snug"></p>
                </div>
            </div>

            <div class="p-5 bg-[#ffe5ec]/90">
                <p id="modalCaption" class="text-sm sm:text-base text-vinoOscuro leading-relaxed mb-3"></p>
                <div class="flex items-center justify-between text-xs font-semibold text-borgona">
                    <span id="modalLikes"></span>
                    <span>Hace un momento • Bajo la lluvia 🌧️</span>
                </div>
            </div>
        </div>
    </div>

    <!-- Pie de Página Solicitado -->
    <footer class="relative z-20 py-6 text-center border-t border-[#800f2f]/15 bg-[#ffb3c6]/50 backdrop-blur-sm">
        <p class="italic text-xs tracking-wider text-vinoOscuro font-medium">
            HECHO POR BOLITAQUESO <i class="fa-solid fa-heart text-[#c9184a] mx-1 animate-pulse"></i>
        </p>
    </footer>

    <!-- Lógica JavaScript -->
    <script>
        // URL de la imagen protagonista proporcionada por el usuario
        const PROFILE_IMAGE_URL = "https://xatimg.com/image/MjxtztH9qgVR.png";

        // Datos de las 10 fotos con frase superpuesta en la imagen y mensaje sensual en la descripción
        const postsData = [
            {
                id: 1,
                filterClass: "filter-1",
                overlayQuote: "«Mi mirada dice lo que mis labios callan...»",
                caption: "No hace falta tocar para hacer sentir; a veces basta una mirada suave en medio de la noche para encenderlo todo. 💋✨",
                likes: 1248,
                liked: false
            },
            {
                id: 2,
                filterClass: "filter-2",
                overlayQuote: "«Dulce por fuera, fuego por dentro.»",
                caption: "Me gusta el equilibrio perfecto entre la ternura de una sonrisa y el peligro de un deseo que no pide permiso. 🔥🌸",
                likes: 1532,
                liked: false
            },
            {
                id: 3,
                filterClass: "filter-3",
                overlayQuote: "«El arte de seducir sin decir una palabra.»",
                caption: "Cada detalle cuenta cuando sabes exactamente el efecto que provocas. Déjate llevar por el aroma de mi esencia... 🌹💫",
                likes: 1890,
                liked: false
            },
            {
                id: 4,
                filterClass: "filter-4",
                overlayQuote: "«Bajo la lluvia, los secretos saben mejor.»",
                caption: "Escuchar caer las gotas mientras pienso en todo lo que aún nos queda por descubrir. ¿Te atreves a acercarte? 🌧️💋",
                likes: 1410,
                liked: false
            },
            {
                id: 5,
                filterClass: "filter-5",
                overlayQuote: "«Soy esa tentación a la que siempre vuelves.»",
                caption: "Hay encuentros que se quedan grabados en la piel y pensamientos que no te dejan dormir. Yo soy ambos. ✨🖤",
                likes: 2105,
                liked: false
            },
            {
                id: 6,
                filterClass: "filter-6",
                overlayQuote: "«Suave como el pétalo, intensa como la noche.»",
                caption: "Vistiéndome de rosa pero con el alma llena de pasión. Quédate cerca, que la noche apenas comienza... 🌷🔥",
                likes: 1674,
                liked: false
            },
            {
                id: 7,
                filterClass: "filter-7",
                overlayQuote: "«Tus ganas y las mías tienen cita hoy.»",
                caption: "No busco lo común, busco esa química que se siente incluso a través de la pantalla. Siente el latido. 💓✨",
                likes: 1945,
                liked: false
            },
            {
                id: 8,
                filterClass: "filter-8",
                overlayQuote: "«Un suspiro tuyo y pierdo la calma.»",
                caption: "Me encanta provocar sonrisas cómplices y miradas que lo dicen absolutamente todo sin necesidad de explicaciones. 😉💋",
                likes: 1780,
                liked: false
            },
            {
                id: 9,
                filterClass: "filter-9",
                overlayQuote: "«Prohibido mirar sin enamorarse.»",
                caption: "Dicen que lo bueno se hace esperar, pero lo inolvidable llega cuando menos lo esperas y te cambia el ritmo. 🌸🔥",
                likes: 2310,
                liked: false
            },
            {
                id: 10,
                filterClass: "filter-10",
                overlayQuote: "«Siempre tuya en tus mejores pensamientos.»",
                caption: "Cerrando esta galería con mi mejor versión: auténtica, femenina y lista para conquistar tu mente esta noche. 👑💖",
                likes: 2599,
                liked: false
            }
        ];

        // Renderizar las 10 tarjetas estilo Instagram
        function renderGallery() {
            const grid = document.getElementById('galleryGrid');
            grid.innerHTML = '';

            postsData.forEach((post, index) => {
                const card = document.createElement('article');
                card.className = 'glass-pink rounded-3xl overflow-hidden flex flex-col transition-transform duration-300 hover:-translate-y-1';

                card.innerHTML = `
                    <!-- Cabecera mini del post -->
                    <div class="flex items-center justify-between px-4 py-3 border-b border-[#800f2f]/10">
                        <div class="flex items-center gap-2.5">
                            <img src="${PROFILE_IMAGE_URL}" alt="MARITA" class="w-8 h-8 rounded-full object-cover border border-[#800f2f]" onerror="this.onerror=null;this.src='https://placehold.co/100x100/ffb3c6/3d081b?text=M';">
                            <div>
                                <div class="flex items-center gap-1">
                                    <span class="font-bold text-xs text-vinoOscuro">MARITA (1526613604)</span>
                                    <i class="fa-solid fa-circle-check text-[#0095f6] text-[11px]"></i>
                                </div>
                                <span class="block text-[10px] text-borgona">Foto #${post.id} • Exclusiva</span>
                            </div>
                        </div>
                        <button onclick="openModal(${index})" class="cursor-pointer text-vinoOscuro/70 hover:text-vinoOscuro p-1.5" title="Ampliar foto">
                            <i class="fa-solid fa-expand text-sm"></i>
                        </button>
                    </div>

                    <!-- Contenedor de Imagen con Frase Superpuesta -->
                    <div class="relative aspect-square w-full overflow-hidden bg-[#ffb3c6] group cursor-pointer" ondblclick="doubleClickLike(${index}, event)" onclick="openModal(${index})">
                        <img 
                            src="${PROFILE_IMAGE_URL}" 
                            alt="Foto sensual ${post.id}" 
                            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105 ${post.filterClass}"
                            onerror="this.onerror=null;this.src='https://placehold.co/600x600/ffb3c6/3d081b?text=MARITA+${post.id}';"
                        >
                        
                        <!-- Corazón animado en el centro al dar doble clic -->
                        <div id="burst-${index}" class="hidden absolute inset-0 flex items-center justify-center pointer-events-none">
                            <i class="fa-solid fa-heart text-white text-7xl drop-shadow-[0_4px_15px_rgba(201,24,74,0.9)]"></i>
                        </div>

                        <!-- Frase sensual puesta directamente sobre la imagen -->
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-[#2b0512]/90 via-[#3d081b]/65 to-transparent p-4 pt-10 text-center">
                            <p class="font-serif italic text-base sm:text-lg text-[#ffe5ec] font-medium tracking-wide drop-shadow">
                                ${post.overlayQuote}
                            </p>
                        </div>
                    </div>

                    <!-- Barra de Interacciones y Pie de Foto (Mensaje Sensual) -->
                    <div class="p-4 flex-1 flex flex-col justify-between bg-[#ffe5ec]/50">
                        <div>
                            <div class="flex items-center justify-between mb-2.5">
                                <div class="flex items-center gap-4">
                                    <button onclick="toggleLike(${index})" class="cursor-pointer text-xl transition-transform active:scale-125 ${post.liked ? 'text-[#e01e5a]' : 'text-vinoOscuro hover:text-[#c9184a]'}" aria-label="Me gusta">
                                        <i class="${post.liked ? 'fa-solid' : 'fa-regular'} fa-heart"></i>
                                    </button>
                                    <button onclick="openModal(${index})" class="cursor-pointer text-xl text-vinoOscuro hover:text-[#c9184a] transition" aria-label="Ver detalle">
                                        <i class="fa-regular fa-comment"></i>
                                    </button>
                                    <button onclick="sharePost(${post.id})" class="cursor-pointer text-xl text-vinoOscuro hover:text-[#c9184a] transition" aria-label="Compartir">
                                        <i class="fa-regular fa-paper-plane"></i>
                                    </button>
                                </div>
                                <span id="likes-count-${index}" class="text-xs font-bold text-vinoOscuro">
                                    ${post.likes.toLocaleString('es-ES')} Me gusta
                                </span>
                            </div>

                            <!-- Mensaje bonito y sensual de la foto -->
                            <p class="text-xs sm:text-sm text-vinoOscuro leading-relaxed">
                                <span class="font-bold mr-1">marita_oficial</span>
                                ${post.caption}
                            </p>
                        </div>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        // Dar / Quitar Me Gusta
        function toggleLike(index) {
            const post = postsData[index];
            post.liked = !post.liked;
            post.likes += post.liked ? 1 : -1;
            renderGallery();
            if (post.liked) {
                showToast(`Te encantó la foto #${post.id} de Marita 💋`);
            }
        }

        // Doble clic sobre la foto para dar Me Gusta con animación
        function doubleClickLike(index, event) {
            event.stopPropagation();
            const post = postsData[index];
            if (!post.liked) {
                post.liked = true;
                post.likes += 1;
                renderGallery();
            }
            const burst = document.getElementById(`burst-${index}`);
            if (burst) {
                burst.classList.remove('hidden');
                burst.classList.add('heart-burst');
                setTimeout(() => {
                    burst.classList.add('hidden');
                    burst.classList.remove('heart-burst');
                }, 800);
            }
        }

        // Abrir modal de detalle
        function openModal(index) {
            const post = postsData[index];
            const modal = document.getElementById('photoModal');
            const img = document.getElementById('modalImage');
            
            img.src = PROFILE_IMAGE_URL;
            img.className = `w-full h-full object-cover ${post.filterClass}`;
            document.getElementById('modalOverlayQuote').textContent = post.overlayQuote;
            document.getElementById('modalCaption').textContent = post.caption;
            document.getElementById('modalLikes').textContent = `❤️ ${post.likes.toLocaleString('es-ES')} Me gusta`;
            
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('photoModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Cerrar modal al hacer clic fuera
        document.getElementById('photoModal').addEventListener('click', function(e) {
            if (e.target === this) closeModal();
        });

        // Botón Seguir
        let isFollowing = false;
        function toggleFollow() {
            isFollowing = !isFollowing;
            const btn = document.getElementById('followBtn');
            const count = document.getElementById('followersCount');
            if (isFollowing) {
                btn.textContent = 'Siguiendo ✓';
                btn.classList.replace('bg-[#c9184a]', 'bg-[#3d081b]');
                count.textContent = '14.8K + 1';
                showToast('Ahora sigues a MARITA (1526613604) 🌸');
            } else {
                btn.textContent = 'Seguir';
                btn.classList.replace('bg-[#3d081b]', 'bg-[#c9184a]');
                count.textContent = '14.8K';
                showToast('Dejaste de seguir el perfil');
            }
        }

        function sendKiss() {
            showToast('¡Enviaste un beso sensual a MARITA! 💋✨');
        }

        function sharePost(id) {
            showToast(`Enlace de la foto #${id} listo para compartir 💖`);
        }

        // Copiar ID usando document.execCommand para compatibilidad en iframes
        function copyProfileId() {
            const tempInput = document.createElement('input');
            tempInput.value = 'MARITA (1526613604)';
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                showToast('ID copiado: MARITA (1526613604) 📋');
            } catch (err) {
                showToast('ID: 1526613604');
            }
            document.body.removeChild(tempInput);
        }

        // Toast notification helper
        let toastTimeout;
        function showToast(msg) {
            const toast = document.getElementById('toastNotification');
            const text = document.getElementById('toastMessage');
            text.textContent = msg;
            toast.classList.remove('translate-y-20', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 2800);
        }

        // ==========================================
        // SISTEMA DE LLUVIA SUAVE EN CANVAS
        // ==========================================
        const canvas = document.getElementById('rainCanvas');
        const ctx = canvas.getContext('2d');
        let rainActive = true;
        let raindrops = [];
        let animationFrameId;

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        class Raindrop {
            constructor() {
                this.reset(true);
            }
            reset(initial = false) {
                this.x = Math.random() * canvas.width;
                this.y = initial ? Math.random() * canvas.height : -20;
                this.length = Math.random() * 18 + 10;
                this.speed = Math.random() * 4 + 3.5;
                this.opacity = Math.random() * 0.45 + 0.25;
                this.wind = -0.6;
            }
            update() {
                this.y += this.speed;
                this.x += this.wind;
                if (this.y > canvas.height + 20) {
                    this.reset();
                }
            }
            draw() {
                ctx.beginPath();
                ctx.moveTo(this.x, this.y);
                ctx.lineTo(this.x + this.wind * 2, this.y + this.length);
                // Gotas en tono vino/rosado cristalino para que luzcan sobre el fondo rosita
                ctx.strokeStyle = `rgba(128, 15, 47, ${this.opacity})`;
                ctx.lineWidth = 1.4;
                ctx.lineCap = 'round';
                ctx.stroke();
            }
        }

        function initRain() {
            resizeCanvas();
            raindrops = [];
            const dropCount = Math.min(140, Math.floor(window.innerWidth / 8));
            for (let i = 0; i < dropCount; i++) {
                raindrops.push(new Raindrop());
            }
        }

        function animateRain() {
            if (!rainActive) return;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let drop of raindrops) {
                drop.update();
                drop.draw();
            }
            animationFrameId = requestAnimationFrame(animateRain);
        }

        // Botón para activar o desactivar la lluvia
        function toggleRain() {
            rainActive = !rainActive;
            const btnText = document.getElementById('rainBtnText');
            const rainIcon = document.getElementById('rainIcon');
            const btn = document.getElementById('toggleRainBtn');

            if (rainActive) {
                canvas.style.opacity = '1';
                btnText.textContent = 'Desactivar Lluvia';
                rainIcon.className = 'fa-solid fa-cloud-rain animate-bounce';
                btn.classList.remove('bg-[#ffe5ec]', 'text-vinoOscuro', 'border', 'border-[#800f2f]');
                btn.classList.add('bg-[#800f2f]', 'text-[#ffe5ec]');
                animateRain();
                showToast('Lluvia romántica activada 🌧️✨');
            } else {
                canvas.style.opacity = '0';
                cancelAnimationFrame(animationFrameId);
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                btnText.textContent = 'Activar Lluvia';
                rainIcon.className = 'fa-solid fa-droplet-slash';
                btn.classList.remove('bg-[#800f2f]', 'text-[#ffe5ec]');
                btn.classList.add('bg-[#ffe5ec]', 'text-vinoOscuro', 'border', 'border-[#800f2f]');
                showToast('Lluvia desactivada ☀️');
            }
        }

        window.addEventListener('resize', () => {
            initRain();
        });

        window.onload = function() {
            renderGallery();
            initRain();
            animateRain();
        };
    </script>
</body>
</html>
