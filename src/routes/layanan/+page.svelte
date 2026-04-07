<script lang="ts">
  // Layanan — KawanBantu
  // Full breakdown of every offering with enough depth to replace a sales conversation.

  const consultingServices = [
    {
      name: 'Platform Management',
      price: 'Rp299.000/bulan',
      desc: 'Kami yang kelola platform harianmu. Setup campaign, optimasi tampilan, pastikan semuanya berjalan lancar. Kamu fokus program, kami yang urus teknisnya.',
      includes: [
        'Setup dan konfigurasi campaign',
        'Pembaruan konten platform',
        'Monitoring dan laporan performa',
        'Koordinasi via WhatsApp',
      ],
    },
    {
      name: 'Content Consulting',
      price: 'Rp1.500.000/bulan',
      desc: 'Strategi konten fundraising yang bukan cuma posting. Kami bantu kamu memahami narasi apa yang menggerakkan donatur, dan bagaimana menyampaikannya secara konsisten.',
      includes: [
        'Audit konten dan narasi saat ini',
        'Panduan copywriting campaign',
        'Review konten mingguan',
        '4 sesi konsultasi per bulan',
      ],
    },
    {
      name: 'Fundraising Consulting',
      price: 'Rp4.900.000/bulan',
      desc: 'Ini bukan sekadar saran. Ini roadmap fundraising lengkap dan eksekusi bareng tim kami selama dua bulan. Untuk NGO yang serius ingin naik level.',
      includes: [
        '5 sesi strategy meeting',
        'Strategy deck khusus organisasimu',
        '2 bulan pendampingan eksekusi',
        'Audit penuh: platform, konten, iklan',
        'Rekomendasi donor retention',
      ],
      featured: true,
    },
    {
      name: 'Team Fundraising Workshop',
      price: 'Custom',
      desc: 'Pelatihan intensif untuk tim fundraisingmu. Dari mindset sampai teknik. Cocok untuk NGO yang ingin membangun kapasitas internal, bukan sekadar bergantung pada satu orang.',
      includes: [
        'Workshop satu hari penuh',
        'Materi: psikologi donatur, narasi, digital fundraising',
        'Hands-on practice dengan campaign nyata',
        'Modul bisa dikustomisasi',
      ],
    },
  ];

  const eventTypes = [
    {
      name: 'Webinar Bulanan',
      freq: 'Setiap bulan',
      price: 'Gratis',
      icon: '💻',
      desc: 'Topik aktual seputar fundraising digital, Meta ads, narasi campaign, dan tren NGO Indonesia. Terbuka untuk semua, termasuk yang belum terdaftar di KawanBantu.',
    },
    {
      name: 'Offline NGO Meetup',
      freq: '1x per bulan',
      price: 'Berbayar',
      icon: '🤝',
      desc: 'Pertemuan tatap muka untuk fundraiser NGO aktif. Sharing pengalaman, networking, dan diskusi strategi. Lebih personal dari webinar, lebih dalam dari training biasa.',
    },
    {
      name: 'Fundraising Clinic',
      freq: '2x per bulan',
      price: 'Berbayar',
      icon: '🏥',
      desc: 'Sesi hands-on kecil dan intensif. Kamu bawa masalah nyata dari campaign-mu, kami bantu diagnosa dan carikan solusinya bersama peserta lain.',
    },
    {
      name: 'Pelatihan Intensif',
      freq: '1x per kuartal',
      price: 'Berbayar',
      icon: '🎓',
      desc: 'Training seharian penuh dengan kurikulum terstruktur. Untuk fundraiser yang ingin upgrade skill secara serius dalam satu waktu.',
    },
  ];
</script>

<svelte:head>
  <title>Layanan — KawanBantu</title>
  <meta name="description" content="Semua layanan KawanBantu: Platform gratis, BantuAds, BantuConsulting, Masterclass, Events, dan Komunitas. Satu ekosistem untuk fundraising yang benar-benar bekerja." />
</svelte:head>

<!-- ---- PAGE HERO ---- -->
<section class="page-hero">
  <div class="container">
    <span class="section-eyebrow">Layanan</span>
    <h1 class="section-title">
      Satu ekosistem untuk fundraising<br />yang benar-benar bekerja.
    </h1>
    <p class="section-desc">
      Mulai dari infrastruktur teknologi yang gratis, sampai tim ahli yang bisa kerja bareng kamu.
      Semua ada di satu tempat, dirancang khusus untuk NGO dan fundraiser Indonesia.
    </p>
    <div class="hero-ctas">
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
        Konsultasi Gratis &rarr;
      </a>
      <a href="/pricing" class="btn btn-secondary btn-lg">
        Lihat Harga
      </a>
    </div>
  </div>
</section>

<!-- ================================================
     1. PLATFORM — SHORT EXPLAINER (links to Beranda for details)
     ================================================ -->
<section id="platform" class="service-section alt platform-explainer-section">
  <div class="container">
    <div class="platform-explainer-card">
      <div class="pe-left">
        <span class="section-eyebrow">Fondasi segalanya</span>
        <h2 class="section-title">Platform fundraising brandedmu. Gratis selamanya.</h2>
        <p class="section-desc">
          Sebelum bicara layanan, kamu perlu tahu ini: KawanBantu bukan marketplace.
          Kamu dapat platform fundraising dengan nama dan brand organisasimu sendiri —
          bisa live dalam 15 menit, tanpa ngoding, tanpa bayar di awal, tanpa review berhari-hari.
          Hanya 5% dari setiap penarikan dana. Tidak ada biaya lain.
        </p>
        <div class="pe-highlights">
          <div class="pe-item"><span>✓</span> Brand kamu, bukan brand kami</div>
          <div class="pe-item"><span>✓</span> Meta Pixel + Conversion API terintegrasi</div>
          <div class="pe-item"><span>✓</span> Database donatur 100% milikmu, selalu bisa diexport</div>
          <div class="pe-item"><span>✓</span> Setup 15 menit. Tanpa developer. Tanpa review.</div>
        </div>
        <div class="pe-ctas">
          <a href="/#platform-features" class="btn btn-primary">
            Lihat semua fitur platform &rarr;
          </a>
          <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-secondary">
            Konsultasi Gratis
          </a>
        </div>
      </div>
      <div class="pe-right">
        <!-- REPLACE: Clean screenshot of KawanBantu platform dashboard -->
        <img
          src="https://placehold.co/440x320/e8f6f6/2A9E99?text=REPLACE%3A+Platform+Dashboard"
          alt="Platform KawanBantu"
          style="width:100%; border-radius: 16px; object-fit: cover;"
        />
        <div class="pe-stat-pill">
          <span class="pe-stat-free">GRATIS</span>
          <span class="pe-stat-sep">+</span>
          <span class="pe-stat-fee">5% per penarikan</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================================================
     2. BANTUADS
     ================================================ -->
<section id="bantuads" class="service-section">
  <div class="container">
    <div class="service-intro reverse">
      <div class="service-intro-visual">
        <!-- REPLACE: Photo or graphic showing Meta Ads dashboard with donation results, or team working on ads -->
        <img
          src="https://placehold.co/540x400/f3eef9/8A59B3?text=REPLACE%3A+BantuAds+Campaign+Results"
          alt="BantuAds"
          class="service-img"
        />
      </div>
      <div class="service-intro-text">
        <span class="section-eyebrow">BantuAds</span>
        <h2 class="section-title">
          Iklan Meta yang dikelola tim kami,<br />dioptimasi untuk donasi.
        </h2>
        <p class="section-desc">
          Bukan sekadar pasang iklan. Tim kami yang rancang strategi, buat konten, dan optimalkan
          performance-nya. Dengan Conversion API terintegrasi, setiap rupiah iklanmu bekerja
          lebih keras.
        </p>
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary" style="align-self: flex-start;">
          Tanya Soal BantuAds &rarr;
        </a>
      </div>
    </div>

    <!-- BantuAds detail cards -->
    <div class="bantuads-detail">
      <div class="ba-card">
        <h4>Andromeda Strategy</h4>
        <p>
          Kami pakai pendekatan yang terbukti: broad targeting di Meta, tapi creative
          yang sangat spesifik. Creative adalah targeting-nya. 3 variasi hook per campaign,
          yang paling lemah diganti tiap minggu. Algoritma Meta belajar lebih cepat,
          donasi masuk lebih efisien.
        </p>
      </div>
      <div class="ba-card">
        <h4>Conversion API Penuh</h4>
        <p>
          Bukan sekadar pasang Pixel di depan. Kami integrasikan Conversion API langsung ke
          backend platform, jadi setiap donasi — baik online maupun offline — terkirim ke Meta
          sebagai sinyal konversi. Hasilnya? Meta tahu siapa yang benar-benar berdonasi.
        </p>
      </div>
      <div class="ba-card">
        <h4>Whitelisted Ad Account</h4>
        <p>
          Ad account kami sudah diwhitelist Meta sejak Q2 2026. Artinya tidak ada batas spend
          harian, tidak ada risiko kena ban tiba-tiba. Campaign kamu bisa scale tanpa hambatan
          teknis dari Meta.
        </p>
      </div>
      <div class="ba-card">
        <h4>Konten Add-on</h4>
        <p>
          Tidak punya video untuk iklan? Kami bisa bantu produksi. Rp300.000 per video,
          dengan 3 variasi hook yang langsung siap dipakai di Meta. Format vertikal,
          durasi optimal, narasi fundraising yang diuji.
        </p>
      </div>
    </div>

    <!-- BantuAds proof table -->
    <div class="proof-comparison">
      <h3>Perbedaannya nyata.</h3>
      <div class="comparison-table">
        <div class="ct-header">
          <div></div>
          <div class="ct-col bad-col">Tanpa Pixel</div>
          <div class="ct-col good-col">Dengan BantuAds + Conversion API</div>
        </div>
        <div class="ct-row">
          <div class="ct-label">Budget iklan</div>
          <div class="ct-val">Rp253.000</div>
          <div class="ct-val highlight">Rp10.600.000</div>
        </div>
        <div class="ct-row">
          <div class="ct-label">Total donasi masuk</div>
          <div class="ct-val bad">Rp0</div>
          <div class="ct-val good">Rp37.000.000</div>
        </div>
        <div class="ct-row">
          <div class="ct-label">ROAS</div>
          <div class="ct-val bad">0x</div>
          <div class="ct-val good">3.5x</div>
        </div>
        <div class="ct-row">
          <div class="ct-label">Yang dioptimasi Meta</div>
          <div class="ct-val">Klik</div>
          <div class="ct-val good">Donasi nyata</div>
        </div>
      </div>
      <p class="comparison-note">Data dari campaign NGO aktif di platform KawanBantu, Q1 2026.</p>
    </div>
  </div>
</section>

<!-- ================================================
     3. BANTUCONSULTING
     ================================================ -->
<section id="bantuconsulting" class="service-section alt">
  <div class="container">
    <div class="service-header">
      <span class="section-eyebrow">BantuConsulting</span>
      <h2 class="section-title">
        Tim ahli fundraising di sisimu.
      </h2>
      <p class="section-desc">
        Platform yang canggih tidak otomatis menghasilkan donasi. Yang menentukan hasil adalah
        strategi yang tepat, narasi yang kuat, dan eksekusi yang konsisten. Di sinilah BantuConsulting masuk.
      </p>
    </div>

    <!-- Sales copy — the "why" before the pricing grid -->
    <div class="consulting-sales-copy">
      <div class="csc-left">
        <!-- REPLACE: Photo of Syifa/Dean in a working session with an NGO — collaborative, real, warm -->
        <img
          src="https://placehold.co/540x400/2B2033/F7F2EA?text=REPLACE%3A+Sesi+Kerja+dengan+NGO"
          alt="BantuConsulting — sesi kerja"
          class="csc-img"
        />
      </div>
      <div class="csc-right">
        <h3 class="csc-title">Kami tidak kasih template. Kami masuk ke kondisi organisasimu.</h3>
        <p class="csc-body">
          Kebanyakan konsultasi fundraising berhenti di saran. Kamu pulang dengan slide deck
          bagus, tapi tidak ada yang berubah minggu depan karena tidak ada yang memastikan eksekusinya.
        </p>
        <p class="csc-body">
          BantuConsulting berbeda. Tim kami kerja bareng denganmu — mulai dari audit platform
          dan kontenmu yang sekarang, sampai mendampingi eksekusi campaign nyata. Kami tahu
          persis apa yang bekerja untuk fundraiser NGO Indonesia karena kami lihat datanya setiap hari.
        </p>
        <p class="csc-body">
          Kamu tidak perlu tahu semuanya. Kamu cukup tahu bahwa kamu butuh hasil yang lebih baik —
          kami yang bantu kamu figureout-kan jalannya.
        </p>
        <div class="csc-points">
          <div class="csc-point">
            <span class="csc-check">✓</span>
            <span>Berbasis data nyata dari platform KawanBantu — bukan asumsi</span>
          </div>
          <div class="csc-point">
            <span class="csc-check">✓</span>
            <span>Tim yang sama yang mengelola BantuAds dan membangun platform ini</span>
          </div>
          <div class="csc-point">
            <span class="csc-check">✓</span>
            <span>Fokus pada eksekusi, bukan sekadar rekomendasi</span>
          </div>
        </div>
      </div>
    </div>

    <div class="consulting-grid">
      {#each consultingServices as svc}
        <div class="consulting-card" class:featured={svc.featured}>
          {#if svc.featured}
            <div class="featured-badge">Paling Populer</div>
          {/if}
          <div class="cc-price">{svc.price}</div>
          <h3 class="cc-name">{svc.name}</h3>
          <p class="cc-desc">{svc.desc}</p>
          <ul class="cc-includes">
            {#each svc.includes as item}
              <li>
                <span class="check">✓</span>
                {item}
              </li>
            {/each}
          </ul>
          <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener"
            class="btn {svc.featured ? 'btn-primary' : 'btn-secondary'}"
            style="margin-top: auto; text-align: center; justify-content: center;">
            Tanya & Konsultasi
          </a>
        </div>
      {/each}
    </div>

    <div class="consulting-note">
      <p>
        Tidak yakin mana yang cocok? <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener">Konsultasi gratis dulu</a> dengan tim kami.
        Kami bantu kamu menentukan langkah yang paling tepat untuk kondisi organisasimu saat ini.
      </p>
    </div>
  </div>
</section>

<!-- ================================================
     4. MASTERCLASS
     ================================================ -->
<section id="masterclass" class="service-section">
  <div class="container">
    <div class="service-intro">
      <div class="service-intro-text">
        <span class="section-eyebrow">Edukasi</span>
        <h2 class="section-title">
          Fundraising Masterclass.<br />5 jam yang mengubah cara kamu galang dana.
        </h2>
        <p class="section-desc">
          Bukan teori kosong. Ini kurikulum yang dibangun dari ratusan campaign fundraising
          nyata di Indonesia. Mulai dari psikologi donatur, narasi yang menggerakkan, sampai
          strategi konten dan digital ads yang bekerja.
        </p>
        <div class="masterclass-specs">
          <div class="spec-item">
            <span class="spec-num">5</span>
            <span class="spec-label">Jam materi</span>
          </div>
          <div class="spec-divider"></div>
          <div class="spec-item">
            <span class="spec-num">7</span>
            <span class="spec-label">Modul</span>
          </div>
          <div class="spec-divider"></div>
          <div class="spec-item">
            <span class="spec-num">Rp299k</span>
            <span class="spec-label">Akses selamanya</span>
          </div>
        </div>
        <a href="https://clicky.id/kawanbantu/kbtcourse" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
          Ikut Masterclass &rarr;
        </a>
      </div>
      <div class="service-intro-visual">
        <!-- REPLACE: Photo or thumbnail of masterclass — professional instructor feel, or course UI screenshot -->
        <img
          src="https://placehold.co/540x420/2B2033/F7F2EA?text=REPLACE%3A+Thumbnail+Masterclass"
          alt="Fundraising Masterclass KawanBantu"
          class="service-img"
        />
      </div>
    </div>

    <!-- Module preview -->
    <div class="module-preview">
      <h3>Yang kamu pelajari</h3>
      <div class="modules-grid">
        <div class="module-item">
          <span class="module-num">01</span>
          <div>
            <h4>Fundraising adalah Penjualan</h4>
            <p>Mindset yang mengubah segalanya. Impact adalah kewajiban, bukan diferensiator.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">02</span>
          <div>
            <h4>Psikologi Donatur</h4>
            <p>Tiga alasan orang berdonasi: Empati, Trust, dan Ego. Cara mengaktifkan ketiganya.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">03</span>
          <div>
            <h4>Narasi GTOM</h4>
            <p>Framework Goal-Target-Outcome-Message untuk membangun campaign yang menggerakkan.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">04</span>
          <div>
            <h4>Landing Page yang Konversi</h4>
            <p>Bukan fitur, tapi outcome yang harus memimpin. Cara membangun halaman yang meyakinkan.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">05</span>
          <div>
            <h4>Strategi Konten Fundraising</h4>
            <p>Pilar konten, format, dan jadwal posting yang membangun kepercayaan dan mendorong donasi.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">06</span>
          <div>
            <h4>Meta Ads untuk NGO</h4>
            <p>Setup Pixel, Conversion API, targeting, dan creative yang dioptimasi untuk donasi.</p>
          </div>
        </div>
        <div class="module-item">
          <span class="module-num">07</span>
          <div>
            <h4>Retensi Donatur</h4>
            <p>Donor funnel dari Awareness ke Retention. Cara membangun donatur setia, bukan satu kali.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================================================
     5. EVENTS
     ================================================ -->
<section id="events" class="service-section alt">
  <div class="container">
    <div class="service-header">
      <span class="section-eyebrow">Events</span>
      <h2 class="section-title">
        Belajar bareng, tumbuh bersama.
      </h2>
      <p class="section-desc">
        Kami rutin mengadakan berbagai acara untuk fundraiser NGO Indonesia. Dari webinar
        gratis sampai pelatihan intensif seharian penuh. Selalu ada yang relevan untuk
        tahap kamu saat ini.
      </p>
    </div>

    <div class="events-grid">
      {#each eventTypes as event}
        <div class="event-card">
          <div class="event-icon">{event.icon}</div>
          <div class="event-meta">
            <span class="event-freq">{event.freq}</span>
            <span class="event-price" class:free={event.price === 'Gratis'}>{event.price}</span>
          </div>
          <h3 class="event-name">{event.name}</h3>
          <p class="event-desc">{event.desc}</p>
        </div>
      {/each}
    </div>

    <!-- REPLACE: Photo of an actual KawanBantu event — people in a room, engaged, learning -->
    <div class="events-photo">
      <img
        src="https://placehold.co/1160x360/F7F2EA/2B2033?text=REPLACE%3A+Foto+Event+KawanBantu+NGO+Meetup"
        alt="KawanBantu NGO Event"
        style="width:100%; border-radius: 20px; object-fit: cover; height: 320px;"
      />
    </div>

    <div class="events-cta">
      <p>Ikuti event berikutnya</p>
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary">
        Daftar dan Tanya Jadwal &rarr;
      </a>
    </div>
  </div>
</section>

<!-- ================================================
     6. KOMUNITAS
     ================================================ -->
<section id="komunitas" class="service-section komunitas-section">
  <!-- REPLACE: Full-width background — group of NGO fundraisers, warm lighting, collaborative -->
  <div class="komunitas-bg">
    <!-- bg image via CSS -->
  </div>
  <div class="komunitas-overlay"></div>
  <div class="container komunitas-content">
    <span class="section-eyebrow" style="color: rgba(255,255,255,0.6)">Komunitas</span>
    <h2 class="section-title light">
      Kamu tidak sendirian.
    </h2>
    <p class="section-desc light" style="max-width: 560px;">
      Bergabung dengan ratusan fundraiser NGO Indonesia yang saling berbagi pengalaman,
      strategi, dan dukungan. Di komunitas ini, yang lebih berpengalaman membantu yang
      baru mulai. Yang berhasil menginspirasi yang sedang berjuang.
    </p>
    <div class="komunitas-benefits">
      <div class="kb-item">
        <span class="kb-icon">💬</span>
        <span>Forum diskusi aktif sesama fundraiser NGO</span>
      </div>
      <div class="kb-item">
        <span class="kb-icon">📚</span>
        <span>Resource sharing: template, panduan, case study</span>
      </div>
      <div class="kb-item">
        <span class="kb-icon">🤝</span>
        <span>Koneksi langsung dengan NGO lain yang relevan</span>
      </div>
      <div class="kb-item">
        <span class="kb-icon">🏆</span>
        <span>Update strategi dan insight eksklusif dari tim KawanBantu</span>
      </div>
    </div>
    <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg" style="align-self: flex-start;">
      Gabung Komunitas &rarr;
    </a>
  </div>
</section>

<!-- ================================================
     ASSESSMENT LEAD MAGNET + FINAL CTA
     ================================================ -->
<section class="service-cta-section">
  <div class="container">
    <div class="dual-cta">
      <div class="cta-card assessment">
        <span class="cta-tag">Gratis</span>
        <h3>Belum tahu harus mulai dari mana?</h3>
        <p>
          Ikut Fundraising Readiness Assessment. 5 menit, gratis, dan hasilnya akan
          membantumu memahami persis di mana kondisi fundraisingmu dan langkah apa
          yang paling tepat selanjutnya.
        </p>
        <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-primary">
          Mulai Assessment &rarr;
        </a>
      </div>
      <div class="cta-card consult">
        <span class="cta-tag purple">Gratis</span>
        <h3>Sudah punya gambaran tapi ingin diskusi dulu?</h3>
        <p>
          Konsultasi gratis dengan tim kami. Tidak ada sales pressure. Kami akan bantu
          kamu menentukan layanan mana yang paling sesuai dengan kondisi dan tujuan
          organisasimu.
        </p>
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary">
          Konsultasi Gratis &rarr;
        </a>
      </div>
    </div>
  </div>
</section>

<style>
  /* ---- PAGE HERO ---- */
  .page-hero {
    padding: 96px 24px 72px;
    /* Layanan: teal-led gradient — visually distinct from Beranda's dark navy */
    background: linear-gradient(135deg, #1a6e6b 0%, #2A9E99 45%, #8A59B3 100%);
    color: white;
  }

  .page-hero .section-eyebrow {
    color: rgba(255,255,255,0.5);
  }

  .page-hero .section-title {
    color: white;
    max-width: 700px;
    margin-bottom: 16px;
  }

  .page-hero .section-desc {
    color: rgba(255,255,255,0.7);
    max-width: 600px;
    margin-bottom: 32px;
  }

  .hero-ctas {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
  }

  /* ---- SERVICE SECTIONS ---- */
  .service-section {
    padding: 96px 0;
  }

  .service-section.alt {
    background: #f5f5f5;
  }

  .service-intro {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 72px;
    align-items: center;
    margin-bottom: 64px;
  }

  .service-intro.reverse {
    direction: rtl;
  }

  .service-intro.reverse > * {
    direction: ltr;
  }

  .service-intro-text {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .service-img {
    width: 100%;
    border-radius: 20px;
    object-fit: cover;
  }

  .service-badges {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }

  .badge {
    font-size: 12px;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 100px;
  }

  .badge.green {
    background: #e6f4ea;
    color: #1a7341;
  }

  .badge.gray {
    background: #e8e8e8;
    color: #5c5c5c;
  }

  .service-header {
    text-align: center;
    margin-bottom: 48px;
  }

  .service-header .section-desc {
    margin: 0 auto;
  }

  /* Platform explainer card */
  .platform-explainer-section {
    padding: 80px 0;
  }

  .platform-explainer-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 56px;
    align-items: center;
    background: white;
    border-radius: 28px;
    padding: 56px;
    box-shadow: 0 2px 32px rgba(42,158,153,0.08);
    border: 1px solid rgba(42,158,153,0.12);
  }

  .pe-left {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .pe-left .section-title {
    font-size: 28px;
    margin: 0;
  }

  .pe-left .section-desc {
    font-size: 15px;
    line-height: 1.7;
    color: #5c5c5c;
    margin: 0;
  }

  .pe-highlights {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 4px;
  }

  .pe-item {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    font-size: 14px;
    font-weight: 500;
    color: #2B2033;
    line-height: 1.5;
  }

  .pe-item span {
    color: var(--teal);
    font-weight: 700;
    font-size: 16px;
    flex-shrink: 0;
    margin-top: 1px;
  }

  .pe-ctas {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 8px;
  }

  .pe-right {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
  }

  .pe-right img {
    width: 100%;
    border-radius: 16px;
    border: 1px solid rgba(0,0,0,0.08);
    box-shadow: 0 8px 32px rgba(0,0,0,0.1);
  }

  .pe-stat-pill {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: #2B2033;
    color: white;
    border-radius: 100px;
    padding: 10px 24px;
    font-size: 14px;
    font-weight: 600;
    align-self: center;
  }

  .pe-stat-free {
    color: #4ade80;
    font-size: 18px;
    font-weight: 800;
    letter-spacing: 0.04em;
  }

  .pe-stat-sep {
    color: rgba(255,255,255,0.4);
    font-size: 16px;
  }

  .pe-stat-fee {
    color: rgba(255,255,255,0.85);
  }

  /* Platform features grid */
  .features-section-title {
    text-align: center;
    margin-bottom: 32px;
  }

  .features-section-title h3 {
    font-size: 24px;
    font-weight: 700;
    color: #2B2033;
  }

  .platform-features-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
  }

  .pf-card {
    background: white;
    border-radius: 16px;
    padding: 28px 24px;
    border: 1px solid #e8e8e8;
    display: flex;
    flex-direction: column;
    gap: 10px;
    transition: box-shadow 0.2s, transform 0.2s;
  }

  .pf-card:hover {
    box-shadow: 0 8px 24px rgba(43,32,51,0.12);
    transform: translateY(-2px);
  }

  .pf-card.highlight {
    grid-column: span 2;
    background: linear-gradient(135deg, #2B2033, #1a3a38);
    color: white;
    border: none;
  }

  .pf-card.highlight h4 {
    color: white;
  }

  .pf-card.highlight p {
    color: rgba(255,255,255,0.75);
  }

  .pf-icon {
    font-size: 28px;
    margin-bottom: 4px;
  }

  .pf-card h4 {
    font-size: 15px;
    font-weight: 700;
    color: #2B2033;
    line-height: 1.4;
  }

  .pf-card p {
    font-size: 13px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  .pf-proof {
    margin-top: 8px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .pf-proof-bad {
    font-size: 13px;
    font-weight: 600;
    color: #e57373;
    padding: 6px 12px;
    background: rgba(255,255,255,0.08);
    border-radius: 8px;
  }

  .pf-proof-good {
    font-size: 13px;
    font-weight: 600;
    color: #4dd0cc;
    padding: 6px 12px;
    background: rgba(255,255,255,0.08);
    border-radius: 8px;
  }

  /* BantuAds */
  .bantuads-detail {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin-bottom: 56px;
  }

  .ba-card {
    background: white;
    border-radius: 16px;
    padding: 28px 24px;
    border: 1px solid #e8e8e8;
  }

  .ba-card h4 {
    font-size: 16px;
    font-weight: 700;
    color: #2B2033;
    margin-bottom: 10px;
  }

  .ba-card p {
    font-size: 14px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  /* Proof comparison */
  .proof-comparison {
    background: white;
    border-radius: 20px;
    padding: 40px;
    border: 1px solid #e8e8e8;
  }

  .proof-comparison h3 {
    font-size: 22px;
    font-weight: 700;
    color: #2B2033;
    margin-bottom: 24px;
  }

  .comparison-table {
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid #e8e8e8;
    margin-bottom: 16px;
  }

  .ct-header {
    display: grid;
    grid-template-columns: 1fr 1.5fr 1.5fr;
    background: #f5f5f5;
    padding: 14px 20px;
    font-size: 13px;
    font-weight: 700;
    color: #5c5c5c;
  }

  .ct-col.bad-col { color: #c0392b; }
  .ct-col.good-col { color: #1a7341; }

  .ct-row {
    display: grid;
    grid-template-columns: 1fr 1.5fr 1.5fr;
    padding: 14px 20px;
    border-top: 1px solid #e8e8e8;
    font-size: 14px;
    align-items: center;
  }

  .ct-label {
    font-weight: 600;
    color: #2B2033;
  }

  .ct-val { color: #5c5c5c; }
  .ct-val.bad { color: #c0392b; font-weight: 700; }
  .ct-val.good { color: #1a7341; font-weight: 700; }
  .ct-val.highlight { background: #e6f4ea; padding: 4px 10px; border-radius: 8px; font-weight: 700; color: #1a7341; display: inline-block; }

  .comparison-note {
    font-size: 12px;
    color: #9e9e9e;
  }

  /* Consulting sales copy */
  .consulting-sales-copy {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 56px;
    align-items: center;
    margin-bottom: 56px;
    padding: 48px;
    background: white;
    border-radius: 24px;
    border: 1px solid rgba(42,158,153,0.12);
  }

  .csc-left {}

  .csc-img {
    width: 100%;
    border-radius: 16px;
    object-fit: cover;
    aspect-ratio: 4/3;
  }

  .csc-right {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .csc-title {
    font-size: 22px;
    font-weight: 700;
    color: #2B2033;
    line-height: 1.35;
  }

  .csc-body {
    font-size: 15px;
    line-height: 1.75;
    color: #5c5c5c;
    margin: 0;
  }

  .csc-points {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 4px;
    padding-top: 16px;
    border-top: 1px solid rgba(42,158,153,0.15);
  }

  .csc-point {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    font-size: 14px;
    color: #2B2033;
    font-weight: 500;
    line-height: 1.5;
  }

  .csc-check {
    color: var(--teal);
    font-weight: 700;
    font-size: 16px;
    flex-shrink: 0;
    margin-top: 1px;
  }

  .consulting-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    align-items: start;
    margin-bottom: 32px;
  }

  .consulting-card {
    background: white;
    border-radius: 20px;
    padding: 28px 24px;
    border: 1px solid #e8e8e8;
    display: flex;
    flex-direction: column;
    gap: 12px;
    position: relative;
    height: 100%;
  }

  .consulting-card.featured {
    border: 2px solid #2A9E99;
    background: linear-gradient(to bottom, #f0fbfb, white);
  }

  .featured-badge {
    position: absolute;
    top: -12px;
    left: 50%;
    transform: translateX(-50%);
    background: #2A9E99;
    color: white;
    font-size: 11px;
    font-weight: 700;
    padding: 4px 14px;
    border-radius: 100px;
    white-space: nowrap;
  }

  .cc-price {
    font-size: 20px;
    font-weight: 800;
    color: #2A9E99;
  }

  .cc-name {
    font-size: 17px;
    font-weight: 700;
    color: #2B2033;
  }

  .cc-desc {
    font-size: 13px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  .cc-includes {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
    flex: 1;
  }

  .cc-includes li {
    font-size: 13px;
    color: #5c5c5c;
    display: flex;
    align-items: flex-start;
    gap: 8px;
    line-height: 1.5;
  }

  .check {
    color: #2A9E99;
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 1px;
  }

  .consulting-note {
    text-align: center;
    background: #f5f5f5;
    border-radius: 16px;
    padding: 24px 32px;
    font-size: 15px;
    color: #5c5c5c;
    line-height: 1.6;
  }

  .consulting-note a {
    color: #2A9E99;
    font-weight: 600;
    text-decoration: underline;
  }

  /* Masterclass */
  .masterclass-specs {
    display: flex;
    align-items: center;
    gap: 0;
    background: #f5f5f5;
    border-radius: 16px;
    overflow: hidden;
  }

  .spec-item {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px;
    gap: 4px;
  }

  .spec-num {
    font-size: 24px;
    font-weight: 800;
    color: #2A9E99;
  }

  .spec-label {
    font-size: 12px;
    color: #5c5c5c;
  }

  .spec-divider {
    width: 1px;
    height: 48px;
    background: #e8e8e8;
    flex-shrink: 0;
  }

  .module-preview {
    margin-top: 64px;
  }

  .module-preview h3 {
    font-size: 22px;
    font-weight: 700;
    color: #2B2033;
    margin-bottom: 28px;
  }

  .modules-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }

  .module-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    background: #f5f5f5;
    border-radius: 14px;
    padding: 20px 24px;
  }

  .module-num {
    font-size: 13px;
    font-weight: 800;
    color: #8A59B3;
    background: #f3eef9;
    padding: 4px 10px;
    border-radius: 100px;
    flex-shrink: 0;
    white-space: nowrap;
  }

  .module-item h4 {
    font-size: 15px;
    font-weight: 700;
    color: #2B2033;
    margin-bottom: 4px;
  }

  .module-item p {
    font-size: 13px;
    color: #5c5c5c;
    line-height: 1.6;
  }

  /* Events */
  .events-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-bottom: 40px;
  }

  .event-card {
    background: white;
    border-radius: 20px;
    padding: 28px 24px;
    border: 1px solid #e8e8e8;
    display: flex;
    flex-direction: column;
    gap: 12px;
    transition: box-shadow 0.2s, transform 0.2s;
  }

  .event-card:hover {
    box-shadow: 0 8px 24px rgba(43,32,51,0.12);
    transform: translateY(-2px);
  }

  .event-icon {
    font-size: 32px;
  }

  .event-meta {
    display: flex;
    gap: 8px;
    align-items: center;
    flex-wrap: wrap;
  }

  .event-freq {
    font-size: 11px;
    font-weight: 600;
    color: #9e9e9e;
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }

  .event-price {
    font-size: 11px;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 100px;
    background: #e8e8e8;
    color: #5c5c5c;
  }

  .event-price.free {
    background: #e6f4ea;
    color: #1a7341;
  }

  .event-name {
    font-size: 17px;
    font-weight: 700;
    color: #2B2033;
  }

  .event-desc {
    font-size: 13px;
    line-height: 1.7;
    color: #5c5c5c;
    flex: 1;
  }

  .events-photo {
    margin-bottom: 40px;
  }

  .events-cta {
    display: flex;
    align-items: center;
    gap: 20px;
    justify-content: center;
  }

  .events-cta p {
    font-size: 16px;
    font-weight: 600;
    color: #2B2033;
  }

  /* Komunitas */
  .komunitas-section {
    position: relative;
    background: #2B2033;
    /* REPLACE: background-image: url('/images/komunitas-bg.jpg') */
    overflow: hidden;
  }

  .komunitas-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to right, rgba(43,32,51,0.95) 40%, rgba(43,32,51,0.6));
    z-index: 1;
  }

  .komunitas-content {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    gap: 24px;
  }

  .komunitas-benefits {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    max-width: 600px;
  }

  .kb-item {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 14px;
    color: rgba(255,255,255,0.8);
  }

  .kb-icon {
    font-size: 20px;
    flex-shrink: 0;
  }

  /* Dual CTA */
  .service-cta-section {
    padding: 80px 0;
    background: white;
  }

  .dual-cta {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }

  .cta-card {
    border-radius: 24px;
    padding: 40px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .cta-card.assessment {
    background: linear-gradient(135deg, #e8f6f6 0%, #f3eef9 100%);
    border: 1px solid rgba(42,158,153,0.2);
  }

  .cta-card.consult {
    background: #2B2033;
    color: white;
  }

  .cta-card h3 {
    font-size: 20px;
    font-weight: 700;
    color: #2B2033;
  }

  .cta-card.consult h3 { color: white; }

  .cta-card p {
    font-size: 14px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  .cta-card.consult p { color: rgba(255,255,255,0.7); }

  .cta-tag {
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

  .cta-tag.purple {
    background: rgba(255,255,255,0.15);
    color: white;
  }

  /* ---- RESPONSIVE ---- */
  @media (max-width: 1024px) {
    .platform-features-grid { grid-template-columns: repeat(2, 1fr); }
    .pf-card.highlight { grid-column: span 2; }
    .consulting-grid { grid-template-columns: repeat(2, 1fr); }
    .events-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 768px) {
    .service-intro { grid-template-columns: 1fr; gap: 32px; }
    .service-intro.reverse { direction: ltr; }
    .service-intro-visual { order: -1; }
    .platform-features-grid { grid-template-columns: 1fr; }
    .pf-card.highlight { grid-column: span 1; }
    .bantuads-detail { grid-template-columns: 1fr; }
    .consulting-grid { grid-template-columns: 1fr; }
    .consulting-sales-copy { grid-template-columns: 1fr; gap: 24px; padding: 24px; }
    .csc-title { font-size: 19px; }
    .modules-grid { grid-template-columns: 1fr; }
    .events-grid { grid-template-columns: 1fr; }
    .dual-cta { grid-template-columns: 1fr; }
    .komunitas-benefits { grid-template-columns: 1fr; }
    .comparison-table { font-size: 12px; }
    .ct-header, .ct-row { grid-template-columns: 1fr 1fr 1.2fr; padding: 12px 14px; }
    .platform-explainer-card { grid-template-columns: 1fr; gap: 32px; padding: 32px 24px; }
    .pe-ctas { flex-direction: column; }
    .pe-ctas .btn { text-align: center; }
  }
</style>
