<template>
    <div class="content">
         <ul class="product-list">
             <li v-for="product in products" :key="product.id" class="product-item">
                <div class="product-image">
                    <img :src="product.image" alt="Товар"/>
                    <div class="product-discount">
                        <p>{{ product.discount }}%</p>
                    </div>
                    <div v-if="product.isHot" class="product-hot">
                        <p>Хит продаж</p>
                        <img src="/hot.svg" alt="Хит продаж" />
                    </div>
                </div>
                <div class="product-info">
                    <div class="product-title">
                        <p>{{ product.brand }}</p>
                        <h3>{{ product.title }}</h3>
                    </div>
                    <div v-if="product.isActive" class="product-price">
                        <p>{{ product.price }} ₽</p>
                        <p>{{ product.oldPrice }} ₽</p>
                    </div>
                    <button :class="[product.isActive ? 'product-button' : 'product-button_disabled']">
                        {{ product.isActive ? 'Купить' : 'Сообщить о поступлении' }}
                    </button>
                </div>
            </li>
        </ul>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const products = ref([
    {
        id: 1,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце. Полное название товара в несколько строк для вида с обрывом в конце.',
        brand: 'Бренд',
        price: 5990,
        oldPrice: 5990,
        discount: 25,
        image: '/product.svg',
        isHot: true,
        isActive: true,
    },
    {
        id: 2,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
        isHot: true,
        isActive: true,
    },
    {
        id: 3,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
        isHot: false,
        isActive: true,
    },
    {
        id: 4,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
        isHot: true,
        isActive: true,
    },
    {
        id: 5,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
        isHot: true,
        isActive: true,
    },
    {
        id: 6,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
        isHot: true,
        isActive: false,
    },
    {
        id: 7,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    },
    {
        id: 8,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    },
    {
        id: 9,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    },
    {
        id: 10,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    } ,
    {
        id: 11,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    },
    {
        id: 12,
        title: 'Полное название товара в несколько строк для вида с обрывом в конце',
        brand: 'Бренд',
        price: 1232,
        oldPrice: 6990,
        discount: 25,
        image: '/product.svg',
    }
])
</script>

<style scoped lang="scss">

.product-list {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;

    .product-item {
        display: flex;
        flex-direction: column;
        gap: 16px;
        line-height: 1;
        min-height: 356px;
        height: 100%;

        .product-image {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            width: 100%;
            height: 200px;
            background: #F8F8FA;

            img {
                &:first-child {
                    width: 60px;
                    height: 60px;
                    object-fit: contain;
                }
            }

            .product-discount {
                position: absolute;
                bottom: 12px;
                left: 12px;
                background: #7397F5;
                color: #fff;
                padding: 4px 8px;
                border-radius: 4px;
                font-size: 12px;
                font-weight: 600;
            }

            .product-hot {
                position: absolute;
                display: flex;
                align-items: center;
                gap: 4px;
                top: 12px;
                left: 12px;
                background: #fff;
                padding: 8px;
                font-size: 14px;
                border-radius: 4px;
                border: 1px solid #F2F2F2
            }
        }

        .product-info {
            display: flex;
            flex-direction: column;
            gap: 16px;
            flex: 1;

            .product-title {
                display: flex;
                flex-direction: column;
                gap: 8px;
                font-size: 14px;
                p {
                    color: #AAAAAA;
                }

                h3 {
                    overflow: hidden;
                    text-overflow: ellipsis;
                    display: -webkit-box;
                    -webkit-line-clamp: 2;
                    -webkit-box-orient: vertical;
                    line-height: 1;
                    font-weight: 400;
                    line-clamp: 2;

                }
            }

            .product-price {
                display: flex;
                align-items: center;
                gap: 8px;
                font-size: 16px;
                font-weight: 600;


                p:last-child {
                    font-size: 12px;
                    color: #AAAAAA;
                    font-weight: 400;
                    text-decoration: line-through;
                }
            }

            .product-button {
                width: fit-content;
                padding: 12px 16px;
                border: 1px solid #7397F5;
                border-radius: 4px;
                color: #7397F5;
                font-weight: 600;

                &_disabled {
                    margin-top: auto;
                    width: 100%;
                    padding: 12px 16px;
                    color: #AAAAAA;
                    border-radius: 4px;
                    border: 1px solid #AAAAAA;
                }

                &:hover {
                    color: #fff;
                    background: #7397F5;
                    transition: all 0.3s ease-in-out;
                }
            }
        }

        &:hover {
            .product-image {
                img {
                    &:first-child {
                        transform: scale(1.5);
                        transition: transform 0.3s ease-in-out;
                    }
                }
            }

            .product-info {
                .product-title {
                    h3 {
                        color: #125BAE;
                        cursor: pointer;

                    }
                }
            }
        }
    }
}

@media (max-width: 1440px) {
  .product-list {
    .product-item {
      .product-info {
        .product-title {
          h3 {
            -webkit-line-clamp: 3;
            line-clamp: 3;
          }
        }
      }
    }
  }
}


@media (max-width: 1400px) {
  .product-list {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 1170px) {
  .product-list {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 950px) {
  .product-list {
    grid-template-columns: repeat(1, 1fr);
  }
}

@media (max-width: 575px) {
  .product-list {
    grid-template-columns: repeat(2, 1fr);

    .product-item {
      .product-image {
        height: 150px;
      }

      .product-info {
        .product-button {
            &_disabled {
                margin-top: 20px;
            }
        }
      }
    }
  }
}
</style>