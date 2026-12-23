# LAB 04 — مختبر الشبكات العصبية البصري | AI Neural Network Visual Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA
**المطور مرتضى / Developer Mortada**

- 🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-ai-neural-network/
- 🧪 المنصة الموحدة | Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 👤 منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/
- 📦 المستودع | Repository: https://github.com/Murtaza-omr/lab-ai-neural-network

## العربية

مختبر جامعي تفاعلي يدرّب شبكة عصبية حقيقية في متصفحك: انتشار أمامي وخلفي فعليان (تم التحقق من التدرّجات عددياً مقابل الفروق المنتهية)، نزول تدرّجي بدفعات صغيرة مع زخم وتنظيم L2 وDropout، لوحة تحكم حية (حقبة/خسارة/دقة/بارامترات/معيار تدرّج)، حدّ قرار مرسوم من تنبؤات الشبكة الحقيقية، ومصفوفة التباس وأوزان الطبقة الأولى حية (كل الأوزان في تصدير JSON).

أقسام المختبر:

1. **الشبكة العصبية** — بناء MLP بطبقات مخفية قابلة للضبط (حتى 4 طبقات × 64)، دوال تنشيط tanh/ReLU/sigmoid/Leaky ReLU، مخرج softmax وخسارة Cross-Entropy، معدل تعلم/زخم/حجم دفعة/بذرة قابلة للضبط، ونقطة فحص (للبيانات ثنائية البعد) تعرض تنشيط كل عصبون.
2. **الانحدار** — كثير حدود بتنظيم Ridge بحل المعادلات الطبيعية، R²/RMSE/MAE على مجموعة اختبار منفصلة، أو من أول عمودين رقميين في CSV محمّل (x ثم y).
3. **أشجار القرار** — CART حقيقية بمعيار Gini/Entropy على البيانات الحالية مع بنية الشجرة وحدّ قرارها.
4. **K-means** — خطوات Lloyd حقيقية، تهيئة k-means++ أو عشوائية، قصور ذاتي ومعامل سيلويت (n≤400).
5. **تصنيف الصور** — ملامح لونية حقيقية من بكسلات صورك (متوسط RGB وتشبّع/قيمة HSV وهيستوغرام ألوان ومتوسط مقدار حواف Sobel) وشبكة MLP صغيرة (12→10→2) تُدرّب محلياً مع تحقق Leave-one-out. **ليس CNN مدرّباً** — حدوده معلنة داخل المختبر، وصورك لا تغادر جهازك.
6. **فرط/نقص الملاءمة** — أربع شبكات بسعات وتنظيم مختلف تُدرّب فعلياً على نفس العيّنة وتُقارن فجوة التدريب/الاختبار.
7. **دوال التنشيط** — رسوم f وf′ الحقيقية، جدول قيم، softmax لمتجه مثال، وتجربة تلاشي التدرّج.
8. **البيانات والتصدير** — استيراد CSV حقيقي (أعمدة رقمية + عمود تصنيف نصي/رقمي، تقسيم 80/20، تطبيع)، وتصدير الأوزان JSON وسجل التدريب والتنبؤات والبيانات CSV وتقرير جلسة JSON.
9. **النظرية** — المعادلات المنفّذة فعلياً، مراجع علمية، وحدود نموذج موثقة.

> ⚠️ **صدق البيانات:** مجموعات moons/XOR/circles/blobs/spiral والانحدار وK-means الافتراضية عيّنات اصطناعية مولّدة رياضياً للتعليم وموسومة كذلك دائماً — ليست قياسات حقيقية. بياناتك الحقيقية تأتي من CSV أو صورك، وتُحسب محلياً فقط.

في المختبر مساعد **صابونة AI** 🔴 (كرة حمراء بعينين تتبعان المؤشر) يجيب محلياً عن المختبر وبياناتك الحية بالعربي والإنجليزي، والأسئلة العامة عبر خدمة صابونة — بلا أي مفتاح API منك أبداً.

### طريقة الاستخدام

1. افتح رابط المعاينة — لوحة التحكم في الصدارة.
2. اختر مجموعة البيانات وعدّل الطبقات المخفية (مثال `8,6`) ومعدل التعلم والزخم وحجم الدفعة.
3. اضغط «درّب» وراقب الخسارة والدقة وحدّ القرار وتنشيط العصبونات لنقطة الفحص.
4. جرّب التبويبات: انحدار، شجرة قرار، K-means، صورك، مقارنة الملاءمة، دوال التنشيط.
5. لبياناتك: تبويب «البيانات والتصدير» ← ارفع/الصق CSV ← اختر عمود التصنيف ← «حمّل ودرّب عليه»، ثم صدّر النتائج.
6. بدّل اللغة من الزر أعلى الصفحة (عربي RTL / إنجليزي LTR).

## English

An interactive university lab that really trains a neural network in your browser: true forward/backpropagation (gradients verified numerically against finite differences), mini-batch gradient descent with momentum, L2 regularisation and dropout, a live dashboard (epoch/loss/accuracy/parameters/gradient norm), a decision boundary drawn from the network's real predictions, and a live confusion matrix and first-layer weights (all weights in the JSON export).

Lab sections:

1. **Neural Network** — configurable MLP (up to 4 hidden layers × 64), tanh/ReLU/sigmoid/Leaky ReLU, softmax output with cross-entropy, tunable learning rate/momentum/batch/seed, and a probe point (for 2-D data) showing every neuron's activation.
2. **Regression** — Ridge-regularised polynomial solving the normal equations, R²/RMSE/MAE on a held-out test set, or from the first two numeric columns of a loaded CSV (x then y).
3. **Decision Trees** — a real CART tree (Gini/Entropy) on the current data, with tree structure and its decision boundary.
4. **K-means** — real Lloyd steps, k-means++ or random initialisation, inertia and silhouette coefficient (n≤400).
5. **Image Classification** — real colour features from your images' pixels (mean RGB, HSV saturation/value, colour histogram, mean Sobel edge magnitude) with a small locally trained MLP (12→10→2) and leave-one-out validation. **Not a trained CNN** — limits declared in the lab; your images never leave your device.
6. **Over/Underfitting** — four networks of different capacity/regularisation really train on the same sample; train/test gaps compared.
7. **Activations** — real f and f′ plots, value table, softmax of an example vector, vanishing-gradient experiment.
8. **Data & Export** — real CSV import (numeric features + text/numeric label, 80/20 split, normalisation); export weights JSON, training history/predictions/dataset CSV, session report JSON.
9. **Theory** — the actually implemented equations, scientific references, documented model limits.

> ⚠️ **Data honesty:** the default moons/XOR/circles/blobs/spiral, regression and K-means sets are mathematically generated synthetic teaching samples, always labelled as such — not real measurements. Your real data comes from your CSV or photos and is computed locally only.

The lab includes the **Sabouna AI** assistant 🔴 (red ball, eyes follow your pointer) answering locally about the lab and your live data in Arabic and English, with general questions via the Sabouna service — never any API key from you.

### How to use

1. Open the live preview — the dashboard is front and centre.
2. Pick a dataset, set hidden layers (e.g. `8,6`), learning rate, momentum and batch size.
3. Press **Train** and watch loss, accuracy, the decision boundary and probe activations.
4. Explore the tabs: regression, decision tree, K-means, your images, fit comparison, activations.
5. For your data: **Data & Export** tab → upload/paste CSV → choose the label column → **Load & train on it**, then export results.
6. Switch language with the top button (Arabic RTL / English LTR).

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — MURTAZA ENGINEERING & TECHNOLOGY LABS
