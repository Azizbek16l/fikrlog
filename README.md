# Fikrlog

42.uz **Express Backend** kursida quriladigan blog. Fayl va papka tuzilmasi videodagi bilan bir xil: maqolalar `articles/` papkasida oddiy fayl sifatida saqlanadi, ma'lumotlar bazasi ishlatilmaydi.

```
fikrlog/
├── app.py              # Flask: /, /blog/<slug>, /admin (GET/POST), /logout, /publish
├── articles.py         # Article klassi: title, content, slug (python-slugify), all()
├── app_test.py         # pytest-flask: 404, ro'yxat, login, publish redirect
├── articles_test.py    # fixture + mocker.patch('articles.slugify')
├── articles/           # har bir fayl = bitta maqola (fayl nomi = sarlavha)
├── templates/          # blog.html, article.html, login.html, publish.html
├── requirements.txt
└── deploy/
    ├── fikrlog.conf    # nginx: / -> 127.0.0.1:4200, /media -> /var/www/media
    └── gunicorn.service# systemd: gunicorn app:app -b :4200 --workers 4
```

## Lokal ishga tushirish
```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python3 app.py            # http://127.0.0.1:4200
python3 -m pytest         # 7 ta test
```
Admin login: `admin` / `hello`. `users` lug'atida parolning sha256 xeshi saqlanadi.
`/admin` orqali kirgach, `/publish` sahifasidan yangi maqola qo'shiladi.

## Serverga joylash (kursdagi tartib)
1. VM (Linode, Ubuntu) yaratish: `ssh root@<IP>`, kirish SSH kalit bilan.
2. `ssh-keygen` bilan kalit yaratib, uni GitHub'ga qo'shish: `git clone git@github.com:<user>/fikrlog.git`, `cd fikrlog`.
3. `apt install python3-venv`, `python3 -m venv venv`, `source venv/bin/activate`, `pip install -r requirements.txt`.
4. `gunicorn app:app -b :4200 --workers 4`. Doimiy ishlashi uchun `deploy/gunicorn.service` faylini `/etc/systemd/system/` ga ko'chirib, `systemctl enable --now gunicorn` bilan yoqish.
5. `apt install nginx`. `deploy/fikrlog.conf` faylini `sites-available` ga qo'yib, `sites-enabled` ga symlink qilish, so'ng `nginx -t && systemctl reload nginx`.
6. Domen (kodyoz.uz): Cloudflare'da A record serverning IP'siga yo'naltiriladi (Proxied). `ab -n 1000 -c 40 https://kodyoz.uz/` bilan yuklama tekshiriladi.

## Kursdagi koddan farqlar
Konspektdagi kod opechatka sabab ishlamas edi, quyidagilar tuzatildi:
- `@classmethod def all()` → `def all(cls)`. Konspektda `cls` yo'q edi.
- `from flask import Flask render_template` qatoriga vergul qo'shildi.
- `/logout` endi `session.pop("user", None)` ishlatadi. Oldin login qilinmagan holatda KeyError chiqardi.
- `/publish` sahifasiga POST qo'shildi. Kursda bu "Maqola qo'shish" mustaqil vazifasi edi.
- `requirements.txt` ga `python-slugify`, `pytest-mock` va `gunicorn` qo'shildi. Videoda ular alohida `pip install` qilingan.
- `articles/` ichidagi maqola **matnlari namuna**. Sarlavhalar videodagi bilan bir xil, asl matnlar ekranda ko'rinmagan.
