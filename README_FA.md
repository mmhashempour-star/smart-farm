# پروژه SMART FARM (نسخه PWA)

## انتشار در GitHub Pages
1. همه فایل‌های این پوشه را در ریشه مخزن GitHub بارگذاری کنید (نه خود ZIP).
2. در مخزن به Settings > Pages بروید.
3. در بخش Build and deployment، گزینه Deploy from a branch را انتخاب کنید.
4. Branch را روی main و پوشه را روی /(root) قرار دهید و Save بزنید.
5. پس از انتشار، آدرس HTTPS نمایش داده می‌شود. آن را در Chrome گوشی باز کنید و از منوی مرورگر گزینه Install app یا Add to Home screen را بزنید.

## اتصال به ESP32
این رابط انتظار دارد ESP32 این APIها را ارائه کند:
- GET /api/status با پاسخ JSON مانند:
  {"temperature":24.5,"air_humidity":55,"soil_moisture":42,"light":320}
- POST /api/control با بدنه JSON مانند:
  {"device":"pump","state":true}

نام دستگاه‌ها: light, pump, fan, heat, cool, humidifier.
آدرس پیش‌فرض رابط http://192.168.4.1 است. برای استفاده در شبکه محلی، آدرس واقعی ESP32 را وارد کنید.

**توجه:** این پروژه به‌تنهایی firmware ESP32 نیست و اتصال واقعی تا زمان پیاده‌سازی API روی برد برقرار نمی‌شود. برای دسترسی شبکه محلی از مرورگر، سیاست‌های HTTPS/HTTP و CORS نیز باید در firmware و نحوه میزبانی در نظر گرفته شوند.
