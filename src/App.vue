<script setup>
const navItems = [
  { label: '菜单', href: '#menu' },
  { label: '主厨', href: '#story' },
  { label: '订座', href: '#reserve' },
  { label: '到店', href: '#visit' },
]

const stats = [
  { value: '4.8', label: '本月顾客评分' },
  { value: '36', label: '个晚餐座位' },
  { value: '90%', label: '菜单随季节更新' },
]

const menuItems = [
  {
    title: '藤椒南瓜手工面',
    price: '¥30',
    image: '/assets/dish-pasta.png',
    alt: '藤椒南瓜手工面',
    description: '手擀宽面、烤南瓜泥、藤椒油与松仁，香气轻盈但收口扎实。',
  },
  {
    title: '柚香烤鱼',
    price: '¥118',
    image: '/assets/dish-fish.png',
    alt: '柚香烤鱼',
    description: '低温腌渍后炭火快烤，搭配青柠、香菜籽和自制柚子酱。',
  },
  {
    title: '桂花焦糖布丁',
    price: '¥42',
    image: '/assets/dish-dessert.png',
    alt: '桂花焦糖布丁',
    description: '绵密蛋奶、微苦焦糖和清甜桂花，是晚餐之后的柔软收尾。',
  },
]

const timeOptions = ['18:00', '18:30', '19:00', '19:30', '20:00']
const guestOptions = ['2 位', '3 位', '4 位', '5 位', '6 位']
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#top" aria-label="禾间小馆首页">
      <span class="brand-mark">禾</span>
      <span>禾间小馆</span>
    </a>
    <nav class="nav" aria-label="主导航">
      <a v-for="item in navItems" :key="item.href" :href="item.href">
        {{ item.label }}
      </a>
    </nav>
    <a class="header-action" href="#reserve">预订餐位</a>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <img
        class="hero-image"
        src="/assets/restaurant-hero.png"
        alt="温暖灯光下的餐桌与招牌料理"
      >
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <p class="eyebrow">当季食材 · 手作料理 · 晚间小酌</p>
        <h1 id="hero-title">把一顿饭，做成今天最舒服的时刻。</h1>
        <p class="hero-copy">
          禾间小馆供应现代中式小馆料理，以本地蔬果、慢炖汤底和炭火香气组成一张轻松但讲究的餐桌。
        </p>
        <div class="hero-actions" aria-label="首页主要操作">
          <a class="button primary" href="#reserve">立即订座</a>
          <a class="button secondary" href="#menu">查看菜单</a>
        </div>
      </div>
      <aside class="hero-note" aria-label="今日推荐">
        <span>今日推荐</span>
        <strong>柚香烤鱼配青柠草本酱</strong>
        <p>18:00 后供应，每日限量 32 份</p>
      </aside>
    </section>

    <section class="intro-band" aria-label="餐馆亮点">
      <div v-for="stat in stats" :key="stat.label">
        <strong>{{ stat.value }}</strong>
        <span>{{ stat.label }}</span>
      </div>
    </section>

    <section class="section menu-section" id="menu" aria-labelledby="menu-title">
      <div class="section-heading">
        <p class="eyebrow">招牌菜单</p>
        <h2 id="menu-title">从一口鲜香开始</h2>
        <p>小份分享、主菜和甜点都适合搭配自然酒或无酒精特调。</p>
      </div>
      <div class="menu-grid">
        <article v-for="item in menuItems" :key="item.title" class="menu-card">
          <img :src="item.image" :alt="item.alt">
          <div>
            <div class="card-topline">
              <h3>{{ item.title }}</h3>
              <span>{{ item.price }}</span>
            </div>
            <p>{{ item.description }}</p>
          </div>
        </article>
      </div>
    </section>

    <section class="story-band" id="story" aria-labelledby="story-title">
      <div class="story-copy">
        <p class="eyebrow">主厨餐桌</p>
        <h2 id="story-title">少一点表演，多一点认真。</h2>
        <p>
          我们把菜单控制在刚好的长度：每天清晨确认菜场货源，下午完成汤底、酱汁和面点准备，晚餐时段专注把火候和节奏稳住。
        </p>
      </div>
      <div class="quote-panel">
        <p>“好吃不该让人紧张。它应该是香气先到，话题慢慢打开。”</p>
        <span>主厨 林禾</span>
      </div>
    </section>

    <section class="section reserve-section" id="reserve" aria-labelledby="reserve-title">
      <div class="section-heading compact">
        <p class="eyebrow">订座</p>
        <h2 id="reserve-title">今晚留一个好位置</h2>
        <p>提交后我们会在 15 分钟内电话确认。6 人以上建议提前一天预订。</p>
      </div>
      <form class="reservation-form">
        <label>
          姓名
          <input type="text" name="name" placeholder="你的姓名">
        </label>
        <label>
          手机
          <input type="tel" name="phone" placeholder="用于确认订座">
        </label>
        <label>
          日期
          <input type="date" name="date">
        </label>
        <label>
          时间
          <select name="time">
            <option v-for="time in timeOptions" :key="time">{{ time }}</option>
          </select>
        </label>
        <label>
          人数
          <select name="guests">
            <option v-for="guest in guestOptions" :key="guest">{{ guest }}</option>
          </select>
        </label>
        <button class="button primary form-button" type="button">提交预订</button>
      </form>
    </section>

    <section class="visit-band" id="visit" aria-labelledby="visit-title">
      <div>
        <p class="eyebrow">到店信息</p>
        <h2 id="visit-title">上海市静安区梧桐路 28 号</h2>
        <p>周二至周日 11:30-14:00，17:30-22:00。周一店休。</p>
      </div>
      <a class="button secondary dark" href="tel:02188881234">021-8888-1234</a>
    </section>
  </main>

  <footer class="footer">
    <span>© 2026 禾间小馆</span>
    <span>午餐 · 晚餐 · 私人小聚</span>
  </footer>
</template>
