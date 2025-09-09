## GraphQL — কোর কনসেপ্ট, উদাহরণ ও বেস্ট প্র্যাকটিস (Bangla)

GraphQL হলো অ্যাপ্লিকেশন API-এর জন্য একটি কুয়েরি ভাষা এবং সার্ভারে রানটাইম, যেখানে ক্লায়েন্ট নিজের প্রয়োজন অনুযায়ী ফিল্ড-লেভেলে ডেটা চায়। এতে ওভার-ফেচ/আন্ডার-ফেচ কমে এবং ক্লায়েন্ট-সাইড ডেভেলপমেন্ট দ্রুত হয়।

---

### কোর কনসেপ্ট

- **Schema**: টাইপ, কুয়েরি, মিউটেশন, সাবস্ক্রিপশন ডিফাইন করে।
- **Query**: রিড অপারেশন।
- **Mutation**: স্টেট-চেঞ্জ (ক্রিয়েট/আপডেট/ডিলিট)।
- **Subscription**: রিয়েল-টাইম আপডেট (WebSocket)।
- **Resolver**: প্রতিটি ফিল্ড রেজলভ করার ফাংশন।
- **DataLoader/Batching**: N+1 কুয়েরি সমস্যা কমায় ব্যাচ/ক্যাশ করে।

---

### স্কিমা উদাহরণ (SDL)

```
type Product {
  id: ID!
  name: String!
  price: Int!
  reviews(limit: Int = 10): [Review!]!
}

type Review {
  user: String!
  rating: Int!
  comment: String
}

type Query {
  products(search: String, page: Int = 1, limit: Int = 20): [Product!]!
  product(id: ID!): Product
}

type Mutation {
  createProduct(name: String!, price: Int!): Product!
}

type Subscription {
  productAdded: Product!
}
```

---

### কুয়েরি/মিউটেশন উদাহরণ

Query:

```
query GetProduct($id: ID!) {
  product(id: $id) {
    id
    name
    price
    reviews(limit: 2) { user rating }
  }
}
```

Mutation:

```
mutation {
  createProduct(name: "Cheese Burger", price: 250) {
    id
    name
  }
}
```

---

### পেজিনেশন প্যাটার্ন

- **Offset/Limit**: সহজ; বড় অফসেটে স্লো।
- **Cursor-based (Relay)**: `edges/node/cursor`, `pageInfo { hasNextPage endCursor }` — স্থিতিশীল ও স্কেলেবল।

---

### সিকিউরিটি/পারফরম্যান্স

- AuthN/AuthZ: কনটেক্সটে ইউজার/স্কোপ; ফিল্ড-লেভেল অথরাইজেশন।
- রেট লিমিটিং, কুয়েরি কমপ্লেক্সিটি/ডেপথ লিমিট।
- Persisted/Whitelisted Queries; introspection only in non-prod or guarded.
- ক্যাশিং: HTTP কেশিং কঠিন; ফিল্ড-লেভেল/অ্যাপ-লেভেল ক্যাশ, CDN with APQ।
- DataLoader ব্যাচিং; N+1 এড়াতে জয়েন/প্রিপেয়ার্ড কুয়েরি।

---

### এরর হ্যান্ডলিং

- GraphQL রেসপন্সে `data` + `errors[]`; পার্শিয়াল ডেটা সম্ভব।
- কাস্টম `extensions.code` (e.g., UNAUTHENTICATED, FORBIDDEN, VALIDATION_FAILED)।

---

### টুলিং/ইকোসিস্টেম

- সার্ভার: Apollo Server, Yoga, Mercurius, Graphene, gqlgen।
- ক্লায়েন্ট: Apollo Client, Relay, urql.
- স্কিমা: SDL, Codegen, Federation (Apollo Federation) মাইক্রোগ্রাফে।

---

### বেস্ট প্র্যাকটিস (চেকলিস্ট)

- পরিষ্কার স্কিমা, ডকস্ট্রিং/ডিপ্রিকেশন নোটিশ।
- কমপ্লেক্সিটি/ডেপথ/টাইমআউট গার্ড।
- DataLoader/বাচিং, ক্যাশিং স্ট্র্যাটেজি।
- ভার্সনিং না করে স্কিমা ইভলভ করুন (নতুন ফিল্ড, ডিপ্রিকেটেড ফিল্ড)।
- অবজারভেবিলিটি: রেজলভার টাইমিং, p95/p99, এরর রেট, ট্রেসিং।

---

### সারসংক্ষেপ

GraphQL ক্লায়েন্টকে প্রয়োজনমতো ডেটা ফেচ করার ক্ষমতা দেয়, ফলে ওভার-ফেচ/আন্ডার-ফেচ কমে। সঠিক স্কিমা, সিকিউরিটি গার্ড, এবং বাচিং/ক্যাশিং প্র্যাকটিস মেনে চললে এটি স্কেলেবল ও ডেভেলপার-ফ্রেন্ডলি সমাধান দেয়।


