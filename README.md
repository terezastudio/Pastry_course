{%- comment -%} Ձեր նկարի համար տեղադրեք URL-ը '' -ի մեջ (Content → Files → copy link). Դատարկ լինելու դեպքում նկարները վերցվում են ապրանքներից {%- endcomment -%}
{%- assign la_img_hero = '' -%}
{%- assign la_img_feat = '' -%}

{%- liquid
  assign la_p = collections['all'].products
  assign la_i1 = la_p[0].featured_image
  assign la_i2 = la_p[1].featured_image
  assign la_i3 = la_p[2].featured_image
  assign la_i4 = la_p[3].featured_image
-%}

<style>
  .la-cs { --g: #1F3A2E; --gold: #B8975A; --beige: #F4EFE6; --cream: #F7F4EC; --lg: #E6D3A8;
    background: var(--cream); color: var(--g); font-family: var(--font-body-family); overflow: hidden; }
  .la-cs *, .la-cs *::before, .la-cs *::after { box-sizing: border-box; }
  .la-cs h1, .la-cs h2, .la-cs h3 { margin: 0; font-family: "New York", ui-serif, "Iowan Old Style", Georgia, serif !important;
    font-weight: 400; letter-spacing: 0; color: inherit !important; }
  .la-cs h2 { font-size: clamp(34px, 4.4vw, 56px); line-height: 1.08; }
  .la-cs h1 em, .la-cs h2 em { color: var(--gold); }
  .la-cs p { margin: 0; }
  .la-cs a { text-decoration: none !important; }
  .la-cs img { display: block; width: 100%; height: 100%; object-fit: cover; }
  .la-cs__wrap { max-width: 1240px; margin: 0 auto; padding: 0 24px; }
  .la-cs__sec { padding: 130px 0; }
  .la-cs__white { background: #fff; }
  .la-cs__eyebrow { display: inline-block; margin-bottom: 18px; font-size: 12px; letter-spacing: 3.5px; text-transform: uppercase; color: var(--gold); }
  .la-cs__lead { font-size: 17px; line-height: 1.75; color: rgba(31, 58, 46, .75); }
  .la-cs__head { max-width: 660px; margin: 0 auto 70px; text-align: center; }
  .la-cs__head .la-cs__lead { margin-top: 20px; }
  .la-cs__ico { width: 54px; height: 54px; display: grid; place-items: center; border-radius: 50%; background: var(--beige); color: var(--gold); }
  .la-cs__ico svg { width: 24px; height: 24px; }

  .la-cs__btn { display: inline-flex; align-items: center; justify-content: center; gap: 12px; height: 56px; padding: 0 36px;
    border-radius: 10px; border: 1px solid var(--g); font: 400 12.5px/1 var(--font-body-family); letter-spacing: 2px; text-transform: uppercase;
    transition: background .3s, color .3s, border-color .3s; cursor: pointer; }
  .la-cs__btn--fill { background: var(--g); color: var(--cream) !important; }
  .la-cs__btn--fill:hover { background: var(--gold); border-color: var(--gold); }
  .la-cs__btn--line { background: transparent; color: var(--g) !important; }
  .la-cs__btn--line:hover { background: var(--g); color: var(--cream) !important; }
  .la-cs__btn--gold { background: var(--gold); border-color: var(--gold); color: #fff !important; }
  .la-cs__btn--gold:hover { background: var(--beige); border-color: var(--beige); color: var(--g) !important; }
  .la-cs__btn svg { width: 16px; height: 10px; transition: transform .25s; }
  .la-cs__btn:hover svg { transform: translateX(4px); }

  .la-cs [data-rv] { opacity: 0; transform: translateY(28px); transition: opacity .9s ease, transform 1s cubic-bezier(.2, .7, .2, 1); }
  .la-cs [data-rv].is-in { opacity: 1; transform: none; }

  /* ===== 1. HERO ===== */
  .la-cs__hero { padding: 90px 0 110px; }
  .la-cs__hero .la-cs__wrap { display: grid; grid-template-columns: 1.05fr .95fr; gap: 70px; align-items: center; }
  .la-cs__hero h1 { font-size: clamp(46px, 6.2vw, 88px); line-height: 1.02; }
  .la-cs__hero h1 em { display: block; }
  .la-cs__hero .la-cs__lead { max-width: 48ch; margin: 28px 0 40px; }
  .la-cs__cta { display: flex; flex-wrap: wrap; gap: 14px; }
  .la-cs__facts { display: grid; grid-template-columns: repeat(4, auto); justify-content: start; gap: 0 40px;
    margin-top: 56px; padding-top: 28px; border-top: 1px solid rgba(31, 58, 46, .15); }
  .la-cs__facts b { display: block; font: italic 400 30px/1 "New York", ui-serif, Georgia, serif; }
  .la-cs__facts span { display: block; margin-top: 8px; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: rgba(31, 58, 46, .6); }
  .la-cs__visual { position: relative; height: 640px; }
  .la-cs__arch { position: absolute; top: 0; right: 0; width: 82%; height: 100%; border-radius: 999px 999px 14px 14px; overflow: hidden; background: var(--beige); }
  .la-cs__arch img { transform: translateY(var(--p, 0)) scale(1.12); }
  .la-cs__round { position: absolute; left: 0; bottom: 40px; width: 210px; height: 210px; border-radius: 50%; overflow: hidden;
    border: 8px solid var(--cream); background: var(--beige); box-shadow: 0 20px 50px rgba(31, 58, 46, .18); }
  .la-cs__seal { position: absolute; top: 60px; left: 4%; width: 140px; height: 140px; }
  .la-cs__seal svg { width: 100%; height: 100%; animation: la-cs-spin 22s linear infinite; }
  .la-cs__seal::after { content: "✦"; position: absolute; inset: 0; display: grid; place-items: center; color: var(--gold); font-size: 22px; }
  @keyframes la-cs-spin { to { transform: rotate(360deg); } }

  /* ===== 2. PROBLEM ===== */
  .la-cs__probs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 22px; }
  .la-cs__prob { padding: 40px 30px; border-radius: 14px; background: var(--cream); border: 1px solid rgba(31, 58, 46, .08); }
  .la-cs__prob .la-cs__ico { margin-bottom: 26px; background: #fff; }
  .la-cs__prob h3 { font-size: 22px; line-height: 1.3; margin-bottom: 12px; }
  .la-cs__prob p { font-size: 14.5px; line-height: 1.7; color: rgba(31, 58, 46, .7); }
  .la-cs__turn { margin: 64px auto 0 !important; max-width: 720px; text-align: center; font: italic 400 clamp(22px, 2.4vw, 30px)/1.45 "New York", ui-serif, Georgia, serif; }
  .la-cs__turn em { color: var(--gold); }

  /* ===== 3. BENEFITS ===== */
  .la-cs__bens { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0; border-top: 1px solid rgba(31, 58, 46, .12); border-left: 1px solid rgba(31, 58, 46, .12); }
  .la-cs__ben { padding: 48px 40px; border-right: 1px solid rgba(31, 58, 46, .12); border-bottom: 1px solid rgba(31, 58, 46, .12); transition: background .4s; }
  .la-cs__ben:hover { background: #fff; }
  .la-cs__ben .la-cs__ico { margin-bottom: 24px; }
  .la-cs__ben h3 { font-size: 23px; margin-bottom: 12px; }
  .la-cs__ben p { font-size: 15px; line-height: 1.7; color: rgba(31, 58, 46, .72); }

  /* ===== 4. FEATURES ===== */
  .la-cs__feat .la-cs__wrap { display: grid; grid-template-columns: .95fr 1.05fr; gap: 80px; align-items: center; }
  .la-cs__feat-img { position: relative; height: 620px; border-radius: 999px 999px 14px 14px; overflow: hidden; background: var(--beige); }
  .la-cs__feat-tag { position: absolute; left: 24px; bottom: 24px; padding: 16px 20px; border-radius: 12px; background: rgba(247, 244, 236, .94);
    font-size: 12px; letter-spacing: 1.5px; text-transform: uppercase; }
  .la-cs__feat-tag b { display: block; margin-bottom: 4px; font: italic 400 26px/1 "New York", ui-serif, Georgia, serif; letter-spacing: 0; text-transform: none; color: var(--gold); }
  .la-cs__feat .la-cs__lead { margin: 22px 0 40px; }
  .la-cs__step { display: grid; grid-template-columns: 64px 1fr; gap: 20px; padding: 26px 0; border-top: 1px solid rgba(31, 58, 46, .12); }
  .la-cs__step:last-child { border-bottom: 1px solid rgba(31, 58, 46, .12); }
  .la-cs__step-n { font: italic 400 38px/1 "New York", ui-serif, Georgia, serif; color: var(--lg); }
  .la-cs__step h3 { font-size: 23px; margin-bottom: 8px; }
  .la-cs__step p { font-size: 15px; line-height: 1.7; color: rgba(31, 58, 46, .72); }
  .la-cs__tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .la-cs__tags span { padding: 7px 14px; border-radius: 99px; background: var(--beige); font-size: 12px; }

  /* ===== 5. SOCIAL PROOF ===== */
  .la-cs__score { display: flex; justify-content: center; align-items: center; gap: 18px; margin-top: 26px; }
  .la-cs__score b { font: italic 400 44px/1 "New York", ui-serif, Georgia, serif; }
  .la-cs__score span { font-size: 13px; letter-spacing: 1px; color: rgba(31, 58, 46, .65); text-align: left; }
  .la-cs__stars { color: var(--gold); letter-spacing: 4px; font-size: 14px; }
  .la-cs__revs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .la-cs__rev { display: flex; flex-direction: column; padding: 42px 36px; border-radius: 14px; background: var(--cream); border: 1px solid rgba(31, 58, 46, .08); }
  .la-cs__rev p { flex: 1; margin: 20px 0 28px !important; font: italic 400 19px/1.55 "New York", ui-serif, Georgia, serif; }
  .la-cs__who { display: flex; align-items: center; gap: 14px; }
  .la-cs__ava { width: 50px; height: 50px; border-radius: 50%; overflow: hidden; display: grid; place-items: center; background: var(--beige);
    font: italic 400 18px/1 "New York", ui-serif, Georgia, serif; color: var(--gold); }
  .la-cs__who b { display: block; font-weight: 500; font-size: 15px; }
  .la-cs__who span { font-size: 12px; letter-spacing: 1px; opacity: .6; }

  /* ===== 6. OFFER ===== */
  .la-cs__offer { display: grid; grid-template-columns: 1.1fr .9fr; border-radius: 18px; overflow: hidden; background: var(--g); color: var(--beige); }
  .la-cs__offer-l { padding: 70px 64px; }
  .la-cs__offer-l h2 { margin-bottom: 30px; }
  .la-cs__incl { margin: 0; padding: 0; list-style: none; display: grid; grid-template-columns: 1fr 1fr; gap: 0 30px; }
  .la-cs__incl li { position: relative; padding: 14px 0 14px 28px; border-top: 1px solid rgba(244, 239, 230, .14); font-size: 15px; }
  .la-cs__incl li::before { content: "✓"; position: absolute; left: 0; top: 14px; color: var(--gold); }
  .la-cs__offer-r { margin: 18px; padding: 56px 46px; border-radius: 14px; background: var(--cream); color: var(--g); display: flex; flex-direction: column; justify-content: center; text-align: center; }
  .la-cs__sale { align-self: center; margin-bottom: 22px; padding: 7px 16px; border-radius: 99px; background: var(--gold); color: #fff; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; }
  .la-cs__offer-r h3 { font-size: 30px; }
  .la-cs__offer-sub { margin-top: 8px !important; font-size: 13px; letter-spacing: 1px; color: rgba(31, 58, 46, .6); }
  .la-cs__old { margin-top: 30px !important; font-size: 18px; color: rgba(31, 58, 46, .45); text-decoration: line-through; }
  .la-cs__price { margin: 6px 0 8px !important; font: 400 56px/1 "New York", ui-serif, Georgia, serif; }
  .la-cs__save { margin-bottom: 30px !important; font-size: 13px; color: var(--gold); letter-spacing: .5px; }
  .la-cs__offer-r .la-cs__btn { width: 100%; }
  .la-cs__offer-note { margin-top: 18px !important; font-size: 12.5px; color: rgba(31, 58, 46, .6); line-height: 1.6; }
  .la-cs__others { display: flex; justify-content: center; flex-wrap: wrap; gap: 14px 40px; margin-top: 34px; font-size: 14px; color: rgba(31, 58, 46, .7); }
  .la-cs__others b { font-weight: 500; color: var(--g); }

  /* ===== 7. COMPARISON ===== */
  .la-cs__tbl-wrap { overflow-x: auto; border-radius: 14px; background: #fff; border: 1px solid rgba(31, 58, 46, .08); }
  .la-cs__tbl { width: 100%; min-width: 680px; border-collapse: collapse; }
  .la-cs__tbl th, .la-cs__tbl td { padding: 22px 24px; text-align: center; border-bottom: 1px solid rgba(31, 58, 46, .08); font-size: 15px; }
  .la-cs__tbl tr:last-child td { border-bottom: 0; }
  .la-cs__tbl th { font: 400 19px/1.3 "New York", ui-serif, Georgia, serif; vertical-align: bottom; }
  .la-cs__tbl th small { display: block; margin-top: 6px; font: 400 11px/1 var(--font-body-family); letter-spacing: 2px; text-transform: uppercase; opacity: .55; }
  .la-cs__tbl td:first-child, .la-cs__tbl th:first-child { text-align: left; }
  .la-cs__tbl .is-us { background: var(--g); color: var(--beige); }
  .la-cs__tbl th.is-us { border-radius: 14px 14px 0 0; color: var(--beige); }
  .la-cs__tbl th.is-us small { color: var(--lg); opacity: 1; }
  .la-cs__tbl td.is-us { border-bottom-color: rgba(244, 239, 230, .12); }
  .la-cs__y, .la-cs__n { display: inline-grid; place-items: center; width: 30px; height: 30px; border-radius: 50%; font-size: 14px; }
  .la-cs__y { background: rgba(184, 151, 90, .18); color: var(--gold); }
  .is-us .la-cs__y { background: var(--gold); color: #fff; }
  .la-cs__n { background: rgba(31, 58, 46, .06); color: rgba(31, 58, 46, .35); }
  .la-cs__part { font-size: 13px; color: rgba(31, 58, 46, .55); }

  /* ===== 8. FAQ ===== */
  .la-cs__faq { max-width: 820px; margin: 0 auto; }
  .la-cs__faq details { border-bottom: 1px solid rgba(31, 58, 46, .14); }
  .la-cs__faq summary { list-style: none; display: flex; justify-content: space-between; align-items: center; gap: 20px;
    padding: 26px 0; cursor: pointer; font: 400 21px/1.3 "New York", ui-serif, Georgia, serif; }
  .la-cs__faq summary::-webkit-details-marker { display: none; }
  .la-cs__plus { position: relative; flex-shrink: 0; width: 36px; height: 36px; border-radius: 50%; border: 1px solid rgba(31, 58, 46, .25); }
  .la-cs__plus::before, .la-cs__plus::after { content: ""; position: absolute; left: 50%; top: 50%; width: 12px; height: 1px; background: var(--g); transform: translate(-50%, -50%); transition: transform .3s; }
  .la-cs__plus::after { transform: translate(-50%, -50%) rotate(90deg); }
  .la-cs__faq details[open] .la-cs__plus::after { transform: translate(-50%, -50%) rotate(0); }
  .la-cs__faq details p { padding: 0 56px 26px 0; font-size: 15.5px; line-height: 1.75; color: rgba(31, 58, 46, .72); }

  /* ===== 9. FINAL CTA ===== */
  .la-cs__final { padding: 0 24px 130px; }
  .la-cs__final-box { max-width: 1240px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; border-radius: 18px; overflow: hidden; background: var(--g); color: var(--beige); }
  .la-cs__final-info { padding: 80px 70px; display: flex; flex-direction: column; justify-content: center; }
  .la-cs__final-info h2 { font-size: clamp(38px, 4.8vw, 64px); }
  .la-cs__final-info .la-cs__lead { margin: 24px 0 36px; color: rgba(244, 239, 230, .75); }
  .la-cs__seats { display: flex; align-items: center; gap: 12px; font-size: 13px; letter-spacing: 1.5px; text-transform: uppercase; color: var(--lg); }
  .la-cs__seats i { width: 10px; height: 10px; border-radius: 50%; background: var(--gold); box-shadow: 0 0 0 0 rgba(184, 151, 90, .6); animation: la-cs-pulse 2s infinite; }
  @keyframes la-cs-pulse { 70% { box-shadow: 0 0 0 12px rgba(184, 151, 90, 0); } 100% { box-shadow: 0 0 0 0 rgba(184, 151, 90, 0); } }
  .la-cs__form { margin: 18px; padding: 54px 48px; border-radius: 14px; background: var(--cream); color: var(--g); }
  .la-cs__form h3 { font-size: 30px; margin-bottom: 30px; }
  .la-cs__row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .la-cs__field { margin-bottom: 18px; }
  .la-cs__field label { display: block; margin-bottom: 8px; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: var(--gold); }
  .la-cs__field input, .la-cs__field select, .la-cs__field textarea { width: 100%; padding: 15px 16px; border-radius: 10px;
    border: 1px solid rgba(31, 58, 46, .2); background: #fff; color: var(--g); font: 400 15px/1.4 var(--font-body-family);
    transition: border-color .2s; -webkit-appearance: none; appearance: none; }
  .la-cs__field select { background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 10 6'%3E%3Cpath d='M1 1l4 4 4-4' fill='none' stroke='%231F3A2E' stroke-width='1.2'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 16px center; background-size: 10px 6px; padding-right: 40px; }
  .la-cs__field textarea { min-height: 100px; resize: vertical; }
  .la-cs__field input:focus, .la-cs__field select:focus, .la-cs__field textarea:focus { outline: none; border-color: var(--gold); }
  .la-cs__form .la-cs__btn { width: 100%; margin-top: 6px; }
  .la-cs__note { margin-top: 16px !important; font-size: 12.5px; text-align: center; opacity: .6; }
  .la-cs__ok, .la-cs__err { margin-bottom: 22px !important; padding: 14px 16px; border-radius: 10px; font-size: 14px; }
  .la-cs__ok { background: rgba(184, 151, 90, .15); }
  .la-cs__err { background: rgba(180, 60, 60, .08); color: #8a2f2f; }
  .la-cs__err ul { margin: 0; padding-left: 18px; }

  /* ===== Responsive ===== */
  @media (max-width: 990px) {
    .la-cs__sec { padding: 96px 0; }
    .la-cs__hero .la-cs__wrap, .la-cs__feat .la-cs__wrap, .la-cs__offer, .la-cs__final-box { grid-template-columns: 1fr; gap: 56px; }
    .la-cs__offer, .la-cs__final-box { gap: 0; }
    .la-cs__visual { height: 520px; }
    .la-cs__probs { grid-template-columns: repeat(2, 1fr); }
    .la-cs__bens { grid-template-columns: repeat(2, 1fr); }
    .la-cs__revs { grid-template-columns: 1fr; max-width: 560px; margin: 0 auto; }
    .la-cs__feat-img { height: 480px; max-width: 460px; }
    .la-cs__offer-l, .la-cs__final-info { padding: 60px 40px 30px; }
  }
  @media (max-width: 749px) {
    .la-cs__hero { padding: 56px 0 80px; }
    .la-cs__facts { grid-template-columns: repeat(2, auto); gap: 26px 40px; }
    .la-cs__visual { height: 430px; }
    .la-cs__round { width: 140px; height: 140px; bottom: 20px; border-width: 6px; }
    .la-cs__seal { width: 100px; height: 100px; top: 30px; }
    .la-cs__cta .la-cs__btn { width: 100%; }
    .la-cs__probs, .la-cs__bens { grid-template-columns: 1fr; }
    .la-cs__ben { padding: 38px 28px; }
    .la-cs__feat-img { height: 400px; }
    .la-cs__incl { grid-template-columns: 1fr; }
    .la-cs__offer-l { padding: 50px 26px 20px; }
    .la-cs__offer-r { margin: 10px; padding: 44px 24px; }
    .la-cs__price { font-size: 46px; }
    .la-cs__row { grid-template-columns: 1fr; gap: 0; }
    .la-cs__final { padding: 0 12px 90px; }
    .la-cs__final-info { padding: 52px 26px 20px; }
    .la-cs__form { margin: 10px; padding: 36px 22px; }
    .la-cs__faq details p { padding-right: 0; }
  }
  @media (prefers-reduced-motion: reduce) {
    .la-cs *, .la-cs *::before, .la-cs *::after { animation: none !important; transition: none !important; }
    .la-cs [data-rv] { opacity: 1; transform: none; }
  }
</style>

<div class="la-cs" data-la-cs>

  <!-- ===== 1. HERO ===== -->
  <section class="la-cs__hero">
    <div class="la-cs__wrap">
      <div>
        <span class="la-cs__eyebrow" data-rv>L'Atelier · Pastry School by L'Amandier</span>
        <h1 data-rv>Learn the Art of <em>French Pastry</em></h1>
        <p class="la-cs__lead" data-rv>A six-week, hands-on masterclass in our Yerevan atelier. Bake éclairs, macarons and croissants like a Parisian pâtissier, in groups of eight or fewer.</p>
        <div class="la-cs__cta" data-rv>
          <a class="la-cs__btn la-cs__btn--fill" href="#la-cs-register">
            Reserve your seat
            <svg viewBox="0 0 18 10" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true"><path d="M0 5h16M12 1l4 4-4 4"/></svg>
          </a>
          <a class="la-cs__btn la-cs__btn--line" href="#la-cs-offer">See the offer</a>
        </div>
        <div class="la-cs__facts" data-rv>
          <div><b>6</b><span>Weeks</span></div>
          <div><b>12</b><span>Sessions</span></div>
          <div><b>8</b><span>Students max</span></div>
          <div><b>4.9</b><span>Rating</span></div>
        </div>
      </div>
      <div class="la-cs__visual" data-rv>
        <div class="la-cs__arch" data-la-par>
          {%- if la_img_hero != '' -%}
            <img src="{{ la_img_hero }}" alt="French pastry masterclass" loading="eager">
          {%- elsif la_i1 -%}
            {{ la_i1 | image_url: width: 1200 | image_tag: alt: 'French pastry masterclass', loading: 'eager' }}
          {%- endif -%}
        </div>
        <div class="la-cs__round">
          {%- if la_i2 -%}{{ la_i2 | image_url: width: 500 | image_tag: alt: 'Pastry detail', loading: 'lazy' }}{%- endif -%}
        </div>
        <div class="la-cs__seal" aria-hidden="true">
          <svg viewBox="0 0 100 100">
            <defs><path id="la-cs-circle" d="M50,50 m-38,0 a38,38 0 1,1 76,0 a38,38 0 1,1 -76,0"/></defs>
            <text font-size="9.2" letter-spacing="3.2" fill="#1F3A2E" font-family="Georgia, serif"><textPath href="#la-cs-circle">L'ATELIER · PÂTISSERIE · MASTERCLASS ·</textPath></text>
          </svg>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 2. PROBLEM ===== -->
  <section class="la-cs__sec la-cs__white">
    <div class="la-cs__wrap">
      <div class="la-cs__head" data-rv>
        <span class="la-cs__eyebrow">Sound familiar?</span>
        <h2>French pastry feels <em>impossible</em> at home</h2>
      </div>
      <div class="la-cs__probs">
        <div class="la-cs__prob" data-rv>
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><path d="M4 4h12l4 4v12H4z"/><path d="M8 12h8M8 16h5"/><path d="M15 4v5h5"/></svg></div>
          <h3>Recipes that just don't work</h3>
          <p>You follow every step, but the choux collapses and the macarons crack.</p>
        </div>
        <div class="la-cs__prob" data-rv>
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><rect x="3" y="5" width="18" height="12" rx="2"/><path d="M10 9l4 2-4 2z"/><path d="M8 21h8"/></svg></div>
          <h3>Videos can't correct you</h3>
          <p>No one sees your dough, your piping or your oven, so mistakes repeat.</p>
        </div>
        <div class="la-cs__prob" data-rv>
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><circle cx="8" cy="8" r="3"/><circle cx="17" cy="9" r="2.5"/><path d="M2 20c0-3.3 2.7-6 6-6s6 2.7 6 6"/><path d="M14 15.5c.9-.6 1.9-1 3-1 2.8 0 5 2.2 5 5"/></svg></div>
          <h3>Crowded classes</h3>
          <p>Twenty people, one chef. You watch more than you actually bake.</p>
        </div>
        <div class="la-cs__prob" data-rv>
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><circle cx="12" cy="12" r="9"/><path d="M15 9.5c-.5-1-1.6-1.5-3-1.5-1.7 0-3 .9-3 2s1.3 1.7 3 2 3 .9 3 2-1.3 2-3 2c-1.4 0-2.5-.5-3-1.5M12 6v2M12 16v2"/></svg></div>
          <h3>Costly trial and error</h3>
          <p>Butter, almond flour, chocolate. Every failed batch goes straight to the bin.</p>
        </div>
      </div>
      <p class="la-cs__turn" data-rv>It's not you, it's the <em>missing technique</em>. That's exactly what we teach.</p>
    </div>
  </section>

  <!-- ===== 3. BENEFITS ===== -->
  <section class="la-cs__sec">
    <div class="la-cs__wrap">
      <div class="la-cs__head" data-rv>
        <span class="la-cs__eyebrow">Why L'Atelier</span>
        <h2>What you'll <em>gain</em></h2>
      </div>
      <div class="la-cs__bens" data-rv>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><path d="M12 3l2.6 5.6 6 .7-4.5 4.1 1.2 6L12 16.4 6.7 19.4l1.2-6L3.4 9.3l6-.7z"/></svg></div>
          <h3>Real confidence</h3>
          <p>Understand why each step matters, so you can bake without a recipe in front of you.</p>
        </div>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4.4 3.6-8 8-8s8 3.6 8 8"/></svg></div>
          <h3>Personal attention</h3>
          <p>Eight students max. The chef corrects your technique in real time.</p>
        </div>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><path d="M3 10h18v10H3z"/><path d="M7 10V6a5 5 0 0110 0v4"/></svg></div>
          <h3>Pro tools, zero cost</h3>
          <p>Ingredients, molds, thermometers, aprons. Everything is ready at your station.</p>
        </div>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><path d="M3 8h18v12H3z"/><path d="M3 8l9 6 9-6"/><path d="M8 4h8"/></svg></div>
          <h3>Sweet results to share</h3>
          <p>Go home after every session with a gift box of what you made.</p>
        </div>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><path d="M5 4h11a3 3 0 013 3v13H8a3 3 0 01-3-3z"/><path d="M5 17a3 3 0 013-3h11"/></svg></div>
          <h3>Recipes for life</h3>
          <p>A printed recipe book with the chef's notes, scaled for your home kitchen.</p>
        </div>
        <div class="la-cs__ben">
          <div class="la-cs__ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3"><circle cx="12" cy="9" r="6"/><path d="M8.5 14l-1.5 7 5-3 5 3-1.5-7"/></svg></div>
          <h3>A certificate</h3>
          <p>Finish with an L'Atelier certificate, a strong first step for a career in pastry.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 4. FEATURES ===== -->
  <section class="la-cs__sec la-cs__white la-cs__feat">
    <div class="la-cs__wrap">
      <div class="la-cs__feat-img" data-rv>
        {%- if la_img_feat != '' -%}
          <img src="{{ la_img_feat }}" alt="Inside the atelier" loading="lazy">
        {%- elsif la_i3 -%}
          {{ la_i3 | image_url: width: 1000 | image_tag: alt: 'Inside the atelier', loading: 'lazy' }}
        {%- endif -%}
        <div class="la-cs__feat-tag"><b>Tue &amp; Thu</b>18:30 – 21:30</div>
      </div>
      <div data-rv>
        <span class="la-cs__eyebrow">How it works</span>
        <h2>From first fold to <em>final showpiece</em></h2>
        <p class="la-cs__lead">Twelve evening sessions in a professional kitchen. Each one builds on the last.</p>

        <div class="la-cs__step">
          <span class="la-cs__step-n">01</span>
          <div>
            <h3>Six classic modules</h3>
            <p>One French classic per week, from the basics to advanced techniques.</p>
            <div class="la-cs__tags"><span>Choux</span><span>Macarons</span><span>Croissants</span><span>Tarts</span><span>Entremets</span><span>Chocolate</span></div>
          </div>
        </div>
        <div class="la-cs__step">
          <span class="la-cs__step-n">02</span>
          <div>
            <h3>Your own marble station</h3>
            <p>You bake everything yourself, start to finish. No sharing and no watching from the back.</p>
          </div>
        </div>
        <div class="la-cs__step">
          <span class="la-cs__step-n">03</span>
          <div>
            <h3>Chef demo, then you</h3>
            <p>The chef shows each step up close, then guides you one-on-one while you repeat it.</p>
          </div>
        </div>
        <div class="la-cs__step">
          <span class="la-cs__step-n">04</span>
          <div>
            <h3>Signature dessert &amp; graduation</h3>
            <p>In the final week you design your own entremet and present it to the chef.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 5. SOCIAL PROOF ===== -->
  <section class="la-cs__sec">
    <div class="la-cs__wrap">
      <div class="la-cs__head" data-rv>
        <span class="la-cs__eyebrow">Loved by our students</span>
        <h2>Sweet <em>words</em></h2>
        <div class="la-cs__score">
          <b>4.9</b>
          <div><div class="la-cs__stars">★★★★★</div><span>from 600+ graduates</span></div>
        </div>
      </div>
      <div class="la-cs__revs">
        <div class="la-cs__rev" data-rv>
          <div class="la-cs__stars">★★★★★</div>
          <p>I had never made choux before. By week six I presented my own entremet, and I still can't believe it.</p>
          <div class="la-cs__who">
            <span class="la-cs__ava">{%- if la_i4 -%}{{ la_i4 | image_url: width: 120 | image_tag: alt: '' }}{%- else -%}A{%- endif -%}</span>
            <div><b>Anna K.</b><span>Full Masterclass · 2026</span></div>
          </div>
        </div>
        <div class="la-cs__rev" data-rv>
          <div class="la-cs__stars">★★★★★</div>
          <p>Calm, precise and so much fun. The small group made it feel like a private lesson.</p>
          <div class="la-cs__who"><span class="la-cs__ava">M</span><div><b>Mark T.</b><span>Full Masterclass · 2025</span></div></div>
        </div>
        <div class="la-cs__rev" data-rv>
          <div class="la-cs__stars">★★★★★</div>
          <p>My croissants finally have layers! Worth every dram, and the recipe book is a treasure.</p>
          <div class="la-cs__who"><span class="la-cs__ava">L</span><div><b>Lilit S.</b><span>Full Masterclass · 2026</span></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 6. OFFER ===== -->
  <section class="la-cs__sec la-cs__white" id="la-cs-offer" style="padding-bottom: 110px;">
    <div class="la-cs__wrap">
      <div class="la-cs__offer" data-rv>
        <div class="la-cs__offer-l">
          <span class="la-cs__eyebrow">What you get</span>
          <h2>Everything you need, <em>all included</em></h2>
          <ul class="la-cs__incl">
            <li>12 hands-on sessions</li>
            <li>All ingredients</li>
            <li>Personal marble station</li>
            <li>Pro tools &amp; apron</li>
            <li>Printed recipe book</li>
            <li>Gift box every session</li>
            <li>Chef's 1-on-1 feedback</li>
            <li>L'Atelier certificate</li>
          </ul>
        </div>
        <div class="la-cs__offer-r">
          <span class="la-cs__sale">Early bird · −17%</span>
          <h3>Full Masterclass</h3>
          <p class="la-cs__offer-sub">6 weeks · Next cohort January 2027</p>
          <p class="la-cs__old">240,000 ֏</p>
          <p class="la-cs__price">199,000 ֏</p>
          <p class="la-cs__save">You save 41,000 ֏ · Pay in 2 installments</p>
          <a class="la-cs__btn la-cs__btn--fill" href="#la-cs-register" data-plan="Full Masterclass">
            Claim my seat
            <svg viewBox="0 0 18 10" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true"><path d="M0 5h16M12 1l4 4-4 4"/></svg>
          </a>
          <p class="la-cs__offer-note">Early bird price ends 31 December.<br>Free reschedule within 3 months.</p>
        </div>
      </div>
      <div class="la-cs__others" data-rv>
        <span>Just curious? <b>Weekend Workshop, 35,000 ֏</b></span>
        <span>Want it private? <b>Private Class, 60,000 ֏</b></span>
      </div>
    </div>
  </section>

  <!-- ===== 7. COMPARISON ===== -->
  <section class="la-cs__sec">
    <div class="la-cs__wrap">
      <div class="la-cs__head" data-rv>
        <span class="la-cs__eyebrow">Compare</span>
        <h2>Why not just <em>watch online?</em></h2>
      </div>
      <div class="la-cs__tbl-wrap" data-rv>
        <table class="la-cs__tbl">
          <thead>
            <tr>
              <th></th>
              <th class="is-us">L'Atelier<small>Masterclass</small></th>
              <th>Online video course<small>Self-paced</small></th>
              <th>Group cooking class<small>15–20 people</small></th>
            </tr>
          </thead>
          <tbody>
            <tr><td>Hands-on baking at your own station</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td><td><span class="la-cs__part">Shared</span></td></tr>
            <tr><td>Chef corrects your technique live</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td><td><span class="la-cs__part">Rarely</span></td></tr>
            <tr><td>Max 8 students per group</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td><td><span class="la-cs__n">✕</span></td></tr>
            <tr><td>Ingredients &amp; pro tools included</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td><td><span class="la-cs__y">✓</span></td></tr>
            <tr><td>Full French pastry program</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td></tr>
            <tr><td>Take your creations home</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__n">✕</span></td><td><span class="la-cs__part">Sometimes</span></td></tr>
            <tr><td>Certificate</td><td class="is-us"><span class="la-cs__y">✓</span></td><td><span class="la-cs__part">Online only</span></td><td><span class="la-cs__n">✕</span></td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- ===== 8. FAQ ===== -->
  <section class="la-cs__sec la-cs__white">
    <div class="la-cs__wrap">
      <div class="la-cs__head" data-rv>
        <span class="la-cs__eyebrow">Good to know</span>
        <h2>Questions</h2>
      </div>
      <div class="la-cs__faq" data-rv>
        <details><summary>Do I need any experience?<span class="la-cs__plus" aria-hidden="true"></span></summary>
          <p>Not at all. We start from the basics, and the chef adapts every session to your level.</p></details>
        <details><summary>What should I bring?<span class="la-cs__plus" aria-hidden="true"></span></summary>
          <p>Just yourself and comfortable shoes. Aprons, tools, ingredients and boxes are all provided.</p></details>
        <details><summary>Which language are the classes in?<span class="la-cs__plus" aria-hidden="true"></span></summary>
          <p>Armenian and English. The recipe book is available in both languages.</p></details>
        <details><summary>What if I miss a session?<span class="la-cs__plus" aria-hidden="true"></span></summary>
          <p>Join the same module with the next cohort, free of charge, within three months.</p></details>
        <details><summary>Can I give the course as a gift?<span class="la-cs__plus" aria-hidden="true"></span></summary>
          <p>Yes. We prepare a beautifully packaged gift certificate for every format.</p></details>
      </div>
    </div>
  </section>

  <!-- ===== 9. FINAL CTA ===== -->
  <section class="la-cs__final" id="la-cs-register" style="padding-top: 130px;">
    <div class="la-cs__final-box" data-rv>
      <div class="la-cs__final-info">
        <span class="la-cs__eyebrow">Your apron is waiting</span>
        <h2>Stop dreaming about pastry. <em>Start making it.</em></h2>
        <p class="la-cs__lead">Six weeks from now you could be pulling your own golden croissants from the oven. Reserve your place today, and we'll confirm within 24 hours.</p>
        <p class="la-cs__seats"><i></i>Only 8 seats per cohort</p>
      </div>

      {%- form 'contact', id: 'LaCourseForm', class: 'la-cs__form' -%}
        <h3>Reserve my seat</h3>
        {%- if form.posted_successfully? -%}
          <p class="la-cs__ok">Thank you! Your request has been sent, and we'll contact you very soon. ✦</p>
        {%- endif -%}
        {%- if form.errors -%}
          <div class="la-cs__err">{{ form.errors | default_errors }}</div>
        {%- endif -%}
        <div class="la-cs__row">
          <div class="la-cs__field">
            <label for="LaCsName">Name</label>
            <input id="LaCsName" type="text" name="contact[name]" autocomplete="name" required>
          </div>
          <div class="la-cs__field">
            <label for="LaCsPhone">Phone</label>
            <input id="LaCsPhone" type="tel" name="contact[phone]" autocomplete="tel">
          </div>
        </div>
        <div class="la-cs__field">
          <label for="LaCsEmail">Email</label>
          <input id="LaCsEmail" type="email" name="contact[email]" autocomplete="email" required>
        </div>
        <div class="la-cs__field">
          <label for="LaCsPlan">Format</label>
          <select id="LaCsPlan" name="contact[Course]">
            <option>Full Masterclass</option>
            <option>Weekend Workshop</option>
            <option>Private Class</option>
            <option>Gift certificate</option>
          </select>
        </div>
        <div class="la-cs__field">
          <label for="LaCsMsg">Message (optional)</label>
          <textarea id="LaCsMsg" name="contact[body]" placeholder="Preferred dates, questions…"></textarea>
        </div>
        <button type="submit" class="la-cs__btn la-cs__btn--fill">
          Reserve my seat
          <svg viewBox="0 0 18 10" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true"><path d="M0 5h16M12 1l4 4-4 4"/></svg>
        </button>
        <p class="la-cs__note">No payment now. We'll confirm everything with you first.</p>
      {%- endform -%}
    </div>
  </section>
</div>

<script>
  (function () {
    var root = document.querySelector('[data-la-cs]:not([data-ready])');
    if (!root) return;
    root.setAttribute('data-ready', '');
    var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    /* Reveal on scroll */
    var items = root.querySelectorAll('[data-rv]');
    if (reduce || !('IntersectionObserver' in window)) {
      items.forEach(function (el) { el.classList.add('is-in'); });
    } else {
      var io = new IntersectionObserver(function (entries) {
        entries.forEach(function (e) { if (e.isIntersecting) { e.target.classList.add('is-in'); io.unobserve(e.target); } });
      }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
      items.forEach(function (el, i) { el.style.transitionDelay = (i % 4) * 0.08 + 's'; io.observe(el); });
    }

    /* Buttons → preselect format + smooth scroll */
    var select = root.querySelector('#LaCsPlan');
    root.querySelectorAll('a[href^="#la-cs-"]').forEach(function (a) {
      a.addEventListener('click', function (e) {
        var t = document.querySelector(a.getAttribute('href'));
        if (!t) return;
        e.preventDefault();
        if (select && a.dataset.plan) select.value = a.dataset.plan;
        t.scrollIntoView({ behavior: reduce ? 'auto' : 'smooth', block: 'start' });
      });
    });

    /* Gentle parallax on hero arch */
    if (reduce) return;
    var par = root.querySelector('[data-la-par]');
    var img = par && par.querySelector('img');
    if (!img) return;
    var ticking = false;
    function frame() {
      ticking = false;
      var r = par.getBoundingClientRect();
      if (r.bottom < 0 || r.top > window.innerHeight) return;
      img.style.setProperty('--p', ((r.top + r.height / 2 - window.innerHeight / 2) * -0.08).toFixed(1) + 'px');
    }
    window.addEventListener('scroll', function () { if (!ticking) { ticking = true; requestAnimationFrame(frame); } }, { passive: true });
    frame();
  })();
</script>
