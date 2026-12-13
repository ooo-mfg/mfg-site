<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ООО «МФГ» — оптовые поставки овощей и бахчевых в торговые сети</title>
<meta name="description" content="ООО «МФГ»: оптовые поставки картофеля, моркови, лука, свёклы, арбузов и дынь в торговые сети. Более 50 000 тонн отгрузок в год.">
<style>
  :root{
    --green:#2e7d32; --green-dark:#1b5e20; --green-light:#e8f5e9;
    --orange:#ef6c00; --dark:#1f2a1f; --grey:#5f6b5f; --bg:#fafaf7;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  body{font-family:'Segoe UI',Arial,sans-serif;color:var(--dark);background:var(--bg);line-height:1.6}
  a{color:inherit;text-decoration:none}
  .container{max-width:1140px;margin:0 auto;padding:0 20px}

  /* Header */
  header{background:#fff;box-shadow:0 2px 12px rgba(0,0,0,.08);position:sticky;top:0;z-index:100}
  .header-inner{display:flex;align-items:center;justify-content:space-between;height:72px}
  .logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:1.35rem;letter-spacing:.5px}
  .logo-badge{background:var(--green);color:#fff;border-radius:10px;padding:6px 10px;font-size:1.05rem}
  .logo span{color:var(--green)}
  nav ul{display:flex;gap:26px;list-style:none}
  nav a{font-weight:600;font-size:.95rem;color:var(--dark);transition:color .2s}
  nav a:hover{color:var(--green)}
  .mail-btn{background:var(--green);color:#fff;padding:10px 20px;border-radius:8px;font-weight:700;white-space:nowrap}
  .mail-btn:hover{background:var(--green-dark)}
  #burger{display:none;font-size:1.6rem;background:none;border:none;cursor:pointer;color:var(--green-dark)}

  /* Hero */
  .hero{background:linear-gradient(120deg,var(--green-dark),var(--green) 60%,#43a047);color:#fff;padding:90px 0 70px}
  .hero h1{font-size:2.5rem;line-height:1.2;max-width:760px}
  .hero p{margin:18px 0 30px;font-size:1.15rem;max-width:640px;opacity:.95}
  .btn{display:inline-block;padding:14px 30px;border-radius:8px;font-weight:700;font-size:1rem;cursor:pointer;border:none}
  .btn-accent{background:var(--orange);color:#fff}
  .btn-accent:hover{background:#e65100}
  .btn-ghost{background:rgba(255,255,255,.15);color:#fff;border:2px solid #fff;margin-left:12px}
  .btn-ghost:hover{background:rgba(255,255,255,.3)}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:56px}
  .stat{background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.25);border-radius:12px;padding:20px;text-align:center}
  .stat b{font-size:1.9rem;display:block}
  .stat span{font-size:.95rem;opacity:.9}

  /* Sections */
  section{padding:72px 0}
  h2{font-size:2rem;text-align:center;margin-bottom:12px}
  .subtitle{text-align:center;color:var(--grey);max-width:640px;margin:0 auto 44px}

  /* Catalog */
  .cards{display:grid;grid-template-columns:repeat(3,1fr);gap:26px}
  .card{background:#fff;border-radius:14px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,.08);transition:transform .2s,box-shadow .2s;display:flex;flex-direction:column}
  .card:hover{transform:translateY(-5px);box-shadow:0 10px 26px rgba(0,0,0,.14)}
  .card img{width:100%;height:210px;object-fit:cover;display:block}
  .card-body{padding:20px;flex:1;display:flex;flex-direction:column}
  .card-body h3{font-size:1.25rem;margin-bottom:6px}
  .card-body p{color:var(--grey);font-size:.95rem;flex:1}
  .tag{display:inline-block;background:var(--green-light);color:var(--green-dark);border-radius:20px;padding:4px 14px;font-size:.82rem;font-weight:600;margin-top:12px;align-self:flex-start}

  /* Why us */
  .why{background:#fff}
  .features{display:grid;grid-template-columns:repeat(3,1fr);gap:26px}
  .feature{background:var(--bg);border-radius:12px;padding:26px}
  .feature .ico{font-size:2rem}
  .feature h3{margin:10px 0 8px;font-size:1.1rem}
  .feature p{color:var(--grey);font-size:.95rem}

  /* Steps */
  .steps{display:grid;grid-template-columns:repeat(4,1fr);gap:22px;counter-reset:step}
  .step{background:#fff;border-radius:12px;padding:26px 22px;box-shadow:0 4px 14px rgba(0,0,0,.07);position:relative;text-align:center}
  .step::before{counter-increment:step;content:counter(step);position:absolute;top:-20px;left:50%;transform:translateX(-50%);background:var(--orange);color:#fff;width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:800}
  .step h3{margin:14px 0 8px;font-size:1.05rem}
  .step p{color:var(--grey);font-size:.92rem}

  /* About */
  .about{background:#fff}
  .about-grid{display:grid;grid-template-columns:1.2fr .8fr;gap:40px;align-items:start}
  .about p{margin-bottom:14px;color:var(--grey)}
  .req-table{width:100%;border-collapse:collapse;background:var(--bg);border-radius:12px;overflow:hidden;font-size:.95rem}
  .req-table td{padding:12px 16px;border-bottom:1px solid #e5e9e5}
  .req-table tr:last-child td{border-bottom:none}
  .req-table td:first-child{color:var(--grey);width:42%}

  /* Form */
  .form-section{background:linear-gradient(120deg,var(--green-dark),var(--green))}
  .form-section h2,.form-section .subtitle{color:#fff}
  .form-section .subtitle{opacity:.85}
  .form-card{background:#fff;border-radius:14px;max-width:680px;margin:0 auto;padding:36px;box-shadow:0 12px 30px rgba(0,0,0,.2)}
  .form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px}
  .form-card input,.form-card select,.form-card textarea{width:100%;padding:12px 14px;border:1.5px solid #cfd8cf;border-radius:8px;font-size:1rem;font-family:inherit}
  .form-card input:focus,.form-card select:focus,.form-card textarea:focus{outline:none;border-color:var(--green)}
  .form-card textarea{resize:vertical;min-height:90px}
  .form-card .btn{width:100%;margin-top:6px}
  .form-note{margin-top:14px;font-size:.9rem;color:var(--grey);text-align:center}
  .success-msg{display:none;background:var(--green-light);color:var(--green-dark);border:1px solid var(--green);border-radius:8px;padding:14px;margin-top:16px;text-align:center;font-weight:600}

  /* Footer */
  footer{background:var(--dark);color:#cfd8cf;padding:44px 0 26px}
  .footer-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:36px;margin-bottom:30px}
  footer h4{color:#fff;margin-bottom:12px}
  footer a{color:#a5d6a7}
  footer a:hover{text-decoration:underline}
  .copyright{border-top:1px solid rgba(255,255,255,.12);padding-top:18px;text-align:center;font-size:.85rem;opacity:.7}

  /* Mobile */
  @media(max-width:900px){
    .cards,.features{grid-template-columns:repeat(2,1fr)}
    .steps{grid-template-columns:repeat(2,1fr)}
    .about-grid,.footer-grid{grid-template-columns:1fr}
    .stats{grid-template-columns:repeat(3,1fr)}
    .hero h1{font-size:2rem}
  }
  @media(max-width:640px){
    nav{display:none;position:absolute;top:72px;left:0;right:0;background:#fff;box-shadow:0 8px 16px rgba(0,0,0,.12)}
    nav.open{display:block}
    nav ul{flex-direction:column;padding:16px;gap:14px}
    #burger{display:block}
    .mail-btn{padding:8px 12px;font-size:.85rem}
    .cards,.features,.steps{grid-template-columns:1fr}
    .stats{grid-template-columns:1fr}
    .form-row{grid-template-columns:1fr}
    .hero{padding:60px 0 50px}
  }
</style>
</head>
<body>

<header>
  <div class="container header-inner">
    <a href="#" class="logo"><span class="logo-badge">МФГ</span>ООО «МФГ»</a>
    <button id="burger" aria-label="Меню">☰</button>
    <nav id="nav">
      <ul>
        <li><a href="#products">Продукция</a></li>
        <li><a href="#about">О компании</a></li>
        <li><a href="#why">Преимущества</a></li>
        <li><a href="#contacts">Заявка</a></li>
      </ul>
    </nav>
    <a class="mail-btn" href="mailto:ooomfq@mail.ru">ooomfq@mail.ru</a>
  </div>
</header>

<section class="hero">
  <div class="container">
    <h1>Оптовые поставки овощей и бахчевых в торговые сети</h1>
    <p>ООО «МФГ» — поставщик картофеля, моркови, лука, свёклы, арбузов и дынь. Работаем напрямую с производителями, отгружаем более 50 000 тонн продукции в год, соблюдаем требования сетей по качеству, упаковке и срокам.</p>
    <a class="btn btn-accent" href="#contacts">Запросить прайс-лист</a>
    <a class="btn btn-ghost" href="#products">Каталог продукции</a>
    <div class="stats">
      <div class="stat"><b>50 000+</b><span>тонн отгрузок в год</span></div>
      <div class="stat"><b>6 позиций</b><span>овощи и бахчевые культуры</span></div>
      <div class="stat"><b>с 2019 года</b><span>на рынке оптовых поставок</span></div>
    </div>
  </div>
</section>

<section id="products">
  <div class="container">
    <h2>Продукция</h2>
    <p class="subtitle">Калиброванная продукция в сетке и навалом, фасовка под требования сети. Сезонные позиции — по графику поставок.</p>
    <div class="cards">
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Potatoes.jpg?width=800" alt="Картофель">
        <div class="card-body">
          <h3>Картофель</h3>
          <p>Сорта Гала, Ред Скарлет, Невский. Калибр 45–55, 55–75, 75+ мм. Мытый и сухой, в сетках 25/30 кг, мешках и навалом.</p>
          <span class="tag">Круглогодично</span>
        </div>
      </div>
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Carrots.JPG?width=800" alt="Морковь">
        <div class="card-body">
          <h3>Морковь</h3>
          <p>Мытьё и калибровка 90–120, 120–200, 200+ мм. Укладка в полиэтиленовые мешки, гофрокороб, навалом.</p>
          <span class="tag">Круглогодично</span>
        </div>
      </div>
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Onion_on_White.JPG?width=800" alt="Лук репчатый">
        <div class="card-body">
          <h3>Лук репчатый</h3>
          <p>Калибр 40–60, 60–80 мм. Просушенный лук с крепкой чешуёй, сетка 25 кг, мешки 40/50 кг, навалом.</p>
          <span class="tag">Круглогодично</span>
        </div>
      </div>
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Beetroot.JPG?width=800" alt="Свёкла">
        <div class="card-body">
          <h3>Свёкла столовая</h3>
          <p>Калибр 60–100, 100+ мм. Ровная окраска, без повреждений. Сетки 25 кг, мешки, навалом.</p>
          <span class="tag">Круглогодично</span>
        </div>
      </div>
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Watermelons.jpg?width=800" alt="Арбуз">
        <div class="card-body">
          <h3>Арбуз</h3>
          <p>Масса 5–12 кг, плотная кора, транспортная прочность для дальних плеч. Отгрузка с бахчи и из накопителей.</p>
          <span class="tag">Сезон: июль–октябрь</span>
        </div>
      </div>
      <div class="card">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Melons.jpg?width=800" alt="Дыня">
        <div class="card-body">
          <h3>Дыня</h3>
          <p>Сорта Амал, Славия, Торпеда. Масса 1,5–6 кг, отбор по сахаристости и целостности, отгрузка штабелями.</p>
          <span class="tag">Сезон: июль–октябрь</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="why" class="why">
  <div class="container">
    <h2>Почему с нами работают сети</h2>
    <p class="subtitle">Мы поставляем овощи и бахчевые в федеральные и региональные торговые сети.</p>
    <div class="features">
      <div class="feature"><div class="ico">📄</div><h3>Документы для сети</h3><p>Полный пакет: декларации, сертификаты качества, протоколы исследований, товарно-сопроводительные документы по формату сети.</p></div>
      <div class="feature"><div class="ico">🚛</div><h3>Логистика под вход</h3><p>Отгрузка точно по графику приёмки: соблюдаем окна, температурный режим и требования к упаковке конкретной сети.</p></div>
      <div class="feature"><div class="ico">✅</div><h3>Контроль качества</h3><p>Входной контроль каждой партии перед отгрузкой: калибровка, внешний вид, упаковка — по утверждённому спецификацией регламенту.</p></div>
      <div class="feature"><div class="ico">🌡️</div><h3>Хранение</h3><p>Собственные складские мощности с температурным режимом — стабильные поставки круглый год, включая межсезонье.</p></div>
      <div class="feature"><div class="ico">🤝</div><h3>Прямые контракты</h3><p>Работаем с производителями без лишних посредников — конкурентная цена и прозрачность происхождения продукции.</p></div>
      <div class="feature"><div class="ico">📈</div><h3>Масштаб отгрузок</h3><p>Более 50 000 тонн в год — выдерживаем объёмы сетевых контрактов и пиковые сезонные запросы.</p></div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <h2>Как мы работаем</h2>
    <p class="subtitle">От первого обращения до плановых отгрузок — несколько простых шагов.</p>
    <div class="steps">
      <div class="step"><h3>Заявка</h3><p>Вы отправляете запрос на почту ooomfq@mail.ru или через форму на сайте.</p></div>
      <div class="step"><h3>Расчёт</h3><p>Уточняем ассортимент, объём, калибр и график — направляем прайс-лист и условия.</p></div>
      <div class="step"><h3>Договор</h3><p>Подписываем договор поставки, согласовываем спецификации и документы для сети.</p></div>
      <div class="step"><h3>Отгрузки</h3><p>Поставляем продукцию по графику приёмки сети с входным контролем каждой партии.</p></div>
    </div>
  </div>
</section>

<section id="about" class="about">
  <div class="container">
    <h2>О компании</h2>
    <p class="subtitle">ООО «МФГ» — российский оптовый поставщик свежих овощей и бахчевых культур.</p>
    <div class="about-grid">
      <div>
        <p>Компания работает с 2019 года. Наш профиль — оптовые поставки картофеля, моркови, лука, свёклы, арбузов и дынь в торговые сети. За счёт прямых контрактов с производителями и собственных мощностей хранения мы обеспечиваем стабильность поставок и удерживаем цену на конкурентном уровне.</p>
        <p>Помимо оптовой торговли, заявленные виды деятельности включают выращивание овощей и бахчевых культур, а также послеуборочную обработку и хранение — это позволяет контролировать качество продукции на всех этапах: от поля до полки.</p>
        <p>Отгружаем более 50 000 тонн продукции в год. Работаем по 44-ФЗ и 223-ФЗ, участвуем в закупках и заключаем прямые договоры с сетями и дистрибьюторами.</p>
      </div>
      <table class="req-table">
        <tr><td>Наименование</td><td>ООО «МФГ»</td></tr>
        <tr><td>ИНН</td><td>9718129342</td></tr>
        <tr><td>КПП</td><td>771801001</td></tr>
        <tr><td>ОГРН</td><td>1197746112409</td></tr>
        <tr><td>Дата регистрации</td><td>15.02.2019</td></tr>
        <tr><td>Юридический адрес</td><td>107143, г. Москва, ш. Открытое, д. 15, стр. 2</td></tr>
        <tr><td>Основной ОКВЭД</td><td>46.31 — оптовая торговля овощами и картофелем</td></tr>
        <tr><td>E-mail</td><td><a href="mailto:ooomfq@mail.ru">ooomfq@mail.ru</a></td></tr>
      </table>
    </div>
  </div>
</section>

<section id="contacts" class="form-section">
  <div class="container">
    <h2>Запросить прайс-лист</h2>
    <p class="subtitle">Заполните форму — заявка отправится на нашу почту, и мы свяжемся с вами по e-mail.</p>
    <form class="form-card" id="requestForm">
      <div class="form-row">
        <input type="text" id="f-company" placeholder="Компания *" required>
        <input type="text" id="f-name" placeholder="Контактное лицо *">
      </div>
      <div class="form-row">
        <input type="email" id="f-email" placeholder="E-mail для ответа *" required>
        <select id="f-product">
          <option value="Весь ассортимент">Весь ассортимент</option>
          <option value="Картофель">Картофель</option>
          <option value="Морковь">Морковь</option>
          <option value="Лук репчатый">Лук репчатый</option>
          <option value="Свёкла столовая">Свёкла столовая</option>
          <option value="Арбуз">Арбуз</option>
          <option value="Дыня">Дыня</option>
        </select>
      </div>
      <div style="margin-bottom:16px">
        <textarea id="f-comment" placeholder="Объём, калибр, график поставок, требования сети…"></textarea>
      </div>
      <button type="submit" class="btn btn-accent">Отправить заявку</button>
      <div class="form-note">Отправляя заявку, вы соглашаетесь на обработку персональных данных.</div>
      <div class="success-msg" id="successMsg">✅ Заявка сформирована! Откроется почтовая программа — отправьте письмо на ooomfq@mail.ru.</div>
    </form>
  </div>
</section>

<footer id="footer">
  <div class="container">
    <div class="footer-grid">
      <div>
        <h4>ООО «МФГ»</h4>
        <p style="font-size:.95rem">Оптовые поставки овощей и бахчевых культур в торговые сети. Картофель, морковь, лук, свёкла, арбуз, дыня. Более 50 000 тонн отгрузок в год.</p>
      </div>
      <div>
        <h4>Контакты</h4>
        <p>E-mail: <a href="mailto:ooomfq@mail.ru">ooomfq@mail.ru</a></p>
        <p>107143, г. Москва, ш. Открытое, д. 15, стр. 2</p>
        <p style="margin-top:10px;font-size:.9rem">ИНН 9718129342 · ОГРН 1197746112409</p>
      </div>
    </div>
    <div class="copyright">© 2019–2026 ООО «МФГ». Все права защищены.</div>
  </div>
</footer>

<script>
  document.getElementById('burger').addEventListener('click', function(){
    document.getElementById('nav').classList.toggle('open');
  });
  document.querySelectorAll('nav a').forEach(function(a){
    a.addEventListener('click', function(){ document.getElementById('nav').classList.remove('open'); });
  });
  document.getElementById('requestForm').addEventListener('submit', function(e){
    e.preventDefault();
    var company = document.getElementById('f-company').value;
    var name = document.getElementById('f-name').value;
    var email = document.getElementById('f-email').value;
    var product = document.getElementById('f-product').value;
    var comment = document.getElementById('f-comment').value;
    var subject = encodeURIComponent('Заявка на прайс-лист — ' + company);
    var body = encodeURIComponent('Компания: ' + company + '\nКонтактное лицо: ' + name + '\nE-mail: ' + email + '\nПродукция: ' + product + '\nКомментарий: ' + comment);
    window.location.href = 'mailto:ooomfq@mail.ru?subject=' + subject + '&body=' + body;
    document.getElementById('successMsg').style.display = 'block';
    this.reset();
  });
</script>

</body>
</html>
