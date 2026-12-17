# Code Guide — သာသနပါလ ပရဟိတစာသင်တိုက် Website

## ဒီ Project ကို ဘယ်လိုဖတ်မလဲ

- `server.js` — Backend အဓိကဖိုင်။ Database၊ login၊ data သိမ်း/ဖတ်ခြင်း၊ upload၊ Excel နှင့် URL လမ်းကြောင်းများကို ထိန်းချုပ်သည်။ ဖိုင်အစနှင့် အပိုင်းခေါင်းစဉ်များတွင် comment ရှင်းလင်းချက် ထည့်ထားသည်။
- `views/` — EJS စာမျက်နှာများ။ HTML ပုံစံနှင့် server မှပေးသော data ကို ပြသသည်။ ဖိုင်တိုင်းအစတွင် ထိုစာမျက်နှာ၏ ရည်ရွယ်ချက်ကို comment ဖြင့် ဖော်ပြထားသည်။
- `views/admin/` — Admin Dashboard၊ Backup၊ Excel၊ Print၊ Report၊ Security စသည့် Admin စာမျက်နှာများ။
- `public/css/site-stability.css` — Website အတွက် အပို CSS စည်းမျဉ်းများ။
- `public/uploads/` — Website အသုံးပြုသူ/Admin တင်ထားသော ပုံနှင့်ဖိုင်များ။ **ဤဖိုင်များသည် အမှန်တကယ် data ဖြစ်နိုင်သောကြောင့် မဖျက်ထားပါ။**
- `public/images/` — Website ပင်မစာမျက်နှာတွင် အသုံးပြုသော Logo placeholder ပုံ။ လိုအပ်နိုင်သောကြောင့် မဖျက်ထားပါ။
- `package.json` — Project အမည်၊ run command နှင့် လိုအပ်သော Node.js package စာရင်း။ JSON format ဖြစ်သောကြောင့် comment မထည့်နိုင်ပါ။
- `package-lock.json` — Install လုပ်မည့် package version များကို တိတိကျကျ မှတ်ထားသော auto-generated ဖိုင်။ မိမိလက်ဖြင့် မပြင်သင့်ပါ။
- `.env.example` — လျှို့ဝှက်တန်ဖိုးများကို `.env` ထဲတွင် ဘယ်လိုသတ်မှတ်ရမည်ကို ပြသသော နမူနာ။
- `*_README.txt` နှင့် `*_NOTES.txt` — Feature နှင့် deploy လုပ်နည်းဆိုင်ရာ မှတ်စုများ။

## မလိုအပ်သောအရာများ ရှင်းလင်းထားမှု

- `node_modules/` ကို ZIP မှ ဖယ်ထားသည်။ ၎င်းသည် third-party library များ၏ install လုပ်ပြီးသား မိတ္တူဖြစ်ပြီး `package-lock.json` မှ ပြန်တည်ဆောက်နိုင်သည်။ ZIP အရွယ်အစားလည်း လျော့နည်းစေသည်။
- `views/admin/export-lists.ejs` ထဲတွင် Website code မဟုတ်သော Markdown ```` ```ejs ```` နှင့် ```` ``` ```` စာကြောင်းများ ပါနေသဖြင့် ဖယ်ရှားထားသည်။
- User တင်ထားသော `public/uploads/` ပုံ/ဖိုင်များနှင့် လိုဂိုပုံကို မဖျက်ထားပါ။ Database ထဲတွင် ၎င်းတို့၏ လမ်းကြောင်းကို သိမ်းထားနိုင်သောကြောင့် ဖျက်လျှင် ရှိပြီးသား မှတ်တမ်းများတွင် ပုံမပေါ်တော့နိုင်သည်။

## စတင်အသုံးပြုနည်း

1. Node.js ကို install လုပ်ပါ။
2. Project folder ထဲတွင် `npm install` ကို run လုပ်ပါ။
3. `.env.example` ကို `.env` ဟု copy လုပ်ပြီး Database URL၊ Session Secret နှင့် Access Code များကို မိမိပတ်ဝန်းကျင်အလိုက် ဖြည့်ပါ။
4. MongoDB ကို စတင်ထားပါ။
5. `npm start` ကို run လုပ်ပါ။
6. Browser မှ `http://localhost:3000` ကို ဖွင့်ပါ။

## Code ထဲက အရေးကြီးသော စကားလုံးများ

- `req` — Browser က ပို့လာသော request အချက်အလက်။
- `res` — Website က browser သို့ ပြန်ပို့မည့် response။
- `app.get()` — စာမျက်နှာဖွင့်ရန် သို့မဟုတ် data ဖတ်ရန် URL။
- `app.post()` — Form မှ data ပို့လာသောအခါ သိမ်းဆည်း/ပြင်ဆင်ရန် URL။
- `async/await` — Database အလုပ်ပြီးဆုံးသည်အထိ စောင့်ပြီး ဆက်လုပ်ရန်။
- `mongoose.Schema` — MongoDB ထဲတွင် သိမ်းမည့် data ပုံစံ သတ်မှတ်ချက်။
- `res.render()` — EJS စာမျက်နှာကို data နှင့်အတူ ပြသရန်။
- `<%= value %>` — EJS မှ HTML အတွင်း data ကို လုံခြုံစွာ ထည့်ပြရန်။
- `<% code %>` — EJS အတွင်း JavaScript ကို run လုပ်ရန်။
- `<%# comment %>` — EJS comment; browser မှာ မပေါ်ပါ။
