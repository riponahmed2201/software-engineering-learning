## Database Indexing — দ্রুত কুয়েরির চাবিকাঠি (Bangla)

ইন্ডেক্স হলো ডেটা-স্ট্রাকচার (সাধারণত B-Tree/Hash) যা টেবিল স্ক্যান না করে দ্রুত সারি খুঁজতে সাহায্য করে। সঠিক ইন্ডেক্সিং কুয়েরি লেটেন্সি ব্যাপকভাবে কমায়, তবে রাইট-ওভারহেড/স্টোরেজ খরচ বাড়াতে পারে।

---

### কেন ইন্ডেক্স দরকার

- ফিল্টার/সার্চ (`WHERE`, `JOIN`, `ON`, `ORDER BY`) দ্রুত করা
- কার্ডিনালিটি বেশি এমন কলামে সুবিধা (বিভিন্ন ভ্যালু বেশি)
- কভারিং ইন্ডেক্স হলে টেবিল টাচ না করেই ফলাফল দেওয়া যায়

---

### কমন ইন্ডেক্স টাইপ

- B-Tree (ডিফল্ট): রেঞ্জ/সোর্ট কুয়েরিতে সেরা
- Hash: এক্সাক্ট ম্যাচ (Postgres-এ সীমিত ব্যবহার)
- GIN/GiST (Postgres): JSONB/Array/Full-text/Geospatial
- Bitmap/BRIN (Postgres): বড় টেবিল, ন্যাচারাল অর্ডারড কলাম

---

### বেসিক গাইডলাইন

- `WHERE` ক্লজে ঘন ঘন ব্যবহৃত কলাম ইন্ডেক্স করুন
- JOIN-এ ব্যবহৃত ফরেন কী-তে ইন্ডেক্স দিন
- `ORDER BY` + `LIMIT` কম্বোতে ইন্ডেক্স সিলেক্টিভিটি বাড়ায়
- কম্পোজিট ইন্ডেক্সে কলাম অর্ডার গুরুত্বপূর্ণ: সর্বাধিক সিলেক্টিভ আগে
- ওভার-ইন্ডেক্সিং এড়ান: প্রতিটি ইন্ডেক্স রাইট কস্ট বাড়ায়

---

### কভারিং ইন্ডেক্স (Covering Index)

যখন প্রয়োজনীয় সব কলাম ইন্ডেক্সে থাকে, তখন টেবিল লুকআপ লাগে না।

উদাহরণ (Postgres):

```
CREATE INDEX idx_products_name_price ON products (name, price);

-- Query: শুধুমাত্র name, price সিলেক্ট করলে টেবিল টাচ না করেই সার্ভ করা সম্ভব
SELECT name, price FROM products WHERE name ILIKE 'burger%' ORDER BY price LIMIT 20;
```

---

### পার্শিয়াল ইন্ডেক্স (Partial Index)

সাবসেট ডেটায় ইন্ডেক্স—স্টোরেজ/মেইনটেন্যান্স কমে।

```
CREATE INDEX idx_orders_open ON orders (customer_id)
  WHERE status = 'OPEN';
```

---

### এক্সপ্রেশন ইন্ডেক্স

কম্পিউটেড/লোয়ারকেস/ফাংশন-ভিত্তিক সার্চ দ্রুত করা।

```
CREATE INDEX idx_users_email_lower ON users (lower(email));
-- WHERE lower(email) = lower($1)
```

---

### JSON/Full-text (Postgres)

```
-- JSONB key lookup
CREATE INDEX idx_docs_data ON docs USING GIN (data jsonb_path_ops);

-- Full-text search
CREATE INDEX idx_posts_tsv ON posts USING GIN (to_tsvector('english', title || ' ' || content));
```

---

### Explain/Analyze দিয়ে যাচাই

```
EXPLAIN ANALYZE
SELECT id, name FROM products WHERE name ILIKE 'burger%' ORDER BY created_at DESC LIMIT 20;
```

প্ল্যান দেখুন: Seq Scan নাকি Index Scan/Index Only Scan; বাফার/টাইমিং; সিলেক্টিভিটি।

---

### অ্যান্টি-প্যাটার্ন

- নিম্ন কার্ডিনালিটি (e.g., status with few values) তে একক ইন্ডেক্স
- সব কলামে ইন্ডেক্স দেওয়া (রাইট কস্ট/স্টোরেজ বিস্ফোরণ)
- `LIKE '%term'` প্রিফিক্স ছাড়া সার্চে B-Tree কাজে লাগে না (Trigram/FTS দরকার)

---

### মেইনটেন্যান্স

- ভ্যাকিউম/রিইনডেক্স (Postgres), অ্যানালাইজ স্ট্যাটস আপডেট
- বোরো/স্টাল ইন্ডেক্স ড্রপ করুন; ইন্ডেক্স-ইউসেজ মনিটর করুন

---

### সারসংক্ষেপ

ইন্ডেক্স কুয়েরি দ্রুত করে কিন্তু রাইট/স্টোরেজ কস্ট যোগ করে। ইউজকেস-ভিত্তিক সিলেক্টিভ কলামে সঠিক টাইপের ইন্ডেক্স, পার্শিয়াল/কভারিং/এক্সপ্রেশন ইন্ডেক্স প্রয়োগ এবং `EXPLAIN ANALYZE` দিয়ে যাচাই—এইগুলোই কার্যকর ইন্ডেক্সিং কৌশল।


