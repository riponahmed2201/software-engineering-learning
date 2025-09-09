## Proxy ও Reverse Proxy — সিস্টেম ডিজাইনে ভূমিকা

Proxy সাধারণত ক্লায়েন্ট-সাইডে ট্র্যাফিককে মধ্যস্থতাকারীর মাধ্যমে সার্ভারে পাঠায়; Reverse Proxy সার্ভার-সাইডে থেকে ইনকামিং ট্র্যাফিক গ্রহণ করে ব্যাকএন্ড সার্ভারগুলোতে ফরওয়ার্ড করে। দুটোই নিরাপত্তা, স্কেলিং, ক্যাশিং ও অবজারভেবিলিটির জন্য গুরুত্বপূর্ণ।

---

### পার্থক্য এক নজরে

- **Forward/Client Proxy**: ক্লায়েন্ট → প্রোক্সি → ইন্টারনেট।
  - ব্যবহার: কনটেন্ট ফিল্টারিং, কোম্পানি নেটওয়ার্ক পলিসি, আউটবাউন্ড IP ফিক্সড করা, অ্যানোনিমিটি।
  - উদাহরণ: Squid Proxy, Zscaler।

- **Reverse Proxy**: ইন্টারনেট/ক্লায়েন্ট → রিভার্স প্রোক্সি → ব্যাকএন্ড সার্ভার।
  - ব্যবহার: লোড-ব্যালেন্সিং, SSL টার্মিনেশন, ক্যাশিং, রাউটিং, রেট লিমিটিং, ওয়েব অ্যাপ ফায়ারওয়াল।
  - উদাহরণ: Nginx, HAProxy, Envoy, AWS ALB/NGW, Traefik।

---

### বাস্তব দৃশ্য (E-commerce)

`api.shop.com` → Reverse Proxy (Nginx/ALB) → App servers (Private IP) → DB।

- SSL টার্মিনেশন রিভার্স প্রোক্সিতে; ব্যাকএন্ডে HTTP।
- হেলথ চেক + লোড-ব্যালেন্সিং (Round Robin/Least Connections)।
- রেট লিমিটিং/থ্রোটলিং ও আইপি অ্যালাউলিস্ট।

---

### সাধারণ কনফিগ (Nginx — Reverse Proxy)

```
http {
  upstream app_backend {
    server 10.0.1.10:3000 max_fails=3 fail_timeout=10s;
    server 10.0.1.11:3000 max_fails=3 fail_timeout=10s;
  }

  server {
    listen 80;
    server_name api.shop.com;

    # Real client IP behind CDN/Proxy
    real_ip_header X-Forwarded-For;
    set_real_ip_from 103.21.244.0/22; # উদাহরণ: Cloudflare
    real_ip_recursive on;

    location / {
      proxy_pass http://app_backend;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_read_timeout 60s;
    }
  }
}
```

---

### রিভার্স প্রোক্সির সুবিধা

- **সিকিউরিটি**: ব্যাকএন্ড সার্ভার হাইড, WAF, রেট লিমিটিং, IP allowlist।
- **পারফরম্যান্স**: ক্যাশিং, কমপ্রেশন, কিপ-অলাইভ, কানেকশন পুলিং।
- **স্কেলিং**: লোড-ব্যালেন্সিং, হেলথ চেক, ব্লু-গ্রিন/ক্যানারি রুট।
- **অবজারভেবিলিটি**: অ্যাক্সেস লগ, মেট্রিক্স, ট্রেস হেডার প্রোপাগেশন।

---

### Forward Proxy উদাহরণ (আউটবাউন্ড ফিক্সড IP)

কোনো কর্পোরেট নেটওয়ার্ক থেকে ইন্টারনেটে কল গেলে সব ট্র্যাফিক ফরওয়ার্ড প্রোক্সির মাধ্যমে যায়, ফলে এক্সটারনাল সার্ভিস (যেমন পেমেন্ট গেটওয়ে) একটাই ইগ্রেস IP হোয়াইটলিস্ট করতে পারে।

---

### API Gateway বনাম Reverse Proxy

- Reverse Proxy মূলত L4/L7 রাউটিং, LB, TLS, বেসিক ফিচার।
- API Gateway (Kong/Apigee/Zuul/Express Gateway) যোগ করে Auth, Rate Limit, Quota, Transformations, Analytics, Developer Portal ইত্যাদি।
- অনেক সময় গেটওয়ের আন্ডার-দ্য-হুডে রিভার্স প্রোক্সি (Nginx/Envoy) ব্যবহৃত হয়।

---

### বেস্ট প্র্যাকটিস

- TLS 1.2+/HTTP/2 সক্ষম করুন, HSTS ব্যবহার করুন।
- `X-Forwarded-Proto/Host/For` সঠিকভাবে সেট/ট্রাস্ট কনফিগার করুন।
- হেলথ চেক + টাইমআউট/রিট্রাই/সার্কিট ব্রেকার ঠিক করুন।
- স্ট্যাটিক অ্যাসেট CDN-এ অফলোড করুন; ডাইনামিক ট্র্যাফিক রিভার্স প্রোক্সিতে।
- রেট লিমিটিং ও WAF রুলস সক্রিয় রাখুন।

---

### সারসংক্ষেপ

Forward Proxy ক্লায়েন্ট-পক্ষের আউটবাউন্ড কন্ট্রোল/অ্যানোনিমিটিতে উপকারী, আর Reverse Proxy সার্ভার-পক্ষের সিকিউরিটি, স্কেলিং ও পারফরম্যান্সের কেন্দ্রীয় স্তর। আধুনিক সিস্টেমে Reverse Proxy প্রায়শই CDN, API Gateway, এবং সার্ভিস মেশের সাথে মিলেই ব্যবহৃত হয়।


