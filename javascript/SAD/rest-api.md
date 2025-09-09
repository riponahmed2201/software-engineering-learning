## REST API — নীতিমালা, উদাহরণ ও বেস্ট প্র্যাকটিস (Bangla)

REST (Representational State Transfer) হলো HTTP-ভিত্তিক আর্কিটেকচারাল স্টাইল যেখানে রিসোর্সগুলোর উপর স্ট্যান্ডার্ড HTTP মেথড ব্যবহার করা হয়। লক্ষ্য: সরল, পূর্বানুমেয়, এবং স্কেলেবল API।

---

### মূল নীতিমালা

- রিসোর্স-ওরিয়েন্টেড URL: বহুবচন নাউন, হায়ারার্কি ব্যবহার
  - উদাহরণ: `/v1/users`, `/v1/users/{userId}/orders/{orderId}`
- HTTP মেথড সেম্যান্টিকস
  - GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove)
- স্টেটলেসনেস: প্রতিটি রিকোয়েস্টে প্রয়োজনীয় কনটেক্সট/অথ থাকা চাই
- ক্যাশিং: `ETag`, `Last-Modified`, `Cache-Control`
- ইউনিফর্ম ইন্টারফেস: কনসিস্টেন্ট হেডার, স্ট্যাটাস কোড, এরর শেপ

---

### স্ট্যাটাস কোড (কমন)

- 200 OK, 201 Created, 202 Accepted, 204 No Content
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity, 429 Too Many Requests
- 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

---

### কুয়েরি, ফিল্টার, সোর্ট, পেজিনেশন

- উদাহরণ: `/v1/products?search=burger&sort=-createdAt&page=1&limit=20`
- কমন প্যাটার্ন: `page`, `limit`, `sort`, `fields`, `filter[...]`

---

### রেসপন্স শেপ

```
{
  "data": [ { /* resource */ } ],
  "meta": { "page": 1, "limit": 20, "total": 137 },
  "links": { "self": "/v1/products?page=1", "next": "/v1/products?page=2" }
}
```

এরর রেসপন্স:

```
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "price must be >= 0",
    "details": [{ "field": "price", "issue": "min" }]
  }
}
```

---

### CRUD উদাহরণ (Products)

- List: `GET /v1/products`
- Retrieve: `GET /v1/products/{id}`
- Create: `POST /v1/products`
  - Body: `{ "name": "Cheese Burger", "price": 250 }`
  - Response: `201 Created` + `Location: /v1/products/101`
- Update: `PUT /v1/products/{id}` বা `PATCH /v1/products/{id}`
- Delete: `DELETE /v1/products/{id}` → `204 No Content`

---

### আইডেমপোটেন্সি

- GET/PUT/DELETE আইডেমপোটেন্ট হওয়া উচিত
- POST-এ রিট্রাই সেফ করার জন্য `Idempotency-Key` হেডার (পেমেন্ট/অর্ডার)

---

### ভার্সনিং

- URI ভার্সন: `/v1/` (সবচেয়ে সরল/পপুলার)
- হেডার ভার্সন: `Accept: application/vnd.app.v2+json`
- ডিপ্রিকেশন নোটিশ ও Sunset হেডার ব্যবহার

---

### সিকিউরিটি

- HTTPS বাধ্যতামূলক; TLS 1.2+/1.3
- Auth: OAuth 2.0/OIDC, JWT, কুকি-সেশন; RBAC/ABAC
- Rate limiting/Quota, Abuse protection, WAF
- ইনপুট ভ্যালিডেশন/স্কিমা ভেরিফিকেশন (JSON Schema)
- CORS (ব্রাউজার ক্লায়েন্ট): সেফ `Access-Control-*` হেডার

---

### ক্যাশিং

- `Cache-Control: public, max-age=300` (স্ট্যাটিক/সেমি-স্ট্যাটিক)
- `ETag`/`If-None-Match` বা `Last-Modified`/`If-Modified-Since`
- CDN/Edge ক্যাশ; `stale-while-revalidate`

---

### অবজারভেবিলিটি

- Request ID (`X-Request-Id`), Trace Context (`traceparent`)
- p95/p99 লেটেন্সি, রেট লিমিট হিট, এরর রেট
- স্ট্রাকচার্ড JSON লগ, ড্যাশবোর্ড/অ্যালার্ট

---

### ক্ষুদ্র উদাহরণ (cURL)

List products:

```
curl -s -H "Authorization: Bearer <JWT>" \
  "https://api.shop.com/v1/products?search=burger&page=1&limit=10"
```

Create product:

```
curl -i -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <JWT>" \
  -d '{"name":"Cheese Burger","price":250}' \
  https://api.shop.com/v1/products
```

---

### বেস্ট প্র্যাকটিস চেকলিস্ট

- কনসিস্টেন্ট URL/মেথড/স্ট্যাটাস কোড
- স্ট্যান্ডার্ডাইজড এরর বডি
- পেজিনেশন/ফিল্টার/সোর্ট
- আইডেমপোটেন্সি/রিট্রাই সাপোর্ট
- স্কিমা ভ্যালিডেশন, সিকিউরিটি, রেট লিমিটিং
- OpenAPI/Swagger ডকুমেন্টেশন

---

### সারসংক্ষেপ

REST API ডিজাইনের মূল হলো রিসোর্স-ওরিয়েন্টেড, স্ট্যান্ডার্ডাইজড কনট্র্যাক্ট—সঠিক মেথড/স্ট্যাটাস/এরর/ক্যাশিং/ভার্সনিং/সিকিউরিটি মেনে চললে API হয় পূর্বানুমেয়, স্কেলেবল ও ডেভেলপার-ফ্রেন্ডলি।


