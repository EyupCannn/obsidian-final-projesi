
#HTML ile yazılan kodları #CSS ile düzenlemenin üç farklı yolu vardır: Dahili (Internal) CSS, Satır İçi (Inline) CSS ve Harici (External) CSS. Bu not, [[HTML-Temelleri]] ile oluşturulan yapıların nasıl biçimlendirildiğini gösterir.

## Dahili (Internal) CSS
CSS kodları HTML belgesinin `<head>` ve `</head>` etiketleri arasına eklenen `<style>` etiketi içine yazılır. Bu yöntem, sayfadaki ilgili etiketlere ortak stil vermek için kullanılır.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Dahili CSS Örneği</title>
  <style>
    body {
      background-color: yellow;
    }
    h1 {
      color: navy;
      text-align: center;
    }
    p {
      font-size: 16px;
      color: blue;
    }
  </style>
</head>
<body>
  <h1>Başlık</h1>
  <p>Bu bir paragraf örneğidir.</p>
</body>
</html>
````

## Satır İçi (Inline) CSS

CSS kodları doğrudan HTML etiketinin içine, `style=""` olarak yazılır. Yalnızca yazıldığı tek bir HTML etiketini etkiler.

HTML

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Satır İçi CSS Örneği</title>
</head>
<body>
  <h1 style="color: blue; text-align: center;">Mavi Ortalanmış Başlık</h1>
  <p style="color: green; font-weight: bold;">Yeşil ve kalın bir paragraf.</p>
</body>
</html>
```

## Harici (External) CSS

Tasarım kodlarını ayrı bir `.css` dosyasında tutup HTML sayfasına `<link>` etiketi ile bağlama yöntemidir. Birden fazla sayfadan oluşan web sitelerinde tüm tasarımı tek bir dosyadan yönetmek için kullanılır.

CSS

```css
body {
  background-color: #f4f4f4;
  font-family: Arial, sans-serif;
}

h1 {
  color: #2c3e50;
  text-align: center;
}

p {
  color: #555555;
  font-size: 16px;
}
```

HTML dosyasında `<head>` etiketleri arasına `<link>` etiketini ekledikten sonra `href=""` kısmına `.css` ile oluşturduğunuz dosyanın adını yazınız (örneğin `stil.css` veya `style.css`).

HTML

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Harici CSS Örneği</title>
  <link rel="stylesheet" href="stil.css">
</head>
<body>
  <h1>Harici CSS ile Tasarlanmış Başlık</h1>
  <p>Bu sayfanın görünümü ayrı bir CSS dosyasından kontrol ediliyor.</p>
</body>
</html>
```

## İlgili Notlar

* [[HTML-Temelleri]]
* [[Sematik-HTML]]

#temel