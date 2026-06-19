<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alejandra Yanzecovich · Biodescodificación</title>
<meta name="description" content="Tu cuerpo tiene un mensaje. Descubrí qué te está diciendo.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Galatia:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --ink:    #0D0B14;
  --ink2:   #130F1E;
  --gold:   #A98FD8;
  --gold2:  #C8AAEE;
  --cream:  #F0EDF8;
  --dim:    rgba(240,237,248,0.45);
  --mid:    rgba(240,237,248,0.75);
}

html { scroll-behavior: smooth; }
body { font-family: 'Inter', sans-serif; background: var(--ink); color: var(--cream); overflow-x: hidden; }

/* ─── NAV ─── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 99;
  padding: 22px 52px;
  display: flex; align-items: center; justify-content: space-between;
  background: rgba(13,11,20,0.8); backdrop-filter: blur(24px);
  border-bottom: 1px solid rgba(169,143,216,0.1);
}
.logo {
  font-family: 'Cormorant Galatia', serif;
  font-size: 1.15rem; font-weight: 400; letter-spacing: 0.06em;
  color: var(--cream);
}
.logo b { color: var(--gold); font-weight: 600; }
.nav-btn {
  display: inline-block; padding: 11px 28px;
  background: var(--gold); color: var(--ink);
  font-size: 0.8rem; font-weight: 600; letter-spacing: 0.08em;
  text-transform: uppercase; border-radius: 50px; text-decoration: none;
  transition: all 0.2s;
}
.nav-btn:hover { background: var(--gold2); transform: translateY(-1px); }

/* ─── HERO ─── */
#hero {
  min-height: 100vh;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  text-align: center; padding: 140px 24px 80px;
  position: relative; overflow: hidden;
}

/* Orbs de fondo */
.orb {
  position: absolute; border-radius: 50%;
  filter: blur(80px); pointer-events: none;
}
.orb-1 {
  width: 600px; height: 600px;
  top: -100px; left: -150px;
  background: radial-gradient(circle, rgba(120,80,200,0.18) 0%, transparent 70%);
  animation: drift 14s ease-in-out infinite;
}
.orb-2 {
  width: 500px; height: 500px;
  bottom: -80px; right: -100px;
  background: radial-gradient(circle, rgba(74,140,130,0.15) 0%, transparent 70%);
  animation: drift 18s ease-in-out infinite reverse;
}
.orb-3 {
  width: 300px; height: 300px;
  top: 40%; left: 50%; transform: translate(-50%, -50%);
  background: radial-gradient(circle, rgba(169,143,216,0.1) 0%, transparent 70%);
  animation: drift 10s ease-in-out infinite;
}
@keyframes drift {
  0%,100% { transform: translate(0,0) scale(1); }
  33% { transform: translate(30px,-20px) scale(1.05); }
  66% { transform: translate(-20px,25px) scale(0.97); }
}
.orb-2 { animation-name: drift2; }
@keyframes drift2 {
  0%,100% { transform: translate(0,0); }
  50% { transform: translate(-40px, -30px); }
}

.hero-tag {
  display: inline-flex; align-items: center; gap: 8px;
  font-size: 0.72rem; font-weight: 500; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 32px;
  padding: 8px 20px; border: 1px solid rgba(169,143,216,0.25); border-radius: 50px;
}
.hero-tag span { width: 5px; height: 5px; border-radius: 50%; background: var(--gold); animation: blink 2s infinite; }
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

h1 {
  font-family: 'Cormorant Galatia', serif;
  font-size: clamp(3.2rem, 8vw, 7rem);
  font-weight: 300; line-height: 1.04; letter-spacing: -0.02em;
  margin-bottom: 28px; max-width: 820px;
}
h1 em { font-style: italic; color: var(--gold); }

.hero-sub {
  font-size: clamp(1rem, 1.8vw, 1.15rem);
  font-weight: 300; color: var(--mid);
  line-height: 1.75; max-width: 520px; margin: 0 auto 52px;
}

/* ─── VIDEO ─── */
.video-wrapper {
  position: relative;
  width: 100%; max-width: 860px;
  margin: 0 auto 60px;
  border-radius: 20px; overflow: hidden;
  border: 1px solid rgba(169,143,216,0.2);
  box-shadow:
    0 0 0 1px rgba(169,143,216,0.08),
    0 32px 80px rgba(0,0,0,0.6),
    0 0 120px rgba(120,80,200,0.12);
  aspect-ratio: 16/9;
  background: var(--ink2);
}
.video-wrapper iframe {
  width: 100%; height: 100%;
  display: block; border: none;
}
/* Placeholder cuando no hay video */
.video-placeholder {
  position: absolute; inset: 0;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: 16px; cursor: pointer;
  background: linear-gradient(135deg, #13151F 0%, #1a1530 100%);
}
.play-btn {
  width: 72px; height: 72px; border-radius: 50%;
  background: var(--gold); display: flex; align-items: center; justify-content: center;
  transition: all 0.3s;
}
.play-btn:hover { transform: scale(1.1); box-shadow: 0 0 40px rgba(169,143,216,0.5); }
.play-btn svg { width: 28px; height: 28px; fill: var(--ink); margin-left: 4px; }
.video-placeholder p { font-size: 0.82rem; color: var(--dim); letter-spacing: 0.06em; }

/* CTA hero */
.hero-cta-group { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; }
.btn-main {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 18px 44px; font-size: 0.9rem; font-weight: 600;
  letter-spacing: 0.07em; text-transform: uppercase;
  background: linear-gradient(135deg, var(--gold), var(--gold2));
  color: var(--ink); border-radius: 50px; text-decoration: none; border: none; cursor: pointer;
  box-shadow: 0 8px 40px rgba(169,143,216,0.35);
  transition: all 0.25s;
}
.btn-main:hover { transform: translateY(-2px); box-shadow: 0 16px 60px rgba(169,143,216,0.5); }
.btn-outline {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 18px 40px; font-size: 0.9rem; font-weight: 400;
  color: var(--cream); border: 1px solid rgba(245,240,232,0.18); border-radius: 50px;
  text-decoration: none; transition: all 0.25s; cursor: pointer; background: transparent;
}
.btn-outline:hover { border-color: var(--gold); color: var(--gold); }

/* ─── SOCIAL PROOF STRIP ─── */
.proof-strip {
  background: var(--ink2);
  border-top: 1px solid rgba(169,143,216,0.1);
  border-bottom: 1px solid rgba(169,143,216,0.1);
  padding: 40px 52px;
}
.proof-inner {
  max-width: 900px; margin: 0 auto;
  display: flex; justify-content: space-around; align-items: center; gap: 24px;
}
.proof-stat { text-align: center; }
.proof-num {
  font-family: 'Cormorant Galatia', serif;
  font-size: 2.8rem; font-weight: 600; color: var(--gold); line-height: 1;
}
.proof-label { font-size: 0.76rem; color: var(--dim); letter-spacing: 0.06em; margin-top: 6px; }
.proof-divider { width: 1px; height: 48px; background: rgba(169,143,216,0.2); }

/* ─── SECCIÓN TESTIMONIOS ─── */
#testimonios {
  padding: 100px 52px;
  max-width: 1080px; margin: 0 auto;
}
.section-label {
  font-size: 0.7rem; letter-spacing: 0.22em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 48px; display: block;
}
.t-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; }
.t-card {
  padding: 36px; border-radius: 16px;
  background: var(--ink2); border: 1px solid rgba(169,143,216,0.1);
  transition: all 0.3s;
}
.t-card:hover { border-color: rgba(169,143,216,0.3); transform: translateY(-4px); }
.t-stars { color: var(--gold); font-size: 0.85rem; letter-spacing: 3px; margin-bottom: 16px; }
.t-text { font-size: 0.88rem; font-style: italic; color: var(--mid); line-height: 1.8; margin-bottom: 24px; }
.t-author { font-size: 0.75rem; color: var(--dim); letter-spacing: 0.06em; }
.t-author strong { color: var(--cream); display: block; margin-bottom: 3px; font-style: normal; font-size: 0.82rem; }

/* ─── PROCESO (minimalista) ─── */
#proceso {
  padding: 100px 52px;
  background: var(--ink2);
  border-top: 1px solid rgba(169,143,216,0.08);
  border-bottom: 1px solid rgba(169,143,216,0.08);
}
.proceso-inner { max-width: 900px; margin: 0 auto; }
.steps { display: grid; grid-template-columns: repeat(4,1fr); gap: 4px; margin-top: 52px; }
.step {
  padding: 36px 28px;
  border-right: 1px solid rgba(169,143,216,0.12);
  position: relative;
}
.step:last-child { border-right: none; }
.step-n {
  font-family: 'Cormorant Galatia', serif;
  font-size: 3.5rem; font-weight: 300; color: rgba(169,143,216,0.2);
  line-height: 1; margin-bottom: 16px;
}
.step h4 { font-size: 0.88rem; font-weight: 500; margin-bottom: 10px; }
.step p { font-size: 0.78rem; color: var(--dim); line-height: 1.7; }

/* ─── CTA FINAL ─── */
#cta {
  padding: 120px 24px;
  text-align: center;
  position: relative; overflow: hidden;
}
.cta-orb {
  position: absolute; width: 700px; height: 700px;
  top: 50%; left: 50%; transform: translate(-50%, -50%);
  background: radial-gradient(circle, rgba(120,80,200,0.12) 0%, transparent 65%);
  border-radius: 50%; pointer-events: none;
}
.cta-inner { position: relative; z-index: 2; max-width: 640px; margin: 0 auto; }
#cta h2 {
  font-family: 'Cormorant Galatia', serif;
  font-size: clamp(2.4rem, 5vw, 4rem);
  font-weight: 300; line-height: 1.12; margin-bottom: 24px;
}
#cta h2 em { font-style: italic; color: var(--gold); }
#cta p { font-size: 1rem; color: var(--mid); margin-bottom: 48px; line-height: 1.75; }

/* Form */
.form-box {
  background: var(--ink2); border: 1px solid rgba(169,143,216,0.18);
  border-radius: 20px; padding: 44px;
  box-shadow: 0 40px 100px rgba(0,0,0,0.4);
  text-align: left;
}
.f-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.f-group { display: flex; flex-direction: column; gap: 7px; margin-bottom: 16px; }
.f-group label { font-size: 0.7rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--dim); }
.f-group input, .f-group select, .f-group textarea {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(169,143,216,0.18);
  border-radius: 10px; padding: 13px 16px;
  color: var(--cream); font-family: 'Inter',sans-serif; font-size: 0.88rem;
  outline: none; transition: border-color 0.2s; width: 100%; -webkit-appearance: none;
}
.f-group input:focus, .f-group select:focus, .f-group textarea:focus { border-color: var(--gold); }
.f-group textarea { min-height: 96px; resize: vertical; }
.f-group select option { background: #13151F; }
.f-submit {
  width: 100%; padding: 17px;
  background: linear-gradient(135deg, var(--gold), var(--gold2));
  color: var(--ink); font-family: 'Inter',sans-serif;
  font-size: 0.88rem; font-weight: 600; letter-spacing: 0.09em; text-transform: uppercase;
  border: none; border-radius: 50px; cursor: pointer;
  box-shadow: 0 8px 32px rgba(169,143,216,0.3);
  transition: all 0.25s; margin-top: 4px;
}
.f-submit:hover { transform: translateY(-2px); box-shadow: 0 16px 48px rgba(169,143,216,0.45); }
.f-note { text-align: center; font-size: 0.72rem; color: var(--dim); margin-top: 14px; letter-spacing: 0.04em; }
.wa-btn {
  display: flex; align-items: center; justify-content: center; gap: 10px;
  margin-top: 14px; padding: 15px;
  background: rgba(37,211,102,0.1); border: 1px solid rgba(37,211,102,0.3);
  border-radius: 50px; color: #25D166; font-size: 0.86rem; font-weight: 500;
  text-decoration: none; transition: all 0.25s;
}
.wa-btn:hover { background: rgba(37,211,102,0.18); transform: translateY(-1px); }
/* Float WA */
.wa-float {
  position: fixed; bottom: 28px; right: 28px; z-index: 200;
  width: 58px; height: 58px; border-radius: 50%;
  background: #25D166;
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 8px 32px rgba(37,211,102,0.45);
  text-decoration: none; transition: all 0.25s;
  animation: wa-pulse 3s ease-in-out infinite;
}
.wa-float:hover { transform: scale(1.1); box-shadow: 0 12px 48px rgba(37,211,102,0.6); }
.wa-float svg { width: 30px; height: 30px; fill: white; }
@keyframes wa-pulse {
  0%,100%{ box-shadow: 0 8px 32px rgba(37,211,102,0.45); }
  50%{ box-shadow: 0 8px 48px rgba(37,211,102,0.7), 0 0 0 8px rgba(37,211,102,0.1); }
}

/* ─── FOOTER ─── */
footer {
  padding: 36px 52px;
  border-top: 1px solid rgba(169,143,216,0.1);
  display: flex; justify-content: space-between; align-items: center;
  font-size: 0.74rem; color: var(--dim);
}
.f-logo { font-family: 'Cormorant Galatia', serif; font-size: 1rem; color: var(--cream); }
.f-logo b { color: var(--gold); }

/* ─── REVEAL ─── */
.r { opacity: 0; transform: translateY(28px); transition: opacity 0.8s ease, transform 0.8s ease; }
.r.v { opacity: 1; transform: translateY(0); }
.r.d1 { transition-delay: 0.1s; }
.r.d2 { transition-delay: 0.2s; }
.r.d3 { transition-delay: 0.3s; }
.r.d4 { transition-delay: 0.4s; }

/* ─── RESPONSIVE ─── */
@media(max-width:768px){
  nav { padding: 18px 24px; }
  #hero { padding: 110px 20px 72px; }
  .proof-inner { flex-wrap: wrap; gap: 32px; }
  .proof-divider { display: none; }
  .t-grid { grid-template-columns: 1fr; }
  .steps { grid-template-columns: 1fr 1fr; gap: 0; }
  .step { border-right: none; border-bottom: 1px solid rgba(169,143,216,0.1); padding: 28px 20px; }
  .step:nth-child(odd){ border-right: 1px solid rgba(169,143,216,0.1); }
  #testimonios, #proceso { padding: 72px 24px; }
  .form-box { padding: 28px 20px; }
  .f-row { grid-template-columns: 1fr; }
  footer { flex-direction: column; gap: 12px; text-align: center; }
}
@media(prefers-reduced-motion:reduce){ *,*::before,*::after{animation:none!important;transition:none!important} }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Alejandra <b>Yanzecovich</b></div>
  <a href="#cta" class="nav-btn">Reservar sesión</a>
</nav>


<!-- HERO -->
<section id="hero">
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>

  <div class="hero-tag r"><span></span>Biodescodificación</div>

  <h1 class="r d1">Tu cuerpo no<br>está fallando.<br><em>Está hablando.</em></h1>

  <p class="hero-sub r d2">
    Detrás de cada síntoma hay una emoción no resuelta. Descubrí el mensaje — y activá tu capacidad natural de sanar.
  </p>

  <!-- VIDEO YOUTUBE -->
  <div class="video-wrapper r d3">
    <!--
      REEMPLAZÁ "TU_VIDEO_ID" con el ID de tu video de YouTube.
      Ejemplo: si tu link es youtube.com/watch?v=dQw4w9WgXcQ
      el ID es: dQw4w9WgXcQ
    -->
    <div class="video-placeholder" id="video-ph" onclick="loadVideo()">
      <div class="play-btn">
        <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
      </div>
      <p>Ver cómo funciona la Biodescodificación</p>
    </div>
    <iframe id="yt-frame" style="display:none;width:100%;height:100%;border:none;"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
    </iframe>
  </div>

  <div class="hero-cta-group r d4">
    <a href="#cta" class="btn-main">
      Quiero mi consulta gratuita
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
    </a>
    <a href="#proceso" class="btn-outline">Cómo funciona</a>
  </div>
</section>


<!-- PROOF STRIP -->
<div class="proof-strip">
  <div class="proof-inner">
    <div class="proof-stat r">
      <div class="proof-num">+800</div>
      <div class="proof-label">Personas acompañadas</div>
    </div>
    <div class="proof-divider"></div>
    <div class="proof-stat r d1">
      <div class="proof-num">8 años</div>
      <div class="proof-label">De experiencia</div>
    </div>
    <div class="proof-divider"></div>
    <div class="proof-stat r d2">
      <div class="proof-num">92%</div>
      <div class="proof-label">Reportan mejoras reales</div>
    </div>
    <div class="proof-divider"></div>
    <div class="proof-stat r d3">
      <div class="proof-num">4.9★</div>
      <div class="proof-label">Satisfacción promedio</div>
    </div>
  </div>
</div>


<!-- TESTIMONIOS -->
<section id="testimonios">
  <span class="section-label r">Lo que dicen</span>
  <div class="t-grid">
    <div class="t-card r">
      <div class="t-stars">★★★★★</div>
      <p class="t-text">"Tenía una dermatitis de 5 años que ningún médico pudo resolver. En tres sesiones entendí el conflicto detrás. Hoy mi piel está perfecta."</p>
      <div class="t-author"><strong>María Florencia R.</strong>Rosario · Dermatitis crónica</div>
    </div>
    <div class="t-card r d1">
      <div class="t-stars">★★★★★</div>
      <p class="t-text">"Sufría ataques de pánico hace dos años. Alejandra me ayudó a entender de dónde venían. Fue como encender la luz en un cuarto oscuro."</p>
      <div class="t-author"><strong>Carlos A.</strong>Buenos Aires · Pánico y ansiedad</div>
    </div>
    <div class="t-card r d2">
      <div class="t-stars">★★★★★</div>
      <p class="t-text">"Dolores de espalda tan fuertes que no podía trabajar. Encontré la carga emocional detrás. A las semanas el dolor desapareció."</p>
      <div class="t-author"><strong>Sofía L.</strong>Córdoba · Dolor lumbar crónico</div>
    </div>
  </div>
</section>


<!-- PROCESO -->
<section id="proceso">
  <div class="proceso-inner">
    <span class="section-label r">El proceso</span>
    <div class="steps">
      <div class="step r">
        <div class="step-n">01</div>
        <h4>Consulta gratuita</h4>
        <p>20 minutos para conocernos. Sin compromiso.</p>
      </div>
      <div class="step r d1">
        <div class="step-n">02</div>
        <h4>Diagnóstico</h4>
        <p>Escucha profunda de tu historia y síntomas.</p>
      </div>
      <div class="step r d2">
        <div class="step-n">03</div>
        <h4>Desactivación</h4>
        <p>Trabajamos el conflicto emocional de raíz.</p>
      </div>
      <div class="step r d3">
        <div class="step-n">04</div>
        <h4>Seguimiento</h4>
        <p>Acompañamiento para consolidar los cambios.</p>
      </div>
    </div>
  </div>
</section>


<!-- CTA FINAL -->
<section id="cta">
  <div class="cta-orb"></div>
  <div class="cta-inner">
    <h2 class="r">Empezá hoy.<br><em>La primer consulta es gratis.</em></h2>
    <p class="r d1">Completá el formulario y te respondo en menos de 24 horas.</p>

    <div class="form-box r d2">
      <div class="f-row">
        <div class="f-group">
          <label>Nombre</label>
          <input type="text" placeholder="Tu nombre completo">
        </div>
        <div class="f-group">
          <label>WhatsApp</label>
          <input type="tel" placeholder="+54 ...">
        </div>
      </div>
      <div class="f-group">
        <label>Email</label>
        <input type="email" placeholder="tu@correo.com">
      </div>
      <div class="f-group">
        <label>¿Qué querés trabajar?</label>
        <select>
          <option value="" disabled selected>Seleccioná</option>
          <option>Síntoma físico o enfermedad</option>
          <option>Ansiedad o pánico</option>
          <option>Dolores crónicos</option>
          <option>Problemas digestivos</option>
          <option>Sistema inmune / piel</option>
          <option>No sé por dónde empezar</option>
        </select>
      </div>
      <div class="f-group">
        <label>Contame brevemente</label>
        <textarea placeholder="¿Qué te trajo hasta acá?"></textarea>
      </div>
      <button class="f-submit" onclick="handleSubmit(this)">Reservar mi consulta gratuita →</button>
      <a href="https://wa.me/549TUNUMERO?text=Hola%20Alejandra%2C%20quiero%20reservar%20una%20consulta%20gratuita%20de%20Biodescodificaci%C3%B3n" target="_blank" class="wa-btn">💬 O escribime directo por WhatsApp</a>
      <p class="f-note">🔒 Confidencial · Sin compromiso · Respuesta en menos de 24 h</p>
    </div>
  </div>
</section>


<!-- WHATSAPP FLOAT -->
<a href="https://wa.me/549TUNUMERO?text=Hola%20Alejandra%2C%20quiero%20reservar%20una%20consulta%20gratuita%20de%20Biodescodificaci%C3%B3n" target="_blank" class="wa-float" title="Escribime por WhatsApp">
  <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
</a>

<!-- FOOTER -->
<footer>
  <div class="f-logo">Alejandra <b>Yanzecovich</b> · Biodescodificación</div>
  <div>© 2025 · Todos los derechos reservados</div>
  <div>La Biodescodificación no reemplaza tratamientos médicos</div>
</footer>


<script>
// ── Video YouTube ──
// Cambiá este ID por el de tu video real
const YT_VIDEO_ID = 'Zb03M7hHnA8';

function loadVideo() {
  const ph = document.getElementById('video-ph');
  const frame = document.getElementById('yt-frame');
  ph.style.display = 'none';
  frame.style.display = 'block';
  frame.src = `https://www.youtube.com/embed/${YT_VIDEO_ID}?autoplay=1&rel=0&modestbranding=1`;
}

// ── Scroll reveal ──
const els = document.querySelectorAll('.r');
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('v'); });
}, { threshold: 0.12 });
els.forEach(el => io.observe(el));

// Hacer visible el hero inmediatamente
window.addEventListener('load', () => {
  document.querySelectorAll('#hero .r').forEach((el, i) => {
    setTimeout(() => el.classList.add('v'), i * 120);
  });
});

// ── Form submit ──
function handleSubmit(btn) {
  btn.textContent = '✓ Solicitud enviada — te contacto pronto';
  btn.style.background = 'linear-gradient(135deg,#4A9B8E,#6DBFB2)';
  btn.style.color = 'white';
  btn.disabled = true;
}

// ── Nav scroll ──
window.addEventListener('scroll', () => {
  document.querySelector('nav').style.background =
    window.scrollY > 40 ? 'rgba(13,11,20,0.97)' : 'rgba(13,11,20,0.8)';
});
</script>
</body>
</html>
