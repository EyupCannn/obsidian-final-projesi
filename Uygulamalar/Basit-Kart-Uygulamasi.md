# Basit-Kart-Uygulamasi

Bu küçük uygulamada [[HTML-Temelleri]] ve [[Sematik-HTML]] ile kart yapısını kurup, [[Box-Model]] ve [[FlexBox]] kullanarak kartları düzenli ve hizalı bir şekilde ekrana yerleştirdim. İleride buton etkileşimi için [[JavaScript-Temelleri]] ekleyerek geliştirebilirim.

## Kod Örneği

```html
<section class="kart-alani">
  <article class="kart">
    <h2>Not Kartı</h2>
    <p>HTML ve CSS temel kavramlarını bir arada deneme örneği.</p>
  </article>
</section>
```

CSS

```css
.kart-alani {
  display: flex;
  gap: 16px;
}

.kart {
  box-sizing: border-box;
  width: 260px;
  padding: 16px;
  border: 1px solid #2c3e50;
}
```

## Çıktı

![[Pasted image 20261214092632.png]]

## İlgili Notlar

- [[HTML-Temelleri]]
- [[Sematik-HTML]]
- [[Box-Model]]
- [[Flexbox]]
- [[JavaScript-Temelleri]]
- [[CSS-Temelleri]]

#uygulama #html #css