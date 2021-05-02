## 5.1
1. Kynntu þér hvernig interrupts virkar og svaraðu eftirfarandi spurningum:
   1. Hvernig notar þú interrupts? 
      - Interrupts er gagnlegt þegar það þarf að láta hluti gerast sjálfkrafa í microcontroller og leisa tíma vandamál
   1. Hvenær er heppilegt að nota interrupts. komdu með dæmi? 
      - Það gæti verið gott að nota Interrupts þegar það er verið að vinna með breytanlegt viðnám
   1. Hvað eru volatile breytur? 
      - Volatile er notað þegar það er verið að nota breytur til að flitja gögn milli ISR og forritisins til að ganga í skugga um að breyturnar séu uppfærða rétt 
- [Hlekkur á myndband](https://youtu.be/BuAYH0ZilN0)
---
## 5.2
   1. Hvað er átt við með samstilltum (e. synchronous) samskiptastaðli? 
      - Allar samskiptareglur þar sem tæki deila klukku er notað samstilltum
   1. Útskýrðu master-slave samskipti í SPI útfrá; MISO, MOSI, SCLK og CS/SS.
      - SCLk er klukkan sem slær taktin svo tækið á móti geti greint út hvað er verið að send
      - CS/SS er notað til að virkja tækið sem er verið að senda í
      - MOSI er notað til að senda gögnin svo tækið á móti geti lesið hvað er verið að senda
      - MISO er notað ef það þarf að senda upplýsingar til baka 
   1. Hverjir eru helstu kostir og ókostir við SPI?
      - Það er hægt að streina gögnum án truflanna og er ekki flókið kerfni og það er hægt að senda tvö skilaboð í einu
      - Notar fjóra víra og eingin viðurkenning að gögnun hafi borist alla leið og leifir aðeins einn master

---
## 5.4
1. Til hvers er `IRQ` pinninn og hvernig væri hægt að nota hann td. fyrir fjarstýrða bílinn?
- er truflunarpinni sem gerir stjórnandanum viðvart að ný gögn eru í vinnslu
- [Hlekkur á myndband](https://youtu.be/hZ4C29rjv80)
---
## 5.5
Þú sást verkefnið hja mér og sagði að ég þirti ekki að setja það upp aftur því ég tók óvart mynd en ekki myndband
- [Hlekkur á mynd](https://scontent.xx.fbcdn.net/v/t1.15752-9/180978911_1764148953763670_2807733265599942397_n.jpg?_nc_cat=109&ccb=1-3&_nc_sid=58c789&_nc_ohc=8IgmJdiD3cgAX-cfl6K&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=1724587d3658e07095688cca67d66cf2&oe=60B5DF65)
---
## 5.6
   1. I2C notar message og address, hvað er það og hvernig virkar það?
     -Með I2C eru gögn flutt í skilaboðum. Skilaboðum er skipt upp í ramma gagnanna. Hver skilaboð eru með heimilisfangaramma sem inniheldur tvöfalt heimilisfang þrælsins og einn eða fleiri gagnaramma sem innihalda gögnin sem send eru. Skilaboðin innihalda einnig upphafs- og stöðvunarskilyrði, lesa / skrifa bita og ACK / NACK bita á milli hvers gagnaramma:
   1. Hvað er hægt að senda mikið af gögnum (bits) í einu?
     - 7 bita
   1. Hver er helsti munurinn á SPI og I2C? 
     - SPI er ekki með start og stopp bita. I2C styður margvíslegan búnað á sömu tengibrautinni án viðbótarvallína (vinnur á grunni adressu tækisins): SPI þarf viðbótarmerki (þrælavallínur) eða línur til að stýra mörgum tækjum á sömu tengibraut. I2C hentar betur fyrir miklar vegalengdir.
---
## 5.7
1. Útskýrðu hvað eftirfarandi kóði gerir:
   1. Wire.beginTransmission(ADDRESS); Hvaða ADDRESS eru ekki í boði?
   - Byrjaðu sendingu á I2C þrælatækið með uppgefnu heimilisfangi. Í kjölfarið bíður biðröð fyrir sendingu með write () aðgerðinni og sendu þau með því að kalla á endTransmission (). Þetta er 7- bita address (fatta ekki alveg spurninguna, doldið illa orðuð)
   3. Wire.onReceive(receiveEvent); og Wire.onRequest(requestEvent); 
   - Wire.onReceive(receiveEvent), Skráir aðgerð sem kallar á þegar þræla tækið fær sendingu frá húsbónda.
   - Wire.onRequest(requestEvent), Skráir aðgerð til að kalla á þegar húsbóndi óskar eftir gögnum frá þrælatæki.
---
## 5.8
1. Svaraðu eftirfarandi spurningum:
   1. Hvernig virkar MPU6050 og hvað að er hægt að gera með honum?
   - MPU6050 hefur bæði snúðáttavita og hraðamæli, en með þeim má mæla snúning á öllum þremur öxlunum, staðbundna hröðun af völdum þyngdarafls, ásamt hreyfingu, höggi, eða breytilega hröðun af völdum titrings.
   3. Hvað gera XDA og XCL pinnarnir?
   - XDA er ytri I2C gagnalínan. Ytri I2C tengibrautin er til að tengja utanáliggjandi skynjara.
   - XCL er ytri I2C klukkulína.
- [Hlekkur á myndband](https://youtu.be/7TP3eqT5hH0)
- [Hlekkur á myndband](https://youtu.be/I-04tSv2VdE)
---
## 5.9
- [Hlekkur á myndband](https://youtu.be/a-pieQlNXEk)
