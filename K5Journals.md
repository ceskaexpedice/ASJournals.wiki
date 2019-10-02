
## Instalace
Aplikace bezi pod tomcatem.  
Aplikace je konfigurovana aby bezela jako ROOT webapp v tomcatu. Muzeme to dosahnout 2 zpusoby: 
   - Prejmenovat soubor k5journals.war na ROOT.war a kopirovat do webapps tomcatu. 
   - Kopirovat obsah souboru k5journals.war v adresari webapps/ROOT tomcatu.  


Je potreba instalovat solr (http://lucene.apache.org/solr/), min verze 6.5.0  
Kopirovat obsah adresari https://github.com/incad/K5Journals/tree/master/solr do solr_home adresari 

## Konfigurace
Konfigurace aplikace se nachazi v adresari ~/.k5journals.  
Tady lze najit nasledujici soubory:  
 config.json: soubor konfigurujici aplikace. Vychozi nastaveni:  

      {  
        "client":{  
         },  
        "server":{    
          "solr.host": "http://localhost:8983/solr/",  
          "api.point": "https://kramerius.lib.cas.cz/search/api/v5.0",  
          "img.point": "https://kramerius.lib.cas.cz/search/img",  
                  }  
      }  

   Konfiguracni soubor deli se na dve casti: klientova a serverova.  
   

  users.json: konfigurace uzivatelu a jejich roli. pwd je heslo pro danneho uzivateli. "ctx" definuje na jake casopisy ma pravo editovat. Pokud ctx je admin, uzivatel ma prava editovat vsechno, vcetne seznam casopisu. 
  Priklad: 

     {
       "test": {"pwd": "test", "ctx": "kad"},
       "a": {"pwd": "a", "ctx": "vav,kad"},
       "b": {"pwd": "b", "ctx": "admin"}
     }



## Administrace  

 V konfiguracnim adresari se dynamicky vytvareji podadresare konfiguraci kazdeho casopisu. texts: tady se nachazeji editovatelne soubory aplikace:  home, o-casopisu, pro-autory, atd.
 Vyjimka je adresar "magazines", ktery ma editovatelne soubory pro sekce "o-projektu" a "kontakt" cele aplikace.

### Magazines
  V sekci administrace lze editovat seznam aktivnich casopisu v aplikaci.
### Journal
  Sekce administrace dovoluje editovat urcitou skupinou stranek. Take lze zobrazit/schovavat polozky v rozhrani.   
  Pomoci tlacitka "pridat uuid" lze pridat novy rocnik. To spusti proces indexace danneho rocniku z Krameria.   


# Magazines

## Instalace
Aplikace bezi pod tomcatem.  
Kopirovat soubor magazines.war v adresari "instalace" do webapps tomcatu.  

Je potreba instalovat solr (http://lucene.apache.org/solr/), min verze 6.5.0  
Kopirovat obsah adresari https://github.com/incad/K5Journals/tree/master/solr do solr_home adresari 

## Konfigurace
Konfigurace aplikace se nachazi v adresari ~/.magazines.  
Tady lze najit nasledujici soubory:  
    config.json: soubor konfigurujici aplikace  
    magazines.json: soubor slouzici k definovani seznamu casopisu  
    editors.json: soubor slouzici k definovani seznamu vydavatele  
    texts: kontakt_cs.html a o-projektu_cs.html jsou nahrane do odpovidajici sekce rozhrani.  


## Editace casopisu.
Seznam casopisu je indexovany ze souboru, ktery se nachazi v konfiguracni adresari.  
Priklad souboru je tady:  
https://github.com/incad/K5Journals/blob/dev/solr/magazines/magazines.json


### Struktura zaznamu:

    {
      "id": 1, 
      "title": "Právník",
      "img": "https://kramerius.lib.cas.cz/search/img?uuid=uuid:e8273fdf-be68-4e0b-8b54-be7b0f55a4b0&stream=IMG_THUMB", 
      "vydavatel": "Knihovna AV ČR, v. v. i.", 
      "vydavatel_id": "KNAV", 
      "oblast": "Sociálně-ekonomické vědy", 
      "issn": "1210-8510", 
      "pristup": "Open Access", 
      "kontakt": "kvo@knav.cz", 
      "keywords": [
        "knihověda", 
        "dějiny knihy",
        "dějiny knihtisku",
        "dějiny knihoven"
      ],
      "desc": "Časopis je zaměřen na zveřejňování výsledků bádání v oblasti dějin knihy, knihtisku a knihoven v Čechách a na Moravě s časovým omezením do poloviny 19. století. Vedle pramenných a materiálových studií časopis uveřejňuje recenze a zprávy o domácí a zahraniční knihovědné produkci a informuje o konferencích a výstavách k dané tematice.",
      "web": "http://sluzby.incad.cz/k5journals/"
    }

 id musime rucne vytvorit. Muze to byt text.  
 vydavatel_id musi byt id ze seznamu vydavatelu.  


### Spusteni indexeru:  
http://sluzby.incad.cz/magazines/index?action=INDEX_MAGAZINES


## Editace vydavatelu.  

Seznam casopisu je indexovany ze souboru, ktery se nachazi v konfiguracni adresari.  
Priklad souboru je tady:  
https://github.com/incad/K5Journals/blob/dev/solr/editors/editors.json


### Spusteni indexeru:  
http://sluzby.incad.cz/magazines/index?action=INDEX_EDITORS
 

### Priklad zaznamu  
    {
      "id": "ARÚB",
      "typ": "Ústavy AV ČR",
      "name": "Archeologický ústav AV ČR, v. v. i., Brno",
      "adresa": "Čechyňská 363/19, 602 00 Brno",
      "web": "http://arub.avcr.cz/"
    }

id je volny text. Zobrazi v url pri zobrazeni vydavatele v aplikaci. 