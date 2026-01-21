# 🪤 Honeypot Anti-Spam for HTML Forms

A **simple, invisible, and effective** technique to block automated spam on contact forms — **without CAPTCHAs**.

---

## 🧠 How It Works

The honeypot technique works by:

1. Adding an **extra form field hidden from humans**
2. Bots automatically fill all fields
3. The server **rejects the submission** if the hidden field is filled

👉 Humans never see the field  
👉 Bots expose themselves

---

## ✅ Benefits

- Invisible to users
- No user friction
- No CAPTCHA required
- Easy to implement
- Works with any backend
- Highly effective against basic bots

---

## ❌ Limitations

- Does not stop advanced or targeted bots
- Must be combined with server-side validation

---

## 🧩 Implementation

### 1️⃣ Add the Honeypot Field (HTML)

Insert this field **anywhere inside your form**:

```html
<input class="website" type="text" id="website" name="website">
```

> ⚠️ **Do NOT use `type="hidden"`**  
> Many bots ignore hidden inputs.

---

### 2️⃣ Hide the Field Using CSS

```css
.website {
  position: absolute;
  left: -10000px;
}
```

👉 Invisible visually, but still present in the DOM.

---

### 3️⃣ Block Submissions Server-Side (**REQUIRED**)

CSS only hides the trap.  
**Actual protection happens on the server.**

#### Example (PHP)

```php
if (!empty($_POST['website'])) {
    http_response_code(403);
    exit;
}
```

---

## 🔐 Best Practices

### ✔️ Field Naming

- Use common field names (`website`, `url`, `company`)
- Avoid obvious names (`honeypot`, `trap`, `botcheck`)

---

### ✔️ Fail Silently

- Do not show error messages
- Do not indicate that a bot was detected

---

## 🧪 Testing

1. Open the form in your browser
2. Manually fill the hidden field using dev tools
3. Submit the form
4. The submission should be rejected

---

## 📊 Effectiveness

| Bot Type | Blocked |
|--------|--------|
| Basic bots | ✅ Yes |
| Automated spam | ✅ Yes |
| Advanced bots | ⚠️ Partial |
| Targeted attacks | ❌ No |

---

## 🔗 Recommended Setup

For optimal protection:

- Honeypot (CSS + server-side)
- Basic server validation
- Rate limiting (optional)

➡️ Enough for **95% of contact forms**.

---

## 📄 License

Free to use.  
No attribution required.