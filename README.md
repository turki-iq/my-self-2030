<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أهمية مادة الحاسب الآلي</title>
    <style>
        /* تعريف الألوان للوضع الساطع ( الافتراضي ) */
        :root {
            --bg-color: #f4f7f6;
            --container-bg: #ffffff;
            --text-color: #333333;
            --text-muted: #666666;
            --primary-color: #2a75d3;
            --card-bg: #fafafa;
            --card-border: #2a75d3;
            --footer-bg: #f9f9f9;
        }

        /* تعريف الألوان للوضع المظلم */
        [data-theme="dark"] {
            --bg-color: #121212;
            --container-bg: #1e1e1e;
            --text-color: #e0e0e0;
            --text-muted: #a0a0a0;
            --primary-color: #4a90e2;
            --card-bg: #2d2d2d;
            --card-border: #4a90e2;
            --footer-bg: #252525;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            transition: background-color 0.3s, color 0.3s; /* انتقال ناعم بين الأوضاع */
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.8;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 40px auto;
            background: var(--container-bg);
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            position: relative;
        }

        /* زر تغيير الوضع */
        .theme-toggle-btn {
            position: absolute;
            top: 20px;
            left: 20px;
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: bold;
        }

        header {
            text-align: center;
            border-bottom: 3px solid var(--primary-color);
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        header h1 {
            color: var(--primary-color);
            font-size: 2.2rem;
            margin-bottom: 10px;
        }

        header p {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        .importance-section {
            margin-bottom: 40px;
        }

        .card {
            background: var(--card-bg);
            border-right: 5px solid var(--card-border);
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 4px;
            transition: transform 0.2s, background-color 0.3s;
        }

        .card:hover {
            transform: scale(1.02);
        }

        .card h3 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        footer {
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid var(--text-muted);
            text-align: center;
            background: var(--footer-bg);
            border-radius: 8px;
            padding: 20px;
        }

        .student-info {
            font-size: 1.1rem;
            color: var(--text-color);
        }

        .student-info span {
            font-weight: bold;
            color: var(--primary-color);
        }
    </style>
</head>
<body>

    <div class="container">
        <button class="theme-toggle-btn" id="themeToggle">الوضع المظلم 🌙</button>

        <header>
            <h1>أهمية مادة الحاسب الآلي في حياتنا</h1>
            <p>رؤية تعليمية حول دور التقنية في بناء المستقبل</p>
        </header>

        <section class="importance-section">
            <div class="card">
                <h3>1. لغة العصر والمستقبل</h3>
                <p>العالم اليوم يتحول بالكامل إلى الرقمية. فهم الحاسب الآلي لم يعد مجرد مهارة إضافية، بل هو الأساس لكل الوظائف والمجالات المستقبلية.</p>
            </div>

            <div class="card">
                <h3>2. تطوير مهارات التفكير وحل المشكلات</h3>
                <p>دراسة الحاسب، وبخاصة البرمجة والمنطق، تساعد الطالب على تفكيك المشكلات المعقدة إلى أجزاء صغيرة والتعامل معها بذكاء ومنهجية.</p>
            </div>

            <div class="card">
                <h3>3. فتح آفاق المسارات المهنية</h3>
                <p>مجالات مثل الذكاء الاصطناعي، الأمن السيبراني، وتطوير المواقع والبرمجيات، هي الأعلى طلباً في سوق العمل، ومادة الحاسب هي خطوتك الأولى نحوها.</p>
            </div>

            <div class="card">
                <h3>4. زيادة الإنتاجية والإبداع</h3>
                <p>تعلّم أدوات الحاسب يمكّن الطلاب من تنظيم وتدوين أفكارهم، وعمل بحوثهم ومشاريعهم المدرسية والعملية بسرعة وكفاءة عالية.</p>
            </div>
        </section>

        <footer>
            <div class="student-info">
                <p>إعداد الطالب: <span>تركي علي الرفاعي</span></p>
                <p>الصف: <span>ثاني ثانوي</span></p>
            </div>
        </footer>
    </div>

    <script>
        const toggleBtn = document.getElementById('themeToggle');
        
        toggleBtn.addEventListener('click', () => {
            // إذا كان الوضع الحالي ساطع، يحوله مظلم والعكس
            if (document.documentElement.getAttribute('data-theme') === 'dark') {
                document.documentElement.removeAttribute('data-theme');
                toggleBtn.textContent = 'الوضع المظلم 🌙';
            } else {
                document.documentElement.setAttribute('data-theme', 'dark');
                toggleBtn.textContent = 'الوضع الساطع ☀️';
            }
        });
    </script>

</body>
</html>
