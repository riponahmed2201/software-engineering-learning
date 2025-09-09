## Rate Limiting — অপব্যবহার/লোড নিয়ন্ত্রণ (Bangla)

Rate limiting ক্লায়েন্ট/ইউজার/কী/আইপি অনুযায়ী নির্দিষ্ট সময়ে সর্বোচ্চ রিকোয়েস্ট সীমা বেঁধে দেয়। উদ্দেশ্য: অপব্যবহার/ব্রুট-ফোর্স আটকানো, শেয়ার্ড রিসোর্স রক্ষা করা, ফেয়ার-ইউজ নিশ্চিত করা।

---

### স্কোপ

- Per-IP, Per-User, Per-API-Key, Per-Route, Per-Org/Tenant।
- Burst বনাম Sustained rate — আলাদা থ্রেশহোল্ড।

---

### অ্যালগরিদম

- **Fixed window**: নির্দিষ্ট উইন্ডোতে কাউন্ট; সিম্পল, কিন্তু বাউন্ডারি-বার্স্ট সমস্যা।
- **Sliding window**: রোলিং উইন্ডো; বাউন্ডারি ইফেক্ট কম।
- **Token bucket**: টোকেন যোগ হয় স্থির রেটে; বার্স্ট অনুমোদন করে।
- **Leaky bucket**: আউটফ্লো কনস্ট্যান্ট; স্মুথ ট্রাফিক।

---

### ইমপ্লিমেন্টেশন প্যাটার্ন

- **API Gateway/Reverse Proxy**: Nginx/Envoy/Kong/Cloudflare।
- **Distributed counter**: Redis (INCR/EXPIRE), Redis scripts, sliding window via ZSET।
- **Per-service**: ইন-মেমরি (সিঙ্গেল ইনস্ট্যান্সে) — ক্লাস্টারে উপযোগী নয়।

---

### Redis Sliding Window (পসুডো)

```
// key: rate:user:{userId}
ZADD key timestamp requestId
ZREMRANGEBYSCORE key -inf (now - windowMs)
count = ZCARD key
if (count > limit) deny
EXPIRE key windowSeconds
```

---

### রেসপন্স হেডার

- `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- থ্রটল হলে `429 Too Many Requests` + `Retry-After`

---

### বেস্ট প্র্যাকটিস

- জিটারসহ ব্যাকঅফ; কাস্টমার-ফ্রেন্ডলি এরর/ডক্স।
- প্রায়োরিটি/কোটা: পেইড প্ল্যান উচ্চ/ফেয়ার-শেয়ার।
- আইডেমপোটেন্সি কী: রিট্রাইতে ডুপ্লিকেট ইফেক্ট কমানো।
- বৈধ ব্যাকডোর/সেফ-লিস্ট (মনিটরিং/হেলথ/ইন্টারনাল)।
- অবজারভেবিলিটি: রিজেক্ট রেট, হট কী, টপ কনজিউমার, ল্যাটেন্সি প্রভাব।

---

### সিকিউরিটি নোট

- রেট লিমিটিং WAF/অথের পরেও দরকার; বট/স্ক্র্যাপার/ব্রুট-ফোর্স কন্ট্রোল।
- ইউজার/আইপি মিক্সড স্কোপে প্রয়োগ করে এভেইশন কমান।

---

### সারসংক্ষেপ

সঠিক অ্যালগরিদম (token/sliding) ও ডিসট্রিবিউটেড স্টোর (Redis) দিয়ে রেট লিমিটিং করলে অপব্যবহার নিয়ন্ত্রণ ও সার্ভিস স্ট্যাবিলিটি বজায় রাখা সহজ হয়।


