



# Inneh?ll  


* Inneh?ll 
* Introduktion 
 *Komponenter:
 *Beroenden (oppna-program):
 *Beroenden (tredje part):
* System?versikt 
 * Orbeon-konfiguration 
* S?tta upp sin lokala utvecklingsmilj? 
 * Installation av Orbeon 
 * Deploy av web-projektet 
 * Testa portlets lokalt 
  * Deploy av portlets till !OpenPortlet Container 
* Att skapa en release p? google code 

# Introduktion 
Tyck Till ?r en applikation som anv?nds f?r att skicka felrapporter samt ?vrig feedback. Den anv?nds f?r att hantera felrapporter och ?vrig feedback i portalen. Felrapporterna skickas vidare till konfigurerbara m?l(idag USD, Pivotal Tracker eller EMail). Ett portlet-filter samt ett servlet-filter finns f?r att f?nga Java Exceptions som inte hanteras p? annat s?tt. 

##Komponenter:
tyck-till-test-portlet (Visar hur en portlet anpassas f?r Tyck-till m.h.a. portletFilter)

tyck-till-test-servlet  (Visar hur en webapp anpassas f?r Tyck-till  m.h.a. servlet Filter)

tyck-till-core-bc-module-portlet(Tyck-till portlet med formul?r i Iframe)

tyck-till-core-bc-module-web (Tyck-till applikationen)

tyck-till-core-bc-composite-svc ( Logik f?r routning av felrapporter till de olika m?len)

##Beroenden (oppna-program):

commons-util-core-bc-composite-svc-ldap

commons-util-core-bc-composite-svc-usd

commons-util-core-bc-composite-svc-pivotaltracker

##Beroenden (tredje part):

Spring, Jersey, Axis, Orbeon, slf4j, aop-alliance, commons-codec, ... (se pom-filer f?r detaljer)

Applikationen bygger p? ett formul?r implementerat enligt standarden [XForms](http://www.w3.org/TR/xforms/ ). Som implementation av XForms anv?nds open source-produkten [Orbeon](http://www.orbeon.com ). Se [referensarkitekturens anvisningar](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Anslutningsskikt_formularhantering_XForms ) f?r mer information om hur XForms och Orbeon skall anv?ndas.

# System?versikt  

Nuvarande beta-version av Orbeon har inte g?tt att k?ra varken p? !WebSphere Portal 6.1 eller LifeRay 5.2.3. D?rf?r k?r vi Tyck till som en webapplikation p? Tomcat tills vidare. Webbapplikationen ?r sedan inl?nkad i portalen via en IFrame. 

Test-portlet-modulen inneh?ller en enkelt testportlet som ?r till f?r att testa portletfiltret, som ?ppnar upp felformul?ret i ett popupf?nster. Filtret f?ngar b?de information om felet som uppst?tt samt om vilken anv?ndare som var inloggad. 
 
 
## Orbeon-konfiguration 

Tyck till k?r _separat deployment_ av Orbeon enligt instruktionerna som ?terfinns [h?r](http://www.orbeon.com/ops/doc/reference-xforms-java ). Orbeon.war har d?pts om till orbeon-3.7.0.war och deployats p? Tomcat - detta f?r att man ska kunna k?ra flera olika versioner samtidigt.

Observera att filterklassen ?r felaktigt namngiven i Orbeon-dokumentationen ovan. F?r orbeon-3.7.1 ska det vara (se web.xml i core-bc/modules/web modulen): 

    <filter-name>orbeon-xforms-filter</filter-name>
      	<filter-class>org.orbeon.oxf.servlet.OPSXFormsFilter</filter-class>
      	<init-param>
      		<param-name>oxf.xforms.renderer.context</param-name>
      		<param-value>/orbeon</param-value>
      	</init-param>
    </filter>
    

Cross-context-setup (enligt Orbeon-dokumentationen ovan) har satts genom en context.xml fil under META-INF-katalogen i core-bc/modules/web modulen. 

# S?tta upp sin lokala utvecklingsmilj? 

F?r att utveckla och k?ra projektet lokalt anv?nds referensarkitekturens utvecklingsmilj?. B?rja d?rf?r med att s?tta upp utvecklingsmilj?n enligt [referensarkitekturens instruktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ). Se [Source](https://github.com/Vastra-Gotalandsregionen//oppna-program-tyck-till/source/checkout ) f?r information om hur du checkar ut k?llkoden. 

## Installation av Orbeon 

Ladda hem Orbeon 3.7.1 fr?n http://forge.ow2.org/project/showfiles.php?group_id=168. 

Packa upp distributionen till en tempor?r katalog. G? till Eclipse. V?lj import->war-file. Peka ut orbeon.war som ligger i roten p? orbeon-distributionen. Anv?nd defaultinst?llningar. 

V?lj refactor->rename p? projektet. D?p om det till "orbeon-3.7.0".

Deploya orbeon-3.7.0 p? Tomcat via Eclipse (genom att v?lja _Add and remove projects_ p? servern).  

## Deploy av web-projektet 

Deploya ?ven /tyck-till-core-bc-module-web-projektet i Tomcat fr?n Eclipse. Formul?ret deployas default p? `http://<Tomcat URL>/tyck-till-core-bc-module-web/xforms-jsp/index.jsp`. 


## Testa portlets lokalt 

Tyck till inneh?ller tv? portlets. Maven-modulen core-bc/module/portlet inneh?ller produktionsportletten, som l?nkar in tyck-till-formul?ret i en IFrame. Test-portlet-modulen inneh?ller en enkelt testportlet som ?r till f?r att kasta exceptions och testa Portletfiltret, som i sin tur ?ppnar upp felformul?ret i ett popupf?nster. B?da portlettarna har inst?llningar i portlet.xml . Dessa inst?llningar beh?ver ?ndras beroende p? vilken milj? man vill k?ra mot. 

    
    


F?r att testa/utveckla dessa lokalt har !OpenPortlet Container p? Glassfish anv?nts. Se [referensarkitekturens anvisningar f?r portlets](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc ) f?r mer information om utveckling av JSR 286-portlets och hur installationen av !OpenPortlet Container och Glassfish g?r till.

### Deploy av portlets till !OpenPortlet Container  

Starta Glassfish. G? d?refter till http://localhost:8080/portletdriver/admin. V?lj tyck-till-portlet.war och tryck p? Deploy. G? d?refter till Portlets-fliken d?r default-portletf?nstret automatiskt har uppdaterats med tyck-till-portleten.

G?r p? samma vis f?r att deploya tyck-till-test-portlet.war. 

# Att skapa en release p? google code 

Instruktioner finns [h?r](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program ).