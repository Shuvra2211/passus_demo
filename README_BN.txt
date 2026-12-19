PASSUS ওয়েবসাইট — Premium Product Details Page

এই ZIP-এ আগের Home, Shop, Cart, Checkout, Mobile Menu ও Hero ডিজাইন অক্ষত রেখে Product Popup-এর বদলে আলাদা Premium Product Details Page তৈরি করা হয়েছে।

নতুন Product Page:
১. Product Card বা Global Search থেকে কোনো জুতা নির্বাচন করলে সরাসরি সেই পণ্যের আলাদা পেজ খুলবে; আর Product Popup দেখাবে না।
২. বড় Product Gallery, image transition, photo counter, thumbnail এবং একাধিক ছবি থাকলে Previous/Next slider control আছে।
৩. Product name, category, price, discount, description, stock/pre-order status সুন্দরভাবে সাজানো আছে।
৪. EU shoe size selection, colour swatch selection, Add to Cart এবং Pre-order action আছে।
৫. Product Details ও Customer Reviews-এর আলাদা section আছে। বাস্তব review না থাকলে কোনো fake review দেখায় না।
৬. Related Products section থেকে অন্য পণ্যের আলাদা Product Page খোলা যায়।
৭. Desktop, Tablet এবং Mobile-এর জন্য responsive layout ও subtle entrance/image animation আছে।
৮. আগের Mobile Three-dot menu outside-click, Hero CTA, cart, checkout ও order features অক্ষত রাখা হয়েছে।

গুরুত্বপূর্ণ:
Warrior Khaki, Sage Drift Runner এবং Samba-তে একাধিক colour image, gallery thumbnail ও colour selector যুক্ত আছে। অন্যান্য পণ্যে অতিরিক্ত colour photo বা customer review data না থাকলে পেজে পরিষ্কার placeholder দেখাবে; কোনো ভুয়া রঙ বা review দেখানো হবে না।

পরবর্তীতে প্রতিটি পণ্যের data-তে এভাবে ছবি ও colour যোগ করা যাবে:
gallery: ["assets/photo-front.webp", "assets/photo-side.webp", "assets/photo-back.webp"]
colors: [
  {name:"Black", hex:"#171717", image:"assets/black.webp"},
  {name:"Cream", hex:"#e8d8bd", image:"assets/cream.webp"}
]
reviews: [
  {name:"Customer", rating:5, text:"Verified customer feedback"}
]

Gallery-তে একাধিক ছবি থাকলে slider arrow, swipe (mobile) এবং thumbnail স্বয়ংক্রিয়ভাবে কাজ করবে। Colour image নির্বাচন করলে মূল ছবিও বদলাবে।

ব্যবহার:
১. ZIP extract করুন।
২. index.html এবং assets folder একই folder structure-এ রাখুন।
৩. Website hosting-এ পুরো folder upload করুন; শুধু index.html আলাদা করে upload করবেন না।

- Product card-এর plus icon প্রতিটি ছবির নিচের মাঝখানে align করা হয়েছে।

সর্বশেষ Shop Section আপডেট:
- সব ১২টি প্রোডাক্ট PRE-ORDER হিসেবে সেট করা হয়েছে।
- প্রোডাক্ট কার্ডে PRE-ORDER ব্যাজ দেখাবে।
- সব প্রোডাক্টের অর্ডার ফ্লো Pre-order হিসেবে কাজ করবে।
- Shop-এর জুতার ছবি সম্পূর্ণ দেখানোর জন্য image-fit contain করা হয়েছে।
- Hover করলে জুতার ছবি আর zoom/crop হবে না।


সর্বশেষ আপডেট: সব সেকশনের Scroll Reveal, Hover, Product Card, Button ও Product Details animation-কে Medium-Slow Luxury Motion করা হয়েছে। Reduced-motion accessibility সেটিংস বজায় রাখা হয়েছে।


সর্বশেষ Motion Update (Calm & Smooth):
- অতিরিক্ত floating, spinning, image zoom এবং shine-sweep animation বন্ধ করা হয়েছে।
- Desktop ও Mobile—দুই জায়গাতেই scroll reveal এখন subtle fade + সামান্য upward movement; mobile-এ IntersectionObserver threshold ও delay আলাদা করে responsive করা হয়েছে।
- Hover/tap feedback-এ কেবল হালকা shadow, colour ও ছোট press response রাখা হয়েছে।
- Product image স্থির থাকবে; gallery image change-এ শুধু soft cross-fade থাকবে।
- prefers-reduced-motion চালু থাকলে সব motion বন্ধ থাকবে।

মোবাইল Product Page Context-Aware Back Button (সর্বশেষ):
৯. মোবাইল Product Details Page-এর উপরে ছোট, মিনিমাল Back button আছে; বড় CTA-style বাটন নয়। Desktop/Laptop-এ এটি দেখা যায় না।
১০. Men/Women, Slippers, Sneakers, Crocs বা অন্য কোনো filtered collection থেকে পণ্যে ঢুকলে Back সেই নির্দিষ্ট collection/filter-এই ফিরিয়ে নেয়; All Shop-এ জোর করে পাঠায় না।
১১. Shop-এর category, gender, search ও sort state এবং আগের scroll position সংরক্ষণ করে ফেরত আনার ব্যবস্থা আছে।
১২. Home page-এর featured product থেকে ঢুকলে Back Home page-এর আগের অবস্থানে ফেরে। Home page-এর category card দিয়ে কোনো collection-এ ঢুকে সেখান থেকে product খুললেও Back সেই collection-এ ফেরে।
১৩. Related Product থেকে অন্য Product Page-এ গেলে Back আগের Product Page-এ ফেরে। Browser-এর নিজস্ব Back navigation-ও origin context অনুযায়ী scroll restore করার চেষ্টা করে।
১৪. Product Page সরাসরি link দিয়ে খোলা হলে Back ওই product-এর gender + category অনুযায়ী filtered collection-এ যায়; generic All Shop-এ নয়।
১৫. Navigation context sessionStorage-এ অস্থায়ীভাবে রাখা হয়, যাতে product page reload হলেও Back target বজায় থাকে।

আপডেট: Promo / Offers Banner Image Polish
- Deals section-এর দুইটি banner-এ জুতার ছবি ছোট ও balanced করা হয়েছে।
- object-fit: contain এবং সীমাবদ্ধ image area ব্যবহার করা হয়েছে, যাতে পুরো জুতা দেখা যায়।
- ছবির চারপাশে safe spacing ও soft drop-shadow দেওয়া হয়েছে।
- Desktop hover-এ banner হালকা lift এবং জুতার ছবিতে subtle upward movement হবে।
- Mobile-এ ছবি আরও compact থাকবে; hover নির্ভর নয়, touch feedback থাকবে।
- Reduced-motion preference থাকলে transition বন্ধ থাকবে।

সর্বশেষ আপডেট — Promotional Banner:
- নেভি ব্যানারের সব লেখা অফ-হোয়াইট করা হয়েছে, যাতে নীল ব্যাকগ্রাউন্ডে স্পষ্ট দেখা যায়।
- কোরাল ব্যানারের লেখা স্বাভাবিক অবস্থায় ডার্ক এবং hover/focus-এ Burgundy হয়।
- দুইটি Promo Card hover করলে নিজে আর নড়বে না; শুধু shadow/border ও ভেতরের উপাদানের সূক্ষ্ম পরিবর্তন হবে।
- Samba জুতার ছবিতে হালকা diagonal angle, soft depth shadow এবং hover-এ মৃদু lift যোগ করা হয়েছে।
- Slipper ছবিতেও restrained angle ও shadow রাখা হয়েছে।
- Touch screen-এ কোনো hover jump নেই।


সর্বশেষ FIND YOUR FIT Category Image Update:
- Clogs / Crocs card-এ নতুন ivory sculpted Crocs-style জুতার ছবি বসানো হয়েছে।
- Crocs, Slippers, Sneakers ও Heels category card-এর product cut-out ছবিতে soft studio drop-shadow যোগ করা হয়েছে।
- ব্যবহারকারীর দেওয়া Khaki Warrior জুতার ছবিসহ নতুন Shoes category card Sneakers-এর পাশে যোগ করা হয়েছে; এটি Shop-এর সব shoe collection-এ নিয়ে যায়।
- এখন FIND YOUR FIT সেকশনে মোট পাঁচটি category card আছে; desktop-এ পাঁচটি card এক সারিতে এবং mobile-এ দুই কলামে responsive layout-এ দেখা যাবে।
- Crocs ও Shoes image-এ আলাদা positioning ও subtle angle দেওয়া হয়েছে, যাতে ছবিগুলো card-এর মধ্যে সুন্দরভাবে বসে।
- ভবিষ্যতে category card-এর ছবি নিজে বদলানোর জন্য CATEGORY_IMAGE_CHANGE_GUIDE_BN.txt ফাইল দেওয়া হয়েছে।


সর্বশেষ Home Featured Banner / Blue Samba Update:
- Hero banner-এর পুরোনো কালো Samba ছবির বদলে ব্যবহারকারীর দেওয়া navy-blue Samba transparent image বসানো হয়েছে।
- ছবির transparent margin trim করে asset-টি optimized করা হয়েছে।
- Desktop, tablet ও mobile-এ object-fit: contain এবং সীমাবদ্ধ image area ব্যবহার করা হয়েছে, যাতে জুতার কোনো অংশ banner-এর বাইরে না যায় বা কেটে না যায়।
- ছবিতে soft depth shadow এবং ধীর, সূক্ষ্ম floating animation যোগ করা হয়েছে।
- Desktop hover-এ banner স্থির থাকবে; শুধু জুতার ছবিতে subtle lift/angle response হবে।
- prefers-reduced-motion সেটিংস সম্মান করা হয়েছে।
- ভবিষ্যতে ছবি বদলানোর path: assets/men_samba_blue.webp (CATEGORY_IMAGE_CHANGE_GUIDE_BN.txt-এ নির্দেশনা আছে)।


HOME PAGE — OUR CURRENT FAVOURITES
এই সেকশনে এখন ৮টি curated product আছে: ৩ Sneakers, ১ Crocs, ১ Slippers, ৩ Heels।
দুটি নতুন Heel image concept/demo হিসেবে যোগ করা হয়েছে। এগুলোর দাম PRICE ON REQUEST রাখা হয়েছে, তাই নিশ্চিত দাম না দেওয়া পর্যন্ত checkout/pre-order price দেখাবে না। বাস্তব পণ্যের ছবি ও দাম পেলে assets ফোল্ডার এবং product data-তে বদলে দিন।


সর্বশেষ আপডেট — Warrior Sneaker Promo Banner:
- Deals section-এর প্রথম Coral/Peach banner-এ আগের Samba ছবির জায়গায় ব্যবহারকারীর দেওয়া সাদা-কালো Warrior sneaker বসানো হয়েছে।
- মূল ছবির অতিরিক্ত transparent margin trim করে নতুন asset `assets/warrior_white_black_offer.webp` যোগ করা হয়েছে।
- Desktop/Laptop-এ জুতার visual scale আগের Samba-র কাছাকাছি রাখা হয়েছে; ছবিটি সম্পূর্ণ দেখা যাবে এবং card-এর লেখা/CTA-র জায়গা অক্ষত থাকবে।
- Mobile-এ আলাদা compact sizing ও positioning রাখা হয়েছে, যাতে জুতা, লেখা এবং বাটনের মধ্যে ভারসাম্য থাকে।
- দ্বিতীয় Navy / Pre-order banner এবং অন্য product/category image অপরিবর্তিত রাখা হয়েছে।

সর্বশেষ আপডেট — Sage Drift Runner (৪ ডিসেম্বর ২০২৬):
- Our Current Favourites-এর দ্বিতীয় কার্ডে Classic Samba-এর জায়গায় ব্যবহারকারীর দেওয়া sage/olive PASSUS sneaker বসানো হয়েছে।
- নতুন পণ্যের নাম: Sage Drift Runner।
- মূল্য: ৳১,৯৬৯।
- নতুন ছবি: assets/men_sage_drift_runner.webp।
- ছবির আকার পাশের sneakers-এর মতো medium রাখা হয়েছে; desktop, laptop ও mobile-এ সম্পূর্ণ জুতা দেখা যাবে এবং crop হবে না।
- Product Details page-এও একই ছবি, নাম, মূল্য, Sage Green colour option ও size selection যুক্ত আছে।
- অন্য কোনো product, category, Shoes section, review, banner বা website section পরিবর্তন করা হয়নি।


সর্বশেষ আপডেট — Sage Drift Runner Colour Selection (৪ ডিসেম্বর ২০২৬):
- Our Current Favourites-এর Sage Drift Runner কার্ডে শুধু একটি medium-size main product image থাকবে; কার্ডের মধ্যে colour thumbnail বা colour picker দেখানো হবে না।
- Product card-এ ক্লিক করলে আলাদা Product Details Page খুলবে।
- Product Details Page-এর CHOOSE YOUR COLOUR অংশে Sage Green-এর সঙ্গে নতুন Black & White ও Cream — মোট ৩টি colour option থাকবে।
- Colour option নির্বাচন করলে বড় product image সঙ্গে সঙ্গে সেই colour-এ পরিবর্তন হবে।
- Default selected colour: Sage Green (আগের product card-এর ছবি অপরিবর্তিত)।
- Product price: ৳১,৯৬৯; EU size selection ও pre-order flow অপরিবর্তিত।
- Cart/checkout summary-তেও নির্বাচিত colour অনুযায়ী সঠিক shoe image দেখাবে।
- নতুন image assets: assets/men_passus_runner_black_white.webp এবং assets/men_passus_runner_cream.webp।
- অন্য product, section, banner, review বা website layout পরিবর্তন করা হয়নি।

সর্বশেষ আপডেট — Product Gallery Mobile Controls (৪ ডিসেম্বর ২০২৬):
- Product Details Page-এর মূল ছবির বাম ও ডান পাশে স্থায়ী Previous / Next circular button রাখা হয়েছে; Mobile-এ button-এর tap area 44px করা হয়েছে।
- Button চাপলে একটির পর একটি colour image দেখা যাবে এবং শেষ colour থেকে আবার প্রথম colour-এ ফিরে আসবে।
- মূল ছবির নিচে প্রতিটি available colour-এর clickable thumbnail থাকবে; thumbnail চাপলে সরাসরি সেই colour দেখা যাবে।
- Gallery arrow বা thumbnail থেকে colour বদলালে ডান পাশের CHOOSE YOUR COLOUR swatch ও selected colour label-ও একই সঙ্গে update হবে।
- Sage Drift Runner-এর Black & White, Cream ও Sage Green — তিনটি colour-এ একই gallery arrow ও thumbnail control চালু করা হয়েছে।
- Mobile-এ swipe gesture-ও রাখা হয়েছে; vertical page scroll স্বাভাবিক থাকবে এবং thumbnail row আলাদাভাবে horizontal scroll করা যাবে।
- Desktop, Laptop ও Mobile-এ একই gallery interaction থাকবে; product image-এর medium sizing ও অন্যান্য section অপরিবর্তিত।

সর্বশেষ Product Gallery ও Real Review Photo Update:
- Sage Drift Runner-এর Product Details Page-এ Black & White, Cream এবং Sage Green—তিনটি colour image-ই medium thumbnail ও Previous/Next gallery navigation দিয়ে দেখা যাবে।
- Sage Drift Runner-এর মূল gallery shoe image Desktop/Laptop ও Mobile—দুই ভিউতেই আগের তুলনায় সামান্য ছোট, centered এবং arrow button থেকে পরিষ্কার দূরত্বে রাখা হয়েছে।
- Mobile-এ touch-friendly arrow, thumbnail tap এবং horizontal swipe দিয়ে gallery পরিবর্তন করা যাবে।
- Sage Drift Runner-এর Review section-এ ব্যবহারকারীর দেওয়া চারটি real customer photo যোগ করা হয়েছে; কোনো কৃত্রিম review text বা rating যোগ করা হয়নি।
- Review photo grid Desktop/Laptop-এ balanced two-column এবং Mobile-এ responsive two-column layout-এ থাকবে।
- Warrior Khaki-এর আগের review photos ও অন্যান্য product data অপরিবর্তিত রাখা হয়েছে।

আপডেট: Samba Product Page
- Existing Samba Blue Edition product slot-টি এখন “Samba” নামে আপডেট করা হয়েছে।
- মূল্য: ৳2,199 (Pre-order)।
- কালার: Black & White, Grey & White, White & Blue।
- Product details page-এ আগের Warrior Khaki ও Sage Drift Runner-এর মতো gallery arrow, thumbnail, colour selector, size selector, cart/pre-order এবং review section রয়েছে।
- Desktop, laptop ও mobile-এ shoe image medium scale-এ রাখা হয়েছে।
- Samba-এর জন্য প্রকৃত customer review না থাকায় কোনো fake rating/review যোগ করা হয়নি।


সর্বশেষ আপডেট — Samba Navy Blue Variant:
- Samba-এর colour selector-এ নতুন Navy Blue & White colour যোগ করা হয়েছে।
- নতুন ছবিতে Navy Blue upper, White stripes এবং Gum sole-এর আসল cutout ব্যবহার করা হয়েছে; transparent background অক্ষত রাখা হয়েছে।
- নতুন variant-এ ক্লিক করলে main gallery image, thumbnail, arrow navigation এবং mobile swipe একইভাবে কাজ করবে।
- আগের Black & White, Grey & White ও White & Blue variant এবং website-এর অন্যান্য section অপরিবর্তিত রয়েছে।


সর্বশেষ আপডেট — Luna Crochet Slide (৭ ডিসেম্বর ২০২৬):
- আগের Women's / Slippers product “Everyday Slide”-এর জায়গায় নাম দেওয়া হয়েছে “Luna Crochet Slide”; নতুন আলাদা product card তৈরি করা হয়নি।
- মূল্য: ৳১,২৯৯।
- আগের Black colour ও product card-এর black main image অপরিবর্তিত রাখা হয়েছে।
- নতুন Ivory colour যোগ করা হয়েছে; ব্যবহারকারীর দেওয়া cream/white crochet slide image `assets/women_luna_cream_crochet.webp` হিসেবে যুক্ত।
- Product Details Page-এ Black ও Ivory colour selector, gallery thumbnail, previous/next arrow এবং mobile swipe—আগের gallery system অনুযায়ী কাজ করবে।
- প্রোডাক্টটি All Products এবং Women → Slippers—দুই collection-এই থাকবে।
- Desktop/Laptop-এ product image medium এবং centered; Mobile-এ আরও compact রাখা হয়েছে, যাতে gallery arrow button-এর জায়গায় না ঢোকে।
- অন্য product, category, review, banner, cart বা checkout data পরিবর্তন করা হয়নি।


হোমপেজের Floating Shoe Carousel আপডেট:
- Hero Section-এর আগে খালি থাকা artwork-এর মধ্যে ১০টি transparent shoe image যুক্ত হয়েছে।
- প্রতি ৩ সেকেন্ডে স্বয়ংক্রিয়ভাবে মসৃণ slide transition, হালকা floating wave এবং shadow animation।
- নিচে glowing dot, ছোট pause/play control, keyboard arrow navigation ও responsive medium sizing।
- আগের Home, Shop, product details, cart ও checkout অপরিবর্তিত।
- Browser-এ যাচাইয়ের জন্য সম্পূর্ণ ZIP extract করে index.html খুলুন; assets/hero folder-সহ সব ফাইল একই structure-এ রাখুন।
