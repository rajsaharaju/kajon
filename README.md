# KajOn ওয়েবসাইট

ফাইলগুলো:
- `index.html` : ল্যান্ডিং পেজ (লেখা আসে `data.json` থেকে)
- `data.json` : সাইটের সব লেখা (সার্ভিস, ধাপ, FAQ, WhatsApp নম্বর ইত্যাদি)
- `admin/index.html` : অ্যাডমিন প্যানেল (`আপনার-সাইট/admin/`)

## ১. GitHub-এ আপলোড
1. github.com-এ নতুন repository খুলুন (যেমন `kajon`), Public রাখুন।
2. "Add file > Upload files" দিয়ে এই ফোল্ডারের সব ফাইল ও `admin` ফোল্ডার আপলোড করুন, তারপর Commit করুন।
3. Settings > Pages > Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)` > Save।
4. ১-২ মিনিট পর সাইট চালু: `https://আপনার-username.github.io/kajon/`

## ২. অ্যাডমিন প্যানেল চালু করা (একবারের কাজ)
1. GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token।
2. Repository access: "Only select repositories" > শুধু `kajon` বাছুন।
3. Permissions > Repository permissions > **Contents: Read and write**। বাকি সব বন্ধ।
4. Token কপি করুন। `আপনার-সাইট/admin/` খুলে "GitHub সংযোগ" ট্যাবে username, repository নাম, branch (`main`) ও token দিন > সংরক্ষণ।

## ৩. রোজকার ব্যবহার
- যেকোনো ট্যাবে লেখা বদলান > "প্রিভিউ" চেপে দেখুন > "সাইটে Publish করুন"।
- ১-২ মিনিট পর সবার জন্য সাইট বদলে যাবে।
- "কাজের লগ" ট্যাব শুধু আপনার ব্রাউজারে থাকে। CSV ডাউনলোড করে রাখুন।

## নিরাপত্তা
- অ্যাডমিন পেজ সবাই খুলতে পারে, কিন্তু Token ছাড়া কেউ সাইট বদলাতে পারে না।
- Token কাউকে দেবেন না। হারালে GitHub থেকে Token মুছে নতুন বানান।
- গ্রাহকের নাম বা নম্বর `data.json`-এ লিখবেন না, কারণ ওটা সবার দেখার মতো ফাইল।
