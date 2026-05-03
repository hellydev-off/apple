<script setup>
</script>

<template>
  <footer class="footer">
    <div class="footer-grid">
      <!-- Column 1: Logo + copyright -->
      <div class="footer-col">
        <svg width="18" height="18" viewBox="0 0 18 18" fill="rgba(255,255,255,0.4)" xmlns="http://www.w3.org/2000/svg">
          <path d="M12.63 9.12c.02-1.97 1.62-2.93 1.69-2.97-0.92-1.35-2.35-1.53-2.86-1.55-1.22-.12-2.38.72-3 .72-.62 0-1.57-.7-2.58-.68-1.33.02-2.56.78-3.24 1.97-1.38 2.39-.35 5.93 1 7.87.66.96 1.45 2.03 2.48 1.99 1-.04 1.38-.64 2.59-.64 1.21 0 1.55.64 2.6.62 1.07-.02 1.75-0.97 2.4-1.94.76-1.11 1.07-2.18 1.09-2.24-.02-.01-2.09-.8-2.11-3.15zM10.69 3.37c.55-.67.92-1.59.82-2.52-.79.03-1.75.53-2.32 1.19-.51.58-.95 1.52-.83 2.42.88.07 1.77-.45 2.33-1.09z"/>
        </svg>
        <p class="copyright">© 2025 Apple Inc.</p>
      </div>

      <!-- Column 2 -->
      <div class="footer-col">
        <ul class="footer-links">
          <li><a href="#">iPhone</a></li>
          <li><a href="#">Mac</a></li>
          <li><a href="#">iPad</a></li>
          <li><a href="#">Watch</a></li>
        </ul>
      </div>

      <!-- Column 3 -->
      <div class="footer-col">
        <ul class="footer-links">
          <li><a href="#">Магазин</a></li>
          <li><a href="#">Поддержка</a></li>
          <li><a href="#">О компании</a></li>
        </ul>
      </div>

      <!-- Column 4: Social icons -->
      <div class="footer-col footer-social">
        <!-- Twitter/X -->
        <a href="#" class="social-icon" aria-label="X">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="rgba(255,255,255,0.4)">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.74l7.73-8.835L1.254 2.25H8.08l4.253 5.622zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
          </svg>
        </a>
        <!-- Instagram -->
        <a href="#" class="social-icon" aria-label="Instagram">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="rgba(255,255,255,0.4)">
            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/>
          </svg>
        </a>
        <!-- YouTube -->
        <a href="#" class="social-icon" aria-label="YouTube">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="rgba(255,255,255,0.4)">
            <path d="M23.495 6.205a3.007 3.007 0 00-2.088-2.088c-1.87-.501-9.396-.501-9.396-.501s-7.507-.01-9.396.501A3.007 3.007 0 00.527 6.205a31.247 31.247 0 00-.522 5.805 31.247 31.247 0 00.522 5.783 3.007 3.007 0 002.088 2.088c1.868.502 9.396.502 9.396.502s7.506 0 9.396-.502a3.007 3.007 0 002.088-2.088 31.247 31.247 0 00.5-5.783 31.247 31.247 0 00-.5-5.805zM9.609 15.601V8.408l6.264 3.602z"/>
          </svg>
        </a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  position: relative;
  z-index: 2;
  padding: 60px 10%;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 40px;
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.copyright {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.4);
  margin: 0;
}

.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-links a {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.4);
  text-decoration: none;
  transition: color 0.2s;
  cursor: none;
}

.footer-links a:hover {
  color: rgba(255, 255, 255, 0.8);
}

.footer-social {
  flex-direction: row;
  flex-wrap: wrap;
  gap: 16px;
}

.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity 0.2s;
  cursor: none;
}

.social-icon:hover {
  opacity: 0.7;
}

.social-icon svg {
  display: block;
  transition: fill 0.2s;
}

.social-icon:hover svg {
  fill: rgba(255, 255, 255, 0.8);
}

@media (max-width: 768px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 480px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
  .footer {
    padding: 40px 5%;
  }
}
</style>
