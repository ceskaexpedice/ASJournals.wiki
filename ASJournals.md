
## Instalace
Aplikace běží pod tomcatem a nodejs.

### Tomcat:  
Aplikace je nakonfigurována tak, aby běžela jako ROOT webapp v tomcatu. Nasazení aplikace můžeme provést 2 způsoby: 
   - zkopírujeme obsah souboru ROOT.war do adresáře webapps/ROOT umístěném v instalaci tomcatu
   - stopneme tomcat, zkopírujeme soubor ROOT.war do adresáře webapps, smažeme adresář webapps/ROOT a nastartujeme znovu tomcat. Soubor ROOT.war se automaticky rozbalí a vytvoří adresář webapps/ROOT

### Nodejs
Aplikace je podávaná jako "jednostránková" javascriptová aplikace. Vyhledávací portály, jako  např. Google, nejsou schopné indexovat správně tyto typy stránek. Proto je nutné, aby aplikace podávala již předrenderované stránky. Pomocí knihovny Angular Universal, bežícím pod nodejs, toho dosáhneme.

Vyzkoušena verze v10.19.0.
Node proces se spustí z adresáře, kde je instalována tomcatová aplikace. Příklad konfigurace service pro nodejs:


      [Unit]
      Description=NodeJS service
      After=network.target
      
      [Service]
      User=k5journals
      Group=k5journals
      RestartSec=20
      Restart=always
      
      WorkingDirectory=/opt/tomcat/apache-tomcat-9.0.54/webapps/ROOT/
      ExecStart=node server/main.js http://localhost:8080/ > node.log 2> node_err.log
      
      [Install]
      WantedBy=multi-user.target

Spuštěním tohoto příkazu bude nodejs bežet pod portem 4000. 

Konfigurace Apache Virtual Host pro port 80 vypadá např. takto:

      <VirtualHost *:80>
            ServerAdmin email@email.cz
            ServerName k7journals.inovatika.dev
            ServerAlias k7journals.inovatika.dev
            DocumentRoot /var/www/k7journals.inovatika.dev
            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
      
            <Directory /var/www/k7journals.inovatika.dev/>
                  Options FollowSymLinks
                  AllowOverride All
            </Directory>

            <IfModule mod_proxy.c>
                  ProxyPass / http://127.0.0.1:4000/
                  ProxyPassReverse / http://127.0.0.1:4000
                  ProxyPassReverseCookiePath / /
            </IfModule>
    
            RewriteEngine on
            RewriteCond %{SERVER_NAME} =k7journals.inovatika.dev
            RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
      </VirtualHost>

Dále je potřeba nainstalovat solr (http://lucene.apache.org/solr/), min verze 6.5.0  
Následně zkopírujeme obsah adresáře https://github.com/ceskaexpedice/K5Journals/tree/master/solr do adresáře solr_home 

### Přidání prvního admin uživatele
V admin rozhraní solr je nutné přidat do core "users" uživatele s administratorskými právy. 
http://localhost:8983/solr/#/users/documents

      {
        "name":"Administrator",
        "isAdmin":true,
        "username":"admin",
        "pwd":"-12d5a1dee0c00546afa8b9b85c12c0e0932bae9c76018b24"
      }
Tímto se vytvoří uživatel s přihlašovacím jménem "admin" a heslem "admin". Toto heslo lze změnit v administrativním rozhraní aplikace:

![image](https://user-images.githubusercontent.com/5946836/220854391-1d0e66fc-24b7-42b4-879c-97d2bb26a796.png)



## Konfigurace
Konfigurace aplikace se nachází v adresáři ~/.asjournals.  
Zde jsou umístěny následující soubory:
  
 **config.json**: soubor kde se konfiguruje aplikace. Výchozí nastavení:  

      {  
        "client":{  
         },  
        "server":{    
          "solr.host": "http://localhost:8983/solr/",
          "krameriusUrl": "https://kramerius.lib.cas.cz",
          "api.point": "http://localhost/search/api/v5.0",
          "api.point.k7": "https://kramerius.lib.cas.cz/search/api/client/v7.0",
          "img.point": "http://localhost/search/img",
          "langsMap": {
            "cs": "cze",
            "de": "ger",
            "en": "eng"
         }, 
         "citation_server": "https://citace.ceskadigitalniknihovna.cz/api/v1?format=html&lang=cs&url="
                  }  
      }  

   Konfigurační soubor se dělí na dvě části: klienta a serveru.  
   


## Administrace 

 V konfiguračním adresáři se dynamicky vytváří podadresáře s konfigurací každého časopisu. 

**texts**: zde se nachází editovatelné soubory aplikace:  home, o-casopisu, pro-autory, atd.
 Vyjímka je adresář "magazines", který má editovatelné soubory pro sekce "o-projektu" a "kontakt".

### Journal
  Pokud se nacházíte v určitém časopisu, sekce administrace dovoluje editovat určitou skupinou stránek. Také lze zobrazit/schovat položky v rozhraní.   
  Pomocí tlačítka "přidat uuid" lze přidat nový ročník. Tato akce spustí proces indexace daného ročníku z Kraméria.
 
![](https://github.com/ceskaexpedice/K5Journals/blob/master/wiki/admin.png)


## Administrace seznamu časopisu

Zde je možné vytvořit, měnit a odstranit aktivní časopisy.

![](https://github.com/ceskaexpedice/K5Journals/blob/master/wiki/admin_journal.png)

## Editace vydavatelů  

Zde je možné vytvořit, měnit a odstranit seznam vydavatelů.

![](https://github.com/ceskaexpedice/K5Journals/blob/master/wiki/admin_editors.png)