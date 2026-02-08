<script lang="ts">
  import { page } from '$app/stores';
  import { browser } from '$app/environment';
  import { goto } from '$app/navigation';
  
  let currentPath = $page.url.pathname;
  
  $: currentPath = $page.url.pathname;
</script>

<div class="dashboard-layout">
  <!-- Top Logo Bar -->
  <header class="top-bar">
    <div class="logo-section">
      <img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTIwIiBoZWlnaHQ9IjQwIiB2aWV3Qm94PSIwIDAgMTIwIDQwIiBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPgogIDxyZWN0IHdpZHRoPSIxMjAiIGhlaWdodD0iNDAiIHJ4PSIyMCIgZmlsbD0iI0ZGQjUwMCIvPgogIDxwYXRoIGQ9Ik0xMCAyNSBDMTAgMjUgMTUgMjAgMjAgMTVIMzBDMzUgMjAgNDAgMjUgNDAgMjVaIiBmaWxsPSJ3aGl0ZSIvPgogIDx0ZXh0IHg9IjUwIiB5PSIyOCIgZm9udC1mYW1pbHk9IkFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjIwIiBmb250LXdlaWdodD0iNzAwIiBmaWxsPSJ3aGl0ZSI+U1RPU0sgUHJvPC90ZXh0PgogIDx0ZXh0IHg9IjEwMCIgeT0iMjgiIGZvbnQtZmFtaWx5PSJBcmlhbCwgc2Fucy1zZXJpZiIgZm9udC1zaXplPSIxNCIgZmlsbD0id2hpdGUiPlYxLjA8L3RleHQ+Cjwvc3ZnPgo=" alt="Stock Pro Logo" />
    </div>
  </header>

  <div class="main-content">
    <!-- Left Sidebar -->
    <nav class="sidebar">
      <div class="menu-item" class:active={$page.url.pathname === '/dashboard'}>
        <a href="/dashboard">📊 Dashboard</a>
      </div>
      <div class="menu-item" class:active={$page.url.pathname === '/dashboard/add-stock'}>
        <a href="/dashboard/add-stock">➕ Add Stock</a>
      </div>
      <div class="menu-item" class:active={$page.url.pathname === '/dashboard/warehouse'}>
        <a href="/dashboard/warehouse">🏭 Update Warehouse</a>
      </div>
      <div class="menu-item" class:active={$page.url.pathname === '/dashboard/returns'}>
        <a href="/dashboard/returns">📦 Return Stock</a>
      </div>
      <div class="menu-item logout">
        <a href="/login?logout=true">🚪 Logout</a>
      </div>
    </nav>

    <!-- Main Page Content -->
    <main class="page-content">
      <slot />
    </main>
  </div>

  <!-- Bottom Chat -->
  <div class="chat-bar">
    <div class="chat-placeholder">
      <span>💬 Chat Support</span>
      <span class="status">Online</span>
    </div>
  </div>
</div>

<style>
  .dashboard-layout {
    min-height: 100vh;
    background: linear-gradient(135deg, #0f0f23 0%, #2a2a4a 50%, #1a1a3e 100%);
    color: white;
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  }

  .top-bar {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(20px);
    padding: 1rem 2rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  .logo-section img {
    height: 40px;
  }

  .main-content {
    display: flex;
    height: calc(100vh - 80px);
  }

  .sidebar {
    width: 280px;
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(20px);
    border-right: 1px solid rgba(255, 255, 255, 0.1);
    padding: 2rem 0;
  }

  .menu-item {
    padding: 1rem 2rem;
    cursor: pointer;
    transition: all 0.3s ease;
    border-left: 4px solid transparent;
  }

  .menu-item:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  .menu-item.active {
    background: rgba(99, 102, 241, 0.2);
    border-left-color: #667eea;
  }

  .menu-item a {
    color: white;
    text-decoration: none;
    font-weight: 500;
    font-size: 1.1rem;
  }

  .logout {
    margin-top: auto;
    padding-top: 2rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    position: absolute;
    bottom: 2rem;
    width: 100%;
  }

  .page-content {
    flex: 1;
    padding: 2rem;
    overflow-y: auto;
  }

  .chat-bar {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(20px);
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    padding: 1rem 2rem;
  }

  .chat-placeholder {
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
  }

  .status {
    background: #10b981;
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 500;
  }

  @media (max-width: 768px) {
    .sidebar {
      transform: translateX(-100%);
      position: fixed;
      height: 100vh;
      z-index: 100;
    }
    
    .chat-placeholder {
      flex-direction: column;
      gap: 0.5rem;
    }
  }
</style>
