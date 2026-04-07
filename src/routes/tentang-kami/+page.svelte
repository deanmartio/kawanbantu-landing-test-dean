<script lang="ts">
  // Tentang Kami — KawanBantu
  // Our story, mission, and team. Human and honest.

  const team = [
    {
      name: 'Dean Martio',
      role: 'CEO & Co-founder',
      bio: 'Visioner di balik KawanBantu. Dean percaya bahwa hambatan terbesar NGO Indonesia bukan kurangnya niat baik, tapi kurangnya infrastruktur yang tepat.',
      // REPLACE: Professional but warm headshot of Dean
      photo: 'https://placehold.co/280x320/2B2033/F7F2EA?text=REPLACE%3A+Foto+Dean',
    },
    {
      name: 'Ryan',
      role: 'CPO & Co-founder',
      bio: 'Memimpin pengembangan produk KawanBantu dari hari pertama. Ryan memastikan setiap fitur yang dibangun benar-benar menyelesaikan masalah nyata fundraiser NGO.',
      photo: 'https://placehold.co/280x320/2A9E99/white?text=REPLACE%3A+Foto+Ryan',
    },
    {
      name: 'Ansari',
      role: 'CTO & Co-founder',
      bio: '10 tahun pengalaman engineering. Ansari membangun arsitektur teknis KawanBantu yang robust, aman, dan siap scale bersama ribuan NGO.',
      photo: 'https://placehold.co/280x320/8A59B3/white?text=REPLACE%3A+Foto+Ansari',
    },
    {
      name: 'Nurusyifa Widia',
      role: 'Co-founder & CMO',
      bio: 'Co-founder KawanBantu dengan lima tahun background di sales dan partnerships. Syifa membangun seluruh pipeline sales, memimpin strategi go-to-market, dan menjaga hubungan dengan top accounts.',
      photo: 'https://placehold.co/280x320/2B2033/F7F2EA?text=REPLACE%3A+Foto+Syifa',
    },
    {
      name: 'Fara',
      role: 'Senior Sales Manager',
      bio: 'Full-timer pertama KawanBantu. Fara memimpin aktivasi pipeline dan memastikan setiap NGO yang bergabung benar-benar bisa mulai fundraising dengan baik.',
      photo: 'https://placehold.co/280x320/2A9E99/white?text=REPLACE%3A+Foto+Fara',
    },
    {
      name: 'Sekar',
      role: 'Head of Creative',
      bio: 'Kepala kreatif yang bertanggung jawab atas semua konten visual dan narasi KawanBantu. Sekar memastikan setiap pesan yang keluar terasa manusiawi dan menggerakkan.',
      photo: 'https://placehold.co/280x320/8A59B3/white?text=REPLACE%3A+Foto+Sekar',
    },
  ];

  const milestones = [
    { year: 'Apr 2024', event: 'Ide KawanBantu lahir dari satu pertanyaan sederhana: kenapa NGO Indonesia harus galang dana di platform orang lain?' },
    { year: 'Okt 2024', event: 'Platform KawanBantu resmi diluncurkan. NGO pertama langsung bisa setup dalam 15 menit dan menerima donasi hari yang sama.' },
    { year: 'Jan 2025', event: 'Lebih dari 100 NGO terdaftar. BantuAds diluncurkan dengan Conversion API terintegrasi, pertama di Indonesia untuk fundraising.' },
    { year: 'Q1 2026', event: 'Rp829M GDV dalam satu kuartal. 900+ NGO terdaftar. Satu misi yang semakin jelas: Semua Bisa Berdampak.' },
    { year: 'Apr 2026', event: 'Fara bergabung sebagai full-timer pertama. Tim mulai terbentuk untuk scale lebih jauh.' },
  ];

  const values = [
    {
      icon: '🌱',
      title: 'Semua Bisa Berdampak',
      desc: 'Kami percaya bahwa hambatan teknis dan biaya tidak seharusnya menghalangi siapapun yang ingin membuat perubahan. Makanya platform ini gratis, dan selalu akan gratis.',
    },
    {
      icon: '🤝',
      title: 'Kawan, Bukan Vendor',
      desc: 'Kami bukan platform yang kamu bayar dan lupakan. Kami partner yang tumbuh bareng organisasimu. Kalau fundraisingmu bagus, kami ikut senang.',
    },
    {
      icon: '🔓',
      title: 'Data Milikmu, Selalu',
      desc: 'Kami tidak pernah menahan data donaturmu sebagai leverage. Database donatur bisa diexport kapan saja, tanpa syarat. Itu prinsip yang tidak akan kami kompromikan.',
    },
    {
      icon: '📊',
      title: 'Berbasis Data, Bukan Asumsi',
      desc: 'Setiap rekomendasi yang kami kasih didasari data nyata dari ratusan campaign NGO di platform kami. Kami tahu apa yang bekerja karena kami lihat langsung hasilnya.',
    },
  ];
</script>

<svelte:head>
  <title>Tentang Kami — KawanBantu</title>
  <meta name="description" content="KawanBantu lahir dari satu keyakinan: Semua Bisa Berdampak. Kenali cerita, tim, dan misi kami membangun infrastruktur fundraising untuk NGO Indonesia." />
</svelte:head>

<!-- ---- PAGE HERO ---- -->
<section class="about-hero">
  <div class="container">
    <div class="about-hero-inner">
      <div class="about-hero-text">
        <span class="section-eyebrow">Tentang Kami</span>
        <h1 class="section-title" style="color: white; font-size: clamp(36px, 5vw, 56px);">
          Kami percaya bahwa dampak seharusnya tidak dibatasi oleh teknologi.
        </h1>
        <p style="font-size: 18px; line-height: 1.75; color: rgba(255,255,255,0.75); max-width: 600px;">
          KawanBantu lahir dari satu pengamatan sederhana: NGO Indonesia punya niat yang kuat,
          tapi sering terhambat oleh infrastruktur yang tidak tepat. Kami membangun jawabannya.
        </p>
      </div>
      <!-- REPLACE: Team photo — the KawanBantu team together, candid and genuine, not corporate -->
      <div class="about-hero-img">
        <img
          src="https://placehold.co/560x400/2B2033/F7F2EA?text=REPLACE%3A+Foto+Tim+KawanBantu"
          alt="Tim KawanBantu"
          style="width:100%; border-radius: 24px; object-fit: cover;"
        />
      </div>
    </div>
  </div>
</section>

<!-- ---- THE STORY ---- -->
<section class="story-section">
  <div class="container">
    <div class="story-inner">
      <div class="story-label">
        <span class="section-eyebrow">Cerita kami</span>
      </div>
      <div class="story-content">
        <h2 class="section-title">
          Kenapa NGO harus galang dana di platform orang lain?
        </h2>

        <div class="story-paragraphs">
          <p>
            Pertanyaan itu yang mengawali KawanBantu. Kami melihat banyak NGO Indonesia yang
            punya misi luar biasa, tim yang berdedikasi, dan program yang berdampak nyata.
            Tapi ketika harus membangun sistem fundraisingnya sendiri, banyak yang mandek.
            Bangun platform sendiri mahal. Daftar di marketplace existing butuh review berhari-hari
            dan donatur kenal nama platform lain, bukan nama organisasi mereka.
          </p>
          <p>
            Kami rasa itu tidak seharusnya begitu. Kalau kamu punya misi yang jelas,
            kamu seharusnya langsung bisa mulai. Tanpa hambatan teknis. Tanpa biaya besar di awal.
            Tanpa nunggu izin dari siapapun.
          </p>
          <p>
            KawanBantu diluncurkan Oktober 2024 dengan satu prinsip: platform ini gratis,
            dan akan selalu gratis. Kami hanya ambil 5% dari dana yang berhasil terkumpul.
            Kalau kamu berhasil, kami ikut berhasil. Kalau fundraisingmu nihil, kami tidak ambil
            sepeser pun.
          </p>
          <p>
            Dalam kuartal pertama 2026, NGO yang aktif di platform kami mengumpulkan
            lebih dari Rp829 miliar. Itu bukan angka KawanBantu. Itu angka dampak
            yang diciptakan oleh organisasi-organisasi yang percaya bahwa teknologi
            seharusnya mempermudah, bukan mempersulit.
          </p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ---- MISI & NILAI ---- -->
<section class="mission-section">
  <!-- REPLACE: Background — photo of beneficiaries being helped by NGO, emotional but hopeful -->
  <div class="mission-bg"></div>
  <div class="mission-overlay"></div>
  <div class="container mission-content">
    <div class="mission-center">
      <span class="section-eyebrow" style="color: rgba(255,255,255,0.5)">Misi kami</span>
      <h2 class="section-title light" style="font-size: clamp(32px, 4vw, 52px); max-width: 700px; margin: 0 auto 20px;">
        Semua Bisa Berdampak.
      </h2>
      <p style="font-size: 18px; color: rgba(255,255,255,0.75); max-width: 560px; margin: 0 auto; line-height: 1.75; text-align: center;">
        Kami membangun infrastruktur fundraising terbaik Indonesia agar setiap orang
        yang ingin membuat perubahan bisa fokus pada dampaknya, bukan pada teknologinya.
      </p>
    </div>
  </div>
</section>

<!-- ---- NILAI-NILAI ---- -->
<section class="values-section">
  <div class="container">
    <div class="values-header">
      <span class="section-eyebrow">Yang kami pegang</span>
      <h2 class="section-title">Prinsip yang tidak kami kompromikan.</h2>
    </div>
    <div class="values-grid">
      {#each values as val}
        <div class="value-card">
          <div class="value-icon">{val.icon}</div>
          <h3 class="value-title">{val.title}</h3>
          <p class="value-desc">{val.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ---- PERJALANAN / TIMELINE ---- -->
<section class="timeline-section">
  <div class="container">
    <div class="timeline-header">
      <span class="section-eyebrow">Perjalanan</span>
      <h2 class="section-title">Dari ide ke infrastruktur.</h2>
    </div>
    <div class="timeline">
      {#each milestones as m, i}
        <div class="timeline-item" class:right={i % 2 === 1}>
          <div class="timeline-dot"></div>
          <div class="timeline-card">
            <span class="timeline-year">{m.year}</span>
            <p class="timeline-event">{m.event}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ---- TIM ---- -->
<section id="tim" class="team-section">
  <div class="container">
    <div class="team-header">
      <span class="section-eyebrow">Tim</span>
      <h2 class="section-title">Orang-orang di balik KawanBantu.</h2>
      <p class="section-desc">
        Kami bukan korporasi besar dengan ratusan karyawan. Kami tim kecil yang
        bergerak cepat, percaya pada misi yang sama, dan kerja keras setiap hari
        untuk memastikan platformmu berjalan dengan baik.
      </p>
    </div>

    <div class="team-grid">
      {#each team as member}
        <div class="team-card">
          <!-- REPLACE: Real professional headshot for each team member — warm, approachable, not stiff -->
          <div class="team-photo-wrap">
            <img src={member.photo} alt={member.name} class="team-photo" />
          </div>
          <div class="team-info">
            <h3 class="team-name">{member.name}</h3>
            <span class="team-role">{member.role}</span>
            <p class="team-bio">{member.bio}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ---- CTA ---- -->
<section class="about-cta">
  <div class="container">
    <div class="about-cta-inner">
      <!-- REPLACE: Photo of smiling NGO team using KawanBantu, or a beneficiary with a big smile -->
      <div class="acta-img">
        <img
          src="https://placehold.co/480x380/2A9E99/white?text=REPLACE%3A+NGO+yang+Berdampak"
          alt="NGO berdampak bersama KawanBantu"
          style="width:100%; border-radius: 20px; object-fit: cover;"
        />
      </div>
      <div class="acta-text">
        <h2 class="section-title">
          Bergabung dan mulai fundraisingmu hari ini.
        </h2>
        <p class="section-desc">
          Gratis. Tanpa ngoding. Tanpa biaya awal. Platform siap dalam 15 menit.
          Kalau kamu punya misi, kami punya infrastrukturnya.
        </p>
        <div class="acta-buttons">
          <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-lg">
            Konsultasi Gratis &rarr;
          </a>
          <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-secondary btn-lg">
            Cek Kesiapanmu
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  /* ---- ABOUT HERO ---- */
  .about-hero {
    background: linear-gradient(135deg, #3d1f6e 0%, #6b3f94 45%, #2B2033 100%);
    padding: 96px 0 80px;
  }

  .about-hero-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 72px;
    align-items: center;
  }

  .about-hero-text {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .about-hero-text .section-eyebrow {
    color: rgba(255,255,255,0.5);
  }

  /* ---- STORY ---- */
  .story-section {
    padding: 96px 0;
    background: white;
  }

  .story-inner {
    display: grid;
    grid-template-columns: 200px 1fr;
    gap: 80px;
  }

  .story-label {
    padding-top: 8px;
  }

  .story-paragraphs {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .story-paragraphs p {
    font-size: 17px;
    line-height: 1.8;
    color: #5c5c5c;
  }

  .story-paragraphs p:first-child {
    font-size: 19px;
    color: #2B2033;
    font-weight: 500;
  }

  .story-content h2 {
    margin-bottom: 32px;
  }

  /* ---- MISSION ---- */
  .mission-section {
    position: relative;
    padding: 120px 0;
    background: #2B2033;
    /* REPLACE: background-image: url('/images/mission-bg.jpg') */
    overflow: hidden;
  }

  .mission-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(43,32,51,0.9), rgba(42,158,153,0.3));
    z-index: 1;
  }

  .mission-content {
    position: relative;
    z-index: 2;
  }

  .mission-center {
    text-align: center;
  }

  /* ---- VALUES ---- */
  .values-section {
    padding: 96px 0;
    background: #f5f5f5;
  }

  .values-header {
    text-align: center;
    margin-bottom: 48px;
  }

  .values-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
  }

  .value-card {
    background: white;
    border-radius: 20px;
    padding: 32px 28px;
    border: 1px solid #e8e8e8;
    display: flex;
    flex-direction: column;
    gap: 12px;
    transition: box-shadow 0.2s, transform 0.2s;
  }

  .value-card:hover {
    box-shadow: 0 8px 24px rgba(43,32,51,0.12);
    transform: translateY(-2px);
  }

  .value-icon {
    font-size: 36px;
  }

  .value-title {
    font-size: 17px;
    font-weight: 700;
    color: #2B2033;
  }

  .value-desc {
    font-size: 14px;
    line-height: 1.75;
    color: #5c5c5c;
  }

  /* ---- TIMELINE ---- */
  .timeline-section {
    padding: 96px 0;
    background: white;
  }

  .timeline-header {
    text-align: center;
    margin-bottom: 56px;
  }

  .timeline {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 0;
    max-width: 760px;
    margin: 0 auto;
  }

  .timeline::before {
    content: '';
    position: absolute;
    left: 50%;
    top: 0;
    bottom: 0;
    width: 2px;
    background: #e8e8e8;
    transform: translateX(-50%);
  }

  .timeline-item {
    display: flex;
    justify-content: flex-end;
    padding-right: calc(50% + 32px);
    padding-bottom: 40px;
    position: relative;
  }

  .timeline-item.right {
    justify-content: flex-start;
    padding-right: 0;
    padding-left: calc(50% + 32px);
  }

  .timeline-dot {
    position: absolute;
    left: 50%;
    top: 20px;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    background: #2A9E99;
    border: 3px solid white;
    box-shadow: 0 0 0 2px #2A9E99;
    transform: translateX(-50%);
    z-index: 1;
  }

  .timeline-card {
    background: #f5f5f5;
    border-radius: 16px;
    padding: 20px 24px;
    max-width: 300px;
  }

  .timeline-year {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #2A9E99;
    display: block;
    margin-bottom: 8px;
  }

  .timeline-event {
    font-size: 14px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  /* ---- TEAM ---- */
  .team-section {
    padding: 96px 0;
    background: #f5f5f5;
  }

  .team-header {
    text-align: center;
    margin-bottom: 56px;
  }

  .team-header .section-desc {
    margin: 0 auto;
  }

  .team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }

  .team-card {
    background: white;
    border-radius: 20px;
    overflow: hidden;
    border: 1px solid #e8e8e8;
    transition: box-shadow 0.2s, transform 0.2s;
  }

  .team-card:hover {
    box-shadow: 0 8px 24px rgba(43,32,51,0.12);
    transform: translateY(-3px);
  }

  .team-photo-wrap {
    overflow: hidden;
    height: 240px;
  }

  .team-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top;
  }

  .team-info {
    padding: 24px;
  }

  .team-name {
    font-size: 18px;
    font-weight: 700;
    color: #2B2033;
    margin-bottom: 4px;
  }

  .team-role {
    font-size: 12px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #2A9E99;
    display: block;
    margin-bottom: 12px;
  }

  .team-bio {
    font-size: 13px;
    line-height: 1.7;
    color: #5c5c5c;
  }

  /* ---- ABOUT CTA ---- */
  .about-cta {
    padding: 96px 0;
    background: white;
  }

  .about-cta-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .acta-text {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .acta-buttons {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
  }

  /* ---- RESPONSIVE ---- */
  @media (max-width: 1024px) {
    .values-grid { grid-template-columns: repeat(2, 1fr); }
    .team-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 768px) {
    .about-hero-inner { grid-template-columns: 1fr; }
    .about-hero-img { display: none; }
    .story-inner { grid-template-columns: 1fr; gap: 32px; }
    .story-label { display: none; }
    .values-grid { grid-template-columns: 1fr; }
    .team-grid { grid-template-columns: 1fr; }
    .about-cta-inner { grid-template-columns: 1fr; gap: 40px; }
    .acta-img { order: -1; }
    .timeline-item,
    .timeline-item.right {
      padding: 0 0 32px 32px;
      justify-content: flex-start;
    }
    .timeline::before { left: 7px; }
    .timeline-dot { left: 7px; }
  }
</style>
