<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Robert Game | Minecraft, YouTube & Projekty HTML</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;800;900&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #07090f;
      --card-bg: rgba(17, 22, 37, 0.65);
      --card-border: rgba(255, 255, 255, 0.1);
      --neon-cyan: #00f0ff;
      --neon-pink: #d946ef;
      --mc-green: #22c55e;
      --yt-red: #ff0033;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.6;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* Tło w stylu 2026 - siatka + neonowe poświaty */
    .bg-grid {
      position: fixed;
      inset: 0;
      background-image: 
        linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
      background-size: 48px 48px;
      mask-image: radial-gradient(circle at 50% 30%, black 35%, transparent 85%);
      -webkit-mask-image: radial-gradient(circle at 50% 30%, black 35%, transparent 85%);
      z-index: -2;
    }

    .glow-blob {
      position: fixed;
      width: 480px;
      height: 480px;
      border-radius: 50%;
      filter: blur(130px);
      opacity: 0.28;
      z-index: -1;
      pointer-events: none;
    }

    .blob-1 {
      top: -120px;
      left: -100px;
      background: var(--neon-cyan);
    }

    .blob-2 {
      bottom: -120px;
      right: -100px;
      background: var(--neon-pink);
    }

    /* Nawigacja */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      background: rgba(7, 9, 15, 0.75);
      border-bottom: 1px solid var(--card-border);
    }

    .nav-container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-decoration: none;
      color: var(--text-main);
      font-family: 'Outfit', sans-serif;
      font-weight: 800;
      font-size: 1.35rem;
      letter-spacing: 0.5px;
    }

    .brand img {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      object-fit: cover;
      border: 2px solid var(--neon-cyan);
      box-shadow: 0 0 12px rgba(0, 240, 255, 0.4);
    }

    .nav-links {
      display: flex;
      gap: 1.75rem;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.25s;
    }

    .nav-links a:hover {
      color: var(--neon-cyan);
    }

    /* Sekcja Hero */
    .hero {
      max-width: 1120px;
      margin: 0 auto;
      padding: 5rem 1.5rem 4rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .logo-wrapper {
      position: relative;
      margin-bottom: 2rem;
      animation: float 5s ease-in-out infinite;
    }

    .logo-wrapper::before {
      content: '';
      position: absolute;
      inset: -6px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--neon-cyan), var(--neon-pink));
      filter: blur(16px);
      opacity: 0.75;
      z-index: -1;
    }

    .hero-logo {
      width: 185px;
      height: 185px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid rgba(255, 255, 255, 0.2);
      display: block;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.4rem 1rem;
      border-radius: 999px;
      background: rgba(34, 197, 94, 0.12);
      border: 1px solid rgba(34, 197, 94, 0.35);
      color: #4ade80;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    .badge-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--mc-green);
      box-shadow: 0 0 8px var(--mc-green);
    }

    h1 {
      font-family: 'Outfit', sans-serif;
      font-size: clamp(2.6rem, 6vw, 4.5rem);
      font-weight: 900;
      line-height: 1.1;
      margin-bottom: 1.25rem;
      text-transform: uppercase;
      letter-spacing: -0.02em;
    }

    .gradient-text {
      background: linear-gradient(90deg, var(--neon-cyan), #a855f7, var(--neon-pink));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-desc {
      max-width: 680px;
      font-size: 1.15rem;
      color: var(--text-muted);
      margin-bottom: 2.5rem;
    }

    .hero-desc strong {
      color: var(--text-main);
    }

    /* Przyciski */
    .cta-group {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.65rem;
      padding: 0.95rem 1.8rem;
      border-radius: 14px;
      font-weight: 600;
      font-size: 1rem;
      text-decoration: none;
      transition: all 0.25s ease;
      cursor: pointer;
    }

    .btn-yt {
      background: linear-gradient(135deg, #ff0033, #cc0029);
      color: #fff;
      box-shadow: 0 8px 25px rgba(255, 0, 51, 0.35);
    }

    .btn-yt:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 32px rgba(255, 0, 51, 0.55);
    }

    .btn-gh {
      background: var(--card-bg);
      color: var(--text-main);
      border: 1px solid var(--card-border);
      backdrop-filter: blur(12px);
    }

    .btn-gh:hover {
      border-color: var(--neon-cyan);
      box-shadow: 0 0 20px rgba(0, 240, 255, 0.2);
      transform: translateY(-3px);
    }

    /* Karty Bento / Sekcja projektów */
    .section {
      max-width: 1120px;
      margin: 0 auto;
      padding: 3rem 1.5rem 5rem;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .section-title {
      font-family: 'Outfit', sans-serif;
      font-size: 2rem;
      font-weight: 800;
    }

    .section-sub {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .bento-grid {
      display: grid;
      grid-template-
      
