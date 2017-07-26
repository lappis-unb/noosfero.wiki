# Página de Professores

## CSS
```css
<style>
#block-229 .block-inner-2{ overflow: auto; height: 300px; }

#block-229 .block-title,
.block-footer-content
{display:none;}

</style>

```
## JavaScript
```javascript
<script type="text/javascript">

function sortUnorderedList(ul, sortDescending) {
  if(typeof ul == "string")
            ul = document.getElementById(ul);

  var lis = ul.getElementsByTagName("LI");
  var vals = [];

  for(var i = 0, l = lis.length; i < l; i++)
  vals.push(lis[i].innerHTML);
  vals.sort();
  if(sortDescending)
    vals.reverse();

    for(var i = 0, l = lis.length; i < l; i++)
      lis[i].innerHTML = vals[i];
     }

     window.onload = function() {
     var desc = false;
     sortUnorderedList("block-229", desc);
  }

</script>

```

# Index - Sugerir Notícia

## HTML

```html

<a id="article-suggestion" href="https://fga.unb.br/myprofile/unb-gama/cms/suggest_an_article">
<i class="suggest-article-icon"></i>
Sugerir Notícia
</a>

```
