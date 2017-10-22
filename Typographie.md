# Typographie
## Voici tous les éléments de textes compris dans easy.css

### Les différents titres
```html
<h1>Ceci est le plus grand titre</h1>
<h2>Ceci est le second plus grand titre</h1>
<h3>Ceci est le troisième plus grand titre</h1>
<h4>Et ainsi</h1>
<h5>De suite</h1>
```

### Les sous-titres
```html
<h1 class="title">Ceci est un titre</h1>
<h2 class="sub">Ceci est un sous-titre</h2>
<!-- Sous-titre plus petit -->
<h1 class="small-title">Ceci est un titre (mais plus petit)</h1>
<h2 class="small-sub">Ceci est un sous-titre (mais plus petit)</h2>
```

### Paragraphe et liens
```html
<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Voluptatem commodi, blanditiis, illum distinctio
 asperiores minima debitis ab mollitia natus dicta cumque eaque! Consectetur, cumque nisi eligendi dignissimos
 omnis sed asperiores. Lorem ipsum dolor sit amet, consectetur adipisicing elit. Earum consequuntur tempore
 harum, nulla repellat! Accusamus est fuga vitae dolorum non aut magnam, nulla eveniet nobis praesentium
 ab dolorem explicabo officia. Lorem ipsum dolor sit amet,<!-- Ceci est un lien --> <a href="#">consectetur
 adipisicing</a> <!-- --> elit. Tenetur earum magni esse, ipsum aspernatur natus modi dicta nemo officiis sit
 repellat qui rem! Deleniti consequuntur illum sint expedita tempore quasi. Lorem ipsum dolor sit amet, consectetur
 adipisicing elit. Nemo omnis a adipisci dolores recusandae sed culpa ea quia accusamus cum maiores illo rerum incidunt magni, aliquid laudantium architecto deleniti, praesentium!</p>
```

### Bloc de citation
```html
<blockquote>
Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ipsam, nam! Blanditiis ipsum officia beatae impedit amet iure ut saepe similique quia natus, quasi rem, odit minima culpa! Quas, ut, ipsam. Consectetur adipisicing elit. Sed maiores impedit eligendi quidem fuga ipsa mollitia aspernatur assumenda. <small><i>Quelqu'un de connu</i></small>
</blockquote>
```
### Bloc de code
```html
<pre>
function calcul() {
  mA=inputA.value(); 
  mB=inputB.value();
  d=inputC.value(); 
  F = G*((mA*mB)/(d*d));
  F = F.toPrecision([3]); 
  res = createElement('h1','F = ' + F + " N");
  res.position(0,315);
}
</pre>
```

### Les listes
```html
<!-- Liste classique, à puces -->
<ul>
	<li>200g de chocolat noir pâtissier</li>
	<li>100g de beurre</li>
	<li>6 oeufs</li>
</ul>
<!-- Liste numérotée -->
<ul class="numbers">
	<li>Préchauffez le four à 180°C</li>
	<li>Faire fondre le chocolat au bain marie</li>
	<li>Faire fondre le beurre au micro-ondes</li>
	<li>Mélanger le beurre et le chocolat</li>
	<li>Battre les oeufs en neige</li>
	<li>Incorporer délicatement les oeufs en neige au mélange beurre + chocolat</li>
	<li>Verser dans des pots, et conserver 3h (minimum) au réfrégirateur</li>
</ul>
```