# ساختار Payment Intent و لینک امضاشده – نسخه ۱

**تاریخ:** ۴ دسامبر ۲۰۲۶  
**وضعیت:** تأییدشده توسط رضا  
**تغییر نسبت به پیش‌نویس:** مدت انقضای لینک از ۱۰ دقیقه به **۲ دقیقه** کاهش یافت.

---

## ۱. جدول `payment_intents` (در market-db)

```sql
CREATE TABLE IF NOT EXISTS payment_intents (
  id            TEXT PRIMARY KEY,                 -- uuid تولیدشده توسط سایت
  phone         TEXT NOT NULL,
  plan_code     TEXT NOT NULL,
  amount        INTEGER NOT NULL,                  -- مبلغ نهایی تأییدشده توسط سرور (ریال)
  currency      TEXT NOT NULL DEFAULT 'IRR',
  source        TEXT NOT NULL,                    -- 'bot' | 'market'
  status        TEXT NOT NULL DEFAULT 'pending',  -- pending | paid | failed | expired | cancelled
  gateway       TEXT,                             -- 'zarinpal' | 'idpay' | ...
  authority     TEXT,                             -- کد یکتای برگشتی از درگاه
  gateway_ref   TEXT,                             -- مرجع نهایی درگاه (بعد از verify)
  nonce         TEXT NOT NULL,                    -- برای جلوگیری از تکرار لینک
  expires_at    TEXT NOT NULL,                    -- زمان انقضای Intent
  meta_json     TEXT,                             -- اطلاعات اضافی (مثلاً tg_id)
  created_at    TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  paid_at       TEXT
);

CREATE INDEX IF NOT EXISTS idx_pi_phone ON payment_intents(phone);
CREATE INDEX IF NOT EXISTS idx_pi_status ON payment_intents(status);
CREATE UNIQUE INDEX IF NOT EXISTS idx_pi_authority ON payment_intents(authority) WHERE authority IS NOT NULL;
CREATE UNIQUE INDEX IF NOT EXISTS idx_pi_nonce ON payment_intents(nonce);
```

---

## ۲. ساختار لینک پرداخت امن

### شکل لینک:
```text
https://market-platform.pourrezaeireza.workers.dev/pay
  ?phone=09121234567
  &plan=gold
  &exp=1733400000
  &nonce=8f3a9c2e1b
  &source=bot
  &sig=a1b2c3d4e5f6...
```

### فرمول امضا (HMAC-SHA256):
```
message = phone + "|" + plan + "|" + exp + "|" + nonce + "|" + source
sig     = HMAC_SHA256(message, PAYMENT_LINK_SECRET)
```

- `PAYMENT_LINK_SECRET` فقط در Cloudflare Secrets هر دو Worker نگهداری می‌شود.
- `exp` = زمان یونیکس (ثانیه) – حداکثر **۲ دقیقه** بعد از ساخت لینک.
- `nonce` = رشته تصادفی ۱۰ تا ۱۶ کاراکتری.

---

## ۳. جریان کامل

### سمت ربات:
1. کاربر پلن را انتخاب می‌کند.
2. `exp = now + 2 minutes`
3. `nonce` تصادفی ساخته می‌شود.
4. امضا با فرمول بالا محاسبه می‌شود.
5. لینک کامل برای کاربر ارسال می‌شود.

### سمت سایت (صفحه /pay):
1. پارامترها دریافت می‌شود.
2. امضا دوباره محاسبه و با مقایسه زمان‌ثابت بررسی می‌شود.
3. اگر امضا نامعتبر یا `exp` گذشته باشد → خطا.
4. قیمت واقعی پلن **فقط از دیتابیس** خوانده می‌شود (هرگز از لینک).
5. رکورد `payment_intents` با وضعیت `pending` ساخته می‌شود.
6. کاربر به درگاه هدایت می‌شود و `authority` ذخیره می‌گردد.

### بعد از Callback / Verify درگاه:
1. `authority` با درگاه verify می‌شود.
2. اگر موفق و وضعیت هنوز `pending` باشد:
   - وضعیت به `paid` تغییر می‌کند (فقط یک‌بار – idempotent).
   - پلن برای کاربر فعال می‌شود.
   - `shared_subscriptions` به‌روز می‌شود.
3. اگر قبلاً `paid` شده باشد → هیچ عملیات اضافی انجام نمی‌شود.

---

## ۴. قوانین امنیتی اجباری

| مورد | قانون |
|------|--------|
| مبلغ | فقط از سرور خوانده می‌شود |
| امضا | HMAC-SHA256 + مقایسه زمان‌ثابت |
| انقضا | حداکثر **۲ دقیقه** |
| nonce | یکتا (ایندکس UNIQUE) |
| Callback | فقط با verify رسمی درگاه |
| کلید | فقط در Cloudflare Secrets |

---

## ۵. ملاحظات مقیاس

- تراکنش‌های پرداخت در `market-db` نگهداری می‌شوند (نه Shared).
- Shared فقط برای نتیجه نهایی (`shared_subscriptions`) استفاده می‌شود.
- ایندکس روی `phone`، `status` و `authority` وجود دارد.

---

**این سند مبنای پیاده‌سازی است و باید در ریپو حفظ شود.**
