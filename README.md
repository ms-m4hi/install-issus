

# install-issus fake tcp



مرحله ۱: آماده‌سازی روی سرور سالم

روی سروری که GitHub بازه:

git clone https://github.com/MikeWang000000/udp2raw.git
cd udp2raw
make


بعد فایل باینری ساخته میشه:

ls udp2raw

🟢 مرحله ۲: انتقال باینری به سرور خراب
scp udp2raw root@IP_سرور_خراب:/usr/local/bin/


روی سرور خراب:

chmod +x /usr/local/bin/udp2raw


تست:

udp2raw --help

```
git clone https://github.com/MikeWang000000/udp2raw.git
   67  cd udp2raw
   68  make
   69  ls udp2raw
   70  scp udp2raw root@212.16.86.99:/usr/local/bin/
````


اگر help اومد → تموم ✅

🟢 مرحله ۳: faketcp بدون GitHub


فقط مستقیم سرویس systemd می‌سازی.

نمونه سرویس faketcp:
```
[Unit]
Description=udp2raw tunnel (rich)
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/udp2raw -c -l0.0.0.0:5515 -r"154.58.204.212":3636 -k "Aa@!123456" --raw-mode faketcp --fake-http tcp-farsh.pingpal.ir --cipher-mode aes128cbc --auth-mode hmac_sha1 --seq-mode 2
Restart=no

[Install]
WantedBy=multi-user.target

```
