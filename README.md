<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#0648bd" />
  <title>Prism Academy | Learn, Grow, Achieve</title>
  <style>
    * { box-sizing: border-box; }
    html, body { margin: 0; min-height: 100%; scroll-padding-top: 110px; }
    body { font-family: Arial, Helvetica, sans-serif; color: #071f60; }
    .hero {
      position: relative;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
      min-height: 100dvh;
      padding-top: clamp(92px, 13.5svh, 145px);
      row-gap: clamp(24px, 4svh, 56px);
      overflow: clip;
      isolation: isolate;
      background: #eaf3ff url('https://res.cloudinary.com/fmwapqrc/image/upload/v1797413349/Corporate_Presenter_with_Blue_Waves.png') center center / cover no-repeat;
    }
    .topbar {
      position: fixed;
      z-index: 50;
      inset: 0 0 auto;
      width: 100%;
      padding-inline: max(24px, calc((100% - 1510px) / 2));
      height: 100px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 35px;
      background: transparent;
      transition: height .25s ease, background-color .25s ease, box-shadow .25s ease, backdrop-filter .25s ease;
    }
    .topbar.is-scrolled { background: rgba(255,255,255,.97); box-shadow: 0 6px 24px rgba(4, 35, 91, .1); backdrop-filter: blur(12px); }
    .brand { display: block; width: clamp(132px, 12vw, 190px); flex: 0 0 clamp(132px, 12vw, 190px); line-height: 0; }
    .brand img { width: 100%; height: 82px; object-fit: contain; object-position: left center; }
    nav { display: flex; align-items: center; gap: clamp(20px, 2.15vw, 39px); }
    nav a { position: relative; color: #07194f; text-decoration: none; font-size: 18px; font-weight: 600; white-space: nowrap; }
    nav a.active { color: #064cda; }
    nav a.active::after { content: ''; position: absolute; left: 0; right: 0; bottom: -14px; height: 3px; border-radius: 3px; background: #1459ef; }
    nav a .chevron { display: inline-block; margin: 0 0 3px 7px; width: 8px; height: 8px; border-right: 2px solid; border-bottom: 2px solid; transform: rotate(45deg); }
    .login { min-width: 130px; height: 52px; border-radius: 30px; background: #064bc9; color: white; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 16px; font-size: 18px; font-weight: 700; }
    .login span { font-size: 25px; font-weight: 400; line-height: 1; }
    .mobile-menu { display: none; }
    .copy { position: relative; z-index: 1; width: min(1510px, calc(100% - 9.5%)); margin: clamp(0px, 3.7svh, 40px) auto 0; }
    .copy-inner { width: min(790px, 54%); }
    .eyebrow { display: inline-flex; align-items: center; gap: 12px; padding: 7px 16px 7px 10px; border-radius: 24px; background: rgba(205,224,255,.84); font-size: 21px; font-weight: 700; margin-bottom: 14px; }
    .play { width: 33px; height: 33px; border-radius: 50%; display: grid; place-items: center; color: white; background: #0960e9; font-size: 16px; padding-left: 2px; }
    h1 { margin: 0; font-size: clamp(62px, 5.7vw, 94px); line-height: .99; letter-spacing: -4px; font-weight: 800; color: #09245f; }
    h1 .blue { color: #0754d8; }
    h1 .gold { color: #e69a00; }
    .subtitle { margin: 18px 0 0; font-size: clamp(27px, 2.45vw, 40px); line-height: 1.26; letter-spacing: -.8px; font-weight: 700; }
    .underline { display: block; width: 125px; height: 4px; margin-top: 7px; background: #efa600; }
    .proof { margin: 23px 0 31px; font-size: clamp(17px, 1.45vw, 24px); font-weight: 600; letter-spacing: -.4px; white-space: nowrap; }
    .proof b { padding: 0 10px; color: #1552be; font-weight: 400; }
    .actions { display: flex; gap: 19px; align-items: center; }
    .button { min-height: 64px; padding: 0 31px; border-radius: 40px; display: inline-flex; align-items: center; justify-content: center; gap: 15px; text-decoration: none; font-size: 20px; font-weight: 700; white-space: nowrap; }
    .button.primary { background: #064bc4; color: #fff; min-width: 338px; }
    .button.secondary { color: #09245f; border: 1.5px solid #0755e8; min-width: 220px; background: rgba(255,255,255,.35); }
    .button .triangle { font-size: 23px; }
    .button .arrow { font-size: 25px; font-weight: 400; }
    .metrics {
      position: absolute;
      z-index: 2;
      position: relative;
      left: auto; right: auto; bottom: auto;
      width: min(1510px, calc(100% - 11.4%));
      margin: auto auto clamp(28px, 5svh, 64px);
      min-height: 102px;
      display: grid;
      grid-template-columns: 1.15fr 1fr 1fr 1.25fr;
      align-items: center;
      padding: 15px 28px;
      border-radius: 40px;
      background: rgba(255,255,255,.93);
      box-shadow: 0 8px 30px rgba(28,74,149,.08);
    }
    .metric { min-height: 53px; display: flex; align-items: center; justify-content: center; gap: 19px; padding: 0 20px; color: #0747b9; }
    .metric + .metric { border-left: 1px solid #1355d7; }
    .metric-icon { flex: 0 0 auto; font-size: 40px; font-weight: 800; line-height: 1; }
    .metric strong { display: block; color: #08296f; font-size: 27px; line-height: 1.1; white-space: nowrap; }
    .metric small { display: block; color: #08296f; font-size: 16px; line-height: 1.3; white-space: nowrap; }
    .metric:last-child strong { font-size: 21px; }
    .metric:last-child small { font-size: 19px; font-weight: 700; }
    @media (max-height: 850px) and (min-width: 721px) {
      .topbar { height: 100px; }
      .hero { padding-top: clamp(82px, 12svh, 104px); }
      .brand img { height: 82px; }
      .copy { margin-top: 0; }
      .eyebrow { margin-bottom: 9px; font-size: clamp(16px, 1.5vw, 20px); }
      h1 { font-size: clamp(54px, 5vw, 76px); }
      .subtitle { margin-top: 12px; font-size: clamp(24px, 2.15vw, 34px); }
      .proof { margin: 15px 0 19px; font-size: clamp(15px, 1.25vw, 20px); }
      .button { min-height: 54px; font-size: 17px; }
      .button.primary { min-width: 300px; }
      .button.secondary { min-width: 190px; }
      .metrics { min-height: 84px; margin-top: auto; margin-bottom: 26px; }
      .metric-icon { font-size: 34px; }
      .metric strong { font-size: 23px; }
      .metric small { font-size: 14px; }
      .metric:last-child strong { font-size: 18px; }
      .metric:last-child small { font-size: 16px; }
    }
    @media (max-width: 1100px) {
      .hero { min-height: 100dvh; background-position: 58% center; }
      .topbar { width: 100%; padding-inline: 3.5%; gap: 20px; }
      nav { gap: 15px; }
      nav a { font-size: 14px; }
      .login { min-width: 100px; height: 45px; font-size: 15px; }
      .copy { width: calc(100% - 9%); margin-top: clamp(8px, 2svh, 24px); }
      .copy-inner { width: 58%; }
      .metrics { width: 92%; margin-top: auto; margin-bottom: 24px; padding: 12px 9px; }
      .metric { gap: 10px; padding: 0 10px; }
      .metric-icon { font-size: 31px; }
      .metric strong { font-size: 20px; }
      .metric small { font-size: 13px; }
      .metric:last-child strong { font-size: 16px; }
      .metric:last-child small { font-size: 14px; }
    }
    @media (max-width: 850px) and (min-width: 721px) {
      nav { display: none; }
      .topbar > .login { display: none; }
      .mobile-menu { display: block; position: relative; margin-left: auto; }
      .mobile-menu > summary { width: 44px; height: 42px; display: grid; place-content: center; gap: 5px; list-style: none; cursor: pointer; border-radius: 12px; background: #064bc9; }
      .mobile-menu > summary::-webkit-details-marker { display: none; }
      .mobile-menu > summary span { display: block; width: 21px; height: 2px; border-radius: 2px; background: white; }
      .mobile-menu nav { display: flex; position: absolute; z-index: 5; top: 51px; right: 0; width: min(280px, calc(100vw - 28px)); padding: 13px; flex-direction: column; align-items: stretch; gap: 0; border: 1px solid rgba(8,41,111,.12); border-radius: 16px; background: rgba(255,255,255,.98); box-shadow: 0 12px 32px rgba(4,35,91,.2); }
      .mobile-menu nav a { padding: 12px 10px; font-size: 16px; border-bottom: 1px solid rgba(8,41,111,.09); }
      .mobile-menu nav a.active::after { display: none; }
      .mobile-menu nav .login { display: flex; width: 100%; margin-top: 11px; border: 0; color: white; justify-content: center; }
      .topbar { justify-content: space-between; }
      .copy-inner { width: min(610px, 76%); }
      .metrics { grid-template-columns: 1fr 1fr; }
      .metric:nth-child(3) { border-left: 0; border-top: 1px solid #1355d7; }
      .metric:nth-child(4) { border-top: 1px solid #1355d7; }
    }
    @media (max-width: 720px) {
      .hero { min-height: 100dvh; background-size: cover; background-position: 68% center; background-color: #f4f8ff; }
      .topbar { width: 100%; padding-inline: 16px; height: 90px; gap: 8px; }
      .topbar.is-scrolled { height: 90px; }
      .topbar.is-scrolled .brand img { height: 75px; }
      .hero { padding-top: 90px; }
      .brand { width: 190px; flex-basis: 190px; }
      .brand img { height: 75px; }
      nav { display: none; }
      .topbar > .login { display: none; }
      .mobile-menu { display: block; position: relative; margin-left: auto; }
      .mobile-menu > summary { width: 44px; height: 42px; display: grid; place-content: center; gap: 5px; list-style: none; cursor: pointer; border-radius: 12px; background: #064bc9; }
      .mobile-menu > summary::-webkit-details-marker { display: none; }
      .mobile-menu > summary span { display: block; width: 21px; height: 2px; border-radius: 2px; background: white; }
      .mobile-menu nav { display: flex; position: absolute; z-index: 5; top: 51px; right: 0; width: min(280px, calc(100vw - 28px)); padding: 13px; flex-direction: column; align-items: stretch; gap: 0; border: 1px solid rgba(8,41,111,.12); border-radius: 16px; background: rgba(255,255,255,.98); box-shadow: 0 12px 32px rgba(4,35,91,.2); }
      .mobile-menu nav a { padding: 12px 10px; font-size: 16px; border-bottom: 1px solid rgba(8,41,111,.09); }
      .mobile-menu nav a.active::after { display: none; }
      .mobile-menu nav .login { display: flex; width: 100%; margin-top: 11px; border: 0; color: white; justify-content: center; }
      .copy { width: calc(100% - 38px); margin: 24px auto 0; }
      .copy-inner { width: 100%; }
      .eyebrow { font-size: 15px; padding: 5px 11px 5px 7px; margin-bottom: 11px; }
      .play { width: 26px; height: 26px; font-size: 13px; }
      h1 { font-size: clamp(48px, 11vw, 70px); letter-spacing: -2.7px; }
      .subtitle { margin-top: 11px; font-size: clamp(22px, 6vw, 30px); }
      .proof { margin: 14px 0 19px; font-size: 13px; white-space: normal; }
      .proof b { padding: 0 4px; }
      .actions { gap: 9px; flex-wrap: wrap; }
      .button { min-height: 49px; padding: 0 16px; gap: 8px; font-size: 14px; }
      .button.primary { min-width: 215px; }
      .button.secondary { min-width: 137px; }
      .metrics { width: calc(100% - 28px); margin: auto auto 18px; grid-template-columns: 1fr 1fr; border-radius: 24px; padding: 9px; }
      .metric { min-height: 62px; justify-content: flex-start; gap: 8px; padding: 7px 10px; }
      .metric:nth-child(3) { border-left: 0; border-top: 1px solid #1355d7; }
      .metric:nth-child(4) { border-top: 1px solid #1355d7; }
      .metric-icon { font-size: 27px; }
      .metric strong { font-size: 16px; }
      .metric small { font-size: 11px; }
      .metric:last-child strong { font-size: 13px; }
      .metric:last-child small { font-size: 12px; }
    }
    @media (max-width: 390px) {
      .brand { width: 155px; flex-basis: 155px; }
      .topbar { width: 100%; padding-inline: 12px; }
      .mobile-menu > summary { width: 40px; height: 39px; }
      .copy { width: calc(100% - 28px); }
      h1 { font-size: clamp(42px, 11vw, 48px); letter-spacing: -2px; }
      .button.primary { min-width: 0; }
      .button.secondary { min-width: 0; }
      .metric { padding: 6px 5px; }
      .metric-icon { font-size: 23px; }
      .metric strong { font-size: 14px; }
      .metric small { font-size: 10px; }
    }
    .social-rail {
      position: fixed;
      z-index: 20;
      left: 0;
      top: 50%;
      display: flex;
      flex-direction: column;
      transform: translateY(-50%);
      overflow: hidden;
      border-radius: 0 8px 8px 0;
      box-shadow: 0 4px 14px rgba(0, 21, 73, .2);
      cursor: grab;
      touch-action: none;
      user-select: none;
    }
    .social-rail.is-dragging { cursor: grabbing; box-shadow: 0 8px 22px rgba(0, 21, 73, .3); }
    .social-rail a { width: 42px; height: 42px; display: grid; place-items: center; color: #fff; text-decoration: none; }
    .social-rail a svg { width: 21px; height: 21px; fill: currentColor; }
    .social-rail .facebook { background: #1877f2; }
    .social-rail .instagram { background: #d93d74; }
    .social-rail .linkedin { background: #0a66c2; }
    .social-rail .whatsapp { background: #25a95b; }
    .chat-launcher {
      position: fixed;
      z-index: 21;
      right: max(20px, env(safe-area-inset-right));
      bottom: max(20px, env(safe-area-inset-bottom));
      width: 62px;
      height: 62px;
      display: grid;
      place-items: center;
      border: 0;
      border-radius: 50%;
      color: white;
      background: #0755d9;
      box-shadow: 0 6px 20px rgba(0, 36, 112, .3);
      cursor: pointer;
    }
    .chat-launcher svg { width: 29px; height: 29px; fill: currentColor; }
    .chat-panel {
      position: fixed;
      z-index: 22;
      right: max(20px, env(safe-area-inset-right));
      bottom: calc(max(20px, env(safe-area-inset-bottom)) + 76px);
      width: min(350px, calc(100vw - 32px));
      padding: 18px;
      border: 1px solid #d7e3f8;
      border-radius: 18px;
      background: #fff;
      box-shadow: 0 12px 38px rgba(0, 32, 98, .22);
      color: #09245f;
    }
    .chat-panel[hidden] { display: none; }
    .chat-panel header { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 12px; }
    .chat-panel h2 { margin: 0; font-size: 18px; }
    .chat-close { border: 0; background: transparent; color: #09245f; font-size: 24px; cursor: pointer; }
    .chat-panel p { margin: 0 0 14px; font-size: 14px; line-height: 1.5; }
    .chat-form { display: flex; gap: 8px; }
    .chat-form input { flex: 1; min-width: 0; height: 42px; padding: 0 11px; border: 1px solid #b9c9e6; border-radius: 10px; font: inherit; }
    .chat-form button { border: 0; border-radius: 10px; padding: 0 14px; color: #fff; background: #0755d9; font: inherit; font-weight: 700; cursor: pointer; }
    .chat-note { display: block; margin-top: 10px; color: #526582; font-size: 11px; line-height: 1.4; }
    a, button, summary { -webkit-tap-highlight-color: transparent; }
    nav a, .button, .login, .social-rail a, .chat-launcher, .chat-close, .chat-form button, .mobile-menu > summary {
      transition: color .2s ease, background-color .2s ease, border-color .2s ease, box-shadow .2s ease, transform .2s ease;
    }
    nav a:hover { color: #0755d9; }
    .button:hover, .login:hover, .chat-form button:hover { transform: translateY(-3px); box-shadow: 0 8px 18px rgba(0, 50, 145, .22); }
    .button.primary:hover, .login:hover, .chat-form button:hover, .chat-launcher:hover { background-color: #003ba9; }
    .button.secondary:hover { color: #0755d9; background-color: #fff; }
    .social-rail a:hover { transform: translateX(5px); filter: brightness(1.1); }
    .chat-launcher:hover { transform: translateY(-4px) scale(1.04); box-shadow: 0 10px 24px rgba(0, 36, 112, .35); }
    .chat-close:hover { color: #0755d9; transform: rotate(90deg); }
    .mobile-menu > summary:hover { background-color: #003ba9; }
    a:focus-visible, button:focus-visible, summary:focus-visible, .chat-form input:focus-visible { outline: 3px solid #f0a600; outline-offset: 3px; }
    .chat-panel:not([hidden]) { animation: chat-in .2s ease-out both; }
    @keyframes chat-in { from { opacity: 0; transform: translateY(10px) scale(.98); } to { opacity: 1; transform: translateY(0) scale(1); } }
    @media (max-width: 480px) {
      .social-rail a { width: 36px; height: 38px; }
      .social-rail a svg { width: 18px; height: 18px; }
      .chat-launcher { width: 56px; height: 56px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }
    html { scroll-behavior: smooth; }
    .about {
      padding: clamp(64px, 9vw, 120px) max(6%, calc((100% - 1420px) / 2));
      color: #09245f;
      background: linear-gradient(180deg, #f5f9ff 0%, #fff 100%);
      scroll-margin-top: 110px;
    }
    .about-grid { max-width: 1420px; margin: 0 auto; display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(280px, .8fr); gap: clamp(36px, 7vw, 100px); align-items: center; }
    .about-kicker { margin: 0 0 14px; color: #0755d9; font-size: 14px; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; }
    .about h2 { max-width: 800px; margin: 0; font-size: clamp(34px, 4.3vw, 56px); line-height: 1.08; letter-spacing: -1.6px; }
    .about-copy { max-width: 760px; margin: 18px 0 0; color: #425578; font-size: clamp(15px, 1.25vw, 18px); line-height: 1.72; }
    .about-mission { margin-top: 25px; padding: 20px 22px; border-left: 4px solid #efa600; border-radius: 0 14px 14px 0; background: #edf4ff; color: #425578; line-height: 1.65; }
    .about-mission strong { display: block; margin-bottom: 5px; color: #0755d9; }
    .about-values { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 34px; }
    .about-value { padding: 18px 16px; border: 1px solid #e0eafa; border-radius: 16px; background: #fff; box-shadow: 0 8px 24px rgba(7, 51, 130, .05); }
    .about-value strong { display: block; color: #0755d9; font-size: 17px; }
    .about-value span { display: block; margin-top: 7px; color: #526582; font-size: 13px; line-height: 1.45; }
    .about-highlight { position: relative; min-height: 350px; padding: clamp(28px, 4vw, 48px); display: flex; flex-direction: column; justify-content: space-between; overflow: hidden; border-radius: 28px; color: #fff; background: linear-gradient(145deg, #0d65e9 0%, #07327e 100%); box-shadow: 0 24px 55px rgba(4, 54, 143, .2); }
    .about-highlight::after { content: ''; position: absolute; width: 280px; height: 280px; right: -90px; top: -90px; border: 1px solid rgba(255,255,255,.28); border-radius: 50%; box-shadow: 0 0 0 28px rgba(255,255,255,.06), 0 0 0 58px rgba(255,255,255,.04); }
    .about-highlight img { position: relative; z-index: 1; width: min(190px, 52%); height: 108px; object-fit: contain; object-position: left center; padding: 8px 12px; border-radius: 14px; background: #fff; }
    .about-highlight p { position: relative; z-index: 1; max-width: 330px; margin: 35px 0 0; font-size: clamp(22px, 2.5vw, 32px); line-height: 1.25; font-weight: 700; }
    .about-highlight strong { position: relative; z-index: 1; display: block; margin-top: 14px; color: #ffcb45; font-size: 16px; }
    @media (max-width: 760px) {
      .about { padding: 58px 20px 68px; }
      .about-grid { grid-template-columns: 1fr; gap: 28px; }
      .about h2 { letter-spacing: -1.2px; }
      .about-values { grid-template-columns: 1fr; gap: 10px; margin-top: 24px; }
      .about-value { padding: 15px; }
      .about-highlight { min-height: 280px; }
    }
    .programs-section {
      position: relative;
      overflow: hidden;
      padding: clamp(64px, 8vw, 108px) max(6%, calc((100% - 1420px) / 2));
      color: #09245f;
      background: radial-gradient(ellipse at 50% 0%, #fff 0%, #f5f9ff 54%, #eaf3ff 100%);
      scroll-margin-top: 104px;
    }
    .programs-inner { max-width: 1420px; margin: 0 auto; }
    .program-heading { margin-top: clamp(64px, 8vw, 104px); text-align: center; scroll-margin-top: 104px; }
    .program-heading .about-kicker { display: flex; align-items: center; justify-content: center; gap: 16px; margin-bottom: 12px; letter-spacing: 0; text-transform: none; }
    .program-heading .about-kicker::before, .program-heading .about-kicker::after { content: ''; width: min(18vw, 220px); height: 1px; background: #8caee9; }
    .program-tag { padding: 8px 24px; border-radius: 99px; background: #dceaff; }
    .program-heading h2 { margin: 0; font-size: clamp(38px, 5vw, 66px); line-height: 1.08; letter-spacing: -2px; }
    .program-heading h2 em { color: #e69a00; font-style: normal; }
    .program-intro { max-width: 700px; margin: 12px auto 0; color: #405577; font-size: clamp(16px, 1.45vw, 20px); line-height: 1.5; }
    .program-cards { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 20px; margin-top: 36px; }
    .program-card { min-height: 242px; padding: 22px 18px 18px; display: flex; flex-direction: column; align-items: center; text-align: center; border: 1px solid #e4ecfa; border-bottom: 5px solid #0c6bd9; border-radius: 22px; background: rgba(255,255,255,.94); box-shadow: 0 12px 28px rgba(8, 53, 130, .1); transition: transform .22s ease, box-shadow .22s ease; }
    .program-card:nth-child(even) { border-bottom-color: #edae12; }
    .program-card:hover { transform: translateY(-6px); box-shadow: 0 18px 35px rgba(8, 53, 130, .16); }
    .program-icon { width: 64px; height: 64px; display: grid; place-items: center; margin-bottom: 8px; border-radius: 50%; color: #0747b9; background: #dff3ff; font-size: 30px; }
    .program-card:nth-child(even) .program-icon { background: #fff3c6; }
    .program-card h3 { margin: 0; font-size: clamp(17px, 1.45vw, 21px); }
    .program-card p { flex: 1; max-width: 240px; margin: 9px auto 14px; color: #405577; font-size: 15px; line-height: 1.45; }
    .program-link { display: inline-flex; align-items: center; gap: 9px; color: #073b9c; text-decoration: none; font-size: 14px; font-weight: 800; }
    .program-link span { width: 24px; height: 24px; display: grid; place-items: center; border-radius: 50%; color: #fff; background: #0755c9; font-size: 18px; line-height: 1; transition: transform .2s ease; }
    .program-link:hover span { transform: translateX(4px); }
    .all-programs { display: flex; width: fit-content; min-height: 48px; margin: 24px auto 0; padding: 0 25px; align-items: center; gap: 12px; border-radius: 99px; color: #fff; background: #073c9e; text-decoration: none; font-weight: 700; box-shadow: 0 8px 18px rgba(5, 53, 143, .18); }
    .all-programs:hover { transform: translateY(-3px); box-shadow: 0 12px 24px rgba(5, 53, 143, .26); }
    .why-choose { display: grid; grid-template-columns: minmax(260px, .8fr) minmax(0, 1.2fr); gap: clamp(28px, 5vw, 68px); align-items: center; }
    .why-copy .about-kicker { display: inline-block; padding: 8px 18px; border-radius: 99px; background: #dceaff; letter-spacing: 0; text-transform: none; }
    .why-copy h2 { margin: 8px 0 0; font-size: clamp(32px, 3.7vw, 48px); line-height: 1.12; letter-spacing: -1.2px; }
    .why-copy h2 em { color: #e69a00; font-style: normal; }
    .why-copy p { margin: 15px 0 0; color: #405577; font-size: 16px; line-height: 1.65; }
    .why-copy .why-mission { margin-top: 20px; color: #073b9c; font-size: 18px; font-weight: 800; }
    .why-carousel { position: relative; min-width: 0; }
    .why-carousel-frame { position: relative; overflow: hidden; aspect-ratio: 1.48; border: 1px solid #dce7f8; border-radius: 22px; background: #dceaff; box-shadow: 0 16px 36px rgba(7, 51, 130, .16); }
    .why-carousel-track { display: flex; width: 100%; height: 100%; transition: transform .6s cubic-bezier(.22,.7,.2,1); }
    .why-slide { position: relative; flex: 0 0 100%; width: 100%; height: 100%; margin: 0; }
    .why-slide img { display: block; width: 100%; height: 100%; object-fit: cover; }
    .why-slide figcaption { position: absolute; inset: auto 0 0; padding: 42px 20px 18px; color: #fff; font-size: 18px; font-weight: 700; background: linear-gradient(transparent, rgba(3, 25, 69, .8)); }
    .why-carousel-control { position: absolute; top: 50%; width: 42px; height: 42px; display: grid; place-items: center; transform: translateY(-50%); border: 1px solid rgba(255,255,255,.7); border-radius: 50%; color: #073b9c; background: rgba(255,255,255,.9); box-shadow: 0 3px 12px rgba(0,0,0,.12); font-size: 24px; cursor: pointer; }
    .why-carousel-control:hover { background: #fff; transform: translateY(-50%) scale(1.08); }
    .why-carousel-control.previous { left: 12px; }
    .why-carousel-control.next { right: 12px; }
    .why-carousel-dots { display: flex; justify-content: center; gap: 8px; margin-top: 13px; }
    .why-carousel-dots button { width: 9px; height: 9px; padding: 0; border: 0; border-radius: 50%; background: #b7c9e5; cursor: pointer; }
    .why-carousel-dots button[aria-current="true"] { width: 24px; border-radius: 9px; background: #0755d9; }
    .why-grid { display: grid; grid-column: 1 / -1; grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .why-item { min-height: 190px; padding: 18px 16px; display: flex; flex-direction: column; align-items: flex-start; justify-content: flex-start; text-align: left; border: 1px solid #d8e5f9; background: rgba(255,255,255,.68); }
    .why-item:nth-child(1) { border-radius: 16px 0 0 0; }
    .why-item:nth-child(3) { border-radius: 0 16px 0 0; }
    .why-item:nth-child(4) { border-radius: 0 0 0 16px; }
    .why-item:nth-child(6) { border-radius: 0 0 16px 0; }
    .why-icon { width: 48px; height: 48px; display: grid; place-items: center; margin-bottom: 7px; border-radius: 50%; color: #0755c9; background: #dff3ff; font-size: 23px; }
    .why-item:nth-child(even) .why-icon { background: #fff1bd; }
    .why-item strong { font-size: 15px; line-height: 1.35; }
    .why-item p { margin: 8px 0 0; color: #526582; font-size: 13px; line-height: 1.5; }
    .specialities-section { padding: clamp(66px, 8vw, 108px) max(6%, calc((100% - 1420px) / 2)); color: #09245f; background: #fff; scroll-margin-top: 104px; }
    .specialities-inner { max-width: 1420px; margin: 0 auto; }
    .specialities-heading { max-width: 820px; margin: 0 auto; text-align: center; }
    .specialities-heading h2 { margin: 0; font-size: clamp(36px, 4.8vw, 62px); line-height: 1.08; letter-spacing: -1.8px; }
    .specialities-heading > p:last-child { margin: 16px 0 0; color: #405577; font-size: clamp(16px, 1.45vw, 19px); line-height: 1.65; }
    .specialities-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px; margin-top: 38px; }
    .speciality-card { position: relative; display: block; min-height: 285px; padding: 0; overflow: hidden; border: 1px solid #e1eafa; border-radius: 18px; color: inherit; text-decoration: none; background: linear-gradient(145deg, #fff, #f7faff); box-shadow: 0 10px 25px rgba(7, 51, 130, .07); transition: transform .22s ease, box-shadow .22s ease; }
    .speciality-card:hover { transform: translateY(-5px); box-shadow: 0 16px 32px rgba(7, 51, 130, .13); }
    .speciality-card > img { display: block; width: 100%; height: 138px; object-fit: cover; }
    .speciality-number { position: absolute; top: 12px; left: 12px; width: 38px; height: 38px; display: grid; place-items: center; margin: 0; border: 1px solid rgba(255,255,255,.8); border-radius: 12px; color: #0755d9; background: rgba(255,255,255,.94); font-size: 16px; font-weight: 800; box-shadow: 0 3px 12px rgba(0,0,0,.14); }
    .speciality-card:nth-child(even) .speciality-number { color: #9c6800; background: #fff1c7; }
    .speciality-card-copy { padding: 16px 20px 20px; }
    .speciality-card h3 { margin: 0; font-size: 18px; line-height: 1.3; }
    .speciality-card p { margin: 9px 0 0; color: #526582; font-size: 14px; line-height: 1.55; }
    .speciality-card:focus-visible { outline: 3px solid #f0a600; outline-offset: 3px; }
    .detail-mode .hero, .detail-mode .about, .detail-mode .programs-section, .detail-mode .specialities-section { display: none; }
    .speciality-detail { min-height: 100vh; padding: 128px max(6%, calc((100% - 1240px) / 2)) 80px; color: #09245f; background: #f5f9ff; }
    .speciality-detail[hidden] { display: none; }
    .detail-inner { max-width: 1240px; margin: 0 auto; }
    .detail-back { display: inline-flex; align-items: center; gap: 9px; margin-bottom: 26px; color: #0755d9; text-decoration: none; font-weight: 700; }
    .detail-back:hover { color: #003ba9; }
    .detail-hero { display: grid; grid-template-columns: minmax(0, .9fr) minmax(0, 1.1fr); gap: clamp(28px, 5vw, 64px); align-items: center; }
    .detail-hero > img { width: 100%; aspect-ratio: 1.3; object-fit: cover; border-radius: 24px; box-shadow: 0 18px 40px rgba(7, 51, 130, .16); }
    .detail-number { margin: 0 0 12px; color: #0755d9; font-size: 14px; font-weight: 800; letter-spacing: .13em; text-transform: uppercase; }
    .detail-hero h1 { color: #09245f; font-size: clamp(38px, 5vw, 64px); letter-spacing: -2px; }
    .detail-lead { margin: 18px 0 0; color: #425578; font-size: clamp(17px, 1.6vw, 21px); line-height: 1.7; }
    .detail-topics { margin-top: 64px; padding: clamp(24px, 4vw, 44px); border: 1px solid #e1eafa; border-radius: 24px; background: #fff; }
    .detail-topics h2 { margin: 0; font-size: clamp(26px, 3vw, 38px); }
    .detail-topics > p { max-width: 850px; margin: 14px 0 0; color: #526582; line-height: 1.7; }
    .detail-topic-list { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; margin-top: 26px; }
    .detail-topic-list li { list-style: none; padding: 16px; border-radius: 14px; color: #25436f; background: #f1f6ff; line-height: 1.5; }
    .detail-topic-list li::before { content: '✓'; display: inline-grid; width: 23px; height: 23px; place-items: center; margin-right: 8px; border-radius: 50%; color: #0755d9; background: #dceaff; font-weight: 800; }
    .testimonials { padding: clamp(62px, 8vw, 100px) max(6%, calc((100% - 1240px) / 2)); color: #14284c; background: #f5f7fb; }
    .testimonials-inner { max-width: 1240px; margin: 0 auto; }
    .testimonials h2 { margin: 0 0 34px; text-align: center; font-family: Georgia, serif; font-size: clamp(30px, 4vw, 44px); font-weight: 500; }
    .testimonial-grid { display: grid; grid-auto-columns: calc((100% - 20px) / 2); grid-auto-flow: column; gap: 20px; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; }
    .testimonial-grid::-webkit-scrollbar { display: none; }
    .testimonial-card { scroll-snap-align: start; }
    .testimonial-controls { display: flex; justify-content: center; align-items: center; gap: 14px; margin-top: 24px; }
    .testimonial-controls button { width: 42px; height: 42px; border: 1px solid #d8e1f0; border-radius: 50%; color: #0755c9; background: #fff; font-size: 22px; cursor: pointer; }
    .testimonial-controls button:hover { color: #fff; background: #0755c9; }
    .testimonial-position { min-width: 56px; color: #60718d; text-align: center; font-size: 14px; }
    .testimonial-card { position: relative; padding: clamp(22px, 3vw, 34px); overflow: hidden; border: 1px solid #edf0f6; border-radius: 16px; background: #fff; box-shadow: 0 12px 32px rgba(15, 36, 71, .08); }
    .testimonial-card::before { content: '“'; position: absolute; right: 24px; bottom: -38px; color: #e5edff; font-family: Georgia, serif; font-size: 150px; line-height: 1; pointer-events: none; }
    .testimonial-stars { color: #f5b421; font-size: 20px; letter-spacing: 3px; }
    .testimonial-card blockquote { position: relative; z-index: 1; min-height: 132px; margin: 14px 0 22px; color: #35435d; font-size: 16px; line-height: 1.7; }
    .testimonial-person { position: relative; z-index: 1; display: flex; align-items: center; gap: 12px; }
    .testimonial-avatar { width: 52px; height: 52px; display: grid; place-items: center; border-radius: 50%; color: #fff; background: #0755c9; font-weight: 800; }
    .testimonial-card:nth-child(even) .testimonial-avatar { background: #d28a14; }
    .testimonial-person strong, .testimonial-person small { display: block; }
    .testimonial-person small { margin-top: 3px; color: #7a879a; }
    .detail-mode .testimonials, .detail-mode .site-footer { display: none; }
    .site-footer { padding: 56px max(6%, calc((100% - 1240px) / 2)) 24px; color: #fff; background: linear-gradient(140deg, #071b3c, #03132d); }
    .footer-inner { max-width: 1240px; margin: 0 auto; }
    .footer-locations { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 32px; padding-bottom: 36px; border-bottom: 1px solid rgba(255,255,255,.2); }
    .footer-location { display: flex; gap: 16px; align-items: flex-start; }
    .footer-location-icon { width: 50px; height: 50px; flex: 0 0 auto; display: grid; place-items: center; border: 1px solid rgba(255,255,255,.8); border-radius: 50%; font-size: 24px; }
    .footer-location h3 { margin: 0 0 9px; color: #dce8ff; font-family: Georgia, serif; font-size: 20px; font-weight: 500; }
    .footer-location address { color: #f1f5fc; font-style: normal; font-size: 15px; line-height: 1.65; }
    .footer-main { display: grid; grid-template-columns: 1.3fr .7fr 1fr; gap: clamp(28px, 5vw, 70px); margin-top: 38px; padding: 30px; border: 1px solid rgba(255,255,255,.09); border-radius: 16px; background: rgba(255,255,255,.08); }
    .footer-main h3 { margin: 0 0 18px; font-family: Georgia, serif; font-size: 22px; font-weight: 500; }
    .footer-brand img { width: 150px; height: 75px; padding: 6px 10px; object-fit: contain; border-radius: 9px; background: #fff; }
    .footer-brand p { max-width: 360px; margin: 15px 0 0; color: #d5deee; font-size: 14px; line-height: 1.7; }
    .footer-links { display: grid; gap: 12px; }
    .footer-links a, .footer-contact a { color: #e6edfa; text-decoration: none; }
    .footer-links a:hover, .footer-contact a:hover { color: #ffcb45; }
    .footer-contact p { margin: 0 0 14px; color: #d5deee; font-size: 14px; line-height: 1.65; }
    .footer-contact strong { display: block; margin-bottom: 4px; color: #fff; }
    .footer-bottom { padding-top: 22px; color: #bac8de; text-align: center; font-size: 13px; }
    @media (max-width: 760px) {
      .speciality-detail { min-height: 100vh; padding: 105px 18px 56px; }
      .detail-hero { grid-template-columns: 1fr; gap: 24px; }
      .detail-hero > img { aspect-ratio: 1.5; }
      .detail-hero h1 { font-size: 42px; letter-spacing: -1px; }
      .detail-topics { margin-top: 38px; padding: 22px; }
      .detail-topic-list { grid-template-columns: 1fr; gap: 10px; }
      .testimonials { padding: 56px 18px; }
      .testimonial-grid { grid-auto-columns: 100%; }
      .testimonial-card blockquote { min-height: 0; }
      .site-footer { padding: 44px 18px 20px; }
      .footer-locations, .footer-main { grid-template-columns: 1fr; }
      .footer-main { gap: 28px; padding: 22px; }
    }
    @media (max-width: 900px) {
      .program-cards { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .specialities-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .why-choose { grid-template-columns: 1fr; gap: 28px; }
      .why-grid { grid-column: auto; }
    }
    @media (max-width: 520px) {
      .programs-section { padding: 58px 16px 68px; }
      .program-heading { margin-top: 62px; }
      .program-heading .about-kicker { gap: 8px; }
      .program-tag { padding: 7px 14px; }
      .program-heading h2 { font-size: 38px; letter-spacing: -1px; }
      .program-cards { grid-template-columns: 1fr; gap: 14px; margin-top: 25px; }
      .program-card { min-height: 220px; }
      .why-choose { margin-top: 0; padding-top: 0; border-top: 0; }
      .why-carousel-frame { aspect-ratio: 1.15; }
      .why-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .why-item:nth-child(n+3) { border-top: 1px solid #d8e5f9; }
      .why-item:not(:nth-child(3n+1)) { border-left: 0; }
      .why-item:nth-child(even) { border-left: 1px solid #d8e5f9; }
      .why-item { border-radius: 0 !important; }
      .why-item:nth-child(1) { border-radius: 16px 0 0 0 !important; }
      .why-item:nth-child(2) { border-radius: 0 16px 0 0 !important; }
      .why-item:nth-child(5) { border-radius: 0 0 0 16px !important; }
      .why-item:nth-child(6) { border-radius: 0 0 16px 0 !important; }
      .specialities-section { padding: 58px 16px 68px; }
      .specialities-grid { grid-template-columns: 1fr; gap: 12px; margin-top: 26px; }
      .speciality-card { min-height: 0; }
      .speciality-card > img { height: 170px; }
      .speciality-card-copy { padding: 16px 18px 19px; }
      .specialities-heading h2 { letter-spacing: -1px; }
    }
  </style>
</head>
<body>
  <header class="topbar" id="site-header">
      <a class="brand" href="#" aria-label="Prism Academy home"><img src="https://res.cloudinary.com/fmwapqrc/image/upload/v1797417348/WhatsApp_Image_2026-12-16_at_12.20.29_PM_1.png" alt="Prism Academy" /></a>
      <nav aria-label="Main navigation">
        <a class="active" href="#home">Home</a><a href="about.html">About Us</a><a href="#programs">Our Programs <i class="chevron"></i></a><a href="#">ICH</a><a href="#">Prism Funnels</a><a href="#">Resources <i class="chevron"></i></a><a href="#contact">Contact</a>
      </nav>
      <a class="login" href="#">Login <span>→</span></a>
      <details class="mobile-menu">
        <summary aria-label="Open navigation menu"><span></span><span></span><span></span></summary>
        <nav aria-label="Mobile navigation">
          <a class="active" href="#home">Home</a><a href="about.html">About Us</a><a href="#programs">Our Programs <i class="chevron"></i></a><a href="#">ICH</a><a href="#">Prism Funnels</a><a href="#">Resources <i class="chevron"></i></a><a href="#contact">Contact</a>
          <a class="login" href="#">Login <span>→</span></a>
        </nav>
      </details>
  </header>
  <main class="hero" id="home">
    <section class="copy" aria-labelledby="hero-title">
      <div class="copy-inner">
        <div class="eyebrow"><span class="play">▶</span> Learn · Grow · Achieve</div>
        <h1 id="hero-title">Welcome to<br><span class="blue">Prism</span> <span class="gold">Academy</span></h1>
        <p class="subtitle">Your One-Stop Platform for Learning,<br>Training &amp; Business Growth</p>
        <span class="underline"></span>
        <p class="proof">Expert-Led Sessions <b>|</b> Proven Strategies <b>|</b> Real-World Results</p>
        <div class="actions"><a class="button primary" href="#programs"><span class="triangle">▶</span> Explore Our Programs <span class="arrow">→</span></a><a class="button secondary" href="#home-about">Know More <span class="arrow">→</span></a></div>
      </div>
    </section>
    <section class="metrics" aria-label="Prism Academy results">
      <div class="metric"><span class="metric-icon">♟</span><span><strong>2,50,000+</strong><small>Professionals Mentored</small></span></div>
      <div class="metric"><span class="metric-icon">▶</span><span><strong>100+</strong><small>Training Sessions</small></span></div>
      <div class="metric"><span class="metric-icon">★</span><span><strong>24+ Years</strong><small>of Excellence</small></span></div>
      <div class="metric"><span class="metric-icon">↗</span><span><strong>Grow Your Skills</strong><small>Grow Your Business</small></span></div>
    </section>
  </main>
  <section class="about" id="home-about" aria-labelledby="about-title">
    <div class="about-grid">
      <div>
        <p class="about-kicker">About Prism Academy</p>
        <h2 id="about-title">Empowering Financial<br>Professionals. Building<br>Successful Futures.</h2>
        <p class="about-copy">Prism Academy is a professional learning and development platform dedicated to empowering financial professionals with the right knowledge, skills, strategies, and tools to grow their businesses.</p>
        <p class="about-copy">Founded with a vision to transform the financial services industry, Prism Academy brings together practical training, business strategies, digital marketing, technology, and expert mentorship under one platform.</p>
        <p class="about-copy">Led by <strong>Amit Kothari</strong>, a financial mentor with over 24 years of experience, Prism Academy focuses on helping insurance and financial professionals build confidence, attract ideal clients, strengthen relationships, and create sustainable business growth.</p>
        <p class="about-copy">From live training sessions and specialized programs to digital business solutions and marketing strategies, we provide everything professionals need to move forward in today's evolving financial landscape.</p>
        <div class="about-mission"><strong>Our Mission</strong>To empower every financial professional with the knowledge, confidence, and strategies needed to achieve lasting success.</div>
      </div>
      <aside class="about-highlight">
        <img src="https://res.cloudinary.com/fmwapqrc/image/upload/v1797417348/WhatsApp_Image_2026-12-16_at_12.20.29_PM_1.png" alt="Prism Academy logo" />
        <div><p>Learn. Grow. Transform. Succeed.</p><strong>Amit Kothari · 24+ years of experience</strong></div>
      </aside>
    </div>
  </section>
  <section class="programs-section" aria-label="Why Choose Prism Academy and programs">
    <div class="programs-inner">
      <div class="why-choose" id="why-choose">
        <div class="why-copy"><p class="about-kicker">Why Choose Prism Academy?</p><h2>More Than Learning. A Complete Pathway to Growth.</h2><p>At Prism Academy, we believe success comes from the right knowledge, practical strategies, expert guidance, and consistent action. We bring everything together to help financial professionals learn, grow, and achieve their business goals.</p><p class="why-mission">Your Growth Is Our Mission.</p><p>Join Prism Academy and take the next step towards building a stronger, smarter, and more successful future.</p></div>
        <div class="why-carousel" id="why-carousel" aria-label="Prism Academy learning photos">
          <div class="why-carousel-frame">
            <div class="why-carousel-track">
              <figure class="why-slide"><img src="https://images.unsplash.com/photo-1521737711867-e3b97375b655?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Professionals learning and collaborating together" loading="lazy" decoding="async"><figcaption>Learn with expert guidance</figcaption></figure>
              <figure class="why-slide"><img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Instructor leading a practical training session" loading="lazy" decoding="async"><figcaption>Build practical skills</figcaption></figure>
              <figure class="why-slide"><img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Business team sharing ideas around a table" loading="lazy" decoding="async"><figcaption>Grow together as a community</figcaption></figure>
            </div>
            <button class="why-carousel-control previous" type="button" aria-label="Previous image">‹</button>
            <button class="why-carousel-control next" type="button" aria-label="Next image">›</button>
          </div>
          <div class="why-carousel-dots" aria-label="Choose a carousel image">
            <button type="button" aria-label="Show image 1" aria-current="true"></button>
            <button type="button" aria-label="Show image 2" aria-current="false"></button>
            <button type="button" aria-label="Show image 3" aria-current="false"></button>
          </div>
        </div>
        <div class="why-grid" aria-label="Prism Academy benefits">
          <article class="why-item"><span class="why-icon" aria-hidden="true">★</span><strong>1. Expert Mentorship</strong><p>Learn from experienced industry mentors and gain practical insights that make a real difference.</p></article>
          <article class="why-item"><span class="why-icon" aria-hidden="true">✓</span><strong>2. Practical Training Programs</strong><p>Get actionable knowledge, proven strategies, and hands-on learning that you can apply directly to your business.</p></article>
          <article class="why-item"><span class="why-icon" aria-hidden="true">↗</span><strong>3. Complete Growth Ecosystem</strong><p>Access training, business development, digital marketing, automation, and technology solutions on one platform.</p></article>
          <article class="why-item"><span class="why-icon" aria-hidden="true">◎</span><strong>4. Industry-Focused Learning</strong><p>Stay updated with modern business strategies, customer engagement techniques, and evolving industry trends.</p></article>
          <article class="why-item"><span class="why-icon" aria-hidden="true">⚙</span><strong>5. Technology &amp; Innovation</strong><p>Leverage digital tools, automation, and smart solutions to simplify your work and improve productivity.</p></article>
          <article class="why-item"><span class="why-icon" aria-hidden="true">♟</span><strong>6. Community &amp; Continuous Support</strong><p>Become part of a learning community where professionals connect, share experiences, and grow together.</p></article>
        </div>
      </div>
      <header class="program-heading" id="programs">
        <p class="about-kicker"><span class="program-tag">Our Programs</span></p>
        <h2 id="programs-title">Learn <em>·</em> Grow <em>·</em> Achieve</h2>
        <p class="program-intro">Explore our expert-led programs designed to help you build skills, grow your career, and achieve your goals.</p>
      </header>
      <div class="program-cards">
        <article class="program-card"><span class="program-icon" aria-hidden="true">♟</span><h3>ICH Programs</h3><p>Complete learning solutions for financial professionals.</p><a class="program-link" href="#programs">Explore Now <span>→</span></a></article>
        <article class="program-card"><span class="program-icon" aria-hidden="true">▽</span><h3>Prism Funnels</h3><p>Smart funnels to grow your business online.</p><a class="program-link" href="#programs">Explore Now <span>→</span></a></article>
        <article class="program-card"><span class="program-icon" aria-hidden="true">🎓</span><h3>Training &amp; Workshops</h3><p>Practical sessions for real-world success.</p><a class="program-link" href="#programs">Explore Now <span>→</span></a></article>
        <article class="program-card"><span class="program-icon" aria-hidden="true">▷</span><h3>Resources</h3><p>Tools, guides and learning resources at your fingertips.</p><a class="program-link" href="#programs">Explore Now <span>→</span></a></article>
      </div>
      <a class="all-programs" href="#programs">View All Programs <span>→</span></a>
    </div>
  </section>
  <section class="specialities-section" id="specialities" aria-labelledby="specialities-title">
    <div class="specialities-inner">
      <header class="specialities-heading">
        <p class="about-kicker">Our Specialities</p>
        <h2 id="specialities-title">Everything You Need to Learn, Grow &amp; Succeed.</h2>
        <p>Prism Academy brings together expert mentorship, industry-focused training, business development strategies, and modern digital solutions to help financial professionals achieve sustainable growth.</p>
      </header>
      <div class="specialities-grid">
        <a class="speciality-card" href="#speciality/insurance-business-mastery" data-speciality="insurance-business-mastery"><img src="https://images.unsplash.com/photo-1560472354-b33ff0c44a43?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Financial professional discussing business with a client" loading="lazy" decoding="async"><span class="speciality-number">1</span><div class="speciality-card-copy"><h3>Insurance Business Mastery</h3><p>Learn practical strategies to build, manage, and grow a successful insurance business.</p></div></a>
        <a class="speciality-card" href="#speciality/digital-marketing-lead-generation" data-speciality="digital-marketing-lead-generation"><img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Digital marketing analytics displayed on a laptop" loading="lazy" decoding="async"><span class="speciality-number">2</span><div class="speciality-card-copy"><h3>Digital Marketing &amp; Lead Generation</h3><p>Discover how to attract the right audience, generate quality leads, and convert prospects into clients.</p></div></a>
        <a class="speciality-card" href="#speciality/business-growth-strategies" data-speciality="business-growth-strategies"><img src="https://images.unsplash.com/photo-1556761175-b413da4baf72?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Business team collaborating on a growth strategy" loading="lazy" decoding="async"><span class="speciality-number">3</span><div class="speciality-card-copy"><h3>Business Growth Strategies</h3><p>Develop effective systems to increase productivity, improve customer relationships, and scale your business.</p></div></a>
        <a class="speciality-card" href="#speciality/live-training-expert-mentorship" data-speciality="live-training-expert-mentorship"><img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Trainer leading a live professional learning session" loading="lazy" decoding="async"><span class="speciality-number">4</span><div class="speciality-card-copy"><h3>Live Training &amp; Expert Mentorship</h3><p>Gain valuable insights through interactive sessions, expert guidance, and practical learning experiences.</p></div></a>
        <a class="speciality-card" href="#speciality/automation-technology" data-speciality="automation-technology"><img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Modern technology components representing automation tools" loading="lazy" decoding="async"><span class="speciality-number">5</span><div class="speciality-card-copy"><h3>Automation &amp; Technology</h3><p>Use modern tools, CRM systems, and automation to simplify business operations and save time.</p></div></a>
        <a class="speciality-card" href="#speciality/personal-branding-client-trust" data-speciality="personal-branding-client-trust"><img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Professionals building relationships in a collaborative meeting" loading="lazy" decoding="async"><span class="speciality-number">6</span><div class="speciality-card-copy"><h3>Personal Branding &amp; Client Trust</h3><p>Build a strong professional identity, establish credibility, and create lasting relationships with clients.</p></div></a>
        <a class="speciality-card" href="#speciality/digital-business-solutions" data-speciality="digital-business-solutions"><img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Team working with connected digital business solutions" loading="lazy" decoding="async"><span class="speciality-number">7</span><div class="speciality-card-copy"><h3>Complete Digital Business Solutions</h3><p>Access digital platforms, funnels, marketing solutions, and business tools under one ecosystem.</p></div></a>
        <a class="speciality-card" href="#speciality/community-networking" data-speciality="community-networking"><img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&amp;fit=crop&amp;w=800&amp;q=82" alt="Community of people connecting and sharing together" loading="lazy" decoding="async"><span class="speciality-number">8</span><div class="speciality-card-copy"><h3>Community &amp; Networking</h3><p>Connect with like-minded professionals, share knowledge, and grow together.</p></div></a>
      </div>
    </div>
  </section>
  <section class="testimonials" aria-labelledby="testimonials-title">
    <div class="testimonials-inner">
      <h2 id="testimonials-title">Testimonials</h2>
      <div class="testimonial-grid" aria-label="Student testimonials">
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“I scored As in both Math and Physics thanks to the excellent faculty. Rishab Sir made me love Math and was always there to solve my doubts.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">JD</span><span><strong>Jiya Doshi</strong><small>Student</small></span></div>
            </article>
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“The teachers at the academy were approachable for even the smallest doubts and were excellent at encouraging and motivating me to do better.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">DM</span><span><strong>Dhruv Mane</strong><small>Student</small></span></div>
            </article>
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“The sessions gave me practical ideas I could use in my everyday conversations with clients. I left feeling more confident about my next steps.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">PL</span><span><strong>Prism Learner</strong><small>Academy participant</small></span></div>
            </article>
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“I appreciated how clearly each concept was explained. The learning felt relevant, focused, and easy to put into practice.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">PL</span><span><strong>Prism Learner</strong><small>Academy participant</small></span></div>
            </article>
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“A helpful learning experience with useful takeaways. I now have a clearer structure for building stronger client relationships.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">PL</span><span><strong>Prism Learner</strong><small>Academy participant</small></span></div>
            </article>
            <article class="testimonial-card">
              <div class="testimonial-stars" aria-label="5 out of 5 stars">★★★★★</div>
              <blockquote>“The training was engaging and full of practical guidance. I came away with fresh ideas to support my professional growth.”</blockquote>
              <div class="testimonial-person"><span class="testimonial-avatar" aria-hidden="true">PL</span><span><strong>Prism Learner</strong><small>Academy participant</small></span></div>
            </article>
      </div>
      <div class="testimonial-controls" aria-label="Testimonial navigation">
        <button type="button" class="testimonial-previous" aria-label="Previous testimonials">‹</button>
        <span class="testimonial-position" aria-live="polite">1–2 of 6</span>
        <button type="button" class="testimonial-next" aria-label="Next testimonials">›</button>
      </div>
    </div>
  </section>
  <footer class="site-footer" id="contact">
    <div class="footer-inner">
      <div class="footer-locations">
        <div class="footer-location"><span class="footer-location-icon" aria-hidden="true">⌖</span><div><h3>Andheri Branch</h3><address>6B, Abdullah Manzil, Second Floor, Azad Nagar, Next to Andher Sports Complex, J.P. Road, Andheri (W), Mumbai - 400058</address></div></div>
        <div class="footer-location"><span class="footer-location-icon" aria-hidden="true">⌖</span><div><h3>Vile Parle Branch</h3><address>1st Floor, Arihant Apartments (Ambuja Cements Buildings), Bajaj Road, Vile Parle West, Mumbai - 400056</address></div></div>
      </div>
      <div class="footer-main">
        <div class="footer-brand"><h3>Prism Academy</h3><img src="https://res.cloudinary.com/fmwapqrc/image/upload/v1797417348/WhatsApp_Image_2026-12-16_at_12.20.29_PM_1.png" alt="Prism Academy" /><p>Professional learning, practical training, and business growth for financial professionals.</p></div>
        <div><h3>Quick Links</h3><nav class="footer-links" aria-label="Footer navigation"><a href="#home">› &nbsp; Home</a><a href="#home-about">› &nbsp; About Prism Academy</a><a href="#programs">› &nbsp; Our Programs</a><a href="#specialities">› &nbsp; Our Specialities</a></nav></div>
        <div class="footer-contact"><h3>Get in touch</h3><p><strong>Call us</strong><a href="tel:+919819650048">+91-9819650048</a></p><p><strong>Email us</strong><a href="mailto:prismacademy1989@gmail.com">prismacademy1989@gmail.com</a></p></div>
      </div>
      <div class="footer-bottom">© 2026 Prism Academy. All rights reserved.</div>
    </div>
  </footer>
  <section class="speciality-detail" id="speciality-detail" aria-labelledby="detail-title" hidden>
    <div class="detail-inner">
      <a class="detail-back" href="#specialities">← All Specialities</a>
      <div class="detail-hero">
        <img id="detail-image" src="" alt="" />
        <div><p class="detail-number" id="detail-number"></p><h1 id="detail-title"></h1><p class="detail-lead" id="detail-lead"></p></div>
      </div>
      <section class="detail-topics" aria-labelledby="detail-topics-title">
        <h2 id="detail-topics-title">What this speciality covers</h2>
        <p id="detail-overview"></p>
        <ul class="detail-topic-list" id="detail-topic-list"></ul>
      </section>
      <a class="detail-back" href="#specialities">← Back to all specialities</a>
    </div>
  </section>
  <aside class="social-rail" id="social-rail" aria-label="Social media links. Drag to move all social buttons together; focus and use arrow keys to reposition." tabindex="0">
    <a class="facebook" href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" aria-label="Facebook"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.5 21v-8h2.7l.4-3.1h-3.1v-2c0-.9.3-1.6 1.6-1.6h1.7V3.5c-.3 0-1.3-.1-2.5-.1-2.5 0-4.2 1.5-4.2 4.3v2.2H7.3V13h2.8v8z"/></svg></a>
    <a class="instagram" href="https://www.instagram.com/" target="_blank" rel="noopener noreferrer" aria-label="Instagram"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7.2 2.5h9.6a4.7 4.7 0 0 1 4.7 4.7v9.6a4.7 4.7 0 0 1-4.7 4.7H7.2a4.7 4.7 0 0 1-4.7-4.7V7.2a4.7 4.7 0 0 1 4.7-4.7m0 2A2.7 2.7 0 0 0 4.5 7.2v9.6a2.7 2.7 0 0 0 2.7 2.7h9.6a2.7 2.7 0 0 0 2.7-2.7V7.2a2.7 2.7 0 0 0-2.7-2.7zm4.8 2.1a5.4 5.4 0 1 1 0 10.8 5.4 5.4 0 0 1 0-10.8m0 2a3.4 3.4 0 1 0 0 6.8 3.4 3.4 0 0 0 0-6.8m5.7-3.1a1.3 1.3 0 1 1 0 2.6 1.3 1.3 0 0 1 0-2.6"/></svg></a>
    <a class="linkedin" href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.2 3a2.2 2.2 0 1 1 0 4.4 2.2 2.2 0 0 1 0-4.4M3.3 9h3.8v12H3.3zm6.1 0H13v1.6h.1A4.1 4.1 0 0 1 16.8 8c4 0 4.7 2.6 4.7 6V21h-3.8v-6.2c0-1.5 0-3.4-2.1-3.4s-2.4 1.6-2.4 3.3V21H9.4z"/></svg></a>
    <a class="whatsapp" href="https://www.whatsapp.com/" target="_blank" rel="noopener noreferrer" aria-label="WhatsApp"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a9.7 9.7 0 0 0-8.3 14.8L2.4 22l5.4-1.4A9.8 9.8 0 1 0 12 2m0 17.8a8 8 0 0 1-4.1-1.1l-.3-.2-3.2.8.9-3.1-.2-.3A8 8 0 1 1 12 19.8m4.4-6c-.2-.1-1.4-.7-1.6-.8-.2-.1-.4-.1-.5.1-.2.2-.6.8-.8 1-.1.1-.3.2-.5.1-.2-.1-1-.4-1.9-1.2-.7-.6-1.2-1.4-1.3-1.6-.1-.2 0-.3.1-.5l.4-.4c.1-.1.2-.3.3-.4.1-.2 0-.3 0-.5l-.7-1.7c-.2-.5-.4-.4-.5-.4h-.5c-.2 0-.4.1-.6.3-.2.2-.8.8-.8 1.9s.8 2.2.9 2.3c.1.2 1.6 2.4 3.8 3.4.5.2.9.4 1.2.5.5.2 1 .2 1.3.1.4-.1 1.4-.6 1.6-1.1.2-.5.2-1 .1-1.1-.1-.1-.3-.2-.5-.3"/></svg></a>
  </aside>
  <button class="chat-launcher" id="chat-open" type="button" aria-label="Chat with our team" aria-expanded="false" aria-controls="chat-panel"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 3h16a2 2 0 0 1 2 2v11a2 2 0 0 1-2 2h-5.5L9 22v-4H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2m2 5v2h12V8zm0 4v2h8v-2z"/></svg></button>
  <section class="chat-panel" id="chat-panel" aria-label="Chat with our team" hidden>
    <header><h2>Chat with our team</h2><button class="chat-close" id="chat-close" type="button" aria-label="Close chat">×</button></header>
    <p>Send us a message and continue the conversation in WhatsApp.</p>
    <form class="chat-form" id="chat-form"><input id="chat-message" type="text" placeholder="Type your message" aria-label="Your message" required><button type="submit">Send</button></form>
    <small class="chat-note">WhatsApp will open so you can choose the recipient.</small>
  </section>
  <script>
    const siteHeader = document.getElementById('site-header');
    const updateHeaderOnScroll = () => siteHeader.classList.toggle('is-scrolled', window.scrollY > 20 || document.body.classList.contains('detail-mode'));
    window.addEventListener('scroll', updateHeaderOnScroll, { passive: true });
    updateHeaderOnScroll();
    const detailView = document.getElementById('speciality-detail');
    const specialityTopics = {
      'insurance-business-mastery': {
        overview: 'Build a strong foundation for managing an insurance business with practical, client-focused habits.',
        topics: ['Understand client needs and business opportunities', 'Present insurance solutions clearly', 'Build consistent client review and follow-up habits']
      },
      'digital-marketing-lead-generation': {
        overview: 'Explore ways to reach the right audience, create useful marketing journeys, and manage new enquiries.',
        topics: ['Define an audience and clear message', 'Use content and digital channels to attract enquiries', 'Organize, follow up, and learn from lead activity']
      },
      'business-growth-strategies': {
        overview: 'Create repeatable business practices that support productivity, strong customer relationships, and sustainable growth.',
        topics: ['Review the customer journey and service process', 'Create repeatable workflows for everyday work', 'Track progress and improve customer relationships']
      },
      'live-training-expert-mentorship': {
        overview: 'Learn through guided sessions, shared experience, and practical discussion with experienced mentors.',
        topics: ['Take part in interactive learning sessions', 'Discuss real business situations and questions', 'Turn new ideas into practical next steps']
      },
      'automation-technology': {
        overview: 'Use digital tools and automation to organize work and reduce repetitive business tasks.',
        topics: ['Organize contacts and enquiries with CRM tools', 'Set up reminders and follow-up workflows', 'Simplify recurring tasks with suitable technology']
      },
      'personal-branding-client-trust': {
        overview: 'Build a clear professional identity and communicate consistently to support lasting client relationships.',
        topics: ['Clarify your professional value and positioning', 'Share useful information with a consistent voice', 'Build credibility through reliable client experiences']
      },
      'digital-business-solutions': {
        overview: 'Bring digital platforms, funnels, marketing tools, and business workflows together in one connected ecosystem.',
        topics: ['Connect platforms and tools across the client journey', 'Use funnels to guide enquiries and follow-up', 'Coordinate digital marketing with business processes']
      },
      'community-networking': {
        overview: 'Connect with peers, share experience, and keep learning as part of a supportive professional community.',
        topics: ['Connect with like-minded professionals', 'Share knowledge and learn from peer experience', 'Build relationships that support continued growth']
      }
    };
    const renderSpecialityRoute = () => {
      const hash = decodeURIComponent(window.location.hash.slice(1));
      const match = hash.match(/^speciality\/([a-z0-9-]+)$/);
      const wasDetail = document.body.classList.contains('detail-mode');
      if (match) {
        const slug = match[1];
        const card = document.querySelector(`[data-speciality="${slug}"]`);
        const details = specialityTopics[slug];
        if (card && details) {
          document.body.classList.add('detail-mode');
          detailView.hidden = false;
          const image = card.querySelector('img');
          const title = card.querySelector('h3').textContent.trim();
          const summary = card.querySelector('p').textContent.trim();
          document.getElementById('detail-image').src = image.src;
          document.getElementById('detail-image').alt = image.alt;
          document.getElementById('detail-number').textContent = `Speciality ${card.querySelector('.speciality-number').textContent.trim()}`;
          document.getElementById('detail-title').textContent = title;
          document.getElementById('detail-lead').textContent = summary;
          document.getElementById('detail-overview').textContent = details.overview;
          const topicList = document.getElementById('detail-topic-list');
          topicList.replaceChildren(...details.topics.map((topic) => {
            const item = document.createElement('li');
            item.textContent = topic;
            return item;
          }));
          document.title = `${title} | Prism Academy`;
          window.scrollTo(0, 0);
          updateHeaderOnScroll();
          return;
        }
      }
      document.body.classList.remove('detail-mode');
      detailView.hidden = true;
      document.title = 'Prism Academy | Learn, Grow, Achieve';
      updateHeaderOnScroll();
      if (wasDetail) {
        const target = document.getElementById(hash);
        if (target) requestAnimationFrame(() => target.scrollIntoView({ behavior: 'smooth', block: 'start' }));
      }
    };
    window.addEventListener('hashchange', renderSpecialityRoute);
    renderSpecialityRoute();
    const chatOpen = document.getElementById('chat-open');
    const chatClose = document.getElementById('chat-close');
    const chatPanel = document.getElementById('chat-panel');
    const chatMessage = document.getElementById('chat-message');
    const socialRail = document.getElementById('social-rail');
    const positionKey = 'prism-social-rail-position';
    let dragStart = null;
    let didDrag = false;
    let suppressSocialClick = false;
    const constrainSocialRail = (left, top) => ({
      left: Math.max(0, Math.min(left, window.innerWidth - socialRail.offsetWidth)),
      top: Math.max(0, Math.min(top, window.innerHeight - socialRail.offsetHeight))
    });
    const placeSocialRail = (left, top, save = true) => {
      const point = constrainSocialRail(left, top);
      socialRail.style.left = `${point.left}px`;
      socialRail.style.top = `${point.top}px`;
      socialRail.style.right = 'auto';
      socialRail.style.transform = 'none';
      if (save) {
        try { localStorage.setItem(positionKey, JSON.stringify(point)); } catch (_) {}
      }
    };
    try {
      const savedPosition = JSON.parse(localStorage.getItem(positionKey) || 'null');
      if (savedPosition && Number.isFinite(savedPosition.left) && Number.isFinite(savedPosition.top)) {
        placeSocialRail(savedPosition.left, savedPosition.top, false);
      }
    } catch (_) {}
    socialRail.addEventListener('pointerdown', (event) => {
      if (event.button !== undefined && event.button !== 0) return;
      const rect = socialRail.getBoundingClientRect();
      dragStart = { x: event.clientX, y: event.clientY, left: rect.left, top: rect.top, pointerId: event.pointerId };
      didDrag = false;
    });
    window.addEventListener('pointermove', (event) => {
      if (!dragStart || event.pointerId !== dragStart.pointerId) return;
      const dx = event.clientX - dragStart.x;
      const dy = event.clientY - dragStart.y;
      if (!didDrag && Math.hypot(dx, dy) < 6) return;
      didDrag = true;
      event.preventDefault();
      placeSocialRail(dragStart.left + dx, dragStart.top + dy);
      socialRail.classList.add('is-dragging');
    });
    const finishSocialDrag = (event) => {
      if (!dragStart || event.pointerId !== dragStart.pointerId) return;
      if (didDrag) {
        suppressSocialClick = true;
        window.setTimeout(() => { suppressSocialClick = false; }, 400);
      }
      dragStart = null;
      socialRail.classList.remove('is-dragging');
    };
    window.addEventListener('pointerup', finishSocialDrag);
    window.addEventListener('pointercancel', finishSocialDrag);
    socialRail.addEventListener('click', (event) => {
      if (!suppressSocialClick) return;
      event.preventDefault();
      event.stopImmediatePropagation();
      suppressSocialClick = false;
    }, true);
    socialRail.addEventListener('keydown', (event) => {
      const step = event.shiftKey ? 30 : 10;
      const moves = { ArrowLeft: [-step, 0], ArrowRight: [step, 0], ArrowUp: [0, -step], ArrowDown: [0, step] };
      const move = moves[event.key];
      if (!move) return;
      event.preventDefault();
      const rect = socialRail.getBoundingClientRect();
      placeSocialRail(rect.left + move[0], rect.top + move[1]);
    });
    window.addEventListener('resize', () => {
      if (socialRail.style.left) {
        const rect = socialRail.getBoundingClientRect();
        placeSocialRail(rect.left, rect.top);
      }
    });
    const setChatOpen = (open) => {
      chatPanel.hidden = !open;
      chatOpen.setAttribute('aria-expanded', String(open));
      if (open) chatMessage.focus();
    };
    chatOpen.addEventListener('click', () => setChatOpen(chatPanel.hidden));
    chatClose.addEventListener('click', () => setChatOpen(false));
    document.querySelectorAll('.mobile-menu nav a').forEach((link) => {
      link.addEventListener('click', () => document.querySelector('.mobile-menu').removeAttribute('open'));
    });
    document.getElementById('chat-form').addEventListener('submit', (event) => {
      event.preventDefault();
      const message = chatMessage.value.trim();
      if (!message) return;
      window.open(`https://wa.me/?text=${encodeURIComponent(message)}`, '_blank', 'noopener,noreferrer');
      chatMessage.value = '';
    });
    const testimonialTrack = document.querySelector('.testimonial-grid');
    const testimonialCards = [...testimonialTrack.querySelectorAll('.testimonial-card')];
    const testimonialPosition = document.querySelector('.testimonial-position');
    const testimonialVisibleCount = () => window.matchMedia('(max-width: 760px)').matches ? 1 : 2;
    const updateTestimonialPosition = () => {
      const card = testimonialCards[0];
      const step = card.getBoundingClientRect().width + parseFloat(getComputedStyle(testimonialTrack).columnGap);
      const first = Math.min(testimonialCards.length - 1, Math.round(testimonialTrack.scrollLeft / step));
      const last = Math.min(testimonialCards.length, first + testimonialVisibleCount());
      testimonialPosition.textContent = `${first + 1}–${last} of ${testimonialCards.length}`;
    };
    testimonialTrack.addEventListener('scroll', updateTestimonialPosition, { passive: true });
    document.querySelector('.testimonial-previous').addEventListener('click', () => {
      testimonialTrack.scrollBy({ left: -(testimonialCards[0].getBoundingClientRect().width + 20) * testimonialVisibleCount(), behavior: 'smooth' });
    });
    document.querySelector('.testimonial-next').addEventListener('click', () => {
      testimonialTrack.scrollBy({ left: (testimonialCards[0].getBoundingClientRect().width + 20) * testimonialVisibleCount(), behavior: 'smooth' });
    });
    window.addEventListener('resize', updateTestimonialPosition);
    let testimonialPaused = false;
    const advanceTestimonials = () => {
      const step = (testimonialCards[0].getBoundingClientRect().width + 20) * testimonialVisibleCount();
      const maxScroll = testimonialTrack.scrollWidth - testimonialTrack.clientWidth;
      if (testimonialTrack.scrollLeft >= maxScroll - 2) {
        testimonialTrack.scrollTo({ left: 0, behavior: 'smooth' });
      } else {
        testimonialTrack.scrollBy({ left: step, behavior: 'smooth' });
      }
    };
    testimonialTrack.addEventListener('pointerenter', () => { testimonialPaused = true; });
    testimonialTrack.addEventListener('pointerleave', () => { testimonialPaused = false; });
    testimonialTrack.addEventListener('focusin', () => { testimonialPaused = true; });
    testimonialTrack.addEventListener('focusout', (event) => {
      if (!testimonialTrack.contains(event.relatedTarget)) testimonialPaused = false;
    });
    document.querySelector('.testimonial-controls').addEventListener('pointerenter', () => { testimonialPaused = true; });
    document.querySelector('.testimonial-controls').addEventListener('pointerleave', () => { testimonialPaused = false; });
    if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      window.setInterval(() => {
        if (!testimonialPaused && !document.hidden) advanceTestimonials();
      }, 4500);
    }
    const whyCarousel = document.getElementById('why-carousel');
    const carouselTrack = whyCarousel.querySelector('.why-carousel-track');
    const carouselSlides = [...whyCarousel.querySelectorAll('.why-slide')];
    const carouselDots = [...whyCarousel.querySelectorAll('.why-carousel-dots button')];
    let carouselIndex = 0;
    let carouselPaused = false;
    const showCarouselSlide = (index) => {
      carouselIndex = (index + carouselSlides.length) % carouselSlides.length;
      carouselTrack.style.transform = `translateX(-${carouselIndex * 100}%)`;
      carouselDots.forEach((dot, i) => dot.setAttribute('aria-current', String(i === carouselIndex)));
    };
    whyCarousel.querySelector('.previous').addEventListener('click', () => showCarouselSlide(carouselIndex - 1));
    whyCarousel.querySelector('.next').addEventListener('click', () => showCarouselSlide(carouselIndex + 1));
    carouselDots.forEach((dot, i) => dot.addEventListener('click', () => showCarouselSlide(i)));
    whyCarousel.addEventListener('pointerenter', () => { carouselPaused = true; });
    whyCarousel.addEventListener('pointerleave', () => { carouselPaused = false; });
    whyCarousel.addEventListener('focusin', () => { carouselPaused = true; });
    whyCarousel.addEventListener('focusout', (event) => {
      if (!whyCarousel.contains(event.relatedTarget)) carouselPaused = false;
    });
    if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      window.setInterval(() => {
        if (!carouselPaused && !document.hidden) showCarouselSlide(carouselIndex + 1);
      }, 4500);
    }
  </script>
</body>
</html>






<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#0648bd" />
  <title>About Amit Kothari &amp; Prism Academy</title>
  <style>
    * { box-sizing: border-box; }
    html, body { min-height: 100%; scroll-padding-top: 110px; }
    body { margin: 0; color: #102754; font-family: Arial, Helvetica, sans-serif; }
    .topbar { position: fixed; z-index: 50; inset: 0 0 auto; width: 100%; height: 100px; display: flex; align-items: center; justify-content: space-between; gap: 35px; padding-inline: max(24px, calc((100% - 1510px) / 2)); background: transparent; transition: background-color .25s ease, box-shadow .25s ease, backdrop-filter .25s ease; }
    .topbar.is-scrolled { background: rgba(255,255,255,.97); box-shadow: 0 6px 24px rgba(4,35,91,.1); backdrop-filter: blur(12px); }
    .brand { display: block; width: clamp(132px, 12vw, 190px); flex: 0 0 clamp(132px, 12vw, 190px); line-height: 0; }
    .brand img { width: 100%; height: 82px; object-fit: contain; object-position: left center; }
    nav { display: flex; align-items: center; gap: clamp(20px, 2.15vw, 39px); }
    nav a { position: relative; color: #07194f; font-size: 18px; font-weight: 600; text-decoration: none; white-space: nowrap; }
    nav a:hover, nav a[aria-current="page"] { color: #064cda; }
    nav a[aria-current="page"]::after { position: absolute; right: 0; bottom: -14px; left: 0; height: 3px; border-radius: 3px; background: #1459ef; content: ''; }
    nav a .chevron { display: inline-block; width: 8px; height: 8px; margin: 0 0 3px 7px; border-right: 2px solid; border-bottom: 2px solid; transform: rotate(45deg); }
    .login { display: inline-flex; min-width: 130px; height: 52px; align-items: center; justify-content: center; gap: 16px; border-radius: 30px; color: #fff; background: #064bc9; font-size: 18px; font-weight: 700; text-decoration: none; }
    .login span { font-size: 25px; font-weight: 400; line-height: 1; }
    .mobile-menu { display: none; }
    .intro { min-height: 100vh; display: grid; grid-template-columns: minmax(0, 1.4fr) minmax(270px, .6fr); align-items: center; gap: clamp(36px, 7vw, 100px); padding: clamp(150px, 19vh, 210px) max(6%, calc((100% - 1240px) / 2)) 76px; background: radial-gradient(ellipse at 92% 8%, #dceaff 0, transparent 34%), #f5f8fd; }
    .intro-copy { max-width: 780px; }
    .eyebrow { margin: 0 0 16px; color: #0755d9; font-size: 14px; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; }
    h1 { margin: 0; color: #102754; font-family: Georgia, serif; font-size: clamp(42px, 6vw, 72px); font-weight: 500; line-height: 1.04; letter-spacing: -1.8px; }
    h1 span { color: #0755d9; }
    .intro-copy > p:not(.eyebrow) { margin: 22px 0 0; color: #465a79; font-size: clamp(16px, 1.35vw, 18px); line-height: 1.78; }
    .mission { margin-top: 28px; padding: 20px 22px; border-left: 4px solid #efa600; border-radius: 0 14px 14px 0; color: #243d64; background: #e8f0ff; font-size: 18px; font-weight: 700; line-height: 1.6; }
    .mission strong { display: block; margin-bottom: 5px; color: #0755d9; font-size: 13px; letter-spacing: .12em; text-transform: uppercase; }
    .mentor-profile { display: grid; gap: 18px; }
    .mentor-portrait { position: relative; min-height: 450px; margin: 0; overflow: hidden; border-radius: 28px; background: linear-gradient(145deg, #1268e8, #082b70); box-shadow: 0 24px 55px rgba(4,54,143,.2); }
    .mentor-portrait img { display: block; width: 100%; height: 100%; min-height: 450px; object-fit: cover; object-position: center top; }
    .mentor-portrait figcaption { position: absolute; right: 0; bottom: 0; left: 0; padding: 58px 24px 22px; color: white; background: linear-gradient(transparent, rgba(5,24,61,.92)); }
    .mentor-portrait figcaption strong { display: block; font-family: Georgia, serif; font-size: 27px; font-weight: 500; }
    .mentor-portrait figcaption span { display: block; margin-top: 5px; color: #e0ebff; font-size: 14px; }
    .stats { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .stats div { padding: 16px; border: 1px solid #dce7f8; border-radius: 15px; background: white; }
    .stats strong { display: block; color: #0755d9; font-size: 21px; }
    .stats span { display: block; margin-top: 5px; color: #526582; font-size: 12px; line-height: 1.45; }
    .impact { padding: clamp(64px, 8vw, 100px) max(6%, calc((100% - 1120px) / 2)); color: #102754; background: #fff; }
    .impact-inner { max-width: 1120px; margin: 0 auto; }
    .impact .eyebrow { margin-bottom: 12px; }
    .impact h2 { max-width: 800px; margin: 0; font-family: Georgia, serif; font-size: clamp(34px, 4.5vw, 54px); font-weight: 500; line-height: 1.12; letter-spacing: -.8px; }
    .impact-lead { max-width: 850px; margin: 20px 0 0; color: #465a79; font-size: clamp(16px, 1.3vw, 18px); line-height: 1.8; }
    .impact-columns { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 18px; margin-top: 30px; }
    .impact-point { padding: 22px 24px; border: 1px solid #e0eafa; border-radius: 16px; color: #465a79; background: #f5f8fd; font-size: 16px; line-height: 1.75; }
    .impact-point strong { color: #0755d9; }
    .impact-close { margin: 28px 0 0; color: #0755d9; font-size: clamp(19px, 2vw, 24px); font-weight: 700; line-height: 1.5; }
    .community { padding: clamp(64px, 8vw, 100px) max(6%, calc((100% - 1240px) / 2)); background: linear-gradient(135deg, #eaf3ff, #f7f9fd 65%, #e5efff); }
    .community-inner { display: grid; max-width: 1240px; margin: 0 auto; grid-template-columns: minmax(0, 1fr) minmax(0, .9fr); gap: clamp(34px, 6vw, 76px); align-items: center; }
    .community h2 { margin: 0; font-family: Georgia, serif; font-size: clamp(34px, 4.2vw, 52px); font-weight: 500; line-height: 1.14; }
    .community h3 { margin: 14px 0 0; color: #0755d9; font-size: clamp(19px, 2vw, 24px); line-height: 1.4; }
    .community-copy > p:not(.eyebrow) { margin: 17px 0 0; color: #465a79; font-size: 16px; line-height: 1.75; }
    .community-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 26px; }
    .community-button { display: inline-flex; min-height: 50px; align-items: center; justify-content: center; gap: 10px; padding: 0 21px; border: 1px solid #0755d9; border-radius: 28px; color: #fff; background: #0755d9; font-size: 15px; font-weight: 700; text-decoration: none; transition: transform .2s ease, box-shadow .2s ease; }
    .community-button.secondary { color: #0755d9; background: #fff; }
    .community-button:hover { transform: translateY(-2px); box-shadow: 0 8px 18px rgba(7,85,217,.18); }
    .community-carousel { min-width: 0; }
    .community-window { overflow: hidden; border-radius: 24px; background: #dceaff; box-shadow: 0 20px 45px rgba(7,51,130,.16); }
    .community-track { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; }
    .community-track::-webkit-scrollbar { display: none; }
    .community-slide { position: relative; min-width: 100%; aspect-ratio: 1.18; overflow: hidden; scroll-snap-align: start; }
    .community-slide img { display: block; width: 100%; height: 100%; object-fit: cover; }
    .community-slide figcaption { position: absolute; right: 0; bottom: 0; left: 0; padding: 46px 22px 18px; color: white; background: linear-gradient(transparent, rgba(5,24,61,.82)); font-size: 16px; font-weight: 700; }
    .community-slide figure { height: 100%; margin: 0; }
    .community-carousel-controls { display: flex; justify-content: center; align-items: center; gap: 14px; margin-top: 17px; }
    .community-carousel-controls button { width: 40px; height: 40px; border: 1px solid #d4e0f2; border-radius: 50%; color: #0755d9; background: white; font-size: 21px; cursor: pointer; }
    .community-carousel-controls button:hover { color: white; background: #0755d9; }
    .community-dots { display: flex; gap: 7px; }
    .community-dots button { width: 9px; height: 9px; padding: 0; border: 0; border-radius: 50%; background: #b9c9e2; cursor: pointer; }
    .community-dots button[aria-current="true"] { width: 22px; border-radius: 9px; background: #0755d9; }
    @media (max-width: 1100px) { .topbar { padding-inline: 3.5%; gap: 20px; } nav { gap: 15px; } nav a { font-size: 14px; } .login { min-width: 100px; height: 45px; font-size: 15px; } }
    @media (max-width: 850px) { .topbar > nav, .topbar > .login { display: none; } .mobile-menu { position: relative; display: block; margin-left: auto; } .mobile-menu > summary { display: grid; width: 44px; height: 42px; place-content: center; gap: 5px; border-radius: 12px; background: #064bc9; cursor: pointer; list-style: none; } .mobile-menu > summary::-webkit-details-marker { display: none; } .mobile-menu > summary span { display: block; width: 21px; height: 2px; border-radius: 2px; background: white; } .mobile-menu nav { position: absolute; z-index: 5; top: 51px; right: 0; display: flex; width: min(280px, calc(100vw - 28px)); padding: 13px; flex-direction: column; align-items: stretch; gap: 0; border: 1px solid rgba(8,41,111,.12); border-radius: 16px; background: rgba(255,255,255,.98); box-shadow: 0 12px 32px rgba(4,35,91,.2); } .mobile-menu nav a { padding: 12px 10px; border-bottom: 1px solid rgba(8,41,111,.09); font-size: 16px; } .mobile-menu nav a[aria-current="page"]::after { display: none; } .mobile-menu nav .login { display: flex; width: 100%; margin-top: 11px; border: 0; color: white; justify-content: center; } .intro { grid-template-columns: 1fr; min-height: auto; padding: 150px 24px 70px; } .mentor-profile { grid-template-columns: minmax(220px,.8fr) minmax(250px,1fr); align-items: stretch; max-width: 680px; } .mentor-portrait, .mentor-portrait img { min-height: 390px; } .community-inner { grid-template-columns: 1fr; } }
    @media (max-width: 620px) { .topbar { height: 90px; padding-inline: 16px; gap: 8px; } .brand { width: 190px; flex-basis: 190px; } .brand img { height: 75px; } .intro { padding: 132px 20px 54px; } .impact, .community { padding: 56px 20px; } .impact-columns { grid-template-columns: 1fr; gap: 12px; margin-top: 22px; } .impact-point { padding: 18px; } .community-actions { flex-direction: column; align-items: stretch; } h1 { font-size: 45px; } .mentor-profile { grid-template-columns: 1fr; } .mentor-portrait, .mentor-portrait img { min-height: 400px; max-height: 540px; } }
  </style>
</head>
<body>
  <header class="topbar" id="site-header">
    <a class="brand" href="index.html#home" aria-label="Prism Academy home"><img src="https://res.cloudinary.com/fmwapqrc/image/upload/v1797417348/WhatsApp_Image_2026-12-16_at_12.20.29_PM_1.png" alt="Prism Academy" /></a>
    <nav aria-label="Main navigation">
      <a href="index.html#home">Home</a><a href="about.html" aria-current="page">About Us</a><a href="index.html#programs">Our Programs <i class="chevron"></i></a><a href="#">ICH</a><a href="#">Prism Funnels</a><a href="#">Resources <i class="chevron"></i></a><a href="index.html#contact">Contact</a>
    </nav>
    <a class="login" href="#">Login <span>→</span></a>
    <details class="mobile-menu">
      <summary aria-label="Open navigation menu"><span></span><span></span><span></span></summary>
      <nav aria-label="Mobile navigation">
        <a href="index.html#home">Home</a><a href="about.html" aria-current="page">About Us</a><a href="index.html#programs">Our Programs <i class="chevron"></i></a><a href="#">ICH</a><a href="#">Prism Funnels</a><a href="#">Resources <i class="chevron"></i></a><a href="index.html#contact">Contact</a>
        <a class="login" href="#">Login <span>→</span></a>
      </nav>
    </details>
  </header>
  <main>
    <section class="intro" aria-labelledby="intro-title">
      <div class="intro-copy">
        <p class="eyebrow">About Prism Academy · Founder &amp; Mentor</p>
        <h1 id="intro-title">Meet <span>Amit Kothari</span></h1>
        <p>Amit Kothari is one of India’s leading mentors for financial and insurance professionals. With over 24 years of industry experience, he has trained more than 2,50,000 professionals across India through workshops, mentorship programs, and high-performance business systems.</p>
        <p>As Founder of Prism Academy Ventures Pvt. Ltd. and communities like I Champions Hub, Amit helps advisors generate leads online, build strong personal brands, and grow their businesses with modern digital tools. His practical frameworks and inspiring training have made him a keynote speaker for leading insurance companies and professional platforms across the country.</p>
        <p>Prism Academy brings this experience together through practical training, expert mentorship, digital marketing strategies, and business growth solutions—helping financial professionals turn knowledge into confident action and lasting progress.</p>
        <div class="mission"><strong>His mission</strong>To produce world-class financial professionals who create wealth, impact, and legacies.</div>
      </div>
      <aside class="mentor-profile" aria-label="Amit Kothari, Founder of Prism Academy">
        <figure class="mentor-portrait">
          <img src="https://drive.google.com/thumbnail?id=1rK2OsrzclqQIqgsCbbFd2QHUC5qlQsBE&amp;sz=w1000" alt="Amit Kothari, Founder of Prism Academy Ventures Pvt. Ltd." />
          <figcaption><strong>Amit Kothari</strong><span>Founder, Prism Academy Ventures Pvt. Ltd.</span></figcaption>
        </figure>
        <div class="stats"><div><strong>24+ years</strong><span>Industry experience</span></div><div><strong>2,50,000+</strong><span>Professionals trained across India</span></div></div>
      </aside>
    </section>
    <section class="impact" aria-labelledby="impact-title">
      <div class="impact-inner">
        <p class="eyebrow">Our Impact &amp; Achievements</p>
        <h2 id="impact-title">Creating Impact. Empowering Professionals. Building Success.</h2>
        <p class="impact-lead">At Prism Academy, our success is measured by the growth of the professionals and businesses we empower. Through practical training, expert mentorship, business strategies, and innovative learning experiences, we help financial professionals build stronger businesses and achieve their goals.</p>
        <div class="impact-columns">
          <div class="impact-point">With the vision and leadership of <strong>Amit Kothari</strong>, Prism Academy brings together learning, technology, and professional development to create meaningful opportunities for growth.</div>
          <div class="impact-point">Through our initiatives, including <strong>I Champions Hub (ICH)</strong>, we are building a connected community of financial professionals where knowledge is shared, skills are developed, and success is encouraged.</div>
          <div class="impact-point">Our focus is not just on delivering training but on helping professionals turn knowledge into action and action into measurable results.</div>
          <div class="impact-point"><strong>Together, we are shaping the future of professional learning and business growth.</strong></div>
        </div>
      </div>
    </section>
    <section class="community" aria-labelledby="community-title">
      <div class="community-inner">
        <div class="community-copy">
          <p class="eyebrow">Join Our Community</p>
          <h2 id="community-title">Be a Part of Something Bigger.</h2>
          <h3>Together, We Learn. Together, We Grow. Together, We Succeed.</h3>
          <p>Join the Prism Academy community and become part of a growing network of financial professionals, entrepreneurs, and lifelong learners.</p>
          <p>Through expert mentorship, practical training, business strategies, and initiatives like <strong>I Champions Hub (ICH)</strong>, we help you gain the knowledge, skills, and confidence to take your professional journey to the next level.</p>
          <p>Your growth journey starts with the right community. Let’s build success together!</p>
          <div class="community-actions">
            <a class="community-button" href="index.html#contact">Join Our Community <span aria-hidden="true">→</span></a>
            <a class="community-button secondary" href="index.html#programs">Explore Our Programs <span aria-hidden="true">→</span></a>
          </div>
        </div>
        <div class="community-carousel" id="community-carousel" aria-label="Prism Academy community and learning photos">
          <div class="community-window">
            <div class="community-track">
              <div class="community-slide"><figure><img src="https://images.unsplash.com/photo-1521737711867-e3b97375b655?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Professionals learning and collaborating together" loading="lazy" decoding="async"><figcaption>Learn and grow together</figcaption></figure></div>
              <div class="community-slide"><figure><img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Instructor leading a practical training session" loading="lazy" decoding="async"><figcaption>Build skills with expert guidance</figcaption></figure></div>
              <div class="community-slide"><figure><img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="Business professionals sharing ideas in a meeting" loading="lazy" decoding="async"><figcaption>Connect with a community of professionals</figcaption></figure></div>
            </div>
          </div>
          <div class="community-carousel-controls" aria-label="Community image navigation">
            <button type="button" class="community-previous" aria-label="Previous image">‹</button>
            <div class="community-dots" aria-label="Choose an image">
              <button type="button" aria-label="Show image 1" aria-current="true"></button>
              <button type="button" aria-label="Show image 2" aria-current="false"></button>
              <button type="button" aria-label="Show image 3" aria-current="false"></button>
            </div>
            <button type="button" class="community-next" aria-label="Next image">›</button>
          </div>
        </div>
      </div>
    </section>
  </main>
  <script>
    const siteHeader = document.getElementById('site-header');
    const updateHeader = () => siteHeader.classList.toggle('is-scrolled', window.scrollY > 24);
    window.addEventListener('scroll', updateHeader, { passive: true });
    updateHeader();
    document.querySelectorAll('.mobile-menu nav a').forEach((link) => {
      link.addEventListener('click', () => document.querySelector('.mobile-menu').removeAttribute('open'));
    });
    const communityCarousel = document.getElementById('community-carousel');
    const communityTrack = communityCarousel.querySelector('.community-track');
    const communitySlides = [...communityCarousel.querySelectorAll('.community-slide')];
    const communityDots = [...communityCarousel.querySelectorAll('.community-dots button')];
    let communityIndex = 0;
    let communityPaused = false;
    const showCommunitySlide = (index, behavior = 'smooth') => {
      communityIndex = (index + communitySlides.length) % communitySlides.length;
      communityTrack.scrollTo({ left: communityIndex * communityTrack.clientWidth, behavior });
      communityDots.forEach((dot, i) => dot.setAttribute('aria-current', String(i === communityIndex)));
    };
    communityCarousel.querySelector('.community-previous').addEventListener('click', () => showCommunitySlide(communityIndex - 1));
    communityCarousel.querySelector('.community-next').addEventListener('click', () => showCommunitySlide(communityIndex + 1));
    communityDots.forEach((dot, i) => dot.addEventListener('click', () => showCommunitySlide(i)));
    communityTrack.addEventListener('scroll', () => {
      communityIndex = Math.max(0, Math.min(communitySlides.length - 1, Math.round(communityTrack.scrollLeft / communityTrack.clientWidth)));
      communityDots.forEach((dot, i) => dot.setAttribute('aria-current', String(i === communityIndex)));
    }, { passive: true });
    communityCarousel.addEventListener('pointerenter', () => { communityPaused = true; });
    communityCarousel.addEventListener('pointerleave', () => { communityPaused = false; });
    communityCarousel.addEventListener('focusin', () => { communityPaused = true; });
    communityCarousel.addEventListener('focusout', (event) => {
      if (!communityCarousel.contains(event.relatedTarget)) communityPaused = false;
    });
    window.addEventListener('resize', () => showCommunitySlide(communityIndex, 'auto'));
    if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      window.setInterval(() => {
        if (!communityPaused && !document.hidden) showCommunitySlide(communityIndex + 1);
      }, 4500);
    }
  </script>
</body>
</html>

