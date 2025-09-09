## Load Balancers — সিস্টেম ডিজাইনে ভূমিকা (Bangla)

লোড ব্যালেন্সার ক্লায়েন্ট ট্র্যাফিককে একাধিক ব্যাকএন্ড ইনস্ট্যান্সে ভাগ করে থ্রুপুট, অ্যাভেইলিবিলিটি ও রিলায়েবিলিটি বৃদ্ধি করে।

---

### স্তরভিত্তিক ধরন

- **L4 (Transport-level)**: TCP/UDP পোর্ট ও IP ভিত্তিক রাউটিং। দ্রুত/লাইটওয়েট। উদাহরণ: AWS NLB, HAProxy (TCP)।
- **L7 (Application-level)**: HTTP/HTTPS হেডার/পাথ/হোস্টনেম/কুকি দেখে রাউটিং। উদাহরণ: AWS ALB, Nginx, Envoy, Traefik।

---

### রাউটিং অ্যালগরিদম

- Round Robin, Least Connections, Least Response Time, Random, Weighted Round Robin, Consistent Hashing (স্টিকিনেস/শার্ডিংয়ের জন্য)।

---

### হেলথ চেক

- অ্যাক্টিভ হেলথ চেক: নির্দিষ্ট URL/পোর্টে প্রোব; ফেইল হলে নোড আউট।
- প্যাসিভ হেলথ: ব্যাকএন্ডের এরর/টাইমআউট পর্যবেক্ষণ।
- গ্রেসফুল ড্রেইনিং: ডিপ্লয়/স্কেল-ইন সময়ে ট্র্যাফিক ধীরে সরানো।

---

### SSL/TLS Termination

- লোড ব্যালেন্সারে TLS টার্মিনেট করে ব্যাকএন্ডে HTTP; অফলোডিংয়ে CPU সেভ হয়।
- এন্ড-টু-এন্ড এনক্রিপশন চাইলে রি-এনক্রিপশন (TLS passthrough/রিজিওনাল নীতি)।

---

### Sticky Sessions

- কুকি/IP ভিত্তিক; নির্দিষ্ট ইউজারের ট্র্যাফিক একই ব্যাকএন্ডে রুট।
- স্টেটলেস ডিজাইনে সাধারণত এড়ানো ভালো; দরকার হলে সেশন স্টোর (Redis)।

---

### গ্লোবাল বনাম রিজিওনাল

- **গ্লোবাল LB/Anycast**: নিকটস্থ রিজিয়নে রাউটিং (GSLB/DNS-ভিত্তিক বা Anycast IP)।
- **রিজিওনাল LB**: একটি রিজিয়নের ভেতর ট্র্যাফিক ভাগ; জোন-অওয়ার।

---

### সাধারণ আর্কিটেকচার

Client → DNS (Geo/Anycast) → Global LB/CDN → Regional LB (L7) → App instances (AutoScale) → DB/Cache

---

### কনফিগ উদাহরণ (Nginx L7)

```
upstream app_backend {
  server 10.0.1.10:3000 max_fails=3 fail_timeout=10s;
  server 10.0.1.11:3000 max_fails=3 fail_timeout=10s;
}

server {
  listen 443 ssl http2;
  server_name api.shop.com;
  ssl_certificate     /etc/ssl/fullchain.pem;
  ssl_certificate_key /etc/ssl/privkey.pem;

  location / {
    proxy_pass http://app_backend;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

---

### বেস্ট প্র্যাকটিস

- হেলথ চেক/টাইমআউট/রিট্রাই/সার্কিট ব্রেকার টিউন করুন।
- অবজারভেবিলিটি: পুল/কিউ ডেপথ, p95/p99, এরর রেট, 5xx স্পাইক অ্যালার্ট।
- ক্যানারি/ব্লু-গ্রিন রিলিজ, ওয়েটেড রাউটিং।
- সিকিউরিটি: TLS 1.2+/HSTS, WAF, রেট লিমিটিং, IP allowlist।
- স্টিকি সেশন এড়িয়ে স্টেট এক্সটার্নালাইজ করুন।

---

### সারসংক্ষেপ

সঠিক স্তর (L4/L7), রাউটিং অ্যালগরিদম, হেলথ চেক ও সিকিউরিটি কনফিগারেশন নির্বাচন করলে লোড ব্যালেন্সার উচ্চ অ্যাভেইলিবিলিটি, স্কেলেবিলিটি ও পারফরম্যান্স নিশ্চিত করে।


