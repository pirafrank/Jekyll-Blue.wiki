Make your email secure in 2 steps:

1 - Go to ```_config.yml``` 

2 - In *encryptedemail* type your email with **1 space** between each character (don't worry, it will be displayed correctly :smiley:). You're done!

**Example**

If your email is *myawesome@email.com*, then type *m y a w e s o m e @ e m a i l . c o m*.

**Note**

If you don't use *encryptedemail*, your plain email will be used (if in _config.yml).

**Always-secure email**

Use the code below wherever you want (even in markdown pages!) to secure your email.

```html
<div class="safe-email">
    <a href="mailto:{{ site.encryptedemail }}" onclick="this.href=this.href.replace(/ /g,'')">{{ site.encryptedemail }}</a>
</div>
```
