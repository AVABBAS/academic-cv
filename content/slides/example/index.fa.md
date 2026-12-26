---
draft: true

title: "سخنرانی نمونه: کارهای اخیر"
date: 2024-01-01
# `type: slides` is inferred from folder, but can be set explicitly:
type: slides
summary: "نگاهی کوتاه به مهم‌ترین کارهای پژوهشی اخیر: مدل‌های زبانی چندرسانه‌ای، آموزش کارآمد و هوش مصنوعی مسئولانه."
slides:
  theme: black  # Options: black, white, league, beige, sky, night, serif, simple, solarized
  highlight_style: dracula  # Code syntax highlighting theme
  diagram: true  # Enable Mermaid diagrams for flowcharts, etc.
  reveal_options:
    controls: true      # Show navigation arrows
    progress: true      # Show progress bar
    slideNumber: true   # Show slide numbers
    hash: true          # Update URL when navigating slides

  # BRANDING: Add logo, title overlay, and footer to your presentation
  # All settings are optional - remove any you don't need
  branding:
    # LOGO: Display your organization's logo
    logo:
      filename: "slides-logo.svg"   # File in assets/media/ folder (SVG recommended for any theme)
      position: "top-right"         # Options: top-left, top-right, bottom-left, bottom-right
      width: "50px"                 # Logo width (height scales automatically)
      # margin: "20px"              # Distance from edge (optional, default: 20px)
    
    # TITLE OVERLAY: Show presentation title on every slide
    title:
      show: true                    # Set to false to hide
      position: "bottom-left"       # Options: top-left, top-right, bottom-left, bottom-right
      # text: "Short Title"         # Optional: override the page title with custom text
      # margin: "20px"              # Distance from edge (optional)
    
    # AUTHOR OVERLAY: Show author name on every slide
    # author:
    #   show: true
    #   position: "bottom-right"
    
    # FOOTER TEXT: Display copyright, conference name, etc.
    footer:
      text: "© 2026 HugoBlox"       # Supports Markdown (e.g., links)
      position: "bottom-center"     # Options: top-left, top-right, bottom-left, bottom-right, bottom-center
---


<!-- no-branding -->
# سخنرانی نمونه
### Dr. Alex Johnson · Meta AI

---

## نگاهی کلی به پژوهش

- مدل‌های زبانی چندرسانه‌ای
- آموزش کارآمد
- هوش مصنوعی مسئولانه

---

## کد و ریاضی

```python
def score(x: int) -> int:
    return x * x
```

$$
E = mc^2
$$

---

## چیدمان دو ستونه

<div class="r-hstack">

<div style="flex: 1; padding-right: 1rem;">

### ستون چپ

- نکتهٔ A
- نکتهٔ B  
- نکتهٔ C

</div>

<div style="flex: 1; padding-left: 1rem;">

### ستون راست

- جزئیات 1
- جزئیات 2
- جزئیات 3

</div>

</div>

---

<!-- Alternative: Asymmetric columns -->

<div style="display: flex; gap: 2rem;">

<div style="flex: 2;">

### محتوای اصلی (دوسوم پهنا)

این ستون دو برابر ستون راست جا می‌گیرد.

```python
def example():
    return "code works too"
```

</div>

<div style="flex: 1;">

### ستون کناری (یک‌سوم پهنا)

> **نکته**  
> نکته‌های مهم در ستون کوچک‌تر

</div>

</div>

---

## چیدمان عکس و متن

<div class="r-hstack" style="align-items: center;">

<div style="flex: 1;">

![](https://images.unsplash.com/photo-1708011271954-c0d2b3155ded?w=400&dpr=2&h=400&auto=format&fit=crop&q=60&ixid=M3wxMjA3fDB8MXxzZWFyY2h8MTh8fG1hdGhlbWF0aWNzfGVufDB8fHx8MTc2NTYzNTEzMHww&ixlib=rb-4.1.0)

</div>

<div style="flex: 1; padding-left: 2rem;">

### نتیجه‌ها

- دقت 95%
- پاسخ‌دهی 10 برابر سریع‌تر
- مصرف حافظهٔ کمتر

{{< fragment >}}**پیشرفت بزرگ!**{{< /fragment >}}

</div>

</div>

---

## یادداشت سخنران

کلید **S** را بزنید تا نمای سخنران با یادداشت‌ها باز شود!

این اسلاید در پایین یادداشت پنهان سخنران دارد.

Note:
- این یک **یادداشت سخنران** است (فقط در نمای سخنران دیده می‌شود)
- کلید `S` را بزنید تا کنسول سخنران باز شود
- عالی برای به یاد آوردن نکته‌های مهم سخنرانی
- می‌تواند یادآوری، زمان‌بندی و ارجاع داشته باشد
- از قالب‌بندی **Markdown** هم پشتیبانی می‌کند!

---

## ظاهر شدن قدم‌به‌قدم

محتوا قدم‌به‌قدم ظاهر می‌شود:

{{< fragment >}}نکتهٔ اول ظاهر می‌شود{{< /fragment >}}

{{< fragment >}}بعد نکتهٔ دوم{{< /fragment >}}

{{< fragment >}}در پایان، نتیجه‌گیری{{< /fragment >}}

{{< fragment class="highlight-red" >}}این یکی می‌تواند **برجسته** شود!{{< /fragment >}}

Note:
با ظاهر شدن قدم‌به‌قدم، سرعت ارائه را کنترل کنید و توجه شنونده‌ها را نگه دارید. هر بخش با یک کلیک ظاهر می‌شود.

---

## نمودار با Mermaid

```mermaid
graph LR
    A[Research Question] --> B{Hypothesis}
    B -->|Valid| C[Experiment]
    B -->|Invalid| D[Revise]
    C --> E[Analyze Data]
    E --> F{Significant?}
    F -->|Yes| G[Publish]
    F -->|No| D
```

عالی برای: گردش کار، معماری‌ها و فرایندها

Note:
نمودارهای Mermaid از متن ساده ساخته می‌شوند. نسخه‌هایشان قابل نگه‌داری است و هرجا ویرایش می‌شوند!

---

## نتیجه‌های پژوهش

| مدل | دقت | سرعت | حافظه |
|-------|----------|-------|--------|
| پایه | 87.3% | 1.0x | 2GB |
| مال ما (v1) | 92.1% | 1.5x | 1.8GB |
| **مال ما (v2)** | **95.8%** | **2.3x** | **1.2GB** |

> **یافتهٔ مهم:** 8.5% بهتر از مدل پایه، با 40% حافظهٔ کمتر

Note:
جدول برای مقایسهٔ نتیجه‌ها عالی است. جدول Markdown ساده است و با نگه‌داری نسخه‌ها سازگار است.

---

{{< slide background-color="#1e3a8a" >}}

## پس‌زمینهٔ دلخواه

این اسلاید **پس‌زمینهٔ آبی** دارد!

می‌توانید این‌ها را عوض کنید:
- رنگ پس‌زمینه
- عکس پس‌زمینه
- رنگ‌های شیب‌دار
- ویدیو (بله، واقعاً!)

از `{{</* slide background-color="#hex" */>}}` استفاده کنید

---

## حرکت عمودی

**محتوای بیشتری پایین هست! ⬇️**

برای دیدن قدم‌های فرعی، **کلید جهت پایین** را بزنید.

Note:
این، امکان اسلاید عمودی Reveal.js را نشان می‌دهد. برای جزئیات اختیاری یا بررسی عمیق‌تر عالی است.

---

{{< slide id="substep-1" >}}

### قدم فرعی 1: جزئیات

این محتوای اضافه در دستهٔ عمودی است.

برای ادامه به پایین بروید، یا به راست بروید تا به موضوع بعدی برسید →

---

{{< slide id="substep-2" >}}

### قدم فرعی 2: جزئیات بیشتر

اطلاعات باز هم دقیق‌تر.

برای برگشت **کلید جهت بالا** و برای ادامه **کلید جهت راست** را بزنید.

---

## ارجاع و نقل‌قول

> «بهترین راه پیش‌بینی آینده، ساختن آن است.»
> 
> — Alan Kay

یا به پژوهش ارجاع بدهید:

> کار تازهٔ Smith و همکاران (2024) نشان می‌دهد اسلایدهای بر پایهٔ Markdown تکرارپذیری را نسبت به قالب‌های بسته 78% بهتر می‌کنند[^1].

[^1]: Smith, J. et al. (2024). *Open Science Presentations*. Nature Methods.

---

## رسانه: ویدیوی YouTube

{{< youtube dQw4w9WgXcQ >}}

Note:
ویدیوی YouTube را فقط با شناسهٔ ویدیو داخل اسلاید بگذارید. برای نمایش، آموزش یا مصاحبه عالی است.

---

## رسانه: همهٔ گزینه‌ها

رسانه‌های گوناگون را با کدهای کوتاه ساده داخل اسلاید بگذارید:

- **YouTube**: `{{</* youtube VIDEO_ID */>}}`
- **Bilibili**: `{{</* bilibili id="BV1..." */>}}`
- **ویدیوی محلی**: `{{</* video src="file.mp4" controls="yes" */>}}`
- **صدا**: `{{</* audio src="file.mp3" */>}}`

برای نمایش، مصاحبه، آموزش یا پادکست عالی است!

Note:
همهٔ رسانه‌ها بدون مشکل در اسلاید کار می‌کنند. فقط کد کوتاه درست را به کار ببرید.

---

## بخش‌های تعاملی

این میان‌برهای صفحه‌کلید را امتحان کنید:

- `→` `←` : حرکت میان اسلایدها
- `↓` `↑` : حرکت عمودی  
- `S` : یادداشت سخنران
- `F` : تمام‌صفحه
- `O` : نمای کلی
- `/` : جست‌وجو
- `ESC` : خروج از حالت‌ها

---
<!-- hide -->
## نمونهٔ اسلاید پنهان (توضیح درون‌خطی)

این اسلاید با روش توضیح `<!-- hide -->` پنهان شده است.

عالی برای:
- محتوای فقط برای سخنران
- اسلایدهای پشتیبان
- محتوای در حال آماده‌شدن

Note:
این اسلاید در ارائه دیده نمی‌شود، اما در فایل اصلی برای مراجعه می‌ماند.

---

## ممنون

### پرسشی هست؟

- 🌐 وب‌سایت: [hugoblox.com](https://hugoblox.com)
- 🐦 X/Twitter: [@GoOwnable](https://twitter.com/GoOwnable)
- 💬 Discord: [به جامعه بپیوندید](https://discord.gg/z8wNYzb)
- ⭐ GitHub: [به ما ستاره بدهید!](https://github.com/HugoBlox/kit)

**همهٔ اسلایدها با Markdown ساخته شده‌اند** • بدون وابستگی به شرکت • هرجا ویرایش کنید

Note:
از توجه شما ممنونم! برای پرسش یا همکاری، راحت پیام بدهید.

---

## 🎨 هویت دیداری اسلایدها

با تنظیم ساده، هویت خودتان را به هر اسلاید اضافه کنید!

**چه چیزهایی می‌توانید اضافه کنید:**

| بخش | جای‌های ممکن |
|---------|-----------------|
| لوگو | بالا چپ، بالا راست، پایین چپ، پایین راست |
| عنوان | مثل بالا |
| نویسنده | مثل بالا |
| متن پایین صفحه | مثل بالا + پایین وسط |

بخش `branding:` را در ابتدای فایل اسلاید ویرایش کنید.

---

## 📁 اضافه کردن لوگو

1. لوگو را در پوشهٔ `assets/media/` بگذارید
2. برای بهترین نتیجه از قالب SVG استفاده کنید (خودکار با هر قالب هماهنگ می‌شود!)
3. به ابتدای فایل اضافه کنید:

```yaml
branding:
  logo:
    filename: "your-logo.svg"  # Must be in assets/media/
    position: "top-right"
    width: "60px"
```

**نکته:** فایل‌های SVG با `fill="currentColor"` خودکار با رنگ قالب هماهنگ می‌شوند!

---

## 📝 نمایش عنوان و نویسنده روی اسلاید

عنوان ارائه و/یا نام نویسنده را روی هر اسلاید نشان دهید:

```yaml
branding:
  title:
    show: true
    position: "bottom-left"
    text: "Short Title"  # Optional: override long page title
  
  author:
    show: true
    position: "bottom-right"
```

نام نویسنده خودکار از ابتدای صفحه خوانده می‌شود (`author:` یا `authors:`).

---

## 📄 متن پایین صفحه

حق نشر، نام کنفرانس یا هر متن ثابتی را اضافه کنید:

```yaml
branding:
  footer:
    text: "© 2024 Your Name · ICML 2024"
    position: "bottom-center"
```

**نکته:** از Markdown پشتیبانی می‌کند! برای لینک قابل کلیک از `[Link](url)` استفاده کنید.

---

<!-- no-branding -->

## 🔇 پنهان کردن هویت در یک اسلاید

گاهی یک اسلاید تمیز می‌خواهید (اسلاید عنوان یا عکس تمام‌صفحه).

این توضیح را در **شروع** محتوای اسلاید اضافه کنید:

```markdown
<!-- no-branding -->
## My Clean Slide

Content here...
```

☝️ **این اسلاید از `<!-- no-branding -->` استفاده می‌کند** — ببینید نه لوگو هست، نه نوشتهٔ روی اسلاید!

---

<!-- no-header -->

## 🔇 پنهان کردن انتخابی

فقط سربرگ را پنهان کنید (لوگو و عنوان):

```markdown
<!-- no-header -->
```

یا فقط پایین صفحه را (نویسنده و متن پایین):

```markdown
<!-- no-footer -->
```

☝️ **این اسلاید از `<!-- no-header -->`** استفاده می‌کند — پایین صفحه هنوز دیده می‌شود!

---

<!-- no-footer -->

## ✅ راهنمای سریع

| توضیح | چه چیزی را پنهان می‌کند |
|---------|-------|
| `<!-- no-branding -->` | همه‌چیز (لوگو، عنوان، نویسنده، پایین صفحه) |
| `<!-- no-header -->` | لوگو و عنوان روی اسلاید |
| `<!-- no-footer -->` | نویسنده و متن پایین صفحه |

☝️ **این اسلاید از `<!-- no-footer -->`** استفاده می‌کند — لوگو هنوز بالا دیده می‌شود!

---

## 🚀 شروع کنید

1. ابتدای این فایل نمونه را به‌عنوان شروع کپی کنید
2. لوگو را در `assets/media/` با لوگ خودتان عوض کنید
3. جاها و متن‌ها را به سلیقهٔ خودتان تغییر دهید
4. برای اسلایدهای خاص از `<!-- no-branding -->` استفاده کنید

**نکتهٔ حرفه‌ای:** تنظیم‌های پیش‌فرض کل سایت را در `config/_default/params.yaml` زیر `slides.branding` بگذارید!

