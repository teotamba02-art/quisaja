<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kuis Interaktif: Sel Volta (Elektrokimia)</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --correct-bg: #dcfce7;
      --correct-border: #16a34a;
      --wrong-bg: #fee2e2;
      --wrong-border: #dc2626;
    }

    * {
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      margin: 0;
      padding: 20px;
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .quiz-container {
      background: var(--card);
      width: 100%;
      max-width: 680px;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
      padding: 28px;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 14px;
      margin-bottom: 20px;
    }

    .header h1 {
      font-size: 1.35rem;
      margin: 0;
      color: var(--primary);
    }

    .badge {
      background: #dbeafe;
      color: var(--primary-dark);
      padding: 6px 12px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.9rem;
    }

    .progress-bar {
      width: 100%;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 22px;
    }

    .progress-fill {
      height: 100%;
      background: var(--primary);
      width: 0%;
      transition: width 0.3s ease;
    }

    .question-text {
      font-size: 1.12rem;
      font-weight: 600;
      line-height: 1.5;
      margin-bottom: 20px;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .option-btn {
      text-align: left;
      padding: 14px 16px;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      background: #fff;
      font-size: 1rem;
      color: var(--text);
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: #eff6ff;
    }

    .option-btn:disabled {
      cursor: default;
    }

    .option-btn.correct {
      background: var(--correct-bg);
      border-color: var(--correct-border);
      color: #14532d;
      font-weight: 600;
    }

    .option-btn.wrong {
      background: var(--wrong-bg);
      border-color: var(--wrong-border);
      color: #7f1d1d;
    }

    .explanation {
      margin-top: 18px;
      padding: 14px;
      background: #f8fafc;
      border-left: 4px solid var(--primary);
      border-radius: 6px;
      font-size: 0.95rem;
      line-height: 1.5;
      display: none;
    }

    .footer {
      margin-top: 24px;
      display: flex;
      justify-content: flex-end;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 12px 24px;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-primary:disabled {
      background: #94a3b8;
      cursor: not-allowed;
    }

    /* Layar Hasil */
    .result-box {
      text-align: center;
      display: none;
    }

    .score-circle {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      background: #dbeafe;
      color: var(--primary-dark);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      margin: 20px auto;
      font-weight: bold;
    }

    .score-circle span {
      font-size: 2.3rem;
    }

    .result-message {
      font-size: 1.1rem;
      color: var(--muted);
      margin-bottom: 24px;
    }
  </style>
</head>
<body>

  <div class="quiz-container">
    <!-- Area Kuis -->
    <div id="quiz-area">
      <div class="header">
        <h1>⚡ Kuis Kimia: Sel Volta</h1>
        <span class="badge" id="question-counter">Soal 1 / 10</span>
      </div>

      <div class="progress-bar">
        <div class="progress-fill" id="progress-fill"></div>
      </div>

      <div class="question-text" id="question-text">Memuat soal...</div>

      <div class="options" id="options-container"></div>

      <div class="explanation" id="explanation-box"></div>

      <div class="footer">
        <button class="btn-primary" id="next-btn" disabled>Selanjutnya ➔</button>
      </div>
    </div>

    <!-- Area Hasil -->
    <div class="result-box" id="result-area">
      <h2>🎉 Kuis Selesai!</h2>
      <div class="score-circle">
        <span id="final-score">0</span>
        <small>dari 100</small>
      </div>
      <p id="score-detail"></p>
      <p class="result-message" id="result-message"></p>
      <button class="btn-primary" onclick="restartQuiz()">🔄 Ulangi Kuis</button>
    </div>
  </div>

  <script>
    const questions = [
      {
        question: "1. Perubahan energi yang terjadi pada sel Volta (sel Galvani) adalah...",
        options: [
          "Energi listrik menjadi energi kimia",
          "Energi kimia menjadi energi listrik",
          "Energi panas menjadi energi listrik",
          "Energi listrik menjadi energi gerak"
        ],
        answer: 1,
        explanation: "Sel Volta mengubah energi kimia dari reaksi redoks spontan menjadi energi listrik (contohnya pada baterai dan aki)."
      },
      {
        question: "2. Pada sel Volta, reaksi oksidasi terjadi di elektroda...",
        options: [
          "Katoda yang bermuatan positif",
          "Katoda yang bermuatan negatif",
          "Anoda yang bermuatan negatif",
          "Anoda yang bermuatan positif"
        ],
        answer: 2,
        explanation: "Ingat jembatan keledai KPAN (Katoda Positif, Anoda Negatif) dan KRAO (Katoda Reduksi, Anoda Oksidasi)."
      },
      {
        question: "3. Arah aliran elektron pada rangkaian luar sel Volta bergerak dari...",
        options: [
          "Katoda menuju anoda",
          "Anoda menuju katoda",
          "Jembatan garam menuju katoda",
          "Larutan elektrolit menuju anoda"
        ],
        answer: 1,
        explanation: "Elektron dilepaskan saat reaksi oksidasi di anoda (-), lalu mengalir melalui kawat penghantar menuju katoda (+)."
      },
      {
        question: "4. Apa fungsi utama jembatan garam (salt bridge) dalam sel Volta?",
        options: [
          "Menghasilkan elektron tambahan untuk memperbesar arus",
          "Mencegah terjadinya reaksi oksidasi pada anoda",
          "Menetralkan kelebihan muatan ion positif dan negatif di kedua larutan",
          "Mempercepat korosi pada elektroda katoda"
        ],
        answer: 2,
        explanation: "Jembatan garam menyeimbangkan muatan listrik di kedua setengah sel agar reaksi redoks dan aliran arus listrik tetap berlangsung."
      },
      {
        question: "5. Diketahui E° Zn²⁺/Zn = -0,76 V dan E° Cu²⁺/Cu = +0,34 V. Berapakah potensial sel standar (E°sel) dari kedua elektroda tersebut?",
        options: [
          "+0,42 V",
          "-0,42 V",
          "+1,10 V",
          "-1,10 V"
        ],
        answer: 2,
        explanation: "E°sel = E°katoda (lebih besar) - E°anoda (lebih kecil) = +0,34 V - (-0,76 V) = +1,10 V."
      },
      {
        question: "6. Berdasarkan soal sebelumnya (E° Zn = -0,76 V dan E° Cu = +0,34 V), notasi sel Volta yang benar adalah...",
        options: [
          "Cu | Cu²⁺ || Zn²⁺ | Zn",
          "Zn | Zn²⁺ || Cu²⁺ | Cu",
          "Zn²⁺ | Zn || Cu | Cu²⁺",
          "Cu²⁺ | Cu || Zn | Zn²⁺"
        ],
        answer: 1,
        explanation: "Notasi sel ditulis dengan urutan: Anoda (oksidasi) || Katoda (reduksi), sehingga Zn | Zn²⁺ || Cu²⁺ | Cu."
      },
      {
        question: "7. Suatu reaksi redoks pada sel Volta dikatakan berlangsung secara spontan apabila harga E°sel bernilai...",
        options: [
          "Negatif (< 0)",
          "Nol (= 0)",
          "Positif (> 0)",
          "Sama dengan E° anoda"
        ],
        answer: 2,
        explanation: "Reaksi redoks berlangsung spontan menghasilkan listrik jika nilai potensial sel standarnya positif (E°sel > 0)."
      },
      {
        question: "8. Diketahui data potensial reduksi: Ag⁺ + e⁻ → Ag (E° = +0,80 V) dan Mg²⁺ + 2e⁻ → Mg (E° = -2,37 V). Logam yang bertindak sebagai katoda adalah...",
        options: [
          "Logam Mg karena E° lebih kecil",
          "Logam Ag karena E° lebih besar",
          "Logam Mg karena mudah mengalami reduksi",
          "Logam Ag karena mudah mengalami oksidasi"
        ],
        answer: 1,
        explanation: "Katoda mengalami reduksi, sehingga dipilih spesi yang memiliki harga potensial reduksi standar (E°) lebih positif/besar, yaitu Ag (+0,80 V)."
      },
      {
        question: "9. Dalam deret Volta, semakin ke kiri kedudukan suatu logam, maka sifat logam tersebut adalah...",
        options: [
          "Semakin mudah mengalami reduksi",
          "Semakin sukar melepaskan elektron",
          "Merupakan oksidator yang semakin kuat",
          "Semakin reaktif dan mudah mengalami oksidasi (reduktor kuat)"
        ],
        answer: 3,
        explanation: "Semakin ke kiri dalam deret Volta, nilai E° semakin negatif sehingga logam semakin mudah teroksidasi dan menjadi reduktor kuat."
      },
      {
        question: "10. Contoh penerapan sel Volta dalam kehidupan sehari-hari adalah...",
        options: [
          "Penyepuhan sendok besi dengan perak",
          "Pemurnian logam tembaga di industri",
          "Penggunaan baterai kering dan aki kendaraan",
          "Pembuatan gas klorin dari air laut"
        ],
        answer: 2,
        explanation: "Baterai kering (sel Leclanche), baterai alkaline, dan aki (sel timbal-asam) adalah aplikasi sel Volta. Opsi lainnya adalah contoh sel elektrolisis."
      }
    ];

    let currentIndex = 0;
    let score = 0;

    const questionCounter = document.getElementById("question-counter");
    const progressFill = document.getElementById("progress-fill");
    const questionText = document.getElementById("question-text");
    const optionsContainer = document.getElementById("options-container");
    const explanationBox = document.getElementById("explanation-box");
    const nextBtn = document.getElementById("next-btn");
    const quizArea = document.getElementById("quiz-area");
    const resultArea = document.getElementById("result-area");

    function loadQuestion() {
      const current = questions[currentIndex];
      questionCounter.textContent =# quisaja
SOAL SOAL KUIS 2026
