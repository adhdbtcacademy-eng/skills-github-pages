<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>קהילת שכנים ושכנות יפו | אינדקס עסקים, הטבות וקופנגן</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Rubik:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --royal-blue: #0038B8;
      --dark-blue: #002782;
      --coral-pink: #FF4D8D;
      --coral-hover: #e63b7a;
      --fresh-green: #1CB954;
      --green-hover: #169c46;
      --bg-light: #F8F9FA;
      --text-dark: #1A1A1A;
      --text-muted: #555E6D;
      --white: #FFFFFF;
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Rubik', sans-serif;
      background-color: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.6;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(135deg, var(--royal-blue) 0%, var(--dark-blue) 100%);
      color: var(--white);
      padding: 60px 20px 70px;
      text-align: center;
      border-bottom: 6px solid var(--coral-pink);
    }

    .hero-badge {
      display: inline-block;
      background-color: rgba(255, 255, 255, 0.15);
      border: 1px solid rgba(255, 255, 255, 0.3);
      padding: 6px 16px;
      border-radius: 999px;
      font-size: 0.9rem;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: clamp(2.2rem, 5vw, 3.6rem);
      font-weight: 800;
      color: var(--coral-pink);
      line-height: 1.15;
      margin-bottom: 16px;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
    }

    .hero p {
      font-size: 1.15rem;
      max-width: 650px;
      margin: 0 auto 32px;
      opacity: 0.95;
    }

    .hero-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      justify-content: center;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 14px 28px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 1rem;
      transition: transform 0.15s ease, background-color 0.2s ease;
      cursor: pointer;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-pink {
      background-color: var(--coral-pink);
      color: var(--white);
    }

    .btn-pink:hover {
      background-color: var(--coral-hover);
    }

    .btn-green {
      background-color: var(--fresh-green);
