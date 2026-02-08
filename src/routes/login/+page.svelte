<script lang="ts">
  let email = '';
  let password = '';
  let error = '';
  let loading = false;

  // Simple auth check (email: admin@stock.com, password: admin123)
  function handleLogin() {
    loading = true;
    error = '';

    if (email === 'admin@stock.com' && password === 'admin123') {
      // Save login state
      localStorage.setItem('loggedIn', 'true');
      window.location.href = '/dashboard/add-stock';
    } else {
      error = '❌ Invalid credentials';
    }
    
    loading = false;
  }
</script>

<div class="login-app">
  <div class="login-card">
    <div class="logo">
      <div class="icon">📦</div>
      <h1>Stock Manager</h1>
    </div>

    <form on:submit|preventDefault={handleLogin} class="login-form">
      <input 
        bind:value={email} 
        type="email" 
        placeholder="Email" 
        class="glass-input"
        required
      />
      <input 
        bind:value={password} 
        type="password" 
        placeholder="Password" 
        class="glass-input"
        required
      />
      
      {#if error}
        <div class="error">{error}</div>
      {/if}

      <button 
        type="submit" 
        class="login-btn"
        disabled={loading || !email || !password}
      >
        {loading ? '🔄 Logging in...' : '🚀 Enter Dashboard'}
      </button>
    </form>

    <div class="credentials">
      <p><strong>Demo:</strong> admin@stock.com / admin123</p>
    </div>
  </div>
</div>

<style>
  .login-app {
    min-height: 100vh;
    background: linear-gradient(135deg, #0f0f23 0%, #2a2a4a 50%, #1a1a3e 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    position: relative;
    overflow: hidden;
  }

  .login-app::before {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: 
      radial-gradient(circle at 20% 80%, rgba(120, 119, 198, 0.4) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(255, 119, 198, 0.4) 0%, transparent 50%);
    animation: float 15s ease-in-out infinite;
    z-index: -1;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-20px) rotate(180deg); }
  }

  .login-card {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 24px;
    padding: 3rem;
    max-width: 400px;
    width: 100%;
    box-shadow: 0 25px 45px rgba(0,0,0,0.3);
    text-align: center;
  }

  .logo {
    margin-bottom: 2rem;
  }

  .icon {
    font-size: 4rem;
    margin-bottom: 1rem;
  }

  .login-card h1 {
    color: white;
    font-size: 1.8rem;
    font-weight: 700;
    background: linear-gradient(45deg, #fff, #e0e7ff);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .login-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .glass-input {
    height: 56px;
    padding: 0 1.5rem;
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 16px;
    color: white;
    font-size: 1rem;
    backdrop-filter: blur(20px);
    transition: all 0.3s ease;
  }

  .glass-input::placeholder {
    color: rgba(255, 255, 255, 0.5);
  }

  .glass-input:focus {
    outline: none;
    border-color: rgba(99, 102, 241, 0.5);
    box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.2);
    background: rgba(255, 255, 255, 0.15);
  }

  .error {
    color: #f87171;
    background: rgba(248, 113, 113, 0.2);
    padding: 1rem;
    border-radius: 12px;
    border: 1px solid rgba(248, 113, 113, 0.3);
    backdrop-filter: blur(10px);
  }

  .login-btn {
    height: 56px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 16px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .login-btn:hover:not(:disabled) {
    transform: translateY(-3px);
    box-shadow: 0 20px 40px rgba(102, 126, 234, 0.4);
  }

  .login-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
    transform: none;
  }

  .credentials {
    margin-top: 1.5rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
  }

  .credentials p {
    color: rgba(255, 255, 255, 0.6);
    font-size: 0.9rem;
  }

  @media (max-width: 480px) {
    .login-card {
      padding: 2rem;
      margin: 1rem;
    }
  }
</style>
