# သာသနပါလ ပရဟိတစာသင်တိုက် Website — Online တင်ရန် လမ်းညွှန်

## ရွေးချယ်ထားသောပုံစံ
- Hosting: Render Free Web Service
- Domain: Render ပေးသော `*.onrender.com` အခမဲ့ subdomain
- Database: MongoDB Atlas Free Cluster
- User access: User Access Code ဖြင့် စာရင်းစာမျက်နှာများကို ကာကွယ်ထားသည်။
- Admin access: Admin Access Code ဖြင့် Admin စာမျက်နှာများကို ကာကွယ်ထားသည်။

## လက်ရှိအခြေအနေ
ဤ ZIP သည် Deploy စတင်နိုင်ရန် ပြင်ဆင်ထားသော Source Code ဖြစ်သည်။ Website ကို အမှန်တကယ် Public လုပ်ရန် Render နှင့် MongoDB Atlas အကောင့်များကို ပိုင်ရှင်ကိုယ်တိုင် ဖွင့်/ချိတ်ဆက်ပြီး လျှို့ဝှက် Environment Variables ဖြည့်ရပါမည်။ ဒီ ZIP တစ်ခုတည်းဖြင့် Internet ပေါ်သို့ အလိုအလျောက် မတင်နိုင်ပါ။

## အသုံးပြုမည့် Database အမည်

ဤ Build တွင် Database အမည်အသစ်ကို `sasanaparla_school_db` ဟု သတ်မှတ်ထားသည်။ Atlas Connection String ၏ database name အပိုင်းတွင်လည်း ဤအမည်ကို ထည့်ပါ။ ဥပမာ `mongodb+srv://USER:PASSWORD@CLUSTER.mongodb.net/sasanaparla_school_db?retryWrites=true&w=majority`။ `USER`, `PASSWORD`, `CLUSTER` ကို မိမိ Atlas အချက်အလက်ဖြင့် အစားထိုးပါ။ Password ကို GitHub သို့မဟုတ် Chat ထဲ မတင်ပါနှင့်။

## အဆင့် ၁ — MongoDB Atlas
1. https://www.mongodb.com/atlas/database တွင် အကောင့်ဖွင့်ပါ။
2. Free Cluster တစ်ခု ဖန်တီးပါ။
3. Database User တစ်ခုအတွက် ခိုင်မာသော Password သတ်မှတ်ပါ။
4. Network Access တွင် Render မှ ချိတ်ဆက်နိုင်ရန် လိုအပ်သည့် IP access ကို သတ်မှတ်ပါ။ စမ်းသပ်မှုအတွက် `0.0.0.0/0` သုံးပါက Database password ကို အလွန်ခိုင်မာစွာထားပြီး အခြားသူနှင့် မမျှဝေပါနှင့်။
5. Connect > Drivers မှ MongoDB connection string ကို ကူးယူပါ။ `MONGODB_URI` အဖြစ် အသုံးပြုပါ။ Password ထဲတွင် `@`, `#`, `%` စသည်ပါလျှင် URL encoding လုပ်ရန် လိုနိုင်သည်။

## အဆင့် ၂ — GitHub သို့ Source တင်ရန်
1. GitHub တွင် Private Repository အသစ်တစ်ခု ဖန်တီးပါ။
2. ZIP ကို Extract လုပ်ပြီး Project ဖိုင်များကို Repository သို့ Upload လုပ်ပါ။
3. `.env` ဖိုင်၊ Password၊ Database URI၊ Access Code များကို GitHub သို့ မတင်ပါနှင့်။ `.gitignore` ထဲတွင် `.env` ပါဝင်သည်။

## အဆင့် ၃ — Render Deploy
1. https://render.com တွင် အကောင့်ဖွင့်ပါ။
2. GitHub ကို Render နှင့် ချိတ်ဆက်ပါ။
3. New > Blueprint မှ Repository ကို ရွေးပါ။ `render.yaml` ကို ဖတ်ပြီး Web Service ဖန်တီးပါ။
4. `MONGODB_URI`, `ADMIN_ACCESS_CODE`, `USER_ACCESS_CODE` ကို Render Environment ထဲတွင် ဖြည့်ပါ။ `SESSION_SECRET` ကို Render က အလိုအလျောက် ထုတ်ပေးရန် Blueprint သတ်မှတ်ထားသည်။
5. Deploy အောင်မြင်လျှင် Render ပေးသော `https://...onrender.com` Link ကို အသုံးပြုနိုင်ပါသည်။

## အရေးကြီးသော သတိပြုရန်
- Render Free Web Service သည် ၁၅ မိနစ် အသုံးမပြုပါက အိပ်သွားနိုင်ပြီး နောက်တစ်ကြိမ်ဖွင့်ရာတွင် တစ်မိနစ်ခန့် စောင့်ရနိုင်သည်။
- Render Free Web Service ၏ Local Disk သည် ယာယီဖြစ်သည်။ Server ပြန်စ/ပြန်တင်သည့်အခါ `public/uploads` ထဲသို့ Website အသုံးပြုနေစဉ် တင်ထားသော ပုံ/ဗီဒီယိုများ ပျောက်နိုင်သည်။ ထို့ကြောင့် Public အသုံးမပြုမီ Upload များကို Cloudinary သို့မဟုတ် Persistent Storage ဝန်ဆောင်မှုသို့ ပြောင်းရန် လိုအပ်သည်။
- လက်ရှိ Session Store သည် Express ၏ မူလ Memory Store ဖြစ်သောကြောင့် Server ပြန်စလျှင် Login Session များ ပြတ်နိုင်သည်။ လူအများအသုံးပြုမည့် Production အတွက် MongoDB Session Store သို့ ပြောင်းရန် အကြံပြုသည်။
- MongoDB Atlas Free Cluster တွင် Storage နှင့် လုပ်ဆောင်နိုင်မှု ကန့်သတ်ချက်များရှိသည်။ အရေးကြီးစာရင်းများကို ပုံမှန် Backup ထားပါ။
- အခမဲ့ Hosting သည် စမ်းသပ်/အသုံးပြုမှုနည်းသော Website အတွက်သာ သင့်တော်သည်။ ကျောင်း၏ အရေးကြီးစာရင်းများကို အမြဲတမ်းရရှိနိုင်ရန် လိုအပ်ပါက Paid Hosting နှင့် Backup ကို စဉ်းစားပါ။
- Admin Access Code နှင့် User Access Code ကို တစ်ခုနှင့်တစ်ခု မတူစေဘဲ ခိုင်မာသောကုဒ်များ သုံးပါ။ Chat ထဲတွင် Password/Secret မပို့ပါနှင့်။

## Local စမ်းသပ်ရန်
```bash
npm ci
cp .env.example .env
# .env ထဲက တန်ဖိုးများကို မိမိစက်အတွက် ပြင်ပါ
npm start
```

Browser: `http://localhost:3000`
