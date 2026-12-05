<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Города-пограничники: Московская земля 1941–1942</title>
<style>
  :root{
    --bg:#0f1114; --panel:#171a1f; --panel2:#1e222a;
    --ink:#e8e4da; --muted:#9aa0a8; --accent:#c0392b; --accent2:#d4a017;
    --line:#2b313a;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  body{background:var(--bg);color:var(--ink);font-family:'Segoe UI',Arial,sans-serif;line-height:1.6}
  h1,h2,h3{font-family:Georgia,'Times New Roman',serif;letter-spacing:.5px}

  /* ===== Header ===== */
  header{padding:56px 6% 40px;background:linear-gradient(180deg,#14171c 0%,#0f1114 100%);border-bottom:3px solid var(--accent)}
  .eyebrow{color:var(--accent2);text-transform:uppercase;letter-spacing:3px;font-size:12px;margin-bottom:14px}
  h1{font-size:clamp(26px,4.2vw,44px);font-weight:700;line-height:1.2}
  .subtitle{margin-top:16px;max-width:820px;color:var(--muted);font-size:16px}
  .epigraph{margin-top:26px;padding-left:16px;border-left:3px solid var(--accent2);font-style:italic;color:var(--ink);max-width:700px}

  main{max-width:1200px;margin:0 auto;padding:0 6% 60px}
  section{margin-top:64px}
  .sec-title{display:flex;align-items:baseline;gap:14px;margin-bottom:10px}
  .sec-title .num{font-family:Georgia,serif;font-size:15px;color:var(--accent);letter-spacing:2px}
  h2{font-size:clamp(20px,2.6vw,28px)}
  .sec-lead{color:var(--muted);max-width:860px;margin-bottom:28px}

  /* ===== Timeline ===== */
  .timeline{position:relative;padding-left:26px;border-left:2px solid var(--line)}
  .tl-item{position:relative;padding:0 0 26px 24px;cursor:pointer}
  .tl-item::before{content:'';position:absolute;left:-33px;top:6px;width:12px;height:12px;border-radius:50%;background:var(--accent);border:2px solid var(--bg)}
  .tl-date{color:var(--accent2);font-weight:700;font-size:14px;letter-spacing:1px}
  .tl-head{font-weight:600;margin:2px 0;font-size:17px}
  .tl-body{color:var(--muted);font-size:15px;max-height:0;overflow:hidden;transition:max-height .45s ease,margin .45s ease}
  .tl-item.open .tl-body{max-height:320px;margin-top:8px}
  .tl-item:hover .tl-head{color:var(--accent)}

  /* ===== Map ===== */
  .map-wrap{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:24px;margin-top:8px}
  .map-svg{width:100%;height:auto;display:block}
  .city-dot{cursor:pointer}
  .city-dot circle{fill:var(--accent2);transition:.25s}
  .city-dot text{fill:var(--ink);font-size:13px;font-family:'Segoe UI',sans-serif}
  .city-dot:hover circle,.city-dot.active circle{fill:var(--accent);r:9}
  .city-card{margin-top:20px;background:var(--panel2);border:1px solid var(--line);border-left:4px solid var(--accent);border-radius:8px;padding:22px 26px}
  .city-card h3{font-size:20px;margin-bottom:6px}
  .city-card .tag{display:inline-block;font-size:11px;letter-spacing:2px;text-transform:uppercase;color:var(--accent2);border:1px solid var(--accent2);border-radius:3px;padding:2px 8px;margin-bottom:10px}
  .city-card p{color:var(--muted);font-size:15px}

  /* ===== City blocks ===== */
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:18px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:24px;transition:transform .25s,border-color .25s}
  .card:hover{transform:translateY(-4px);border-color:var(--accent)}
  .card h3{font-size:19px;margin-bottom:4px}
  .card .sub{font-size:12px;color:var(--accent2);letter-spacing:1px;text-transform:uppercase;margin-bottom:12px}
  .card p{color:var(--muted);font-size:14.5px}
  .card .fact{margin-top:14px;padding-top:12px;border-top:1px dashed var(--line);font-size:13.5px;color:var(--ink)}
  .card .fact b{color:var(--accent)}

  /* ===== Gallery/quote ===== */
  .quote{background:var(--panel2);border-radius:10px;padding:30px 34px;border:1px solid var(--line);font-style:italic;font-size:17px;position:relative}
  .quote::before{content:'«';position:absolute;top:-6px;left:16px;font-size:64px;color:var(--accent);font-family:Georgia,serif}
  .quote footer{margin-top:12px;font-style:normal;font-size:13px;color:var(--muted)}

  /* ===== Sources ===== */
  ol.sources{margin-left:22px;color:var(--muted);font-size:14.5px}
  ol.sources li{margin-bottom:8px}

  footer.site{margin-top:70px;border-top:1px solid var(--line);padding-top:24px;color:var(--muted);font-size:13px;display:flex;flex-wrap:wrap;gap:18px;justify-content:space-between}
  .totop{cursor:pointer;color:var(--accent2);text-decoration:underline}

  .people{margin-top:14px;padding:12px 14px;background:var(--panel);border:1px solid var(--line);border-radius:8px}
  .people h4{font-size:12px;letter-spacing:2px;text-transform:uppercase;color:var(--accent2);margin-bottom:8px;font-family:'Segoe UI',sans-serif}
  .people p{margin:0 0 8px;font-size:13.5px;color:var(--muted)}
  .people p:last-child{margin-bottom:0}
  .people b{color:var(--ink)}
  .readmore{background:none;border:none;color:var(--accent2);font-size:13px;cursor:pointer;text-decoration:underline;margin-top:10px;padding:0}
  .more{max-height:0;overflow:hidden;transition:max-height .4s ease}
  .card.open .more{max-height:260px}
</style>
<base target="_blank">
</head>
<body>

<header>
  <div class="eyebrow">Конкурс «Страницы народного подвига. Битва за Москву» · Номинация 4.4.6</div>
  <h1>Города-пограничники:<br>Московская земля в огне 1941–1942</h1>
  <p class="subtitle">Волоколамск · Дмитров · Клин · Истра · Можайск · Наро-Фоминск · Серпухов · Тула. Как города и сёла Подмосковья приняли на себя первый удар «Тайфуна» и не пропустили врага в столицу.</p>
  <div class="epigraph">«Подвиг народа в битве за Москву бессмертен. Он остался в веках и передаётся из поколения в поколение как завет любить и защищать свою Родину». — Г.К. Жуков</div>
</header>

<main>

<!-- ============ 01. ВВЕДЕНИЕ ============ -->
<section>
  <div class="sec-title"><span class="num">01</span><h2>Оборона Подмосковья: общий контекст</h2></div>
  <p class="sec-lead">30 сентября 1941 года немецко-фашистские войска начали операцию «Тайфун» — генеральное наступление на Москву. Города западного и северо-западного Подмосковья стали щитом столицы: здесь проходили Можайско-Малоярославецкая, Клинско-Солнечногорская, Истринская и Дмитровско-Яхромская линии обороны. Каждый из этих городов заплатил за спасение Москвы страшную цену.</p>
  <div class="quote">
    Московская битва (30 сентября 1941 — 20 апреля 1942) стала первым крупным поражением вермахта во Второй мировой войне и сломала миф о его непобедимости.
    <footer>— Итоговая оценка историков о значении битвы</footer>
  </div>
</section>

<!-- ============ 02. ХРОНОЛОГИЯ ============ -->
<section>
  <div class="sec-title"><span class="num">02</span><h2>Хронология битвы: ключевые даты</h2></div>
  <p class="sec-lead">Нажмите на дату, чтобы раскрыть подробности события.</p>
  <div class="timeline" id="timeline">
    <div class="tl-item"><div class="tl-date">30 СЕНТЯБРЯ 1941</div><div class="tl-head">Начало операции «Тайфун»</div><div class="tl-body">Группы армий «Центр» (около 1 млн человек, 1700 танков, 1400 самолётов) ударили по Западному фронту. Начались ожесточённые бои за Вязьму и Брянск, советские войска понесли тяжёлые потери.</div></div>
    <div class="tl-item"><div class="tl-date">10–13 ОКТЯБРЯ 1941</div><div class="tl-head">Бои на Можайской линии обороны</div><div class="tl-body">Враг прорвался к Можайску. На Бородинском поле встали полки 32-й Иркутской дивизии и танкисты Катукова. 13 октября в Москве введено осадное положение.</div></div>
    <div class="tl-item"><div class="tl-date">13–18 НОЯБРРЯ 1941</div><div class="tl-head">Слом «Тайфуна» у стен столицы</div><div class="tl-body">16 ноября панфиловцы 316-й стрелковой дивизии приняли бой у разъезда Дубосеково под Волоколамском. Оборона держалась на всех подступах: у Дмитрова, Клина, Истры, Наро-Фоминска.</div></div>
    <div class="tl-item"><div class="tl-date">5 ДЕКАБРЯ 1941</div><div class="tl-head">Начало советского контрнаступления</div><div class="tl-body">Под Москвой перешли в наступление Западный, Калининский и Юго-Западный фронты. Началось изгнание врага из Подмосковья.</div></div>
    <div class="tl-item"><div class="tl-date">15–26 ДЕКАБРЯ 1941</div><div class="tl-head">Освобождение городов Подмосковья</div><div class="tl-body">15 декабря освобождён Клин, 20 декабря — Волоколамск, 11 декабря — Истра, 26 декабря — Наро-Фоминск. Гитлер отстранил от командования более 35 генералов.</div></div>
    <div class="tl-item"><div class="tl-date">20 ЯНВАРЯ 1942</div><div class="tl-head">Освобождение Можайска</div><div class="tl-body">Завершилось очищение Московской области. К 20 апреля 1942 года враг отброшен на 100–250 км от Москвы. Битва завершилась победой Красной Армии.</div></div>
  </div>
</section>

<!-- ============ 03. КАРТА ============ -->
<section>
  <div class="sec-title"><span class="num">03</span><h2>Интерактивная карта: города на линии огня</h2></div>
  <p class="sec-lead">Нажмите на город, чтобы узнать его историю.</p>
  <div class="map-wrap">
    <svg class="map-svg" viewBox="0 0 800 460" xmlns="http://www.w3.org/2000/svg">
      <!-- схематичные рубежи -->
      <path d="M120 340 Q 260 300 400 290 Q 560 280 690 220" fill="none" stroke="#c0392b" stroke-width="2" stroke-dasharray="7 6" opacity=".7"/>
      <text x="455" y="305" fill="#9aa0a8" font-size="11" font-style="italic">рубеж обороны октября–ноября 1941 г.</text>
      <circle cx="640" cy="250" r="7" fill="#e8e4da"/>
      <text x="654" y="254" fill="#e8e4da" font-size="13" font-weight="bold">Москва</text>
      <g id="dots"></g>
    </svg>
    <div class="city-card" id="cityCard">
      <h3>Выберите город на карте</h3>
      <p>Каждая точка на этой схеме — город, через который в 1941 году прошёл фронт.</p>
    </div>
  </div>
</section>

<!-- ============ 04. ГОРОДА ============ -->
<section>
  <div class="sec-title"><span class="num">04</span><h2>Города, принявшие удар</h2></div>
  <p class="sec-lead">Истории восьми городов щита Москвы. Нажмите «Подробнее» в карточке.</p>
  <div class="grid">

    <div class="card"><h3>Волоколамск</h3><div class="sub">Северо-запад · 316-я стрелковая дивизия</div>
      <p>С 14 по 20 ноября 1941 года город обороняла 316-я (позднее — 8-я гвардейская) стрелковая дивизия генерала И.В. Панфилова, состоявшая преимущественно из казахских и русских бойцов.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>16 ноября 1941 года у разъезда Дубосеково 28 бойцов дивизии в течение нескольких часов отражали атаки танков, не дав им прорваться к Волоколамскому шоссе. Подвиг «28 панфиловцев» стал символом стойкости. Город был освобождён 20 декабря 1941 года.</p></div>
      <div class="fact"><b>Освобождение:</b> 20 декабря 1941 г. · Дивизия удостоена звания гвардейской, генерал Панфилов — звания Героя Советского Союза (посмертно).</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Иван Васильевич Панфилов</b> (1893–1941) — генерал-майор, командир 316-й стрелковой дивизии, оборонявшей Волоколамск. 18 ноября 1941 г. погиб у разъезда Дубосеково. Герой Советского Союза (посмертно).</p>
      <p><b>Василий Георгиевич Клочков</b> (1911–1941) — политрук роты 1077-го полка, один из «28 панфиловцев». Автор слов: «Велика Россия, а отступать некуда — позади Москва!»</p>
    </div>
  </div>

    <div class="card"><h3>Можайск</h3><div class="sub">Запад · Бородинское поле</div>
      <p>Здесь в октябре 1941 года вдоль Рузы и на Бородинском поле встала 5-я армия. 4-я танковая бригада полковника М.Е. Катукова впервые применила тактику ближнего боя с танками.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Взяв Можайск, немцы вышли к Бородинскому полю, где в 1812 году сражалась русская армия. Бойцы 32-й Иркутской мотострелковой дивизии обороняли поле четыре дня. Можайск освобождён 20 января 1942 года — одним из последних городов области.</p></div>
      <div class="fact"><b>Память:</b> Можайск — город воинской славы России. На Бородинском поле — мемориалы боя 1941 года рядом с памятниками 1812 года.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Михаил Ефимович Катуков</b> (1900–1976) — полковник, командир 4-й танковой бригады, оборонявшей Можайск и Бородинское поле. Позднее — маршал бронетанковых войск, дважды Герой Советского Союза.</p>
      <p><b>Виктор Иванович Полосухин</b> — полковник, командир 32-й Иркутской мотострелковой дивизии, оборонявшей Бородинское поле в октябре 1941 г.</p>
    </div>
  </div>

    <div class="card"><h3>Клин</h3><div class="sub">Северо-запад · Клинско-Солнечногорский рубеж</div>
      <p>Клин стал одним из ключевых пунктов северо-западного направления. Здесь после окружения Калининского фронта сформировалась Клинско-Солнечногорская линия обороны.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Город несколько раз переходил из рук в руки. 15 декабря 1941 года его освободили войска 1-й ударной армии в ходе контрнаступления. Бои за Клин велись в условиях 40-градусных морозов.</p></div>
      <div class="fact"><b>Освобождение:</b> 15 декабря 1941 г. В память о боях установлен танк-памятник и обелиск у Истринского водохранилища.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Василий Иванович Кузнецов</b> (1894–1964) — генерал-лейтенант, командующий 1-й ударной армией, войска которой освободили Клин 15 декабря 1941 г. Дважды Герой Советского Союза.</p>
    </div>
  </div>

    <div class="card"><h3>Истра</h3><div class="sub">Запад · Истринский рубеж</div>
      <p>Истринское направление прикрывало Волоколамское и Ленинградское шоссе. На берегах Истры и Новоиерусалимского водохранилища держались части Западного фронта.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Бои за Истру шли с конца ноября по декабрь 1941 года. Немецкие войска заняли город, но при отступлении взорвали знаменитый Воскресенский Ново-Иерусалимский монастырь XVII века — жест, уничтоживший памятник русской культуры. Истра освобождена 11 декабря 1941 года.</p></div>
      <div class="fact"><b>Память:</b> Монастырь восстановлен в 1950–1960-х годах; у Истры действует мемориал «Рубеж Славы».</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Александр Игнатьевич Лизюков</b> (1900–1942) — полковник, командир 1-й гвардейской мотострелковой дивизии, сражавшейся на Истринском рубеже в ноябре 1941 г. Герой Советского Союза (посмертно).</p>
    </div>
  </div>

    <div class="card"><h3>Дмитров</h3><div class="sub">Север · Дмитровско-Яхромский рубеж</div>
      <p>Северное направление на Москву проходило через Дмитров. Здесь, у канала имени Москвы, в ноябре 1941 года остановили немцев бойцы 30-й армии под командованием генерала Д.Д. Лелюшенко.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Бои велись за Яхрому и сам Дмитров. Город не был надолго захвачен: уже в начале декабря 1941 года советские войска перешли в контрнаступление и отбросили врага от канала.</p></div>
      <div class="fact"><b>Память:</b> В Дмитрове (Яхрома) — мемориальный комплекс «Героям битвы за Москву» на Перемиловской высоте и памятники защитникам города.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Дмитрий Данилович Лелюшенко</b> (1901–1987) — генерал-майор, командующий 30-й армией, остановившей врага у канала имени Москвы в ноябре 1941 г. Дважды Герой Советского Союза (1940, 1945).</p>
    </div>
  </div>

    <div class="card"><h3>Наро-Фоминск</h3><div class="sub">Юго-запад · Подольско-Наро-Фоминский рубеж</div>
      <p>Город лежал на пути наступления танковой армии Гудериана. Его обороняли войска 43-й армии и легендарные подольские курсанты — бойцы Краснознамённого ордена Ленина Подольского пехотного училища.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Подольские курсанты в октябре 1941 года у деревни Малое Уварово остановили танки, прорывавшиеся к Москве, ценой почти полного своего истребления. Наро-Фоминск освобождён 26 декабря 1941 года.</p></div>
      <div class="fact"><b>Освобождение:</b> 26 декабря 1941 г. На месте боя курсантов — мемориал и дубы, посаженные в память о погибших.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Иван Васильевич Капров</b> — полковник, начальник Подольского пехотного училища. Погиб в октябре 1941 года в боях курсантов под Москвой.</p>
      <p><b>Иван Семёнович Стрельбицкий</b> (1900–1980) — полковник, начальник Подольского артиллерийского училища. Вместе с курсантами задержал наступление немцев на Ильинском рубеже на 12 дней вместо запланированных 5–7 суток.</p>
    </div>
  </div>

    <div class="card"><h3>Серпухов</h3><div class="sub">Юг · Южные подступы к Москве</div>
      <p>Серпухов был ближайшим к Москве крупным городом на южном направлении. Через него проходила Ока — естественный рубеж, за которым немцы так и не смогли закрепиться.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Город не был захвачен, но ежедневно подвергался авианалётам. Серпуховские предприятия перешли на выпуск военной продукции, в городе работали госпитали. В декабре 1941 года здесь формировались части, участвовавшие в контрнаступлении.</p></div>
      <div class="fact"><b>Память:</b> В Серпухове установлен обелиск «Город воинской славы»; город удостоен почётного звания «Город воинской славы» в 2016 году.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Защитники и жители Серпухова</b> — зенитчики прикрывали город и южные подступы к Москве, а работники текстильных фабрик перевели производство на военные нужды: фронт получал обмундирование и снаряжение.</p>
    </div>
  </div>

    <div class="card"><h3>Тула</h3><div class="sub">Юг · Опорный пункт 50-й армии</div>
      <p>Тула — город-оружейник, прикрывавший южный фланг обороны Москвы. С 24 октября по 5 декабря 1941 года город героически обороняли войска 50-й армии и зенитная артиллерия.</p>
      <button class="readmore">Подробнее ▾</button>
      <div class="more"><p>Гудериан так и не смог взять Тулу: город оставался тыловой опорой всей обороны столицы. В 1976 году Туле присвоено почётное звание «Город-герой» с вручением медали «Золотая Звезда».</p></div>
      <div class="fact"><b>Звание:</b> Город-герой (1976). Тульское оружейное производство работало на фронт даже в окружении.</div>
    
    <div class="people"><h4>Люди города</h4>
      <p><b>Аркадий Николаевич Ермаков</b> (1892–1957) — генерал-майор, командующий 50-й армией с 13 октября 1941 г., руководивший обороной Тулы в октябре–ноябре 1941 г.</p>
      <p><b>Иван Васильевич Болдин</b> (1892–1965) — генерал-лейтенант, с 23 ноября 1941 г. командующий 50-й армией, завершивший Тульскую оборонительную операцию и отбросивший войска Гудериана от города.</p>
      <p><b>Тульские оружейники</b> — работники оружейных заводов, обеспечивавшие фронт оружием даже в условиях прифронтового города.</p>
    </div>
  </div>

  </div>
</section>

<!-- ============ 05. ЛЮДИ ============ -->
<section>
  <div class="sec-title"><span class="num">05</span><h2>Люди, защитившие города</h2></div>
  <div class="grid">
    <div class="card"><h3>И.В. Панфилов</h3><div class="sub">командир 316-й дивизии</div>
      <p>Генерал-майор, командовавший обороной Волоколамска. 18 ноября 1941 года погиб при обороне разъезда Дубосеково. Герой Советского Союза (посмертно).</p></div>
    <div class="card"><h3>М.Е. Катуков</h3><div class="sub">командир 4-й танковой бригады</div>
      <p>Оборонял Можайск и Бородинское поле. Позднее — маршал бронетанковых войск, дважды Герой Советского Союза, взявший Берлин.</p></div>
    <div class="card"><h3>В.Г. Клочков</h3><div class="sub">политрук роты 1077-го полка</div>
      <p>«Велика Россия, а отступать некуда — позади Москва!» — фраза, приписываемая политруку, ставшая крылатой. Погиб в бою у Дубосеково.</p></div>
    <div class="card"><h3>Подольские курсанты</h3><div class="sub">2500 бойцов Подольского училища</div>
      <p>Более двух тысяч курсантов под командованием полковника И.В. Капрова в октябре 1941 года встали на пути танковой армии Гудериана у Наро-Фоминска. Большинство погибли, выполнив задачу.</p></div>
  </div>
</section>

<!-- ============ 06. ИСТОЧНИКИ ============ -->
<section>
  <div class="sec-title"><span class="num">06</span><h2>Источники и память</h2></div>
  <ol class="sources">
    <li>Жуков Г.К. «Воспоминания и размышления». — М.: АПН, 1969.</li>
    <li>Самсонов А.М. «Битва за Москву». — М.: МГУ, 1988.</li>
    <li>Освобождение городов. Справочник по освобождению городов в период Великой Отечественной войны 1941–1945. — М.: Воениздат, 1985.</li>
    <li>Центральный архив Министерства обороны РФ, фонды частей 316-й стрелковой дивизии.</li>
    <li>Музейно-мемориальный комплекс «История Великой Отечественной войны 1941–1945 гг.» (Москва, Поклонная гора).</li>
    <li>Материалы сайтов «Память народа» и «Подвиг народа» (podvignaroda.ru).</li>
  </ol>
</section>

<footer class="site">
  <span>Интерактивный плакат «Страницы народного подвига. Битва за Москву» · 2026</span>
  <span class="totop" onclick="window.scrollTo({top:0,behavior:'smooth'})">Наверх ↑</span>
</footer>
</main>

<script>
// ==== Timeline ====
document.querySelectorAll('.tl-item').forEach(it=>{
  it.addEventListener('click',()=>it.classList.toggle('open'));
});
// открыть первый по умолчанию
document.querySelector('.tl-item').classList.add('open');

// ==== Read more ====
document.querySelectorAll('.readmore').forEach(b=>{
  b.addEventListener('click',e=>{e.stopPropagation();b.parentElement.classList.toggle('open');});
});

// ==== Interactive map ====
const cities = [
 {name:'Волоколамск', x:210, y:150, tag:'Северо-запад',
  text:'14–20 ноября 1941 г. город обороняла 316-я дивизия генерала Панфилова. 16 ноября у разъезда Дубосеково 28 панфиловцев отразили атаку танков. Освобождён 20 декабря 1941 г. <b style="color:#d4a017">Герои:</b> генерал И.В. Панфилов, политрук В.Г. Клочков («28 панфиловцев»).'},
 {name:'Клин', x:330, y:120, tag:'Северо-запад',
  text:'Ключевой пункт Клинско-Солнечногорского рубежа. Город несколько раз переходил из рук в руки, освобождён 15 декабря 1941 г. войсками 1-й ударной армии. <b>Герой: генерал-лейтенант В.И. Кузнецов, командующий 1-й ударной армией.</b>'},
 {name:'Дмитров', x:520, y:80, tag:'Север',
  text:'У Дмитрова и Яхромы в ноябре 1941 г. немцы были остановлены 30-й армией генерала Лелюшенко. Фронт здесь не прорвался. <b>Герой: генерал-майор Д.Д. Лелюшенко, командующий 30-й армией.</b>'},
 {name:'Можайск', x:260, y:300, tag:'Запад',
  text:'В октябре 1941 г. оборонялся на Можайско-Малоярославецком рубеже; на Бородинском поле воевали 32-я Иркутская дивизия и бригада Катукова. Освобождён 20 января 1942 г. <b>Герой: полковник М.Е. Катуков, командир 4-й танковой бригады.</b>'},
 {name:'Истра', x:400, y:200, tag:'Запад',
  text:'Бои шли вдоль Истры и Новоиерусалимского водохранилища. При отступлении враг взорвал Воскресенский Ново-Иерусалимский монастырь. Истра освобождена 11 декабря 1941 г. <b>Герой: полковник А.И. Лизюков, командир 1-й гвардейской мотострелковой дивизии.</b>'},
 {name:'Наро-Фоминск', x:330, y:350, tag:'Юго-запад',
  text:'Здесь 7 октября 1941 г. подольские курсанты остановили танки Гудериана у деревни Малое Уварово. Город освобождён 26 декабря 1941 г. <b style="color:#d4a017">Герои:</b> полковники И.В. Капров (пехотное училище) и И.С. Стрельбицкий (артиллерийское училище) — подольские курсанты.'},
 {name:'Серпухов', x:470, y:410, tag:'Юг',
  text:'Не был захвачен: за Окой удар Гудериана захлебнулся. Город подвергался бомбёжкам, его заводы работали на фронт. <b style="color:#d4a017">Герои:</b> зенитчики и труженики тыла города.'},
 {name:'Тула', x:150, y:400, tag:'Юг',
  text:'Героическая оборона с 24 октября по 5 декабря 1941 г. город прикрыл южный фланг Москвы. Город-герой (1976). <b style="color:#d4a017">Герои:</b> генералы А.Н. Ермаков и И.В. Болдин, тульские оружейники.'}
];
const g = document.getElementById('dots');
const card = document.getElementById('cityCard');
cities.forEach((c,i)=>{
  const gr = document.createElementNS('http://www.w3.org/2000/svg','g');
  gr.setAttribute('class','city-dot');
  gr.innerHTML = `<circle cx="${c.x}" cy="${c.y}" r="7"/><text x="${c.x+12}" y="${c.y+4}">${c.name}</text>`;
  gr.addEventListener('click',()=>{
    document.querySelectorAll('.city-dot').forEach(d=>d.classList.remove('active'));
    gr.classList.add('active');
    card.innerHTML = `<span class="tag">${c.tag} · ${c.name}</span><h3>${c.name}</h3><p>${c.text}</p>`;
  });
  g.appendChild(gr);
});
</script>
</body>
</html>
