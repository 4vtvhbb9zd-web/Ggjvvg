# Ggjvvg
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار البرمجة التفاعلي</title>
    <style>
        :root {
            --light-wood: #f5e8d0;
            --medium-wood: #e0c9a6;
            --dark-wood: #d4b78c;
            --accent-green: #4caf50;
            --accent-red: #f44336;
            --accent-gray: #9e9e9e;
            --text-dark: #5d4037;
            --text-light: #8d6e63;
        }
        
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-wood);
            color: var(--text-dark);
            line-height: 1.6;
            padding: 20px;
            background-image: linear-gradient(to bottom, var(--light-wood), var(--medium-wood));
            min-height: 100vh;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background-color: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            padding: 30px;
            border: 1px solid var(--dark-wood);
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid var(--dark-wood);
        }
        
        h1 {
            color: var(--text-dark);
            margin-bottom: 10px;
            font-size: 2.2rem;
        }
        
        .description {
            color: var(--text-light);
            font-size: 1.1rem;
            margin-bottom: 20px;
        }
        
        .branch-selection {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin: 20px 0;
        }
        
        .branch-btn {
            background-color: var(--medium-wood);
            color: var(--text-dark);
            border: none;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        .branch-btn:hover {
            background-color: var(--dark-wood);
            transform: translateY(-2px);
        }
        
        .branch-btn.active {
            background-color: var(--text-dark);
            color: var(--light-wood);
        }
        
        .quiz-container {
            margin-top: 30px;
        }
        
        .question {
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
            border-right: 4px solid var(--dark-wood);
        }
        
        .question-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .question-number {
            background-color: var(--medium-wood);
            color: var(--text-dark);
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            margin-left: 15px;
        }
        
        .question-text {
            font-size: 1.1rem;
            font-weight: 500;
            flex: 1;
        }
        
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .option {
            padding: 12px 15px;
            background-color: #f9f5f0;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            border: 1px solid var(--medium-wood);
        }
        
        .option:hover {
            background-color: var(--light-wood);
        }
        
        .option.selected {
            background-color: var(--medium-wood);
            border-color: var(--text-light);
        }
        
        .progress-container {
            margin: 30px 0;
            text-align: center;
        }
        
        .progress-title {
            margin-bottom: 15px;
            font-size: 1.2rem;
            color: var(--text-dark);
        }
        
        .progress-circles {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 10px;
        }
        
        .progress-circle {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background-color: var(--accent-gray);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.8rem;
            font-weight: bold;
        }
        
        .progress-circle.correct {
            background-color: var(--accent-green);
        }
        
        .progress-circle.incorrect {
            background-color: var(--accent-red);
        }
        
        .controls {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
        }
        
        button {
            padding: 12px 25px;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .submit-btn {
            background-color: var(--text-dark);
            color: white;
        }
        
        .submit-btn:hover {
            background-color: var(--text-light);
        }
        
        .reset-btn {
            background-color: var(--medium-wood);
            color: var(--text-dark);
        }
        
        .reset-btn:hover {
            background-color: var(--dark-wood);
        }
        
        .result-container {
            display: none;
            text-align: center;
            padding: 30px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            margin-top: 30px;
            border: 2px solid var(--dark-wood);
        }
        
        .result-title {
            color: var(--text-dark);
            margin-bottom: 20px;
            font-size: 1.8rem;
        }
        
        .score {
            font-size: 3rem;
            font-weight: bold;
            color: var(--text-dark);
            margin: 20px 0;
        }
        
        .percentage {
            font-size: 1.5rem;
            color: var(--text-light);
            margin-bottom: 20px;
        }
        
        .details {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .detail-box {
            background-color: #f9f5f0;
            padding: 15px;
            border-radius: 10px;
            min-width: 150px;
            border: 1px solid var(--medium-wood);
        }
        
        .detail-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--text-dark);
        }
        
        .detail-label {
            color: var(--text-light);
            margin-top: 5px;
        }
        
        .quick-info {
            background-color: #f9f5f0;
            border-right: 4px solid var(--dark-wood);
            padding: 15px;
            border-radius: 8px;
            margin: 20px 0;
            font-size: 0.95rem;
            color: var(--text-light);
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            .controls {
                flex-direction: column;
                gap: 10px;
            }
            
            button {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>اختبار البرمجة التفاعلي</h1>
            <p class="description">اختبر معرفتك في البرمجة مع هذا الاختبار التفاعلي الممتع!</p>
            
            <div class="branch-selection">
                <button class="branch-btn" data-branch="1">١</button>
                <button class="branch-btn" data-branch="2">٢</button>
                <button class="branch-btn" data-branch="3">٣</button>
                <button class="branch-btn" data-branch="4">٤</button>
                <button class="branch-btn" data-branch="5">٥</button>
                <button class="branch-btn" data-branch="6">٦</button>
                <button class="branch-btn" data-branch="7">٧</button>
            </div>
        </header>
        
        <div class="quick-info">
            <p>💡 <strong>معلومات سريعة:</strong> البرمجة هي عملية كتابة تعليمات وتوجيه أوامر لجهاز الحاسوب لتنفيذ مهمة معينة.</p>
        </div>
        
        <div class="progress-container">
            <div class="progress-title">تقدم الإجابات:</div>
            <div class="progress-circles" id="progressCircles">
                <!-- سيتم إضافة دوائر التقدم هنا ديناميكيًا -->
            </div>
        </div>
        
        <div class="quiz-container" id="quizContainer">
            <!-- سيتم إضافة الأسئلة هنا ديناميكيًا -->
        </div>
        
        <div class="controls">
            <button class="reset-btn" id="resetBtn">إعادة تعيين</button>
            <button class="submit-btn" id="submitBtn">تصحيح الإجابات</button>
        </div>
        
        <div class="result-container" id="resultContainer">
            <h2 class="result-title">نتيجة الاختبار</h2>
            <div class="score" id="finalScore">0/10</div>
            <div class="percentage" id="percentage">0%</div>
            
            <div class="details">
                <div class="detail-box">
                    <div class="detail-value" id="correctCount">0</div>
                    <div class="detail-label">إجابات صحيحة</div>
                </div>
                <div class="detail-box">
                    <div class="detail-value" id="incorrectCount">0</div>
                    <div class="detail-label">إجابات خاطئة</div>
                </div>
                <div class="detail-box">
                    <div class="detail-value" id="unansweredCount">0</div>
                    <div class="detail-label">لم تُجب بعد</div>
                </div>
            </div>
            
            <button class="reset-btn" id="retryBtn">إعادة المحاولة</button>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // بيانات الأسئلة
            const questions = [
                {
                    question: "ما هي لغة البرمجة المستخدمة في تطوير تطبيقات iOS؟",
                    options: ["Java", "Swift", "Kotlin", "C#"],
                    correctAnswer: 1
                },
                {
                    question: "أي من البيانات التالية يعتبر من أنواع البيانات النصية (String)؟",
                    options: ["123", "'Hello'", "True", "3.14"],
                    correctAnswer: 1
                },
                {
                    question: "ما هو الـ API؟",
                    options: ["لغة برمجة", "واجهة برمجة التطبيقات", "نظام تشغيل", "مكتبة برمجية"],
                    correctAnswer: 1
                },
                {
                    question: "أي من هذه اللغات تُستخدم بشكل أساسي في تطوير الواجهات الأمامية؟",
                    options: ["Python", "HTML/CSS/JavaScript", "C++", "SQL"],
                    correctAnswer: 1
                },
                {
                    question: "ما هي دالة الـ loop المستخدمة للتكرار عبر عناصر مصفوفة في JavaScript؟",
                    options: ["for loop", "while loop", "forEach", "جميع ما سبق"],
                    correctAnswer: 3
                },
                {
                    question: "ما هي طريقة تخزين البيانات المؤقتة في المتصفح؟",
                    options: ["LocalStorage", "SessionStorage", "Cookies", "جميع ما سبق"],
                    correctAnswer: 3
                },
                {
                    question: "ما هي لغة الاستعلامات المستخدمة للتعامل مع قواعد البيانات؟",
                    options: ["HTML", "CSS", "SQL", "Java"],
                    correctAnswer: 2
                },
                {
                    question: "أي من هذه الأدوات تُستخدم للتحكم في الإصدارات (Version Control)؟",
                    options: ["Git", "Node.js", "React", "MongoDB"],
                    correctAnswer: 0
                },
                {
                    question: "ما هو الـ CSS؟",
                    options: ["لغة برمجة", "لغة ترميز", "لغة تنسيق", "إطار عمل"],
                    correctAnswer: 2
                },
                {
                    question: "أي من هذه المكتبات تُستخدم لبناء واجهات المستخدم في JavaScript؟",
                    options: ["React", "Django", "Flask", "Spring"],
                    correctAnswer: 0
                }
            ];

            const quizContainer = document.getElementById('quizContainer');
            const progressCircles = document.getElementById('progressCircles');
            const submitBtn = document.getElementById('submitBtn');
            const resetBtn = document.getElementById('resetBtn');
            const resultContainer = document.getElementById('resultContainer');
            const finalScore = document.getElementById('finalScore');
            const percentage = document.getElementById('percentage');
            const correctCount = document.getElementById('correctCount');
            const incorrectCount = document.getElementById('incorrectCount');
            const unansweredCount = document.getElementById('unansweredCount');
            const retryBtn = document.getElementById('retryBtn');
            const branchBtns = document.querySelectorAll('.branch-btn');
            
            let userAnswers = new Array(questions.length).fill(null);
            let isSubmitted = false;
            let selectedBranch = null;

            // تهيئة الأسئلة ودوائر التقدم
            function initializeQuiz() {
                quizContainer.innerHTML = '';
                progressCircles.innerHTML = '';
                
                questions.forEach((q, index) => {
                    // إنشاء عنصر السؤال
                    const questionElement = document.createElement('div');
                    questionElement.className = 'question';
                    questionElement.innerHTML = `
                        <div class="question-header">
                            <div class="question-number">${index + 1}</div>
                            <div class="question-text">${q.question}</div>
                        </div>
                        <div class="options">
                            ${q.options.map((option, optIndex) => `
                                <div class="option" data-question="${index}" data-option="${optIndex}">
                                    ${option}
                                </div>
                            `).join('')}
                        </div>
                    `;
                    quizContainer.appendChild(questionElement);
                    
                    // إنشاء دائرة التقدم
                    const circle = document.createElement('div');
                    circle.className = 'progress-circle';
                    circle.textContent = index + 1;
                    circle.dataset.question = index;
                    progressCircles.appendChild(circle);
                });
                
                // إضافة مستمعي الأحداث للخيارات
                document.querySelectorAll('.option').forEach(option => {
                    option.addEventListener('click', function() {
                        if (isSubmitted) return;
                        
                        const questionIndex = parseInt(this.dataset.question);
                        const optionIndex = parseInt(this.dataset.option);
                        
                        // إلغاء تحديد الخيارات الأخرى في نفس السؤال
                        document.querySelectorAll(`.option[data-question="${questionIndex}"]`).forEach(opt => {
                            opt.classList.remove('selected');
                        });
                        
                        // تحديد الخيار الحالي
                        this.classList.add('selected');
                        
                        // حفظ الإجابة
                        userAnswers[questionIndex] = optionIndex;
                        
                        // تحديث دائرة التقدم
                        updateProgressCircle(questionIndex, null);
                    });
                });
            }
            
            // تحديث دائرة التقدم
            function updateProgressCircle(questionIndex, isCorrect) {
                const circle = document.querySelector(`.progress-circle[data-question="${questionIndex}"]`);
                
                if (isCorrect === null) {
                    // لم يتم التصحيح بعد
                    circle.classList.remove('correct', 'incorrect');
                } else if (isCorrect) {
                    circle.classList.remove('incorrect');
                    circle.classList.add('correct');
                } else {
                    circle.classList.remove('correct');
                    circle.classList.add('incorrect');
                }
            }
            
            // تصحيح الإجابات
            function submitAnswers() {
                isSubmitted = true;
                let correctAnswers = 0;
                
                questions.forEach((q, index) => {
                    const userAnswer = userAnswers[index];
                    const isCorrect = userAnswer === q.correctAnswer;
                    
                    if (isCorrect) correctAnswers++;
                    
                    // تحديث دوائر التقدم
                    updateProgressCircle(index, isCorrect);
                    
                    // تحديث مظهر الخيارات
                    const options = document.querySelectorAll(`.option[data-question="${index}"]`);
                    options.forEach((option, optIndex) => {
                        if (optIndex === q.correctAnswer) {
                            option.style.backgroundColor = 'rgba(76, 175, 80, 0.2)';
                            option.style.border = '1px solid var(--accent-green)';
                        } else if (optIndex === userAnswer && !isCorrect) {
                            option.style.backgroundColor = 'rgba(244, 67, 54, 0.2)';
                            option.style.border = '1px solid var(--accent-red)';
                        }
                        
                        option.style.cursor = 'default';
                    });
                });
                
                // عرض النتائج
                showResults(correctAnswers);
            }
            
            // عرض النتائج
            function showResults(correctAnswers) {
                const totalQuestions = questions.length;
                const incorrectAnswers = userAnswers.filter((answer, index) => 
                    answer !== null && answer !== questions[index].correctAnswer
                ).length;
                const unanswered = totalQuestions - (correctAnswers + incorrectAnswers);
                const scorePercentage = Math.round((correctAnswers / totalQuestions) * 100);
                
                finalScore.textContent = `${correctAnswers}/${totalQuestions}`;
                percentage.textContent = `${scorePercentage}%`;
                correctCount.textContent = correctAnswers;
                incorrectCount.textContent = incorrectAnswers;
                unansweredCount.textContent = unanswered;
                
                resultContainer.style.display = 'block';
                
                // التمرير إلى النتائج
                resultContainer.scrollIntoView({ behavior: 'smooth' });
            }
            
            // إعادة تعيين الاختبار
            function resetQuiz() {
                userAnswers = new Array(questions.length).fill(null);
                isSubmitted = false;
                
                // إعادة تعيين واجهة المستخدم
                document.querySelectorAll('.option').forEach(option => {
                    option.classList.remove('selected');
                    option.style.backgroundColor = '';
                    option.style.border = '';
                    option.style.cursor = 'pointer';
                });
                
                document.querySelectorAll('.progress-circle').forEach(circle => {
                    circle.classList.remove('correct', 'incorrect');
                });
                
                resultContainer.style.display = 'none';
            }
            
            // اختيار الشعبة
            branchBtns.forEach(btn => {
                btn.addEventListener('click', function() {
                    branchBtns.forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    selectedBranch = this.dataset.branch;
                    
                    // هنا يمكنك تحميل أسئلة مختلفة بناءً على الشعبة المختارة
                    // في هذا المثال، نستخدم نفس الأسئلة لجميع الشعب
                });
            });
            
            // إضافة مستمعي الأحداث للأزرار
            submitBtn.addEventListener('click', submitAnswers);
            resetBtn.addEventListener('click', resetQuiz);
            retryBtn.addEventListener('click', resetQuiz);
            
            // تهيئة الاختبار
            initializeQuiz();
            
            // محاكاة تحديث الصفحة وعرض النتائج (لأغراض العرض)
            setTimeout(() => {
                // هذا فقط لأغراض العرض، في التطبيق الحقيقي سيتم حفظ النتائج في التخزين المحلي
                if (localStorage.getItem('quizResults')) {
                    const results = JSON.parse(localStorage.getItem('quizResults'));
                    userAnswers = results.userAnswers;
                    isSubmitted = true;
                    
                    // تحديث الواجهة بناءً على الإجابات المحفوظة
                    userAnswers.forEach((answer, index) => {
                        if (answer !== null) {
                            const option = document.querySelector(`.option[data-question="${index}"][data-option="${answer}"]`);
                            if (option) {
                                option.classList.add('selected');
                            }
                        }
                    });
                    
                    submitAnswers();
                }
            }, 100);
            
            // حفظ النتائج عند إغلاق الصفحة (لأغراض العرض)
            window.addEventListener('beforeunload', function() {
                if (isSubmitted) {
                    localStorage.setItem('quizResults', JSON.stringify({
                        userAnswers: userAnswers,
                        timestamp: new Date().getTime()
                    }));
                }
            });
        });
    </script>
</body>
</html>
