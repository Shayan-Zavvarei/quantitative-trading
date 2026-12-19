# What is Quantitative Trading?

از اینجا به بعد وارد ساختار واقعی یک سسیستم معاملاتی کمی میشیم،‌ به طور مشخص یاد میگیریم که چطوری یک فرضیه درباره رفتار بازار رو به یک مدل ریاضی،‌ یک استراتژی معاملاتی و در نهایت یک **سیستم قابل ارزیابی** تبدیل کنیم.
## **Module 01 — Foundations of Quantitative Finance & Trading**

### Chapter 1.2

### **What Is Quantitative Trading?**
معاملات کمی چیست و چگونه یک سیستم معاملاتی مبتنی بر داده و مدل ریاضی ساخته می‌شود؟
- Theory
- Mathematics
- Statistics
- Python
- Research
**هدف فصل:** درک ساختار یک سیستم Quantitative Trading، شناخت اجزای یک استراتژی و یادگیری **تفاوت بین پیش‌بینی بازار و تولید سود معاملاتی**.
## **1. Learning Objectives**
در پایان این فصل باید بتوانی:
1. مفهوم Quantitative Trading را به‌صورت دقیق تعریف کنی.
2. تفاوت Quantitative Trading، Algorithmic Trading و Systematic Trading را توضیح بدهی.
3. اجزای یک Quantitative Trading System را شناسایی کنی.
4. تفاوت بین Market Prediction، Trading Signal و Trading Decision را درک کنی.
5. مفهوم Trading Edge را از نظر آماری و اقتصادی تعریف کنی.
6. رابطه بین Signal، Position Sizing، Transaction Costs و Profitability را تحلیل کنی.
7. یک مدل معاملاتی ساده را با Python از ابتدا پیاده‌سازی کنی.
8. تشخیص بدهی که چرا یک مدل پیش‌بینی‌کننده خوب الزاماً یک استراتژی سودآور نیست.
## **2. Conceptual Foundations**
### **2.1. تعریف Quantitative Trading**

ابتدا تعریف دقیق‌تری ارائه کنیم.
مبحث **Quantitative Trading** عبارت است از **طراحی**، **توسعه**، **ارزیابی** و **اجرای** تصمیمات معاملاتی با استفاده از مدل‌های ریاضی، آماری، محاسباتی و داده‌های مالی.
در این رویکرد، تصمیمات معاملاتی باید بر اساس قواعدی مشخص و قابل بررسی اتخاذ شوند، نه صرفاً بر اساس شهود یا برداشت ذهنی معامله‌گر.
به‌عنوان مثال، فرض کن می‌خواهیم روی جفت‌ارز EUR/USD معامله کنیم.
یک معامله‌گر ممکن است بگوید:
«به نظر می‌رسد قیمت به‌اندازه کافی پایین آمده و احتمالاً صعود می‌کند.»

اما یک Quantitative Researcher باید این فرضیه را به شکل قابل آزمون تعریف کند:

- آیا کاهش قیمت در گذشته معمولاً با بازگشت قیمت همراه بوده است؟
- در چه شرایطی این رفتار اتفاق افتاده؟
- **احتمال** بازگشت قیمت چقدر بوده است؟
- متوسط بازده پس از وقوع این وضعیت چقدر بوده؟
- پراکندگی بازده‌ها چقدر است؟
- **آیا این رفتار پس از لحاظ کردن Spread و Commission همچنان وجود دارد؟**
- آیا این رفتار در داده‌های خارج از نمونه نیز مشاهده می‌شود؟
تفاوت اصلی در این است که فرضیه باید قابلیت رد شدن داشته باشد.

در علم، یک فرضیه که هیچ آزمایشی نتواند آن را رد کند، ارزش تجربی محدودی دارد. در Quantitative Trading نیز باید بتوانیم مشخص کنیم چه شواهدی نشان می‌دهند استراتژی ما کار نمی‌کند.
#### **مثال: تبدیل یک ایده به فرضیه قابل آزمون**

فرضیه اولیه:
«وقتی EUR/USD بیش از حد کاهش پیدا می‌کند، احتمال بازگشت قیمت افزایش می‌یابد.»
این عبارت هنوز برای طراحی یک استراتژی کافی نیست.

باید آن را عملیاتی کنیم:

1. کاهش قیمت را چگونه تعریف می‌کنیم؟
2. بازه زمانی اندازه‌گیری چیست؟
3. بازگشت قیمت را در چه افقی بررسی می‌کنیم؟
4. چه شرایطی برای ورود لازم است؟
5. چه زمانی از معامله خارج می‌شویم؟

برای مثال:

فرض کنیم **بازده لگاریتمی پنج‌دقیقه‌ای** بازار را محاسبه می‌کنیم:
$$
r_t=\ln\left(\frac{P_t}{P_{t-1}}\right)
$$
سپس یک **شاخص استانداردشده از بازده‌ها** تعریف می‌کنیم:
$$
Z_t=\frac{r_t-\mu_t}{\sigma_t}
$$
که در آن:
- بازده فعلی:  $r_t$
- میانگین بازده در پنجره گذشته: $\mu_t$
- انحراف معیار بازده در پنجره گذشته: $\sigma_t$
- مقدار استانداردشده بازده: $Z_t$
اگر:
$$
Z_t<-2
$$
می‌توانیم این **وضعیت را به‌عنوان یک حرکت منفی غیرمعمول** تعریف کنیم.
اما هنوز نمی‌توانیم نتیجه بگیریم که باید خرید کنیم!
باید بررسی کنیم آیا پس از وقوع چنین رویدادی، **بازده آینده به‌طور معناداری مثبت می‌شود یا خیر.**
این دقیقاً نقطه شروع Quantitative Research است.
## **2.2. Quantitative Trading vs Algorithmic Trading vs Systematic Trading**

این سه مفهوم به یکدیگر نزدیک‌اند، اما یکسان نیستند.
### **A. Quantitative Trading**
تمرکز اصلی بر استفاده از **مدل‌های کمی برای تحلیل بازار** و تصمیم‌گیری معاملاتی است.
مثال:
- Statistical Arbitrage
- Mean Reversion
- Momentum
- Factor-Based Trading
- Machine Learning-Based Trading
### **B. Algorithmic Trading**
تمرکز اصلی بر **اجرای معاملات با استفاده از الگوریتم‌های کامپیوتری** است.

مثلاً الگوریتمی طراحی می‌کنیم که:
- سفارش خرید ثبت کند.
- حجم سفارش را محاسبه کند.
- سفارش را اصلاح کند.
- حد ضرر را مدیریت کند.
- سفارش را لغو کند.
بحث Algorithmic Trading بیشتر به مسئله **اجرای سفارش و خودکارسازی** فرایند معامله مربوط می‌شود.
### **C. Systematic Trading**
در Systematic Trading تصمیمات معاملاتی بر اساس **مجموعه‌ای از قواعد مشخص و تکرارپذیر** گرفته می‌شوند.
این قواعد می‌توانند ساده یا پیچیده باشند.
برای مثال:
$$
\text{If } MA_{20}>MA_{50} \Rightarrow \text{Long}
$$
این یک قانون معاملاتی سیستماتیک است، حتی اگر از مدل آماری پیچیده‌ای استفاده نکند.
### **مقایسه**

| ویژگی             | Quantitative  | Algorithmic         | Systematic  |
| ----------------- | ------------- | ------------------- | ----------- |
| مدل ریاضی و آماری | محوری         | اختیاری             | اختیاری     |
| اجرای خودکار      | الزامی نیست   | محوری               | الزامی نیست |
| قواعد مشخص        | معمولاً بله   | بله                 | بله         |
| پژوهش آماری       | بسیار مهم     | ممکن است محدود باشد | بسته به روش |
| تمرکز اصلی        | تحلیل و تصمیم | اجرا                | نظم و قواعد |

این مفاهیم می‌توانند با یکدیگر ترکیب شوند.

برای مثال، یک سیستم Quantitative Systematic Trading می‌تواند از مدل آماری برای تولید سیگنال و از الگوریتم برای اجرای سفارش استفاده کند.

**نکته مهم:** یک ربات معاملاتی لزوماً یک سیستم Quantitative Trading نیست. اگر فقط چند شرط تکنیکال را خودکار اجرا کند، ممکن است صرفاً یک Automated Trading Bot باشد.
# **3. Anatomy of a Quantitative Trading System**

حالا به مهم‌ترین بخش مفهومی این فصل می‌رسیم.
یک سیستم معاملاتی کمی را می‌توان به چند لایه مستقل تقسیم کرد.
## **Architecture of a Quantitative Trading System**

**1. Market Data**
Prices · Volume · Order Book · Economic Data
**2. Data Processing & Feature Engineering**
Cleaning · Returns · Indicators · Features
**3. Alpha Model / Signal Generation**
Prediction · Statistical Relationships · Expected Returns
**4. Portfolio Construction & Risk Management**
Position Sizing · Exposure · Risk Limits
**5. Execution Engine**
Orders · Slippage · Spread · Commission
**6. Performance Evaluation & Monitoring**
PnL · **Drawdown** · Sharpe Ratio · Stability · Diagnostics
اجازه بده هر بخش را با دقت بررسی کنیم.
### **3.1. Market Data**
هر سیستم معاملاتی به داده نیاز دارد.
داده‌های مالی می‌توانند شامل موارد زیر باشند:
**Price Data**
- Open
- High
- Low
- Close
- Adjusted Close
که همه این موارد ساختار یک کندل را برای ما تشکیل میدهد. 

**Volume Data**
- Trading Volume
- Tick Volume
- Trade Count

**Market Microstructure Data**

- Bid Price
- Ask Price
- Bid-Ask Spread
- Order Book
- Trade Flow

**Macroeconomic Data**

- Interest Rates
- Inflation
- Employment
- GDP
- Central Bank Announcements

یک نکته بسیار مهم در پژوهش کمی این است که کیفیت مدل تا حد زیادی به کیفیت داده وابسته است. طبق معمول همه کار هایی که با دیتا انجام می‌شود. **مدل ما آنقدر خوب است که دیتای ما خوب باشد**
فرض کن یک مدل پیش‌بینی بسیار پیچیده طراحی کرده‌ای، اما در داده‌هایت:

- قیمت‌های تکراری وجود دارند.
- زمان‌بندی کندل‌ها اشتباه است.
- داده‌های Missing به‌درستی مدیریت نشده‌اند.
- اختلاف زمانی بازارها لحاظ نشده است.
- اطلاعات آینده به اشتباه وارد داده‌های گذشته شده‌اند.

در این شرایط حتی یک مدل ریاضی کاملاً درست هم می‌تواند نتایج بی‌اعتبار تولید کند.

این مسئله را در آینده در فصل‌های مربوط به Data Engineering و Backtesting عمیق‌تر بررسی خواهیم کرد.
### **3.2. Data Processing & Feature Engineering**
داده خام لزوماً برای مدل‌سازی مناسب نیست.
فرض کن داده اولیه ما چنین ساختاری دارد:

| Time  | Close  |
| ----- | ------ |
| 10:00 | 1.1000 |
| 10:05 | 1.1010 |
| 10:10 | 1.0990 |
| 10:15 | 1.1020 |
می‌توانیم از آن ویژگی‌های مختلفی استخراج کنیم.

مثلاً بازده:
$$
r_t=\frac{P_t-P_{t-1}}{P_{t-1}}
$$
یا بازده لگاریتمی:
$$
r_t=\ln(P_t/P_{t-1})
$$
یا Volatility:
$$
\sigma_t= \sqrt{ \frac{1}{n-1} \sum_{i=1}^{n}(r_i-\bar r)^2 }
$$

همچنین می‌توانیم ویژگی‌هایی مانند موارد زیر بسازیم:
- Moving Average
- Rolling Volatility
- Momentum
- RSI
- Historical Range
- Volume Changes

این ویژگی‌ها را در Machine Learning با عنوان **Features** می‌شناسیم.

اما یک موضوع بسیار مهم وجود دارد:
هر Feature باید فقط از اطلاعاتی ساخته شود که **در زمان تصمیم‌گیری واقعاً در دسترس بوده‌اند.**

اگر از اطلاعات آینده استفاده کنیم، دچار **Look-Ahead Bias** می‌شویم.
## **3.3. Alpha Model and Signal Generation**

اینجا به یکی از مهم‌ترین مفاهیم در Quantitative Trading می‌رسیم: **Alpha**.

**در این دوره، منظور ما از Alpha یک منبع بازده اضافی نسبت به معیار یا بازده مورد انتظار مبنا است؛ البته تعریف دقیق آن به مدل ارزیابی بستگی دارد.**
به طور ساده آن فیچر اضافی‌ای که نسبت به فیچرهای پایه مقایسه میشود.
یک Alpha Model تلاش می‌کند فرصتی را شناسایی کند که بتوان از آن بازده معاملاتی کسب کرد.
مثلاً:
- قیمت پس از یک حرکت شدید تمایل به بازگشت دارد.
- دارایی‌هایی که اخیراً عملکرد بهتری داشته‌اند، در یک افق مشخص به عملکرد بهتر ادامه می‌دهند.
- دو دارایی که رابطه آماری بلندمدت دارند، ممکن است موقتاً از رابطه خود منحرف شوند.
این‌ها فرضیه‌هایی هستند که باید با داده بررسی شوند.
### **تفاوت Prediction و Signal**

فرض کن مدل ما پیش‌بینی می‌کند بازده آینده EUR/USD برابر با 0.05% خواهد بود.
$$
\widehat{E}[r_{t+1}\mid\mathcal F_t]=0.0005
$$
آیا باید خرید کنیم؟
نه لزوماً.

زیرا اگر هزینه انجام معامله 0.08% باشد، این معامله از نظر اقتصادی جذاب نیست.
بنابراین:
$$
\text{Prediction}\neq\text{Trading Signal}
$$
پس Prediction خروجی مدل پیش‌بینی است.
اما Trading Signal نتیجه تبدیل پیش‌بینی به یک دستور یا وضعیت معاملاتی است.
برای مثال:
$$
S_t= \begin{cases} +1 & \hat{\mu}_t>c\\ 0 & -c\leq\hat{\mu}_t\leq c\\ -1 & \hat{\mu}_t<-c \end{cases}
$$
که در آن:

- $S_t=+1$): سیگنال خرید
- $S_t=0$: عدم ورود
- $S_t=-1$: سیگنال فروش
- $\hat{\mu}_t$: بازده مورد انتظار تخمین‌زده‌شده
- $c$: آستانه تصمیم‌گیری

آستانه \(c\) می‌تواند با در نظر گرفتن هزینه‌ها، ریسک و عدم قطعیت تخمین انتخاب شود.
### **نکته پژوهشی**
مدلی که جهت حرکت بازار را درست پیش‌بینی می‌کند، الزاماً Alpha ندارد.

برای مثال ممکن است مدل در 60% معاملات جهت را درست تشخیص دهد، اما در 40% معاملات اشتباه خود ضررهای بسیار بزرگی تولید کند.
به همین دلیل Accuracy به‌تنهایی معیار مناسبی برای سنجش کیفیت یک استراتژی نیست.
### **3.4. Portfolio Construction & Position Sizing**

بعد از تولید سیگنال باید تصمیم بگیریم چه مقدار سرمایه درگیر معامله شود.
این مسئله با عنوان Position Sizing شناخته می‌شود.
فرض کن یک مدل سیگنال خرید صادر کرده است.
سه سؤال داریم:
1. آیا باید وارد معامله شویم؟
2. چه مقدار سرمایه اختصاص دهیم؟
3. چه میزان ریسک را بپذیریم؟
این سه سؤال الزاماً پاسخ یکسانی ندارند.
#### **مثال**
فرض کن سرمایه حساب برابر است با:
$$
W=10,000\ \text{USD}
$$
و تصمیم گرفته‌ایم در هر معامله **حداکثر 1% سرمایه را در معرض زیان** قرار دهیم.

بنابراین:
$$
R_{\max}=0.01\times10,000=100
$$
اگر فاصله Entry تا Stop Loss برابر 50 pip باشد و ارزش هر pip برای یک واحد حجم معاملاتی مشخص، 2 دلار باشد، **حجم معامله** از رابطه زیر محاسبه می‌شود:
$$
Q=\frac{R_{\max}}{d\times V_{\text{pip}}}
$$
در این مثال:
$$
Q=\frac{100}{50\times2}=1
$$
این محاسبه یک مدل ساده Position Sizing است.
در عمل باید Contract Size، Currency Conversion، هزینه‌ها و مشخصات بروکر نیز لحاظ شوند.
نکته مهم: یک استراتژی ممکن است سیگنال‌های خوبی تولید کند، اما با Position Sizing نامناسب به یک سیستم زیان‌ده تبدیل شود.
### **3.5. Execution Engine**

حتی اگر تمام مراحل قبلی درست باشند، هنوز معامله‌ای انجام نشده است.
بنابراین Execution Engine مسئول تبدیل **تصمیم معاملاتی به سفارش واقعی** است.
مثلاً مدل می‌گوید باید یک واحد EUR/USD خریداری کنیم.
اما سفارش چگونه اجرا شود؟
- Market Order؟
- Limit Order؟
- Stop Order؟
- اجرای یک‌باره یا تقسیم سفارش؟
- در چه قیمتی؟
- با چه میزان Slippage؟

این موضوع به Market Microstructure مربوط است.
یکی از مهم‌ترین هزینه‌ها در این مرحله **Transaction Costs** است.
هزینه معاملات می‌تواند شامل موارد زیر باشد:
$$
C_{\text{total}}= C_{\text{spread}}+ C_{\text{commission}}+ C_{\text{slippage}}+ C_{\text{other}}
$$
در بازارهایی مانند Forex و CFD، Spread و Slippage می‌توانند تأثیر بسیار زیادی بر نتیجه نهایی داشته باشند.
بنابراین اگر یک استراتژی روی داده‌های تاریخی سودآور باشد، اما هزینه‌های واقعی را لحاظ نکرده باشیم، هنوز نمی‌توانیم آن را سودآور بدانیم.
## **4. Mathematical Development**
حالا می‌خواهیم ساختار یک استراتژی معاملاتی را به زبان ریاضی بیان کنیم.
### **4.1. Strategy as a Mathematical Function**

یک استراتژی معاملاتی را می‌توان به‌صورت یک تابع تعریف کرد:
$$
\pi:\mathcal F_t\rightarrow a_t
$$
که در آن:

- $\pi$: Trading Policy یا سیاست معاملاتی
- $\mathcal F_t$: اطلاعات موجود تا زمان $t$
- $a_t$: تصمیم معاملاتی در زمان $t$

این تصمیم می‌تواند شامل موارد زیر باشد:
- خرید
- فروش
- عدم ورود
- تعیین حجم
- خروج از معامله
در یک مدل ساده‌تر می‌توانیم بنویسیم:
$$
w_t=\pi(X_t;\theta)
$$
که در آن:
- $(X_t$: بردار ویژگی‌های بازار
- $\theta$: پارامترهای استراتژی
- $w_t$: وزن یا موقعیت معاملاتی

برای مثال:
$$
X_t= \begin{bmatrix} r_t\\ \sigma_t\\ MA_t\\ RSI_t \end{bmatrix}
$$
در یک مدل خطی ساده:
$$
w_t=\beta_0+\beta_1X_{1,t}+\cdots+\beta_kX_{k,t}
$$
البته در عمل ممکن است برای محدود کردن وزن، از تابعی مانند Tanh یا Clipping استفاده کنیم.
مثلاً:
$$
w_t=\tanh(\beta_0+\beta^TX_t)
$$
در این حالت:
$$
[ -1<w_t<1 ]
$$
و مدل نمی‌تواند موقعیت معاملاتی نامحدود ایجاد کند.
این یک مثال ساده از تبدیل ویژگی‌های بازار به موقعیت معاملاتی است.
### **4.2. Gross Return vs Net Return**
این قسمت بسیار مهم است.
فرض کن استراتژی ما در یک دوره بازدهی مثبت تولید کرده است.
آیا این بازده تماماً متعلق به ماست؟
خیر؛ باید هزینه معاملات را کم کنیم.
بازده ناخالص یا همان Gross Return:
$$
R_t^{gross}=w_{t-1}r_t
$$
در اینجا:
- $w_{t-1}$: موقعیت معاملاتی تعیین‌شده در زمان قبل
- $r_t$: بازده دارایی در دوره فعلی

چرا از $w_{t-1}$ استفاده می‌کنیم؟
زیرا اگر تصمیم معاملاتی در زمان $t-1$ گرفته شده باشد، موقعیت آن تصمیم در بازده دوره بعد اثر می‌گذارد.
این یک نکته مهم زمانی است که در Backtesting باید رعایت شود.
بازده خالص یا همان Net Return: عملا همان Gross است اما هزینه های هر معامله از آن کم شده است.
$$
R_t^{net} = w_{t-1}r_t-C_t
$$
که $C_t$ هزینه معاملات در دوره مربوطه است.
در مدل ساده‌ای که هزینه متناسب با تغییر موقعیت است:
$C_t=c|w_t-w_{t-1}|$
بنابراین:
$$
R_t^{net} = w_{t-1}r_t - c|w_t-w_{t-1}|
$$
این مدل ساده فرض می‌کند هزینه متناسب با مقدار تغییر موقعیت است.

در واقعیت، هزینه ممکن است به نقدشوندگی، حجم سفارش، نوسان بازار و شرایط اجرای سفارش نیز وابسته باشد.

### **مثال عددی**

فرض کن:

- سرمایه اولیه: 10,000 دلار
    
- موقعیت معاملاتی: Long
    
- بازده دارایی: 0.5%
    
- هزینه ورود و خروج مجموعاً: 0.1% از سرمایه
    

اگر تمام سرمایه را درگیر معامله کرده باشیم:

\[ R^{gross}=1\times0.005=0.005 \]

یعنی 0.5%.

بازده خالص:

\[ R^{net}=0.005-0.001=0.004 \]

یعنی 0.4%.

سود ناخالص:

\[ 10,000\times0.005=50 \]

سود خالص:

\[ 10,000\times0.004=40 \]

بنابراین 10 دلار از سود معامله صرف هزینه‌ها شده است.

**نتیجه:** ما استراتژی را بر اساس Net Return ارزیابی می‌کنیم، نه صرفاً Gross Return.

## **4.3. Expected Trading Return**

حالا فرض کن یک استراتژی معاملات متعددی انجام می‌دهد.

می‌خواهیم بدانیم بازده مورد انتظار آن چقدر است.

برای ساده‌سازی، فرض کن هر معامله دو نتیجه ممکن دارد:

- معامله برنده
    
- معامله بازنده
    

تعریف می‌کنیم:

- \(p\): احتمال برد
    
- \(1-p\): احتمال باخت
    
- \(W\): میانگین سود معاملات برنده
    
- \(L\): میانگین قدرمطلق زیان معاملات بازنده
    

در این حالت:

\[ E[X]=pW-(1-p)L \]

این رابطه را می‌توان با استفاده از تعریف Expected Value استخراج کرد.

فرض کن متغیر تصادفی سود هر معامله برابر باشد با:

\[ X= \begin{cases} W & \text{with probability }p\\ -L & \text{with probability }1-p \end{cases} \]

طبق تعریف امید ریاضی:

\[ E[X]=\sum_i x_ip_i \]

پس:

\[ E[X]=Wp+(-L)(1-p) \]

در نتیجه:

\[ \boxed{E[X]=pW-(1-p)L} \]

این رابطه یکی از پایه‌ای‌ترین روابط در ارزیابی استراتژی‌های معاملاتی است.

### **مثال**

فرض کن:

- Win Rate = 45%
    
- Average Win = 3R
    
- Average Loss = 1R
    

در اینجا R واحد اندازه‌گیری ریسک اولیه هر معامله است.

بنابراین:

\[ E[X]=0.45(3)-0.55(1) \]

\[ E[X]=1.35-0.55 \]

\[ \boxed{E[X]=0.8R} \]

یعنی به‌طور متوسط، هر معامله 0.8 برابر ریسک اولیه سود مورد انتظار دارد.

حالا اگر همین استراتژی 70% Win Rate داشته باشد، اما:

\[ W=0.5R,\quad L=1R \]

آنگاه:

\[ E[X]=0.7(0.5)-0.3(1) \]

\[ E[X]=0.35-0.3=0.05R \]

بنابراین استراتژی اول با Win Rate پایین‌تر، Expected Value بسیار بیشتری دارد.

این یکی از دلایلی است که نباید کیفیت استراتژی را صرفاً با Win Rate اندازه‌گیری کنیم.

## **4.4. Break-Even Win Rate**

حالا سؤال مهم‌تری مطرح می‌شود:

حداقل Win Rate مورد نیاز برای سودده بودن یک استراتژی چقدر است؟

از رابطه Expected Value شروع می‌کنیم:

\[ E[X]=pW-(1-p)L \]

در نقطه سربه‌سر:

\[ E[X]=0 \]

پس:

\[ pW-(1-p)L=0 \]

پرانتز را باز می‌کنیم:

\[ pW-L+pL=0 \]

جملات دارای \(p\) را کنار هم قرار می‌دهیم:

\[ p(W+L)=L \]

بنابراین:

\[ \boxed{p_{BE}=\frac{L}{W+L}} \]

این رابطه، Break-Even Win Rate را نشان می‌دهد.

### **مثال: استراتژی با Risk-to-Reward برابر 1:3**

اگر:

\[ W=3R,\quad L=1R \]

آنگاه:

\[ p_{BE}=\frac{1}{3+1}=0.25 \]

پس:

\[ \boxed{p_{BE}=25\%} \]

یعنی در مدل ساده و بدون هزینه، با Win Rate بیشتر از 25%، Expected Value مثبت خواهیم داشت.

اما این نتیجه به‌تنهایی اثبات نمی‌کند که استراتژی واقعاً سودآور است.

چرا؟

چون هنوز Transaction Costs را وارد نکرده‌ایم.

### **وارد کردن هزینه معاملات**

فرض کن هزینه هر معامله برابر با \(C\) باشد.

در این صورت:

\[ E[X]=pW-(1-p)L-C \]

در نقطه سربه‌سر:

\[ pW-(1-p)L-C=0 \]

با باز کردن پرانتز:

\[ pW-L+pL-C=0 \]

پس:

\[ p(W+L)=L+C \]

بنابراین:

\[ \boxed{ p_{BE}=\frac{L+C}{W+L} } \]

اگر هزینه معامله برابر با \(0.1R\) باشد:

\[ p_{BE}=\frac{1+0.1}{3+1} \]

\[ \boxed{p_{BE}=27.5\%} \]

می‌بینی که حتی یک هزینه نسبتاً کوچک، حداقل Win Rate مورد نیاز را افزایش داده است.

# **5. Statistical Interpretation**

تا اینجا چند رابطه ریاضی ساختیم. حالا باید ببینیم از نظر آماری چه معنایی دارند.

## **5.1. Edge چیست؟**

در Quantitative Trading، Edge به مزیت آماری یا اقتصادی یک استراتژی نسبت به معیار مبنا اشاره می‌کند.

یک تعریف عملیاتی ساده:

\[ Edge=E[R^{net}] \]

اگر:

\[ E[R^{net}]>0 \]

استراتژی دارای بازده خالص مورد انتظار مثبت است.

اما یک مشکل مهم وجود دارد:

ما Expected Return واقعی را نمی‌دانیم.

فقط می‌توانیم آن را از داده‌های تاریخی تخمین بزنیم.

فرض کن \(N\) معامله انجام داده‌ایم و بازده معاملات به شکل زیر است:

\[ R_1,R_2,\ldots,R_N \]

میانگین نمونه‌ای:

\[ \bar R=\frac{1}{N}\sum_{i=1}^{N}R_i \]

این مقدار تخمینی از Expected Return است.

اما آیا مثبت بودن \(\bar R\) نشان می‌دهد که استراتژی Edge دارد؟

نه لزوماً.

ممکن است این نتیجه حاصل شانس نمونه‌ای باشد.

برای بررسی بیشتر باید عدم قطعیت تخمین را اندازه‌گیری کنیم.

## **5.2. Standard Error**

فرض کن بازده معاملات مستقل و هم‌توزیع باشند و واریانس متناهی داشته باشند.

انحراف معیار نمونه‌ای را تعریف می‌کنیم:

\[ s= \sqrt{ \frac{1}{N-1} \sum_{i=1}^{N}(R_i-\bar R)^2 } \]

Standard Error میانگین نمونه‌ای برابر است با:

\[ \boxed{ SE(\bar R)=\frac{s}{\sqrt N} } \]

این رابطه نشان می‌دهد عدم قطعیت تخمین میانگین با افزایش تعداد مشاهدات کاهش می‌یابد.

مثلاً اگر:

\[ s=2\% \]

و:

\[ N=100 \]

آنگاه:

\[ SE=\frac{0.02}{\sqrt{100}}=0.002 \]

یعنی 0.2%.

اگر تعداد مشاهدات به 400 برسد:

\[ SE=\frac{0.02}{\sqrt{400}}=0.001 \]

یعنی 0.1%.

پس با چهار برابر شدن تعداد مشاهدات، Standard Error به نصف کاهش یافته است.

اما این محاسبه فرض استقلال مشاهدات را دارد.

در داده‌های مالی ممکن است معاملات دارای وابستگی زمانی، هم‌پوشانی یا وابستگی ناشی از رژیم‌های بازار باشند. در آن صورت، این فرمول ساده ممکن است عدم قطعیت را کمتر از واقعیت نشان دهد.

این مسئله را در ماژول‌های Probability، Statistics و Financial Time Series با جزئیات بررسی خواهیم کرد.

## **5.3. Statistical Significance vs Economic Significance**

این دو مفهوم را نباید با یکدیگر اشتباه بگیریم.

فرض کن یک استراتژی در یک دیتاست بسیار بزرگ، میانگین بازده مثبت و از نظر آماری معنادار داشته باشد.

اما بازده متوسط آن فقط 0.001% در هر معامله باشد.

اگر هزینه معاملات 0.01% باشد، این استراتژی از نظر اقتصادی جذاب نیست.

بنابراین:

**Statistical Significance** یعنی شواهد آماری کافی برای رد یک فرضیه آماری مشخص داریم.

**Economic Significance** یعنی اندازه اثر از نظر اقتصادی و پس از لحاظ کردن هزینه‌ها، ریسک و محدودیت‌های اجرا ارزشمند است.

یک استراتژی می‌تواند:

- از نظر آماری معنادار باشد، اما از نظر اقتصادی بی‌ارزش باشد.
    
- از نظر اقتصادی جذاب به نظر برسد، اما شواهد آماری کافی نداشته باشد.
    
- هم از نظر آماری و هم اقتصادی ارزشمند باشد.
    
- از هیچ‌کدام از این دو منظر قابل دفاع نباشد.
    

هدف ما حالت سوم است؛ البته با ارزیابی دقیق پایداری آن.

# **6. Python Implementation**

حالا یک سیستم معاملاتی کوچک می‌سازیم.

هدف این بخش صرفاً نوشتن یک Backtest نیست. می‌خواهیم ارتباط میان موارد زیر را در کد مشاهده کنیم:

- Market Returns
    
- Trading Signals
    
- Position
    
- Transaction Costs
    
- Net Returns
    
- Performance Metrics
    

## **6.1. ساخت داده مصنوعی**

ابتدا یک سری زمانی مصنوعی تولید می‌کنیم.

برای این تمرین از داده واقعی استفاده نمی‌کنیم؛ چون می‌خواهیم رفتار اجزای مدل را تحت شرایط کنترل‌شده بررسی کنیم.

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Set random seed for reproducibility
np.random.seed(42)

# Define simulation parameters
n = 2000
mu = 0.0001
sigma = 0.005

# Generate synthetic log returns
returns = np.random.normal(mu, sigma, n)

# Construct a price series
initial_price = 1.10
prices = initial_price * np.exp(np.cumsum(returns))

# Create a DataFrame
df = pd.DataFrame({
    "Return": returns,
    "Price": prices
})

df.head()
```

در این بخش:

- \(n\): تعداد مشاهدات
    
- \(\mu\): میانگین بازده لگاریتمی
    
- \(\sigma\): انحراف معیار بازده
    
- `np.random.normal`: تولید متغیر تصادفی با توزیع نرمال
    
- `np.cumsum`: محاسبه مجموع تجمعی بازده‌ها
    

قیمت از رابطه زیر ساخته شده است:

\[ P_t=P_0\exp\left(\sum_{i=1}^{t}r_i\right) \]

این یک مدل ساده برای ساخت مسیر قیمت مصنوعی است.

**توجه:** داده مصنوعی ما صرفاً یک ابزار آموزشی است و رفتار واقعی بازار را بازنمایی کامل نمی‌کند.

## **6.2. ساخت یک Trading Signal**

از استراتژی ساده Momentum استفاده می‌کنیم.

ایده:

اگر بازده تجمعی 20 دوره اخیر مثبت باشد، موقعیت Long می‌گیریم؛ در غیر این صورت وارد موقعیت نمی‌شویم.

ابتدا Momentum را محاسبه می‌کنیم:

\[ M_t=\sum_{i=1}^{20}r_{t-i} \]

دقت کن که از بازده‌های گذشته استفاده می‌کنیم، نه بازده همان دوره‌ای که قرار است معامله کنیم.

```
# Define the lookback window
lookback = 20

# Calculate past momentum
df["Momentum"] = (
    df["Return"]
    .shift(1)
    .rolling(window=lookback)
    .sum()
)

# Generate trading signals
df["Signal"] = np.where(
    df["Momentum"] > 0,
    1,
    0
)

df.head(25)
```

چرا `shift(1)` مهم است؟

چون می‌خواهیم مطمئن شویم در زمان \(t\)، فقط اطلاعاتی را استفاده می‌کنیم که تا قبل از بازده دوره \(t\) در دسترس بوده‌اند.

این یک اصل مهم در طراحی استراتژی است.

## **6.3. محاسبه Strategy Returns**

موقعیت معاملاتی در دوره بعدی اعمال می‌شود:

\[ R_t^{gross}=S_{t-1}r_t \]

```
# Apply the previous signal to the current return
df["Position"] = df["Signal"].shift(1).fillna(0)

# Calculate gross strategy returns
df["Gross_Return"] = (
    df["Position"] * df["Return"]
)
```

## **6.4. محاسبه Transaction Costs**

فرض کن هزینه تغییر موقعیت برابر با 0.02% از ارزش موقعیت باشد.

\[ C_t=c|S_t-S_{t-1}| \]

```
# Define transaction cost per unit of position change
transaction_cost = 0.0002

# Calculate position changes
df["Position_Change"] = (
    df["Position"].diff().abs()
)

df["Position_Change"] = (
    df["Position_Change"].fillna(0)
)

# Calculate transaction costs
df["Cost"] = (
    df["Position_Change"] * transaction_cost
)

# Calculate net strategy returns
df["Net_Return"] = (
    df["Gross_Return"] - df["Cost"]
)
```

در این مدل ساده، وقتی از صفر به یک می‌رویم، هزینه ورود پرداخت می‌کنیم.

اما اگر از یک به صفر برگردیم، هزینه خروج نیز پرداخت می‌شود.

این مدل را می‌توان در آینده به مدل‌های دقیق‌تر هزینه اجرا، Spread و Slippage گسترش داد.

## **6.5. Performance Evaluation**

حالا عملکرد استراتژی را بررسی می‌کنیم.

```
# Calculate total compounded returns
strategy_growth = (
    1 + df["Net_Return"]
).cumprod()

# Calculate cumulative maximum
running_max = strategy_growth.cummax()

# Calculate drawdown
drawdown = (
    strategy_growth / running_max
) - 1

# Calculate basic performance metrics
mean_return = df["Net_Return"].mean()
volatility = df["Net_Return"].std()

sharpe_ratio = (
    mean_return / volatility
    if volatility > 0
    else np.nan
)

max_drawdown = drawdown.min()

total_return = strategy_growth.iloc[-1] - 1

print(f"Total Return: {total_return:.2%}")
print(f"Mean Return per Period: {mean_return:.5%}")
print(f"Volatility per Period: {volatility:.5%}")
print(f"Sharpe Ratio (Unannualized): {sharpe_ratio:.4f}")
print(f"Maximum Drawdown: {max_drawdown:.2%}")
```

چند نکته:

1. Total Return از ترکیب بازده دوره‌ای به دست می‌آید.
    
2. Mean Return میانگین بازده خالص هر دوره را نشان می‌دهد.
    
3. Volatility میزان پراکندگی بازده‌ها را نشان می‌دهد.
    
4. Sharpe Ratio در این مثال Annualized نشده است.
    
5. Maximum Drawdown بیشترین افت از یک قله قبلی را اندازه‌گیری می‌کند.
    

رابطه Sharpe Ratio:

\[ SR=\frac{\bar R-R_f}{s_R} \]

در این کد فرض کرده‌ایم نرخ بدون ریسک در افق هر مشاهده صفر است.

این صرفاً یک ساده‌سازی آموزشی است.

## **6.6. Visualization**

```
# Plot price and strategy equity curve
fig, axes = plt.subplots(
    2, 1,
    figsize=(14, 9),
    sharex=True
)

# Plot market price
axes[0].plot(
    df.index,
    df["Price"],
    label="Market Price"
)

axes[0].set_title("Synthetic Market Price")
axes[0].set_ylabel("Price")
axes[0].legend()
axes[0].grid(True)

# Plot strategy equity curve
axes[1].plot(
    df.index,
    strategy_growth,
    label="Strategy Equity"
)

axes[1].set_title("Strategy Equity Curve")
axes[1].set_ylabel("Growth of Initial Capital")
axes[1].set_xlabel("Time")
axes[1].legend()
axes[1].grid(True)

plt.tight_layout()
plt.show()
```

این کد نمودار قیمت مصنوعی و رشد سرمایه استراتژی را تولید می‌کند؛ نمودار نهایی به خروجی اجرای کد وابسته است.

### **نکته پژوهشی درباره این Backtest**

این کد هنوز یک Backtesting Engine حرفه‌ای نیست.

محدودیت‌های آن عبارت‌اند از:

- فرض اجرای کامل سفارش در قیمت ایده‌آل.
    
- عدم مدل‌سازی Bid-Ask Spread به‌صورت جداگانه.
    
- عدم مدل‌سازی Slippage.
    
- عدم بررسی حساسیت نتایج به پارامتر Lookback.
    
- عدم ارزیابی Out-of-Sample.
    
- عدم بررسی وابستگی زمانی بازده‌ها.
    
- استفاده از داده مصنوعی با فرآیند تولید بسیار ساده.
    

در این مرحله هدف ما درک معماری یک استراتژی است، نه اثبات سودآوری آن.

# **7. Financial Application: چرا Prediction مساوی Profit نیست؟**

این بخش را با یک مثال مهم تکمیل کنیم.

فرض کن دو مدل برای پیش‌بینی جهت حرکت EUR/USD داریم.

|ویژگی|Model A|Model B|
|---|---|---|
|Directional Accuracy|70%|55%|
|Average Win|0.5R|2R|
|Average Loss|1R|1R|
|Transaction Cost|0.05R|0.05R|

Expected Value مدل A:

\[ EV_A=0.7(0.5)-0.3(1)-0.05 \]

\[ EV_A=0.35-0.30-0.05 \]

\[ \boxed{EV_A=0} \]

Expected Value مدل B:

\[ EV_B=0.55(2)-0.45(1)-0.05 \]

\[ EV_B=1.10-0.45-0.05 \]

\[ \boxed{EV_B=0.60R} \]

نتیجه مهم

مدل A با Accuracy برابر 70%، در این مثال پس از هزینه‌ها Expected Value صفر دارد.

مدل B با Accuracy برابر 55%، Expected Value مثبت 0.6R دارد.

بنابراین:

**هدف Quantitative Trading صرفاً پیش‌بینی درست بازار نیست؛ هدف، استخراج بازده خالص مثبت از تصمیمات معاملاتی تحت محدودیت‌های ریسک و اجراست.**

این یکی از مهم‌ترین تفاوت‌های Trading Research با یک مسئله معمولی Machine Learning است.

# **8. Research & Literature**

برای اینکه این فصل صرفاً به آموزش کدنویسی محدود نشود، باید آن را در چارچوب ادبیات علمی قرار دهیم.

## **8.1. Eugene Fama — Efficient Capital Markets (1970)**

مقاله:

_Efficient Capital Markets: A Review of Theory and Empirical Work_

یکی از آثار بنیادی در حوزه Market Efficiency است.

ایده اصلی این است که قیمت دارایی‌ها اطلاعات موجود را منعکس می‌کنند؛ البته میزان و نوع انعکاس اطلاعات به تعریف سطح کارایی بازار بستگی دارد.

سه شکل شناخته‌شده:

1. Weak-Form Efficiency
    
2. Semi-Strong-Form Efficiency
    
3. Strong-Form Efficiency
    

اهمیت آن برای Quantitative Trading:

اگر بازارها در یک سطح مشخص کارا باشند، پیدا کردن الگوهایی که به‌صورت پایدار بازده اضافی تولید کنند دشوارتر خواهد بود.

اما کارایی بازار به معنای غیرممکن بودن هر نوع استراتژی سودآور نیست.

## **8.2. Andrew Lo — The Adaptive Markets Hypothesis (2004)**

مقاله:

_The Adaptive Markets Hypothesis: Market Efficiency from an Evolutionary Perspective_

Lo پیشنهاد می‌کند که کارایی بازار را می‌توان در چارچوب سازگاری و تکامل عاملان بازار بررسی کرد.

این دیدگاه برای Quantitative Trading اهمیت زیادی دارد؛ زیرا فرض می‌کند روابط آماری بازار ممکن است در طول زمان تغییر کنند.

در نتیجه، یک استراتژی که در یک دوره موفق بوده، الزاماً در دوره دیگری عملکرد مشابهی نخواهد داشت.

## **8.3. Marcos López de Prado — Advances in Financial Machine Learning (2018)**

این کتاب برای بخش‌های بعدی دوره بسیار مهم خواهد بود.

موضوعات مرتبط با فصل فعلی:

- Financial Machine Learning
    
- Backtesting
    
- Overfitting
    
- Strategy Validation
    
- Data Structures
    
- Bet Sizing
    

یکی از نکات کلیدی این رویکرد این است که ارزیابی یک استراتژی معاملاتی نباید صرفاً به عملکرد تاریخی آن محدود شود.

باید احتمال Overfitting و اعتبار آماری نتایج را نیز بررسی کنیم.

## **8.4. Ernest P. Chan — Algorithmic Trading**

این کتاب دیدگاه کاربردی‌تری نسبت به طراحی و اجرای استراتژی‌های کمی ارائه می‌دهد.

برای مطالعه موضوعات:

- Mean Reversion
    
- Momentum
    
- Statistical Arbitrage
    
- Strategy Development
    
- Backtesting
    

منبع مفیدی است.

# **9. Exercises & Assessment**

حالا وارد بخش تمرین می‌شویم.

این تمرین‌ها باید در Notebook مستقل ذخیره شوند.

**Notebook**

Chapter 1.2

## **02_Quantitative_Trading_Fundamentals.ipynb**

محل ذخیره: `notebooks/`

کپی مسیر Notebook

## **Exercise 1 — Conceptual Understanding**

به سؤالات زیر با توضیح کامل پاسخ بده.

1. تفاوت Quantitative Trading و Algorithmic Trading چیست؟ آیا ممکن است یک سیستم Algorithmic Trading فاقد مدل Quantitative باشد؟
    
2. چرا یک مدل با Directional Accuracy برابر 70% ممکن است زیان‌ده باشد؟
    
3. تفاوت Prediction، Signal و Trading Decision چیست؟
    
4. چرا Transaction Costs باید در ارزیابی استراتژی لحاظ شوند؟
    
5. آیا مثبت بودن Historical Average Return برای اثبات وجود Alpha کافی است؟ چرا؟
    
6. چرا ممکن است یک استراتژی در یک دوره سودآور باشد و در دوره‌ای دیگر عملکرد ضعیفی داشته باشد؟
    

## **Exercise 2 — Mathematical Problems**

**مسئله اول: Expected Value**

استراتژی زیر را در نظر بگیر:

\[ p=0.42 \]

\[ W=2.5R \]

\[ L=1R \]

\[ C=0.08R \]

محاسبه کن:

1. Gross Expected Value
    
2. Net Expected Value
    
3. Break-Even Win Rate
    
4. آیا استراتژی از نظر Expected Value مثبت است؟
    

**مسئله دوم: Position Sizing**

سرمایه حساب:

\[ W_0=25,000\ USD \]

حداکثر ریسک هر معامله:

\[ r=0.8\% \]

فاصله Stop Loss:

\[ SL=40\ pip \]

ارزش هر pip برای یک واحد حجم:

\[ V_{pip}=2\ USD \]

حجم معامله را محاسبه کن.

سپس بررسی کن اگر فاصله Stop Loss به 80 pip افزایش پیدا کند، حجم معامله چه تغییری خواهد کرد.

**مسئله سوم: Statistical Edge**

فرض کن در 100 معامله:

\[ \bar R=0.15R \]

و:

\[ s=1.2R \]

باشد.

محاسبه کن:

1. Standard Error
    
2. آماره آزمون:
    

\[ t=\frac{\bar R}{SE(\bar R)} \]

3. آیا صرفاً با این مقدار می‌توان ادعای وجود Edge کرد؟

در پاسخ، فرض استقلال معاملات و محدودیت‌های آزمون را نیز بررسی کن.

## **Exercise 3 — Python Implementation**

در Notebook خودت مراحل زیر را پیاده‌سازی کن.

**Part A — Strategy Construction**

یک استراتژی Momentum با سه Lookback مختلف بساز:

- 10 periods
    
- 20 periods
    
- 50 periods
    

**Part B — Performance Metrics**

برای هر استراتژی محاسبه کن:

- Total Return
    
- Mean Return
    
- Volatility
    
- Sharpe Ratio
    
- Maximum Drawdown
    
- Number of Trades
    
- Win Rate
    
- Average Win
    
- Average Loss
    
- Net Expected Value per Trade
    

**Part C — Transaction Costs**

استراتژی‌ها را در سه وضعیت مقایسه کن:

- Zero Transaction Costs
    
- Low Transaction Costs
    
- High Transaction Costs
    

**Part D — Critical Analysis**

به این سؤالات پاسخ بده:

- آیا بهترین Lookback از نظر بازده کل، بهترین گزینه از نظر Sharpe Ratio نیز هست؟
    
- آیا افزایش هزینه معاملات رتبه‌بندی استراتژی‌ها را تغییر می‌دهد؟
    
- آیا بهترین عملکرد تاریخی به معنای بهترین استراتژی واقعی است؟
    
- آیا استراتژی‌ها در داده مصنوعی دارای مزیت ساختاری هستند یا نتیجه به تصادف وابسته است؟
    

**نکته:** از انتخاب بهترین پارامتر و اعلام آن به‌عنوان استراتژی نهایی خودداری کن. فعلاً هدف، تحلیل حساسیت است.

## **Exercise 4 — Research Thinking**

یک فرضیه معاملاتی انتخاب کن.

مثلاً:

- Momentum
    
- Mean Reversion
    
- Volatility Breakout
    
- Moving Average Crossover
    

سپس یک Research Hypothesis بنویس که شامل این موارد باشد:

1. Economic Rationale
    
2. Mathematical Definition
    
3. Required Data
    
4. Signal Definition
    
5. Expected Market Behavior
    
6. Potential Failure Conditions
    
7. Transaction Cost Considerations
    
8. Evaluation Metrics
    

هدف این تمرین این است که بتوانی از یک ایده ساده، یک مسئله پژوهشی قابل آزمون بسازی.

# **10. Chapter Completion Criteria**

برای اینکه از این فصل عبور کنیم، صرفاً خواندن متن و اجرای کد کافی نیست.

باید بتوانی منطق پشت کد را نیز توضیح بدهی.

|بخش ارزیابی|وزن|
|---|---|
|Conceptual Understanding|20%|
|Mathematical Derivations|25%|
|Statistical Interpretation|20%|
|Python Implementation|25%|
|Research Thinking|10%|
|**Total**|**100%**|

معیار عبور پیشنهادی همچنان 80 از 100 است؛ با این شرط که درک روابط بنیادی و جلوگیری از خطاهای زمانی در طراحی استراتژی ضروری است.

## **11. منابع مطالعه فصل**

|منبع|بخش پیشنهادی|
|---|---|
|Ernest P. Chan — Algorithmic Trading|Chapters 1–2|
|López de Prado — Advances in Financial Machine Learning|Chapter 1|
|Bodie, Kane & Marcus — Investments|بخش‌های مربوط به بازارها و بازده|
|Fama (1970)|Efficient Capital Markets|
|Lo (2004)|Adaptive Markets Hypothesis|

# **12. جمع‌بندی و جایگاه فصل بعد**

در این فصل از تعریف کلی Quantitative Finance به معماری یک سیستم معاملاتی کمی رسیدیم.

مهم‌ترین روابطی که باید به خاطر بسپاری:

\[ \boxed{w_t=\pi(X_t;\theta)} \]

تبدیل اطلاعات بازار به موقعیت معاملاتی.

\[ \boxed{R_t^{net}=w_{t-1}r_t-C_t} \]

بازده خالص استراتژی.

\[ \boxed{EV=pW-(1-p)L-C} \]

امید ریاضی بازده هر معامله با هزینه.

\[ \boxed{p_{BE}=\frac{L+C}{W+L}} \]

حداقل Win Rate لازم برای سربه‌سر شدن در مدل ساده.

\[ \boxed{SE(\bar R)=\frac{s}{\sqrt N}} \]

عدم قطعیت تخمین میانگین تحت فرض استقلال و هم‌توزیعی.

**مهم‌ترین پیام فصل:** یک استراتژی معاملاتی زمانی ارزشمند است که بتواند با استفاده از اطلاعات قابل دسترس در زمان تصمیم‌گیری، پس از لحاظ کردن هزینه‌های واقعی، بازدهی مورد انتظار مناسبی ایجاد کند و شواهد کافی برای پایداری آن وجود داشته باشد.

## **نقشه ادامه ماژول اول**

## **Module 01 — Progress**

1. **1.1 — What Is Quantitative Finance?**
    
    مطالعه شده
    
2. **1.2 — What Is Quantitative Trading?**
    
    درس ارائه شد؛ ارزیابی باقی است
    
3. **1.3 — Financial Markets as Complex Stochastic Systems**
    
    فصل بعدی
    
4. 1.4 — Price, Value, Return and Wealth
    
5. 1.5 — Simple Returns and Logarithmic Returns
    
6. 1.6 — Expected Return and Statistical Edge
    
7. 1.7 — Risk, Uncertainty and Volatility
    
8. 1.8 — Risk-Return Relationship
    
9. 1.9 — Trading Strategies as Statistical Models
    
10. 1.10 — Alpha, Market Efficiency and Market Anomalies
    
11. 1.11 — From Economic Hypothesis to Quantitative Research
    
12. 1.12 — Introduction to Scientific Strategy Evaluation
    

**قدم بعدی:** تمرین‌های فصل 1.2 را انجام بده و پاسخ‌های ریاضی و Notebook را برای بررسی بفرست. به‌خصوص می‌خواهم کد Momentum و محاسبه هزینه معاملات را ببینم؛ چون در فصل‌های بعدی همین ساختار را به یک چارچوب علمی‌تر برای پژوهش و ارزیابی استراتژی تبدیل خواهیم کرد.