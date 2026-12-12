# دليل GitHub Token الكامل

> دليل واضح ومبسّط: كيف تُنشئ **token**، وأي **scopes** تختار، وكيف تستخدمه في **قراءة (get)** و**إنشاء (create)** و**تحديث (update)** و**حذف (delete)** الملفات — بكل الطرق.

---

## المحتويات

1. [ما هو الـ Token؟](#1-ما-هو-الـ-token)
2. [كيف تُنشئ Token](#2-كيف-تُنشئ-token)
3. [اختيار Scopes في كل الحالات](#3-اختيار-scopes-في-كل-الحالات)
4. [الطريقة 1: Git (clone / pull / push)](#4-الطريقة-1-git)
5. [الطريقة 2: GitHub API (get / create / update / delete)](#5-الطريقة-2-github-api)
6. [الطريقة 3: واجهة الموقع](#6-الطريقة-3-واجهة-الموقع)
7. [الأمان — مهم جداً](#7-الأمان--مهم-جداً)
8. [حل المشاكل الشائعة](#8-حل-المشاكل-الشائعة)
9. [ورقة مراجعة سريعة](#9-ورقة-مراجعة-سريعة)

---

## 1. ما هو الـ Token؟

الـ **token** هو **بديل كلمة المرور** عند التعامل مع GitHub من الـ terminal أو الـ API.

- GitHub **لا يقبل** كلمة مرور حسابك في عمليات Git.
- بدلاً منها تستخدم **Personal Access Token (PAT)**.
- التوكن سلسلة عشوائية سرية:
  - Classic: يبدأ بـ `ghp_` ثم 36 حرفاً/رقماً (الطول 40).
  - Fine-grained: يبدأ بـ `github_pat_` ويكون أطول.

> ⚠️ التوكن مثل كلمة المرور: لا تشاركه، ولا تلصقه في محادثة أو صورة.

---

## 2. كيف تُنشئ Token

### الطريقة A — Token كلاسيكي (Classic)

1. افتح: `https://github.com/settings/tokens`
2. **Generate new token** → **Generate new token (classic)**
3. **Note:** اكتب اسماً واضحاً، مثل `clone-and-update-learn-C`
4. **Expiration:** اختر مدة (مثلاً 30 days)
5. علّم الـ **scopes** المطلوبة (انظر القسم 3)
6. **Generate token**
7. انسخ الرمز `ghp_...` واحفظه — **لن يظهر مرة ثانية**

### الطريقة B — Token محدّد (Fine-grained) — أكثر أماناً

1. افتح: `https://github.com/settings/tokens?type=beta`
2. **Generate new token**
3. **Repository access** → **Only select repositories** → اختر المستودع
4. **Repository permissions** → اختر الصلاحيات (انظر القسم 3)
5. **Generate token** → انسخه

---

## 3. اختيار Scopes في كل الحالات

### 3.1 جدول شامل (Classic)

| العملية | Classic scope | لماذا |
|---|---|---|
| قراءة / clone مستودع **خاص** | `repo` | وصول كامل للمستودعات الخاصة |
| قراءة مستودع **عام** فقط | `public_repo` | أقل صلاحية للمستودعات العامة |
| تحديث ملف / push | `repo` | يحتاج كتابة |
| إنشاء ملف | `repo` | يحتاج كتابة |
| حذف ملف | `repo` | يحتاج كتابة |
| حذف المستودع نفسه | `delete_repo` | صلاحية منفصلة للحذف |
| تعديل ملفات GitHub Actions | `workflow` | تحديث ملفات الـ workflows |
| إنشاء Release | `repo` | إدارة إصدارات المستودع |
| إدارة Webhooks | `admin:repo_hook` | إدارة الـ hooks |
| Gists | `gist` | إنشاء/تعديل gists |
| Packages | `read:packages` / `write:packages` / `delete:packages` | حزم البرامج |
| بيانات المستخدم | `read:user` | قراءة البروفايل |
| بريد المستخدم | `user:email` | قراءة الإيميل |
| إدارة منظمة (Org) | `read:org` / `write:org` / `admin:org` | حسب مستوى التحكم |

> 💡 **القاعدة الذهبية:** لحالة مستودع خاص تريد عليه **قراءة + إنشاء + تحديث + حذف ملفات**، اختر **`repo`** فقط. لا تختر `delete_repo` إلا إذا كنت تريد حذف المستودع نفسه.

### 3.2 مقابل Fine-grained

| العملية | Fine-grained permission |
|---|---|
| قراءة الملفات | **Contents: Read** |
| إنشاء / تحديث / حذف ملف | **Contents: Read and write** |
| حذف المستودع | **Administration: Read and write** |
| GitHub Actions | **Actions** و **Workflows: Read and write** |
| Webhooks | **Webhooks: Read and write** |
| Metadata | **Read** (إجباري تلقائياً) |

### 3.3 أمثلة سريعة

- **أريد clone فقط** → `repo` (classic) أو `Contents: Read` (fine-grained).
- **أريد تعديل ملفات** → `repo` أو `Contents: Read and write`.
- **أريد حذف مستودع** → `delete_repo` (classic) أو `Administration: Read and write`.
- **أريد تشغيل/تعديل Actions** → `workflow` (classic) أو `Workflows: Read and write`.

---

## 4. الطريقة 1: Git

### 4.1 Clone (قراءة)

```bash
git clone https://github.com/USERNAME/REPO.git
```

عند السؤال:
- **Username:** اسم حسابك (مثال: `Novax763`)
- **Password:** الصق الـ **token** (لن تظهر أحرف — هذا طبيعي)

### 4.2 تحديث / إنشاء ملف من الـ terminal

```bash
cd REPO
# عدّل أو أنشئ الملف
nano file.c

git add .
git commit -m "Add or update file"
git push
```

عند `git push` سيطلب الـ token مرة أخرى (أو يستخدمه من الـ cache).

### 4.3 حذف ملف

```bash
git rm file.c
git commit -m "Delete file"
git push
```

### 4.4 جلب آخر التغييرات (get)

```bash
git pull
```

---

## 5. الطريقة 2: GitHub API

هذه الطريقة تتعامل مع الملفات **مباشرة بدون clone**.

### 5.1 تجهيز المتغيرات

```bash
export TOKEN="ghp_xxxxxxxxxxxxxxxxxxxx"
export OWNER="Novax763"
export REPO="learn-C"
```

> استخدم `Bearer` في الهيدر:
> `Authorization: Bearer $TOKEN`

### 5.2 قراءة ملف (GET)

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE
```

- الناتج JSON، والمحتوى داخل `content` مشفّر بـ **base64**.
- للحصول على المحتوى الخام مباشرة:

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github.raw" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE
```

### 5.3 عرض قائمة الملفات (list)

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$OWNER/$REPO/contents/
```

### 5.4 إنشاء ملف (CREATE)

1. حوّل المحتوى إلى **base64** بسطر واحد:

```bash
# Linux / WSL
B64=$(base64 -w0 file.txt)

# macOS
B64=$(base64 -i file.txt)
```

2. أرسل الطلب:

```bash
curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE \
  -d "{\"message\":\"Create file\",\"content\":\"$B64\"}"
```

> **مهم:** لا تضع `sha` عند **الإنشاء**. لأن `sha` مخصص للتحديث.

### 5.5 تحديث ملف (UPDATE)

التحديث يحتاج **`sha`** الملف الحالي:

```bash
SHA=$(curl -s \
  -H "Authorization: Bearer $TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE \
  | jq -r .sha)

B64=$(base64 -w0 file.txt)

curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE \
  -d "{\"message\":\"Update file\",\"content\":\"$B64\",\"sha\":\"$SHA\"}"
```

> بدون `sha` سيفشل التحديث برسالة `sha` مطلوب.

### 5.6 حذف ملف (DELETE)

الحذف أيضاً يحتاج `sha`:

```bash
SHA=$(curl -s \
  -H "Authorization: Bearer $TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE \
  | jq -r .sha)

curl -X DELETE \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$OWNER/$REPO/contents/PATH/TO/FILE \
  -d "{\"message\":\"Delete file\",\"sha\":\"$SHA\"}"
```

### 5.7 ملاحظات API

- استبدل `PATH/TO/FILE` بمسار الملف داخل المستودع، مثل `src/main.c`.
- `jq` أداة اختيارية لقراءة `sha`؛ يمكنك قراءته يدوياً من ناتج GET.
- كل طلب يحتاج هيدر `Authorization: Bearer <TOKEN>`.
- استخدم `-H "X-GitHub-Api-Version: 2022-11-28"` (اختياري لكنه مستحسن).

---

## 6. الطريقة 3: واجهة الموقع

هذه الطريقة **لا تحتاج token**، فقط تسجيل دخول للموقع.

### إنشاء / تحديث
1. افتح المستودع → اضغط الملف.
2. اضغط أيقونة القلم ✏️ **(Edit)**.
3. عدّل → **Commit changes** → اكتب رسالة → **Commit changes**.

### حذف
1. افتح الملف.
2. اضغط أيقونة السلة 🗑️ **(Delete file)**.
3. **Commit changes**.

### إضافة ملف جديد
1. **Add file** → **Create new file**.
2. اكتب الاسم والمحتوى → **Commit changes**.

---

## 7. الأمان — مهم جداً

- ❌ لا تشارك الـ token مع أي أحد.
- ❌ لا تلصقه في محادثة أو صورة أو ملف عام.
- ❌ لا تضعه داخل رابط Git على جهاز مشترك (يبقى في الـ history).
- ✅ استخدم متغير بيئة `TOKEN` بدل كتابته في الأمر.
- ✅ استخدم **fine-grained** بدل classic إن أمكن.
- ✅ اختر أقصر **Expiration** يناسبك.
- ✅ إذا انكشف: **Revoke** فوراً من `https://github.com/settings/tokens`.
- ✅ لا تختر كل الصلاحيات — مبدأ **least privilege**.

### تخزين مؤقت لتجنّب اللصق كل مرة

```bash
# يخزّن لمدة ساعة فقط (أكثر أماناً)
git config --global credential.helper 'cache --timeout=3600'
```

> تجنّب `credential.helper store` لأنه يحفظ التوكن كنص عادي.

---

## 8. حل المشاكل الشائعة

| المشكلة | السبب | الحل |
|---|---|---|
| `Password authentication is not supported` | استخدمت كلمة المرور | استخدم token مكانها |
| `Invalid username or token` | token خاطئ أو منتهي | أنشئ token جديد |
| `Repository not found` | صلاحية ناقصة أو حساب مختلف | فعّل `repo` وتأكد من الحساب |
| `sha` is required | تحديث/حذف بدون `sha` | اجلب `sha` أولاً |
| `Resource not accessible by personal access token` | fine-grained بدون صلاحية | أضف `Contents: Read and write` |
| `Bad credentials` | token منتهي أو ملغى | أنشئ token جديد |

---

## 9. ورقة مراجعة سريعة

```text
ماذا تريد؟                          → ماذا تختار؟
─────────────────────────────────────────────────────────
قراءة/تحديث/إنشاء/حذف ملفات خاصة   → repo
قراءة مستودع عام فقط                → public_repo
حذف المستودع نفسه                   → delete_repo
تعديل GitHub Actions                → workflow
Webhooks                            → admin:repo_hook
Gists                               → gist
─────────────────────────────────────────────────────────
Fine-grained: المستودع المحدد + Contents: Read and write
```

```text
API endpoints:
GET    /repos/{owner}/{repo}/contents/{path}   → قراءة
PUT    /repos/{owner}/{repo}/contents/{path}   → إنشاء/تحديث
DELETE /repos/{owner}/{repo}/contents/{path}   → حذف
```

---

> **آخر تحديث:** هذا الملف مرجع عملي. بدّل `USERNAME` و`REPO` و`PATH` بالقيم الحقيقية قبل التشغيل.
