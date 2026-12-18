# اجرای پایلوت از AWX

مقصد: `compute@10.0.10.236`؛ Jump Host: `f.tandis@185.248.32.156:48291`.

## وضعیت

Inventory، بررسی خواندنی VM، نصب پایهٔ auditd/curl و role نصب Wazuh 4.x آماده‌اند. هیچ‌کدام روی مقصد اجرا نشده‌اند. Docker و exporterها هنوز آماده یا نصب نشده‌اند. نسخهٔ OS این ماشین هنوز تأیید نشده است. فایل‌های قبلی lab مستقل از این inventory هستند.

## تنظیم AWX

1. پروژه را در GitLab خصوصی قرار دهید و در AWX یک Project از SCM همان repository تعریف کنید. در این نشست چیزی در GitLab منتشر نشده است.
2. Inventory Source را از Project با مسیر `inventories/pilot/hosts.yml` بسازید و sync کنید. یا میزبان و متغیرهای آن را دستی از همین فایل وارد کنید.
3. Machine Credential با Username برابر `compute` و کلید مقصد بسازید. Privilege Escalation را در Job Template فعال کنید؛ اگر sudo رمز دارد، آن را در Credential نگه دارید.
4. Execution Environment باید ansible-core، OpenSSH client و دسترسی شبکه به Jump Host داشته باشد. کلید و known_hosts برای هر دو مقصد و jump باید در محیط اجرای واقعی موجود باشند. اعتبارسنجی host key را خاموش نکنید.
5. ProxyJump کاربر jump را `f.tandis` تعیین می‌کند؛ Credential مقصد لزوماً احراز هویت jump را حل نمی‌کند. اگر کلیدها متفاوت یا ورود jump نیازمند MFA/رمز است، باید روش دسترسی automation یا تزریق جداگانهٔ کلید با مسئول AWX مشخص شود. از قرار دادن کلید در SCM خودداری کنید.
6. Job Template نخست: Playbook برابر `playbooks/inspect-vm.yml`، Limit برابر `compute-10-0-10-236` و همان Machine Credential. خروجی را برای تصمیم مراحل بعد نگه دارید.
7. Job Template نصب پایه: Playbook برابر `playbooks/install-base.yml` با همان Inventory، Credential و Limit.

اگر Execution Node مستقیماً به IP خصوصی دسترسی دارد، پس از تأیید مسیر می‌توان ProxyJump را حذف کرد. مسیر SSH لپ‌تاپ به‌تنهایی دسترسی AWX را ثابت نمی‌کند.

## اثر تغییر

Inspect تنظیمات سیستم را تغییر نمی‌دهد. نصب پایه auditd را نصب/فعال می‌کند و curl را در صورت نبودن نصب می‌کند؛ reboot خودکار، full upgrade، تغییر firewall و restart Docker ندارد. نصب auditd معادل تعریف policy کامل audit نیست؛ قواعد هدفمند و اتصال لاگ به Wazuh در مرحلهٔ بعد اضافه می‌شوند. auditctl وضعیت kernel را گزارش می‌دهد؛ دریافت واقعی رخدادها باید در پایلوت تست شود.

برای بازگشت، بستهٔ قبلی یا لاگ‌های audit را خودکار حذف نکنید. سرویس auditd موجود را فقط با تصمیم مالک سرویس متوقف کنید. تغییر Docker روی ماشین دارای workload نیازمند بررسی runtime فعلی و برنامهٔ تغییر است.

## ورودی مرحلهٔ بعد

- نسخه و آدرس Wazuh Manager، روش enrollment و Credential مناسب.
- انتخاب cAdvisor برای متریک کانتینر یا متریک Docker Engine.
- IP/subnet سامانهٔ جمع‌آوری متریک موجود (Prometheus، vmagent یا مشابه)، مسیر scrape و قواعد مجاز شبکه.
- خروجی inspect برای OS، معماری، Docker موجود و تداخل پورت‌ها.

نصب exporter به‌تنهایی به معنی اضافه‌شدن target به سامانهٔ مانیتورینگ نیست؛ بعد از نصب باید scrape و وضعیت UP نیز تأیید شوند.

## نصب Wazuh با تنظیمات اعلام‌شده

Playbook: `playbooks/install-wazuh.yml`؛ همان inventory، limit و Machine Credential بالا. نقش فعلی مخصوص مخزن 4.x است. نسخه طبق دستور Deploy Agent ارائه‌شده توسط کاربر روی `4.14.10-1` ثابت شده است؛ نسخهٔ Manager به‌طور مستقل بررسی نشده است. نصب با APT و امضای مخزن انجام می‌شود و معماری بسته را APT مطابق سیستم انتخاب می‌کند؛ فایل پیشنهادی پنل برای amd64 بود. برای ارتقای بعدی متغیر `wazuh_agent_version` را آگاهانه تغییر دهید. downgrade خودکار مجاز نشده است.

- رویدادها: `86.104.40.17:1514/TCP`
- ثبت Agent: `86.104.40.219:1515/TCP`
- نام Agent: نام میزبان Inventory یعنی `compute-10-0-10-236`
- گروه اولیه: `default`؛ با `wazuh_agent_group` قابل‌تغییر است.

تفکیک آدرس ارسال رویداد و enrollment پس از دریافت دستور پنل دوباره توسط کاربر تأیید شده است. رمز موجود در دستور ارسالی در هیچ فایل پروژه ذخیره نشده است؛ مقدار جدید فقط در Credential امن AWX ثبت شود.

در AWX یک Custom Credential Type بسازید؛ بخش Input Configuration را از `awx/wazuh-credential-inputs.yml` و Injector Configuration را از `awx/wazuh-credential-injectors.yml` بردارید. یک Credential از آن نوع با رمز واقعی enrollment بسازید و به Job Template متصل کنید. این کار نیازمند دسترسی مدیریت Credential Type است. رمز در Git یا Extra Vars معمولی قرار نگیرد. در صورت نبودن رمز تزریق‌شده و نبودن فایل معتبر قبلی، role پیش از نصب متوقف می‌شود؛ پس این پروژه بدون رمز آمادهٔ اجرا نیست.

ترتیب role: بررسی ورودی‌ها و دسترسی پورت‌ها، تنظیم مخزن، تازه‌کردن apt index، نصب، ایجاد authd.pass با دسترسی root:wazuh و 0640، جایگزینی فقط بخش client، اعتبارسنجی فایل پیش از جایگزینی، restart فقط هنگام تغییر و انتظار برای وضعیت connected. سایر بخش‌های ossec.conf حفظ می‌شوند. rules مربوط به خواندن audit.log هنوز اضافه نشده‌اند.

Reboot اجرا نمی‌شود؛ نصب/ارتقای Agent یا تغییر تنظیمات آن ممکن است وقفهٔ کوتاه در پایش ایجاد کند. فایل تنظیمات قبلی backup می‌شود. برگشت خودکار package/ثبت Manager انجام نمی‌شود؛ برای rollback باید نسخهٔ قبلی و سازگاری Manager بررسی شوند. Job ناموفق هنگام انتظار connected لزوماً نصب را برنمی‌گرداند: رمز، گروه، مسیر شبکه و log Agent را بررسی کنید. تأیید نهایی دریافت رخداد و گروه از پنل Manager نیز لازم است.

تست محلی انجام‌شده: syntax check. تست نصب، enrollment و اجرای مجدد روی VM واقعی انجام نشده است. Check mode روی نصب اولیهٔ این role تضمین نشده است، چون مراحل بعد به فایل‌های ایجادشده توسط نصب وابسته‌اند.
