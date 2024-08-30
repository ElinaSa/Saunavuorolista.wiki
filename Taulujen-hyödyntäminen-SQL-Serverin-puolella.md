# Toimenpiteet SQL Power Architectissa

Suunnitellun rakenteen hyödyntämiseksi SQL Server Management Studiossa valitaan SQL Power Architectin toimintorivillä Forward Engineering SQL Scriptiä:   
![image](https://github.com/user-attachments/assets/042041f0-ea4c-48db-a662-d03f5f977efa)

![image](https://github.com/user-attachments/assets/ee13fd25-0d0b-4880-8814-0691f5503216)


Tässä kohtaa ohjelma kertoo mahdollisista virheistä. (Itselläni oli livahtanut ääkkösiä taulujen ja sarakkeiden fyysisiin nimiin (physical name), joten palasin korjaamaan nimet.) Uudella yrityksellä herjasi edelleen joistain jo korjatuista nimistä, joten valitsin Quick Fix All -toiminnon.

![6xmLF0Fp1J](https://github.com/user-attachments/assets/56a0d898-8056-4017-946b-8bef42321559)

Tämän jälkeen näkyviin tulee luotujen taulujen skripti, jonka tallensin nimellä LuoSaunavuorotTietokanta. Lisäksi kopioin skriptin, jotta se on helposti käytettävissä SQL Serverin puolella.

![javaw_35TeXMYPZB](https://github.com/user-attachments/assets/5cf8c93c-382c-4b2b-817e-49e85f4e3fff)

# Toimenpiteet SQL Serverissä

Microsoft SQL Server Management Studiossa mennään vasemman laidan Object Explorer valikossa kansion Databases päälle ja klikataan hiiren kakkosnapilla, tämän jälkeen valitaan New Database.

![image](https://github.com/user-attachments/assets/219f51b3-09ed-46ff-b33f-3cfdb2e52a91)

Tämän jälkeen luotava tietokanta nimetään General-välilehdellä, jolla myös määritellään owner ja initial sizes. Options-välilehdellä määritellään kieliasetukset (Finnish_Swedish CI_AS) kohdassa Collation.

:warning: Älä paina `Add`-nappia! OK:lla eteenpäin!

![image](https://github.com/user-attachments/assets/8ed1139e-07f3-4af3-902e-d0749fafa571)

Mene tietokantalieriön Saunavuorot päälle ja ota hiiren kakkospainikkeella New Query. Tyhjään kyselyyn liitä Architechista kopioitu skripti. Aja se toiminnolla Execute. (Järkevää olisi kokeilla ensin Parse-toiminnolla.)

![image](https://github.com/user-attachments/assets/8139ba45-2ca6-4e16-b62e-f5ca3dd0c676)



