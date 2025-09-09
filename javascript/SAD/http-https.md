## HTTP / HTTPS — সিস্টেম ডিজাইন দৃষ্টিকোণ

HTTP (HyperText Transfer Protocol) হলো ক্লায়েন্ট-সার্ভার যোগাযোগের অ্যাপ্লিকেশন লেয়ার প্রোটোকল। HTTPS হলো HTTP + TLS (এনক্রিপশন/অথেনটিকেশন/ইন্টিগ্রিটি)।

---

### HTTP ভার্সনসমূহ

- **HTTP/1.1**: Persisted connections, pipelining (কম ব্যবহৃত), Head-of-line blocking সমস্যা।
- **HTTP/2**: এক কানেকশনে মাল্টিপ্লেক্সিং, হেডার কমপ্রেশন (HPACK), সার্ভার পুশ (এখন ডিপ্রিকেটেড ট্রেন্ড)।
- **HTTP/3 (QUIC)**: UDP-ভিত্তিক, হেড-অফ-লাইন ব্লকিং কম, দ্রুত হ্যান্ডশেক, ভালো মোবাইল রিকভারি।

---

### Request/Response স্ট্রাকচার

- **Method**: GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD।
- **Status Codes**: 1xx (Informational), 2xx (Success), 3xx (Redirect), 4xx (Client Error), 5xx (Server Error)।
- **Headers**: `Content-Type`, `Accept`, `Authorization`, `Cache-Control`, `User-Agent`, `X-Forwarded-*`।
- **Body**: JSON/Form/Multipart/Binary।

---

### HTTPS (TLS) কী দেয়

- **Confidentiality**: ডেটা এনক্রিপ্টেড (eavesdropping প্রতিরোধ)।
- **Integrity**: ডেটা টেম্পারিং ধরা পড়ে।
- **Authentication**: সার্ভারের পরিচয় সার্টিফিকেট দিয়ে যাচাই।

TLS হ্যান্ডশেক শেষে সিমেট্রিক কী সেটআপ হয়; এরপর ডেটা ফাস্ট পথে এনক্রিপ্টেড থাকে। TLS 1.3 হ্যান্ডশেক দ্রুততর এবং আধুনিক সাইফার ব্যবহার করে।

---

### সাধারণ ফ্লো (HTTPS)

1. ক্লায়েন্ট `https://api.example.com` কল করে।
2. DNS রেজলভ → IP।
3. TCP (HTTP/1.1/2) বা QUIC (HTTP/3) কানেকশন স্থাপন।
4. TLS হ্যান্ডশেক: সার্ভার সার্টিফিকেট ভেরিফাই, কী এক্সচেঞ্জ।
5. HTTP রিকোয়েস্ট/রেসপন্স এক্সচেঞ্জ; হেডার/বডি; ক্যাশিং/কমপ্রেশন প্রযোজ্য।

---

### সিকিউরিটি বেস্ট প্র্যাকটিস

- TLS 1.2+ (পছন্দ: TLS 1.3), শক্তিশালী সাইফার স্যুট।
- HSTS সক্রিয় করুন, OCSP stapling, Perfect Forward Secrecy (PFS)।
- `Secure`, `HttpOnly`, `SameSite` কুকি সেটিংস।
- `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY/SAMEORIGIN`, `Content-Security-Policy`।
- সার্টিফিকেট অটো-রিনিউ (Let’s Encrypt/ACME) ও মনিটরিং।

---

### পারফরম্যান্স/ক্যাশিং

- HTTP/2/3 ব্যবহার, কানেকশন রিইউজ, কিপ-অলাইভ।
- `Cache-Control` (`max-age`, `s-maxage`, `stale-while-revalidate`), `ETag`/`Last-Modified`।
- Gzip/Brotli কমপ্রেশন, `Accept-Encoding` হ্যান্ডলিং।
- CDN/Edge ক্যাশিং; ইমেজ/স্ট্যাটিক অ্যাসেট ভার্সনিং।

---

### CORS (Cross-Origin Resource Sharing)

- ব্রাউজার সিকিউরিটি মডেল অনুযায়ী ক্রস-অরিজিন রিকোয়েস্ট নিয়ন্ত্রণ করে।
- হেডার: `Access-Control-Allow-Origin`, `Allow-Methods`, `Allow-Headers`, `Allow-Credentials`।
- প্র্যাকটিস: ন্যারো অরিজিন/হেডার/মেথড; প্রিফ্লাইট ক্যাশিং টিউন।

---

### উদাহরণ (cURL)

```
curl -i \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Accept: application/json" \
  https://api.example.com/v1/products?search=burger
```

---

### সারসংক্ষেপ

HTTP অ্যাপ-লেভেল কমিউনিকেশন স্ট্যান্ডার্ড, আর HTTPS এটি সিকিউর করে। আধুনিক সিস্টেমে HTTP/2/3, সঠিক ক্যাশিং, শক্ত TLS কনফিগ, এবং সেফ CORS নীতিই পারফরম্যান্স ও নিরাপত্তার ভিত্তি।


