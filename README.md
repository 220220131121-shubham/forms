# Django Forms — Complete Revision Sheet

Covers:

1. `forms.Form`
2. `forms.ModelForm`
3. Form Validation
4. Form Errors
5. Form Rendering
6. Form Widgets
7. Custom Widgets

---

# 1. `forms.Form`

## Definition

`forms.Form` is a Django class used to **create HTML forms manually** without linking to a database model.

Used when form data **does not correspond to a database table**.

---

## Basic Structure

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

---

## Form Processing Flow

```
User submits form
        ↓
request.POST
        ↓
Form(request.POST)
        ↓
form.is_valid()
        ↓
form.cleaned_data
```

---

## Using in Views

```python
def contact_view(request):

    form = ContactForm(request.POST or None)

    if form.is_valid():
        data = form.cleaned_data

    return render(request, "contact.html", {"form": form})
```

---

## Template Example

```html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>
```

---

## Key Properties

| Property            | Meaning           |
| ------------------- | ----------------- |
| `form.is_valid()`   | runs validation   |
| `form.cleaned_data` | validated data    |
| `form.errors`       | validation errors |

---

# 2. `forms.ModelForm`

## Definition

`ModelForm` automatically **generates form fields from a Django model**.

---

## Model Example

```python
class Article(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
```

---

## ModelForm Example

```python
class ArticleForm(forms.ModelForm):

    class Meta:
        model = Article
        fields = ["title", "content"]
```

---

## Save Data

```python
if form.is_valid():
    form.save()
```

This creates a new **database row**.

---

## Update Existing Record

```python
article = Article.objects.get(id=1)

form = ArticleForm(request.POST, instance=article)

if form.is_valid():
    form.save()
```

---

## Partial Save

```python
obj = form.save(commit=False)
obj.author = request.user
obj.save()
```

---

## ModelField → FormField Mapping

| Model Field    | Form Field         |
| -------------- | ------------------ |
| `CharField`    | `CharField`        |
| `TextField`    | `Textarea`         |
| `BooleanField` | `CheckboxInput`    |
| `ForeignKey`   | `ModelChoiceField` |

---

# 3. Form Validation

Validation runs when:

```python
form.is_valid()
```

---

## Validation Pipeline

```
Input Data
   ↓
Field Type Conversion
   ↓
Built-in Validators
   ↓
clean_<field>()
   ↓
clean()
   ↓
Errors / cleaned_data
```

---

## Field-Level Validation

```python
def clean_username(self):

    username = self.cleaned_data["username"]

    if username == "admin":
        raise forms.ValidationError("Invalid username")

    return username
```

---

## Form-Level Validation

```python
def clean(self):

    cleaned_data = super().clean()

    password = cleaned_data.get("password")
    confirm = cleaned_data.get("confirm")

    if password != confirm:
        raise forms.ValidationError("Passwords do not match")

    return cleaned_data
```

---

## Validation Error

```python
raise forms.ValidationError("Invalid value")
```

---

# 4. Form Errors

Errors are stored in:

```python
form.errors
```

---

## Error Structure

```
{
  field_name: [error_message]
}
```

Example:

```
{
 'email': ['Enter a valid email address.']
}
```

---

## Access Errors

### All errors

```python
form.errors
```

### Field error

```python
form.errors["username"]
```

---

## Non-field Errors

Generated from `clean()`.

```python
form.non_field_errors()
```

---

## Display Errors in Template

```html
{{ form.username.errors }}
```

Example:

```html
<ul class="errorlist">
<li>This field is required.</li>
</ul>
```

---

## Manually Add Errors

```python
form.add_error("username", "Username reserved")
```

Form-level:

```python
form.add_error(None, "General error")
```

---

# 5. Form Rendering

Django converts form fields → HTML automatically.

---

## Automatic Rendering

| Method            | Output           |
| ----------------- | ---------------- |
| `form.as_p()`     | `<p>` layout     |
| `form.as_ul()`    | `<li>` layout    |
| `form.as_table()` | `<table>` layout |

Example:

```html
{{ form.as_p }}
```

---

## Manual Rendering

Recommended for production.

```html
{{ form.username.label_tag }}
{{ form.username }}
{{ form.username.errors }}
```

---

## Loop Rendering

```html
{% for field in form %}
    {{ field.label_tag }}
    {{ field }}
    {{ field.errors }}
{% endfor %}
```

---

# 6. Form Widgets

## Definition

Widgets control **how form fields appear in HTML**.

Field handles **validation**, widget handles **display**.

---

## Example

```python
password = forms.CharField(widget=forms.PasswordInput)
```

HTML:

```html
<input type="password">
```

---

## Common Widgets

| Widget          | HTML                      |
| --------------- | ------------------------- |
| `TextInput`     | `<input type="text">`     |
| `PasswordInput` | `<input type="password">` |
| `EmailInput`    | `<input type="email">`    |
| `Textarea`      | `<textarea>`              |
| `Select`        | `<select>`                |
| `CheckboxInput` | `<input type="checkbox">` |
| `FileInput`     | `<input type="file">`     |

---

## Widget Attributes

Add HTML attributes using `attrs`.

```python
username = forms.CharField(
    widget=forms.TextInput(attrs={
        "class": "form-control",
        "placeholder": "Enter username"
    })
)
```

Generated HTML:

```html
<input type="text" class="form-control" placeholder="Enter username">
```

---

# 7. Custom Widgets

Custom widgets allow **custom HTML rendering**.

Used when default widgets are insufficient.

---

## Basic Custom Widget

```python
from django.forms import Widget

class CustomTextInput(Widget):

    template_name = "widgets/custom_input.html"
```

---

## Widget Template

```html
<input type="text"
       name="{{ widget.name }}"
       value="{{ widget.value }}"
       class="custom-input">
```

---

## Using Custom Widget

```python
class DemoForm(forms.Form):

    name = forms.CharField(widget=CustomTextInput)
```

---

# Overall Django Form Lifecycle

```
User fills form
        ↓
POST request
        ↓
Form(request.POST)
        ↓
Validation (is_valid)
        ↓
Errors OR cleaned_data
        ↓
Process data / save
```

---

# Most Important Things to Remember

1️⃣ Validation runs **only after `is_valid()`**

2️⃣ `cleaned_data` exists **only for valid fields**

3️⃣ `ModelForm` can **save directly to database**

4️⃣ Widgets control **HTML rendering**

5️⃣ Errors stored in **`form.errors`**

6️⃣ `clean_<field>()` → field validation
`clean()` → cross-field validation
