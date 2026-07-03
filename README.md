<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ArchVault | El Servidor Survival Definitivo</title>
    <style>
        :root {
            --bg-color: #060608;
            --sidebar-bg: rgba(15, 15, 22, 0.85);
            --card-bg: #111116;
            --accent-vault: #00e5ff; /* Azul cian brillante */
            --stone-text: #9a9ab0;
            --text-light: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-light);
            margin: 0;
            padding: 0;
            display: flex;
            scroll-behavior: smooth;
        }

        /* BARRA DE NAVEGACIÓN FLOTANTE ULTRA REDONDEADA */
        .sidebar {
            position: fixed;
            top: 25px;
            left: 25px;
            bottom: 25px;
            width: 230px;
            background: var(--sidebar-bg);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(0, 229, 255, 0.15);
            border-radius: 24px; /* Bordes de la barra muy redondeados */
            padding: 2.5rem 1rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 15px 35px rgba(0,0,0,0.8);
            z-index: 100;
        }

        .logo-area {
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--accent-vault);
            text-transform: uppercase;
            letter-spacing: 4px;
            margin-bottom: 3.5rem;
            text-align: center;
            text-shadow: 0 0 15px rgba(0, 229, 255, 0.4);
        }

        /* BOTONES TIPO PÍLDORA FLOTANTE */
        .sidebar a {
            display: block;
            width: 85%;
            padding: 0.9rem 1rem;
            color: var(--text-light);
            text-decoration: none;
            font-weight: 600;
            margin-bottom: 1.2rem;
            border-radius: 50px; /* Botones estilo píldora totalmente redondeados */
            text-align: center;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid transparent;
            background: rgba(255, 255, 255, 0.02);
        }

        .sidebar a:hover {
            background: rgba(0, 229, 255, 0.1);
            border: 1px solid var(--accent-vault);
            color: var(--accent-vault);
            transform: scale(1.05);
            box-shadow: 0 0 20px rgba(0, 229, 255, 0.25);
        }

        /* CONTENIDO PRINCIPAL */
        .main-content {
            margin-left: 300px;
            padding: 40px;
            width: calc(100% - 340px);
        }

        section {
            padding: 60px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.03);
        }

        h2 {
            font-size: 2.4rem;
            color: var(--accent-vault);
            margin-bottom: 1.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* SECCIÓN INICIO (HERO) */
        .hero {
            text-align: center;
            background: linear-gradient(rgba(6, 6, 8, 0.75), rgba(6, 6, 8, 1)), url('https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=1000') center/cover;
            padding: 120px 20px;
            border-radius: 28px; /* Redondeado grande para el banner principal */
            border: 1px solid rgba(255, 255, 255, 0.03);
            margin-bottom: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .hero h1 {
            font-size: 4rem;
            margin: 0;
            letter-spacing: 4px;
            text-transform: uppercase;
        }

        .hero p {
            color: var(--stone-text);
            font-size: 1.3rem;
            margin-top: 1rem;
        }

        /* CAJA DE IP TOTALMENTE REDONDEADA */
        .ip-box {
            background: #000;
            display: inline-flex;
            align-items: center;
            padding: 14px 30px;
            border-radius: 50px; /* Bordes de IP tipo óvalo */
            border: 1px solid var(--accent-vault);
            margin-top: 2rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .ip-box:hover { 
            transform: scale(1.05);
            box-shadow: 0 0 25px rgba(0, 229, 255, 0.45);
        }

        /* TARJETAS DE ESTADÍSTICAS REDONDEADAS */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 2.5rem 2rem;
            border-radius: 20px; /* Tarjetas de estadísticas redondeadas */
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.03);
            box-shadow: 0 8px 25px rgba(0,0,0,0.5);
        }

        .stat-number {
            font-size: 2.8rem;
            font-weight: bold;
            color: var(--accent-vault);
            margin-bottom: 0.5rem;
        }

        /* TARJETAS DE ANUNCIOS REDONDEADAS */
        .announcement-card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 20px; /* Tarjetas de anuncios redondeadas */
            margin-bottom: 1.5rem;
            border: 1px solid rgba(255, 255, 255, 0.02);
            border-left: 5px solid var(--accent-vault);
            box-shadow: 0 8px 25px rgba(0,0,0,0.4);
        }

        .announcement-date {
            font-size: 0.85rem;
            color: var(--accent-vault);
            font-weight: bold;
            text-transform: uppercase;
            margin-bottom: 0.5rem;
        }

        /* BLOQUE DE HISTORIA REDONDEADO */
        .history-text {
            line-height: 1.9;
            color: #d1d1d6;
            font-size: 1.15rem;
            background: var(--card-bg);
            padding: 2.5rem;
            border-radius: 24px; /* Bloque de historia redondeado */
            border: 1px solid rgba(255, 255, 255, 0.03);
            box-shadow: 0 8px 25px rgba(0,0,0,0.4);
        }

        .highlight-phrase {
            font-size: 1.4rem;
            color: var(--accent-vault);
            font-weight: bold;
            text-align: center;
            margin: 2rem 0;
            font-style: italic;
        }
    </style>
</head>
<body>

    <!-- MENÚ FLOTANTE IZQUIERDA ULTRA REDONDEADO -->
    <nav class="sidebar">
        <div class="logo-area">ArchVault</div>
        <a href="#inicio">Inicio</a>
        <a href="#estadisticas">Estadísticas</a>
        <a href="#anuncios">Anuncios</a>
        <a href="#historia">Historia</a>
    </nav>

    <!-- CONTENIDO PRINCIPAL -->
    <div class="main-content">
        
        <!-- INICIO -->
        <section id="inicio" class="hero">
            <h1>ARCHVAULT</h1>
            <p>Aventúrate en las profundidades del Survival definitivo. Estructuras masivas, misterios ancestrales y un mapa limpio.</p>
            <div class="ip-box" onclick="copiarIP()">
                <span id="server-ip" style="font-family: monospace; font-size: 1.2rem; font-weight: bold; margin-right: 20px;">play.archvault.net</span>
                <span style="color: var(--accent-vault); font-size: 0.9rem; font-weight: bold;">📋 COPIAR IP</span>
            </div>
        </section>

        <!-- ESTADÍSTICAS -->
        <section id="estadisticas">
            <h2>Bóveda de Datos (Stats)</h2>
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-number" id="online-players">0</div>
                    <div style="color: var(--stone-text); font-weight: 600;">Exploradores Online</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">20.0</div>
                    <div style="color: var(--stone-text); font-weight: 600;">Estabilidad (TPS)</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">Java</div>
                    <div style="color: var(--stone-text); font-weight: 600;">Plataforma Oficial</div>
                </div>
            </div>
        </section>

        <!-- ANUNCIOS -->
        <section id="anuncios">
            <h2>Registros de la Bóveda (Anuncios)</h2>
            <div class="announcement-card">
                <div class="announcement-date">Fase de Lanzamiento</div>
                <h3>¡Las puertas de ArchVault se abren hoy!</h3>
                <p>Comienza la carrera por dominar el mapa. Reúne a tu clan, diseña tus fortalezas subterráneas y asegura tus cofres antes que los demás.</p>
            </div>
            <div class="announcement-card">
                <div class="announcement-date">Comunidad</div>
                <h3>Gran Apertura del Servidor de Discord</h3>
                <p>Ya puedes unirte a nuestro Discord oficial para conocer al Staff, reportar bugs, proponer ideas y participar en los sorteos semanales.</p>
            </div>
        </section>

        <!-- HISTORIA -->
        <section id="historia">
            <h2>Nuestra Leyenda</h2>
            <div class="history-text">
                <p>ArchVault no es un mundo survival común y plano. Este proyecto nace con la ambición de desafiar a los constructores y jugadores técnicos de Minecraft a crear verdaderas obras de arte arquitectónicas: bóvedas acorazadas, arcos colosales que cruzan cañones y monumentos ocultos en lo profundo de la piedra.</p>
                
                <div class="highlight-phrase">
                    "En ArchVault, nosotros abrimos tu bóveda a la felicidad."
                </div>

                <p>Este es nuestro segundo gran servidor de pago. Tras haber aprendido de nuestros proyectos pasados, hemos decidido apostar por un entorno Java ultra optimizado donde el rendimiento no sea un problema. Aquí, tu único límite es la escala de tus bloques y la fuerza de tus muros.</p>
            </div>
        </section>

    </div>

    <script>
        // Recuerda cambiar esto por tu IP o dominio cuando lo compres
        const IP_DEL_SERVIDOR = 'play.hypixel.net'; 

        function copiarIP() {
            const ipText = document.getElementById('server-ip').innerText;
            navigator.clipboard.writeText(ipText);
            alert('¡IP de ArchVault copiada! Añádela a tu lista de Minecraft.');
        }

        async function actualizarStats() {
            try {
                const response = await fetch(`https://api.mcsrvstat.us/2/${IP_DEL_SERVIDOR}`);
                const data = await response.json();
                if(data.online) {
                    document.getElementById('online-players').innerText = data.players.online;
                }
            } catch (e) {
                console.log("Cargando datos de la bóveda...");
            }
        }
        actualizarStats();
    </script>
</body>
</html>
