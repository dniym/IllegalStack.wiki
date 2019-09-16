<div class="faqlist">
  <ol>
  <r:children:each>
    <li><a href="#<r:slug />">FAQ Index<r:title /></a></li>
    <li><a href="https://github.com/dniym/IllegalStack/wiki/How-do-I-edit-the-configuration%3F">Config Editor<r:title /></a></li>
  </r:children:each>
  </ol>
</div>

<r:children:each>
<div class="faqitem">
  <a name="<r:slug />"><h3><r:title /></h3></a>
  <r:content />
</div>
</r:children:each>