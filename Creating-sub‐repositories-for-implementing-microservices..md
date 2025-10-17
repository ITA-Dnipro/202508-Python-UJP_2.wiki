<html>
<body>

<hr>
<h2>🔧 Мета</h2>
<p>✅ Створити окремі порожні GitHub-репозиторії для кожного нового сервісу<br>
✅ Підключити їх як <strong>підрепозиторії (submodules)</strong> у основний проєкт<br>
✅ Мати можливість працювати в них локально та пушити зміни окремо</p>
<hr>
<h2>🧭 1. Створи нові репозиторії на GitHub</h2>
<p>На GitHub у своїй організації / акаунті створи порожні репозиторії:</p>
<pre><code>https://github.com/your-org/auth-service.git
https://github.com/your-org/product-service.git
https://github.com/your-org/order-service.git
</code></pre>
<p>(поки що без файлів)</p>
<hr>
<h2>⚙️ 2. Підключи підрепозиторії до основного проєкту</h2>
<p>Перейди у свій головний репозиторій, наприклад <code inline="">myproject</code>:</p>
<pre><code class="language-bash">cd myproject
# Переходимо в основний репозиторій (той, де буде зберігатися все)
</code></pre>
<p>Додаємо кожен новий репозиторій як <strong>submodule</strong> (підрепозиторій):</p>
<pre><code class="language-bash">git submodule add https://github.com/your-org/auth-service.git services/auth
# Додаємо підрепозиторій "auth-service" у теку services/auth всередині головного репозиторію.
# Це створить каталог services/auth, у який буде клоновано репозиторій з GitHub.
# Замість services/ можна вибрати будь-яку структуру.

git submodule add https://github.com/your-org/product-service.git services/product
# Додаємо другий підрепозиторій — "product-service", у свою підпапку.

git submodule add https://github.com/your-org/order-service.git services/order
# Аналогічно — додаємо третій підрепозиторій для order-сервісу.
</code></pre>
<hr>
<h2>🗂️ 3. Зафіксуй зміни в головному репозиторії</h2>
<pre><code class="language-bash">git add .gitmodules services/
# Додаємо зміни у файлі .gitmodules (Git автоматично створює його при додаванні підрепозиторіїв)
# та нові каталоги сервісів.

git commit -m "Added submodules for auth, product, and order services"
# Створюємо коміт, який фіксує підключення нових підрепозиторіїв.
</code></pre>
<hr>
<h2>📦 4. Тепер структура виглядає ось так</h2>
<pre><code>myproject/
├── .gitmodules
├── services/
│   ├── auth/          # Порожній репозиторій auth-service
│   ├── product/       # Порожній репозиторій product-service
│   └── order/         # Порожній репозиторій order-service
└── docker-compose.yml
</code></pre>
<hr>
<h2>🧱 5. Ініціалізація всередині кожного сервісу</h2>
<p>Тепер ти можеш перейти у будь-який підрепозиторій і почати розробку коду.</p>
<pre><code class="language-bash">cd services/auth
# Переходимо у підрепозиторій auth-service

touch manage.py
mkdir auth_app
# Створюємо базові файли або структуру Django-сервісу (якщо потрібно)

git add .
git commit -m "Initial commit: start of auth microservice"
# Фіксуємо перший коміт із початковим кодом у auth-service

git push origin main
# Відправляємо цей коміт у віддалений репозиторій на GitHub
</code></pre>
<p>Аналогічно можна зробити для <code inline="">product-service</code>, <code inline="">order-service</code> тощо.</p>
<hr>
<h2>🧰 6. Клонування проєкту з підрепозиторіями на іншу машину</h2>
<p>Якщо ти або хтось із команди клонуватиме головний репозиторій з підрепозиторіями,<br>
треба виконати спеціальну команду, щоб підтягнути всі підмодулі:</p>
<pre><code class="language-bash">git clone --recurse-submodules https://github.com/your-org/myproject.git
# Клонує головний репозиторій разом з усіма підрепозиторіями.

# Якщо репозиторій уже був склінований раніше без підмодулів:
git submodule update --init --recursive
# Завантажує вміст усіх підрепозиторіїв, якщо їх немає локально.
</code></pre>
<hr>
<h2>🧠 7. Що таке <code inline="">.gitmodules</code></h2>
<p>Git автоматично створить файл <code inline="">.gitmodules</code> у корені <code inline="">myproject</code>:</p>
<pre><code class="language-ini">[submodule "services/auth"]
    path = services/auth
    url = https://github.com/your-org/auth-service.git
[submodule "services/product"]
    path = services/product
    url = https://github.com/your-org/product-service.git
[submodule "services/order"]
    path = services/order
    url = https://github.com/your-org/order-service.git
</code></pre>
<blockquote>
<p>🧩 Він містить посилання на всі підрепозиторії, щоб Git знав, куди їх підтягувати.</p>
</blockquote>
<hr>
<h2>🧱 8. Як оновлювати підрепозиторій</h2>
<p>Коли змінюєш код у якомусь сервісі (наприклад, <code inline="">auth</code>):</p>
<pre><code class="language-bash">cd services/auth
git pull origin main
# Оновлюєш код підрепозиторію з GitHub

cd ../..
git add services/auth
git commit -m "Update auth-service to latest version"
# Фіксуєш у головному репо нову версію підмодуля (Git зберігає посилання на конкретний коміт)
</code></pre>
<hr>
<h2>✅ Підсумок</h2>

Крок | Команда | Опис
-- | -- | --
1 | git submodule add <url> <path> | Додає новий підрепозиторій
2 | git commit -m "..." | Фіксує додавання підмодуля
3 | git push origin main | Відправляє зміни в головний репо
4 | git clone --recurse-submodules ... | Клонує з усіма підрепозиторіями
5 | git submodule update --init --recursive | Ініціалізує підмодулі вручну


</body>
</html>