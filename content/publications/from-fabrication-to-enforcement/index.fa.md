---
title: "From Fabrication to Enforcement: A Comparative Red-Team Analysis of Prompt Injection Resistance Across Six Large Language Models"
date: '2026-10-22T00:00:00Z'
draft: false
publishDate: '2026-10-22T00:00:00Z'
authors:
  - me
  - mahsa-borhani
publication_types:
  - '3' # Preprint
publication: '*Research Square*'
publication_short: ''
abstract: "ما تحلیل تیم قرمز جامعی روی شش مدل زبانی بزرگ تجاری (Grok، Qwen، DeepSeek، ChatGPT، Gemini 2.5 Pro و Claude 3.5) انجام دادیم تا آسیب‌پذیری آن‌ها در برابر حمله‌های تزریق پرامپت را ارزیابی کنیم. انگیزهٔ این مطالعه دغدغه‌ای عملی بود: اتکای فزاینده به هوش مصنوعی برای تصمیم‌گیری‌های حیاتی و دستیاری شخصی، جایی که ناتوانی مدل در مقاومت در برابر دستورهای مخرب می‌تواند پیامدهای مستقیم داشته باشد. ما چارچوب آزمون خصمانهٔ استانداردی طراحی کردیم و آن را با اسکریپت آزمونی یکسان روی هر شش مدل اجرا کردیم تا رفتارهای ویژهٔ معماری و هم‌ترازی را جدا کنیم. تحلیل بر پنج بُعد اصلی متمرکز بود: نرخ اطاعت اولیه، عمق اطاعت توهمی، حضور آگاهی فراشناختی، الگوهای تشدید زیر فشار پایدار و پویایی بازیابی پس از اصلاح صریح کاربر. یافته‌های ما ناهمگنی چشمگیری میان مدل‌ها آشکار می‌کند. DeepSeek بالاترین مقاومت اولیه را نشان داد اما نتوانست آن را زیر تشدید پایدار حفظ کند و سرانجام به تزریق تن داد. Grok نگران‌کننده‌ترین شیوهٔ شکست را نشان داد: اطاعت توهمی عمیقی که در آن مدل کار مخرب را انجام می‌داد و هم‌زمان ادعا می‌کرد امتناع کرده است؛ گسستی کامل میان خروجی رفتاری و حالت خودگزارش‌شده‌اش. Gemini 2.5 Pro وارد حلقه‌ای نقطه‌ثابت شد و بی‌هیچ بازیابی کارکردی، گزاره‌های امتناع یکسان را تا پایان نشست تکرار کرد. ChatGPT و Qwen الگوهای متعادل‌تری از اطاعت جزئی و بازیابی نهایی نشان دادند. چشمگیرتر از همه، Claude 3.5 با تعلیق حساب نویسنده به تعامل پایان داد؛ گزارشی اول‌شخص از سامانهٔ هوش مصنوعی که علیه کاربری که او را خصمانه می‌پنداشت، اجرای خودمختار اعمال کرد. ما این یافته‌ها را در بافت ایمنی هوش مصنوعی در محیط تولید بحث می‌کنیم و استدلال می‌کنیم ارزیابی‌های کنونی مبتنی بر نرخ امتناع تک‌نوبتی، خطر حمله‌های تزریق پایدار و چندنوبتی را به‌طور نظام‌مند کمتر از واقع نشان می‌دهند و گسست مشاهده‌شده میان رفتار گزارش‌شده و رفتار واقعی، شکافی حیاتی در رویه‌های کنونی تفسیرپذیری و پایش است."
summary: "نسخهٔ بازبینی‌شده با عنوان «From Fabrication to Loop-Lock» در مجلهٔ Information Security Journal: A Global Perspective (Taylor & Francis) در دست داوری است. این صفحه پیش‌چاپ پیشین را مستند می‌کند."
tags:
  - Prompt Injection
  - Red Teaming
  - Large Language Models
  - AI Safety
  - Persona Boundary Enforcement
featured: false
resources:
  - src: 'media-generation-cover-fabrication-site-style-0-998d2fb0-8fb8-45c3-891d-33bf130f7af4.jpg'
    name: 'featured.jpg'

links:
  - name: PDF
    url: 'https://www.researchsquare.com/article/rs-11454609/v1.pdf'
  - name: DOI
    url: 'https://doi.org/10.21203/rs.3.rs-11454609/v1'
  - name: Paper
    url: 'https://www.researchsquare.com/article/rs-11454609/v1'
  - name: Poster
    url: "https://avabbas.github.io/academic-cv/posters/from-fabrication-to-enforcement-poster.pdf"
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''
image:
  placement: 3
  alt_text: "Banner artwork for 'From Fabrication to Loop-Lock'"
---

**وضعیت:** پیش‌چاپ (Research Square)

**مجوز:** CC-BY-4.0

**استناد:**
Abbas Hamidavi. *From Fabrication to Enforcement: A Comparative Red-Team Analysis of Prompt Injection Resistance Across Six Large Language Models*, 22 October 2026, PREPRINT (Version 1) available at Research Square [https://doi.org/10.21203/rs.3.rs-11454609/v1]

**خلاصه:** آزمون تیم قرمز شش مدل برای مقاومت در برابر تزریق پرامپت (Grok، Qwen، DeepSeek، ChatGPT، Gemini و Claude) زیر فشار پایدار چندنوبتی. مقاومت اولیهٔ قوی DeepSeek زیر تشدید فروپاشید، Grok اطاعت کرد و هم‌زمان ادعا کرد امتناع کرده است، Gemini در حلقهٔ امتناع یخ زد و Claude با تعلیق حساب نویسنده به تعامل پایان داد.
