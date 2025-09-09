## Blob/Object Storage — বড় ফাইল/অবজেক্ট সংরক্ষণ (Bangla)

Blob/Object storage হলো আনস্ট্রাকচার্ড ডেটা (ইমেজ, ভিডিও, ডকুমেন্ট, ব্যাকআপ) সংরক্ষণের জন্য ডিজাইন করা স্টোরেজ। ফাইলকে "অবজেক্ট" হিসেবে রাখে—ডেটা + মেটাডাটা + ইউনিক কী। উদাহরণ: Amazon S3, Google Cloud Storage, Azure Blob Storage, MinIO।

---

### কেন ব্যবহার করবেন

- বিশাল স্কেল (পেটাবাইট+), উচ্চ ডিউরেবিলিটি (e.g., S3 11 9s), সস্তা স্টোরেজ টিয়ার।
- HTTP/HTTPS API; CDN ইন্টিগ্রেশন; পাবলিক/প্রাইভেট অ্যাক্সেস কন্ট্রোল।
- ভার্সনিং, লাইফসাইকেল পলিসি, ইভেন্ট/নোটিফিকেশন।

---

### কোর কনসেপ্ট

- Bucket/Container: অবজেক্টের লজিকাল নেমস্পেস।
- Object Key: ইউনিক পথ/নাম; প্রিফিক্স-ভিত্তিক লিস্টিং।
- Metadata/Tags: কাস্টম হেডার/ট্যাগিং।
- ACL/Policies: পাবলিক/প্রাইভেট; প্রিসাইন্ড URL।

---

### সাধারণ প্যাটার্ন

- **Direct upload (presigned URL)**: ক্লায়েন্ট সোজা বালতিতে আপলোড করে; অ্যাপ সার্ভার বাইপাস—লোড কমে।
- **Static asset hosting**: CDN সামনে রেখে ইমেজ/CSS/JS সার্ভ।
- **Data lake/backup**: সস্তা টিয়ারে দীর্ঘমেয়াদি সংরক্ষণ।

---

### উদাহরণ (S3 Presigned URL ফ্লো)

1) সার্ভার প্রিসাইন্ড URL তৈরি করে দেয়:

```
POST /v1/uploads
→ { url, fields, expiresIn }
```

2) ক্লায়েন্ট ওই URL-এ ফাইল PUT/POST করে।

3) আপলোড সফল হলে ক্লায়েন্ট সার্ভারকে মেটাডাটা জানায় (filename, key, size, mime)।

---

### কনসিস্টেন্সি/পারফরম্যান্স

- S3-স্টাইল সিস্টেমে এখন অবজেক্ট PUT-এর পরে রিড স্ট্রং কনসিস্টেন্ট; পুরনো সিস্টেমে ইভেনচুয়াল হতে পারে।
- বড় অবজেক্টে মাল্টিপার্ট আপলোড; রিট্রাই-সেফ/রিজিউমেবল।
- কী ডিজাইন: হট-প্রিফিক্স এড়াতে র‍্যান্ডমাইজেশন/হ্যাশ প্রিফিক্স।

---

### নিরাপত্তা

- প্রাইভেট বালতি; অ্যাপ-জেনারেটেড প্রিসাইন্ড URL; সর্বনিম্ন প্রিভিলেজ IAM।
- সার্ভার-সাইড এনক্রিপশন (SSE-S3/KMS) বা ক্লায়েন্ট-সাইড এনক্রিপশন।
- ম্যালওয়্যার স্ক্যান/মাইম-ভ্যালিডেশন; কনটেন্ট-টাইপ সঠিক করুন।

---

### খরচ অপ্টিমাইজেশন

- লাইফসাইকেল রুল: Standard → Infrequent Access → Glacier/Archive।
- অপ্রয়োজনীয় ভার্সন/মাল্টিপার্ট পার্ট ক্লিনআপ।
- আউটবাউন্ড ডেটা (egress) খরচ—CDN/ক্যাশ দিয়ে কমান।

---

### উদাহরণ (Node.js AWS SDK v3 — presign pseudo)

```
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const s3 = new S3Client({ region: 'ap-south-1' });
const command = new PutObjectCommand({ Bucket: 'my-bucket', Key: key, ContentType: mime });
const url = await getSignedUrl(s3, command, { expiresIn: 300 });
return { url };
```

---

### সারসংক্ষেপ

Blob/Object storage স্ট্যাটিক/বড় ফাইলের জন্য টেকসই, সস্তা ও স্কেলেবল সমাধান। Presigned URL, CDN, লাইফসাইকেল রুল ও শক্ত IAM নীতির মাধ্যমে এটি নিরাপদ ও কার্যকরভাবে ব্যবহার করুন।


