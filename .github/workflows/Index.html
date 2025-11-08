<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>แบบทดสอบบุคลิกภาพฮอกวอร์ต และสายงานที่เข้ากับเรา</title>
    
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* **นำเข้าฟอนต์ Maitree (Serif) และ Kanit (Sans-serif) ภาษาไทย** */
        @import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500&family=Maitree:wght@600;700&display=swap');
        
        body {
            font-family: 'Kanit', sans-serif;
            /* พื้นหลังสีเข้มสไตล์เวทมนตร์ */
            background-color: #0d1117;
            background-image: linear-gradient(180deg, #161b22 0%, #0d1117 100%);
            color: #e2e8f0;
            min-height: 100vh;
        }
        
        /* ใช้ฟอนต์ Maitree สำหรับส่วนหัวและชื่อบ้าน */
        .font-magic {
            font-family: 'Maitree', serif;
        }
        
        /* สีประจำบ้าน */
        .gryffindor { color: #ef4444; } /* แดง */
        .hufflepuff { color: #facc15; } /* เหลือง */
        .ravenclaw { color: #3b82f6; } /* น้ำเงิน */
        .slytherin { color: #22c55e; } /* เขียว */

        .card-container {
            background: #161b22; 
            border: 1px solid #30363d;
            border-radius: 0.75rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5); 
            /* แอนิเมชัน Fade-in */
            opacity: 0;
            animation: fadeIn 0.5s ease-out forwards;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        #start-container-2 { animation-delay: 0.2s; }

        .answer-btn {
            transition: all 0.3s ease;
            background-color: #581c87; /* ม่วงเข้ม */
            border: 1px solid #7e22ce;
        }
        .answer-btn:hover {
            transform: translateY(-3px);
            background-color: #7e22ce; /* ม่วงอ่อนลง */
            box-shadow: 0 4px 15px rgba(126, 34, 206, 0.4);
        }
        
        .start-btn {
             transition: all 0.3s ease;
        }
        .start-btn:hover {
            transform: scale(1.05);
        }
        
        /* CSS สำหรับ Loading Spinner */
        .spinner {
            border: 4px solid rgba(255, 255, 255, 0.3);
            border-top: 4px solid #facc15;
            border-radius: 50%;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
            margin: 0 auto;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="text-gray-200 flex items-center justify-center min-h-screen p-4">

    <div class="w-full max-w-2xl mx-auto">

        <!-- หน้าเริ่มต้น -->
        <div id="start-container" class="space-y-6">
            <!-- Card 1: Title -->
            <div class="card-container p-6 md:p-8 text-center">
                <p class="text-lg text-gray-400 mb-2">หมวกคัดสรรกำลังรอคุณอยู่...</p>
                <h1 class="font-magic text-2xl md:text-3xl font-bold text-yellow-400">
                    ✨ แบบทดสอบบุคลิกภาพฮอกวอร์ต ✨
                </h1>
            </div>
            
            <!-- Card 2: Description & Button -->
            <div id="start-container-2" class="card-container p-6 md:p-8 text-center">
                <p class="text-lg text-gray-300 mb-8">
                    ค้นหาบ้านที่แท้จริงของคุณ
                    และสายงานมักเกิ้ลที่เข้ากัน
                    
                </p>
                
                <button id="start-btn" class="start-btn w-full bg-yellow-500 hover:bg-yellow-400 text-gray-900 font-bold py-3 px-8 rounded-lg text-xl shadow-lg">
                    เริ่มทำแบบทดสอบ!
                </button>
            </div>
            
        </div>

        <!-- หน้าคำถาม (Quiz) -->
        <div id="quiz-container" class="card-container p-6 md:p-10 hidden">
            <h2 class="font-magic text-2xl md:text-3xl font-bold text-center text-yellow-400 mb-6">คำถามคัดสรร</h2>
            
            <div id="question-area">
                <p id="question-text" class="text-xl md:text-2xl font-semibold mb-6 text-center text-white"></p>
                <div id="answer-buttons" class="grid grid-cols-1 gap-4">
                    <!-- ปุ่มคำตอบจะถูกสร้างด้วย JavaScript -->
                </div>
            </div>
            
            <!-- แถบความคืบหน้า -->
            <div class="w-full bg-gray-700 rounded-full h-2.5 mt-8">
                <div id="progress-bar" class="bg-yellow-500 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
        </div>

        <!-- หน้าผลลัพธ์ -->
        <div id="result-container" class="card-container p-6 md:p-10 text-center hidden">
            <h2 class="font-magic text-xl font-semibold text-gray-400 mb-2">ยินดีด้วย! บ้านของคุณคือ...</h2>
            
            <div id="house-symbol" class="text-7xl md:text-9xl my-4"></div>
            <h1 id="house-name" class="font-magic text-4xl md:text-5xl font-bold mb-4"></h1>
            <p id="house-description" class="text-lg text-gray-300 mb-6"></p>

            <!-- คำแนะนำอาชีพหลัก -->
            <div class="border-t border-gray-700 pt-6">
                <h3 class="font-magic text-2xl font-bold text-yellow-400 mb-4">สายงานมักเกิ้ลที่เหมาะกับคุณ</h3>
                <ul id="career-list" class="list-none space-y-2 text-lg text-left w-fit mx-auto">
                    <!-- รายการอาชีพหลัก -->
                </ul>
            </div>

            <!-- คำแนะนำอาชีพเพิ่มเติมจาก Gemini -->
            <div class="border-t border-gray-700 pt-6 mt-6">
                <button id="gemini-suggestion-btn" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded-lg transition duration-300 w-full">
                    ✨ รับคำแนะนำสายงานมักเกิ้ลเพิ่มเติมจาก Gemini ✨
                </button>
                
                <div id="loading-message" class="hidden text-center mt-4 space-y-2">
                    <div class="spinner"></div>
                    <p class="text-sm text-gray-400">หมวกคัดสรรกำลังวิเคราะห์ข้อมูลเชิงลึก...</p>
                </div>
                
                <div id="extended-career-output" class="text-left mt-4 hidden">
                    <h4 class="font-magic text-xl font-semibold text-blue-400 mb-3">คำแนะนำเชิงลึก (จาก Gemini)</h4>
                    <ul id="extended-career-list" class="list-none space-y-3 text-sm text-gray-300">
                        <!-- รายการอาชีพเพิ่มเติม -->
                    </ul>
                </div>
            </div>

            <!-- คติพจน์ประจำบ้านจาก Gemini -->
            <div class="border-t border-gray-700 pt-6 mt-6">
                 <h3 class="font-magic text-2xl font-bold text-yellow-400 mb-4">คติพจน์ประจำบ้านของคุณ</h3>
                 <div id="motto-output" class="text-xl italic font-light text-center p-4 bg-gray-800 rounded-lg shadow-inner">
                     <p id="motto-text" class="text-gray-400">คลิกปุ่มด้านล่างเพื่อสร้างคติพจน์ส่วนตัวของคุณ!</p>
                 </div>
                 <button id="gemini-motto-btn" class="mt-4 bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-4 rounded-lg transition duration-300 w-full">
                    ✨ สร้างคติพจน์เวทมนตร์จาก Gemini ✨
                </button>
            </div>
            
            <button id="reset-btn" class="mt-8 bg-yellow-500 hover:bg-yellow-400 text-gray-900 font-bold py-3 px-6 rounded-lg transition duration-300 w-full md:w-auto">
                กลับไปหน้าแรก
            </button>
        </div>
    </div>

    <script>
        // --- การกำหนดค่า Gemini API ---
        const apiKey = "" // API Key ถูกกำหนดให้ใช้งานในสภาพแวดล้อมนี้
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

        // --- คำถามและคำตอบ ---
        const questions = [
            {
                // Q1: Confronting a Moral Dilemma
                question: "คุณพบว่าเพื่อนสนิทกำลังทำสิ่งที่ 'ผิดศีลธรรม' อย่างร้ายแรง คุณจะ...",
                answers: [
                    { text: "พยายามคุยกับเขาเพื่อ 'โน้มน้าว' ให้เปลี่ยนใจ หากไม่สำเร็จก็พร้อมที่จะเปิดโปงความจริง", house: "gryffindor" },
                    { text: "ลังเลใจอย่างมาก แต่สุดท้ายจะเลือก 'เงียบ' เพราะไม่อยากทำลายความสัมพันธ์หรือสร้างความเดือดร้อน", house: "hufflepuff" },
                    { text: "วิเคราะห์สถานการณ์อย่างรอบคอบ 'ว่าอะไรคือผลลัพธ์ที่ดีที่สุด' และจะดำเนินการตามนั้น", house: "ravenclaw" },
                    { text: "มองหา 'โอกาส' จากสถานการณ์นั้นเพื่อประโยชน์ของตัวเอง หรือใช้มันเป็นเครื่องต่อรอง", house: "slytherin" }
                ]
            },
            {
                // Q2: The Value of Knowledge
                question: "หากคุณมีโอกาสได้ครอบครอง 'ความรู้ที่อันตราย' แต่ทรงพลัง คุณจะทำอย่างไร?",
                answers: [
                    { text: "ศึกษาและทำความเข้าใจมันอย่างลึกซึ้ง เพื่อควบคุมและใช้มันให้เกิดประโยชน์ (อย่างระมัดระวัง)", house: "ravenclaw" },
                    { text: "ปฏิเสธที่จะครอบครอง เพราะกลัวว่าจะใช้มันในทางที่ผิด หรือเป็นภัยต่อผู้อื่น", house: "hufflepuff" },
                    { text: "ครอบครองมัน และเตรียมพร้อมที่จะใช้มันเพื่อปกป้องสิ่งที่ตนเองเชื่อมั่น หากจำเป็น", house: "gryffindor" },
                    { text: "ครอบครองมัน และซ่อนไว้เป็นความลับ เพื่อใช้เป็น 'ไพ่ตาย' เมื่อถึงเวลาที่เหมาะสม", house: "slytherin" }
                ]
            },
            {
                // Q3: Reaction to Injustice (Personal vs. Systemic)
                question: "เมื่อเห็นความอยุติธรรมเกิดขึ้นกับคน 'แปลกหน้า' คุณจะ...",
                answers: [
                    { text: "ลุกขึ้นมา 'ต่อสู้' เพื่อพวกเขา แม้จะต้องเผชิญหน้ากับอำนาจที่ใหญ่กว่า", house: "gryffindor" },
                    { text: "รู้สึกเสียใจและ 'เห็นใจ' แต่ส่วนใหญ่ทำได้แค่ภาวนาหรือให้กำลังใจในใจ", house: "hufflepuff" },
                    { text: "พยายามทำความเข้าใจ 'ระบบ' ที่ทำให้เกิดความอยุติธรรมนั้น และคิดหาวิธีแก้ไขระยะยาว", house: "ravenclaw" },
                    { text: "ไม่เข้าไปยุ่ง เว้นแต่ว่าความอยุติธรรมนั้นจะส่งผลกระทบโดยตรงต่อผลประโยชน์ของคุณ", house: "slytherin" }
                ]
            },
            {
                // Q4: The Nature of Success
                question: "คุณเชื่อว่า 'ความสำเร็จที่แท้จริง' เกิดขึ้นได้อย่างไร?",
                answers: [
                    { text: "จากการทำงานหนัก ความมุ่งมั่น และความร่วมมือกับผู้อื่น", house: "hufflepuff" },
                    { text: "จากสติปัญญา การวางแผนที่เฉียบคม และความสามารถในการปรับตัว", house: "ravenclaw" },
                    { text: "จากการกล้าเสี่ยง ความเด็ดเดี่ยว และการเอาชนะอุปสรรคอย่างไม่ย่อท้อ", house: "gryffindor" },
                    { text: "จากการรู้ว่าใครคือพันธมิตร ใครคือศัตรู และการใช้ทรัพยากรที่มีอย่างมีประสิทธิภาพ", house: "slytherin" }
                ]
            },
            {
                // Q5: Leading vs. Following
                question: "ในสถานการณ์ที่ไม่มีผู้นำ คุณมักจะ...",
                answers: [
                    { text: "ก้าวขึ้นมานำทันที ด้วยความมั่นใจและวิสัยทัศน์ที่ชัดเจน", house: "gryffindor" },
                    { text: "รอให้คนอื่นนำก่อน และพร้อมสนับสนุนอย่างเต็มที่จากเบื้องหลัง", house: "hufflepuff" },
                    { text: "เสนอแนวคิดและข้อมูลเพื่อช่วยให้กลุ่มตัดสินใจเลือกผู้นำหรือทิศทาง", house: "ravenclaw" },
                    { text: "สังเกตการณ์สถานการณ์และประเมินว่าการเป็นผู้นำจะเป็นประโยชน์กับคุณหรือไม่", house: "slytherin" }
                ]
            },
            {
                // Q6: Source of Personal Strength
                question: "พลังหรือความเข้มแข็งภายในของคุณมาจากสิ่งใด?",
                answers: [
                    { text: "ความสามารถในการเรียนรู้และแก้ปัญหาที่ซับซ้อน", house: "ravenclaw" },
                    { text: "ความแน่วแน่และไม่ย่อท้อต่ออุปสรรค", house: "gryffindor" },
                    { text: "ความผูกพันกับผู้อื่น และความสามารถในการเป็นที่พึ่งพา", house: "hufflepuff" },
                    { text: "ความทะเยอทะยานและเป้าหมายส่วนตัวที่ชัดเจน", house: "slytherin" }
                ]
            },
            {
                // Q7: Test of Principles
                question: "สถานการณ์ไหนที่จะ 'ทดสอบ' หลักการของคุณมากที่สุด และอาจทำให้คุณยอมหักหลังอุดมการณ์ของตัวเอง?",
                answers: [
                    { text: "เมื่อเป้าหมายที่สำคัญที่สุดกำลังจะสำเร็จ ขาดแค่การ 'บิดเบือน' กฎเล็กน้อย", house: "slytherin" },
                    { text: "เมื่อการ 'สู้' เพื่อความถูกต้อง อาจหมายถึงการทำร้ายจิตใจเพื่อนสนิท", house: "gryffindor" },
                    { text: "เมื่อการ 'พูดความจริง' จะทำลายความสามัคคีของกลุ่มและทำให้ทุกคนแตกแยก", house: "hufflepuff" },
                    { text: "เมื่อการ 'ยอมรับว่าตัวเองผิด' อาจหมายถึงการละทิ้งทฤษฎีที่คุณสร้างมาทั้งชีวิต", house: "ravenclaw" }
                ]
            }
        ];

        // --- ข้อมูลบ้านและอาชีพที่แนะนำ ---
        const houseData = {
            gryffindor: {
                name: "กริฟฟินดอร์",
                symbol: "🦁",
                className: "gryffindor",
                description: "คุณมีความกล้าหาญ, มุ่งมั่น, รักพวกพ้อง และยึดมั่นในความถูกต้อง คุณไม่กลัวที่จะลุกขึ้นสู้เพื่อสิ่งที่เชื่อ และพร้อมที่จะเป็นผู้นำเมื่อถึงเวลา",
                careers: [
                    "ผู้ประกอบการ (Entrepreneur)",
                    "ผู้นำองค์กร / ผู้บริหาร",
                    "ตำรวจ / ทหาร / นักดับเพลิง",
                    "นักกีฬาอาชีพ / โค้ช",
                    "นักการเมือง (สายอุดมการณ์)"
                ]
            },
            hufflepuff: {
                name: "ฮัฟเฟิลพัฟ",
                symbol: "🦡",
                className: "hufflepuff",
                description: "คุณเป็นคนขยัน, ซื่อสัตย์, อดทน และให้ความสำคัญกับความยุติธรรม คุณคือหัวใจของทีม ทำงานหนักอยู่เบื้องหลัง และเป็นเพื่อนที่ทุกคนไว้วางใจ",
                careers: [
                    "ฝ่ายบุคคล (HR)",
                    "ครู / อาจารย์ / ที่ปรึกษา",
                    "นักสังคมสงเคราะห์ / NGO",
                    "พยาบาล / บุคลากรทางการแพทย์",
                    "สัตวแพทย์ / นักอนุรักษ์"
                ]
            },
            ravenclaw: {
                name: "เรเวนคลอ",
                symbol: "🦅",
                className: "ravenclaw",
                description: "คุณเป็นคนฉลาด, มีสติปัญญา, ใฝ่รู้ และมีความคิดสร้างสรรค์ คุณรักการเรียนรู้สิ่งใหม่ๆ มองโลกตามความเป็นจริง และมักมีไอเดียที่ไม่เหมือนใคร",
                careers: [
                    "นักวิทยาศาสตร์ / นักวิจัย",
                    "โปรแกรมเมอร์ / นักพัฒนาซอฟต์แวร์",
                    "นักเขียน / นักข่าว / บรรณาธิการ",
                    "ศิลปิน / นักออกแบบ / สถาปนิก",
                    "นักวิเคราะห์ข้อมูล / นักวางแผนกลยุทธ์"
                ]
            },
            slytherin: {
                name: "สลิธีริน",
                symbol: "🐍",
                className: "slytherin",
                description: "คุณเป็นคนทะเยอทะยาน, มีไหวพริบ, มุ่งมั่นสู่เป้าหมาย และมีความเป็นผู้นำสูง คุณฉลาดในการวางแผนและรู้ว่าจะทำอย่างไรให้ตัวเองไปถึงจุดสูงสุด",
                careers: [
                    "นักการตลาด / นักกลยุทธ์ธุรกิจ",
                    "ทนายความ / อัยการ",
                    "นักการเมือง (สายกลยุทธ์)",
                    "CEO / ผู้บริหารระดับสูง",
                    "นักลงทุน / วาณิชธนากร (Investment Banker)"
                ]
            }
        };

        // --- องค์ประกอบ DOM ---
        const startContainer = document.getElementById('start-container');
        const quizContainer = document.getElementById('quiz-container');
        const resultContainer = document.getElementById('result-container');
        
        const startBtn = document.getElementById('start-btn');
        const resetBtn = document.getElementById('reset-btn');
        
        const questionText = document.getElementById('question-text');
        const answerButtons = document.getElementById('answer-buttons');
        const progressBar = document.getElementById('progress-bar');
        
        const houseSymbol = document.getElementById('house-symbol');
        const houseName = document.getElementById('house-name');
        const houseDescription = document.getElementById('house-description');
        const careerList = document.getElementById('career-list');

        // องค์ประกอบ Gemini
        const geminiSuggestionBtn = document.getElementById('gemini-suggestion-btn');
        const geminiMottoBtn = document.getElementById('gemini-motto-btn');
        const loadingMessage = document.getElementById('loading-message');
        const extendedCareerOutput = document.getElementById('extended-career-output');
        const extendedCareerList = document.getElementById('extended-career-list');
        const mottoText = document.getElementById('motto-text');

        // --- สถานะ (State) ---
        let currentQuestionIndex = 0;
        let scores = {
            gryffindor: 0,
            hufflepuff: 0,
            ravenclaw: 0,
            slytherin: 0
        };
        let resultHouseName = '';
        
        // --- ฟังก์ชันช่วยเหลือ ---
        
        /**
         * ฟังก์ชัน Fetch พร้อม Exponential Backoff เพื่อจัดการการจำกัดอัตราการเรียกใช้ API
         */
        async function exponentialBackoffFetch(url, options, maxRetries = 5) {
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (response.ok) {
                        return response;
                    }
                    if (response.status === 429 || response.status >= 500) {
                        // ลองใหม่สำหรับข้อจำกัดอัตราหรือข้อผิดพลาดของเซิร์ฟเวอร์
                        throw new Error(`Server error: ${response.status}`);
                    }
                    // สำหรับข้อผิดพลาดอื่นๆ ให้หยุดและส่ง Error
                    const errorJson = await response.json();
                    throw new Error(`API Error: ${response.status} - ${JSON.stringify(errorJson)}`);

                } catch (error) {
                    if (i === maxRetries - 1) {
                        // การลองครั้งสุดท้ายล้มเหลว
                        throw error;
                    }
                    const delay = Math.pow(2, i) * 1000 + Math.random() * 1000;
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
            throw new Error("Exponential backoff failed after max retries.");
        }


        // --- ฟังก์ชันหลัก ---
        
        /**
         * จัดการการแสดง/ซ่อนหน้าจอหลัก
         */
        function showScreen(screenToShow) {
            // ซ่อนคอนเทนเนอร์หลักทั้งหมด
            quizContainer.classList.add('hidden');
            resultContainer.classList.add('hidden');
            startContainer.classList.add('hidden'); 
            
            if (screenToShow === startContainer) {
                startContainer.classList.remove('hidden'); 
                // รีเซ็ตแอนิเมชันสำหรับหน้าเริ่มต้น
                startContainer.querySelectorAll('.card-container').forEach(card => {
                    card.style.opacity = 0;
                    card.style.animation = 'none';
                    card.offsetHeight; 
                    card.style.animation = ''; 
                });
            } else {
                screenToShow.classList.remove('hidden');
            }
        }

        function startQuiz() {
            currentQuestionIndex = 0;
            scores = { gryffindor: 0, hufflepuff: 0, ravenclaw: 0, slytherin: 0 };
            
            // รีเซ็ตสถานะฟีเจอร์ Gemini
            extendedCareerOutput.classList.add('hidden');
            extendedCareerList.innerHTML = '';
            mottoText.innerText = "คลิกปุ่มด้านล่างเพื่อสร้างคติพจน์ส่วนตัวของคุณ!";
            geminiSuggestionBtn.disabled = false;
            geminiMottoBtn.disabled = false;
            
            showScreen(quizContainer);
            showQuestion();
            updateProgressBar();
        }

        function showQuestion() {
            if (currentQuestionIndex === 0) {
                progressBar.style.width = '0%';
            }

            answerButtons.innerHTML = '';
            const question = questions[currentQuestionIndex];
            questionText.innerText = question.question;

            question.answers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('answer-btn', 'w-full', 'text-white', 'font-medium', 'py-3', 'px-4', 'rounded-lg', 'text-left', 'md:text-center');
                button.addEventListener('click', () => selectAnswer(answer.house));
                answerButtons.appendChild(button);
            });
            
            updateProgressBar();
        }

        function selectAnswer(house) {
            scores[house]++;
            currentQuestionIndex++;

            if (currentQuestionIndex < questions.length) {
                showQuestion();
            } else {
                progressBar.style.width = '100%';
                setTimeout(showResult, 300);
            }
        }

        function updateProgressBar() {
            const progressPercentage = ((currentQuestionIndex) / questions.length) * 100;
            progressBar.style.width = `${progressPercentage}%`;
        }

        function showResult() {
            // หาบ้านที่มีคะแนนสูงสุด
            const sortedScores = Object.entries(scores).sort(([, a], [, b]) => b - a);
            resultHouseName = sortedScores[0][0]; 
            
            const data = houseData[resultHouseName];

            houseSymbol.innerText = data.symbol;
            houseName.innerText = data.name;
            houseName.className = `font-magic text-4xl md:text-5xl font-bold mb-4 ${data.className}`;
            houseDescription.innerText = data.description;

            careerList.innerHTML = '';
            data.careers.forEach(career => {
                const li = document.createElement('li');
                li.innerText = `✨ ${career}`;
                careerList.appendChild(li);
            });
            
            showScreen(resultContainer);
        }
        
        // --- การเรียกใช้ Gemini API ---

        async function generateExtendedCareers(houseKey) {
            geminiSuggestionBtn.disabled = true;
            loadingMessage.classList.remove('hidden');
            extendedCareerOutput.classList.add('hidden');
            extendedCareerList.innerHTML = '';

            const data = houseData[houseKey];
            const houseThaiName = data.name;
            const houseCharacteristics = data.description;

            const userQuery = `ฉันได้รับบ้านฮอกวอร์ตชื่อ ${houseThaiName} ซึ่งมีลักษณะคือ "${houseCharacteristics}" กรุณาแนะนำอาชีพสายมักเกิ้ล 3 อาชีพ ที่สอดคล้องกับลักษณะบุคลิกภาพเหล่านี้ และระบุเหตุผลสั้นๆ สำหรับแต่ละอาชีพ โดยต้องเป็นภาษาไทยทั้งหมด`;

            // กำหนดให้ Gemini ส่งผลลัพธ์เป็น JSON ที่มีโครงสร้างชัดเจน
            const payload = {
                contents: [{ parts: [{ text: userQuery }] }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "ARRAY",
                        description: "List of 3 career suggestions",
                        items: {
                            type: "OBJECT",
                            properties: {
                                "careerName": { "type": "STRING", "description": "ชื่ออาชีพ (เช่น นักจิตวิทยาองค์กร)" },
                                "reason": { "type": "STRING", "description": "เหตุผลสั้นๆ ว่าทำไมอาชีพนี้ถึงเข้ากับบุคลิกของบ้าน (เช่น ใช้ความกล้าหาญในการตัดสินใจ)" }
                            },
                            "propertyOrdering": ["careerName", "reason"]
                        }
                    }
                }
            };

            try {
                const response = await exponentialBackoffFetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                const result = await response.json();
                const jsonText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                
                if (jsonText) {
                    const careers = JSON.parse(jsonText);
                    extendedCareerList.innerHTML = ''; // ล้างผลลัพธ์เก่า
                    careers.forEach(career => {
                        const li = document.createElement('li');
                        li.classList.add('border-b', 'border-gray-700', 'pb-2');
                        li.innerHTML = `<span class="font-bold text-blue-300">${career.careerName}</span><br><span class="text-sm">${career.reason}</span>`;
                        extendedCareerList.appendChild(li);
                    });
                    extendedCareerOutput.classList.remove('hidden');
                } else {
                    extendedCareerList.innerHTML = '<li class="text-red-400">เกิดข้อผิดพลาดในการรับข้อมูลสายงาน</li>';
                    extendedCareerOutput.classList.remove('hidden');
                }

            } catch (error) {
                console.error("Gemini Career API Error:", error);
                extendedCareerList.innerHTML = `<li class="text-red-400">เกิดข้อผิดพลาดทางเทคนิค: ${error.message}</li>`;
                extendedCareerOutput.classList.remove('hidden');
            } finally {
                loadingMessage.classList.add('hidden');
                geminiSuggestionBtn.disabled = false;
            }
        }

        async function generateHouseMotto(houseKey) {
            geminiMottoBtn.disabled = true;
            mottoText.innerHTML = '<div class="spinner w-6 h-6 inline-block"></div> กำลังร่ายมนตร์...';
            
            const data = houseData[houseKey];
            const houseThaiName = data.name;
            const houseCharacteristics = data.description;
            
            const systemPrompt = "คุณคือหมวกคัดสรร. จงสร้างคติพจน์ที่สร้างแรงบันดาลใจ สั้นกระชับ และมีพลัง (ไม่เกิน 1 ประโยค) โดยอิงจากบุคลิกภาพของบ้านฮอกวอร์ตที่ได้รับ";
            const userQuery = `ฉันได้รับบ้าน ${houseThaiName} ซึ่งมีลักษณะเด่นคือ: ${houseCharacteristics} กรุณาสร้างคติพจน์เป็นภาษาไทยเท่านั้น`;

            const payload = {
                contents: [{ parts: [{ text: userQuery }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] },
            };

            try {
                const response = await exponentialBackoffFetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                const result = await response.json();
                const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                
                if (text) {
                    mottoText.innerText = text.trim();
                } else {
                    mottoText.innerText = "ไม่สามารถสร้างคติพจน์ได้ กรุณาลองใหม่อีกครั้ง";
                }

            } catch (error) {
                console.error("Gemini Motto API Error:", error);
                mottoText.innerText = "เกิดข้อผิดพลาดทางเทคนิคในการสร้างคติพจน์";
            } finally {
                geminiMottoBtn.disabled = false;
            }
        }


        // --- Event Listeners ---
        startBtn.addEventListener('click', startQuiz);
        resetBtn.addEventListener('click', () => showScreen(startContainer));
        
        // Listener สำหรับปุ่ม Gemini
        geminiSuggestionBtn.addEventListener('click', () => {
            if (resultHouseName) {
                generateExtendedCareers(resultHouseName);
            }
        });
        geminiMottoBtn.addEventListener('click', () => {
            if (resultHouseName) {
                generateHouseMotto(resultHouseName);
            }
        });
        
        // เริ่มต้นแสดงหน้าจอเริ่มต้นเมื่อโหลดหน้าเว็บ
        document.addEventListener('DOMContentLoaded', () => {
            showScreen(startContainer);
        });

    </script>
</body>
</html>

