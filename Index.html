<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Урок: Экологическое общение в сети</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Segoe UI', Tahoma, sans-serif;
    background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 1000px;
    margin: 0 auto;
  }
  .header {
    text-align: center;
    background: white;
    padding: 30px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    margin-bottom: 20px;
  }
  .header h1 {
    font-size: 2.2em;
    background: linear-gradient(135deg, #11998e, #38ef7d);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 10px;
  }
  .header p { color: #718096; font-size: 1.1em; }
  .progress-bar {
    background: #e2e8f0;
    height: 10px;
    border-radius: 10px;
    overflow: hidden;
    margin: 20px 0;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #11998e, #38ef7d);
    width: 0%;
    transition: width 0.5s ease;
  }
  .step {
    display: none;
    background: white;
    border-radius: 20px;
    padding: 30px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    animation: fadeIn 0.5s ease;
  }
  .step.active { display: block; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .step h2 {
    color: #11998e;
    margin-bottom: 20px;
    font-size: 1.8em;
  }
  .rules-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 15px;
    margin: 20px 0;
  }
  .rule-card {
    background: linear-gradient(135deg, #f6f9fc, #eef2f7);
    padding: 20px;
    border-radius: 15px;
    border-left: 4px solid #11998e;
    transition: transform 0.3s;
  }
  .rule-card:hover { transform: translateY(-5px); }
  .rule-card .icon { font-size: 2em; margin-bottom: 10px; }
  .rule-card h3 { color: #2d3748; margin-bottom: 8px; font-size: 1.1em; }
  .rule-card p { color: #4a5568; font-size: 0.95em; line-height: 1.5; }
  .btn {
    background: linear-gradient(135deg, #11998e, #38ef7d);
    color: white;
    border: none;
    padding: 14px 32px;
    border-radius: 30px;
    font-size: 1em;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 4px 15px rgba(17,153,142,0.3);
  }
  .btn:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(17,153,142,0.4); }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
  .btn-secondary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    box-shadow: 0 4px 15px rgba(102,126,234,0.3);
  }
  .chat-container {
    background: #f7fafc;
    border-radius: 15px;
    padding: 20px;
    margin: 20px 0;
    max-height: 400px;
    overflow-y: auto;
  }
  .message {
    display: flex;
    margin-bottom: 15px;
    animation: slideIn 0.4s ease;
  }
  @keyframes slideIn {
    from { opacity: 0; transform: translateX(-20px); }
    to { opacity: 1; transform: translateX(0); }
  }
  .message.user { justify-content: flex-end; }
  .message-bubble {
    max-width: 75%;
    padding: 12px 18px;
    border-radius: 18px;
    font-size: 0.95em;
    line-height: 1.4;
  }
  .message.bot .message-bubble {
    background: white;
    border: 1px solid #e2e8f0;
    border-bottom-left-radius: 4px;
  }
  .message.user .message-bubble {
    background: linear-gradient(135deg, #11998e, #38ef7d);
    color: white;
    border-bottom-right-radius: 4px;
  }
  .avatar {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    margin: 0 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5em;
    flex-shrink: 0;
  }
  .avatar.bot-avatar {
    background: linear-gradient(135deg, #11998e, #38ef7d);
  }
  .avatar.user-avatar {
    background: linear-gradient(135deg, #667eea, #764ba2);
  }
  .situation-box {
    background: linear-gradient(135deg, #fff5e6, #ffe8d6);
    border-left: 4px solid #f59e0b;
    padding: 15px 20px;
    border-radius: 10px;
    margin: 15px 0;
  }
  .situation-box strong { color: #92400e; }
  .options {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin: 20px 0;
  }
  .option {
    background: white;
    border: 2px solid #e2e8f0;
    padding: 15px 20px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.3s;
    text-align: left;
    font-size: 0.95em;
    line-height: 1.4;
  }
  .option:hover {
    border-color: #11998e;
    background: #f0fdfa;
    transform: translateX(5px);
  }
  .option.correct {
    border-color: #10b981;
    background: #d1fae5;
  }
  .option.wrong {
    border-color: #ef4444;
    background: #fee2e2;
  }
  .option:disabled { cursor: default; }
  .feedback {
    padding: 15px;
    border-radius: 10px;
    margin: 15px 0;
    display: none;
    animation: fadeIn 0.4s;
  }
  .feedback.show { display: block; }
  .feedback.success {
    background: #d1fae5;
    border-left: 4px solid #10b981;
    color: #065f46;
  }
  .feedback.error {
    background: #fee2e2;
    border-left: 4px solid #ef4444;
    color: #991b1b;
  }
  .score-display {
    text-align: center;
    padding: 30px;
    background: linear-gradient(135deg, #11998e, #38ef7d);
    color: white;
    border-radius: 15px;
    margin: 20px 0;
  }
  .score-display .score {
    font-size: 3em;
    font-weight: bold;
    margin: 10px 0;
  }
  .bot-preview {
    background: linear-gradient(135deg, #11998e, #38ef7d);
    color: white;
    padding: 20px;
    border-radius: 15px;
    text-align: center;
    margin: 20px 0;
  }
  .bot-preview .bot-icon {
    font-size: 4em;
    margin-bottom: 10px;
  }
  .nav-buttons {
    display: flex;
    justify-content: space-between;
    margin-top: 20px;
    gap: 10px;
  }
  .step-indicator {
    display: flex;
    justify-content: center;
    gap: 8px;
    margin: 20px 0;
  }
  .dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #cbd5e0;
    transition: all 0.3s;
  }
  .dot.active {
    background: #11998e;
    width: 30px;
    border-radius: 5px;
  }
  .dot.completed { background: #38ef7d; }
  .final-message {
    background: white;
    padding: 20px;
    border-radius: 15px;
    margin: 15px 0;
    border: 2px dashed #11998e;
  }
  .final-message h3 { color: #11998e; margin-bottom: 10px; }
  .typing-indicator {
    display: inline-flex;
    gap: 4px;
    padding: 10px 15px;
  }
  .typing-indicator span {
    width: 8px;
    height: 8px;
    background: #a0aec0;
    border-radius: 50%;
    animation: typing 1.4s infinite;
  }
  .typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
  .typing-indicator span:nth-child(3) { animation-delay: 0.4s; }
  @keyframes typing {
    0%, 60%, 100% { transform: translateY(0); opacity: 0.5; }
    30% { transform: translateY(-8px); opacity: 1; }
  }
  @media (max-width: 600px) {
    .header h1 { font-size: 1.5em; }
    .step { padding: 20px; }
    .message-bubble { max-width: 85%; font-size: 0.9em; }
  }
</style>
</head>
<body>
<div class="container">
  <div class="header">
    <h1>🌿 Экологическое общение в сети</h1>
    <p>Интерактивный урок + создание чат-бота</p>
    <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    <div class="step-indicator" id="stepIndicator"></div>
  </div>

  <!-- Шаг 1: Введение -->
  <div class="step active" data-step="0">
    <h2>👋 Что такое экологическое общение?</h2>
    <p style="font-size: 1.1em; line-height: 1.7; margin-bottom: 15px;">
      <strong>Экологическое общение</strong> — это такое общение в интернете, при котором 
      участникам комфортно, безопасно и приятно взаимодействовать друг с другом. 
      Это как забота об «экологии» чата или соцсети! 🌱
    </p>
    <div class="situation-box">
      <strong>💡 Подумай:</strong> Вспомни, как ты чувствуешь себя после неприятного разговора в сети? 
      А после тёплого и уважительного? Разница — именно в качестве общения.
    </div>
    <p style="line-height: 1.7;">
      На этом уроке ты узнаешь правила экологичного общения и создашь собственного 
      <strong>чат-бота «ЭкоБот»</strong>, который будет помогать людям общаться правильно! 🤖
    </p>
    <div class="nav-buttons">
      <div></div>
      <button class="btn" onclick="nextStep()">Далее →</button>
    </div>
  </div>

  <!-- Шаг 2: Правила -->
  <div class="step" data-step="1">
    <h2>📜 5 правил экологического общения</h2>
    <p style="margin-bottom: 15px;">Изучи эти правила — они понадобятся для создания твоего бота!</p>
    <div class="rules-grid">
      <div class="rule-card">
        <div class="icon">🤝</div>
        <h3>Уважение</h3>
        <p>Обращайся с другими так, как хотел бы, чтобы обращались с тобой. Никаких оскорблений.</p>
      </div>
      <div class="rule-card">
        <div class="icon">👂</div>
        <h3>Внимательность</h3>
        <p>Слушай собеседника, не перебивай, читай сообщение до конца прежде чем отвечать.</p>
      </div>
      <div class="rule-card">
        <div class="icon">🔒</div>
        <h3>Приватность</h3>
        <p>Не распространяй личную информацию — свою и других людей без разрешения.</p>
      </div>
      <div class="rule-card">
        <div class="icon">💬</div>
        <h3>Я-сообщения</h3>
        <p>Говори о своих чувствах: «Мне обидно...» вместо «Ты всегда...»</p>
      </div>
      <div class="rule-card">
        <div class="icon">🕊️</div>
        <h3>Конструктивность</h3>
        <p>В конфликте ищи решение, а не виноватого. Предложи выход из ситуации.</p>
      </div>
      <div class="rule-card">
        <div class="icon">😊</div>
        <h3>Позитив</h3>
        <p>Поддерживай, хвали за достижения, делись хорошим настроением.</p>
      </div>
    </div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="prevStep()">← Назад</button>
      <button class="btn" onclick="nextStep()">Создаём бота! 🤖</button>
    </div>
  </div>

  <!-- Шаг 3: Создание бота - инструкция -->
  <div class="step" data-step="2">
    <h2>🤖 Создаём чат-бота «ЭкоБот»</h2>
    <div class="bot-preview">
      <div class="bot-icon">🌱🤖</div>
      <h3>ЭкоБот</h3>
      <p>Твой помощник в экологическом общении</p>
    </div>
    <p style="line-height: 1.7; margin-bottom: 15px;">
      <strong>Задание:</strong> Ты — программист, который обучает ЭкоБота. В каждой ситуации 
      тебе нужно выбрать, как бот должен ответить. Если ответ правильный — бот «запоминает» 
      хорошее поведение. Если нет — учится на ошибках.
    </p>
    <div class="situation-box">
      <strong>🎯 Твоя цель:</strong> обучить бота 5 ситуациям и получить максимальный балл!
    </div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="prevStep()">← Назад</button>
      <button class="btn" onclick="nextStep()">Начать обучение →</button>
    </div>
  </div>

  <!-- Шаг 4-8: Ситуации (создаются динамически) -->
  <div class="step" data-step="3" id="scenarioStep">
    <h2 id="scenarioTitle">📝 Ситуация 1 из 5</h2>
    <div class="chat-container" id="chatContainer">
      <!-- Сообщения добавляются динамически -->
    </div>
    <div id="optionsContainer" class="options"></div>
    <div id="feedback" class="feedback"></div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="prevStep()">← Назад</button>
      <button class="btn" id="nextScenarioBtn" onclick="nextScenario()" disabled>Далее →</button>
    </div>
  </div>

  <!-- Шаг 9: Результаты -->
  <div class="step" data-step="8">
    <h2>🎉 ЭкоБот обучен!</h2>
    <div class="score-display">
      <div>Твой результат:</div>
      <div class="score" id="finalScore">0 / 5</div>
      <div id="scoreMessage"></div>
    </div>
    <div class="final-message">
      <h3>🤖 ЭкоБот запомнил:</h3>
      <ul id="learnedRules" style="list-style: none; padding: 0; line-height: 2;"></ul>
    </div>
    <div class="situation-box">
      <strong>💭 Подумай:</strong> Какие из этих правил ты уже применяешь в своём общении в сети? 
      Какие хочется начать применять?
    </div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="restartLesson()">🔄 Пройти заново</button>
      <button class="btn" onclick="testBot()">Протестировать бота →</button>
    </div>
  </div>

  <!-- Шаг 10: Тест бота -->
  <div class="step" data-step="9">
    <h2>🧪 Тестируем ЭкоБота</h2>
    <p style="margin-bottom: 15px;">Посмотри, как ЭкоБот отвечает на новые ситуации, используя выученные правила!</p>
    <div class="chat-container" id="testChat"></div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="prevStep()">← Назад</button>
      <button class="btn" onclick="finishLesson()">Завершить урок ✓</button>
    </div>
  </div>

  <!-- Шаг 11: Финал -->
  <div class="step" data-step="10">
    <h2>🏆 Урок завершён!</h2>
    <div class="score-display">
      <div style="font-size: 3em;">🌟</div>
      <h3 style="margin: 15px 0;">Молодец!</h3>
      <p>Ты создал ЭкоБота и изучил правила экологического общения в сети</p>
    </div>
    <div class="final-message">
      <h3>📌 Что ты узнал:</h3>
      <ul style="list-style: none; padding: 0; line-height: 2;">
        <li>✅ Что такое экологическое общение</li>
        <li>✅ 5 основных правил экологичного общения</li>
        <li>✅ Как создавать и обучать чат-бота</li>
        <li>✅ Как применять правила в реальных ситуациях</li>
      </ul>
    </div>
    <div class="situation-box">
      <strong>🏠 Домашнее задание:</strong> В течение недели отслеживай своё общение в сети. 
      Замечай моменты, когда ты применяешь (или мог бы применить) правила экологического общения. 
      Запиши 2-3 примера в тетрадь.
    </div>
    <div class="nav-buttons">
      <button class="btn btn-secondary" onclick="restartLesson()">🔄 Начать заново</button>
    </div>
  </div>
</div>

<script>
  const scenarios = [
    {
      title: "Ситуация 1: Грубость в чате",
      situation: "В школьном чате один ученик написал другому: «Ты вообще тупой, что ли?»",
      messages: [
        { type: 'user', name: 'Максим', text: 'Ты вообще тупой, что ли?' },
        { type: 'system', text: 'Как должен ответить ЭкоБот?' }
      ],
      options: [
        { text: '«Максим, такое общение недопустимо. Давай выражать мысли без оскорблений»', correct: true, explanation: '✅ Отлично! Бот остановил грубость, но сделал это спокойно и конструктивно, используя правило уважения.' },
        { text: '«Сам ты тупой! Не пиши такое!»', correct: false, explanation: '❌ Бот не должен отвечать грубостью на грубость. Это нарушает правило уважения.' },
        { text: '(молчит и не отвечает)', correct: false, explanation: '❌ Молчание — это не решение. Бот должен помогать поддерживать экологичную атмосферу.' }
      ],
      rule: "🤝 Останавливать грубость спокойно и уважительно"
    },
    {
      title: "Ситуация 2: Личная информация",
      situation: "Подруга прислала тебе в личку свой домашний адрес и попросила никому не говорить. Другой знакомый спрашивает: «А где она живёт?»",
      messages: [
        { type: 'user', name: 'Знакомый', text: 'Привет! А где живёт Аня? Можешь сказать?' },
        { type: 'system', text: 'Как должен ответить ЭкоБот?' }
      ],
      options: [
        { text: '«Извини, но я не могу делиться личной информацией без разрешения»', correct: true, explanation: '✅ Верно! Бот защитил приватность друга и вежливо объяснил причину.' },
        { text: '«Она живёт на улице Ленина, дом 5»', correct: false, explanation: '❌ Нельзя распространять личную информацию без разрешения — это нарушение приватности.' },
        { text: '«А тебе зачем? Расскажи сначала про себя»', correct: false, explanation: '❌ Это уклончивый ответ, но он не защищает приватность. Лучше честно сказать, что не делишься такой информацией.' }
      ],
      rule: "🔒 Защищать личную информацию — свою и других"
    },
    {
      title: "Ситуация 3: Конфликт между друзьями",
      situation: "Два друга поссорились в общем чате и обвиняют друг друга. Эмоции накаляются.",
      messages: [
        { type: 'user', name: 'Дима', text: 'Это всё из-за тебя! Ты всегда всё портишь!' },
        { type: 'user', name: 'Кирилл', text: 'Сам виноват! Не лезь ко мне!' },
        { type: 'system', text: 'Как должен ответить ЭкоБот?' }
      ],
      options: [
        { text: '«Ребята, давайте успокоимся. Давайте каждый расскажет, что его расстроило, без обвинений»', correct: true, explanation: '✅ Превосходно! Бот предложил конструктивное решение и помог перевести конфликт в диалог.' },
        { text: '«Дима, ты прав, это Кирилл виноват»', correct: false, explanation: '❌ Бот не должен принимать чью-то сторону. Это только усугубит конфликт.' },
        { text: '«Хватит ругаться! Все свободны из чата!»', correct: false, explanation: '❌ Агрессивное решение проблемы. Бот должен помогать мирить, а не угрожать.' }
      ],
      rule: "🕊️ Помогать разрешать конфликты конструктивно"
    },
    {
      title: "Ситуация 4: Поддержка друга",
      situation: "Подруга написала, что у неё не получилось выступление на конкурсе. Она расстроена.",
      messages: [
        { type: 'user', name: 'Лена', text: 'У меня совсем не получилось выступление... Я так старалась, но всё равно плохо вышло 😢' },
        { type: 'system', text: 'Как должен ответить ЭкоБот?' }
      ],
      options: [
        { text: '«Лена, мне жаль, что ты расстроена. Ты большая молодец, что решилась участвовать! В следующий раз обязательно получится 💚»', correct: true, explanation: '✅ Отлично! Бот проявил эмпатию, поддержал и дал позитивный настрой.' },
        { text: '«Ну и что, бывает и хуже»', correct: false, explanation: '❌ Это обесценивает чувства человека. Так говорить нельзя — это неэкологично.' },
        { text: '«Да ладно, забудь, не парься»', correct: false, explanation: '❌ Такие слова обесценивают переживания. Лучше проявить понимание и поддержать.' }
      ],
      rule: "😊 Поддерживать и проявлять эмпатию"
    },
    {
      title: "Ситуация 5: Непонимание в переписке",
      situation: "Ты написал другу, но он ответил резко. Возможно, он неправильно понял твоё сообщение или у него плохой день.",
      messages: [
        { type: 'user', name: 'Ты', text: 'Привет! Как насчёт встречи в субботу?' },
        { type: 'user', name: 'Артём', text: 'Отстань со своими встречами!' },
        { type: 'system', text: 'Как должен ответить ЭкоБот?' }
      ],
      options: [
        { text: '«Похоже, я тебя задел. Извини, если что не так. Может, поговорим позже?»', correct: true, explanation: '✅ Правильно! Бот использовал «Я-сообщение», проявил внимание и дал время.' },
        { text: '«Чего ты такой злой? Сам написал!»', correct: false, explanation: '❌ Это ответ агрессией на агрессию. Конфликт только усилится.' },
        { text: '(удалить друга из контактов)', correct: false, explanation: '❌ Поспешные решения — не выход. Сначала стоит понять, что произошло.' }
      ],
      rule: "💬 Использовать Я-сообщения и внимательность"
    }
  ];

  let currentStep = 0;
  let currentScenario = 0;
  let score = 0;
  let learnedRules = [];
  const totalSteps = 11;

  function updateProgress() {
    const progress = ((currentStep + 1) / totalSteps) * 100;
    document.getElementById('progressFill').style.width = progress + '%';
    
    const indicator = document.getElementById('stepIndicator');
    indicator.innerHTML = '';
    for (let i = 0; i < 7; i++) {
      const dot = document.createElement('div');
      dot.className = 'dot';
      if (i === Math.min(Math.floor(currentStep / 1.5), 6)) dot.classList.add('active');
      else if (i < Math.floor(currentStep / 1.5)) dot.classList.add('completed');
      indicator.appendChild(dot);
    }
  }

  function showStep(step) {
    document.querySelectorAll('.step').forEach(s => s.classList.remove('active'));
    document.querySelector(`[data-step="${step}"]`).classList.add('active');
    currentStep = step;
    updateProgress();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function nextStep() { showStep(currentStep + 1); }
  function prevStep() { showStep(currentStep - 1); }

  function loadScenario() {
    const s = scenarios[currentScenario];
    document.getElementById('scenarioTitle').textContent = `📝 ${s.title}`;
    
    const chat = document.getElementById('chatContainer');
    chat.innerHTML = '';
    
    s.messages.forEach((msg, idx) => {
      setTimeout(() => {
        addMessage(msg, chat);
      }, idx * 500);
    });
    
    setTimeout(() => {
      const optionsContainer = document.getElementById('optionsContainer');
      optionsContainer.innerHTML = '<p style="margin-bottom:10px;color:#4a5568;"><strong>Выбери ответ ЭкоБота:</strong></p>';
      
      s.options.forEach((opt, idx) => {
        const btn = document.createElement('button');
        btn.className = 'option';
        btn.textContent = opt.text;
        btn.onclick = () => selectOption(idx);
        optionsContainer.appendChild(btn);
      });
    }, s.messages.length * 500 + 300);
    
    document.getElementById('feedback').className = 'feedback';
    document.getElementById('nextScenarioBtn').disabled = true;
  }

  function addMessage(msg, container) {
    const div = document.createElement('div');
    div.className = `message ${msg.type === 'user' ? 'user' : 'bot'}`;
    
    if (msg.type === 'system') {
      div.innerHTML = `<div class="message-bubble" style="background:#fef3c7;border:1px solid #fbbf24;color:#92400e;"><strong>${msg.text}</strong></div>`;
    } else {
      div.innerHTML = `
        <div class="avatar ${msg.type === 'user' ? 'user-avatar' : 'bot-avatar'}">
          ${msg.type === 'user' ? '👤' : '🤖'}
        </div>
        <div class="message-bubble">
          ${msg.name ? `<strong>${msg.name}:</strong> ` : ''}${msg.text}
        </div>
      `;
    }
    container.appendChild(div);
    container.scrollTop = container.scrollHeight;
  }

  function selectOption(idx) {
    const s = scenarios[currentScenario];
    const opt = s.options[idx];
    const options = document.querySelectorAll('#optionsContainer .option');
    
    options.forEach((o, i) => {
      o.disabled = true;
      if (s.options[i].correct) o.classList.add('correct');
      else if (i === idx) o.classList.add('wrong');
    });
    
    const feedback = document.getElementById('feedback');
    feedback.textContent = opt.explanation;
    feedback.className = `feedback show ${opt.correct ? 'success' : 'error'}`;
    
    if (opt.correct) {
      score++;
      learnedRules.push(s.rule);
      setTimeout(() => {
        addMessage({
          type: 'bot',
          name: 'ЭкоБот',
          text: s.options.find(o => o.correct).text
        }, document.getElementById('chatContainer'));
      }, 500);
    }
    
    document.getElementById('nextScenarioBtn').disabled = false;
  }

  function nextScenario() {
    currentScenario++;
    if (currentScenario < scenarios.length) {
      loadScenario();
    } else {
      showResults();
    }
  }

  function showResults() {
    showStep(8);
    document.getElementById('finalScore').textContent = `${score} / ${scenarios.length}`;
    
    let msg = '';
    if (score === 5) msg = '🌟 Превосходно! ЭкоБот идеально обучен!';
    else if (score >= 3) msg = '👍 Хорошо! ЭкоБот усвоил основные правила.';
    else msg = '💪 Неплохо! Попробуй ещё раз, чтобы улучшить результат.';
    document.getElementById('scoreMessage').textContent = msg;
    
    const rulesList = document.getElementById('learnedRules');
    rulesList.innerHTML = '';
    if (learnedRules.length === 0) {
      rulesList.innerHTML = '<li>Бот пока не усвоил правила. Попробуй ещё раз!</li>';
    } else {
      learnedRules.forEach(r => {
        const li = document.createElement('li');
        li.textContent = r;
        li.style.marginBottom = '8px';
        rulesList.appendChild(li);
      });
    }
  }

  function testBot() {
    showStep(9);
    const testChat = document.getElementById('testChat');
    testChat.innerHTML = '';
    
    const testMessages = [
      { type: 'user', name: 'Новичок', text: 'Привет всем! Я тут новенький 👋' },
      { type: 'bot', name: 'ЭкоБот', text: 'Привет! Добро пожаловать! Рады видеть тебя в нашем чате 🌿' },
      { type: 'user', name: 'Катя', text: 'А можно спросить, где живёт Маша?' },
      { type: 'bot', name: 'ЭкоБот', text: 'Извини, но я не делюсь личной информацией без разрешения. Это важно для безопасности 🔒' },
      { type: 'user', name: 'Вова', text: 'У меня ничего не получается сегодня...' },
      { type: 'bot', name: 'ЭкоБот', text: 'Вова, мне жаль, что тебе тяжело. Ты молодец, что делишься. Всё наладится 💚' },
      { type: 'user', name: 'Денис', text: 'Да вы все тут идиоты!' },
      { type: 'bot', name: 'ЭкоБот', text: 'Денис, давай общаться уважительно. Если что-то не так — расскажи, что тебя беспокоит 🤝' }
    ];
    
    testMessages.forEach((msg, idx) => {
      setTimeout(() => {
        addMessage(msg, testChat);
      }, idx * 800);
    });
  }

  function finishLesson() {
    showStep(10);
  }

  function restartLesson() {
    currentStep = 0;
    currentScenario = 0;
    score = 0;
    learnedRules = [];
    showStep(0);
  }

  // Обработка шага со сценариями
  const originalShowStep = showStep;
  showStep = function(step) {
    if (step === 3) {
      currentScenario = 0;
      document.querySelectorAll('.step').forEach(s => s.classList.remove('active'));
      document.querySelector(`[data-step="${step}"]`).classList.add('active');
      currentStep = step;
      updateProgress();
      loadScenario();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    } else {
      originalShowStep(step);
    }
  };

  // Инициализация
  updateProgress();
</script>
