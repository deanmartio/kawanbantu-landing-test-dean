<script lang="ts">
  // Beranda — KawanBantu
  // Purpose: Replace the need for a sales meeting. ICP understands everything here.

  const stats = [
    { number: '900+', label: 'NGO terdaftar' },
    { number: 'Rp829M', label: 'GDV Q1 2026' },
    { number: '15 menit', label: 'Setup platform kamu' },
    { number: '0', label: 'Biaya awal' },
  ];

  // Placeholder testimonials — REPLACE with real quotes from active NGOs
  const testimonials = [
    {
      quote: 'Akhirnya donatur kami kenal nama organisasi kami, bukan nama platform lain. GDV kami naik 3x dalam dua bulan setelah pakai KawanBantu.',
      name: 'Nama Pimpinan NGO',
      org: 'Nama Organisasi',
      // REPLACE: photo of NGO leader (smiling, professional)
      photo: 'https://placehold.co/64x64/2A9E99/white?text=NGO',
    },
    {
      quote: 'Sebelumnya kami pikir bikin platform sendiri itu mahal dan ribet. Ternyata 15 menit bisa langsung jalan. Dan gratis.',
      name: 'Nama Pimpinan NGO',
      org: 'Nama Organisasi',
      photo: 'https://placehold.co/64x64/8A59B3/white?text=NGO',
    },
    {
      quote: 'BantuAds bener-bener beda. Dengan Conversion API, iklan kami dioptimasi untuk donasi sungguhan, bukan cuma klik.',
      name: 'Nama Pimpinan NGO',
      org: 'Nama Organisasi',
      photo: 'https://placehold.co/64x64/2A9E99/white?text=NGO',
    },
  ];

  // Extra platform features — shown in compact strip below the 3 spotlights
  const extraFeatures = [
    { icon: '🗃️', title: 'Data donatur 100% milikmu', desc: 'Export kapan saja. Tidak ada lock-in — data selalu ikut bersamamu.' },
    { icon: '🛡️', title: 'Anti-fraud built-in', desc: 'Deteksi otomatis di setiap transaksi. Kamu fokus fundraising.' },
    { icon: '💳', title: 'Multi payment method', desc: 'Transfer bank, e-wallet, QRIS, kartu kredit.' },
    { icon: '📬', title: 'Auto-email ke donatur', desc: 'Konfirmasi dan update terkirim otomatis — tanpa effort manual.' },
    { icon: '📈', title: 'Analytics dashboard', desc: 'Performa campaign dan tren donasi dalam satu tampilan.' },
  ];
</script>

<svelte:head>
  <title>KawanBantu — Galang Dana Seharusnya Gak Ribet</title>
  <meta name="description" content="Platform fundraising white-label untuk NGO Indonesia. Setup 15 menit, gratis, langsung bisa terima donasi. Semua Bisa Berdampak." />
</svelte:head>

<!-- ================================================
     HERO
     ================================================ -->
<section class="hero">
  <!-- REPLACE: Full-bleed background image — smiling Indonesian NGO team working together, warm/natural light, human and hopeful -->
  <div class="hero-bg-overlay"></div>
  <div class="hero-bg-image">
    <!-- bg set via CSS — see style below -->
  </div>

  <div class="container hero-content">
    <div class="hero-text">
      <span class="tag white">Semua Bisa Berdampak</span>
      <h1 class="hero-headline">
        Galang Dana Seharusnya<br />
        <span class="headline-accent">Gak Ribet.</span>
      </h1>
      <p class="hero-sub">
        Kamu bisa punya semua yang dibutuhkan untuk fundraising tanpa ngoding,
        bayar mahal, dan nunggu review berhari-hari dengan KawanBantu.
      </p>

      <div class="hero-ctas">
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
          Konsultasi Gratis &rarr;
        </a>
        <a href="https://app.kawanbantu.com/register" target="_blank" rel="noopener" class="btn btn-secondary btn-lg">
          Buat Campaign Sekarang
        </a>
      </div>

      <div class="hero-bottom-row">
        <p class="hero-note">
          Gratis selamanya &middot; Setup 15 menit &middot; Tanpa review &middot; Tanpa biaya awal
        </p>
        <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="hero-login-link">
          Belum yakin? Cek kesiapan fundraisingmu dulu &rarr;
        </a>
      </div>
      <a href="https://app.kawanbantu.com" target="_blank" rel="noopener" class="hero-masuk-link">
        Sudah punya akun? Masuk &rarr;
      </a>
    </div>

    <!-- REPLACE: Right side image — a fundraiser smiling at laptop or looking at phone with donation notification -->
    <div class="hero-visual">
      <div class="hero-img-placeholder">
        <!-- REPLACE: Photo of NGO fundraiser looking happy/successful at work -->
        <img
          src="https://placehold.co/560x480/2B2033/F7F2EA?text=REPLACE%3A+Foto+Fundraiser+NGO"
          alt="Fundraiser NGO Indonesia menggunakan KawanBantu"
          class="hero-img"
        />
        <!-- Floating stat card -->
        <div class="hero-float-card">
          <div class="float-card-icon">🎉</div>
          <div>
            <div class="float-card-num">Rp500M+</div>
            <div class="float-card-label">GDV bulan Maret 2026</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================================================
     "SEMUA YANG KAMU BUTUHKAN" — OFFERINGS BENTO
     ================================================ -->
<section class="offerings-section">
  <div class="container">
    <div class="offerings-header">
      <span class="section-eyebrow">Semua yang kamu butuhkan</span>
      <h2 class="section-title">
        Satu ekosistem. Satu misi.<br />Fundraising yang benar-benar bekerja.
      </h2>
      <p class="section-desc">
        KawanBantu bukan sekadar platform. Ini infrastruktur, tim ahli, dan komunitas yang siap mendukung
        setiap tahap perjalanan fundraisingmu.
      </p>
    </div>

    <!-- Bento grid — design language conveys category, not explicit headers -->
    <div class="bento-grid">

      <!-- 1. Platform — large, foundation, teal -->
      <div class="bento-card bento-featured">
        <div class="bento-inner">
          <!-- REPLACE: Screenshot or mockup of KawanBantu platform dashboard -->
          <div class="bento-img-wrap">
            <img
              src="https://placehold.co/700x300/e8f6f6/2A9E99?text=REPLACE%3A+Dashboard+Platform"
              alt="Platform KawanBantu"
              class="bento-img"
            />
          </div>
          <div class="bento-content">
            <span class="bento-tag teal">Platform Gratis</span>
            <h3 class="bento-title">Platform fundraising brandedmu sendiri</h3>
            <p class="bento-desc">
              Setup dalam 15 menit, tidak perlu ngoding, tidak ada review, tidak ada biaya awal.
              Donatur kamu langsung kenal nama organisasimu — bukan nama platform lain.
              Termasuk Meta Pixel, Conversion API, database donatur, dan analytics.
            </p>
            <div class="bento-footer-row">
              <div class="bento-badge">
                <span>Gratis selamanya</span>
                <span class="dot"></span>
                <span>Hanya 5% per penarikan</span>
              </div>
              <a href="#platform-section" class="bento-learn-more">Lihat fitur lengkap &rarr;</a>
            </div>
          </div>
        </div>
      </div>

      <!-- 2. BantuAds — prominent, performance feel -->
      <div class="bento-card bento-ads">
        <div class="bento-inner">
          <div class="bento-content">
            <span class="bento-tag purple">BantuAds</span>
            <h3 class="bento-title">Iklan Meta yang dioptimasi untuk donasi</h3>
            <p class="bento-desc">
              Tim kami yang kelola iklanmu. Dengan Conversion API terintegrasi penuh,
              Meta mengoptimasi untuk donasi sungguhan, bukan klik.
            </p>
            <!-- Proof point -->
            <div class="proof-stat">
              <div class="proof-col bad">
                <div class="proof-label">Tanpa Pixel</div>
                <div class="proof-value red">Rp0 donasi</div>
                <div class="proof-spend">Rp253k spend</div>
              </div>
              <div class="proof-divider">→</div>
              <div class="proof-col good">
                <div class="proof-label">Dengan Conversion API</div>
                <div class="proof-value green">Rp37jt donasi</div>
                <div class="proof-spend">Rp10.6jt spend</div>
              </div>
            </div>
            <a href="/layanan#bantuads" class="bento-learn-more">Pelajari BantuAds &rarr;</a>
          </div>
        </div>
      </div>

      <!-- 3. BantuConsulting — services, human feel -->
      <div class="bento-card bento-consulting">
        <div class="bento-inner">
          <!-- REPLACE: Photo of consultant/team working with NGO client, warm and professional -->
          <div class="bento-img-wrap consulting-img">
            <img
              src="https://placehold.co/400x160/F7F2EA/2B2033?text=REPLACE%3A+Tim+Konsultan"
              alt="BantuConsulting"
              class="bento-img"
            />
          </div>
          <div class="bento-content">
            <span class="bento-tag teal">BantuConsulting</span>
            <h3 class="bento-title">Pakar fundraising di sisimu</h3>
            <p class="bento-desc">
              Dari manajemen platform harian, strategi konten, hingga konsultasi fundraising
              mendalam. Kami kerja bareng timmu, bukan hanya kasih saran.
            </p>
            <a href="/layanan#bantuconsulting" class="bento-learn-more">Lihat layanan &rarr;</a>
          </div>
        </div>
      </div>

      <!-- 4. Masterclass — education, standalone -->
      <div class="bento-card bento-masterclass">
        <div class="bento-inner">
          <div class="bento-content">
            <span class="bento-tag purple">Masterclass</span>
            <h3 class="bento-title">Fundraising Masterclass</h3>
            <p class="bento-desc">
              5 jam. 7 modul. Dari psikologi donatur sampai strategi konten yang menggerakkan orang untuk berdonasi.
            </p>
            <div class="masterclass-meta">
              <span class="meta-pill">5 jam</span>
              <span class="meta-pill">7 modul</span>
              <span class="meta-pill price">Rp299.000</span>
            </div>
            <a href="https://clicky.id/kawanbantu/kbtcourse" target="_blank" rel="noopener" class="bento-learn-more">
              Lihat Masterclass &rarr;
            </a>
          </div>
        </div>
      </div>

      <!-- 5. Events — recurring, community feel -->
      <div class="bento-card bento-events">
        <div class="bento-inner">
          <div class="bento-content">
            <span class="bento-tag teal">Events</span>
            <h3 class="bento-title">Belajar bareng praktisi nyata</h3>
            <p class="bento-desc">
              Webinar bulanan gratis, offline meetup, fundraising clinic, dan pelatihan intensif.
            </p>
            <div class="events-list">
              <div class="event-item">
                <span class="event-dot teal"></span>
                <span>Webinar bulanan — <strong>Gratis</strong></span>
              </div>
              <div class="event-item">
                <span class="event-dot teal"></span>
                <span>Offline NGO Meetup — 1x/bulan</span>
              </div>
              <div class="event-item">
                <span class="event-dot purple"></span>
                <span>Fundraising Clinic — 2x/bulan</span>
              </div>
            </div>
            <a href="/layanan#events" class="bento-learn-more">Lihat jadwal events &rarr;</a>
          </div>
        </div>
      </div>

    </div>

    <!-- Assessment lead magnet nudge — higher priority than community -->
    <div class="assessment-nudge">
      <div class="nudge-left">
        <!-- REPLACE: Simple icon or illustration of a checklist/assessment -->
        <div class="nudge-icon">📋</div>
        <div>
          <h4>Belum tahu dari mana mulainya?</h4>
          <p>
            Cek kondisi fundraisingmu sekarang. Assessment gratis 5 menit ini akan
            membantumu memahami di mana posisimu dan apa yang perlu ditingkatkan.
          </p>
        </div>
      </div>
      <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-primary">
        Mulai Assessment Gratis &rarr;
      </a>
    </div>

    <!-- 6. Komunitas — slim banner at bottom, lower visual weight -->
    <div class="community-banner">
      <!-- REPLACE: Small photo strip of NGO community members, warm and candid -->
      <div class="community-banner-left">
        <span class="bento-tag white-on-dark" style="align-self: flex-start;">Komunitas</span>
        <h3>Kamu tidak sendirian.</h3>
        <p>Ratusan fundraiser NGO Indonesia yang saling berbagi strategi, pengalaman, dan dukungan.</p>
      </div>
      <a href="/layanan#komunitas" class="btn btn-outline-white">Gabung Komunitas &rarr;</a>
    </div>
  </div>
</section>

<!-- ================================================
     SOCIAL PROOF — STATS + TESTIMONIALS + NGO LOGOS
     ================================================ -->
<section class="proof-section">
  <div class="container">

    <!-- Stats -->
    <div class="stats-row">
      {#each stats as stat}
        <div class="stat-item">
          <div class="stat-number">{stat.number}</div>
          <div class="stat-label">{stat.label}</div>
        </div>
      {/each}
    </div>

    <div class="proof-divider-line"></div>

    <!-- Testimonials -->
    <div class="testimonials-header">
      <span class="section-eyebrow">Cerita mereka</span>
      <h2 class="section-title">Dari NGO yang sudah merasakannya</h2>
    </div>

    <div class="testimonials-grid">
      {#each testimonials as t}
        <div class="testimonial-card">
          <div class="quote-mark">"</div>
          <p class="testimonial-quote">{t.quote}</p>
          <div class="testimonial-author">
            <!-- REPLACE: Real photo of NGO leader (square, professional but warm) -->
            <img src={t.photo} alt={t.name} class="author-photo" />
            <div>
              <div class="author-name">{t.name}</div>
              <div class="author-org">{t.org}</div>
            </div>
          </div>
        </div>
      {/each}
    </div>

    <!-- NGO Logos trust strip -->
    <div class="logo-strip">
      <p class="logo-strip-label">Dipercaya oleh NGO aktif di seluruh Indonesia</p>
      <div class="logo-row">
        <!-- REPLACE: Real NGO partner logos. Format: white/gray monochrome for visual consistency -->
        {#each Array(6) as _, i}
          <div class="ngo-logo-placeholder">
            <!-- REPLACE: Logo NGO partner {i + 1} -->
            <img
              src="https://placehold.co/120x48/f5f5f5/9e9e9e?text=NGO+{i + 1}"
              alt="NGO Partner {i + 1}"
            />
          </div>
        {/each}
      </div>
    </div>

  </div>
</section>

<!-- ================================================
     PLATFORM DEEP DIVE — How it works + Features
     ================================================ -->
<section class="platform-section">
  <div class="container">

    <div class="platform-header">
      <span class="section-eyebrow">Platform KawanBantu</span>
      <h2 class="section-title">
        Infrastruktur fundraising yang<br />bekerja keras untukmu
      </h2>
      <p class="section-desc">
        Bukan sekadar halaman donasi. Ini sistem lengkap yang membuat donatur percaya,
        iklan bekerja optimal, dan data tetap di tanganmu.
      </p>
    </div>

    <!-- Feature spotlights — visual-first, 3 key differentiators -->
    <div id="platform-features" class="feature-spotlights">

      <!-- 1. BRAND — content left, browser comparison right -->
      <div class="fspot fspot-brand">
        <div class="fspot-content">
          <span class="fspot-tag teal">Brand kamu sendiri</span>
          <h3 class="fspot-title">Donatur kenal namamu,<br/>bukan nama kami.</h3>
          <p class="fspot-desc">Di platform lain, yang terkenal adalah nama platformnya. Di KawanBantu, kamu punya domain, logo, dan warna sendiri — semuanya brandmu, tidak ada watermark KawanBantu.</p>
          <p class="fspot-desc">Ini bukan soal tampilan. Ini soal loyalitas donatur yang terbentuk ke organisasimu — bukan ke platform.</p>
        </div>
        <div class="fspot-visual fspot-brand-visual">
          <!-- CSS art: browser mockup comparison -->
          <div class="brand-compare">
            <div class="brand-mock brand-before">
              <div class="bm-bar">
                <span class="bm-dot"></span><span class="bm-dot"></span><span class="bm-dot"></span>
              </div>
              <div class="bm-url bm-url-bad">kitabisa.com/<strong>nama-ngo-kamu</strong></div>
              <div class="bm-body">
                <div class="bm-logo-pill muted">Logo Platform Lain</div>
                <div class="bm-line long muted-line"></div>
                <div class="bm-line short muted-line"></div>
              </div>
              <div class="bm-label bad-label">Sebelum</div>
            </div>
            <div class="brand-arrow-col">
              <div class="brand-arrow-line"></div>
              <span class="brand-arrow-sym">→</span>
              <div class="brand-arrow-line"></div>
            </div>
            <div class="brand-mock brand-after">
              <div class="bm-bar teal-bar">
                <span class="bm-dot teal-dot"></span><span class="bm-dot teal-dot"></span><span class="bm-dot teal-dot"></span>
              </div>
              <div class="bm-url bm-url-good">namangokamu.com</div>
              <div class="bm-body">
                <div class="bm-logo-pill good-pill">Logo NGO Kamu</div>
                <div class="bm-line long good-line"></div>
                <div class="bm-line short good-line-light"></div>
              </div>
              <div class="bm-label good-label">Dengan KawanBantu</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 2. SETUP — teal visual left, content right -->
      <div class="fspot fspot-setup">
        <div class="fspot-visual fspot-setup-visual">
          <div class="setup-vis">
            <div class="sv-time">
              <span class="sv-big">15</span>
              <span class="sv-unit">menit</span>
            </div>
            <div class="sv-steps">
              <div class="sv-step">
                <div class="sv-num">1</div>
                <div class="sv-label">Daftar<br/>gratis</div>
              </div>
              <div class="sv-arrow">→</div>
              <div class="sv-step">
                <div class="sv-num">2</div>
                <div class="sv-label">Setup<br/>brand</div>
              </div>
              <div class="sv-arrow">→</div>
              <div class="sv-step sv-active">
                <div class="sv-num">3</div>
                <div class="sv-label">Campaign<br/>live</div>
              </div>
            </div>
          </div>
        </div>
        <div class="fspot-content">
          <span class="fspot-tag teal">Setup Cepat</span>
          <h3 class="fspot-title">Live hari ini.<br/>Tanpa developer, tanpa review.</h3>
          <p class="fspot-desc">Tidak ada proses review berhari-hari. Tidak ada biaya awal. Tidak ada kuota pendaftaran. Daftar, setup brand, dan campaign kamu langsung bisa menerima donasi.</p>
          <div class="fspot-checks">
            <div class="fspot-check"><span class="check-mark">✓</span> Tanpa review pendaftaran</div>
            <div class="fspot-check"><span class="check-mark">✓</span> Tanpa biaya awal</div>
            <div class="fspot-check"><span class="check-mark">✓</span> Tanpa ngoding sama sekali</div>
          </div>
        </div>
      </div>

      <!-- 3. META PIXEL — dark card, numbers are the hero -->
      <div class="fspot fspot-pixel">
        <div class="fspot-content">
          <span class="fspot-tag white-tag">Meta Pixel & Conversion API</span>
          <h3 class="fspot-title light">Iklan yang dioptimasi<br/>untuk donasi, bukan klik.</h3>
          <p class="fspot-desc light">Tanpa Pixel, Meta hanya tahu siapa yang klik — bukan siapa yang berdonasi. Dengan Conversion API yang sudah terintegrasi di setiap platform KawanBantu, Meta belajar dari donasi nyata dan iklanmu makin efisien setiap hari.</p>
          <p class="fspot-desc light">Tidak perlu setup manual. Sudah aktif secara default.</p>
        </div>
        <div class="fspot-visual fspot-pixel-visual">
          <div class="pixel-proof">
            <div class="pp-col pp-bad">
              <div class="pp-label">Tanpa Pixel</div>
              <div class="pp-value pp-red">Rp0</div>
              <div class="pp-sub">donasi</div>
              <div class="pp-spend">dari Rp253k spend</div>
            </div>
            <div class="pp-mid">
              <div class="pp-vs">vs</div>
            </div>
            <div class="pp-col pp-good">
              <div class="pp-label">Dengan Conversion API</div>
              <div class="pp-value pp-green">Rp37jt</div>
              <div class="pp-sub">donasi</div>
              <div class="pp-spend">dari Rp10,6jt spend</div>
            </div>
          </div>
          <p class="pp-note">Data nyata dari NGO aktif di platform KawanBantu</p>
        </div>
      </div>

    </div>

    <!-- Extra features — compact 5-col icon strip -->
    <div class="extra-features">
      <p class="ef-header">Plus semua yang kamu butuhkan dari sebuah platform fundraising:</p>
      <div class="ef-grid">
        {#each extraFeatures as feat}
          <div class="ef-item">
            <span class="ef-icon">{feat.icon}</span>
            <div class="ef-body">
              <div class="ef-title">{feat.title}</div>
              <div class="ef-desc">{feat.desc}</div>
            </div>
          </div>
        {/each}
      </div>
    </div>

    <!-- Platform CTA — hierarchy: Konsultasi → Buat Campaign → Masuk -->
    <div class="platform-cta-row">
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
        Konsultasi Gratis &rarr;
      </a>
      <a href="https://app.kawanbantu.com/register" target="_blank" rel="noopener" class="btn btn-secondary btn-lg">
        Buat Campaign Sekarang
      </a>
      <a href="https://app.kawanbantu.com" target="_blank" rel="noopener" class="platform-masuk-link">
        Sudah terdaftar? Masuk &rarr;
      </a>
    </div>

  </div>
</section>

<!-- ================================================
     FINAL CTA
     ================================================ -->
<section class="final-cta">
  <!-- REPLACE: Background — photo of a team helping beneficiaries, or an NGO team celebrating a fundraising milestone. Warm, human, impactful. -->
  <div class="cta-overlay"></div>
  <div class="container cta-content">
    <span class="tag white">Mulai hari ini</span>
    <h2 class="section-title light">
      Siap punya platform fundraising<br />brandedmu sendiri?
    </h2>
    <p class="section-desc light">
      Gratis. Tanpa ngoding. Tanpa biaya awal. Tanpa nunggu review.
      Kalau kamu punya misi, kami punya infrastrukturnya.
    </p>
    <div class="cta-buttons">
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
        Konsultasi Gratis &rarr;
      </a>
      <a href="https://app.kawanbantu.com/register" target="_blank" rel="noopener" class="btn btn-outline-white btn-lg">
        Buat Campaign Sekarang
      </a>
    </div>
    <p class="cta-note">Sudah 900+ NGO yang bergabung. Kapan giliranmu?</p>
    <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="cta-assessment-link">
      Belum yakin? Cek kesiapan fundraisingmu dulu &rarr;
    </a>
  </div>
</section>

<style>
  /* ---- HERO ---- */
  .hero {
    position: relative;
    background: var(--navy);
    /* REPLACE: background-image: url('/images/hero-bg.jpg'); */
    background-image: linear-gradient(135deg, #2B2033 0%, #1a1422 100%);
    background-size: cover;
    background-position: center;
    overflow: hidden;
    min-height: 100vh;
    display: flex;
    align-items: center;
  }

  .hero-bg-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(43,32,51,0.92) 0%, rgba(42,158,153,0.2) 100%);
    z-index: 1;
  }

  .hero-content {
    position: relative;
    z-index: 2;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 64px;
    align-items: center;
    padding-top: 80px;
    padding-bottom: 80px;
  }

  .hero-text {
    display: flex;
    flex-direction: column;
    gap: 0;
  }

  .hero-text .tag {
    align-self: flex-start;
    margin-bottom: 20px;
  }

  .hero-headline {
    font-size: clamp(36px, 5vw, 60px);
    font-weight: 800;
    color: var(--white);
    line-height: 1.1;
    margin-bottom: 20px;
  }

  .headline-accent {
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-sub {
    font-size: clamp(16px, 2vw, 20px);
    line-height: 1.65;
    color: rgba(255,255,255,0.8);
    margin-bottom: 36px;
    max-width: 520px;
  }

  .hero-ctas {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    margin-bottom: 20px;
  }

  .hero-bottom-row {
    display: flex;
    align-items: center;
    gap: 24px;
    flex-wrap: wrap;
  }

  .hero-note {
    font-size: 13px;
    color: rgba(255,255,255,0.45);
    letter-spacing: 0.02em;
  }

  .hero-login-link {
    font-size: 13px;
    font-weight: 600;
    color: rgba(255,255,255,0.5);
    text-decoration: underline;
    transition: color 0.2s;
  }

  .hero-login-link:hover {
    color: rgba(255,255,255,0.8);
  }

  .hero-masuk-link {
    font-size: 12px;
    font-weight: 500;
    color: rgba(255,255,255,0.35);
    text-decoration: underline;
    margin-top: 8px;
    align-self: flex-start;
    transition: color 0.2s;
  }

  .hero-masuk-link:hover { color: rgba(255,255,255,0.6); }

  .hero-visual {
    display: flex;
    justify-content: center;
  }

  .hero-img-placeholder {
    position: relative;
    width: 100%;
  }

  .hero-img {
    width: 100%;
    border-radius: var(--radius-xl);
    object-fit: cover;
    aspect-ratio: 7/6;
  }

  .hero-float-card {
    position: absolute;
    bottom: -16px;
    left: -16px;
    background: white;
    border-radius: var(--radius-md);
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
    box-shadow: var(--shadow-lg);
  }

  .float-card-icon {
    font-size: 24px;
  }

  .float-card-num {
    font-size: 20px;
    font-weight: 800;
    color: var(--teal);
  }

  .float-card-label {
    font-size: 12px;
    color: var(--gray-600);
    white-space: nowrap;
  }

  /* ---- OFFERINGS ---- */
  .offerings-section {
    padding: var(--section-pad);
    background: var(--gray-100);
  }

  .offerings-header {
    text-align: center;
    margin-bottom: 56px;
  }

  .offerings-header .section-desc {
    margin: 0 auto;
  }

  /* Bento grid */
  .bento-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: auto;
    gap: 20px;
    margin-bottom: 40px;
  }

  .bento-card {
    background: white;
    border-radius: var(--radius-xl);
    border: 1px solid var(--gray-200);
    overflow: hidden;
    transition: box-shadow 0.25s ease, transform 0.25s ease;
  }

  .bento-card:hover {
    box-shadow: var(--shadow-lg);
    transform: translateY(-3px);
  }

  .bento-inner {
    height: 100%;
    display: flex;
    flex-direction: column;
  }

  .bento-img-wrap {
    overflow: hidden;
  }

  .bento-img {
    width: 100%;
    object-fit: cover;
    display: block;
  }

  .bento-content {
    padding: 28px 32px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    flex: 1;
  }

  .bento-tag {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 5px 12px;
    border-radius: 100px;
    align-self: flex-start;
  }

  .bento-tag.teal { background: var(--teal-light); color: var(--teal-dark); }
  .bento-tag.purple { background: var(--purple-light); color: var(--purple-dark); }
  .bento-tag.white-on-dark { background: rgba(255,255,255,0.15); color: white; }

  .bento-title {
    font-size: 20px;
    font-weight: 700;
    color: var(--navy);
    line-height: 1.3;
  }

  .bento-title.light { color: white; }

  .bento-desc {
    font-size: 14px;
    line-height: 1.7;
    color: var(--gray-600);
  }

  .bento-desc.light { color: rgba(255,255,255,0.75); }

  .bento-link {
    font-size: 14px;
    font-weight: 600;
    color: var(--purple);
    margin-top: auto;
    padding-top: 8px;
    transition: color 0.2s;
  }

  .bento-link:hover { color: var(--purple-dark); }

  .bento-badge {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    font-weight: 600;
    color: var(--teal-dark);
    margin-top: 4px;
  }

  .dot {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: var(--gray-400);
    display: inline-block;
  }

  /* Grid positions — clean 2-row layout */
  .bento-featured { grid-column: span 7; }
  .bento-ads { grid-column: span 5; }
  .bento-consulting { grid-column: span 4; }
  .bento-masterclass { grid-column: span 4; background: var(--gradient-soft); }
  .bento-events { grid-column: span 4; }

  .consulting-img {
    height: 140px;
  }

  .consulting-img .bento-img {
    height: 100%;
    object-fit: cover;
  }

  /* Footer row inside bento card (badge + learn more) */
  .bento-footer-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-top: auto;
    padding-top: 8px;
    flex-wrap: wrap;
  }

  .bento-learn-more {
    font-size: 13px;
    font-weight: 600;
    color: var(--teal);
    white-space: nowrap;
    transition: color 0.2s;
    margin-top: auto;
    padding-top: 12px;
    display: block;
  }

  .bento-learn-more:hover { color: var(--teal-dark); }

  /* Community banner — slim, full-width, lower visual weight */
  .community-banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    background: var(--navy);
    border-radius: var(--radius-xl);
    padding: 28px 40px;
    margin-top: 8px;
  }

  .community-banner-left {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .community-banner-left h3 {
    font-size: 20px;
    font-weight: 700;
    color: white;
  }

  .community-banner-left p {
    font-size: 14px;
    color: rgba(255,255,255,0.6);
    max-width: 500px;
  }

  /* BantuAds proof stat */
  .proof-stat {
    display: flex;
    align-items: center;
    gap: 12px;
    background: var(--gray-100);
    border-radius: var(--radius-md);
    padding: 16px;
    margin-top: 8px;
  }

  .proof-col {
    flex: 1;
    text-align: center;
  }

  .proof-label {
    font-size: 11px;
    color: var(--gray-600);
    margin-bottom: 4px;
  }

  .proof-value {
    font-size: 18px;
    font-weight: 800;
  }

  .proof-value.red { color: #c0392b; }
  .proof-value.green { color: var(--teal-dark); }

  .proof-spend {
    font-size: 11px;
    color: var(--gray-400);
    margin-top: 2px;
  }

  .proof-divider {
    font-size: 18px;
    color: var(--gray-400);
    flex-shrink: 0;
  }

  /* Masterclass meta pills */
  .masterclass-meta {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-top: 4px;
  }

  .meta-pill {
    font-size: 12px;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 100px;
    background: var(--gray-100);
    color: var(--gray-600);
  }

  .meta-pill.price {
    background: var(--purple-light);
    color: var(--purple-dark);
  }

  /* Events list */
  .events-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 4px;
  }

  .event-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    color: var(--gray-600);
  }

  .event-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .event-dot.teal { background: var(--teal); }
  .event-dot.purple { background: var(--purple); }

  /* Community card */
  .community-img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    display: block;
    opacity: 0.4;
    position: absolute;
    top: 0;
    left: 0;
  }

  .bento-community .bento-inner {
    position: relative;
    z-index: 1;
  }

  .bento-community .bento-content {
    padding-top: 200px;
  }

  /* Assessment nudge */
  .assessment-nudge {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    background: white;
    border: 2px solid var(--teal);
    border-radius: var(--radius-xl);
    padding: 32px 40px;
    margin-top: 8px;
  }

  .nudge-left {
    display: flex;
    align-items: center;
    gap: 20px;
  }

  .nudge-icon {
    font-size: 36px;
    flex-shrink: 0;
  }

  .nudge-left h4 {
    font-size: 18px;
    font-weight: 700;
    color: var(--navy);
    margin-bottom: 6px;
  }

  .nudge-left p {
    font-size: 14px;
    color: var(--gray-600);
    line-height: 1.6;
  }

  /* ---- PROOF SECTION ---- */
  .proof-section {
    padding: var(--section-pad);
    background: white;
  }

  .stats-row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
    margin-bottom: 56px;
  }

  .stat-item {
    text-align: center;
    padding: 32px 24px;
    background: var(--gray-100);
    border-radius: var(--radius-lg);
  }

  .stat-number {
    font-size: clamp(28px, 3.5vw, 40px);
    font-weight: 800;
    color: var(--teal);
    margin-bottom: 8px;
  }

  .stat-label {
    font-size: 14px;
    color: var(--gray-600);
    font-weight: 500;
  }

  .proof-divider-line {
    height: 1px;
    background: var(--gray-200);
    margin-bottom: 56px;
  }

  .testimonials-header {
    text-align: center;
    margin-bottom: 40px;
  }

  .testimonials-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    margin-bottom: 64px;
  }

  .testimonial-card {
    background: var(--gray-100);
    border-radius: var(--radius-lg);
    padding: 32px;
    position: relative;
  }

  .quote-mark {
    font-size: 64px;
    line-height: 0.5;
    color: var(--teal);
    font-weight: 800;
    opacity: 0.3;
    margin-bottom: 16px;
    display: block;
  }

  .testimonial-quote {
    font-size: 15px;
    line-height: 1.75;
    color: var(--navy);
    margin-bottom: 24px;
  }

  .testimonial-author {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .author-photo {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    object-fit: cover;
  }

  .author-name {
    font-weight: 700;
    font-size: 14px;
    color: var(--navy);
  }

  .author-org {
    font-size: 13px;
    color: var(--gray-600);
  }

  /* Logo strip */
  .logo-strip {
    text-align: center;
  }

  .logo-strip-label {
    font-size: 13px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--gray-400);
    margin-bottom: 24px;
  }

  .logo-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 32px;
    flex-wrap: wrap;
  }

  .ngo-logo-placeholder {
    opacity: 0.5;
    filter: grayscale(1);
    transition: opacity 0.2s, filter 0.2s;
  }

  .ngo-logo-placeholder:hover {
    opacity: 0.8;
    filter: grayscale(0.3);
  }

  /* ---- PLATFORM SECTION ---- */
  .platform-section {
    padding: var(--section-pad);
    background: var(--gray-100);
  }

  .platform-header {
    text-align: center;
    margin-bottom: 56px;
  }

  .platform-header .section-desc {
    margin: 0 auto;
  }

  /* Pixel callout — removed, now handled as a feature-highlighted row */

  /* ---- FEATURE SPOTLIGHTS ---- */
  .feature-spotlights {
    display: flex;
    flex-direction: column;
    gap: 20px;
    margin-bottom: 20px;
  }

  /* Base spotlight card */
  .fspot {
    display: grid;
    border-radius: 24px;
    overflow: hidden;
    border: 1px solid var(--gray-200);
    min-height: 340px;
  }

  .fspot-content {
    padding: 52px 48px;
    display: flex;
    flex-direction: column;
    gap: 14px;
    justify-content: center;
  }

  .fspot-visual {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 40px;
  }

  /* Tag */
  .fspot-tag {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    padding: 5px 12px;
    border-radius: 100px;
    align-self: flex-start;
  }
  .fspot-tag.teal { background: var(--teal-light); color: var(--teal-dark); }
  .fspot-tag.white-tag { background: rgba(255,255,255,0.15); color: rgba(255,255,255,0.85); }

  .fspot-title {
    font-size: clamp(22px, 2.2vw, 28px);
    font-weight: 800;
    color: var(--navy);
    line-height: 1.25;
    margin: 0;
  }
  .fspot-title.light { color: white; }

  .fspot-desc {
    font-size: 15px;
    line-height: 1.7;
    color: #5c5c5c;
    margin: 0;
  }
  .fspot-desc.light { color: rgba(255,255,255,0.72); }

  /* Check list (setup) */
  .fspot-checks {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding-top: 12px;
    border-top: 1px solid rgba(42,158,153,0.2);
  }
  .fspot-check {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    font-weight: 600;
    color: var(--navy);
  }
  .check-mark {
    color: var(--teal);
    font-weight: 800;
    font-size: 15px;
    flex-shrink: 0;
  }

  /* ---- 1. BRAND SPOTLIGHT ---- */
  .fspot-brand {
    grid-template-columns: 1fr 1fr;
    background: white;
  }

  .fspot-brand-visual {
    background: #f5f5f7;
    padding: 48px 40px;
  }

  .brand-compare {
    display: flex;
    align-items: center;
    gap: 12px;
    width: 100%;
  }

  .brand-mock {
    flex: 1;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid;
    background: white;
    min-width: 0;
  }

  .brand-before { border-color: #fecaca; }
  .brand-after { border-color: rgba(42,158,153,0.35); }

  .bm-bar {
    display: flex;
    gap: 5px;
    padding: 8px 10px;
    background: #e5e7eb;
    align-items: center;
  }
  .teal-bar { background: rgba(42,158,153,0.12); }

  .bm-dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    background: #c0c0c0;
    flex-shrink: 0;
  }
  .teal-dot { background: var(--teal); }

  .bm-url {
    font-size: 9px;
    padding: 5px 8px;
    background: white;
    border-bottom: 1px solid #f0f0f0;
    font-family: 'Courier New', monospace;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .bm-url-bad { color: #9ca3af; }
  .bm-url-bad strong { color: #ef4444; }
  .bm-url-good { color: var(--teal-dark); font-weight: 700; }

  .bm-body {
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 7px;
    min-height: 72px;
  }

  .bm-logo-pill {
    font-size: 8px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    padding: 3px 7px;
    border-radius: 4px;
    align-self: flex-start;
  }
  .bm-logo-pill.muted { background: #f0f0f0; color: #b0b0b0; }
  .bm-logo-pill.good-pill { background: var(--teal-light); color: var(--teal-dark); }

  .bm-line {
    height: 6px;
    border-radius: 3px;
  }
  .bm-line.long { width: 80%; }
  .bm-line.short { width: 55%; }
  .muted-line { background: #e9e9e9; }
  .good-line { background: rgba(43,32,51,0.6); }
  .good-line-light { background: rgba(42,158,153,0.25); }

  .bm-label {
    font-size: 9px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    text-align: center;
    padding: 5px 8px;
  }
  .bad-label { color: #ef4444; background: #fff5f5; }
  .good-label { color: var(--teal-dark); background: var(--teal-light); }

  .brand-arrow-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    flex-shrink: 0;
  }
  .brand-arrow-line {
    width: 1px; height: 24px;
    background: var(--gray-300);
  }
  .brand-arrow-sym {
    font-size: 14px;
    color: var(--gray-400);
    font-weight: 700;
  }

  /* ---- 2. SETUP SPOTLIGHT ---- */
  .fspot-setup {
    grid-template-columns: 1fr 1.2fr;
    background: #f0fbfb;
  }

  .fspot-setup-visual {
    background: var(--teal);
    padding: 40px 32px;
  }

  .setup-vis {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 28px;
    color: white;
    width: 100%;
  }

  .sv-time {
    display: flex;
    align-items: baseline;
    gap: 6px;
  }
  .sv-big {
    font-size: clamp(64px, 8vw, 96px);
    font-weight: 800;
    line-height: 1;
    color: white;
  }
  .sv-unit {
    font-size: 22px;
    font-weight: 700;
    color: rgba(255,255,255,0.7);
  }

  .sv-steps {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .sv-step {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }
  .sv-num {
    width: 36px; height: 36px;
    border-radius: 50%;
    background: rgba(255,255,255,0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 14px;
    font-weight: 800;
    color: white;
  }
  .sv-active .sv-num {
    background: white;
    color: var(--teal);
  }
  .sv-label {
    font-size: 11px;
    color: rgba(255,255,255,0.8);
    text-align: center;
    font-weight: 600;
    line-height: 1.3;
  }
  .sv-arrow {
    font-size: 14px;
    color: rgba(255,255,255,0.45);
    margin-bottom: 20px;
    flex-shrink: 0;
  }

  /* ---- 3. META PIXEL SPOTLIGHT ---- */
  .fspot-pixel {
    grid-template-columns: 1fr 1fr;
    background: #2B2033;
    border-color: transparent;
    min-height: 380px;
  }

  .fspot-pixel-visual {
    padding: 40px 36px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
  }

  .pixel-proof {
    display: flex;
    align-items: stretch;
    border-radius: 16px;
    overflow: hidden;
    width: 100%;
    border: 1px solid rgba(255,255,255,0.08);
  }
  .pp-col {
    flex: 1;
    padding: 24px 16px;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 3px;
  }
  .pp-bad {
    background: rgba(239,68,68,0.12);
    border-right: 1px solid rgba(255,255,255,0.06);
  }
  .pp-good {
    background: rgba(42,158,153,0.18);
  }
  .pp-label {
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    color: rgba(255,255,255,0.45);
    margin-bottom: 4px;
  }
  .pp-value {
    font-size: clamp(28px, 4vw, 40px);
    font-weight: 800;
    line-height: 1;
  }
  .pp-red { color: #f87171; }
  .pp-green { color: #4ade80; }
  .pp-sub {
    font-size: 12px;
    color: rgba(255,255,255,0.45);
  }
  .pp-spend {
    font-size: 11px;
    color: rgba(255,255,255,0.28);
    margin-top: 4px;
  }
  .pp-mid {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 12px;
    background: rgba(255,255,255,0.04);
    flex-shrink: 0;
  }
  .pp-vs {
    font-size: 13px;
    font-weight: 700;
    color: rgba(255,255,255,0.25);
    text-transform: uppercase;
    letter-spacing: 0.1em;
  }
  .pp-note {
    font-size: 11px;
    color: rgba(255,255,255,0.3);
    text-align: center;
    font-style: italic;
    margin: 0;
  }

  /* ---- EXTRA FEATURES STRIP ---- */
  .extra-features {
    background: white;
    border: 1px solid var(--gray-200);
    border-radius: 20px;
    padding: 32px 40px;
    margin-bottom: 32px;
  }

  .ef-header {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--gray-400);
    margin-bottom: 24px;
  }

  .ef-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 24px;
  }

  .ef-item {
    display: flex;
    align-items: flex-start;
    gap: 12px;
  }

  .ef-icon {
    font-size: 22px;
    flex-shrink: 0;
    line-height: 1;
    margin-top: 2px;
  }

  .ef-body {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .ef-title {
    font-size: 13px;
    font-weight: 700;
    color: var(--navy);
    line-height: 1.3;
  }

  .ef-desc {
    font-size: 12px;
    line-height: 1.5;
    color: var(--gray-500, #6b7280);
  }

  /* Platform CTA row */
  .platform-cta-row {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    align-items: center;
    margin-bottom: 0;
  }

  .platform-masuk-link {
    font-size: 13px;
    font-weight: 600;
    color: var(--gray-400);
    text-decoration: underline;
    transition: color 0.2s;
  }
  .platform-masuk-link:hover { color: var(--navy); }

  /* ---- FINAL CTA ---- */
  .final-cta {
    position: relative;
    background: var(--navy);
    /* REPLACE: background-image: url('/images/cta-bg.jpg'); */
    background-image: linear-gradient(135deg, #2B2033 0%, #1a3a38 100%);
    background-size: cover;
    background-position: center;
    padding: 120px 24px;
    text-align: center;
    overflow: hidden;
  }

  .cta-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, rgba(43,32,51,0.85), rgba(42,158,153,0.25));
  }

  .cta-content {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }

  .cta-buttons {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
    justify-content: center;
    margin-top: 8px;
  }

  .cta-note {
    font-size: 14px;
    color: rgba(255,255,255,0.5);
    margin-top: 8px;
  }

  .cta-assessment-link {
    font-size: 13px;
    font-weight: 500;
    color: rgba(255,255,255,0.4);
    text-decoration: underline;
    transition: color 0.2s;
  }

  .cta-assessment-link:hover { color: rgba(255,255,255,0.7); }

  /* ---- RESPONSIVE ---- */
  @media (max-width: 1024px) {
    .bento-featured { grid-column: span 12; }
    .bento-ads { grid-column: span 12; }
    .bento-consulting { grid-column: span 6; }
    .bento-masterclass { grid-column: span 6; }
    .bento-events { grid-column: span 12; }
  }

  @media (max-width: 1024px) {
    .fspot-brand { grid-template-columns: 1fr; }
    .fspot-brand-visual { min-height: 240px; }
    .fspot-setup { grid-template-columns: 1fr; }
    .fspot-pixel { grid-template-columns: 1fr; min-height: auto; }
    .ef-grid { grid-template-columns: repeat(3, 1fr); }
  }

  @media (max-width: 768px) {
    .hero-content { grid-template-columns: 1fr; gap: 40px; padding-top: 48px; }
    .hero-visual { display: none; }
    .stats-row { grid-template-columns: repeat(2, 1fr); }
    .testimonials-grid { grid-template-columns: 1fr; }
    .bento-consulting,
    .bento-masterclass { grid-column: span 12; }
    .fspot-content { padding: 32px 28px; }
    .fspot-visual { padding: 32px 24px; }
    .fspot-setup-visual { min-height: 220px; }
    .sv-big { font-size: 72px; }
    .pp-value { font-size: 28px; }
    .extra-features { padding: 24px; }
    .ef-grid { grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .assessment-nudge { flex-direction: column; text-align: center; padding: 24px; }
    .nudge-left { flex-direction: column; text-align: center; }
    .community-banner { flex-direction: column; text-align: center; padding: 24px; }
    .hero-bottom-row { flex-direction: column; gap: 12px; }
    .platform-cta-row { flex-direction: column; align-items: flex-start; }
  }

  @media (max-width: 480px) {
    .ef-grid { grid-template-columns: 1fr; }
    .brand-compare { flex-direction: column; gap: 8px; }
    .brand-arrow-col { flex-direction: row; }
    .brand-arrow-line { width: 24px; height: 1px; }
    .brand-arrow-sym { font-size: 16px; }
  }

  @media (max-width: 560px) {
    .stats-row { grid-template-columns: 1fr 1fr; }
    .hero-ctas { flex-direction: column; }
  }
</style>
