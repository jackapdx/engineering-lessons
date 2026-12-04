<script lang="ts">
  let { children } = $props();

  // Dark is the default. Syncs with the anti-FOUC inline script in app/index.html.
  type Theme = 'light' | 'dark';

  function getCurrentTheme(): Theme {
    if (typeof document === 'undefined') return 'dark';
    return document.documentElement.dataset.theme === 'light' ? 'light' : 'dark';
  }

  let theme = $state<Theme>(getCurrentTheme());

  function toggleTheme() {
    const next: Theme = theme === 'dark' ? 'light' : 'dark';
    theme = next;
    localStorage.setItem('theme', next);
    if (next === 'light') document.documentElement.dataset.theme = 'light';
    else delete document.documentElement.dataset.theme;
  }
</script>

<div class="shell">
  <header class="nav">
    <div class="wrap">
      <a class="nav__logo" href="../"><span class="mark" aria-hidden="true"></span>Engineering Lessons</a>
      <nav class="nav__links" aria-label="เมนูหลัก">
        <a class="nav__link nav__link--hide" href="../">หน้าแรก</a>
        <a class="nav__link" href="#overview">บทเรียน</a>
        <a class="nav__link nav__link--hide" href="https://github.com/jackapdx/engineering-lessons" target="_blank" rel="noopener noreferrer">GitHub</a>
        <button
          class="icon-btn"
          onclick={toggleTheme}
          aria-label={theme === 'dark' ? 'เปลี่ยนเป็นโหมดสว่าง' : 'เปลี่ยนเป็นโหมดมืด'}
        >
          {#if theme === 'dark'}
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="12" cy="12" r="4.5" /><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4" />
            </svg>
          {:else}
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M21 12.8A9 9 0 1 1 11.2 3 7 7 0 0 0 21 12.8z" />
            </svg>
          {/if}
        </button>
      </nav>
    </div>
  </header>

  <main class="main" id="main">
    {@render children()}
  </main>

  <footer class="footer">
    <div class="wrap">
      <span>เรียนฟรี ไม่ใช้เชิงพาณิชย์ · <a href="https://github.com/jackapdx/engineering-lessons/blob/main/LICENSE-CONTENT" target="_blank" rel="noopener noreferrer">CC BY-NC 4.0</a></span>
      <a href="https://apdx.dev" target="_blank" rel="noopener noreferrer">apdx.dev</a>
    </div>
  </footer>
</div>
