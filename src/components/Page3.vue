<template>
  <div class="home-page">
    <!-- 导航栏 -->
    <nav id="NavBar">
      <div class="nav-brand">KONO_YALU</div>
      <ul class="nav-links">
        <li><a href="#Home">主页</a></li>
        <li><a href="#Works">作品</a></li>
        <li><a href="#Contacts">联系方式</a></li>
        <li id="another"><router-link to="/">返回主页</router-link></li>
      </ul>
    </nav>

    <!-- Hero 首屏 -->
    <section id="Home">
      <div class="hero-vertical">赠图展示!</div>
      <h1 class="hero-name">赠图展示</h1>
      <p class="hero-sub">感谢各位老师的赠图啊</p>
      <div class="hero-actions">
        <a href="#Works" class="btn-primary">查看作品</a>
      </div>
    </section>

    <!-- 作品集 -->
    <section id="Works">
      <h2 class="section-title">画廊</h2>
      <p class="section-en">GALLERY</p>
      <div class="works-grid">
        <a v-for="work in works" :key="work.title" v-tilt class="work-card" :href="work.link">
          <div class="work-thumb-art">
            <img v-if="work.icon" decoding="async" :src="work.icon" />
          </div>
          <div class="work-info">
            <h3 class="work-title">{{ work.title }}</h3>
            <p class="work-desc">{{ work.desc }}</p>

            <div class="work-tags">
              <span v-for="tag in work.tags" :key="tag" class="work-tag">{{ tag }}</span>
            </div>
          </div>
        </a>
      </div>
    </section>

    <!-- 底部 -->
    <footer>© 2026 食我压路 Written at 2026-08-04</footer>
    <MagicBox targets=".tech-card, .work-card, .contact-card" />
  </div>
</template>

<script lang="ts">

// MagicBox：悬停时自动框住卡片的四角高亮框组件
import MagicBox from './MagicBox.vue'
// 联系方式图标（本地 SVG）
import bilibiliIcon from '../assets/imgs/哔哩哔哩.svg'
import XIcon from '../assets/imgs/x (1).svg'
import PixivIcon from '../assets/imgs/Pixiv.svg'
import QQIcon from '../assets/imgs/qq.svg'
import Work1 from '../assets/imgs/Gifted/黑白.webp'
import Work2 from '../assets/imgs/Gifted/广灵星雪.webp'
import Work3 from '../assets/imgs/Gifted/一只不爱画画的猫.webp'

// 滚动进场动画（滚入视口时淡入 + 右移）
import { initReveal } from '../reveal.ts'
// 图片预加载（进入页面即下载画作，避免滚动显示时卡顿）
import { preloadImages } from '../preload.ts'
export default {
  name: 'HomePage',
  components: {
    MagicBox,
  },
  mounted() {
    // 进入页面立即预加载全部画作（遮罩盖住期间完成下载）
    preloadImages([Work1])
    // 页面挂载后初始化滚动进场动画（路由切换重扫安全）
    this.$nextTick(() => initReveal(this.$el))
  },
  data() {
    return {
      // ---------- 画作作品集（icon 填本地图片路径，link 可指向投稿页） ----------
      works: [
        {
          title: '黑白只想late',
          icon: Work1,
          desc: '感谢黑白老师的赠图',
          link: 'https://space.bilibili.com/1056653184?spm_id_from=333.1387.follow.user_card.click',
          tags: [],
        },
        {
          title: '广灵星雪',
          icon: Work2,
          desc: '感谢广灵星雪老师的赠图',
          link: 'https://space.bilibili.com/2020307202?spm_id_from=333.1387.follow.user_card.click',
          tags: [],
        },
        {
          title: '一只不爱画画的猫',
          icon: Work3,
          desc: '感谢一只不爱画画的猫老师的赠图',
          link: 'https://space.bilibili.com/1716626170',
          tags: [],
        },
      ],
      // ---------- 联系方式（点击卡片跳转外部链接） ----------
      Contacts: [
        {
          title: 'Bilibili',
          icon: bilibiliIcon,
          desc: 'B站主页(我的小号)',
          link: 'https://space.bilibili.com/3546601740044597?spm_id_from=333.1007.0.0',
        },
        {
          title: 'Pixiv',
          icon: PixivIcon,
          desc: '蓝P的主页',
          link: 'https://www.pixiv.net/users/64369758',
        },
        {
          title: 'X',
          icon: XIcon,
          desc: '推特)',
          link: 'https://x.com/KONO_YALU',
        },
        {
          title: 'QQ',
          icon: QQIcon,
          desc: 'QQ群喵',
          link: 'https://qm.qq.com/q/3obp1T4wus',
        },
      ],
    }
  },
}
</script>
