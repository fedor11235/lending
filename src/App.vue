<script setup lang="ts">
type NavItem = {
  label: string
  href: string
}

type CardItem = {
  title: string
  text: string
}

type AudienceItem = CardItem & {
  icon: string
}

type FeatureItem = CardItem & {
  tone: string
  icon?: string
  layout: string
}

type FlowItem = {
  title: string
  text: string
  side: 'left' | 'right'
  image: string
}

type ReasonItem = {
  number: string
  title: string
  text: string
}

type PartnerItem = {
  name: string
  logo: string
}

const navItems: NavItem[] = [
  { label: 'Кому подойдёт', href: '#audience' },
  { label: 'Преимущества', href: '#features' },
  { label: 'Как работает', href: '#flow' },
  { label: 'Почему ADNova', href: '#reasons' },
]

const audienceCards: AudienceItem[] = [
  {
    title: 'Вебмастерам\nи арбитражникам',
    text: 'Монетизация трафика через проверенные финансовые офферы, удобная статистика, стабильные выплаты',
    icon: '/audience-webmasters.svg',
  },
  {
    title: 'Маркетинговым\nагентствам',
    text: 'Управление несколькими источниками трафика, аналитика по заявкам, масштабирование',
    icon: '/audience-agency.svg',
  },
  {
    title: 'Командам и медиабаинг\nстудиям',
    text: 'Разделение доступов, контроль эффективности, централизованная отчётность',
    icon: '/audience-teams.svg',
  },
]

const featureCards: FeatureItem[] = [
  {
    title: 'Доходные финансовые офферы',
    text: 'РКО, банковские продукты и другие востребованные направления с актуальными ставками и прозрачными условиями подключения',
    tone: 'mint',
    layout: 'tall',
  },
  {
    title: 'Прозрачная статистика дохода',
    text: 'Отслеживайте переходы, заявки, подтверждения, доходы и конверсии в реальном времени без сложных отчётов и выгрузок',
    tone: 'dark',
    icon: '/feature-chart.svg',
    layout: 'wide',
  },
  {
    title: 'Глубокая фильтрация для точного анализа',
    text: 'Сегментируйте данные по продуктам, датам и источникам трафика, чтобы видеть реальную эффективность каждого канала',
    tone: 'dark-glow',
    layout: 'tall',
  },
  {
    title: 'Понятные расчёты и выплаты без задержек',
    text: 'Прозрачная система начислений, фиксированные правила расчёта и история выплат в личном кабинете',
    tone: 'mint-wide',
    icon: '/feature-payments.svg',
    layout: 'wide-low',
  },
  {
    title: 'Помощь на старте и в процессе масштабирования',
    text: 'Персональное сопровождение при запуске, консультации по офферам и оперативная поддержка по рабочим вопросам',
    tone: 'dark',
    icon: '/feature-support.svg',
    layout: 'wide-support',
  },
]

const flowItems: FlowItem[] = [
  {
    title: 'Регистрация в системе',
    text: 'Создайте аккаунт за несколько минут и получите доступ к личному кабинету и офферам',
    side: 'right',
    image: '/flow-register.svg',
  },
  {
    title: 'Выбор оффера',
    text: 'Изучите условия, ставки и требования, выберите подходящий продукт и получите партнёрскую ссылку',
    side: 'left',
    image: '/flow-offer.svg',
  },
  {
    title: 'Контроль статистики',
    text: 'Отслеживайте переходы, заявки, конверсии и начисления в режиме реального времени',
    side: 'right',
    image: '/flow-stats.svg',
  },
  {
    title: 'Получение выплат',
    text: 'Получайте вознаграждение по прозрачной системе расчёта и контролируйте историю начислений в кабинете',
    side: 'left',
    image: '/flow-payouts.svg',
  },
]

const reasons: ReasonItem[] = [
  {
    number: '01',
    title: 'Фокус на качестве и отборе офферов',
    text: 'Подключаем только проверенные продукты с высокой конверсией и стабильными выплатами.',
  },
  {
    number: '02',
    title: 'Удобный и современный интерфейс',
    text: 'Простая структура кабинета и понятная статистика без лишних отвлечений.',
  },
  {
    number: '03',
    title: 'Поддержка как партнёр',
    text: 'Помогаем на старте и в масштабировании, ориентируясь на ваш результат.',
  },
  {
    number: '04',
    title: 'Быстрый старт без бюрократии',
    text: 'Минимум согласований и максимум скорости запуска для новых кампаний.',
  },
]

const partners: PartnerItem[] = [
  { name: 'Промсвязьбанк', logo: '/bank-promsvyaz.svg' },
  { name: 'Т-Банк', logo: '/bank-tinkoff.svg' },
  { name: 'Альфа-Банк', logo: '/bank-alfa.svg' },
  { name: 'Сбер', logo: '/bank-sber.svg' },
  { name: 'Совкомбанк', logo: '/bank-sovcom.svg' },
]
</script>

<template>
  <main class="page">
    <div class="page__glow page__glow--top"></div>
    <div class="page__glow page__glow--middle"></div>
    <div class="page__glow page__glow--bottom"></div>

    <header class="topbar shell">
      <a class="brand" href="#top" aria-label="ADNova">
        <img
          class="brand__logo"
          src="/adnova-header-logo.svg"
          alt="ADNova"
        />
      </a>

      <nav class="topbar__nav" aria-label="Навигация">
        <a
          v-for="item in navItems"
          :key="item.label"
          class="topbar__link"
          :href="item.href"
        >
          {{ item.label }}
        </a>
      </nav>

      <a class="topbar__login" href="#cta">Войти</a>
    </header>

    <section id="top" class="hero shell">
      <div class="hero__copy">
        <span class="hero__eyebrow">Прозрачная статистика в реальном времени</span>
        <h1 class="hero__title">
          <span>Зарабатывайте</span>
          на финансовых офферах
        </h1>
        <p class="hero__text">
          Проверенные офферы в финансовой и товарной нише, понятная аналитика
          по каждому клику и гарантированные выплаты без задержек.
        </p>
        <div class="hero__actions">
          <a class="button button--primary" href="#cta">Зарегистрироваться</a>
          <a class="button button--secondary" href="#platform">Возможности платформы</a>
        </div>
      </div>

      <div class="hero__visual">
        <img
          class="hero__art"
          src="/hero-composition.svg"
          alt="Первый экран платформы ADNova"
        />
      </div>
    </section>

    <section id="audience" class="section section--audience shell shell--wide">
      <div class="section-heading">
        <h2>
          Кому подойдёт <strong>ADNova</strong>
        </h2>
        <p>
          Работаете с трафиком, управляете рекламой или строите медиабаинг-команду -
          платформа закрывает задачи монетизации, аналитики и масштабирования
        </p>
      </div>

      <div class="audience-grid">
        <article v-for="item in audienceCards" :key="item.title" class="audience-card">
          <span class="audience-card__icon">
            <img :src="item.icon" alt="" aria-hidden="true" />
          </span>
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>
      </div>
    </section>

    <section id="features" class="section shell shell--wide">
      <div class="section-heading">
        <h2>
          Всё для стабильного
          <br />
          и масштабируемого <strong>дохода</strong>
        </h2>
        <p>
          Актуальные финансовые офферы, детальная статистика, гибкая фильтрация
          и поддержка на старте – инструменты, которые позволяют зарабатывать
          больше и управлять результатом
        </p>
      </div>

      <div class="feature-grid">
        <article
          v-for="item in featureCards"
          :key="item.title"
          class="feature-card"
          :class="[`feature-card--${item.tone}`, `feature-card--${item.layout}`]"
        >
          <div class="feature-card__content">
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
          </div>
          <img
            v-if="item.icon"
            class="feature-card__art"
            :src="item.icon"
            alt=""
            aria-hidden="true"
          />
        </article>
      </div>
    </section>

    <section id="flow" class="section shell">
      <div class="section-heading">
        <h2>
          Начать просто.
          <br />
          <strong>Зарабатывать</strong> системно.
        </h2>
        <p>
          Регистрация занимает несколько минут, после чего вы выбираете оффер,
          привлекаете трафик и отслеживаете доход в личном кабинете
        </p>
      </div>

      <div class="flow-list">
        <article
          v-for="item in flowItems"
          :key="item.title"
          class="flow-row"
          :class="`flow-row--${item.side}`"
        >
          <div class="flow-row__copy">
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
          </div>

          <div class="flow-row__visual">
            <img
              class="flow-row__image"
              :src="item.image"
              :alt="item.title"
            />
          </div>
        </article>
      </div>
    </section>

    <section id="platform" class="section shell">
      <div class="section-heading">
        <h2>
          <strong>Познакомьтесь</strong>
          <br />
          с возможностями платформы
        </h2>
        <p>
          Изучите офферы, аналитику и выплаты в одном удобном
          интерфейсе и оцените возможности платформы для роста дохода
        </p>
      </div>

      <div class="platform-shot">
        <iframe
          class="platform-shot__iframe"
          src="https://ad-nova.ru/"
          title="ADNova platform"
          loading="lazy"
          referrerpolicy="strict-origin-when-cross-origin"
        ></iframe>
      </div>
    </section>

    <section id="reasons" class="section shell">
      <div class="section-heading section-heading--tight">
        <h2>
          Почему партнёры
          <br />
          выбирают <strong>ADNova</strong>
        </h2>
      </div>

      <div class="reasons-grid">
        <article v-for="item in reasons" :key="item.number" class="reason-card">
          <span class="reason-card__number">{{ item.number }}</span>
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>

        <div class="logo-core" aria-hidden="true">
          <img class="logo-core__image" src="/reasons-logo.svg" alt="" />
        </div>
      </div>
    </section>

    <section class="section section--partners">
      <div class="shell">
        <div class="section-heading section-heading--tight">
          <h2>
            Нам <strong>доверяют</strong> партнёры
            <br />
            и рекламодатели
          </h2>
          <p>
            Результаты работы подтверждаются цифрами, долгосрочным сотрудничеством
            и отзывами партнёров.
          </p>
        </div>

        <div class="partner-marquee" aria-label="Партнёры">
          <div class="partner-marquee__track">
            <img
              v-for="partner in [...partners, ...partners]"
              :key="`${partner.name}-${partner.logo}`"
              class="partner-marquee__logo"
              :src="partner.logo"
              :alt="partner.name"
            />
          </div>
        </div>
      </div>
    </section>

    <section id="cta" class="section section--cta shell">
      <div class="cta-card">
        <h2>
          Начните зарабатывать
          <br />
          с <strong>ADNova</strong> уже сегодня
        </h2>
        <p>
          Создайте аккаунт, подключите оффер и запустите привлечение
          заявок - регистрация занимает несколько минут
        </p>
        <a class="button button--primary" href="https://ad-nova.ru/" target="_blank" rel="noreferrer">
          Зарегистрироваться
        </a>
      </div>
    </section>

    <footer class="footer shell">
      <a class="brand" href="#top" aria-label="ADNova">
        <img
          class="brand__logo"
          src="/adnova-header-logo.svg"
          alt="ADNova"
        />
      </a>

      <nav class="footer__nav" aria-label="Нижняя навигация">
        <a v-for="item in navItems" :key="item.href" :href="item.href">{{ item.label }}</a>
      </nav>

      <div class="footer__meta">
        <a href="#top">Политика конфиденциальности</a>
        <a href="#top">Публичная оферта</a>
        <span>© 2026, RKOGID</span>
      </div>
    </footer>
  </main>
</template>
