# BHARAT SPORTS GIFT — MASTER ARCHITECTURE & AI HANDOVER BLUEPRINT

## 1. CRITICAL RULES FOR ANY AI EDITING THIS PROJECT
1. **NEVER rewrite from scratch:** Always modify my existing `index.html`, `manifest.json`, and `sw.js` that I paste with this guide. Preserve all 26 existing features intact unless I explicitly ask to remove one.
2. **Single-File Architecture:** Keep all HTML, CSS, and vanilla JavaScript inside one self-contained `index.html` file with zero external JS/CSS libraries.
3. **Mobile Copy-Paste Safety:**
   - Never put raw `"https://..."` inside JavaScript strings—always construct URLs dynamically using `var SL = String.fromCharCode(47);` (e.g., `"https:" + SL + SL + ...`) so mobile parsers never corrupt links.
   - Write full, clean, readable code (never compress/minify into unreadable single lines).
   - If the updated `index.html` is over 10,000 characters, split it cleanly into numbered parts (`PART 1 OF 3`, `PART 2 OF 3`, etc.) with zero extra commentary so mobile apps never truncate the code box.
4. **Excluded Features (Do NOT Add Unless Asked):** Do NOT add GST invoice fields and do NOT add UPI / GPay / PhonePe payment scanners.

## 2. BUSINESS & LIVE INFRASTRUCTURE
- **Shop Name:** BHARAT SPORTS GIFT (also searched as Bharat Sport Gift)
- **Handled By:** Jomta Ram & Mangilal (Owner & Developer: Rajesh)
- **Location:** Tiruchirappalli (Trichy), Tamil Nadu, India
- **Live Website / PWA URL:** https://github.io
- **GitHub Repository:** `Rajesh4077-India/bharatsportgift` (Public, branch: `main`, local folder: `E:\BharatSportGift`)
- **Repo Files:** `index.html`, `manifest.json`, `sw.js`, `robots.txt`, `sitemap.xml`, `PROJECT_GUIDE.md`
- **Firebase Realtime Database:** `https://firebasedatabase.app` (Pure REST `fetch` HTTP `PUT` on save/order submit, `GET` every 15 seconds to `/store.json`).
- **WhatsApp & Call Number:** `+91 9486908837` (stored as `919486908837`)
- **Owner Control Dashboard PIN:** `161980`
- **Wholesale Rules & Hours:**
  - Minimum Order: `10` pieces (Mix & Match across products allowed)
  - Policy: `100% Genuine Wholesale Stock • No Warranty • No Return • No Exchange`
  - Dispatch: `Lorry Parcel & Local Dispatch`
  - Shop Hours: Mon–Sat `9:30 AM – 10:00 PM`, Sun `9:30 AM – 3:30 PM` (auto-switches live Open/Closed status badge).

## 3. EXISTING 26 FEATURES IN `index.html` (MUST BE PRESERVED)
- **Customer Storefront:**
  1. Sticky header with custom shop logo, "Handled by Jomta Ram & Mangilal", live Open/Closed badge, 1-tap Call (`+91 9486908837`), and Google Maps link.
  2. Live search bar (searches Name, SKU, and Category) + Web Speech API Voice Search (`🎤`) for English, Tamil, and Hindi.
  3. 3-Language switcher (`🌐 EN / தமிழ் / हिं`) translating storefront and checkout labels.
  4. PWA "📲 Install App" button (`beforeinstallprompt` + Android/iPhone install instructions modal).
  5. Dynamic Announcement / Offer banner controlled from Owner Settings.
  6. Wholesale & Trust strips (Minimum 10 pieces, 100% Genuine Stock, No Warranty/Return/Exchange, Lorry Parcel).
  7. Dynamic Category filter chips (`All`, `⭐ Saved`, `🆕 New`, plus product categories) + Price Sort (`Newest`, `₹ Low→High`, `₹ High→Low`).
  8. Product cards with SKU badge, `🆕 NEW` badge, `OUT OF STOCK` overlay, Box/Pack info, ₹ Rate (or "Ask Rate"), `+ Add to Order`, and inline stepper (`−`, input, `+`, `+10`).
  9. Multi-Photo Lightbox (1–10 photos per product) with photo counter badge, thumbnail switcher, Prev/Next buttons, 2.2x tap-to-zoom, and optional YouTube/Shorts demo video link.
  10. 1-tap WhatsApp Product Share (`📤`) and Customer Wishlist (`⭐`).
  11. Floating bottom order bar showing live piece count, remaining pieces needed to reach minimum, and total ₹ amount.
  12. Wholesale Checkout modal enforcing minimum pieces, auto-saving buyer details (Name/Shop, Mobile, Address, Lorry) in `localStorage`, "🔄 Load My Previous Order" button, "📲 Send Order on WhatsApp", and "💬 Ask Bulk Discount Rate on WhatsApp".
  13. Order Confirmation & Copy Text modal with fallback WhatsApp link and 1-tap Copy Order Text.
  14. Customer Star Rating modal (1–5 stars) with live average rating shown in footer.
- **Owner Control Dashboard (PIN: `161980`):**
  15. Add single product with Name, auto/custom SKU, Category (with datalist), Rate ₹, Box/Pack info, Video URL, `🆕 NEW` toggle, and 1–10 photo uploader (auto-resized onto 480x480 white canvas).
  16. Bulk Add multiple products (`Name | Category | Rate` per line).
  17. Search & Filter inventory (`All`, `Out of Stock`, `🆕 New`) + inline ₹ price editor, Stock/Out toggle, New toggle, Duplicate (`📋`), and Delete.
  18. Multi-Photo Manager (`📸`) to set Cover photo, delete individual photos, or add more up to 10.
  19. Category Manager (`🏷️`) to rename any category across all products in 1 tap.
  20. Order Records (`📋`) with live summary cards (Total Orders, Pending, Total Pieces, Total Value ₹).
  21. Order LR / Tracking Number saver + 1-tap "🚚 Send LR Update" to buyer's WhatsApp, plus Successful/Cancelled status buttons.
  22. Printable price-free Warehouse Packing Slip (`📦`) with Order ID, Buyer, Lorry, LR No, SKU, Item Name, and Qty.
  23. 14 one-tap Website Color-Grading Themes (`⚙️`) synced live to all phones via Firebase.
  24. Shop Settings editor (Announcement banner, Shop Logo upload, WhatsApp/Call numbers, Min Order pieces, Owner PIN, Address, Maps URL, Firebase DB URL).
  25. 1-tap JSON Backup download (`📥`).
  26. Printable Counter QR Code Poster (`🖼️`) with live catalog QR code.
