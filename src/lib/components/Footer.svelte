<script lang="ts">
  const currentYear = new Date().getFullYear();
</script>

<footer class="footer">
  <div class="footer-top">
    <div class="container">
      <div class="footer-grid">
        <!-- Brand col -->
        <div class="footer-brand">
          <a href="/">
            <!-- REPLACE: swap with actual logo file if hosting locally -->
            <img src="https://i.imgur.com/yDFBJHJ.png" alt="KawanBantu" class="footer-logo" />
          </a>
          <p class="footer-tagline">Semua Bisa Berdampak.</p>
          <p class="footer-desc">
            Platform fundraising white-label untuk NGO dan fundraiser profesional Indonesia. Mulai dalam 15 menit, gratis selamanya.
          </p>
          <div class="social-links">
            <a href="https://instagram.com/kawanbantu" target="_blank" rel="noopener" class="social-link">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
                <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
                <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
              </svg>
              @kawanbantu
            </a>
          </div>
        </div>

        <!-- Platform col -->
        <div class="footer-col">
          <h4>Platform</h4>
          <ul>
            <li><a href="/">Cara Kerja Platform</a></li>
            <li><a href="/layanan#bantuads">BantuAds</a></li>
            <li><a href="/layanan#bantuconsulting">BantuConsulting</a></li>
            <li><a href="/layanan#masterclass">Masterclass</a></li>
            <li><a href="/layanan#events">Events</a></li>
          </ul>
        </div>

        <!-- Resources col -->
        <div class="footer-col">
          <h4>Mulai Sekarang</h4>
          <ul>
            <li><a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener">Cek Kesiapan Fundraisingmu</a></li>
            <li><a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener">Konsultasi Gratis</a></li>
            <li><a href="https://clicky.id/kawanbantu/kbtcourse" target="_blank" rel="noopener">Fundraising Masterclass</a></li>
            <li><a href="/pricing">Lihat Harga</a></li>
          </ul>
        </div>

        <!-- Company col -->
        <div class="footer-col">
          <h4>KawanBantu</h4>
          <ul>
            <li><a href="/tentang-kami">Tentang Kami</a></li>
            <li><a href="/tentang-kami#tim">Tim</a></li>
            <li><a href="mailto:hello@kawanbantu.com">hello@kawanbantu.com</a></li>
          </ul>

          <!-- Assessment CTA in footer -->
          <div class="footer-assessment">
            <p>Belum yakin fundraisingmu butuh apa?</p>
            <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-primary" style="margin-top: 12px; display: inline-flex;">
              Cek Kesiapanmu &rarr;
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="footer-bottom">
    <div class="container footer-bottom-inner">
      <p>&copy; {currentYear} KawanBantu. Semua hak dilindungi.</p>
      <p class="footer-note">Platform gratis selamanya. Hanya 5% dari setiap penarikan dana.</p>
    </div>
  </div>
</footer>

<style>
  .footer {
    background: #2B2033;
    color: rgba(255,255,255,0.75);
  }

  .footer-top {
    padding: 72px 0 48px;
  }

  .footer-grid {
    display: grid;
    grid-template-columns: 1.8fr 1fr 1fr 1.4fr;
    gap: 48px;
  }

  .footer-logo {
    height: 32px;
    width: auto;
    filter: brightness(0) invert(1);
    margin-bottom: 16px;
  }

  .footer-tagline {
    font-size: 18px;
    font-weight: 700;
    color: white;
    margin-bottom: 10px;
  }

  .footer-desc {
    font-size: 14px;
    line-height: 1.7;
    margin-bottom: 20px;
  }

  .social-links {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
  }

  .social-link {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: rgba(255,255,255,0.6);
    transition: color 0.2s;
  }

  .social-link:hover {
    color: #2A9E99;
  }

  .footer-col h4 {
    font-size: 13px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: white;
    margin-bottom: 16px;
  }

  .footer-col ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .footer-col ul li a {
    font-size: 14px;
    color: rgba(255,255,255,0.6);
    transition: color 0.2s;
  }

  .footer-col ul li a:hover {
    color: #2A9E99;
  }

  .footer-assessment {
    margin-top: 28px;
    padding: 20px;
    background: rgba(42, 158, 153, 0.12);
    border: 1px solid rgba(42, 158, 153, 0.25);
    border-radius: 12px;
  }

  .footer-assessment p {
    font-size: 13px;
    color: rgba(255,255,255,0.7);
    line-height: 1.5;
  }

  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.08);
    padding: 20px 0;
  }

  .footer-bottom-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    flex-wrap: wrap;
  }

  .footer-bottom p {
    font-size: 13px;
    color: rgba(255,255,255,0.4);
  }

  .footer-note {
    font-weight: 600;
    color: rgba(42, 158, 153, 0.7) !important;
  }

  @media (max-width: 900px) {
    .footer-grid {
      grid-template-columns: 1fr 1fr;
      gap: 36px;
    }

    .footer-brand {
      grid-column: 1 / -1;
    }
  }

  @media (max-width: 560px) {
    .footer-grid {
      grid-template-columns: 1fr;
    }

    .footer-bottom-inner {
      flex-direction: column;
      text-align: center;
    }
  }
</style>
