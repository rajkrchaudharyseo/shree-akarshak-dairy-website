# Shree Akarshak Dairy Cooperative Website

Static bilingual (English / नेपाली) website for **Shree Akarshak Dugdha Utpadak Sahakari Sanstha Ltd.** (`Ramdhuni Municipality-8, Poudel Chowk, Dumraha, Sunsari, Koshi Province, Nepal`), configured for zero-build static deployment on **Vercel**.

## Pages Included

- `/` (`index.html`) — Bilingual cooperative homepage, products showcase, order composer, governance & board tables, gallery, corporate clients, and customer feedback
- `/fresh-dairy-products` (`fresh-dairy-products.html`) — Interactive Fresh Dairy Products collection page (Fresh Milk, Curd/Dahi, Paneer, Butter/Ghee, Khuwa) with facet filters, sorting, buying-guide tabs, comparison table, and WhatsApp enquiry list
- `/guides` (`guides.html`) — 22-topic Dairy Cooperative Knowledge Hub directory with category filters and search
- `/blog-dftqc-raw-milk-standards` (`blog-dftqc-raw-milk-standards.html`) — Guide #09: DFTQC Raw Milk Quality Standards in Nepal
- `/blog-value-added-dairy-processing` (`blog-value-added-dairy-processing.html`) — Guide #12: When Should a Primary Dairy Cooperative Move From Raw Milk Collection to Value-Added Processing?

## Deploy to Vercel

This repository is ready for instant zero-config static deployment via `vercel.json` (`cleanUrls: true`, security headers, and immutable asset caching):

1. Go to [vercel.com/new](https://vercel.com/new) and import **`rajkrchaudharyseo/shree-akarshak-dairy-website`**.
2. Keep the default static settings:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** *(leave empty)*
   - **Output Directory:** *(leave empty / `.`)*
3. Click **Deploy**.
