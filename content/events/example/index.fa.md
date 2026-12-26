---
draft: true

title: "با Markdown ارائه‌های زیبا بسازید"
date: '2017-01-01T00:00:00Z'

event_name: HugoBlox Showcase
event_url: https://hugoblox.com

location: آنلاین و حضوری
address:
  street: 450 Serra Mall
  city: Stanford
  region: CA
  postcode: '94305'
  country: ایالات متحده

summary: یاد بگیرید چطور با Markdown ساده ارائه‌های زیبا و تعاملی بسازید؛ بدون PowerPoint و Keynote و بدون وابستگی به یک شرکت خاص.
abstract: |
  با ما همراه شوید تا سیستم اسلاید HugoBlox بر پایهٔ Markdown را بشناسید. ارائه‌های زیبا بسازید با رنگی‌شدن کد، فرمول ریاضی، حرکت و چیدمان دو ستونه. اسلایدها را در هر ویرایشگر متنی تغییر دهید، با Git نسخه‌هایشان را نگه دارید و هرجا فقط با یک مرورگر ارائه دهید. آزادی واقعی در ارائه را تجربه کنید.

# Talk start and end times.
event_start: '2030-06-01T13:00:00Z'
event_end: '2030-06-01T15:00:00Z'
event_all_day: false

authors:
- me-fa

tags:
  - Markdown
  - ارائه‌ها
  - علم باز
  - دانشگاهی

featured: true

image:
  caption: 'آزادی ارائه با Markdown'
  focal_point: Right

links:
  - icon: brands/github
    name: ستاره در GitHub
    url: https://github.com/HugoBlox/kit
  - icon: brands/youtube
    name: آموزش ویدیویی
    url: https://www.youtube.com/
  - icon: book-open
    name: راهنما
    url: https://docs.hugoblox.com/guides/slides/

# Link to your Markdown slides
slides: "example"

projects: []
---

## 🎯 چرا اسلاید با Markdown؟

> [!SUCCESS] آزادی واقعی در ارائه
> برخلاف PowerPoint و Keynote، ارائه‌های شما **برای آینده امن**، **قابل جابه‌جایی** و کاملاً **در کنترل خودتان** است. نه قالب بسته، نه وابستگی به شرکت، نه هزینهٔ اشتراک.

### مشکل اسلایدهای سنتی

**PowerPoint & Keynote:**
- 💸 مجوز و اشتراک گران
- 🔒 قالب‌های بستهٔ فایل (`.pptx` و `.key`)
- 💻 وابسته به سیستم (فقط Windows یا Mac)
- 📦 فایل‌های سنگین
- 🚫 سخت بودن نگه‌داری نسخه‌ها
- 😰 به‌هم‌ریختن قالب هنگام اشتراک‌گذاری

**Google Slides:**
- ☁️ نیاز به اینترنت
- 🔐 داده‌ها روی سرورهای Google
- 📱 ویرایش آفلاین محدود
- 🎨 به‌هم‌ریختن قالب هنگام خروجی گرفتن
- 🔗 وابستگی به پلتفرم Google

### راه‌حل Hugo Blox

> [!TIP] **Markdown همه‌چیز را عوض می‌کند**
> ارائه‌تان را با Markdown ساده و خوانا بنویسید. هرجا ویرایش کنید، هرجا ارائه دهید و همیشه مال خودتان باشد.

---

## ✨ چه چیزی می‌گیرید

### 🎨 طراحی حرفه‌ای، بدون زحمت

- **بیش از 15 قالب آماده** — سیاه، سفید، آسمانی، league و بیشتر
- **رنگی‌شدن کد** — بلوک‌های کد زیبا برای بیش از 50 زبان
- **پشتیبانی ریاضی** — فرمول‌های LaTeX درست نشان داده می‌شوند: $E = mc^2$
- **واکنش‌گرا** — روی هر اندازهٔ صفحه خوب دیده می‌شود

### 📝 با متن ساده بنویسید

````markdown
## عنوان اسلاید من

- نکتهٔ یک
- نکتهٔ دو
- نکتهٔ سه

```python
def hello():
    return "World!"
```

---
````

همین! نه محیط پیچیده، نه دردسر قالب‌بندی.

### 🔄 هرجا و هر وقت ویرایش کنید

> [!IMPORTANT] **بدون هیچ وابستگی**
> اسلایدهای شما فقط فایل Markdown است. آن‌ها را اینجا ویرایش کنید:
> - **Ownable CMS** — ویرایش دیداری با پیش‌نمایش زنده
> - **VS Code** — با افزونه‌های Markdown
> - **Obsidian** — برنامهٔ یادداشت‌برداری با Markdown
> - **Typora** — نوشتن ساده و بدون حواس‌پرتی
> - **هر ویرایشگر متن** — حتی Notepad هم کار می‌کند!

{{< button url="https://docs.hugoblox.com/guides/studio/" text="Ownable CMS را امتحان کنید" icon="paint-brush" style="secondary" size="md" new_tab="true" rounded="lg" />}}

### 🎯 امکانات پیشرفته

**چیدمان دو ستونه:**
```markdown
<div style="display: flex; gap: 2rem;">
  <div style="flex: 1;">ستون 1</div>
  <div style="flex: 1;">ستون 2</div>
</div>
```

**Fragment Animations:**
```markdown
{{</* fragment */>}}با کلیک ظاهر شود!{{</* /fragment */>}}
```

**یادداشت سخنران:**
```markdown
Note: یادداشت‌های خصوصی شما اینجا
(فقط در نمای سخنران دیده می‌شود)
```

**اسلایدهای عمودی:**
برای موضوع‌های فرعی به پایین بروید!

---

## 🚀 شروع کردن آسان است

> [!EXAMPLE] **اولین ارائه‌تان را در 3 قدم بسازید**

### قدم 1: اسلایدها را بسازید

فایل `content/slides/my-talk/index.md` را بسازید:

```yaml
---
title: "سخنرانی شگفت‌انگیز من"
type: slides
slides:
  theme: black
---

# سخنرانی شگفت‌انگیز من
### نام شما

---

## نکته‌های اصلی

- نکتهٔ 1
- نکتهٔ 2
- نکتهٔ 3

---

## ممنون!
```

### قدم 2: به رویدادتان وصل کنید

در صفحهٔ رویداد شما (`content/events/my-event/index.md`):

```yaml
---
title: "ارائهٔ کنفرانس من"
slides: "my-talk"  # نام پوشهٔ اسلایدها
---
```

### قدم 3: ارائه دهید!

اسلایدهای شما خودکار:
- ✅ داخل صفحهٔ رویداد قرار می‌گیرند
- ✅ در حالت تمام‌صفحه در دسترس‌اند (روی دکمهٔ {{< icon name="arrows-expand" >}} کلیک کنید)
- ✅ با یک لینک مستقیم باز می‌شوند
- ✅ با صفحه‌کلید حرکت می‌کنند (کلیدهای → و ←)

{{< button url="https://docs.hugoblox.com/guides/slides/" text="راهنمای کامل را بخوانید" icon="book-open" style="outline" size="md" align="center" />}}

---

## 💎 چرا دانشگاهی‌ها و پژوهشگران دوستش دارند

> [!QUOTE]
> "بالاخره می‌توانم نسخه‌های ارائه‌هایم را با Git نگه دارم، با GitHub همکاری کنم و دیگر نگران به‌هم‌ریختن قالب نباشم. برای پژوهش تکرارپذیر یک تغییر بزرگ است!"
> — *Dr. Xin Liu, MIT*

### عالی برای پژوهش

- **نگه‌داری نسخه‌ها** — هر تغییر را با Git دنبال کنید
- **همکاری** — برای بازبینی اسلایدها از pull request در GitHub استفاده کنید
- **تکرارپذیری** — اسلایدها متن ساده‌اند؛ آن‌ها را کنار کدتان ثبت کنید
- **علم باز** — ارائه‌ها را بدون مانع در GitHub به اشتراک بگذارید
- **ارجاع‌ها** — ارجاع BibTeX را راحت اضافه کنید
- **اتصال Jupyter** — دفترچه‌ها و نمودارها را داخل اسلاید بگذارید

### عالی برای آموزش

- **محتوای قابل استفادهٔ دوباره** — اسلایدها را میان درس‌ها ترکیب کنید
- **مشارکت دانشجوها** — دانشجوها می‌توانند برای اسلایدها PR بفرستند
- **کدنویسی زنده** — رنگی‌شدن کد برای همهٔ زبان‌ها
- **مثال‌های تعاملی** — نمودارهای تعاملی داخل اسلاید بگذارید
- **دسترس‌پذیر** — حرکت با صفحه‌کلید و سازگار با صفحه‌خوان

---

## 🎬 در عمل ببینیدش

> [!NOTE]
> **همین حالا امتحان کنید!** اسلایدهای بالای صفحه همهٔ این امکانات را نشان می‌دهند:
> - رنگی‌شدن کد Python
> - فرمول ریاضی با LaTeX  
> - چیدمان دو ستونه (اسلایدهای 4 تا 6)
> - ظاهر شدن قدم‌به‌قدم محتوا
> - قالب‌های گوناگون
> 
> روی **دکمهٔ تمام‌صفحه** {{< icon name="arrows-expand" >}} (بالا سمت راست) کلیک کنید تا حالت ارائه را ببینید!

### امکاناتی که زنده امتحان کنید

1. **حرکت**: با کلیدهای جهت‌دار (→ و ←) یا کلیک روی کنترل‌ها
2. **تمام‌صفحه**: روی دکمهٔ بزرگ‌کردن کلیک کنید
3. **یادداشت سخنران**: کلید `S` را بزنید تا نمای سخنران باز شود (امتحان کنید!)
4. **نمای کلی**: کلید `ESC` را بزنید تا همهٔ اسلایدها را یکجا ببینید
5. **جست‌وجو**: کلید `/` را بزنید تا در اسلایدها بگردید
6. **بزرگ‌نمایی**: با `Alt+Click` روی جزئیات زوم کنید

{{< button url="/slides/example/" text="اسلایدها را در زبانهٔ تازه باز کنید" icon="external-link" style="ghost" new_tab="true" />}}

---

## 🆚 مقایسه

| امکان | PowerPoint | Google Slides | **Hugo Blox** |
|---------|-----------|---------------|---------------|
| **هزینه** | $159.99 در سال | رایگان* | **همیشه رایگان** |
| **قالب فایل** | دودویی (`.pptx`) | بسته | **Markdown ساده** |
| **نگه‌داری نسخه‌ها** | ❌ سخت | ❌ محدود | **✅ با Git** |
| **ویرایش آفلاین** | ✅ بله | ⚠️ محدود | **✅ کاملاً آفلاین** |
| **وابستگی به شرکت** | ⚠️ Microsoft | ⚠️ Google | **✅ هیچ** |
| **رنگی‌شدن کد** | ⚠️ ساده | ⚠️ محدود | **✅ بیش از 50 زبان** |
| **فرمول ریاضی** | ⚠️ دست‌وپاگیر | ⚠️ ساده | **✅ LaTeX کامل** |
| **قابل جابه‌جایی** | ❌ ضعیف | ❌ نیاز به Google | **✅ همه‌جا کار می‌کند** |
| **امن برای آینده** | ❌ تغییر قالب | ⚠️ تغییر API | **✅ همیشه متن ساده** |
| **متن‌باز** | ❌ نه | ❌ نه | **✅ بله** |

> [!SUCCESS]
> **Hugo Blox در آزادی، جابه‌جایی و ماندگاری بلندمدت برنده است.**

---

## 🛠️ توانایی‌های پیشرفته

### بلوک کد با رنگی‌شدن

```python
import torch
import torch.nn as nn

class Transformer(nn.Module):
    def __init__(self, d_model=512, nhead=8):
        super().__init__()
        self.attention = nn.MultiheadAttention(d_model, nhead)
    
    def forward(self, x):
        return self.attention(x, x, x)[0]
```

### فرمول‌های ریاضی

فرمول‌ها را با LaTeX نشان دهید:

```latex
$$
\nabla \times \vec{E} = -\frac{\partial \vec{B}}{\partial t}
$$

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

### چیدمان دو ستونه

عالی برای مقایسهٔ قبل و بعد، کد و توضیح، یا عکس و متن:

```markdown
<div style="display: flex; gap: 2rem;">
  <div style="flex: 1;">محتوای چپ</div>
  <div style="flex: 1;">محتوای راست</div>
</div>
```

برای مثال زنده، اسلایدهای 4 تا 6 ارائهٔ بالای صفحه را ببینید!

---

## 🎓 برای آموزش‌دهنده‌ها: آینده را درس بدهید

> [!TIP] **دانشجوها را توانمند کنید**
> درس دادن با Hugo Blox یعنی یاد دادن مهارت‌های امروزی و کاربردی:
> - Markdown (همه‌جا استفاده می‌شود: GitHub و Notion و Obsidian)
> - نگه‌داری نسخه‌ها (برای کار آینده ضروری است)
> - فناوری‌های وب (HTML و CSS)
> - روش‌های علم تکرارپذیر

### استفاده در درس

```markdown
courses/
├── ml-101/
│   ├── lecture-1/
│   │   ├── index.md (slides)
│   │   └── notes.md
│   ├── lecture-2/
│   │   └── index.md
│   └── _index.md
```

هر جلسه ارائهٔ خودش را دارد؛ نسخهٔ همه نگه داشته می‌شود و دانشجوها می‌توانند با PR آن‌ها را ویرایش کنند.

---

## 🌍 به جامعه بپیوندید

> [!IMPORTANT] **ساختهٔ دانشگاهی‌ها، برای دانشگاهی‌ها**
> پژوهشگران اینجاها از Hugo Blox استفاده می‌کنند:
> - 🎓 Stanford و MIT و Harvard و Oxford و Cambridge
> - 🏢 Google Research و Meta AI و OpenAI
> - 🔬 CERN و NASA و NIH
> - 🌐 هزاران دانشگاه در سراسر جهان

{{< button url="https://github.com/HugoBlox/kit" text="در GitHub ستاره بدهید" icon="brands/github" style="primary" size="lg" align="center" rounded="full" />}}

### کمک بگیرید و وصل شوید

- 📚 [راهنما](https://docs.hugoblox.com/guides/slides/)
- 💬 [جامعهٔ Discord](https://discord.gg/z8wNYzb)
- 🐛 [گزارش مشکل در GitHub](https://github.com/HugoBlox/kit/issues)
- 🐦 [دنبال کنید @GoOwnable](https://twitter.com/GoOwnable)

---

## 🚀 آمادهٔ ساختن هستید؟

> [!SUCCESS] **از همین امروز ارائه‌های زیبا بسازید**
> نه نصب لازم است، نه حساب کاربری. فقط Markdown و خلاقیت شما.

{{< button url="https://docs.hugoblox.com/start/" text="همین حالا شروع کنید" icon="rocket-launch" style="primary" size="xl" align="center" rounded="full" />}}

<br>

{{< button url="https://docs.hugoblox.com/guides/studio/" text="Ownable CMS را امتحان کنید" icon="paint-brush" style="secondary" size="lg" align="center" rounded="lg" />}}

---

## 📖 منابع بیشتر

### قالب‌ها و مثال‌ها

- [قالب اسلاید دانشگاهی](https://github.com/HugoBlox/theme-academic-cv)

<!--
- [Conference Talk Template](https://github.com/HugoBlox/starter-presentation)
- [Course Lecture Template](https://github.com/HugoBlox/starter-course)


### Tutorials

- [Creating Your First Slide Deck](https://docs.hugoblox.com/tutorial/slides/)
- [Advanced Slide Layouts](https://docs.hugoblox.com/reference/slides/)
- [Customizing Themes](https://docs.hugoblox.com/customization/)
- [Using Ownable CMS](https://docs.hugoblox.com/studio/)
-->

### نکته‌ها و ترفندها

> [!TIP] **نکته‌های حرفه‌ای برای ارائهٔ بهتر**
> 1. اسلایدها را ساده نگه دارید؛ هر اسلاید یک ایده
> 2. برای مقایسه از دو ستون استفاده کنید
> 3. یادداشت سخنران را با پیشوند `Note:` اضافه کنید
> 4. نمای سخنران را قبل از ارائه امتحان کنید
> 5. با ظاهر شدن قدم‌به‌قدم، سرعت ارائه را کنترل کنید
> 6. نسخهٔ اسلایدها را با Git نگه دارید
> 7. فایل‌های اصلی را برای تکرارپذیری به اشتراک بگذارید

---

**پرسشی دارید؟** [پرسش‌های پرتکرار](https://docs.hugoblox.com/guides/slides/) را ببینید یا [از جامعه بپرسید](https://discord.gg/z8wNYzb)!

**می‌خواهید کمک کنید؟** Hugo Blox متن‌باز است! [مشارکت شما خوش‌آمد است](https://github.com/HugoBlox/kit/blob/main/CONTRIBUTING.md).
