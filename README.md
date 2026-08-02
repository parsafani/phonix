🐉 PHOENIX — The Ultimate Network Intelligence Suite
شعار پروژه: «از خاکستر محدودیت، ققنوس آزادی سر برمی‌آورد»

📜 فهرست اسناد (Document Map)
text
PHOENIX/
├── README.md                 ← سند اصلی پروژه (همین فایل)
├── docs/
│   ├── ARCHITECTURE.md       ← معماری فنی
│   ├── API_REFERENCE.md      ← مستندات API
│   ├── CONTRIBUTING.md       ← راهنمای مشارکت
│   ├── CHANGELOG.md          ← تاریخچه تغییرات
│   └── ROADMAP.md            ← نقشهٔ راه
├── src/
│   ├── phoenix_core/         ← هستهٔ اصلی
│   │   ├── engine.py         ← موتور اتصال
│   │   ├── netyar.py         ← بهینه‌ساز شبکه
│   │   ├── wifi_hunter.py    ← ماژول وای‌فای
│   │   ├── config_hunter.py  ← شکارچی کانفیگ
│   │   └── tools.py          ← ابزارهای جانبی
│   ├── phoenix_gui/          ← رابط کاربری
│   │   ├── main_window.py    ← پنجرهٔ اصلی
│   │   ├── floating_ui.py    ← UI شناور
│   │   └── log_viewer.py     ← نمایش لاگ
│   └── phoenix_server/       ← سرور (آینده)
│       └── api.py
├── tests/                    ← تست‌های واحد
├── scripts/                  ← اسکریپت‌های کمکی
│   └── start.bat
├── requirements.txt          ← وابستگی‌های پایتون
├── LICENSE                   ← مجوز (GPLv3)
└── .gitignore
🎯 مأموریت پروژه (Mission Statement)
PHOENIX یک سوئیت هوشمند شبکه است که ترکیبی از:

فیلترشکن هیبریدی (WARP + V2Ray + Tor + SSH + کانفیگ‌های رایگان)

بهینه‌ساز WiFi و سیستم (NetYar)

شکارچی خودکار کانفیگ (Config Hunter)

ابزار تحلیل امنیت شبکه (WiFi Security Audit)

را در یک پلتفرم واحد، متن‌باز و تحت کنترل کاربر ارائه می‌دهد.

🧬 معماری فنی (High-Level Architecture)
text
┌─────────────────────────────────────────────────┐
│                   PHOENIX GUI                    │
│  ┌─────────────┐ ┌───────────┐ ┌─────────────┐ │
│  │ Main Window │ │ Floating  │ │ Log Viewer  │ │
│  └──────┬──────┘ └─────┬─────┘ └──────┬──────┘ │
│         │              │              │         │
│  ┌──────┴──────────────┴──────────────┴──────┐ │
│  │           PHOENIX CORE ENGINE             │ │
│  │                                            │ │
│  │  ┌──────────┐ ┌────────┐ ┌─────────────┐ │ │
│  │  │  Engine  │ │ NetYar │ │ WiFi Hunter │ │ │
│  │  │(WARP/V2) │ │(Booster)│ │(Scanner)   │ │ │
│  │  └────┬─────┘ └───┬────┘ └──────┬──────┘ │ │
│  │       │           │              │        │ │
│  │  ┌────┴───────────┴──────────────┴──────┐ │ │
│  │  │         Config Hunter               │ │ │
│  │  │   (EbraSha API + Local Cache)       │ │ │
│  │  └─────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
         │                      │
         ▼                      ▼
┌─────────────────┐   ┌─────────────────────┐
│  External APIs  │   │  System Tools       │
│  - EbraSha      │   │  - aircrack-ng      │
│  - WARP CLI     │   │  - netsh            │
│  - Xray-core    │   │  - ping             │
└─────────────────┘   └─────────────────────┘
📊 وضعیت فعلی (v1.0 — MVP)
ماژول	وضعیت	توضیح
Engine	✅ کامل	WARP + DNS + Tor + SSH + زنجیرهٔ failover
NetYar	✅ کامل	WiFi switcher + Booster + Cache cleaner
Config Hunter	✅ کامل	اتصال به EbraSha + تست سرعت کانفیگ‌ها
WiFi Hunter	🟡 بتا	اسکن + handshake + کرک (PoC)
GUI	✅ کامل	دو حالت: تمام‌صفحه و شناور
Log System	✅ کامل	لاگ رنگی + ذخیره در فایل + کپی
Server	❌ آینده	پنل کاربری + پرداخت + اشتراک
🗺️ نقشهٔ راه (Roadmap)
فاز ۱: MVP (✅ تکمیل شده)
☑ هستهٔ failover (WARP → Tor → SSH)
☑ NetYar (WiFi + Booster)
☑ Config Hunter (EbraSha)
☑ GUI شناور
فاز ۲: امنیت (🔄 در حال توسعه)
☑ WiFi Scanner
☑ WPA Handshake Capture
□ Hashcat Integration
□ PMKID Attack
فاز ۳: تجاری‌سازی (📅 آینده)
□ سرور Flask/Django
□ سیستم ثبت‌نام و ورود
□ اشتراک Free/Pro
□ درگاه پرداخت
□ اپ اندروید (فورک V2RayNG)
فاز ۴: هوش مصنوعی (📅 آینده)
□ انتخاب هوشمند کانفیگ با ML
□ تشخیص خودکار بهترین پروتکل
□ دستیار صوتی
🧪 تست‌ها (Test Suite)
python
# tests/test_engine.py
def test_warp_available():
    wp = WarpProvider()
    assert wp.is_available() == True

def test_dns_speed():
    from core.engine import DnsBooster
    dns = DnsBooster()
    assert dns.connect() == True
اجرا:

bash
pytest tests/
👥 مشارکت (Contributing)
۱. این مخزن را Fork کنید.
۲. یک Branch با نام feature/نام-ویژگی بسازید.
۳. تغییرات را Commit کنید.
۴. Pull Request ارسال کنید.

قوانین کدنویسی:

PEP 8

کامنت‌نویسی فارسی برای مستندات، انگلیسی برای کد

هر PR باید تست مربوطه را داشته باشد

📄 مجوز (License)
این پروژه تحت مجوز GNU General Public License v3.0 منتشر می‌شود.
شما آزاد هستید که استفاده کنید، تغییر دهید و توزیع کنید — به شرط آنکه همین آزادی را برای دیگران نیز حفظ کنید.

🙏 تقدیر و تشکر
Ebrahim Shafiei (EbraSha) — برای لیست کانفیگ‌های رایگان

Cloudflare — برای WARP

The Tor Project — برای Tor

Aircrack-ng Team — برای ابزارهای WiFi

