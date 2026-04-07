<script lang="ts">
  // Pricing — KawanBantu
  // Structure: (1) Platform free + 5% fee — prominent at top
  //            (2) Service bundles — clearly "bundling layanan", not SaaS tier list
  //            (3) A la carte individual services
  //            (4) FAQ + CTA

  const bundles = [
    {
      name: 'Starter',
      price: 'Rp299.000',
      period: '/bulan',
      desc: 'Untuk NGO yang baru mulai serius dan butuh bantuan mengelola platform hariannya.',
      badge: null,
      includes: [
        'Platform Management (kelola platform harian)',
        'Monitoring performa campaign',
        'Koordinasi via WhatsApp',
        'Laporan bulanan',
      ],
      note: 'Cocok untuk: NGO yang sudah terdaftar dan ingin platform-nya dikelola dengan baik tanpa harus ngurusin sendiri.',
      cta: 'Mulai Starter',
    },
    {
      name: 'Pro',
      price: 'Rp5.000.000',
      period: '/bulan',
      desc: 'Untuk NGO yang siap scale dan ingin hasil iklan yang jauh lebih besar dari kampanye Meta mereka.',
      badge: 'Paling Banyak Dipilih',
      includes: [
        'Semua yang ada di Starter',
        'BantuAds — pengelolaan iklan Meta lengkap',
        'Strategi campaign dan 3 hook variant per iklan',
        'Conversion API terintegrasi penuh',
        'Content Consulting (strategi narasi bulanan)',
        'Review konten mingguan',
      ],
      note: 'Cocok untuk: NGO dengan budget iklan aktif yang mau ROAS lebih tinggi dan strategi konten yang lebih tajam.',
      cta: 'Mulai Pro',
    },
    {
      name: 'Enterprise',
      price: 'Rp10.900.000',
      period: '/bulan',
      desc: 'Untuk NGO yang ingin transformasi fundraising menyeluruh, dari strategi sampai eksekusi dan pengembangan tim.',
      badge: null,
      includes: [
        'Semua yang ada di Pro',
        'Fundraising Consulting mendalam (5 sesi strategy meeting)',
        'Strategy deck khusus organisasimu',
        '2 bulan pendampingan eksekusi langsung',
        'Team Fundraising Workshop (pelatihan tim internal)',
        'Audit penuh: platform, konten, dan iklan',
        'Rekomendasi donor retention',
      ],
      note: 'Cocok untuk: NGO besar atau yang dalam tahap pertumbuhan signifikan dan butuh tim ahli yang benar-benar masuk ke dalamnya.',
      cta: 'Diskusi Enterprise',
    },
  ];

  const alacarte = [
    {
      category: 'Platform',
      items: [
        { name: 'Platform Fundraising', price: 'Gratis selamanya', note: '5% per penarikan dana' },
      ],
    },
    {
      category: 'BantuAds',
      items: [
        { name: 'Meta Ads Management', price: 'Termasuk di bundle Pro & Enterprise', note: 'Budget iklan ditanggung client. Tanya harga standalone.' },
        { name: 'Video Content (3 hook variant)', price: 'Rp300.000/video', note: 'Per video, format vertikal, siap tayang di Meta' },
      ],
    },
    {
      category: 'BantuConsulting',
      items: [
        { name: 'Platform Management', price: 'Rp299.000/bulan', note: 'Kelola platform harianmu' },
        { name: 'Content Consulting', price: 'Rp1.500.000/bulan', note: '4 sesi/bulan, strategi narasi dan review konten' },
        { name: 'Fundraising Consulting', price: 'Rp4.900.000/bulan', note: '5 sesi + strategy deck + 2 bulan pendampingan' },
        { name: 'Team Fundraising Workshop', price: 'Custom', note: 'Training seharian, kurikulum bisa dikustomisasi' },
        { name: 'Custom Education', price: 'Custom', note: 'Program edukasi khusus untuk kebutuhan spesifik organisasimu' },
      ],
    },
    {
      category: 'Edukasi',
      items: [
        { name: 'Fundraising Masterclass', price: 'Rp299.000', note: '5 jam, 7 modul, akses selamanya' },
        { name: 'Webinar Bulanan', price: 'Gratis', note: 'Terbuka untuk semua, 1x/bulan' },
      ],
    },
    {
      category: 'Events',
      items: [
        { name: 'Offline NGO Meetup', price: 'Berbayar', note: '1x/bulan, tanya harga ke tim kami' },
        { name: 'Fundraising Clinic', price: 'Berbayar', note: '2x/bulan, hands-on dan intensif' },
        { name: 'Pelatihan Intensif', price: 'Berbayar', note: '1x/kuartal, seharian penuh' },
      ],
    },
    {
      category: 'Tools Gratis',
      items: [
        { name: 'Fundraising Readiness Assessment', price: 'Gratis', note: 'Cek kondisi fundraisingmu sekarang' },
        { name: 'Konsultasi Awal', price: 'Gratis', note: 'Diskusi dengan tim kami sebelum memutuskan' },
      ],
    },
  ];

  const faqs = [
    {
      q: 'Apakah benar platformnya gratis selamanya?',
      a: 'Ya, benar. Platform KawanBantu gratis untuk selalu digunakan. Kami hanya mengambil 5% dari setiap dana yang berhasil ditarik. Kalau kamu tidak menarik dana, kami tidak dapat apa-apa.',
    },
    {
      q: 'Bundle ini berbeda dengan SaaS biasa, apa maksudnya?',
      a: 'Di SaaS biasa, kamu bayar untuk akses fitur. Di KawanBantu, platform sudah gratis. Yang ada di bundle adalah layanan dari tim manusia kami — platform management, ads management, consulting. Jadi kamu tidak bayar untuk "upgrade akses", tapi untuk kerja nyata dari tim ahli.',
    },
    {
      q: 'Bisa beli layanan satu-satu tanpa bundle?',
      a: 'Bisa. Semua layanan tersedia secara a la carte. Bundle hanya pilihan kalau kamu mau kombinasi yang lebih hemat.',
    },
    {
      q: 'Bagaimana cara memulai?',
      a: 'Mulai dengan konsultasi gratis. Tim kami akan bantu memahami kondisi organisasimu dan merekomendasikan langkah yang paling tepat. Tidak ada tekanan untuk langsung membeli.',
    },
    {
      q: 'Apakah data donatur saya aman?',
      a: 'Ya. Data donaturmu 100% milikmu dan bisa diexport kapan saja. Kami tidak pernah menggunakan data donaturmu untuk kepentingan kami atau pihak ketiga.',
    },
    {
      q: 'Saya NGO kecil, apakah KawanBantu cocok untuk saya?',
      a: 'Justru KawanBantu dirancang untuk semua skala. Platform gratis cocok untuk NGO yang baru mulai. Tidak perlu langsung ambil bundle — mulai dari platform dulu, lihat hasilnya, baru pertimbangkan layanan tambahan.',
    },
  ];

  let openFaq: number | null = null;

  function toggleFaq(i: number) {
    openFaq = openFaq === i ? null : i;
  }
</script>

<svelte:head>
  <title>Harga — KawanBantu</title>
  <meta name="description" content="Platform KawanBantu gratis selamanya. Hanya 5% per penarikan. Layanan konsulting, BantuAds, dan bundle tersedia mulai Rp299.000/bulan." />
</svelte:head>

<!-- ---- PAGE HERO ---- -->
<section class="pricing-hero">
  <div class="container">
    <span class="section-eyebrow">Harga</span>
    <h1 class="section-title" style="color: white; max-width: 700px;">
      Jelas. Transparan. Tidak ada biaya tersembunyi.
    </h1>
    <p style="font-size: 18px; color: rgba(255,255,255,0.75); max-width: 580px; line-height: 1.75; margin-bottom: 12px;">
      Platform selalu gratis. Yang kamu bayar hanya kalau kamu mau tim kami ikut membantu
      lebih jauh — dan itu pilihan, bukan kewajiban.
    </p>
  </div>
</section>

<!-- ================================================
     1. PLATFORM — FREE PROMINENT AT TOP
     ================================================ -->
<section class="platform-price-section">
  <div class="container">
    <div class="platform-price-card">
      <div class="ppc-left">
        <div class="ppc-badge">Fondasi segalanya</div>
        <h2>Platform Fundraising</h2>
        <p>
          Setup platform fundraising brandedmu sendiri dalam 15 menit. Tidak perlu ngoding.
          Tidak perlu review berhari-hari. Langsung bisa menerima donasi hari ini.
          Termasuk Meta Pixel, Conversion API, database donatur, analytics, anti-fraud,
          dan multi payment method.
        </p>
        <div class="ppc-includes">
          <div class="ppc-item"><span class="ppc-check">✓</span> Custom domain dan branding</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Meta Pixel + Conversion API</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Database donatur — 100% milikmu</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Analytics dashboard</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Multi payment method</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Auto-email donatur</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Anti-fraud otomatis</div>
          <div class="ppc-item"><span class="ppc-check">✓</span> Tanpa batas jumlah campaign</div>
        </div>
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg" style="align-self: flex-start; margin-top: 8px;">
          Mulai Gratis Sekarang &rarr;
        </a>
      </div>
      <div class="ppc-right">
        <div class="ppc-price-display">
          <div class="ppc-free-label">GRATIS</div>
          <div class="ppc-free-sub">selamanya</div>
          <div class="ppc-divider-line"></div>
          <div class="ppc-fee-row">
            <span class="ppc-fee-num">5%</span>
            <span class="ppc-fee-desc">dari setiap<br />penarikan dana</span>
          </div>
          <p class="ppc-fee-note">
            Kalau fundraisingmu nihil, kami tidak ambil apa-apa.
            Kami berhasil kalau kamu berhasil.
          </p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================================================
     2. SERVICE BUNDLES
     ================================================ -->
<section class="bundles-section">
  <div class="container">
    <div class="bundles-header">
      <span class="section-eyebrow">Paket Layanan</span>
      <h2 class="section-title">
        Tim ahli kami, dipaketkan untukmu.
      </h2>
      <p class="section-desc" style="margin: 0 auto 12px;">
        Ini bukan upgrade fitur. Platform tetap gratis. Yang ada di sini adalah layanan dari
        tim manusia kami yang digabungkan dalam satu paket yang lebih efisien dibanding
        membeli satu per satu.
      </p>
      <div class="bundle-note-tag">
        Platform gratis sudah termasuk di semua paket.
      </div>
    </div>

    <div class="bundles-grid">
      {#each bundles as bundle}
        <div class="bundle-card" class:featured-bundle={bundle.badge}>
          {#if bundle.badge}
            <div class="bundle-badge">{bundle.badge}</div>
          {/if}
          <div class="bundle-name">{bundle.name}</div>
          <div class="bundle-price">
            <span class="bp-amount">{bundle.price}</span>
            <span class="bp-period">{bundle.period}</span>
          </div>
          <p class="bundle-desc">{bundle.desc}</p>

          <div class="bundle-divider"></div>

          <p class="bundle-includes-label">Yang termasuk dalam paket ini:</p>
          <ul class="bundle-includes">
            {#each bundle.includes as item}
              <li>
                <span class="bi-check">✓</span>
                {item}
              </li>
            {/each}
          </ul>

          <div class="bundle-note">
            <span class="bn-label">Cocok untuk:</span>
            {bundle.note.replace('Cocok untuk: ', '')}
          </div>

          <a
            href="https://kawanbantu.fillout.com/demo"
            target="_blank"
            rel="noopener"
            class="btn {bundle.badge ? 'btn-primary' : 'btn-secondary'}"
            style="text-align: center; justify-content: center; margin-top: auto;"
          >
            {bundle.cta}
          </a>
        </div>
      {/each}
    </div>

    <div class="bundle-disclaimer">
      <p>
        Semua paket di atas adalah bundle layanan dari tim kami, bukan upgrade fitur platform.
        Platform gratis dan bisa digunakan sendiri tanpa berlangganan paket apapun.
        Paket layanan bisa dimulai atau dihentikan kapan saja.
      </p>
    </div>
  </div>
</section>

<!-- ================================================
     3. A LA CARTE
     ================================================ -->
<section class="alacarte-section">
  <div class="container">
    <div class="alacarte-header">
      <span class="section-eyebrow">A La Carte</span>
      <h2 class="section-title">Semua layanan, harga satuan.</h2>
      <p class="section-desc" style="margin: 0 auto;">
        Tidak mau bundle? Pilih yang kamu butuhkan saja.
        Setiap layanan tersedia secara individual.
      </p>
    </div>

    <div class="alacarte-table">
      {#each alacarte as group}
        <div class="ac-group">
          <div class="ac-group-header">{group.category}</div>
          {#each group.items as item}
            <div class="ac-row">
              <div class="ac-name">{item.name}</div>
              <div class="ac-price">{item.price}</div>
              <div class="ac-note">{item.note}</div>
            </div>
          {/each}
        </div>
      {/each}
    </div>

    <div class="alacarte-cta">
      <p>Ada yang ingin kamu tanyakan soal harga atau layanan yang tepat untuk kondisimu?</p>
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary">
        Tanya Tim Kami &rarr;
      </a>
    </div>
  </div>
</section>

<!-- ================================================
     4. FAQ
     ================================================ -->
<section class="faq-section">
  <div class="container">
    <div class="faq-header">
      <span class="section-eyebrow">FAQ</span>
      <h2 class="section-title">Pertanyaan yang sering muncul.</h2>
    </div>

    <div class="faq-list">
      {#each faqs as faq, i}
        <div class="faq-item" class:open={openFaq === i}>
          <button class="faq-question" on:click={() => toggleFaq(i)}>
            <span>{faq.q}</span>
            <span class="faq-icon">{openFaq === i ? '−' : '+'}</span>
          </button>
          {#if openFaq === i}
            <div class="faq-answer">
              <p>{faq.a}</p>
            </div>
          {/if}
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ================================================
     FINAL CTA
     ================================================ -->
<section class="pricing-final-cta">
  <div class="container">
    <div class="pfcta-inner">
      <div class="pfcta-assessment">
        <span class="pfcta-label">Gratis</span>
        <h3>Belum yakin dari mana mulainya?</h3>
        <p>Cek kondisi fundraisingmu dulu. 5 menit, gratis, langsung dapat insight spesifik untuk organisasimu.</p>
        <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-primary">
          Cek Kesiapan Fundraisingmu &rarr;
        </a>
      </div>
      <div class="pfcta-divider"></div>
      <div class="pfcta-consult">
        <span class="pfcta-label dark">Gratis</span>
        <h3>Sudah siap tapi mau diskusi dulu?</h3>
        <p>Konsultasi gratis dengan tim kami. Kami bantu kamu memilih langkah yang paling tepat.</p>
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary">
          Konsultasi Gratis &rarr;
        </a>
      </div>
    </div>
  </div>
</section>

<style>
  /* ---- HERO ---- */
  .pricing-hero {
    background: linear-gradient(135deg, #1a4040 0%, #2A9E99 55%, #1f7a76 100%);
    padding: 96px 0 80px;
  }

  .pricing-hero .section-eyebrow {
    color: rgba(255,255,255,0.5);
  }

  /* ---- PLATFORM PRICE ---- */
  .platform-price-section {
    padding: 72px 0;
    background: white;
  }

  .platform-price-card {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 64px;
    align-items: start;
    background: linear-gradient(135deg, #2B2033 0%, #1a4040 100%);
    border-radius: 28px;
    padding: 56px 64px;
    color: white;
  }

  .ppc-left {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .ppc-badge {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 5px 14px;
    border-radius: 100px;
    background: rgba(42,158,153,0.25);
    color: #4dd0cc;
    align-self: flex-start;
  }

  .ppc-left h2 {
    font-size: clamp(24px, 3vw, 36px);
    font-weight: 800;
    color: white;
  }

  .ppc-left p {
    font-size: 15px;
    line-height: 1.75;
    color: rgba(255,255,255,0.7);
    max-width: 540px;
  }

  .ppc-includes {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px 24px;
    margin-top: 4px;
  }

  .ppc-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    color: rgba(255,255,255,0.8);
  }

  .ppc-check {
    color: #4dd0cc;
    font-weight: 700;
    flex-shrink: 0;
  }

  .ppc-right {
    flex-shrink: 0;
  }

  .ppc-price-display {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 20px;
    padding: 36px 40px;
    text-align: center;
    min-width: 240px;
  }

  .ppc-free-label {
    font-size: 52px;
    font-weight: 800;
    color: #4dd0cc;
    letter-spacing: -0.02em;
    line-height: 1;
  }

  .ppc-free-sub {
    font-size: 14px;
    color: rgba(255,255,255,0.5);
    margin-top: 4px;
    margin-bottom: 24px;
  }

  .ppc-divider-line {
    height: 1px;
    background: rgba(255,255,255,0.1);
    margin-bottom: 24px;
  }

  .ppc-fee-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
  }

  .ppc-fee-num {
    font-size: 40px;
    font-weight: 800;
    color: white;
  }

  .ppc-fee-desc {
    font-size: 13px;
    color: rgba(255,255,255,0.5);
    line-height: 1.4;
    text-align: left;
  }

  .ppc-fee-note {
    font-size: 12px;
    color: rgba(255,255,255,0.35);
    margin-top: 16px;
    line-height: 1.6;
  }

  /* ---- BUNDLES ---- */
  .bundles-section {
    padding: 80px 0;
    background: #f5f5f5;
  }

  .bundles-header {
    text-align: center;
    margin-bottom: 48px;
  }

  .bundle-note-tag {
    display: inline-block;
    font-size: 13px;
    font-weight: 600;
    color: #1a7341;
    background: #e6f4ea;
    padding: 8px 18px;
    border-radius: 100px;
    margin-top: 8px;
  }

  .bundles-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    align-items: start;
    margin-bottom: 32px;
  }

  .bundle-card {
    background: white;
    border-radius: 24px;
    padding: 32px 28px;
    border: 1px solid #e8e8e8;
    display: flex;
    flex-direction: column;
    gap: 14px;
    position: relative;
    height: 100%;
  }

  .bundle-card.featured-bundle {
    border: 2px solid #2A9E99;
    background: linear-gradient(to bottom, #f0fbfb, white);
    box-shadow: 0 12px 36px rgba(42,158,153,0.15);
  }

  .bundle-badge {
    position: absolute;
    top: -14px;
    left: 50%;
    transform: translateX(-50%);
    background: linear-gradient(135deg, #2A9E99, #8A59B3);
    color: white;
    font-size: 11px;
    font-weight: 700;
    padding: 6px 16px;
    border-radius: 100px;
    white-space: nowrap;
  }

  .bundle-name {
    font-size: 13px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: #9e9e9e;
  }

  .bundle-price {
    display: flex;
    align-items: baseline;
    gap: 4px;
  }

  .bp-amount {
    font-size: 32px;
    font-weight: 800;
    color: #2B2033;
  }

  .bp-period {
    font-size: 14px;
    color: #9e9e9e;
  }

  .bundle-desc {
    font-size: 14px;
    line-height: 1.65;
    color: #5c5c5c;
  }

  .bundle-divider {
    height: 1px;
    background: #e8e8e8;
  }

  .bundle-includes-label {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #9e9e9e;
  }

  .bundle-includes {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
    flex: 1;
  }

  .bundle-includes li {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    font-size: 13px;
    color: #5c5c5c;
    line-height: 1.5;
  }

  .bi-check {
    color: #2A9E99;
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 1px;
  }

  .bundle-note {
    background: #f5f5f5;
    border-radius: 10px;
    padding: 12px 16px;
    font-size: 12px;
    color: #5c5c5c;
    line-height: 1.6;
  }

  .bn-label {
    font-weight: 700;
    color: #2B2033;
  }

  .bundle-disclaimer {
    text-align: center;
    background: white;
    border-radius: 16px;
    padding: 24px 32px;
    font-size: 14px;
    color: #9e9e9e;
    line-height: 1.7;
    border: 1px solid #e8e8e8;
  }

  /* ---- A LA CARTE ---- */
  .alacarte-section {
    padding: 80px 0;
    background: white;
  }

  .alacarte-header {
    text-align: center;
    margin-bottom: 48px;
  }

  .alacarte-table {
    border: 1px solid #e8e8e8;
    border-radius: 20px;
    overflow: hidden;
    margin-bottom: 40px;
  }

  .ac-group-header {
    padding: 14px 28px;
    background: #f5f5f5;
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #5c5c5c;
    border-bottom: 1px solid #e8e8e8;
  }

  .ac-group:not(:last-child) {
    border-bottom: 1px solid #e8e8e8;
  }

  .ac-row {
    display: grid;
    grid-template-columns: 2fr 1.2fr 2fr;
    gap: 24px;
    padding: 16px 28px;
    border-top: 1px solid #f5f5f5;
    align-items: center;
    transition: background 0.15s;
  }

  .ac-row:hover {
    background: #fafafa;
  }

  .ac-name {
    font-size: 14px;
    font-weight: 600;
    color: #2B2033;
  }

  .ac-price {
    font-size: 14px;
    font-weight: 700;
    color: #2A9E99;
  }

  .ac-note {
    font-size: 13px;
    color: #9e9e9e;
  }

  .alacarte-cta {
    display: flex;
    align-items: center;
    gap: 24px;
    justify-content: center;
    flex-wrap: wrap;
  }

  .alacarte-cta p {
    font-size: 15px;
    color: #5c5c5c;
  }

  /* ---- FAQ ---- */
  .faq-section {
    padding: 80px 0;
    background: #f5f5f5;
  }

  .faq-header {
    text-align: center;
    margin-bottom: 48px;
  }

  .faq-list {
    max-width: 760px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 0;
    border: 1px solid #e8e8e8;
    border-radius: 20px;
    overflow: hidden;
    background: white;
  }

  .faq-item {
    border-bottom: 1px solid #e8e8e8;
  }

  .faq-item:last-child {
    border-bottom: none;
  }

  .faq-question {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    padding: 22px 28px;
    background: none;
    border: none;
    cursor: pointer;
    font-family: var(--font, 'Poppins', sans-serif);
    font-size: 15px;
    font-weight: 600;
    color: #2B2033;
    text-align: left;
    transition: background 0.15s;
  }

  .faq-question:hover {
    background: #fafafa;
  }

  .faq-icon {
    font-size: 20px;
    font-weight: 400;
    color: #2A9E99;
    flex-shrink: 0;
  }

  .faq-answer {
    padding: 0 28px 22px;
  }

  .faq-answer p {
    font-size: 14px;
    line-height: 1.75;
    color: #5c5c5c;
  }

  /* ---- FINAL CTA ---- */
  .pricing-final-cta {
    padding: 80px 0;
    background: white;
  }

  .pfcta-inner {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    gap: 48px;
    align-items: center;
    background: linear-gradient(135deg, #e8f6f6, #f3eef9);
    border-radius: 28px;
    padding: 56px;
  }

  .pfcta-assessment,
  .pfcta-consult {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .pfcta-assessment h3,
  .pfcta-consult h3 {
    font-size: 20px;
    font-weight: 700;
    color: #2B2033;
  }

  .pfcta-assessment p,
  .pfcta-consult p {
    font-size: 14px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  .pfcta-label {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 4px 12px;
    border-radius: 100px;
    background: #e6f4ea;
    color: #1a7341;
    align-self: flex-start;
  }

  .pfcta-label.dark {
    background: rgba(43,32,51,0.08);
    color: #2B2033;
  }

  .pfcta-divider {
    width: 1px;
    height: 120px;
    background: rgba(43,32,51,0.1);
    flex-shrink: 0;
  }

  /* ---- RESPONSIVE ---- */
  @media (max-width: 1024px) {
    .platform-price-card { grid-template-columns: 1fr; }
    .ppc-right { display: flex; justify-content: flex-start; }
    .ppc-price-display { min-width: auto; }
  }

  @media (max-width: 900px) {
    .bundles-grid { grid-template-columns: 1fr; }
  }

  @media (max-width: 768px) {
    .ppc-includes { grid-template-columns: 1fr; }
    .platform-price-card { padding: 32px 24px; }
    .ac-row { grid-template-columns: 1fr; gap: 4px; padding: 14px 20px; }
    .ac-price { color: #2A9E99; }
    .pfcta-inner { grid-template-columns: 1fr; padding: 32px 24px; }
    .pfcta-divider { width: 100%; height: 1px; }
  }
</style>
