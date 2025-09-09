## Caching — দ্রুততা ও স্কেল বাড়ানোর কৌশল (Bangla)

Caching মানে বারবার ব্যবহৃত ডেটা/রেসপন্স সাময়িকভাবে দ্রুত-অ্যাক্সেস স্টোরে রাখা, যাতে ব্যাকএন্ড/ডাটাবেজে প্রতিবার যেতে না হয়। এতে লেটেন্সি কমে, থ্রুপুট বাড়ে ও কস্ট কমে।

---

### স্তরভিত্তিক ক্যাশ

- **Client/Browser Cache**: HTTP হেডার দ্বারা নিয়ন্ত্রিত (Cache-Control, ETag)।
- **CDN/Edge Cache**: স্ট্যাটিক/সেমি-স্ট্যাটিক কনটেন্ট; Anycast এজে।
- **Reverse Proxy Cache**: Nginx/Varnish-এ ডাইনামিক রেসপন্স ক্যাশ।
- **Application Cache**: ইন-মেমরি (LRU), প্রোসেস লোকাল।
- **Distributed Cache**: Redis/Memcached—একাধিক অ্যাপ নোডে শেয়ার।

---

### ক্যাশিং স্ট্র্যাটেজি

- **Cache-aside (lazy)**: মিস হলে সোর্স থেকে ফেচ, ক্যাশে সেট। সাধারণত সবচেয়ে জনপ্রিয়।
- **Write-through**: রাইটে ক্যাশ + সোর্স আপডেট; রিড তৎক্ষণাৎ ফ্রেশ।
- **Write-back (write-behind)**: আগে ক্যাশে লিখে পরে সোর্স ফ্লাশ; রিস্ক বেশি।
- **Read-through**: অ্যাপ ক্যাশের মাধ্যমে রিড; ক্যাশ নিজে সোর্স ফেচ করে।

---

### ইনভ্যালিডেশন

- TTL/Expiry: সময় শেষ হলে অটো ইনভ্যালিডেট।
- Event/Message ভিত্তিক ইনভ্যালিডেশন (pub/sub)।
- Key versioning/Namespacing; `user:123:v2`.
- Cache stampede এড়াতে: jitter সহ TTL, single flight/locking।

---

### কী ডিজাইন

- স্টেবল/ইউনিক: রিকোয়েস্ট শেপ প্রতিফলিত (e.g., `product:list:search=burger|page=1`).
- সাইজ সীমা/এনকোডিং; হট কী এড়াতে শার্ডিং/প্রিফিক্স।

---

### সামঞ্জস্যতা (Consistency)

- স্টেল রিড সহ্যযোগ্য কিনা নির্ধারণ করুন; TTL/ইভেন্ট-ড্রিভেন ইনভ্যালিডেশনে ব্যালেন্স।
- স্ট্রং কনসিস্টেন্সি লাগলে write-through/short TTL বা no-cache।

---

### অবজারভেবিলিটি

- Hit ratio, evictions, memory usage, p95/p99 latency, keyspace স্ক্যান।
- কোল্ড স্টার্ট/স্ট্যাম্পিড ডিটেকশন অ্যালার্ট।

---

### উদাহরণ (Redis, Node.js pseudo)

```
const key = `product:list:${search}|${page}`;
let cached = await redis.get(key);
if (!cached) {
  const data = await db.fetchProducts(search, page);
  await redis.set(key, JSON.stringify(data), 'EX', ttlSeconds);
  cached = JSON.stringify(data);
}
return JSON.parse(cached);
```

---

### HTTP ক্যাশিং

- `Cache-Control`: `max-age`, `s-maxage`, `stale-while-revalidate`, `stale-if-error`।
- `ETag`/`If-None-Match`, `Last-Modified`/`If-Modified-Since`।
- CDN রুলস: পাথ/হেডার/কুয়েরি-স্ট্রিং ভিত্তিক কিভাবে ক্যাশ হবে।

---

### বেস্ট প্র্যাকটিস

- ক্যাশিং আগে মাপুন (প্রোফাইল), পরে প্রয়োগ করুন; হট-পাথ আগে।
- যথাযথ TTL; কনসিস্টেন্সি রিকোয়ারমেন্ট স্পষ্ট করুন।
- ইনভ্যালিডেশন স্ট্র্যাটেজি পরিকল্পিত রাখুন; ইভেন্ট-ড্রিভেন হলে সঠিক টপিক।
- ফেইলওভার: ক্যাশ-ডাউন হলে সোর্স থ্রোটলিং/রেট-লিমিটিং।
- সিকিউরিটি: সেনসিটিভ ডেটা ক্যাশ না করা/এনক্রিপ্টেড/পার-ইউজার কী।

---

### সারসংক্ষেপ

সঠিক স্তরে সঠিক স্ট্র্যাটেজি দিয়ে ক্যাশিং করলে লেটেন্সি কমে ও স্কেল বাড়ে। মূল চ্যালেঞ্জ ইনভ্যালিডেশন—TTL, ইভেন্ট ও কী-ভার্সনিং মিলিয়ে নির্ভরযোগ্যতা বজায় রাখুন, এবং হিট-রেশিও/লেটেন্সি নিয়মিত মনিটর করুন।


