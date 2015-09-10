


#Installation

F?r att f? en dialog med ett _tyck till_ formul?r p? valfri sida via beh?vs javascriptet `jquery.tycktill.js` laddas, samt en l?nk f?r att ?ppna dialogen l?ggas till, inget mer!

`jquery.tycktill.js` ?r en [jQuery](http://jquery.com ) plugin och har f?ljande beroende:
 
  * jQuery
  * jQuery UI (Dialog is enough)
  * jQuery UI CSS
  * style/dialog.css
 
F?r att f?renkla s? att man slipper l?nka till alla dessa skript kan man l?nka till endast ett: ?tycktill-loader.js` som i sin tur laddar allt som beh?vs. Skriptet kollar innan det laddar s? har du redan jQuery p? sidan kommer det inte laddas igen.

Ex.
<code language="html">
<script src#"http://host/path/to/js/tycktill-loader.js" type"text/javascript" language#"javascript" charset"utf-8"></script>    
</code>

F?rutom skriptet beh?vs minst en l?nk/knapp/html-element med klassen "tycktill". Dessa element ?ppnar en dialog med ett f?rkonfigurerat Tyck-Till formul?r. Som grund konfiguration kommer den angivna l?nken (href/data-url) att anv?ndas som k?lla till dialogens iFrame.

Ex.
<code language="html">
<a class#"tycktill" href"http://path/to/page" data-url#"http://path/to/iframe/" title"Tyck till">Tyck till!</a>
</code>
 
#Konfiguration
 
Det finns tv? s?tt att konfigurera dialogen:

  1.  Global konfiguration som definerad i en javascript variabel (i globalt scope) kallad `tycktill_options`. Detta skall defineras *innan* tyck-till skriptet.
  1.  Attribut p? l?nken/knappen/html-elementet
 
## 1: Global konfiguration 

Ett exempel med standard v?rden. F?rutom dessa g?ller alla m?jliga v?rden som [jQuery Dialogen](http://jqueryui.com/demos/dialog/ ) tar.

<code language="javascript"> 
<script type#"text/javascript" language"javascript" charset="utf-8"> 

    var tycktill_options = {
       type: 'iframe',             // 'iframe' eller 'ajax', (ajax fungerar endast p? tycktill server) 
       width: 610,                 // dialogens storlek
       height: 625,     
       title: 'Tyck till',         // standard titel om ingen anges via attribut p? l?nken
       modal: true,                // skuggar bakgrunden
       resizable: true,            
       autoOpen: false,            // ?ndra inte detta v?rdet
       show: 'slide',              // animationen som anv?nds n?r dialogen ?ppnas
       hide: { effect: 'fade', duration: 1500 },    //animationen som anv?nds n?r dialogen st?ngs
       default_url:  'http://{localhost:9090}/tyck-till/tycktill/KontaktaOss?formName={form}',  
       trigger_sel: '.tycktill'    // vilken klass vi ska leta efter p? l?nkar/knappar 
    };
</script> 
</code> 
 
 
## 2: Attribut konfiguration

Vissa delar av dialogen kan konfigureras via attribut p? den l?nk/knapp/html-element som ?ppnar dialogen.

Attribut som konfigurerar ?r: 
  * `href`       S?tter SRC p? iframen, dvs vilket formul?r som ska visas
  * `title`      S?tter titeln p? dialogen
  * `data-url`   S?tter SRC p? iframen, kan inneh?lla `{form}` om den anv?nds i kombination med _data-form_ attributet, d? kommer `{form}` bytas ut mot v?rdet d?ri. Om data-url attributet finns ignoreras href och man kan d?rmed ha l?nkar som l?nkar till en viss sida men visar en annan dialog.
  * data-form  V?rdet som  ers?tter `{form}` i SRC p? iframen.
 
Exempel:
<code language="html">
    <!-- ordinary link, url of iframe taken from href -->
    <a id#"goToPage" class"tycktill" title#"Kontakta oss" href"http://140.166.207.115:9090/tyck-till/tycktill/KontaktaOss?formName=default">Kontakta oss!</a>
    
    <!-- button, using data-form and data-url -->
    <button  class#"tycktill" title"Kontakta oss, knapp" 
             data-form="default"
             data-url#"http://140.166.207.115:9090/tyck-till/tycktill/KontaktaOss?formName{form}"
             href#"http://www.youtube.com/watch?vdQw4w9WgXcQ&ob=av2e">Kontakta oss!</button> 
    
    <!-- button just using data-url -->
    <button  class#"tycktill" title"Kontakta oss, knapp" 
             data-url#"http://140.166.207.115:9090/tyck-till/tycktill/KontaktaOss?formNamedefault"
             href#"http://www.youtube.com/watch?vdQw4w9WgXcQ&ob=av2e">Kontakta oss!</button> 
 
</code>

Notera att man kan definiera iframens URL i den globala konfigurationen och d?rmed ha flera l?nkar som ?ppnar dialoger med olika formul?r p? samma sida, eller s? kan man f?r enkelhetens skull bara ge dem olika href.


# Migrering fr?n tidigare version  

Tidigare version kr?vde mer HTML, som nu kan tas bort. (Om jQuery och jQuery UI inte anv?nds p? sidan kan ?ven dessa importer tas bort.)

I huvudet skall detta tas bort:
<code language="javascript">
 <script type#"text/javascript" src"http://tycktill.vgregion.se/tyck-till/tycktill/resources/js/tycktill-dialog.js"></script>

  <script type="text/javascript">
          
            $(document).ready(function() {
                initIFrameDialog('#modalDiv',
                        '#iFrameDialog',
                        '#goToPage',
                        'http://tycktill.vgregion.se/tyck-till/tycktill/KontaktaOss',
                        'formName=hitta',
                        'Kontakta Oss');
            });
            </script>
</code>

I kroppen skall detta tas bort:
<code language="html">
<div id="modalDiv">
<iframe id#"iFrameDialog" height"100%" width#"100%" marginheight"500px" marginwidth#"500px" frameborder"0" scrolling#"no" src"tycktill.html">
</iframe>
</div>
</code>