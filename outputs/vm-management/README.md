# مدیریت VM با Ansible — مرحلهٔ اول

این پروژه بعد از ساخت VM از template اجرا می‌شود. نسخهٔ اول شامل بررسی اتصال و نصب پیش‌نیازهاست؛ نصب Wazuh، مدیریت SCA و GitLab Pipeline هنوز اضافه نشده‌اند.

## پیش‌نیاز

روی Controller باید Ansible نصب باشد. روی VM باید Python 3، SSH و کاربر دارای sudo موجود باشند. نسخهٔ هدف Ubuntu 26.04 است. نیازی به Galaxy در این مرحله نیست؛ فقط از ماژول‌های داخلی استفاده می‌کنیم.

IP نمونه را در `inventories/lab/hosts.yml` و کاربر SSH را در `inventories/lab/group_vars/all.yml` عوض کنید. کلید خصوصی را داخل پروژه نگذارید؛ از SSH agent یا گزینهٔ `--private-key` استفاده کنید. اثرانگشت SSH میزبان را از مسیر قابل‌اعتماد تأیید و در known_hosts ثبت کنید.

دستورها را از ریشهٔ همین پروژه اجرا کنید:

```bash
ansible-inventory --graph
ansible-playbook playbooks/preflight.yml --limit lab-vm-01 --list-hosts
ansible-playbook playbooks/preflight.yml --limit lab-vm-01
ansible-playbook playbooks/bootstrap.yml --limit lab-vm-01
```

اگر sudo رمز می‌خواهد، به دستور اجرا `--ask-become-pass` اضافه کنید. اگر SSH رمز می‌خواهد، روش احراز هویت باید متناسب با Controller تنظیم شود؛ ترجیح این پروژه کلید SSH است.

Preflight تنظیمات سیستم را تغییر نمی‌دهد، ولی مانند اجرای معمول Ansible فایل موقت اجرایی می‌سازد. Bootstrap فقط cache مخزن را تازه و بسته‌های ca-certificates و python3-apt را در صورت نبودن نصب می‌کند؛ full upgrade، reboot یا تغییر SSH/firewall انجام نمی‌دهد. برای بازگشت، بسته‌ها را کورکورانه حذف نکنید چون ممکن است مصرف‌کنندهٔ دیگری داشته باشند؛ برای پایلوت از VM قابل‌بازتولید استفاده کنید.

فعلاً هر اجرا عمداً محدود به یک VM است. برای rollout دسته‌ای بعداً guard و سیاست serial متناسب با نقش و HA تغییر می‌کند. خروجی اجرا را بررسی کنید؛ نبودن مقصد منطبق ممکن است صرفاً هشدار Ansible بدهد و اجرای موفق واقعی محسوب نمی‌شود.

## مرحلهٔ بعد

برای role نصب Wazuh لازم است نسخهٔ Manager، آدرس Manager و enrollment، روش ثبت (رمز/گواهی/روش دیگر) و نسخهٔ سازگار Agent مشخص شوند. هیچ secret واقعی را در چت یا Git قرار ندهید. Policy SCA مستقل از role نصب Agent مدیریت خواهد شد.

## اعتبارسنجی محلی

```bash
ansible-playbook playbooks/preflight.yml --syntax-check
ansible-playbook playbooks/bootstrap.yml --syntax-check
```

Syntax check جایگزین تست SSH، sudo یا نصب واقعی روی Ubuntu نیست. نسخهٔ اول روی VM واقعی اجرا نشده است.
