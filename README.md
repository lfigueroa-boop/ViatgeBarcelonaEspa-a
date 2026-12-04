# ViatgeBarcelona
El meu viatge

### 1. Llistat de sis eines de Google

| Eina | Propòsit | Target (Públic) |
| :--- | :--- | :--- |
| **Gmail** | Gestió de correu electrònic, filtres i comunicació professional. | Particulars, estudiants i empreses. |
| **Google Calendar** | Planificació d'esdeveniments, recordatoris i agendes compartides. | Equips de treball, centres educatius i ús personal. |
| **Google Maps** | Creació de rutes, ubicació de punts d'interès i navegació. | Viatgers, transportistes i públic general. |
| **Google Sheets** | Càlculs, gestió de pressupostos i anàlisi de dades amb fórmules. | Administratius, estudiants i gestors de projectes. |
| **Google Drive** | Emmagatzematge al núvol i sincronització d'arxius. | Qualsevol usuari que necessiti còpies de seguretat o compartir fitxers. |
| **Google Tasks** | Gestió de llistes de tasques pendents amb dates límit. | Usuaris que busquen productivitat personal. |

2. Diferència entre IMAP i POP3
   
 IMAP sincronitza els correus directament amb el servidor: si llegeixes, mous o esborres un missatge en un dispositiu, el canvi es reflecteix a tots els altres. En canvi, POP3 descarrega els correus al dispositiu local i, per defecte, els esborra del servidor, de manera que només els pots consultar des d'aquell equip i sense sincronització de carpetes

 4. Configuració a Gmail
 1. Filtre: Institut
 2.  <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-06-50" src="https://github.com/user-attachments/assets/dc8b87d7-5871-4d6d-9c33-6dd7f02d912b" />
 3. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-08-16" src="https://github.com/user-attachments/assets/45351032-6021-4075-9eca-be5674b0c5a7" />
2. Filtre: Publicitat
3. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-10-38" src="https://github.com/user-attachments/assets/d17c901a-e7b1-478b-8cbb-61ada10e3ac1" />
4. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-11-32" src="https://github.com/user-attachments/assets/470c6ea2-7c69-427d-b3e2-850f31e23d43" />
3. Filtre: Professor1 Ruben Arroyo
4. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-15-59" src="https://github.com/user-attachments/assets/168be687-dfff-45ed-8226-e2ad03923fe1" />
5. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-16-14" src="https://github.com/user-attachments/assets/a11e73dc-17ce-46ae-8e45-a327faa8253e" />
4. Filtre: Professor2 Caridad Castillo
5. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-19-31" src="https://github.com/user-attachments/assets/28fef2c2-b53f-4915-830c-e6fd1023a1c1" />
6. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-19-40" src="https://github.com/user-attachments/assets/10e784c0-3715-4a5a-b87f-fe5dc9afaa97" />
  5. Filtre: Company: Izan medina
  6. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-22-43" src="https://github.com/user-attachments/assets/8f583bbb-b946-4395-a0f7-9233c04708be" />
  7. <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-23-16" src="https://github.com/user-attachments/assets/70b458cc-805a-46ed-ac61-2b0aa681d8cb" />
  
  Respota automatica:
  <img width="1920" height="1080" alt="Captura desde 2026-12-03 12-26-36" src="https://github.com/user-attachments/assets/1e0c5727-e362-4c12-996d-67866e69fbf0" />

  ### 2. Comprovar l'accés i capçaleres
  1. <img width="1920" height="1080" alt="Captura desde 2026-12-04 13-16-31" src="https://github.com/user-attachments/assets/0a7e90b5-c229-4cf9-a3ba-343412cff429" />
  
     2. ### Paràmetres de configuració IMAP i SMTP
| Servei | Servidor | Port | Seguretat / Xifratge |
| :--- | :--- | :--- | :--- |
| **IMAP** (Correu entrant) | `://gmail.com` | `993` | SSL/TLS |
| **SMTP** (Correu sortint) | `://gmail.com` | `465` (o `587`) | SSL/TLS (o STARTTLS) |

3. Comprovació del minssatge del meu company
4. <img width="1486" height="834" alt="Captura desde 2026-12-04 13-28-13" src="https://github.com/user-attachments/assets/ae30d05a-d90e-485e-81b4-5d0df0068590" />
5. <img width="1920" height="1080" alt="Captura desde 2026-12-04 13-26-24" src="https://github.com/user-attachments/assets/909f972b-a0ee-409c-b3e7-b17719a9929e" />
6. comprovaicó i resposta:<img width="1920" height="1080" alt="Captura desde 2026-12-04 13-30-58" src="https://github.com/user-attachments/assets/4d184159-4718-46e0-8394-09509fbc2cd4" />
7. ### Minssatge original
### Explicació de les capçaleres (SPF, DKIM i DMARC)

En la captura del **Missatge original** enviat des de `lfigueroa@elpuig.xeill.net` cap a `medinaizan@elpuig.xeill.net`, s'analitzen els tres protocols d'autenticació que garanteixen la seguretat del correu:

* **SPF (Sender Policy Framework):** Verifica que el servidor utilitzat per enviar el missatge està autoritzat oficialment pel domini `elpuig.xeill.net`, evitant la suplantació d'identitat.
* **DKIM (DomainKeys Identified Mail):** Afegeix una signatura criptogràfica que assegura que el contingut del missatge (*«Soc del Puig, Com estàs??»*) no ha estat alterat durant el trànsit.
* **DMARC:** Defineix la política que ha d'aplicar el servidor receptor si el missatge no supera les validacions d'SPF o DKIM (marcar-lo com a correu brossa o rebutjar-lo)

### Llista de proves
### Llista de proves del correu

| # | Prova realitzada | Acció / Entrada | Resultat esperat | Resultat obtingut | Estat |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 1 | **Accés IMAP** | Revisar *Configuració > Reenviament i correu POP/IMAP* | L'accés IMAP apareix activat per al domini `elpuig.xeill.net` | Actiu per defecte al compte educatiu | OK |
| 2 | **Etiqueta `institut`** | Crear l'etiqueta `institut` i assignar-li el color verd | L'etiqueta es mostra a la barra lateral esquerra en color verd | Etiqueta creada i visible en verd | OK |
| 3 | **Filtre 1 (`puig`)** | Rebre un correu de `lfigueroa@elpuig.xeill.net` amb la paraula `puig` | S'aplica automàticament l'etiqueta verda `institut` | El missatge arriba amb l'etiqueta `institut` | OK |
| 4 | **Filtre 2 (`publicitat`)** | Rebre un correu que contingui la paraula `publicitat` | Omet la safata d'entrada i es mou a `Promocions` | Arxivat fora de *Rebuts* i classificat a `Promocions` | OK |
| 5 | **Filtre 3 (Professor 1)** | Rebre un correu del primer professor configurat al filtre | Es marca automàticament amb l'indicador d'important | Marcat com a important sense intervenció manual | OK |
| 6 | **Filtre 4 (Professor 2)** | Rebre un correu del segon professor configurat al filtre | Es marca automàticament amb l'indicador d'important | Marcat com a important sense intervenció manual | OK |
| 7 | **Filtre 5 (Personalitzat)** | Rebre un correu que compleixi el cinquè criteri configurat | S'aplica l'acció configurada al cinquè filtre | El filtre s'executa correctament | OK |
| 8 | **Enviament entre sessions** | Enviar missatge des de `lfigueroa@elpuig.xeill.net` a `medinaizan@elpuig.xeill.net` | El missatge arriba al compte destí en segons | Lliurat correctament a la safata d'entrada | OK |
| 9 | **Resposta i vacances** | Respondre el missatge des de `medinaizan@elpuig.xeill.net` | Arriba la resposta manual i l'automàtica (`Estic de vacances!`) | El company rep la resposta i el missatge de vacances | OK |
| 10 | **Capçaleres originals** | Obrir *Mostra l'original* al correu rebut | Es visualitza l'ID del missatge, remitent, destinatari i codi | Dades tècniques i protocols SPF/DKIM/DMARC verificats | OK |

3. ### Viatge
4. https://www.google.com/maps/dir/La+Barceloneta,+Ciutat+Vella,+Barcelona/Bas%C3%ADlica+de+la+Sagrada+Fam%C3%ADlia,+Carrer+de+Mallorca,+401,+Eixample,+08013+Barcelona/Gran+Clariana,+Pla%C3%A7a+de+les+Gl%C3%B2ries+Catalanes,+Sant+Mart%C3%AD,+08013+Barcelona/Pla%C3%A7a+de+Catalunya,+Eixample,+08002+Barcelona/Espanya,+Sants-Montju%C3%AFc,+08004+Barcelona/Barri+Gotic,+Ciutat+Vella,+Barcelona/La+Barceloneta,+Ciutat+Vella,+Barcelona/@41.389963,2.1599642,7097m/data=!3m2!1e3!5s0x12a4a2785470bb25:0xee045a3a00264781!4m44!4m43!1m5!1m1!1s0x12a4a30709605c93:0x2600fae14082f052!2m2!1d2.1896957!2d41.3801061!1m5!1m1!1s0x12a4a2dcd83dfb93:0x9bd8aac21bc3c950!2m2!1d2.1743558!2d41.4036299!1m5!1m1!1s0x12a4a30e8caddced:0x3e09b08edaf86df1!2m2!1d2.1858157!2d41.4040612!1m5!1m1!1s0x12a4a2f1602b4819:0x1eecc2af1c60d64b!2m2!1d2.1700471!2d41.3870154!1m5!1m1!1s0x12a4a279143ddfff:0xb71b60eb075c68c3!2m2!1d2.1484676!2d41.3745179!1m5!1m1!1s0x12a4a2f8901e0681:0xb7e57ec538cda7af!2m2!1d2.1773052!2d41.3819247!1m5!1m1!1s0x12a4a30709605c93:0x2600fae14082f052!2m2!1d2.1896957!2d41.3801061!3e0?entry=ttu&g_ep=EgoyMDI2MTIwMS4wIKXMDSoASAFQAw%3D%3D
5. captura de la meva ruta
<img width="1920" height="1080" alt="Captura desde 2026-12-04 13-51-52" src="https://github.com/user-attachments/assets/98f9ae8f-daa5-4540-9fd6-eee5b6d76707" />
El meu pressupost:
https://docs.google.com/spreadsheets/d/19eeFv5lkpV3PMfI79AxhZjVJ338wIm7GCbUuTX8_sC0/edit?usp=sharing
6. ### Creació del calendar:
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-07-36" src="https://github.com/user-attachments/assets/a139385c-b40a-4dfe-a6fd-da6e074e5256" />

7. ### Activitats:
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-07-20" src="https://github.com/user-attachments/assets/d0bae8d1-f2b8-452e-acad-8bd1dc78bb12" />
### Presentació
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-12-19" src="https://github.com/user-attachments/assets/4d19ed05-ad2d-47d3-9f7e-a0f5ec1776d5" />
### Comparteix amb un company: 
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-13-20" src="https://github.com/user-attachments/assets/cb46e6f9-af49-43e6-ab3e-f0ccfc6d98a9" />

### 4. Permisos i proves
### Comprovació full de calcul
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-16-57" src="https://github.com/user-attachments/assets/bdabae82-ed0e-4253-9d82-dd7cf432d9ed" />

### Comprovació amb un comapny
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-18-21" src="https://github.com/user-attachments/assets/f25c59da-ca8b-4a7f-ba2a-f072daff70b1" />

### Verificació meva de dos pass
<img width="1920" height="1080" alt="Captura desde 2026-12-04 14-19-50" src="https://github.com/user-attachments/assets/36efb5fd-2397-4a36-a9e4-7afe9e989424" />
### Llista de proves del calendari i del viatge (mínim 10 files)

| # | Prova realitzada | Acció / Entrada | Resultat esperat | Resultat obtingut | Estat |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 1 | **Creació del calendari** | Crear un calendari nou amb el nom `CALENDARI_LUIS_FIGUEROA` | El calendari apareix a la llista de *Els meus calendaris* | Calendari creat i visible correctament | OK |
| 2 | **Esdeveniments dels 7 dies** | Crear un esdeveniment per a cada dia del viatge amb lloc i activitats | Es mostren els 7 dies consecutius amb la ubicació de Barcelona | Tots els dies planificats amb lloc i descripció | OK |
| 3 | **Esdeveniment repetit** | Configurar un esdeveniment diari (esmorzar) amb data de finalització | Es repeteix cada dia del viatge i s'atura l'últim dia | Repetició configurada amb data de fi correcta | OK |
| 4 | **Convidat i resposta** | Afegir `medinaizan@elpuig.xeill.net` com a convidat a un esdeveniment | El company rep la invitació i l'accepta (*Sí*) | Apareix el tic verd de confirmació del company | OK |
| 5 | **Recordatori / Notificació** | Afegir una notificació de 30 minuts abans a un esdeveniment | El sistema programa l'avís abans de l'hora d'inici | Recordatori desat i visible a l'esdeveniment | OK |
| 6 | **Llista de tasques (Tasks)** | Crear tasques de reserves amb data límit a Google Tasks | Les tasques apareixen amb la data de venciment al calendari | Llista de reserves creada i sincronitzada | OK |
| 7 | **Permisos del calendari** | Compartir el calendari amb `medinaizan@elpuig.xeill.net` | El company pot veure tots els detalls des del seu compte | El company visualitza els esdeveniments i detalls | OK |
| 8 | **Permisos del pressupost** | Compartir el full de càlcul amb el professorat en mode *Lector* | El professorat pot veure el full però no modificar-lo | Permís de només lectura verificat i net | OK |
| 9 | **Ruta a Google Maps** | Dibuixar la ruta de 7 parades per Barcelona tornant a La Barceloneta | Ruta completa d'anada i tornada accessible per enllaç | Mapa creat amb les 7 parades i tornada al punt d'inici | OK |
| 10 | **Verificació en dues passes** | Revisar l'apartat *Seguretat* del compte de Google | La verificació en dos passos apareix com a *Activada* | Seguretat del compte verificada | OK |

### Diferència entre compartir amb «qualsevol que tingui l'enllaç» i amb persones concretes

* **Qualsevol que tingui l'enllaç:** Permet que qualsevol persona a Internet que rebi la URL pugui accedir al document sense necessitat d'iniciar sessió amb un compte de Google. Això facilita la difusió ràpida, però redueix el control i la privacitat de les dades.
* **Persones concretes:** Restringeix l'accés únicament als comptes de correu electrònic autoritzats explícitament, obligant a iniciar sessió i permetent assignar permisos individuals (lector, comentador o editor).

**Opció escollida i motiu:** He triat compartir-ho amb **persones concretes** (el professorat com a *Lector* al full de càlcul i el company amb permís de *veure tots els detalls* al calendari) perquè és l'opció més segura, protegeix la privacitat del projecte i garanteix que ningú aliè pugui modificar o veure la informació sense autorització.
























