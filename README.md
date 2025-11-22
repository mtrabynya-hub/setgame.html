# setgame.html
&lt;input id=i placeholder="{1, 2, 2, a}">&lt;button onclick="o.innerText=(new Set(i.value.replace(/^\{|\}$/g,'').split(',').map(s=>s.trim()).filter(Boolean))).size">Count&lt;/button>&lt;div id=o>&lt;/div>
