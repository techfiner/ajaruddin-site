AJARUDDIN MONDAL WEBSITE: SETUP (একবারই করতে হবে, সম্পূর্ণ ফ্রি)

১. github.com এ ফ্রি অ্যাকাউন্ট খুলুন (আপনার নামে, যেমন ajaruddin)।
২. New repository বানান। নাম: ajaruddin-site। Public রাখুন। Create করুন।
৩. "uploading an existing file" চাপুন। এই ZIP এর ভেতরের সব ফাইল আর img ফোল্ডার আপলোড করুন। Commit করুন।
৪. Settings > Pages। Source: Deploy from a branch। Branch: main, folder: / (root)। Save।
   ১-২ মিনিট পর সাইট চালু হবে: https://আপনার-ইউজারনেম.github.io/ajaruddin-site/
৫. কন্ট্রোল প্যানেলের টোকেন বানান:
   GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token।
   Repository access: Only select repositories > ajaruddin-site।
   Permissions > Contents: Read and write। Generate করুন, টোকেনটা কপি করে রাখুন।
   টোকেন কাউকে দেবেন না। এটাই আপনার কন্ট্রোল প্যানেলের চাবি।
৬. কন্ট্রোল প্যানেল খুলুন: সাইটের লিংকের শেষে /admin.html দিন।
   Repository: আপনার-ইউজারনেম/ajaruddin-site, Branch: main, Token: কপি করা টোকেন। Log in।

কন্ট্রোল প্যানেলে যা যা করা যায়:
- নাম, পরিচয়, ইমেইল, ছবি, লোগো বদলানো
- সেকশন চালু বা বন্ধ (ভিডিও, চ্যানেল, About, Shop, সাইনআপ, যোগাযোগ)
- YouTube, Facebook, Instagram, X লিংক
- সংখ্যা (সাবস্ক্রাইবার, ভিউ) বদলানো
- চ্যানেল যোগ, বদল, চালু-বন্ধ
- সেরা ভিডিও: YouTube লিংক দিলে থাম্বনেইল নিজে আসে
- Shop পণ্য: নাম, দাম, ছবি, কেনার লিংক
- নতুন যেকোনো সেকশন যোগ করা (Extra sections)
Save changes চাপলে ১-২ মিনিটে সাইটে বদল আসে।

নোট:
- Email signup: Google Form বা Mailchimp এর লিংক প্যানেলে দিন। খালি থাকলে বাটন আপনাকে ইমেইল পাঠাবে।
- নিজের ডোমেইন কিনলে GitHub Pages এ Custom domain দেওয়া যায়, পরে করা যাবে।
- Facebook লিংক ক্লিক করে একবার দেখে নিন ঠিক প্রোফাইল খুলছে কি না।
- About লেখা নমুনা আছে ([YOUR INTRO]), প্যানেল থেকে নিজের কথা লিখুন।

কম্পিউটারে সরাসরি দেখতে: index.html এ ডবল ক্লিক করুন (ইন্টারনেট চালু থাকলে ফন্ট ঠিক আসবে)। এভাবে দেখলে কন্ট্রোল প্যানেলের বদল দেখা যায় না, কারণ সেটা GitHub এ সেভ হয়।


=== MOBILE E APP HISHEBE INSTALL (PWA) ===
Site online howar por (https link e) Chrome e khulun:
1) Website: link khule Chrome menu (3 dot) > "Add to Home screen" / "Install app" > Install. Home screen e "Ajaruddin" icon asbe.
2) Control Panel: https://YOURNAME.github.io/ajaruddin-site/admin.html khule ekhaneo same vabe "Install app" korun. Icon: "My Panel".
   Panel khule prothombar repo name + token din (ekbar), tarpor save korle site-e live hoye jabe (1-2 minute lage).

=== NOTUN KICHU UPDATE KORAR UPAY ===
- Text, photo, link, product, news, channel: Panel theke koro > Save. Kono file bodlate hobe na.
- Design/code bodlate chaile Claude-ke bolun; notun zip dibe. GitHub repo te "Add file > Upload files" diye puro folder abar upload korun (same name file replace hobe). 1-2 minute pore site update.
- App icon ba install kora app abar install korar dorkar nei; next bar kholle nijei notun version dekhabe.
