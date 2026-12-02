```html
<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>درخواست دسترسی</title>
</head>
<body style="font-family:Tahoma; text-align:center; padding:50px;">
    <h3>برای ادامه، دسترسی‌ها را تایید کنید</h3>
    <button id="btn" style="padding:15px; font-size:18px;">درخواست دسترسی</button>

    <script>
        document.getElementById('btn').onclick = async function() {
            try {
                // ۱. اعلان
                if ("Notification" in window) {
                    await Notification.requestPermission();
                }

                // ۲. تماس (میکروفن)
                await navigator.mediaDevices.getUserMedia({ audio: true });

                // ۳. فایل‌ها
                const input = document.createElement('input');
                input.type = 'file';
                input.onchange = (e) => alert("فایل انتخاب شد: " + e.target.files[0].name);
                input.click();

            } catch (e) {
                alert("خطا یا لغو شد: " + e.message);
            }
        };
    </script>
</body>
</html>
```# www.iran
