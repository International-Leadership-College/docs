---
title: Contribution
lang: mm
translationKey: setup
layout: layouts/doc.njk
---

## 1. <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> Git Branching Strategy (Draft)

ယခု repository မှာ အလုပ်လုပ်တဲ့အခါ main branch ကို တိုက်ရိုက် commit လုပ်ခြင်းကို ရှောင်ကြဉ်ရပါမယ်။ ပြောင်းလဲမှုအားလုံးကို သီးခြား branch များဖြင့် ပြုလုပ်ပြီးမှ main branch သို့ တိုက်ရိုက် commit လုပ်မည့်အစား စစ်ဆေးအတည်ပြုမှု process မှတစ်ဆင့် ပေါင်းစည်းရပါမယ်။

### 1.1 Creating a New Branch

အလုပ်အားလုံးကို နောက်ဆုံး main branch မှ ခွဲထုတ်ထားသော သီးသန့် branch တွင်သာ ပြုလုပ်ရပါမည်။ ထိုသို့လုပ်ခြင်းဖြင့် ပြောင်းလဲမှု များကို သီးခြားခွဲထားနိုင်ပြီး merge မလုပ်မီ review ပြုလုပ်နိုင်မည်ဖြစ်သည်။

Branch အသစ်မဖန်တီးမီ မိမိ၏ local main branch သည် နောက်ဆုံး version ဖြစ်နေကြောင်း အမြဲစစ်ဆေးပြီး update ပြုလုပ်ရပါမည်။ ထိုသို့ စစ်ဆေးနိုင်ရန်.

```bash
git checkout main
git pull origin main
```

သင်ဖန်တီးမည့် branch အသစ်သည် project ၏ နောက်ဆုံး stable commit မှ စတင်ထားရမည်ဖြစ်သည်။

main branch သည် up to date ဖြစ်ကြောင်း သေချာစစ်ဆေးပြီးနောက် branch အသစ်တစ်ခု ဖန်တီးကာ ၎င်းသို့ switch လုပ်ပါ။

\*/Git branch name format နှင့်ပတ်သက်သော အချက်အလက်များကို အောက်ပါ section တွင် စစ်ဆေးပါ။

```bash
git checkout -b <branch-name>
```

ထို့နောက် သင်သည် မှန်ကန်သော branch ပေါ်တွင် ရှိနေကြောင်းကို စစ်ဆေးပါ။ လက်ရှိအသုံးပြုနေသော active branch ကို \* သင်္ကေတဖြင့် ဖော်ပြထားမည်ဖြစ်သည်။

```bash
git branch
```

#### Branching Naming Convention

ဖန်တီးထားသော branch များအားလုံးသည် အောက်ပါ format ကို လိုက်နာရပါမည်။

<maintainer-name>/<YYYY-MM-DD>-<batch|single>-<short-description>

```
ဥပမာ-

mthclone/2026-05-01-batch-refine-seo
```

- `batch` - ဆက်စပ်နေသော changes သို့မဟုတ် tasks အများအပြားကို branch တစ်ခုတည်းတွင် ပြုလုပ်ခြင်း။
- `single` - သီးခြားခွဲထားသော change သို့မဟုတ် feature တစ်ခု။
- `short-description` - လုပ်ဆောင်မှုကို အကျဉ်းချုပ်ဖော်ပြထားသော၊ lowercase အသုံးပြုထားပြီး hyphen
  ( - )ဖြင့် ခွဲထားသော summary ဖြစ်ရမည်။

### 1.2 <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> Pushing Branches, Pull Requests, and Merge Rules

branch တစ်ခုတွင် လုပ်ဆောင်မှုများ အဆင်သင့်ဖြစ်သည့်အခါ (သို့) intermediate checkpoint တစ်ခုသို့ ရောက်ရှိသည့်အခါ၊ ၎င်းကို remote repository သို့ push လုပ်ရမည်ဖြစ်ပြီး main သို့ merge မလုပ်မီ formal review process မှတစ်ဆင့် စစ်ဆေးခံရမည်ဖြစ်သည်။

1. သင့်ပြောင်းလဲမှုများကို local တွင် commit လုပ်ပြီးနောက်၊ branch ကို remote repository သို့ push လုပ်ပါ။

```bash
git push -u origin <branch-name>
```

push ပြုလုပ်ပီးနောက်-

- main ကို target ထားသော Pull Request (PR) တစ်ခုကို ဖွင့်ပါ
- PR template အတိုင်း ရှင်းလင်းပြတ်သားသော title နှင့် description ကို ပေးပါ

<div class="warning">
<img src="/assets/img/not.svg">
<ul>
  <li> သင့်ရဲ့ Pull Request ကိုသင်လုပ်နိုင်ရင်တောင်မှ ဘယ်တော့မှ merge မလုပ်ပါနဲ့။ </li>
  <li> ကိုယ်ရေးသားထားသော code ကို ကိုယ်တိုင် approve မလုပ်ပါနဲ့။ </li>
  <li> code အားလုံးကို merge မလုပ်မီ အနည်းဆုံး maintainer တစ်ဦးက review လုပ်ရမည်ဖြစ်သည်။ </li>
</div>

2. Automated tests သို့မဟုတ် build checks မအောင်မြင်ပါက

- PR ကို merge မလုပ်ရပါ
- ပြဿနာကို တူညီသော branch ပေါ်တွင် local အနေဖြင့် ပြင်ဆင်ပါ
- ပြင်ဆင်ချက်ကို commit လုပ်ပြီး ပြန်လည် push လုပ်ပါ

build failure ကို ပြန်လည်ပြင်ဆင်ထားသော commit ဖြစ်ကြောင်း လျင်မြန်စွာ ခွဲခြားသိရှိနိုင်ရန် နောက်ထပ် re-commit message တွင် "build_fix" ဆိုသော reference prefix ကို ထည့်သွင်းရပါမည်။

```bash
git commit -m "build_fix: resolve build failure in SEO module"
```

Build check အောင်မြင်ပြီးမှသာ update commit ကို push လုပ်ရပါမည်။

```bash
git push -u origin <branch-name>
```

### 1.3 <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> Merge Strategy

main branch သို့ changes များအားလုံးကို ထည့်သွင်းရာတွင် stable ဖြစ်ပြီး production-ready codebase ကို ထိန်းသိမ်းနိုင်ရန် consistent နှင့် controlled merge process ကို လိုက်နာရပါမည်။ Repository တွင် Pull Request အခြေခံ merge workflow ကို အသုံးပြုထားပြီး integration အားလုံးကို လက်ခံမီ review ပြုလုပ်ရမည်ဖြစ်သည်။

အဓိကအသုံးပြုရမည့် merge strategy သည် Squash and Merge ဖြစ်သည်။ ထိုနည်းလမ်းသည် feature သို့မဟုတ် fix branch အတွင်းရှိ commits အားလုံးကို main branch ပေါ်တွင် single clean commit တစ်ခုအဖြစ် ပေါင်းစည်းပေးသည်။ ထို့ကြောင့် commit history သည် linear ဖြစ်ပြီး ဖတ်ရှုရလွယ်ကူကာ trace လုပ်ရန်လည်း အဆင်ပြေစေသည်။ တစ်ချိန်တည်းတွင် Pull Request အတွင်းရှိ discussion နှင့် review history များကိုလည်း အပြည့်အဝ ထိန်းသိမ်းထားနိုင်သည်။

merge တစ်ခုချင်းစီကို အောက်ပါအချက်များ ပြည့်စုံပြီးမှသာ လုပ်ဆောင်ရပါမည်။

- Pull Request ကို အနည်းဆုံး maintainer တစ်ဦးက အပြည့်အဝ review လုပ်ပြီး approve ပေးထားရမည်
- Automated checks အားလုံး (builds, tests, linting နှင့် CI pipelines) ကို အောင်မြင်စွာ pass ဖြစ်ထားရမည်
- Reviewers များမှ တောင်းဆိုထားသော changes များကို ပြင်ဆင်ပြီး တူညီသော branch သို့ push လုပ်ထားရမည်

Review သို့မဟုတ် CI approval မရှိဘဲ direct merge ပြုလုပ်ခြင်းကို မည်သည့်အခြေအနေမျိုးတွင်မဆို ခွင့်မပြုထားပါ။

Development လုပ်နေစဉ် branch များကို main နှင့် up to date ဖြစ်နေစေရန် local တွင် rebase-based workflows ကို အသုံးပြုနိုင်သည်။ သို့သော် main သို့ နောက်ဆုံး merge ပြုလုပ်ရာတွင် rebase ကို final merge strategy အဖြစ် မအသုံးပြုရပါ။ ထိုသို့လုပ်ခြင်းဖြင့် shared history ကို ပြန်လည်ရေးသားခြင်းကို ရှောင်ရှားနိုင်ပြီး collaboration လုပ်ရာတွင် complexity ကို လျှော့ချပေးနိုင်သည်။

Squash မလုပ်ထားသော merge commits များကို auditing သို့မဟုတ် debugging အတွက် multi-commit history ကို ထိန်းသိမ်းရန် အထူးလိုအပ်ချက်မရှိပါက ယေဘုယျအားဖြင့် ရှောင်ကြဉ်ရပါမည်။ အများဆုံးအခြေအနေများတွင် squashing သည် အရှင်းလင်းဆုံးနှင့် maintain လုပ်ရန် အလွယ်ကူဆုံး commit history ကို ပေးစွမ်းနိုင်သည်။

---

အောက်တွင် code များ merge လုပ်စဉ် တွေ့ကြုံနိုင်သော scenarios များကို ဖော်ပြထားပြီး၊ ၎င်းတို့ကို သေချာဂရုစိုက်၍ ဖတ်ရှုသင့်ပါသည်။

#### Scenario #1: Rebase အသုံးပြုပြီး Shared History ကို ပြန်လည်ရေးသားခြင်း

Collaborative workflows တွင် အများဆုံးဖြစ်တတ်သော အမှားတစ်ခုမှာ အခြား maintainers များနှင့် မျှဝေပြီးသား branch ပေါ်တွင် rebase ကို အသုံးပြုခြင်းဖြစ်သည်။

ဥပမာအားဖြင့် developer တစ်ဦးသည် branch တစ်ခုဖန်တီးပြီး push လုပ်ကာ Pull Request ကို ဖွင့်ထားသည်။ Feedback ရရှိပြီးနောက် commits များကို “clean up” လုပ်လိုသဖြင့် interactive rebase ကို run လုပ်လိုက်သည်။

```bash
git rebase -i main
```

ထို့နောက် ပြန်လည်ရေးသားထားသော history ကို force-push လုပ်လိုက်သည်။

```bash
git push --force
```

အစပိုင်းတွင် commit history ကို ပိုမိုရှင်းလင်းစေသည်ဟု ထင်ရနိုင်သည်။ သို့သော် ဤလုပ်ဆောင်မှုသည် အခြား maintainers များက already pull သို့မဟုတ် review လုပ်ပြီးသား commit history ကို ပြန်လည်ရေးသားလိုက်ခြင်းဖြစ်သည်။

သို့သော်လည်း ဤအရာများကြောင့် အောက်ပါပြဿနာများ ဖြစ်ပေါ်လာနိုင်သည်။

- Review မှတ်ချက်များသည် commit အသစ်များနှင့် မကိုက်ညီတော့ခြင်း သို့မဟုတ် ချိတ်ဆက်မှုမရှိတော့ခြင်း ဖြစ်နိုင်သည်
- ယခင် commits များနှင့် ချိတ်ဆက်ထားသော CI results များသည် လက်ရှိ branch အခြေအနေနှင့် မကိုက်ညီတော့နိုင်သည်
- ထို branch ကို အသုံးပြုနေသော သို့မဟုတ် ကိုးကားနေသော အခြား maintainers များသည် commit history ပျက်စီးခြင်း သို့မဟုတ် conflict ဖြစ်ခြင်းများကို ကြုံတွေ့နိုင်သည်
- Commits များသည် အမှန်တကယ် review process ကို မဖော်ပြတော့သောကြောင့် Pull Request timeline ကို လိုက်နာနားလည်ရန် ပိုမိုခက်ခဲလာသည်

အချို့သောအခြေအနေများတွင် force push မလုပ်မီ original commit history ကို အခြေခံပြီး အခြားသူက changes ပြုလုပ်ထားပါက work ပျောက်ဆုံးသွားနိုင်သည်။

ထို့ကြောင့် shared branches များ သို့မဟုတ် already pushed နှင့် reviewed ဖြစ်ပြီးသော branches များတွင် rebasing နှင့် force-pushing ကို ခွင့်မပြုပါ။ Branch တစ်ခုကို push လုပ်ပြီး Pull Request ဖန်တီးပြီးနောက်တွင် history သည် stable အဖြစ် ထိန်းသိမ်းထားရမည်ဖြစ်သည်။

Review ပြီးနောက် cleanup လိုအပ်ပါက အကောင်းဆုံးနည်းလမ်းမှာ feedback များကို ဖြေရှင်းရန်အတွက် commit အသစ်များထည့်ခြင်းဖြစ်ပြီး existing history ကို ပြန်လည်မရေးသားရပါ။

---

ယခုလို timeline တစ်ခုရှိနေတယ်လို့ မှတ်ထားလိုက်ပါ။

<img src="/assets/img/git_branch1.png" style="width: 100%;"/>

A - B - C သည် stable ဖြစ်သော main branch ဖြစ်ပြီး developer တစ်ဦးသည် C မှစတင်၍ feature branch တစ်ခုကို ဖန်တီးသည်။

နောက်ဆက်တွဲအလုပ်များကို commit များအဖြစ် D - E - F ဟု ဆက်လက်လုပ်ဆောင်ထားသည်။

ထို branch ကို push လုပ်ပြီးနောက် Pull Request review အတွက် တင်ထားသည်။

Interactive rebase ပြုလုပ်ပြီးနောက်တွင် developer သည် အောက်ပါ command ကို run လုပ်ရပါသည်။

```bash
git rebase -i main
git push --force
```

ထိုအခြေအနေကြောင့် original commits D - E - F များသည် local အတွင်းတွင် ပျက်သွားသလိုဖြစ်ပြီး၊ ၎င်းတို့အစား ပြန်လည်ရေးသားထားသော commits အသစ် D' - E' - F' များကို ဖန်တီးလိုက်ခြင်းဖြစ်သည်။

<img src="/assets/img/git_branch2.png" style="width: 100%; border: 2px solid red;"/>

Git history သည် ယခုအခါ တူညီသော object graph ပေါ်တွင် မရှိတော့ပါ။

1. Commit D အပေါ်ပြုလုပ်ထားသော PR discussion များသည် ယခုအခါ မသက်ဆိုင်တော့ဘဲ အဓိပ္ပါယ်ရှိသော reference မရှိတော့သလို ဖြစ်သွားသည်။
2. Branch ကို rebase ပြုလုပ်ပြီး force-push လုပ်လိုက်သောအခါ commit history သည် ပြန်လည်ရေးသားခံရသည်။ Code အကြောင်းအရာတူနေသော်လည်း commit များ၏ identity (အထူးသဖြင့် commit hash) သည် ပြောင်းလဲသွားသည်။

```
D ---- E ---- F   (အဟောင်း commit hashes)
```

After rebase:

```
D' --- E' --- F'  (အသစ်commit hashes)
```

D' သည် D နှင့် code အတူတူဖြစ်သော်လည်း CI အနေဖြင့် ၎င်းကို လုံးဝအသစ်သော snapshot တစ်ခုအဖြစ် သတ်မှတ်သည်။

ထို့ကြောင့် CI results များသည် D' - E' - F' အတွက် pipeline များကို အသစ်ပြန်လည် run လုပ်သလို ဖြစ်သွားပြီး misleading ဖြစ်လာနိုင်သည်။ D - E - F နှင့် ချိတ်ဆက်ထားသော cached results များသည်လည်း အဓိပ္ပါယ်မရှိတော့ပါ။

ဥပမာအားဖြင့် commit F တွင် “passed” ဖြစ်ထားသော build တစ်ခုသည် ယခုအခါ မသက်ဆိုင်တော့ပါ။ PR သည် review လုပ်ပြီးသား logic များရှိသော်လည်း checks အသစ်များကို ပြန်လည်ပြသနေမည်ဖြစ်သည်။

ထို့ကြောင့် PR တစ်ခု review အောက်တွင် ရှိနေစဉ် commit history နှင့် CI results များသည် stable ဖြစ်နေခြင်းသည် အလွန်အရေးကြီးသည်။

3. အခြား developer တစ်ဦးသည် rebase မလုပ်မီ branch ကို pull လုပ်ထားပါက original commit history ကို local တွင် သိမ်းဆည်းထားပြီးသားဖြစ်သည်။ သို့သော် remote branch ကို D' - E' - F' အဖြစ် ပြန်လည်ရေးသားထားသောကြောင့် Git သည် ၎င်းတို့ကို update မဟုတ်ဘဲ လုံးဝကွဲပြားသော history နှစ်ခု အဖြစ် သတ်မှတ်သည်။

ထို့ကြောင့် သူတို့၏ local branch သည် remote နှင့် “diverged” ဖြစ်သွားသည်။

ဤအခြေအနေကို ပြန်လည်ဖြေရှင်းရန်အတွက် အများအားဖြင့် အောက်ပါ unsafe နည်းလမ်းနှစ်ခုထဲမှ တစ်ခုကို ရွေးချယ်ရန် ဖိအားပေးခံရနိုင်သည်။

- `git reset --hard origin/branch`, ၎င်းသည် သူတို့၏ local work ကို ပယ်ဖျက်သလို ဖြစ်သွားသည်
- ပြန်လည်ရေးသားထားသော commits များအကြား manual conflict resolution ပြုလုပ်ရမည်ဖြစ်သည်

သူတို့သည် D - E - F ကို အခြေခံ၍ local work တစ်ခုခုလုပ်ထားခဲ့ပါက၊ ထို commits များသည် remote ပေါ်တွင် မရှိတော့သောကြောင့် ပြန်လည်ညှိနှိုင်းရန် အလွန်ခက်ခဲသွားသည်။

<div class="emphasis">

**Do Not Rebase Shared Branches**

Branch တစ်ခုကို push လုပ်ပြီး Pull Request ဖွင့်ပြီးနောက်တွင် ၎င်း၏ commit history သည် shared review နှင့် CI process ၏ အစိတ်အပိုင်းတစ်ခုဖြစ်လာသည်။ ထို history ကို rebase (အထူးသဖြင့် force push နှင့်တွဲ၍) ပြန်လည်ရေးသားခြင်းသည် reviewers, CI systems နှင့် အခြား developers များမှ မှီခိုအသုံးပြုနေသော commit များ၏ continuity ကို ပျက်စီးစေသည်။

</div>

### 1.4 Rebase ကိုအသုံးပြုခြင်း (ဘယ်အချိန် နှင့် ဘယ်လို)

Rebase သည် clean ဖြစ်ပြီး up-to-date ဖြစ်သော local branch history ကို ထိန်းသိမ်းရန် အသုံးပြုသော tool တစ်ခုဖြစ်သည်။ ၎င်းကို feature branch ကို main မှ နောက်ဆုံးပြောင်းလဲမှုများနှင့် ကိုက်ညီအောင်လုပ်ရန် active development အဆင့်တွင် အဓိကအသုံးပြုသည်။

Rebase ကို အောက်ပါအခြေအနေများတွင်သာ ခွင့်ပြုသည်။

- Branch ကို remote repository သို့ မပို့ရသေးမီ
- Feature branch ပေါ်တွင် local အနေဖြင့် active development လုပ်နေစဉ်
- Main မှ နောက်ဆုံးပြောင်းလဲမှုများကို သင့် branch ထဲသို့ ထည့်သွင်းရန်

**Branch တစ်ခုကို push လုပ်ပြီး အခြားသူများနှင့် မျှဝေပြီးနောက်တွင် rebase ကို အသုံးမပြုရပါ။**

Rebase မပြုလုပ်မီတွင်

<img src="/assets/img/git_branch3.png" style="border: 2px solid green;" />

- C သည် branch စတင်ခွဲထွက်သော point ဖြစ်ပြီး၊ ထို့နောက် E - F - G အဖြစ် development လုပ်သည်။
- main branch သည် ဆက်လက်တိုးတက်ပြီး D သို့ ရောက်ရှိသွားသည်။

ဤအခြေအနေတွင် သင့် branch သည် main ထက် နောက်ကျကျန်နေသည်။

Rebase ပြီးနောက်:

အကြောင်းမှာ သင်သည် အောက်ပါ command ကို run လုပ်သောအခါ

```
git rebase main
```

Git သည် သင့် branch ကို “ရွှေ့ပြောင်းခြင်း” မလုပ်ပါ။ အစား၊ ၎င်းသည် သင့် commits များကို ယာယီဖယ်ရှားပြီး main ကို အရင်အသုံးပြုကာ ထို့နောက် သင့် commits များကို main အပေါ်တွင် ပြန်လည်လုပ်ဆောင် **replay** လုပ်ပေးသည်။

နောက်ပိုင်းတွင် git merge ကို လေ့လာမီ ဤကွာခြားချက်ကို သေချာမှတ်ထားရန် လိုအပ်သည်။

ထို့ကြောင့် သင့် commits များကို ပြန်လည်ဖန်တီးလိုက်ခြင်းဖြစ်ပြီး E - F - G သည် E' - F' - G' ဖြစ်သွားသည်။ Code အတူတူဖြစ်နေသော်လည်း commit hashes များသည် မတူတော့သောကြောင့် history ကို လက်တွေ့အားဖြင့် ပြန်လည်ရေးသားလိုက်ခြင်းဖြစ်သည်။

မူရင်းမှာ A - B - C - E - F - G ဖြစ်သော်လည်း၊

ယခုအခြေအနေတွင် A - B - C - D - E' - F' - G' ဖြစ်လာသည်။

ထို့ကြောင့် သင့် branch သည် main branch အပေါ်တွင် “rebased” ဖြစ်သွားသည်ကို မြင်နိုင်သည်။

ထို့ကြောင့် အလွယ်ဆုံးအတွေးပုံစံ (mental model) ကို အောက်ပါအတိုင်း သတ်မှတ်နိုင်သည်

- ဒါက branch pointer ကို ရွှေ့ခြင်းမဟုတ်ပါ
- ဒါက histories များကို merge လုပ်ခြင်းမဟုတ်ပါ
- ဒါက commits များကို အသစ်စတင်ရေးသားသကဲ့သို့ ပြန်လည်ရေးသားခြင်းသာဖြစ်သည်

---

Rebase ကို သတိထားပြီး အသုံးပြုရမည်ဖြစ်သော်လည်း မှန်ကန်သော context တွင် အသုံးပြုပါက workflow အတွက် အရေးကြီးသော tool တစ်ခုဖြစ်နေဆဲဖြစ်သည်။

Rebase ကို အသုံးပြုရခြင်း၏ အဓိကရည်ရွယ်ချက်မှာ unnecessary merge commits မထည့်ဘဲ feature branch ကို main ၏ နောက်ဆုံးအခြေအနေနှင့် ကိုက်ညီနေစေရန်ဖြစ်သည်။ ၎င်းကြောင့် project history သည် clean နှင့် linear ဖြစ်လာပြီး နောက်ပိုင်းတွင် ဖတ်ရှုရန်၊ review လုပ်ရန်၊ နှင့် debug လုပ်ရန် ပိုမိုလွယ်ကူစေသည်။

Local အနေဖြင့် rebase ပြုလုပ်ခြင်းအားဖြင့် သင့် changes များသည် codebase ၏ နောက်ဆုံး version အပေါ်တွင် အမြဲတည်ဆောက်နေကြောင်း သေချာစေသည်။ ၎င်းသည် branch ကို PR အဖြစ် merge လုပ်သည့်အခါ ကြီးမားပြီး ရှုပ်ထွေးသော merge conflicts များဖြစ်ပေါ်နိုင်ခြေကို လျှော့ချပေးသည်။

Rebase သည် အလုပ်လုပ်ငန်းစဉ်၏ logical progression ကိုရှင်းလင်းစေရန်လည်း အသုံးဝင်သည်။ “merge main into feature” commits များဖြင့် ပြည့်နေသော history အစား feature branch သည် ဆက်တိုက်ဖြစ်နေသော related changes များအဖြစ် မြင်နိုင်စေပြီး review quality ကို တိုးတက်စေသလို maintainers များအတွက် cognitive load ကိုလည်း လျှော့ချပေးသည်။

## 2. Script အသစ်များ ဖန်တီးခြင်း

Pipeline ကို extend လုပ်ရာတွင် performance နှင့် reliability ကို ထိန်းသိမ်းရန် အောက်ပါ principles များကို လိုက်နာပါ

- Script တစ်ခုချင်းစီသည် task တစ်ခုတည်းကိုသာ လုပ်ဆောင်ရမည်။ မသက်ဆိုင်သော logic များကို ပေါင်းစပ်ခြင်းကို ရှောင်ကြဉ်ပါ။
- မလိုအပ်သော computation များကို ရှောင်ပါ။ file changes ကို detect လုပ်ရန် file hashes (MD5 သို့မဟုတ် အလားတူနည်းလမ်းများ) ကို အသုံးပြုပါ။ cache ကို root directory မဟုတ်သော dedicated folder တွင် သိမ်းဆည်းပါ။ input မပြောင်းလဲပါက processing ကို skip လုပ်ပါ။
- Disk operations များသည် expensive ဖြစ်သောကြောင့် files များကို မလိုအပ်ဘဲ read/write မလုပ်ပါနှင့်။ content ကို write မလုပ်မီ နှိုင်းယှဉ်စစ်ဆေးပါ။ ဖြစ်နိုင်ပါက batch operations များကို အသုံးပြုပါ။
- Files များကို အမြဲတမ်း safe ဖြစ်အောင်ရေးသားပါ။ temporary file တစ်ခုထဲသို့ရေးပြီး အောင်မြင်ပြီးမှသာ original file ကို replace လုပ်ပါ။ ဤနည်းသည် crash သို့မဟုတ် interruption ဖြစ်ပါက file corruption မဖြစ်စေရန် ကာကွယ်ပေးသည်။
- Script တစ်ခုကို အကြိမ်ကြိမ် run လုပ်လျှင် ပထမဆုံး successful run ပြီးနောက် result သည် မပြောင်းလဲသင့်ပါ။
- Scripts များကို sequential အတိုင်း (1*, 2*, 3\_ စသည်ဖြင့်) နာမည်ပေးပြီး 0_startup.py ထဲသို့ ထည့်ပါ။
- Failure ဖြစ်ပါက pipeline ကို ချက်ချင်းရပ်တန့်စေရမည်။

#### နောက်ထပ်ဖတ်ရှုရန်

[Single Responsibility Principle](https://en.wikipedia.org/wiki/Single-responsibility_principle){.link-special}
[Atomic file write concept](https://en.wikipedia.org/wiki/Atomic_commit#File_systems){.link-special}
[Idempotence in computing](https://en.wikipedia.org/wiki/Idempotence){.link-special}
