# Còpies de seguretat de Windows 11 amb Duplicati

## Objectiu i esquema 3-2-1

En aquesta prova de concepte es protegeix el perfil d'un usuari de Windows 11 amb dues destinacions:

1. Una còpia al segon disc virtual de l'equip, cada hora.
2. Una còpia a Google Drive cada dia a les 18:00.

La còpia original i les dues còpies generen tres còpies de les dades. S'utilitzen dos tipus de suport (disc local i cloud) i la còpia de Drive és fora de l'equip. El segon disc continua dins de la mateixa màquina: no protegeix contra la pèrdua o el robatori de tot l'equip, per això la còpia externa és important.

## 1. Crear la màquina virtual i el disc de còpies

1. Creeu una màquina virtual nova amb Windows 11 i instal·leu el sistema al primer disc virtual.
2. A la configuració de la màquina, afegiu un segon disc virtual SATA d'aproximadament **10 GB**. La captura mostra els dos discos connectats al controlador SATA.

   ![Configuració dels discos virtuals](<img/Captura de pantalla 2026-12-10 153638.png>)

3. Inicieu Windows. Obriu **Administració de discs** (`diskmgmt.msc`) i, si el disc és nou, inicialitzeu-lo (GPT és adequat per a aquesta màquina).
4. Creeu-hi un volum simple que ocupi l'espai disponible, formateu-lo en **NTFS** i assigneu-li una lletra, per exemple `E:`. Poseu-li una etiqueta identificable, com ara `Còpies`.

   ![Disc secundari de 10 GB inicialitzat a E:](<img/Captura de pantalla 2026-12-10 155155.png>)

> Comproveu la lletra assignada al vostre equip: pot ser diferent d'`E:`. Utilitzeu la lletra real en tots els passos posteriors.

## 2. Instal·lar i obrir Duplicati

1. Descarregueu l'instal·lador de Duplicati per a Windows des del [web oficial de descàrregues de Duplicati](https://duplicati.com/download).
2. Executeu l'instal·lador i completeu l'assistent amb les opcions predeterminades. Si Windows demana permís, autoritzeu la instal·lació.
3. Obriu Duplicati des del menú **Inici**. La interfície de gestió s'obre al navegador; habitualment és `http://127.0.0.1:8200`.
4. Si apareix la pantalla per enllaçar el client amb una consola, és una opció de registre/gestió remota i no és necessària per a aquesta pràctica. Torneu a la interfície local de Duplicati i continueu des de **Còpies de seguretat > Crear**.

   ![Pantalla d'enllaç del client a una consola](<img/Captura de pantalla 2026-12-10 155906.png>)

> Manteniu Duplicati en execució i l'equip encès a les hores programades. Si la màquina està apagada o suspesa, la tasca no es podrà executar a l'hora prevista; activeu l'execució quan sigui possible i reviseu el resultat.

## 3. Crear la còpia local horària

1. A Duplicati, seleccioneu **Còpies de seguretat > Crear** i creeu una tasca anomenada, per exemple, `Còpia local - perfil`.
2. A **Dades d'origen**, navegueu fins al perfil de l'usuari, habitualment `C:\Users\<nom_usuari>`. Incloeu com a mínim **Documents** i les altres carpetes del perfil que vulgueu protegir. No seleccioneu tot `C:\` si només es demana el perfil.
3. Reviseu els filtres abans de continuar: no afegiu una exclusió global com `C:\*`, ja que podria deixar la còpia sense els fitxers que voleu protegir. Si apliqueu exclusions de temporals, comproveu a la previsualització que Documents i la resta de dades requerides continuen inclosos.

   ![Selecció de les dades d'origen i revisió dels filtres](<img/Captura de pantalla 2026-12-10 160544.png>)

4. A **Destinació**, trieu **Sistema de fitxers** i indiqueu una carpeta del disc secundari, per exemple `E:\Duplicati\CopiaLocal`. Creeu-la si cal. No deseu la còpia dins de `C:\Users\<nom_usuari>`, perquè quedaria inclosa en el mateix origen.

   ![Tria de destinació al sistema de fitxers local](<img/Captura de pantalla 2026-12-10 160706.png>)

5. A **Calendari**, activeu l'execució automàtica i configureu la repetició **cada hora**, tots els dies. Definiu la primera execució en una hora convenient; l'exemple de la captura comença a les 18:00 i repeteix cada hora.

   ![Calendari horari de la còpia local](<img/Captura de pantalla 2026-12-10 160944.png>)

6. A **Opcions**, configureu la retenció. La captura mostra **Mantenir totes les còpies de seguretat** i volums de 50 MB. Aquesta retenció pot omplir ràpidament un disc de només 10 GB; és preferible seleccionar la retenció intel·ligent o limitar les versions antigues i vigilar l'espai lliure. Acabeu amb **Envia/Desa**.

   ![Opcions de retenció i mida dels volums](<img/Captura de pantalla 2026-12-10 162339.png>)

7. A la pàgina principal, inicieu la tasca manualment amb **Comença** per crear la primera versió sense esperar una hora.

   ![Tasca local creada a Duplicati](<img/Captura de pantalla 2026-12-10 162351.png>)

## 4. Crear la còpia diària a Google Drive

1. Creeu una segona tasca, per exemple `Còpia Google Drive - perfil`. Torneu a seleccionar el perfil d'usuari com a origen i reviseu que Documents quedi inclòs.
2. A la pantalla general, seleccioneu el mode **Còpia de seguretat** (no sincronització) i activeu el xifratge integrat **AES-256**. Definiu una contrasenya robusta i deseu-la en un lloc segur fora de la màquina: Duplicati la necessitarà per restaurar les dades i no es pot recuperar si es perd.

   ![Configuració general i xifratge AES-256](<img/Captura de pantalla 2026-12-15 151034.png>)

3. A **Destinació**, premeu **Canvia** i seleccioneu **Google Drive**.
4. Connecteu un compte de Google que **no sigui el compte de l'escola**. Autoritzeu Duplicati quan Google ho demani, escolliu o creeu una carpeta de destinació i premeu **Prova ara** per validar la connexió. Deseu la cadena de connexió només dins de la configuració protegida de Duplicati; no la publiqueu ni la copieu a la documentació.

   ![Google Drive com a destinació i autorització](<img/Captura de pantalla 2026-12-15 161944.png>)

5. A **Calendari**, activeu l'execució automàtica, escolliu repetició diària i establiu **18:00**. Comproveu també la zona horària de Windows.

   ![Exemple de calendari de Drive: cal establir-lo a les 18:00](<img/Captura de pantalla 2026-12-15 162043.png>)

   > La captura del calendari de Drive mostra les **13:00**, no les 18:00. Canvieu aquest valor a **18:00** abans de desar la tasca; la captura és una referència de la pantalla de calendari, no una confirmació de l'horari final requerit.

6. A **Opcions**, podeu mantenir la retenció intel·ligent, que conserva versions recents i elimina versions antigues segons la política de Duplicati. La captura també mostra l'exclusió dels fitxers marcats com a temporals i una mida màxima de volum de 50 MB. Verifiqueu que les exclusions no afectin les dades importants i deseu la tasca.

   ![Retenció intel·ligent i opcions avançades](<img/Captura de pantalla 2026-12-15 162119.png>)

7. Executeu la primera còpia manualment amb **Comença**. Això permet comprovar ara la connexió i les credencials, sense esperar fins a les 18:00.


