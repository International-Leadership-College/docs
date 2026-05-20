---
layout: layouts/doc.njk
lang: mm
translationKey: setup
title: Development
---

## <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> 1. ကွန်ရက်ဆိုင်ရာ မှီခိုမှုဇယား

The Network Dependency Graph ဆိုသည်မှာ webpage တစ်ခု load နှင့် render လုပ်ရန် လိုအပ်သော resources များ၏ chain အပြည့်အစုံကို ကိုယ်စားပြုခြင်းဖြစ်ပြီး၊ initial page load အတွင်း ပြုလုပ်သော direct နှင့် indirect network requests အားလုံးပါဝင်သည်။ <span class="tag k"></span> ၎င်းတွင် HTML, CSS, JavaScript, fonts, images, third-party scripts နှင့် အစပိုင်း resources များ execute လုပ်ပြီးနောက် fetch လုပ်ရသော additional assets များလည်း ပါဝင်သည်။

Resource တစ်ခုချင်းစီသည် နောက်ထပ် dependencies များကို ဖြစ်ပေါ်စေနိုင်သည်။ ဆိုလိုသည်မှာ file တစ်ခုက additional requests များကို trigger လုပ်နိုင်ပြီး cascading structure အဖြစ် network activity များ ဆက်တိုက်ဖြစ်ပေါ်လာနိုင်သည်။ လက်တွေ့တွင် ၎င်းသည် graph ပုံစံ relationship တစ်ခုကို ဖွဲ့စည်းပြီး initial document သည် root node အဖြစ်ရှိကာ၊ နောက်ဆက်တွဲ request တစ်ခုချင်းစီသည် execution သို့မဟုတ် reference မှတစ်ဆင့် ချိတ်ဆက်ထားသော dependent nodes များအဖြစ် ဖြစ်လာသည်။

ထို structure ကို နားလည်ခြင်းသည် အရေးကြီးသည်၊ အကြောင်းမှာ ၎င်းသည် webpage တစ်ခု၏ load efficiency သို့မဟုတ် inefficiency ကို real-world conditions များတွင် တိုက်ရိုက်ဖော်ပြပေးသောကြောင့်ဖြစ်သည်။ Assets တစ်ခုချင်းစီသည် သေးငယ်ပြီး optimized ဖြစ်နေသော်လည်း၊ ၎င်းတို့ကို ချိတ်ဆက်ထားပုံနှင့် request လုပ်ပုံများသည် performance အပေါ် အလွန်သက်ရောက်မှုရှိနိုင်သည်။ Deeply nested ဖြစ်နေသော သို့မဟုတ် overly fragmented dependency graph တစ်ခုသည် latency ကို တိုးစေပြီး browser သည် final page ကို render မလုပ်မီ resources များကို repeatedly resolve, request နှင့် process လုပ်နေရမည်ဖြစ်သည်။ <span class="tag x"></span> ၎င်းကြောင့် first paint နှောင့်နှေးခြင်း၊ interactivity နှေးကွေးခြင်း နှင့် network conditions အမျိုးမျိုးတွင် performance variability တိုးလာခြင်းတို့ ဖြစ်ပေါ်နိုင်သည်။

အပြန်အလှန်အားဖြင့် shallow ဖြစ်ပြီး well-structured ဖြစ်သော dependency graph တစ်ခုသည် sequential requests များကို လျှော့ချပေးပြီး browser သည် loading ကို ပိုမိုကောင်းမွန်စွာ parallelize လုပ်နိုင်ကာ usable state သို့ ပိုမိုမြန်ဆန်စွာ ရောက်ရှိစေသည်။

Optimization standpoint မှကြည့်လျှင် Network Dependency Graph သည် အလွန်အရေးကြီးသည်၊ အကြောင်းမှာ ၎င်းသည် individual files optimization မှ system-level loading behavior သို့ focus ကို ပြောင်းပေးသောကြောင့်ဖြစ်သည်။ <span class="tag k"></span> Webpage တစ်ခုသည် assets များ၏ စုစုပေါင်းတန်ဖိုးသာမက၊ ထို assets များကို discover နှင့် execute လုပ်သည့် structure ပေါ်တွင်လည်း မူတည်သည်။

Poor dependency design တစ်ခုသည် minification, compression, သို့မဟုတ် caching တို့၏ အကျိုးကျေးဇူးများကို ပျက်စီးစေနိုင်ပြီး၊ well-structured dependency graph တစ်ခုသည် aggressive optimization techniques များမရှိသော်လည်း performance ကို သိသိသာသာ တိုးတက်စေနိုင်သည်။

### 1.1 တိုင်းတာမှု

The Network Dependency Graph ကို browser တစ်ခုက webpage ကို မည်သို့ load နှင့် process လုပ်သည်ကို simulate လုပ်ပေးသော performance auditing tools များဖြင့် analysis ပြုလုပ်နိုင်သည်။ ၎င်းအတွက် အဓိကအသုံးပြုသော tool များထဲမှ တစ်ခုမှာ Chrome DevTools အတွင်းတွင် ပါဝင်သော Lighthouse ဖြစ်သည်။ <span class="tag t"></span>

Lighthouse သည် performance report တစ်ခုကို generate လုပ်ပေးပြီး၊ page load အတွင်း network activity ကို visual representation အဖြစ် ဖော်ပြပေးသည်။ ထို report တွင် resources များကို မည်သည့်အချိန်တွင် request လုပ်သည်၊ မည်သည့်အချိန်တွင် discover လုပ်သည်၊ နှင့် load လုပ်ရန် အချိန်ဘယ်လောက်ယူသည်တို့ကို ပြသပေးသည်။ ၎င်းကြောင့် maintainers များသည် ဘယ် assets များ load လုပ်နေသည်ကိုသာမက loading process အတွင်း ၎င်းတို့အချင်းချင်း မည်သို့ interconnected ဖြစ်နေသည်ကိုလည်း သိရှိနိုင်သည်။

Lighthouse အပြင် Chrome DevTools ၏ Network tab သည် page မှပြုလုပ်သော requests အားလုံးကို ပိုမိုအသေးစိတ်ပြီး real-time အနေဖြင့် ကြည့်ရှုနိုင်စေသည်။ ၎င်းမှတစ်ဆင့် request timing, blocking behavior နှင့် resource prioritization တို့ကို စစ်ဆေးနိုင်ပြီး bottlenecks များ သို့မဟုတ် unnecessary sequential dependencies များကို ရှာဖွေဖော်ထုတ်နိုင်သည်။

ဤ tools များကို ပေါင်းစပ်အသုံးပြုခြင်းအားဖြင့် browser အမှန်တကယ်ကြုံတွေ့ရသော effective dependency graph ကို ပြန်လည်တည်ဆောက်ပြီး နားလည်နိုင်သည်။ Code ထဲတွင် ရေးသားထားသည့်ပုံစံအတိုင်းမဟုတ်ဘဲ browser runtime အတွင်း ဖြစ်ပေါ်နေသော structure ကို မြင်နိုင်ခြင်းဖြစ်သည်။ <span class="tag k"></span> ဤကွာခြားချက်သည် အရေးကြီးသည်၊ အကြောင်းမှာ runtime dependency graph သည် dynamic imports, third-party scripts နှင့် framework-level bundling behavior များကြောင့် developer ၏ mental model နှင့် သိသိသာသာ ကွဲပြားနိုင်သောကြောင့်ဖြစ်သည်။

[Lighthouse အကျဥ်းချုပ်](https://developer.chrome.com/docs/lighthouse/overview/){.link-special} [Network features ကိုးကားမှုများ](https://developer.chrome.com/docs/devtools/network/reference/){.link-special}

[PageSpeed အချက်အလက်ကြည့်ရှုမှု](https://pagespeed.web.dev/){.link-special}

### 1.2 Optimization (စွမ်းဆောင်ရည်မြှင့်တင်ခြင်း)

Network Dependency Graph ကို optimize လုပ်ခြင်းဆိုသည်မှာ resources များကို discover, load နှင့် execute လုပ်သည့်ပုံစံအတွင်းရှိ မလိုအပ်သော complexity များကို လျှော့ချခြင်းဖြစ်သည်။ အဓိကရည်ရွယ်ချက်မှာ chained သို့မဟုတ် sequential dependencies များကို လျှော့ချပြီး browser သည် critical resources များကို အတတ်နိုင်ဆုံး စောစီးစွာနှင့် ထိရောက်စွာ retrieve နှင့် render လုပ်နိုင်စေရန်ဖြစ်သည်။ <span class="tag k"></span> ၎င်းအတွက် runtime တွင် load လုပ်သော scripts များမှ နောက်ထပ် network requests များ trigger ဖြစ်စေခြင်းကို လျှော့ချပြီး၊ ဖြစ်နိုင်သမျှ build-time dependency resolution ကို ပိုမိုအသုံးပြုသင့်သည်။

နောက်ထပ်အရေးကြီးသော principle တစ်ခုမှာ resource criticality ကို ထိန်းချုပ်ခြင်းဖြစ်ပြီး၊ initial render အတွက် essential assets များကိုသာ လိုအပ်စေပြီး non-critical resources များကို defer သို့မဟုတ် lazy-load လုပ်ရန်ဖြစ်သည်။ ၎င်းကြောင့် dependency graph ၏ initial depth ကို လျှော့ချနိုင်ပြီး page သည် interactive state သို့ ပိုမိုမြန်ဆန်စွာ ရောက်ရှိနိုင်သည်။

ထို့အပြင် redundant သို့မဟုတ် duplicated dependencies များကို ရှောင်ရှားရန်လည်း အရေးကြီးသည်။ အကြောင်းမှာ repeated imports များ သို့မဟုတ် overlapping libraries များသည် functional benefit မပေးဘဲ graph ကို artificial အနေဖြင့် ကြီးထွားစေပြီး network overhead ကို တိုးလာစေနိုင်သောကြောင့်ဖြစ်သည်။ <span class="tag x"></span>

[အရေးကြီးသော Rendering လုပ်ငန်းစဉ်လမ်းကြောင်း](https://web.dev/articles/critical-rendering-path){.link-special} 
[Rendering ကို တားဆီးနေသော resources များကို ဖယ်ရှားခြင်း](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources){.link-special}
[Lazy Loading](https://web.dev/articles/browser-level-image-lazy-loading){.link-special} 
[Code ခွဲထုတ်ခြင်း](https://web.dev/articles/reduce-javascript-payloads-with-code-splitting){.link-special}

#### Lazy Loading

Lazy loading သည် performance optimization technique တစ်ခုဖြစ်ပြီး page စတင် load ဖြစ်ချိန်တွင် resources များကို ချက်ချင်းမ load လုပ်ဘဲ၊ အမှန်တကယ် လိုအပ်လာချိန်အထိ defer (နောက်ဆုတ်) လုပ်ထားခြင်းဖြစ်သည်။ <span class="tag k"></span> Network Dependency Graph အခြေအနေတွင် ၎င်းသည် user interaction သို့မဟုတ် viewport visibility တစ်ခုခုဖြစ်ပေါ်မှသာ load လုပ်ရန် branches များကို ချန်ထားခြင်းဖြင့် initial nodes အရေအတွက်ကို တိုက်ရိုက်လျှော့ချပေးသည်။

All assets များကို initial dependency chain အဖြစ်မယူဘဲ၊ lazy loading သည် graph ကို “critical” (first render အတွက်လိုအပ်သော) အပိုင်းနှင့် “deferred” (လိုအပ်လာမှ load လုပ်မည့်) အပိုင်းအဖြစ် ခွဲထုတ်ပေးသည်။

လက်တွေ့အသုံးချမှုအနေဖြင့် lazy loading ကို images, non-critical components နှင့် secondary JavaScript modules များတွင် အများဆုံးအသုံးပြုသည်။ Browser သည် scroll, click သို့မဟုတ် single-page applications တွင် route change ဖြစ်သည့်အချိန်များကဲ့သို့သော အခြေအနေများမဖြစ်မီ ဤ resources များကို fetch မလုပ်ရန် instruction ပေးထားသည်။

Images အတွက် modern browsers များတွင် loading="lazy" attribute ကိုအသုံးပြု၍ native lazy loading ကို support လုပ်ထားသည်.

```html
<img src="/images/example.jpg" loading="lazy" alt="Example image" />
```
ဤသည်မှာ image ကို viewport ထဲသို့ ဝင်ရောက်ရန် နီးကပ်လာသည်အထိ browser ကို request မလုပ်ရန် ပြောခြင်းဖြစ်သည်။ ၎င်းသည် JavaScript မလိုအပ်ဘဲ browser ၏ rendering engine နှင့် တိုက်ရိုက်ပေါင်းစပ်အသုံးပြုနိုင်သောကြောင့် lazy loading ၏ အလွယ်ဆုံးနှင့် အထိရောက်ဆုံးပုံစံဖြစ်သည်။

Lazy loading ကို UI elements များအတွက်လည်း များစွာအသုံးပြုသည်။ ဥပမာအားဖြင့် ချက်ချင်းမမြင်ရသေးသော သို့မဟုတ် ချက်ချင်းမလိုအပ်သေးသော modals, secondary panels, သို့မဟုတ် feature များစွာပါဝင်သော sections များဖြစ်သည်။ ၎င်းတို့ကို user က အမှန်တကယ် trigger လုပ်မှသာ fetch သို့မဟုတ် initialize လုပ်သည်။

```js
button.addEventListener('click', async () => {
  const module = await import('./feature.js');
  module.init();
});
```
This pattern ensures that the resource does not participate in the initial dependency graph and is only introduced when needed.

However, lazy loading must be used deliberately. If too many resources are deferred without structure, the application can feel responsive initially but become inconsistent during interaction as multiple hidden requests fire at once. <span class="tag x"></span> This often results in sudden network spikes or delayed responses when users engage with features for the first time.

A well-structured lazy loading strategy therefore focuses on balancing initial render speed with predictable on-demand loading. Critical above-the-fold resources should remain part of the initial graph, while secondary or conditional resources are safely deferred.

#### Code ခွဲထုတ်ခြင်း

Code splitting သည် build-time optimization technique တစ်ခုဖြစ်ပြီး application ကို single large JavaScript payload အဖြစ်မပို့ဘဲ smaller, independently loadable bundles များအဖြစ် ခွဲထုတ်ပေးခြင်းဖြစ်သည်။ <span class="tag k"></span> Network Dependency Graph အခြေအနေတွင် ၎င်းသည် root bundle ၏ size ကို လျှော့ချပြီး၊ separate အနေဖြင့် load လုပ်နိုင်သော multiple potential branches များကို ထည့်သွင်းခြင်းဖြင့် initial graph ၏ structure ကို ပြောင်းလဲစေသည်။

Lazy loading နှင့် မတူဘဲ၊ lazy loading သည် runtime တွင် resource ကို မည်သည့်အချိန်တွင် fetch လုပ်မည်ကို ထိန်းချုပ်ခြင်းဖြစ်သော်လည်း code splitting သည် browser သို့မရောက်မီ codebase ကို မည်သို့ partition လုပ်မည်ကို သတ်မှတ်ပေးခြင်းဖြစ်သည်။ ရည်ရွယ်ချက်မှာ လက်ရှိလိုအပ်မှုမရှိသော routes, features သို့မဟုတ် components များအတွက် မလိုအပ်သော code များကို download နှင့် parse လုပ်ရခြင်းကို browser အားမဖြစ်စေရန်ဖြစ်သည်။

Modern tooling များဖြစ်သော Vite ကဲ့သို့သော tools များတွင် dynamic imports အသုံးပြုပါက code splitting ကို အလိုအလျောက်လုပ်ဆောင်ပေးသည်။ import() ဖြင့် import လုပ်ထားသော module တစ်ခုစီသည် output bundle တွင် separate chunk အဖြစ်ခွဲထွက်သွားသည်.

```js
const module = await import('./feature.js');
```

<span class="tag k"></span> Build time တွင် ဤ instruction သည် bundler ကို feature.js ကို သီးခြား file တစ်ခုအဖြစ် ခွဲထုတ်ရန် ပြောဆိုခြင်းဖြစ်သည်။ Runtime တွင်မူ import expression ကို execute လုပ်သည့်အချိန်မှသာ ထို file ကို request လုပ်မည်ဖြစ်ပြီး၊ ၎င်းသည် initial payload သို့မဟုတ် blocking dependency chain တွင် မပါဝင်တော့ပါ။

Network perspective မှကြည့်လျှင် ဤသည်သည် single heavy request တစ်ခုကို smaller, conditional requests များအဖြစ် ပြောင်းလဲခြင်းဖြစ်သည်။ Initial dependency graph သည် ပိုမို shallow ဖြစ်လာပြီး၊ secondary nodes များကို execution paths အပေါ်မူတည်၍သာ ထည့်သွင်းလာသည်။ ၎င်းသည် initial load performance ကို တိုးတက်စေသော်လည်း network cost ကို user interaction အပေါ် ပိုမိုညီမျှစွာ ဖြန့်ဝေပေးသည်။

Component-based architectures များတွင် code splitting ကို route level တွင် အများအားဖြင့် အသုံးပြုသည်။ Route တစ်ခုချင်းစီသည် own entry point ဖြစ်လာပြီး user များသည် လက်ရှိ view အတွက်လိုအပ်သော resources များကိုသာ download လုပ်ရမည်ဖြစ်သည်။

```js
const Home = await import('./pages/Home.js');
const About = await import('./pages/About.js');
```

ဒါပေမဲ့ code splitting သည် အခြေအနေတိုင်းတွင် အလိုအလျောက်အကျိုးရှိမည်မဟုတ်ပါ။ Over-splitting ဖြစ်လာပါက small chunks များအလွန်များလာပြီး request overhead တိုးလာနိုင်ကာ high-latency network များတွင် performance ကို ထိခိုက်စေနိုင်သည်။ <span class="tag x"></span> Boundaries များကို အလွန်အကျွံဖန်တီးထားပါက browser သည် meaningful application logic ကို execute လုပ်ခြင်းထက် modules များကို resolve နှင့် fetch လုပ်ရာတွင် အချိန်ပိုကုန်နိုင်သည်။

ရည်ရွယ်ချက်မှာ initial load ကို မလိုအပ်ဘဲလျှော့ချရန်ဖြစ်သော်လည်း application ကို inefficient micro-chunks များအဖြစ် မခွဲထုတ်မိရန်ဖြစ်သည်။

#### \<picture> element

The <picture> element သည် screen size, resolution သို့မဟုတ် supported formats ကဲ့သို့သော conditions များအပေါ်မူတည်၍ image sources များအနက်မှ browser ကို ရွေးချယ်ခွင့်ပေးသော native HTML feature တစ်ခုဖြစ်သည်။ <span class="tag k"></span> Fixed image တစ်ခုတည်းကိုပေးပို့မည့်အစား request time တွင် browser က အကောင်းဆုံးသင့်လျော်သော asset ကို ရွေးချယ်နိုင်စေခြင်းကြောင့် မလိုအပ်သော bandwidth အသုံးပြုမှုကို လျှော့ချပြီး rendering efficiency ကို တိုးတက်စေသည်။

Network Dependency Graph အခြေအနေတွင် <picture> သည် rendering condition တစ်ခုချင်းစီအတွက် optimized resource တစ်ခုတည်းသာ fetch လုပ်စေရန်သေချာစေခြင်းဖြင့် redundant image downloads များကို ကာကွယ်ပေးသည်။ ၎င်းသည် overall network cost ကို လျှော့ချပေးသလို mobile devices သို့မဟုတ် slow connections တွင်လည်း perceived performance ကို ပိုမိုကောင်းမွန်စေသည်။

အသုံးများသော use case တစ်ခုမှာ viewport width များအပေါ်မူတည်၍ image size မတူညီသော versions များကို ပေးပို့ခြင်းဖြစ်သည်။

```html
<picture>
  <source srcset="/images/hero-large.jpg" media="(min-width: 1024px)" />
  <source srcset="/images/hero-medium.jpg" media="(min-width: 640px)" />
  <img src="/images/hero-small.jpg" alt="Hero image" />
</picture>
```

ထို structure တွင် browser သည် media conditions များကို evaluate လုပ်ပြီး ကိုက်ညီသော ပထမဆုံး source ကို ရွေးချယ်သည်။ ထို့နောက် ရွေးချယ်ထားသော file တစ်ခုသာ active network request chain ထဲတွင် ပါဝင်လာသည်။ ၎င်းကြောင့် devices သေးငယ်သောအရာများသည် မလိုအပ်ဘဲ အရွယ်အစားကြီးသော assets များကို download လုပ်ရခြင်းကို ရှောင်ရှားနိုင်ပြီး initial load time နှင့် memory usage ကိုလည်း လျှော့ချနိုင်သည်။

နောက်ထပ်အရေးကြီးသော use case တစ်ခုမှာ format negotiation ဖြစ်သည်။ WebP သို့မဟုတ် AVIF ကဲ့သို့သော modern image formats များသည် traditional JPEG သို့မဟုတ် PNG formats များနှင့် နှိုင်းယှဉ်ပါက file size ကို သိသိသာသာ လျှော့ချနိုင်သည်။ <picture> သည် browser support အပေါ်မူတည်၍ fallback-based delivery ကို ခွင့်ပြုထားသည်.

```html
<picture>
  <source srcset="/images/photo.avif" type="image/avif" />
  <source srcset="/images/photo.webp" type="image/webp" />
  <img src="/images/photo.jpg" alt="Optimized image" />
</picture>
```

ထိုနည်းလမ်းသည် available ဖြစ်သောအခါ အထိရောက်ဆုံး format ကို အသုံးပြုနိုင်စေပြီး၊ တစ်ချိန်တည်းတွင် older browsers များအတွက် compatibility ကိုလည်း ထိန်းသိမ်းပေးသည်။ Dependency perspective မှကြည့်လျှင် ၎င်းသည် unnecessary fallback chains များကို ရှောင်ရှားနိုင်စေပြီး asset တစ်ခုတည်းသာ fetch လုပ်စေခြင်းကို သေချာစေသည်။

#### အရေးကြီးသော Resources များကို Preload နှင့် ကြိုတင်ချိတ်ဆက်မှု လုပ်ခြင်း

Modern pages များသည် fonts, CDNs, analytics scripts, သို့မဟုတ် third-party APIs ကဲ့သို့သော external resources များအပေါ် မကြာခဏမှီခိုနေကြသည်။ ဤ dependencies များသည် main application code ၏ အစိတ်အပိုင်းမဟုတ်သော်လည်း initial network path ကို သက်ရောက်မှုရှိပြီး hidden latency များကို ဖြစ်ပေါ်စေနိုင်သည်။ <span class="tag k"></span>

Latency ကို လျှော့ချရန် အသုံးပြုသော low-level techniques နှစ်ခုမှာ preloading နှင့် preconnecting ဖြစ်ပြီး၊ ၎င်းတို့သည် actual requests မပြုလုပ်မီ browser က Network Dependency Graph ကို မည်သို့ပြင်ဆင်မည်ကို သက်ရောက်မှုရှိသည်။

##### အရေးကြီးသော fonts ကို preloading လုပ်ခြင်း

Fonts များသည် render delay ဖြစ်စေသော အများဆုံးအရင်းအမြစ်များထဲမှ တစ်ခုဖြစ်ပြီး၊ ၎င်းတို့သည် text rendering အတွက် လိုအပ်သော်လည်း loading process ၏ နောက်ပိုင်းတွင်သာ မကြာခဏ discover ဖြစ်တတ်သည်။ Optimization မရှိပါက browser သည် ပထမတွင် fallback font ဖြင့် render လုပ်နိုင်ပြီး၊ real font ရောက်လာချိန်တွင် ပြောင်းလဲသွားမည် သို့မဟုတ် configuration အပေါ်မူတည်၍ rendering ကိုပင် နှောင့်နှေးစေနိုင်သည်။

Preloading သည် browser ကို font files များကို network lifecycle ၏ ပိုစောသောအဆင့်တွင် fetch လုပ်စေပြီး၊ rendering အတွက် အမှန်တကယ်လိုအပ်လာမီတွင်ပင် အသင့်ရှိနေစေသည်။

```html
<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

ထိုသို့လုပ်ခြင်းသည် browser ကို font ကို high-priority resource တစ်ခုအဖြစ် သတ်မှတ်ရန် တိုက်ရိုက်ပြောဆိုခြင်းဖြစ်သည်။ CSS parsing မှတစ်ဆင့် နောက်ပိုင်းတွင်သာ discover ဖြစ်မည့်အစား ၎င်းကို dependency graph ၏ အစပိုင်းတွင် ရယူနိုင်ရန်ဖြစ်သည်။

သို့သော် font များကို preload လုပ်ရာတွင် သတိထားရန်လိုအပ်သည်။ မလိုအပ်ဘဲ အသုံးမပြုသော font weights များကို preload လုပ်ခြင်း သို့မဟုတ် အလွန်အကျွံအသုံးပြုခြင်းသည် bandwidth အသုံးပြုမှုကို တိုးစေပြီး performance ကို တိုးတက်စေမည့်အစား ထိခိုက်စေနိုင်သည်။ <span class="tag x"></span>

<div class="caution">
<img src="/assets/img/frame_exclamation.svg">

CSS ရှိ @import rule သည် stylesheet များကို အခြား stylesheet များထံမှ load လုပ်နိုင်စေသော်လည်း performance အပေါ် မကောင်းသော hidden နှင့် delayed dependency chain တစ်ခုကို ဖြစ်ပေါ်စေသည်။ <span class="tag k"></span> HTML ရှိ <link> elements များနှင့်မတူဘဲ၊ ၎င်းတို့သည် document parsing phase ၏ အစောပိုင်းတွင်ပင် discover ဖြစ်နိုင်သော်လည်း @import statements များကိုမူ initial CSS file ကို fetch လုပ်ပြီး parse ပြီးမှသာ resolve လုပ်နိုင်သည်။

ဤအခြေအနေကြောင့် stylesheets များသည် အခြား stylesheets များအပေါ်တွင် sequential loading pattern အဖြစ် ပိတ်မိသွားပြီး Network Dependency Graph ကို မလိုအပ်ဘဲ ပိုမိုနက်ရှိုင်းပြီး မခန့်မှန်းနိုင်သော ပုံစံဖြင့် တိုးစေသည်။

```css
@import url('/styles/extra.css');
```

ဤ model တွင် browser သည် parent stylesheet ကို download လုပ်ပြီး process မပြီးမချင်း imported file ကို စတင် fetch လုပ်နိုင်ခြင်းမရှိပါ။ ထိုအရာသည် rendering ကို နှောင့်နှေးစေပြီး network requests များကို parallel လုပ်နိုင်ခြင်းကိုလည်း တားဆီးသည်။

</div>

### External origins များသို့ Preconnect လုပ်ခြင်း

Performance bottlenecks အများစုသည် resource ကိုယ်တိုင်ကြောင့်မဟုတ်ဘဲ resource ကို request မလုပ်မီရှိ connection setup phase ကြောင့်ဖြစ်တတ်သည်။ ၎င်းတွင် DNS lookup, TCP handshake, နှင့် TLS negotiation များပါဝင်သည်။

Preconnecting သည် browser ကို known external origins များအတွက် ဤအဆင့်များကို စောစီးစွာလုပ်ဆောင်စေပြီး၊ actual request မဖြစ်မီ connection ကို “warm up” လုပ်ထားနိုင်စေသည်။

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

ဤသည်သည် Google Fonts ကဲ့သို့သော services များအတွက် အထူးအရေးကြီးသည်၊ အကြောင်းမှာ stylesheet နှင့် font files များကို မတူညီသော domains များမှ serve လုပ်ထားသောကြောင့်ဖြစ်သည်။ Preconnect မရှိပါက browser သည် requests များကို discover လုပ်ပြီးနောက်မှသာ multiple connections များကို establish လုပ်ရမည်ဖြစ်ပြီး၊ ၎င်းသည် dependency graph traversal ကို နှောင့်နှေးစေသည်။

Network perspective မှကြည့်လျှင် preconnect သည် graph ထဲရှိ external nodes များ၏ “startup cost” ကို လျှော့ချပေးပြီး၊ နောက်ဆက်တွဲ requests များကို ပိုမိုမြန်ဆန်ပြီး predictable ဖြစ်စေသည်။

### DNS ကြိုတင်ရှာဖွေခြင်း

အချို့သောအခြေအနေများတွင် full preconnection သည် အလွန် aggressive ဖြစ်နိုင်သဖြင့် DNS prefetch ကို ပိုမိုပေါ့ပါးသော optimization အဖြစ် အသုံးပြုနိုင်သည်။ ၎င်းသည် full connection ကို မတည်ဆောက်ဘဲ domain name ကိုသာ စောစီးစွာ resolve လုပ်ပေးသည်။

```html
<link rel="dns-prefetch" href="https://fonts.googleapis.com" />
```
ဤနည်းလမ်းသည် preconnect ထက် စွမ်းအားနည်းသော်လည်း resource အသုံးပြုမှုအနေဖြင့်လည်း ပိုမိုပေါ့ပါးသည်။ Initial lookup delays ကို လျှော့ချလိုသော်လည်း overhead ကို အနည်းဆုံးထားလိုသည့်အခြေအနေများတွင် အသုံးဝင်သည်။ <span class="tag k"></span>

### Rendering ကို တားဆီးသော CSS

CSS သည် inherently render-blocking ဖြစ်သည်၊ အကြောင်းမှာ browser သည် page ကို လုံခြုံစွာ render လုပ်နိုင်ရန် CSSOM (CSS Object Model) အပြည့်အစုံကို မတည်ဆောက်မီ မလုပ်နိုင်သောကြောင့်ဖြစ်သည်။ <span class="tag k"></span> ဤအပြုအမူသည် “flash of unstyled content” မဖြစ်စေရန် ကာကွယ်ပေးသော်လည်း critical path အတွင်းရှိ CSS များသည် first paint ကို တိုက်ရိုက်နှောင့်နှေးစေသည်။

Network Dependency Graph အခြေအနေတွင် render-blocking CSS သည် gatekeeper node တစ်ခုအဖြစ်လုပ်ဆောင်သည်။ Browser သည် initial render အတွက် လိုအပ်သော stylesheets များကို discover, download နှင့် process လုပ်ပြီးမပြီးမချင်း layout နှင့် paint သို့ မတက်နိုင်ပါ။ Stylesheet တစ်ခုသည် ကြီးမားခြင်း၊ download နှေးကွေးခြင်း သို့မဟုတ် မလိုအပ်သော rules များပါဝင်ခြင်းတို့ရှိပါက page ကို မြင်ရနိုင်သည့်အချိန်ကို ပိုမိုနှောင့်နှေးစေသည်။

ပုံမှန် render-blocking stylesheet တစ်ခုသည် အောက်ပါအတိုင်း ဖြစ်နိုင်သည်.

```html
<link rel="stylesheet" href="/styles/main.css" />
```

Browser သည် HTML parsing လုပ်နေစဉ် ဤအရာကိုတွေ့ရှိသောအခါ CSS file ကို အပြည့်အစုံ download နှင့် parse မပြီးမချင်း rendering ကို ရပ်တန့်ထားသည်။ ထို့ကြောင့် critical path အတွင်းရှိ CSS သည် အခြား asset types များနှင့်နှိုင်းယှဉ်လျှင် performance အပေါ် သက်ရောက်မှုအလွန်ကြီးမားသည်။

အများဆုံးတွေ့ရသော performance issue တစ်ခုမှာ application တစ်ခုလုံးအတွက် rules များပါဝင်သော large global stylesheet တစ်ခုကို ship လုပ်ခြင်းဖြစ်သည်။ ၎င်းသည် initial view အတွက် မလိုအပ်သော styles များပါဝင်နေသော်လည်း browser ကို အားလုံးကို process လုပ်စေပြီး render-blocking surface area ကို တိုးစေသည်။ <span class="tag x"></span>

ပိုမို optimized ဖြစ်သောနည်းလမ်းမှာ critical နှင့် non-critical styles များကို ခွဲထုတ်ခြင်းဖြစ်သည်။ Critical CSS သည် above-the-fold content အတွက်သာလိုအပ်သော styles များကိုသာပါဝင်စေပြီး non-critical CSS ကို initial render ပြီးနောက်မှသာ load လုပ်သည်။

Loading behavior ကို ပိုမိုကောင်းမွန်စေရန်နည်းလမ်းတစ်ခုမှာ stylesheets များကို preload လုပ်ပြီး dependency graph အတွင်းတွင် ပိုမိုစောစီးစွာ discover ဖြစ်စေရန်ဖြစ်သည်.

```html
<link rel="preload" href="/styles/main.css" as="style" />
<link rel="stylesheet" href="/styles/main.css" />
```

ထိုအရာသည် discovery delay ကို လျှော့ချပေးနိုင်သော်လည်း CSS ၏ inherent blocking nature ကို ဖယ်ရှားပေးနိုင်ခြင်းမရှိပါ။ Browser သည် rendering မလုပ်မီ stylesheet ကို စောင့်နေရဆဲဖြစ်သော်လည်း ၎င်းကို ပိုမိုစောစီးစွာ fetch လုပ်စေခြင်းကြောင့် critical path အတွင်းရှိ idle time ကို လျှော့ချနိုင်သည်။

#### <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> HTTP သိမ်းဆည်းခြင်း

HTTP caching ဆိုသည်မှာ browser သည် previously download လုပ်ထားသော resources များကို server ထံမှ ထပ်မံ request မလုပ်ဘဲ ပြန်လည်အသုံးပြုနိုင်ရန် သိမ်းဆည်းထားသော mechanism တစ်ခုဖြစ်သည်။ <span class="tag k"></span> Network Dependency Graph အခြေအနေတွင် caching သည် previously traversed nodes များကို repeat visits တွင် effectively collapse လုပ်ပေးပြီး၊ user ပြန်လည်လာသည့်အခါတိုင်း graph ကို အစမှ ပြန်တည်ဆောက်ရန် မလိုအပ်တော့စေသည်။

Page load တစ်ခုချင်းစီကို full network traversal အဖြစ်မသတ်မှတ်တော့ဘဲ caching သည် reused dependencies အယူအဆကို ထည့်သွင်းပေးသည်။ JavaScript bundles, stylesheets, fonts, နှင့် images ကဲ့သို့သော assets များကို local storage မှ တိုက်ရိုက် serve လုပ်နိုင်သောကြောင့် latency, server load နှင့် total network transfer cost တို့ကို သိသိသာသာ လျှော့ချနိုင်သည်၊ အထူးသဖြင့် မကြာခဏမပြောင်းလဲသော assets များအတွက် ဖြစ်သည်။

HTTP caching ၏ အဓိကအခြေခံမှာ Cache-Control header ဖြစ်ပြီး resource တစ်ခုကို browser က မည်သို့နှင့် မည်မျှကြာအထိ သိမ်းဆည်းနိုင်မည်ကို သတ်မှတ်ပေးသည်.

```
Cache-Control: public, max-age=31536000, immutable
```

ယခုဥပမာတွင် resource ကို long duration (တစ်နှစ်) အတွက် cache လုပ်နိုင်သည်ဟု သတ်မှတ်ထားသည်။ immutable directive သည် ထိုအချိန်အတွင်း file သည် မပြောင်းလဲမည်ဟု browser ကို အကြောင်းကြားပေးပြီး revalidation ကို လုံးဝကျော်လွှားနိုင်စေသည်။

Caching ကို မှန်ကန်စွာ configure လုပ်ထားပါက နောက်ထပ် page loads များတွင် ဤ resources များကို network မှ ထပ်မံ fetch လုပ်ရန် မလိုအပ်တော့ပါ။ အစား browser သည် local မှတစ်ဆင့် resolve လုပ်နိုင်ပြီး active dependency graph မှ entire branches များကို ဖယ်ရှားသလို ဖြစ်စေသည်။ ၎င်းကြောင့် repeat visits များသည် အလွန်မြန်ဆန်လာပြီး sessions အကြား network variability ကိုလည်း လျှော့ချပေးသည်။

နောက်ထပ်အရေးကြီးသောအချက်မှာ cache invalidation strategy ဖြစ်သည်။ Long-lived caching သည် stale assets များကို ဖြစ်စေနိုင်သောကြောင့် modern workflows များတွင် filenames အတွက် content-based hashing ကို ပုံမှန်အသုံးပြုသည်.

```
app.8f3a91.js
styles.a12d9c.css
```

Content ပြောင်းလဲသွားသည့်အခါ hash လည်း ပြောင်းလဲသွားပြီး browser သည် ၎င်းကို resource အသစ်တစ်ခုအဖြစ် သတ်မှတ်ရမည်ဖြစ်သည်။ ဤနည်းလမ်းကြောင့် outdated files များကို serve လုပ်မိမည့်အန္တရာယ်မရှိဘဲ aggressive caching ကို အသုံးပြုနိုင်သည်။

System perspective မှကြည့်လျှင် caching သည် အထိရောက်ဆုံး optimizations များထဲမှ တစ်ခုဖြစ်ပြီး performance ကိုသာမက network သည် repeat interactions များတွင် လုပ်ဆောင်ရမည့်အလုပ်ပမာဏကိုလည်း အခြေခံအဆင့်တွင် လျှော့ချပေးသည်။

<hr>

အရေးကြီးသော ရှင်းလင်းချက်တစ်ခုမှာ HTTP caching သည် frontend technique တစ်ခုမဟုတ်ပါ။ <span class="tag k"></span> ၎င်းသည် browser ၏ behavior ကို တိုက်ရိုက်သက်ရောက်မှုရှိသော်လည်း caching ကို ထိန်းချုပ်သော rules များသည် HTTP response headers များမှတစ်ဆင့် server (သို့မဟုတ် CDN) ဘက်တွင်သာ အဓိကသတ်မှတ်ထားသည်။ Frontend သည် ၎င်း၏အကျိုးကျေးဇူးကိုသာ ခံစားရပြီး runtime တွင် configure လုပ်နိုင်သောအရာမဟုတ်ပါ။

အခြားစကားဖြင့်ဆိုလျှင် caching ကို JavaScript သို့မဟုတ် HTML ထဲတွင် “implement” လုပ်နိုင်သောအရာမဟုတ်ပါ။

Traditional Apache setup တစ်ခုတွင် caching behavior ကို server configuration သို့မဟုတ် .htaccess file မှတစ်ဆင့် response headers များဖြင့် ထိန်းချုပ်သည်။ ဤ headers များသည် resource တစ်ခုကို cache လုပ်နိုင်မလား၊ မည်မျှကြာအထိ cache ထားမလဲ၊ နှင့် မည်သည့်အခြေအနေများတွင် revalidate လုပ်ရမလဲကို သတ်မှတ်ပေးသည်။

```
<FilesMatch "\.(js|css|png|jpg|woff2)$">
  Header set Cache-Control "public, max-age=31536000, immutable"
</FilesMatch>
```

ဤသည်သည် browser ကို ဤ asset types များကို long period အတွက် local storage တွင် သိမ်းဆည်းနိုင်ပြီး နောက်ထပ် visits များတွင် revalidate လုပ်ရန်မလိုအပ်ကြောင်း ပြောဆိုခြင်းဖြစ်သည်။

Caching headers များ မရှိခြင်း သို့မဟုတ် မှားယွင်းစွာ configure လုပ်ထားခြင်းရှိပါက frontend optimization (lazy loading, code splitting, preloading) မည်မျှလုပ်ထားသည်ဖြစ်စေ browser သည် တူညီသော assets များကို ထပ်ခါတလဲလဲ download လုပ်ရခြင်းကို ရပ်တန့်နိုင်မည်မဟုတ်ပါ။

ထို့ကြောင့် caching သည် performance optimization များထဲတွင် အလွန်အကျိုးသက်ရောက်မှုမြင့်မားသော technique တစ်ခုဖြစ်သည်။

<div class="important">
<img src="/assets/img/bolt.svg" />

Caching သည် server-side မှ ထိန်းချုပ်ပြီး အချိန်ကြာမြင့်စွာ သိမ်းဆည်းနိုင်သောကြောင့် safe invalidation strategy တစ်ခုနှင့် တွဲဖက်အသုံးပြုရမည်ဖြစ်သည်။ အများဆုံးအသုံးပြုသောနည်းလမ်းမှာ content-based fingerprinting ဖြစ်ပြီး၊ content ပြောင်းလဲသည့်အခါ file name များကို ပြောင်းလဲခြင်းဖြစ်သည်.

```
app.3f91c2.js
app.91bd44.js
```

File name ပြောင်းလဲသွားသည့်အခါ browser သည် ၎င်းကို resource အသစ်တစ်ခုအဖြစ် လုံးဝသတ်မှတ်သည်၊ long-term caching enabled ဖြစ်နေသော်လည်း အတူတူပင်ဖြစ်သည်။ ၎င်းကြောင့် stale သို့မဟုတ် broken assets များကို serve လုပ်မိမည့်အန္တရာယ်မရှိဘဲ aggressive caching rules များကို အသုံးပြုနိုင်သည်။

</div>

