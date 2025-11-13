<template>
<header>
    <div class="logo">
      <img src="/logo.svg" alt="Логотип" />
      <p>Логотип</p>
    </div>
    <button class="button">
      Каталог
    </button>
    <div class="search">
      <img src="/search.svg" alt="Поиск" />
      <input type="text" placeholder="Поиск по 100 000 товаров" class="input">
    </input>
    </div>
    <nav>
      <ul>
        <li>
          <a href="#">
            <span>Информация о компании</span>
          </a>
        </li>
        <li>
          <a href="#">
            <span>Контакты</span>
          </a>
        </li>
        <li>
          <a href="#">
            <span>Полезные ссылки</span>
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script setup>

</script>

<style scoped lang="scss">
  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    font-size: 14px;

    .logo {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 16px;

      img {
        width: 24px;
        height: 24px;
      }
    }

    .button {
      padding: 15.5px 24px;
      border: 1px solid #73AFF4;
      border-radius: 8px;
      height: 48px;
      font-weight: 600;
    }

    .search {
      height: 48px;
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 12px 16px;
      border: 1px solid #73AFF4;
      border-radius: 8px;
      width: 100%;

      .input {
      font-size: 16px;
      border: none;
      outline: none;
      width: 100%;
    }
    }

    ul {
      display: flex;
      gap: 20px;
      white-space: nowrap;
      color: #393939;

      li {
        a {
          &:hover {
          color: #73AFF4;
          transition: all 0.3s ease-in-out;
        }
        }
      }
    }
  }

@media (max-width: 940px) {
  header {
    nav {
      display: none;
    }
  }
}
</style>