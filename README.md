# Handwritten Digits Clustering with K-Means
# خوشه‌بندی ارقام دست‌نویس با الگوریتم K-Means

**A bilingual (English–Persian), classroom-ready Jupyter workshop on unsupervised learning.**  
**یک کارگاه آموزشی دوزبانه (فارسی–انگلیسی) و آماده تدریس در Jupyter برای یادگیری بدون نظارت.**

This project introduces K-Means clustering using the handwritten digits dataset included in Scikit-learn. The notebook combines conceptual explanations, mathematical foundations, visualizations, evaluation metrics, controlled experiments, and student exercises.

این پروژه الگوریتم خوشه‌بندی K-Means را با استفاده از مجموعه‌داده ارقام دست‌نویس موجود در کتابخانه Scikit-learn آموزش می‌دهد. نوت‌بوک شامل توضیحات مفهومی، مبانی ریاضی، مصورسازی، معیارهای ارزیابی، آزمایش‌های کنترل‌شده و تمرین‌های دانشجویی است.

> **Important / نکته مهم:** This is an **unsupervised clustering** project, not a digit-recognition or classification model. K-Means groups samples based on their pixel-feature similarity without using digit labels during fitting. True labels are used afterward for evaluation and interpretation only.
>
> این پروژه برای **خوشه‌بندی بدون نظارت** است، نه تشخیص یا طبقه‌بندی ارقام. الگوریتم K-Means هنگام آموزش، نمونه‌ها را بر اساس شباهت ویژگی‌های پیکسلی گروه‌بندی می‌کند و از برچسب واقعی ارقام استفاده نمی‌کند. برچسب‌ها فقط پس از خوشه‌بندی و برای ارزیابی و تفسیر نتایج به کار می‌روند.

## Learning objectives | اهداف آموزشی

By completing this workshop, learners will be able to:

با تکمیل این کارگاه، فراگیران قادر خواهند بود:

- Explain the difference between supervised classification and unsupervised clustering. — تفاوت طبقه‌بندی نظارت‌شده و خوشه‌بندی بدون نظارت را توضیح دهند.
- Load and explore the built-in `sklearn.datasets.load_digits` dataset. — مجموعه‌داده داخلی `load_digits` را بارگذاری و بررسی کنند.
- Understand the 8×8 image representation and 64-dimensional feature vectors. — نمایش تصویری ۸×۸ و بردار ویژگی ۶۴بعدی را درک کنند.
- Fit K-Means with `k-means++` initialization and reproducible settings. — مدل K-Means را با مقداردهی اولیه `k-means++` و تنظیمات بازتولیدپذیر آموزش دهند.
- Visualize cluster centroids as 8×8 grayscale images. — مرکز خوشه‌ها را به شکل تصویر خاکستری ۸×۸ نمایش دهند.
- Explain why cluster IDs do not inherently correspond to digit labels. — توضیح دهند چرا شناسه خوشه‌ها ذاتاً با برچسب ارقام یکسان نیست.
- Evaluate clustering with ARI, NMI, Silhouette, and qualified matched accuracy. — کیفیت خوشه‌بندی را با ARI، NMI، Silhouette و دقت تطبیق‌یافته با تفسیر صحیح ارزیابی کنند.
- Use the Hungarian algorithm for one-to-one cluster/label matching. — از الگوریتم مجارستانی برای تطبیق یک‌به‌یک خوشه‌ها و برچسب‌ها استفاده کنند.
- Visualize the data in 2D and 3D with PCA. — داده‌ها را با PCA در دو و سه بُعد مصورسازی کنند.
- Inspect disagreements and compare experimental configurations. — نمونه‌های ناسازگار را بررسی و پیکربندی‌های آزمایشی را مقایسه کنند.
- Recognize the limitations of dimensionality reduction and unsupervised evaluation. — محدودیت‌های کاهش بُعد و ارزیابی خوشه‌بندی بدون نظارت را بشناسند.

## Dataset | مجموعه‌داده

The notebook uses Scikit-learn's built-in Digits dataset. No external download is required.

نوت‌بوک از مجموعه‌داده داخلی Digits در Scikit-learn استفاده می‌کند و نیازی به دانلود داده از منبع خارجی نیست.

| Property / ویژگی | Value / مقدار |
|---|---:|
| Samples / تعداد نمونه‌ها | 1,797 |
| Classes / تعداد کلاس‌ها | 10 (digits 0–9 / ارقام ۰ تا ۹) |
| Image dimensions / ابعاد تصویر | 8 × 8 |
| Features per sample / ویژگی هر نمونه | 64 |
| Pixel intensity range / دامنه شدت پیکسل | 0–16 |

## Repository structure | ساختار مخزن

```text
handwritten-digits-kmeans-workshop/
├── handwritten_digits_kmeans_workshop.ipynb
├── README.md
├── LICENSE
├── requirements.txt
└── .gitignore
```

## Quick start | شروع سریع

### 1. Clone the repository | دریافت مخزن

```bash
git clone https://github.com/farahbakhsh3/handwritten-digits-kmeans-workshop.git
cd handwritten-digits-kmeans-workshop
```

### 2. Create and activate a virtual environment | ساخت و فعال‌سازی محیط مجازی

```bash
python -m venv .venv
```

**Windows PowerShell:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies | نصب وابستگی‌ها

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter | اجرای Jupyter

```bash
jupyter lab
```

Open `handwritten_digits_kmeans_workshop.ipynb` and run the notebook from top to bottom.

فایل `handwritten_digits_kmeans_workshop.ipynb` را باز کنید و سلول‌ها را به‌ترتیب از ابتدا تا انتها اجرا کنید.

You can also launch the classic Notebook interface:

همچنین می‌توانید رابط کلاسیک Jupyter Notebook را اجرا کنید:

```bash
jupyter notebook
```

## Notebook contents | سرفصل‌های نوت‌بوک

1. Environment setup and imports — آماده‌سازی محیط و واردکردن کتابخانه‌ها
2. Dataset loading and structure — بارگذاری و ساختار مجموعه‌داده
3. Exploratory data analysis — تحلیل اکتشافی داده‌ها
4. K-Means intuition and objective function — منطق الگوریتم و تابع هدف K-Means
5. Baseline clustering in the original 64-dimensional space — خوشه‌بندی پایه در فضای اصلی ۶۴بعدی
6. Centroid visualization — نمایش بصری مرکز خوشه‌ها
7. Clustering evaluation — ارزیابی کیفیت خوشه‌بندی
8. Confusion matrix and Hungarian matching — ماتریس درهم‌ریختگی و تطبیق با الگوریتم مجارستانی
9. PCA 2D and 3D visualization — مصورسازی دوبعدی و سه‌بعدی با PCA
10. Disagreement and error inspection — بررسی نمونه‌های ناسازگار و خطاها
11. Experiments with different values of K — آزمایش با مقادیر مختلف K
12. Raw pixels vs. StandardScaler — مقایسه پیکسل خام با StandardScaler
13. PCA before K-Means vs. PCA for visualization — مقایسه کاهش بُعد پیش از K-Means با PCA صرفاً برای مصورسازی
14. Initialization sensitivity — بررسی حساسیت به مقداردهی اولیه
15. Optional supervised KNN comparison — مقایسه اختیاری با KNN نظارت‌شده
16. Discussion questions and student exercises — پرسش‌های بحث و تمرین‌های دانشجویی

## Evaluation: important caveats | ارزیابی: نکات و محدودیت‌های مهم

### Cluster labels are arbitrary | شناسه خوشه‌ها دلخواه است

K-Means cluster IDs are identifiers, not semantic digit labels. Cluster 0 does not inherently mean digit 0. Therefore, directly comparing `clusters == y` is not a valid digit-accuracy calculation.

شناسه خوشه‌های K-Means صرفاً شناسه هستند و معنای برچسب واقعی رقم را ندارند. برای مثال، خوشه صفر لزوماً شامل رقم صفر نیست. بنابراین مقایسه مستقیم `clusters == y` معیار معتبری برای محاسبه دقت تشخیص رقم محسوب نمی‌شود.

### Hungarian-matched accuracy | دقت پس از تطبیق با الگوریتم مجارستانی

The notebook uses `scipy.optimize.linear_sum_assignment` to find a one-to-one mapping between clusters and true labels. This matched accuracy is useful for classroom interpretation, but it is **not equivalent to ordinary supervised classification accuracy**. A one-to-one mapping can conceal the fact that a cluster may contain multiple digits or that one digit may be split across multiple clusters.

در این نوت‌بوک از `scipy.optimize.linear_sum_assignment` برای یافتن نگاشت یک‌به‌یک میان خوشه‌ها و برچسب‌های واقعی استفاده می‌شود. این دقت تطبیق‌یافته برای تفسیر آموزشی مفید است، اما **معادل دقت معمول در طبقه‌بندی نظارت‌شده نیست**. نگاشت یک‌به‌یک ممکن است این واقعیت را پنهان کند که یک خوشه چند رقم متفاوت را در خود جای داده یا یک رقم میان چند خوشه تقسیم شده است.

### Complementary metrics | معیارهای مکمل

- **Adjusted Rand Index (ARI):** Measures agreement between two partitions while adjusting for chance. — میزان توافق دو افراز را با تعدیل اثر توافق تصادفی می‌سنجد.
- **Normalized Mutual Information (NMI):** Measures shared information between cluster assignments and true labels. — اطلاعات مشترک میان تخصیص خوشه‌ها و برچسب‌های واقعی را اندازه‌گیری می‌کند.
- **Silhouette Score:** Measures geometric cohesion and separation without requiring true labels. — انسجام و جدایی هندسی خوشه‌ها را بدون نیاز به برچسب واقعی ارزیابی می‌کند.

Use multiple metrics and inspect the samples. No single score fully describes clustering quality.

از چند معیار به‌صورت هم‌زمان استفاده کنید و نمونه‌ها را نیز بررسی کنید. هیچ معیار واحدی به‌تنهایی تمام ابعاد کیفیت خوشه‌بندی را نشان نمی‌دهد.

### PCA in the baseline experiment | نقش PCA در آزمایش پایه

The main K-Means model is fitted on the original 64-dimensional feature vectors. PCA is then used to project samples into 2D or 3D for visualization. These projections preserve only part of the original variance; apparent overlap in a plot does not necessarily imply the same degree of overlap in the original feature space.

مدل اصلی K-Means روی بردارهای ویژگی ۶۴بعدیِ فضای اصلی آموزش داده می‌شود. سپس PCA فقط برای نگاشت نمونه‌ها به فضای دوبعدی یا سه‌بعدی و نمایش بصری به کار می‌رود. این نگاشت‌ها فقط بخشی از واریانس داده را حفظ می‌کنند؛ بنابراین هم‌پوشانی ظاهری در نمودار لزوماً به معنای همان میزان هم‌پوشانی در فضای اصلی ویژگی‌ها نیست.

The notebook also includes a separate experiment in which PCA is applied **before** K-Means. These are two different pipelines and should not be confused.

در نوت‌بوک آزمایش جداگانه‌ای نیز وجود دارد که در آن PCA **پیش از** اجرای K-Means اعمال می‌شود. این دو فرایند متفاوت‌اند و نباید با یکدیگر اشتباه گرفته شوند.

### Train/test caveat | نکته مربوط به داده آموزش و آزمون

The primary experiment clusters the complete dataset and uses labels afterward for descriptive evaluation. It is not a held-out generalization benchmark. An optional section demonstrates a more careful train/test workflow: fit K-Means on the training split, learn the cluster-to-digit mapping using training labels only, and apply that mapping unchanged to the test split.

در آزمایش اصلی، کل مجموعه‌داده خوشه‌بندی می‌شود و سپس از برچسب‌ها برای ارزیابی توصیفی استفاده می‌شود. این آزمایش، معیار سنجش تعمیم‌پذیری روی داده آزمون مستقل نیست. در یک بخش اختیاری، روند دقیق‌تری نمایش داده شده است: آموزش K-Means روی بخش آموزش، یادگیری نگاشت خوشه به رقم فقط با استفاده از برچسب‌های بخش آموزش و اعمال همان نگاشت بدون تغییر روی بخش آزمون.

## Suggested classroom plan | برنامه پیشنهادی تدریس

| Session / جلسه | Topic / موضوع | Time / زمان |
|---|---|---:|
| 1 | Classification vs. clustering; dataset exploration — طبقه‌بندی در برابر خوشه‌بندی و بررسی داده | 20 min |
| 2 | K-Means intuition and baseline — منطق K-Means و پیاده‌سازی پایه | 25 min |
| 3 | Centroids and evaluation metrics — مرکز خوشه‌ها و معیارهای ارزیابی | 25 min |
| 4 | PCA 2D/3D visualization — مصورسازی دوبعدی و سه‌بعدی PCA | 20 min |
| 5 | Error analysis and experiments — تحلیل خطا و آزمایش‌ها | 30 min |
| 6 | Student exercises and discussion — تمرین و گفت‌وگوی کلاسی | 20 min |

## Student exercises | تمرین‌های دانشجویی

1. Before running K-Means, predict which digits may be grouped together. — پیش از اجرای K-Means پیش‌بینی کنید کدام ارقام ممکن است در یک خوشه قرار گیرند.
2. Change K from 2 to 15 and compare ARI and NMI. — مقدار K را از ۲ تا ۱۵ تغییر دهید و ARI و NMI را مقایسه کنید.
3. Compare raw pixel features with StandardScaler. — ویژگی‌های پیکسل خام را با خروجی StandardScaler مقایسه کنید.
4. Visualize the centroids and explain why some are ambiguous. — مرکز خوشه‌ها را نمایش دهید و دلیل مبهم‌بودن برخی از آن‌ها را توضیح دهید.
5. Inspect the cluster with the highest mixture of true labels. — خوشه‌ای را که بیشترین ترکیب از برچسب‌های واقعی را دارد بررسی کنید.
6. Explain why 3D PCA is not a complete representation of the original 64D space. — توضیح دهید چرا PCA سه‌بعدی نمایش کاملی از فضای اصلی ۶۴بعدی نیست.
7. Compare K-Means with Agglomerative Clustering or Gaussian Mixture Models. — K-Means را با خوشه‌بندی تجمعی یا مدل‌های مخلوط گاوسی مقایسه کنید.
8. Repeat experiments with different random seeds and discuss stability. — آزمایش‌ها را با seedهای تصادفی متفاوت تکرار و پایداری نتایج را بررسی کنید.

## Requirements | پیش‌نیازها

See [`requirements.txt`](requirements.txt) for the Python dependencies. The project is designed for **Python 3.10 or newer**.

برای مشاهده وابستگی‌های پایتون به فایل [`requirements.txt`](requirements.txt) مراجعه کنید. این پروژه برای **Python نسخه 3.10 یا جدیدتر** طراحی شده است.

## References | منابع

- [Scikit-learn Digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)
- [Scikit-learn clustering guide](https://scikit-learn.org/stable/modules/clustering.html)
- [Scikit-learn PCA guide](https://scikit-learn.org/stable/modules/decomposition.html)
- [SciPy linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html)

## License | مجوز

This project is licensed under the **GNU General Public License v3.0 only** (`GPL-3.0-only`). See [`LICENSE`](LICENSE).

این پروژه تحت مجوز **GNU General Public License نسخه ۳، فقط همین نسخه** (`GPL-3.0-only`) منتشر شده است. متن کامل مجوز در فایل [`LICENSE`](LICENSE) قرار دارد.

The correct SPDX identifier is `GPL-3.0-only`.

شناسه استاندارد SPDX برای این مجوز `GPL-3.0-only` است.

---

**Educational material.** Results may vary depending on library versions and algorithm initialization.

**محتوای آموزشی:** نتایج ممکن است با توجه به نسخه کتابخانه‌ها و نحوه مقداردهی اولیه الگوریتم متفاوت باشند.
