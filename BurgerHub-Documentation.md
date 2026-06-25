# 🍔 BurgerHub — توثيق المشروع الكامل

## نظرة عامة

BurgerHub هو موقع متكامل لمطعم برجر — مش بس قائمة أكل، ده نظام بيع كامل بيشمل:
- واجهة عميل لتصفح المنيو وتقديم الطلبات
- نظام تتبع الطلبات
- لوحة تحكم للأدمن لإدارة المنتجات والأوردرات

---

## 🗂️ هيكل المشروع

```
Burger-Site/
├── Front end/          ← React App
└── Back end/           ← Node.js API
```

---

## ⚙️ التقنيات المستخدمة

### Frontend
| تقنية | الاستخدام |
|-------|-----------|
| React | بناء الواجهة |
| Vite | بيئة التطوير |
| Tailwind CSS | التصميم |
| React Router DOM | التنقل بين الصفحات |
| Framer Motion | الأنيميشن |
| Axios | التواصل مع الـ API |
| React Hot Toast | الإشعارات |
| Lucide React | الأيقونات |

### Backend
| تقنية | الاستخدام |
|-------|-----------|
| Node.js | بيئة التشغيل |
| Express.js | السيرفر |
| MongoDB Atlas | قاعدة البيانات |
| Mongoose | التعامل مع DB |
| JWT | المصادقة |
| bcryptjs | تشفير الباسورد |
| CORS | السماح للفرونت بالتواصل |
| dotenv | المتغيرات السرية |

---

## 📁 هيكل الـ Frontend

```
src/
├── api/
│   ├── axios.js          ← إعداد Axios
│   ├── products.js       ← API calls للمنتجات
│   ├── orders.js         ← API calls للأوردرات
│   └── admin.js          ← API calls للأدمن
├── components/
│   └── Navbar.jsx        ← شريط التنقل
├── context/
│   └── CartContext.jsx   ← إدارة السلة
├── data/
│   └── products.js       ← بيانات ثابتة (كاتيجوريز، عروض)
├── pages/
│   ├── Home/             ← الصفحة الرئيسية
│   ├── Menu/             ← صفحة المنيو
│   ├── ProductDetails/   ← تفاصيل المنتج
│   ├── Cart/             ← سلة المشتريات
│   ├── Checkout/         ← إتمام الطلب
│   ├── TrackOrder/       ← تتبع الطلب
│   ├── Offers/           ← العروض
│   ├── About/            ← عننا
│   ├── Contact/          ← تواصل معانا
│   └── Admin/
│       ├── AdminLogin.jsx
│       └── AdminDashboard.jsx
└── main.jsx
```

---

## 📁 هيكل الـ Backend

```
src/
├── config/
│   └── db.js             ← اتصال MongoDB
├── controllers/
│   ├── productController.js
│   ├── orderController.js
│   └── authController.js
├── middleware/
│   └── auth.js           ← JWT middleware
├── models/
│   ├── Product.js
│   ├── Order.js
│   └── Admin.js
└── routes/
    ├── productRoutes.js
    ├── orderRoutes.js
    └── authRoutes.js
server.js
.env
```

---

## 🔌 الـ APIs

### المصادقة
| Method | Endpoint | الوصف | حماية |
|--------|----------|-------|-------|
| POST | /api/auth/register | تسجيل أدمن جديد | لا |
| POST | /api/auth/login | تسجيل دخول | لا |

### المنتجات
| Method | Endpoint | الوصف | حماية |
|--------|----------|-------|-------|
| GET | /api/products | جلب كل المنتجات | لا |
| GET | /api/products/:id | جلب منتج واحد | لا |
| POST | /api/products | إضافة منتج | ✅ أدمن |
| PUT | /api/products/:id | تعديل منتج | ✅ أدمن |
| DELETE | /api/products/:id | حذف منتج | ✅ أدمن |

### الأوردرات
| Method | Endpoint | الوصف | حماية |
|--------|----------|-------|-------|
| POST | /api/orders | إنشاء أوردر جديد | لا |
| GET | /api/orders | جلب كل الأوردرات | ✅ أدمن |
| GET | /api/orders/:id | تتبع أوردر | لا |
| PATCH | /api/orders/:id | تحديث حالة الأوردر | ✅ أدمن |

---

## 🔄 حالات الأوردر

```
pending (قيد الانتظار)
        ↓
preparing (جاري التحضير)
        ↓
out_for_delivery (خرج للتوصيل)
        ↓
delivered (تم التوصيل)
```

---

## 🚀 تشغيل المشروع محلياً

### 1. تشغيل الـ Backend

```bash
# روح لفولدر الباكند
cd "Burger-Site/Back end"

# ثبّت الـ packages (أول مرة بس)
npm install

# شغّل السيرفر
npm run dev
```

السيرفر هيشتغل على: `http://localhost:5000`

### 2. تشغيل الـ Frontend

افتح terminal جديد:

```bash
# روح لفولدر الفرونت
cd "Burger-Site/Front end"

# ثبّت الـ packages (أول مرة بس)
npm install

# شغّل التطبيق
npm run dev
```

التطبيق هيشتغل على: `http://localhost:5173`

### ⚠️ مهم
- لازم الـ Backend يكون شغال قبل الـ Frontend
- لازم ملف `.env` موجود في فولدر الـ Backend

### ملف `.env` المطلوب

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/burgersite
JWT_SECRET=burger_secret_key_2024
```

---

## 🌐 الـ Deployment

### الـ Backend على Render

**1.** روح على [render.com](https://render.com) واعمل حساب مجاني

**2.** اضغط **New** ← **Web Service**

**3.** وصّل الـ GitHub repo بتاعك

**4.** اختار فولدر الـ Backend وحط الإعدادات دي:
```
Name: burgerhub-api
Environment: Node
Build Command: npm install
Start Command: npm start
```

**5.** في **Environment Variables** حط:
```
MONGO_URI = <الـ connection string بتاعك>
JWT_SECRET = burger_secret_key_2024
PORT = 5000
```

**6.** اضغط **Deploy** — هييجيك رابط شكله:
```
https://burgerhub-api.onrender.com
```

---

### الـ Frontend على Vercel

**1.** روح على [vercel.com](https://vercel.com) واعمل حساب مجاني

**2.** اضغط **New Project** ووصّل الـ GitHub repo

**3.** اختار فولدر الـ Frontend

**4.** في **Environment Variables** حط:
```
VITE_API_URL = https://burgerhub-api.onrender.com/api
```

**5.** افتح `src/api/axios.js` وعدّله لده:
```js
import axios from 'axios'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:5000/api',
})

export default api
```

**6.** اضغط **Deploy** — هييجيك رابط شكله:
```
https://burgerhub.vercel.app
```

---

## 👤 بيانات الأدمن

لإنشاء أدمن جديد، ابعت POST request لـ:
```
POST https://burgerhub-api.onrender.com/api/auth/register
Content-Type: application/json

{
  "email": "admin@burger.com",
  "password": "your_password"
}
```

---

## 💰 التكلفة

| خدمة | الباقة | التكلفة |
|------|--------|---------|
| MongoDB Atlas | M0 Free | مجاني |
| Vercel | Hobby | مجاني |
| Render | Free | مجاني* |

> ⚠️ Render المجاني بيتوقف لو مفيش requests لمدة 15 دقيقة.
> للباقة المدفوعة: **$7/شهر** (~220 جنيه) عشان يكون شغال 24/7

---

## ✅ الفيتشرز الموجودة

- [x] عرض المنيو مع فلتر وسيرش
- [x] تفاصيل المنتج
- [x] سلة مشتريات كاملة
- [x] Checkout مع Validation
- [x] تتبع الأوردر بالـ ID
- [x] لوحة تحكم الأدمن
- [x] إضافة وحذف المنتجات
- [x] تحديث حالة الأوردر
- [x] JWT Authentication
- [x] Animations بـ Framer Motion
- [x] Toast Notifications
- [x] Responsive Design
- [x] فيديو في الـ Hero Section

## 🔮 فيتشرز ممكن تضيفها مستقبلاً

- [ ] Dark/Light Mode
- [ ] نظام Coupons
- [ ] Reviews & Ratings
- [ ] رفع صور المنتجات (Cloudinary)
- [ ] دفع أونلاين (Stripe / Paymob)
- [ ] Push Notifications
- [ ] PWA (Progressive Web App)
