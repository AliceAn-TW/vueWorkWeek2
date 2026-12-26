<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

// API / 環境變數取值
const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

// 判斷登入狀態
const isAuth = ref(false);
// 登入欄位資料
const formData = ref({
  username: "",
  password: "",
});
// 登入按鈕 事件監聽
const handleSubmit = async () => {
  try {
    // console.log(formData.value);
    const response = await axios.post(
      `${API_BASE}/admin/signin`,
      formData.value,
    );
    const { token, expired } = response.data;
    // 設定 Cookie
    // expires 需要 GMT 格式的日期字串
    document.cookie = `userToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;
    // 成功登入 > 將 Token 設定到 axios 的預設 Header
    axios.defaults.headers.common.Authorization = token;

    //登入後取得產品列表
    await getProducts();
    isAuth.value = true;
  } catch (error) {
    // console.log(error.response.data.message);
    formData.value.password = "";
    alert(error.response?.data?.message);
  }
};

// 驗證 token
const checkLogin = async () => {
  try {
    // 1.取得 token
    const token = document.cookie
      .split("; ")
      .find((row) => row.startsWith("userToken="))
      ?.split("=")[1];

    // 防呆：如果沒有成功取到 token 留在登入頁
    if (!token) return;

    // 2. 將 Token 設定到 axios 的預設 Header
    axios.defaults.headers.common.Authorization = token;

    // 3. 檢查 cookie 內的 token API
    await axios.post(`${API_BASE}/api/user/check`);

    //登入後取得產品列表
    await getProducts();
    isAuth.value = true;
  } catch (error) {
    console.log(error.response?.data?.message);
  }
};

// 產品列表
const products = ref([]);
const tempProduct = ref(null);

// 取得後台產品列表 API
const getProducts = async () => {
  try {
    const response = await axios.get(
      `${API_BASE}/api/${API_PATH}/admin/products/all`,
    );
    // console.log(response.data.products);
    products.value = response.data.products;
    // console.log(products.value.length);
  } catch (error) {
    console.log(error.response?.data?.message);
  }
};

// 在元件完成初次渲染,並把 DOM 掛載到頁面上後執行。
onMounted(() => checkLogin());
</script>

<template>
  <template v-if="!isAuth">
    <div class="container login">
      <div class="row justify-content-center">
        <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
        <div class="col-8">
          <form id="form" class="form-signin" @submit.prevent="handleSubmit">
            <!-- .prevent 關閉瀏覽器預設動作 -->
            <div class="form-floating mb-3">
              <input
                type="email"
                class="form-control"
                id="username"
                placeholder="name@example.com"
                v-model="formData.username"
                required
                autofocus
              />
              <label for="username">Email address</label>
            </div>
            <div class="form-floating">
              <input
                type="password"
                class="form-control"
                id="password"
                placeholder="Password"
                v-model="formData.password"
                required
              />
              <label for="password">Password</label>
            </div>
            <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
              登入
            </button>
          </form>
        </div>
      </div>
      <p class="mt-5 mb-3 text-muted">&copy; 2026~∞ - 六角學院</p>
    </div>
  </template>
  <template v-else>
    <div class="container">
      <div class="row py-4">
        <div class="col-md-6">
          <h2>產品列表</h2>
          <table class="table">
            <thead>
              <tr>
                <th width="150">產品名稱</th>
                <th width="120">原價</th>
                <th width="120">售價</th>
                <th width="150">是否啟用</th>
                <th width="120">查看細節</th>
              </tr>
            </thead>
            <tbody>
              <!-- v-for 將 products 內的 所有 物件(product)逐一跑過，產生清單。 -->
              <!-- 需要綁定唯一值 v-bind:key 可以縮寫成 :key -->
              <tr v-for="product in products" :key="product.id">
                <th scope="row">{{ product.title }}</th>
                <td>{{ product.origin_price }}</td>
                <td>{{ product.price }}</td>
                <td>
                  <!-- 是否啟用 = 條件式 => v-if & v-else -->
                  <span v-if="product.is_enabled" class="text-success"
                    >啟用</span
                  >
                  <span v-else class="text-danger">未啟用</span>
                </td>
                <td>
                  <!-- v-on:click 事件監聽,可以縮寫成 @click  -->
                  <button
                    class="btn btn-primary"
                    type="submit"
                    @click="tempProduct = product"
                  >
                    查看細節
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
          <!-- 產品總數 = products 的陣列長度 -->
          <p>目前有 {{ Object.keys(products).length }} 項產品</p>
        </div>
        <div class="col-md-6">
          <h2>產品細節</h2>
          <!-- 畫面狀態的判斷 v-if & v-else / tempProduct 有值才顯示  -->
          <!-- 新知識： <template> 不會產生額外的 DOM 標籤 -->
          <template v-if="tempProduct">
            <div class="card mb-3">
              <!-- v-bind:scr  將資料綁定到html屬性上-->
              <img
                :src="tempProduct.imageUrl"
                class="card-img-top primary-image"
                alt="主圖"
              />
              <div class="card-body">
                <h5 class="card-title">
                  {{ tempProduct.title }}
                  <span class="badge text-bg-primary ms-2">{{
                    tempProduct.category
                  }}</span>
                </h5>

                <p class="card-text">商品描述：{{ tempProduct.description }}</p>
                <p class="card-text">商品內容：{{ tempProduct.content }}</p>
                <div class="d-flex">
                  <p class="card-text me-2">{{ tempProduct.price }}</p>
                  <p
                    class="card-text text-secondary text-decoration-line-through"
                  >
                    {{ tempProduct.origin_price }}
                  </p>
                  <p class="card-text">元 / {{ tempProduct.unit }}</p>
                </div>
              </div>
            </div>
            <!-- 渲染多個副圖 v-for -->
            <div class="row">
              <template v-for="url in tempProduct.imagesUrl" :key="url">
                <div class="col-3">
                  <div class="ratio ratio-1x1">
                    <img
                      :src="url"
                      class="images me-2 object-fit-cover"
                      alt="附圖"
                    />
                  </div>
                </div>
              </template>
            </div>
          </template>
          <template v-else>請選擇一個商品查看</template>
        </div>
      </div>
    </div>
  </template>
</template>
