# مكتبة cachetools للغة APL

كلمات عربية للغة APL تلف cachetools, cachetools.func, cachetools.keys.

## التثبيت

```
عمار مكتبة تحميل cachetools
```

أو من داخل مشروعك:

```apl
استورد cachetools
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها cachetools، cachetools.func، cachetools.keys، فلازم تكون متسطبة:

```
pip install cachetools cachetools.func cachetools.keys
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كاش_تولز_FIFO_ذاكرة_مؤقتة` | `cachetools.FIFOCache` | دالة |
| `كاش_تولز_FIFO_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.FIFOCache.popitem` | دالة |
| `كاش_تولز_FIFO_ذاكرة_مؤقتة_امسح` | `cachetools.FIFOCache.clear` | دالة |
| `كاش_تولز_LFU_ذاكرة_مؤقتة` | `cachetools.LFUCache` | دالة |
| `كاش_تولز_LFU_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.LFUCache.popitem` | دالة |
| `كاش_تولز_LFU_ذاكرة_مؤقتة_امسح` | `cachetools.LFUCache.clear` | دالة |
| `كاش_تولز_LRU_ذاكرة_مؤقتة` | `cachetools.LRUCache` | دالة |
| `كاش_تولز_LRU_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.LRUCache.popitem` | دالة |
| `كاش_تولز_LRU_ذاكرة_مؤقتة_امسح` | `cachetools.LRUCache.clear` | دالة |
| `كاش_تولز_RR_ذاكرة_مؤقتة` | `cachetools.RRCache` | دالة |
| `كاش_تولز_RR_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.RRCache.popitem` | دالة |
| `كاش_تولز_RR_ذاكرة_مؤقتة_امسح` | `cachetools.RRCache.clear` | دالة |
| `كاش_تولز_TLRU_ذاكرة_مؤقتة` | `cachetools.TLRUCache` | دالة |
| `كاش_تولز_TLRU_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.TLRUCache.popitem` | دالة |
| `كاش_تولز_TLRU_ذاكرة_مؤقتة_امسح` | `cachetools.TLRUCache.clear` | دالة |
| `كاش_تولز_TLRU_ذاكرة_مؤقتة_انتهاء` | `cachetools.TLRUCache.expire` | دالة |
| `كاش_تولز_TTL_ذاكرة_مؤقتة` | `cachetools.TTLCache` | دالة |
| `كاش_تولز_TTL_ذاكرة_مؤقتة_اسحب_عنصراً` | `cachetools.TTLCache.popitem` | دالة |
| `كاش_تولز_TTL_ذاكرة_مؤقتة_امسح` | `cachetools.TTLCache.clear` | دالة |
| `كاش_تولز_TTL_ذاكرة_مؤقتة_انتهاء` | `cachetools.TTLCache.expire` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة` | `cachetools.Cache` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_اسحب` | `cachetools.Cache.pop` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_امسح` | `cachetools.Cache.clear` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_جلب` | `cachetools.Cache.get` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_حجم_كائن` | `cachetools.Cache.getsizeof` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_ضبط_افتراضي` | `cachetools.Cache.setdefault` | دالة |
| `كاش_تولز_ذاكرة_مؤقتة_معلومات` | `cachetools.CacheInfo` | دالة |
| `كاش_تولز_طريقة_مخزّنة` | `cachetools.cachedmethod` | دالة |
| `كاش_تولز_فونك_الأقل_استخداماً_ذاكرة_مؤقتة` | `cachetools.func.lfu_cache` | دالة |
| `كاش_تولز_فونك_الأقل_حديثاً_ذاكرة_مؤقتة` | `cachetools.func.lru_cache` | دالة |
| `كاش_تولز_فونك_الأول_دخولاً_ذاكرة_مؤقتة` | `cachetools.func.fifo_cache` | دالة |
| `كاش_تولز_فونك_دوري_ذاكرة_مؤقتة` | `cachetools.func.rr_cache` | دالة |
| `كاش_تولز_فونك_مدة_حياة_ذاكرة_مؤقتة` | `cachetools.func.ttl_cache` | دالة |
| `كاش_تولز_مخزّن` | `cachetools.cached` | دالة |
| `كاش_تولز_مفاتيح_تيبيدميثودكي` | `cachetools.keys.typedmethodkey` | دالة |
| `كاش_تولز_مفاتيح_مفتاح_تجزئة` | `cachetools.keys.hashkey` | دالة |
| `كاش_تولز_مفاتيح_مفتاح_مكتوب` | `cachetools.keys.typedkey` | دالة |
| `كاش_تولز_مفاتيح_ميثودكي` | `cachetools.keys.methodkey` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `cachetools_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي cachetools، cachetools.func، cachetools.keys، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
