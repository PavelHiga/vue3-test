<template>
    <div class="sidebar">
        <div class="categories">
                <ul>
                    <li v-for="category in categories" :key="category.id">
                        <div class="category-name">
                            <span>{{ category.name }}</span>
                            <span class="count">{{ category.children.length || 0 }}</span>
                        </div>
                        <ul>
                            <li v-for="child in category.children" :key="child.id">
                                <div class="child-name">
                                    <span>{{ child.name }}</span>
                                    <span class="count">{{ child.count }}</span>
                                </div>
                            </li>
                        </ul>
                    </li>
                </ul>
            </div>
        <div class="prices">
            <h3>Цена</h3>
            <div class="price-range">
                <div class="price-range-item">
                    <span>от</span>
                    <input type="number" placeholder="0" min="0" />
                </div>
                <div>
                    <span>—</span>
                 </div>
                <div class="price-range-item">
                    <span>до</span>
                    <input type="number" placeholder="0" min="0" />
                </div>
            </div>
        </div>
        <div class="brands">
            <div class="brands-header">
                <h3>Бренд</h3>
                <button>
                    Очистить
                </button>
            </div>
            <div class="brands-search">
                <img src="/search.svg" alt="Поиск" />
                <input type="text" placeholder="Поиск" />
            </div>
            <div class="brands-list">
                <ul>
                    <li v-for="brand in brands" :key="brand.id">
                        <div class="brand-name">
                            <div class="brand-name-checkbox">
                                <input type="checkbox" :name="brand.name" :id="brand.id" />
                                <label :for="brand.id">{{ brand.name }}</label>
                            </div>
                            <span class="count">{{ brand.count }}</span>
                        </div>
                    </li>
                </ul>
            </div>
        </div>
        <div class="sizes">
            <h3>Размер</h3>
            <div class="sizes-list">
                <ul>
                    <li v-for="size in sizes" :key="size.id">
                        <div class="size-name">
                            <div class="size-name-checkbox">
                                <input type="checkbox" :name="size.name" :id="size.id" />
                                <label :for="size.id">{{ size.name }}</label>
                            </div>
                            <span class="count">{{ size.count }}</span>
                        </div>
                    </li>
                </ul>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const categories = ref([
    {
        id: 1,
        name: 'Название категории',
        children: [
            {
                id: 1,
                name: 'Название подкатегории',
                count: 3,
            },
            {
                id: 2,
                name: 'Название подкатегории',
                count: 3,
            },
            {
                id: 3,
                name: 'Название подкатегории',
                count: 3,
            }
        ]
    }
])

const brands = ref([
    {
        id: 1,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 2,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 3,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 4,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 5,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 6,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 7,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 8,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 9,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 10,
        name: 'Атрибут',
        count: 3,
    },
])

const sizes = ref([
    {
        id: 1,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 2,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 3,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 4,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 5,
        name: 'Атрибут',
        count: 3,
    },
    {
        id: 6,
        name: 'Атрибут',
        count: 3,
    }
])

</script>

<style scoped lang="scss">
.sidebar {
    display: flex;
    flex-direction: column;
    gap: 28px;
    
    .categories {
        line-height: 1;

        .category-name {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 7px 16px 7px 8px;
    }

    .child-name {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 7px 16px 7px 32px;
        border-radius: 5px;
        cursor: pointer;
        &:hover {
            background-color: #E2EFFF;
        }
    }

    .count {
            color: #AAA;
            font-size: 12px;
        }
    }

    .prices {
        display: flex;
        flex-direction: column;
        gap: 16px;

        h3 {
            font-size: 16px;
            font-weight: 600;
            color: #000;
            text-align: center;
        }

        .price-range {
            display: flex;
            align-items: center;
            gap: 16px;
            color: #AAA;

            .price-range-item {
                display: flex;
                align-items: center;
                gap: 6px;
                padding: 8px 11px;
                border: 1px solid #D5D5D5;
                border-radius: 4px;
                
                span {
                    font-size: 12px;
                    color: #AAA;
                }

                input {
                    width: 100%;
                    color: #000;
                }
            }
        }
    }

    .brands {
        display: flex;
        flex-direction: column;
        gap: 16px;
        max-height: 268px;
        overflow-y: auto;
        line-height: 1;

        .brands-header {
            display: flex;
            align-items: center;
            justify-content: space-between;

            button {
                text-decoration: underline;
                font-size: 12px;
                color: #AAA;
            }

            h3 {
                font-size: 16px;
            }
        }

        .brands-search{
            display: flex;
            padding: 10px 12px;
            font-size: 14px;
            color: #AAA;
            border: 1px solid #D5D5D5;
            border-radius: 4px;
            gap: 8px;

            img {
                width: 16px;
                height: 16px;
                filter: invert(75%) sepia(0%) saturate(1%) hue-rotate(170deg) brightness(91%) contrast(89%)            }
            
        }

        .brands-list {
            display: flex;
            flex-direction: column;
            gap: 16px;
            max-height: px;
            overflow-y: auto;

                ul {
                    display: flex;
                    flex-direction: column;
                    gap: 12px;

                    .brand-name {
                        display: flex;
                        justify-content: space-between;
                        align-items: center;
                        font-size: 14px;
                        color: #000;
                        max-height: 20px;

                        .brand-name-checkbox {
                            display: flex;
                            align-items: center;
                            gap: 12px;

                            input {
                                width: 20px;
                                height: 20px;
                            }
                        }
                        .count {
                            font-size: 12px;
                            color: #AAA;
                            margin-right: 16px;
                        }
                    }
                }
        
        }
    }

    .sizes {
        display: flex;
        flex-direction: column;
        gap: 12px;
        line-height: 1;

        h3 {
            text-align: center;
            font-size: 16px;
        }

        .sizes-list {
            display: flex;
            flex-direction: column;
            
            ul {
                display: flex;
                flex-direction: column;
                gap: 12px;

                .size-name {
                    display: flex;
                    justify-content: space-between;
                    align-items: center;
                    font-size: 14px;
                    color: #000;
                    max-height: 20px;

                .size-name-checkbox {
                    display: flex;
                    align-items: center;
                    gap: 12px;

                    input {
                        width: 20px;
                        height: 20px;
                    }

                    label {
                        font-size: 14px;
                        color: #000;
                    }
                }

                .count {
                    font-size: 12px;
                    color: #AAA;
                    margin-right: 16px;
                }
            }
            }
            
        }
    }
}

@media (max-width: 575px) {
  .sidebar {
    display: none;
  }
}

</style>