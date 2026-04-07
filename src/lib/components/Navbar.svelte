<script lang="ts">
  import { page } from '$app/stores';
  let menuOpen = false;

  function toggleMenu() {
    menuOpen = !menuOpen;
  }

  function closeMenu() {
    menuOpen = false;
  }

  const navLinks = [
    { href: '/', label: 'Beranda' },
    { href: '/layanan', label: 'Layanan' },
    { href: '/pricing', label: 'Harga' },
    { href: '/tentang-kami', label: 'Tentang Kami' },
  ];
</script>

<nav class="navbar" class:scrolled={true}>
  <div class="nav-inner container">
    <!-- Logo -->
    <a href="/" class="logo" on:click={closeMenu}>
      <!-- REPLACE: swap src with colored logo file e.g. /static/logo-color.png -->
      <!-- Current Imgur link is the white version — wrapped in dark pill for visibility -->
      <div class="logo-pill">
        <img src="https://i.imgur.com/yDFBJHJ.png" alt="KawanBantu" class="logo-img" />
      </div>
    </a>

    <!-- Desktop Nav -->
    <ul class="nav-links">
      {#each navLinks as link}
        <li>
          <a
            href={link.href}
            class="nav-link"
            class:active={$page.url.pathname === link.href}
          >
            {link.label}
          </a>
        </li>
      {/each}
    </ul>

    <!-- CTA -->
    <div class="nav-cta">
      <a href="https://app.kawanbantu.com" target="_blank" rel="noopener" class="nav-link login-link">
        Masuk
      </a>
      <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-secondary btn-sm">
        Cek Kesiapanmu
      </a>
      <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary btn-sm">
        Konsultasi Gratis
      </a>
    </div>

    <!-- Mobile hamburger -->
    <button class="hamburger" on:click={toggleMenu} aria-label="Toggle menu">
      <span class:open={menuOpen}></span>
      <span class:open={menuOpen}></span>
      <span class:open={menuOpen}></span>
    </button>
  </div>

  <!-- Mobile Menu -->
  {#if menuOpen}
    <div class="mobile-menu">
      <ul>
        {#each navLinks as link}
          <li>
            <a
              href={link.href}
              class="mobile-link"
              class:active={$page.url.pathname === link.href}
              on:click={closeMenu}
            >
              {link.label}
            </a>
          </li>
        {/each}
      </ul>
      <div class="mobile-ctas">
        <a href="https://app.kawanbantu.com" target="_blank" rel="noopener" class="btn btn-secondary" on:click={closeMenu}>
          Masuk ke Dashboard
        </a>
        <a href="https://kawanbantu-assessment-ud2w.vercel.app/" target="_blank" rel="noopener" class="btn btn-secondary" on:click={closeMenu}>
          Cek Kesiapanmu
        </a>
        <a href="https://kawanbantu.fillout.com/demo" target="_blank" rel="noopener" class="btn btn-primary" on:click={closeMenu}>
          Konsultasi Gratis
        </a>
      </div>
    </div>
  {/if}
</nav>

<style>
  .navbar {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(43, 32, 51, 0.08);
  }

  .nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 72px;
    gap: 32px;
  }

  .logo {
    flex-shrink: 0;
  }

  /* Logo pill: dark background so the white logo is always visible on any page bg */
  .logo-pill {
    background: #2B2033;
    border-radius: 10px;
    padding: 6px 14px;
    display: flex;
    align-items: center;
    /* REMOVE this entire .logo-pill wrapper once you have the colored logo file */
  }

  .logo-img {
    height: 28px;
    width: auto;
    object-fit: contain;
  }

  .login-link {
    font-weight: 600;
    color: #5c5c5c;
  }

  .nav-links {
    display: flex;
    list-style: none;
    gap: 4px;
    flex: 1;
    justify-content: center;
  }

  .nav-link {
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 500;
    color: #5c5c5c;
    transition: color 0.2s, background 0.2s;
  }

  .nav-link:hover,
  .nav-link.active {
    color: #2A9E99;
    background: #e8f6f6;
  }

  .nav-cta {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-shrink: 0;
  }

  .btn-sm {
    padding: 10px 20px;
    font-size: 14px;
    border-radius: 10px;
  }

  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 4px;
  }

  .hamburger span {
    display: block;
    width: 24px;
    height: 2px;
    background: #2B2033;
    border-radius: 2px;
    transition: all 0.3s ease;
  }

  .mobile-menu {
    background: white;
    border-top: 1px solid #e8e8e8;
    padding: 24px;
  }

  .mobile-menu ul {
    list-style: none;
    margin-bottom: 24px;
  }

  .mobile-link {
    display: block;
    padding: 14px 0;
    font-size: 16px;
    font-weight: 600;
    color: #2B2033;
    border-bottom: 1px solid #f5f5f5;
  }

  .mobile-link.active {
    color: #2A9E99;
  }

  .mobile-ctas {
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 8px;
  }

  .mobile-ctas .btn {
    text-align: center;
    justify-content: center;
  }

  @media (max-width: 900px) {
    .nav-links,
    .nav-cta {
      display: none;
    }

    .hamburger {
      display: flex;
    }
  }
</style>
