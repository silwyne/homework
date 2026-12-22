# خلاصه مراحل راه‌اندازی LaTeX فارسی روی ویندوز

## مرحله ۱: نصب MiKTeX

در ترمینال (CMD یا PowerShell) این دستور را بزنید:

```cmd
winget install --id MiKTeX.MiKTeX --exact --source winget
```

> نکته: `--source winget` ضروری است، چون بدون آن ممکن است خطای `msstore` بگیرید. اگر باز هم نشد، از [miktex.org/download](https://miktex.org/download) فایل `basic-miktex-...-x64.exe` را دانلود و نصب کنید.

---

## مرحله ۲: تنظیمات MiKTeX Console

برنامه **MiKTeX Console** را باز کنید و این سه کار را انجام دهید:

1. **فعال‌سازی نصب خودکار بسته‌ها**:  
   Settings → General → گزینه **"Always install missing packages on-the-fly"** را انتخاب کنید.

2. **به‌روزرسانی پایگاه داده**:  
   Tasks → روی **"Refresh file name database"** کلیک کنید.

3. **به‌روزرسانی نگاشت فونت‌ها**:  
   Tasks → روی **"Refresh font map files"** کلیک کنید.

(اختیاری: Updates → Check for updates → نصب به‌روزرسانی‌ها)

---

## مرحله ۳: تست xelatex

یک پنجره‌ی CMD/PowerShell **جدید** باز کنید و بزنید:

```cmd
xelatex --version
```

باید نسخه‌ی XeTeX را نشان بدهد. اگر خطای «not recognized» داد، یعنی مسیر `C:\Program Files\MiKTeX\miktex\bin\x64` در PATH نیست — آن را دستی به PATH اضافه کنید.

---

## مرحله ۴: نصب VS Code و افزونه

1. VS Code را نصب کنید (اگر نیست).
2. افزونه‌ی **LaTeX Workshop** را از Extensions نصب کنید.

---

## مرحله ۵: تنظیمات VS Code

`Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)** → این را اضافه کنید:

```json
{
  "latex-workshop.latex.tools": [
    {
      "name": "xelatex",
      "command": "xelatex",
      "args": ["-synctex=1", "-interaction=nonstopmode", "-file-line-error", "%DOC%"]
    }
  ],
  "latex-workshop.latex.recipes": [
    { "name": "xelatex", "tools": ["xelatex"] }
  ],
  "latex-workshop.latex.recipe.default": "first",
  "latex-workshop.view.pdf.viewer": "tab",
  "latex-workshop.latex.autoBuild.run": "onSave"
}
```

---

## مرحله ۶: ساخت فایل `main.tex` بدون نیاز به فونت اضافه

از فونت **Tahoma** (که در ویندوز پیش‌فرض است) استفاده کنید تا نیاز به نصب فونت فارسی نداشته باشید:

```latex
\documentclass[12pt,a4paper]{article}
\usepackage{amsmath,amssymb}
\usepackage{graphicx}
\usepackage{hyperref}

% ⚠️ xepersian باید آخرین بسته باشد
\usepackage{xepersian}

\settextfont[Scale=1.0]{Tahoma}
\setdigitfont{Tahoma}
\SepMark{-}

\title{عنوان نمونه}
\author{نام شما}
\date{\today}

\begin{document}
\maketitle

\section{مقدمه}
سلام! این یک متن آزمایشی فارسی است.

\end{document}
```

---

## مرحله ۷: کامپایل و مشاهده

- **Ctrl+Alt+B** → بیلد  
- **Ctrl+Alt+V** → مشاهده‌ی PDF در تب کنار  

اگر همه‌چیز درست باشد، PDF فارسی بدون خطا نمایش داده می‌شود.

---

## 🚨 اگر خطا دیدید

| خطا | راه‌حل |
|---|---|
| `Missing \begin{document}` | متن فارسی را قبل از `\begin{document}` نوشته‌اید — منتقلش کنید داخل |
| `Missing character: There is no ن in font [lmroman...]` | `xepersian` بارگذاری نشده یا xelatex اجرا نمی‌شود — مطمئن شوید `\usepackage{xepersian}` هست و recipe روی xelatex است |
| `Couldn't open 'XB Niloof.cfg'` | فونت XB Niloofar نصب نیست — از Tahoma استفاده کنید یا فونت را با «Install for all users» نصب کنید |
| `xelatex not recognized` | مسیر bin میک‌تک در PATH نیست |

---

## 💡 نکته‌ی طلایی

ترتیب بارگذاری بسته‌ها مهم است: **`xepersian` همیشه باید آخرین بسته‌ای باشد** که با `\usepackage` بارگذاری می‌شود.