<script lang="ts">
  interface Stock {
    id: string;
    name: string;
    quantity: number;
    price: number;
  }

  import { browser } from '$app/environment';
   import { goto } from '$app/navigation';

    
    if (browser && !localStorage.getItem('loggedIn')) {
    window.location.href = '/login';
     goto('/login'); 
  }
  let name = '';
  let quantity = '';
  let price = '';
  let stocks: Stock[] = [];

  if (browser) {
    stocks = JSON.parse(localStorage.getItem('stocks') || '[]');
  }

  $: totalValue = stocks.reduce((sum, stock) => sum + (stock.quantity * stock.price), 0);

  function addStock() {
    if (!name.trim() || quantity <= 0 || price <= 0) return;
    
    const newStock: Stock = {
      id: Date.now().toString(),
      name: name.trim(),
      quantity: Number(quantity),
      price: Number(price)
    };
    
    stocks = [newStock, ...stocks];
    localStorage.setItem('stocks', JSON.stringify(stocks));
    
    name = '';
    quantity = '';
    price = '';
  }

  function logout() {
  localStorage.removeItem('loggedIn');
  window.location.href = '/login';
}

  function deleteStock(id: string) {
    stocks = stocks.filter(stock => stock.id !== id);
    localStorage.setItem('stocks', JSON.stringify(stocks));
  }
</script>

<div class="glass-app">
  <!-- Animated Background -->
  <div class="bg-animation"></div>
  
  <!-- Header -->
  <header class="glass-header">
    <div class="logout-section">
  <button onclick={logout} class="glass-btn secondary">🚪 Logout</button>
</div>

    <div class="header-content">
      <h1>📦 Stock Dashboard</h1>
      <p>Premium inventory management</p>
    </div>
  </header>

  <!-- Add Form -->
  <section class="glass-card form-card">
    <h2>➕ Add New Item</h2>
    <div class="input-grid">
      <input bind:value={name} placeholder="Product Name" class="glass-input" />
      <input bind:value={quantity} type="number" placeholder="Qty" min="0" class="glass-input" />
      <input bind:value={price} type="number" step="0.01" placeholder="₹0.00" min="0" class="glass-input" />
      <button onclick={addStock} class="glass-btn primary" disabled={!name.trim() || quantity <= 0 || price <= 0}>
        Add Stock
      </button>
    </div>
  </section>

  <!-- Stats -->
  <section class="stats-grid">
    <div class="glass-card stat-card">
      <h3>Total Items</h3>
      <span class="stat-value">{stocks.length}</span>
    </div>
    <div class="glass-card stat-card">
      <h3>Inventory Value</h3>
      <span class="stat-value">₹{totalValue.toLocaleString()}</span>
    </div>
  </section>

  <!-- Table -->
  <section class="glass-card table-card">
    <h2>📊 Current Inventory ({stocks.length} items)</h2>
    {#if stocks.length > 0}
      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>Product</th>
              <th>Qty</th>
              <th>Price</th>
              <th>Value</th>
              <th></th>
            </tr>
          </thead>
          <tbody>
            {#each stocks as stock}
              <tr>
                <td>{stock.name}</td>
                <td>{stock.quantity}</td>
                <td>₹{stock.price.toFixed(2)}</td>
                <td class="value">₹{(stock.quantity * stock.price).toLocaleString()}</td>
                <td><button onclick={() => deleteStock(stock.id)} class="glass-btn danger">🗑️</button></td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {:else}
      <div class="empty-state">
        <div class="empty-icon">📦</div>
        <p>No items yet. Add your first stock!</p>
      </div>
    {/if}
  </section>
</div>

<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  :root {
    --glass-bg: rgba(255, 255, 255, 0.1);
    --glass-border: rgba(255, 255, 255, 0.2);
    --glass-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
    --glass-blur: blur(10px);
  }

  .glass-app {
    min-height: 100vh;
    background: linear-gradient(135deg, #0f0f23 0%, #2a2a4a 50%, #1a1a3e 100%);
    position: relative;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    overflow-x: hidden;
  }

  .bg-animation {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: 
      radial-gradient(circle at 20% 80%, rgba(120, 119, 198, 0.3) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(255, 119, 198, 0.3) 0%, transparent 50%),
      radial-gradient(circle at 40% 40%, rgba(120, 219, 255, 0.3) 0%, transparent 50%);
    animation: float 20s ease-in-out infinite;
    z-index: -1;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0px) rotate(0deg); }
    33% { transform: translateY(-20px) rotate(120deg); }
    66% { transform: translateY(-10px) rotate(240deg); }
  }

  .glass-header {
    background: var(--glass-bg);
    backdrop-filter: var(--glass-blur);
    border: 1px solid var(--glass-border);
    border-radius: 24px;
    margin: 2rem auto;
    padding: 2rem;
    max-width: 800px;
    box-shadow: var(--glass-shadow);
    text-align: center;
  }

  .header-content h1 {
    font-size: clamp(2rem, 5vw, 3rem);
    background: linear-gradient(45deg, #fff, #e0e7ff);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: 0.5rem;
  }

  .header-content p {
    color: rgba(255, 255, 255, 0.8);
    font-size: 1.2rem;
  }

  .glass-card {
    background: var(--glass-bg);
    backdrop-filter: var(--glass-blur);
    border: 1px solid var(--glass-border);
    border-radius: 20px;
    margin: 1.5rem auto;
    padding: 2rem;
    max-width: 1000px;
    box-shadow: var(--glass-shadow);
    position: relative;
  }

  .glass-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
  }

  .glass-card h2, .glass-card h3 {
    color: white;
    margin-bottom: 1.5rem;
    font-weight: 600;
  }

  .input-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr auto;
    gap: 1rem;
    align-items: end;
  }

  .glass-input {
    height: 56px;
    padding: 0 1.5rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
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
    background: rgba(255, 255, 255, 0.1);
  }

  .glass-btn {
    height: 56px;
    padding: 0 2rem;
    border: none;
    border-radius: 16px;
    font-weight: 600;
    font-size: 1rem;
    cursor: pointer;
    backdrop-filter: blur(20px);
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
  }

  .glass-btn.primary {
    background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(79, 70, 229, 0.2));
    color: white;
    border: 1px solid rgba(99, 102, 241, 0.3);
  }

  .glass-btn.primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 20px 40px rgba(99, 102, 241, 0.3);
  }

  .glass-btn.danger {
    background: rgba(239, 68, 68, 0.2);
    color: white;
    border: 1px solid rgba(239, 68, 68, 0.3);
    padding: 0 1rem;
    height: 44px;
    min-width: 44px;
  }

  .glass-btn.danger:hover {
    background: rgba(239, 68, 68, 0.3);
    transform: scale(1.05);
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
    margin: 1.5rem auto;
    max-width: 1000px;
  }

  .stat-value {
    font-size: 2.5rem;
    font-weight: 800;
    background: linear-gradient(45deg, #fff, #e0e7ff);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    display: block;
  }

  .table-wrapper {
    overflow-x: auto;
    border-radius: 16px;
    background: rgba(255, 255, 255, 0.02);
    backdrop-filter: blur(20px);
  }

  table {
    width: 100%;
    border-collapse: collapse;
  }

  th {
    padding: 1.25rem 1rem;
    text-align: left;
    color: rgba(255, 255, 255, 0.8);
    font-weight: 500;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  td {
    padding: 1.25rem 1rem;
    color: white;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  tr:hover {
    background: rgba(255, 255, 255, 0.05);
  }

  .value {
    color: #10b981 !important;
    font-weight: 700;
    font-size: 1.1rem;
  }

  .empty-state {
    text-align: center;
    padding: 4rem 2rem;
    color: rgba(255, 255, 255, 0.6);
  }

  .empty-icon {
    font-size: 4rem;
    margin-bottom: 1rem;
    opacity: 0.8;
  }

  @media (max-width: 768px) {
    .input-grid {
      grid-template-columns: 1fr;
    }
    .glass-app {
      padding: 1rem;
    }
  }
</style>
