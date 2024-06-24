# **Calendario Schedulazione 2024**

|<nobr>NOME JOB</nobr>|<nobr>PATH</nobr>|
|----|---------|
|<nobr>P566_000 - P566_001</nobr>|<nobr>sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh</nobr>|


| NOME JOB | PATH | DATA_SCHEDULAZIONE | START| CONATENATO | SI| NO | START| Nome del job che rilascia |
--- | --- | :--- | --- | --- | --- | --- | --- | ---|
P566_000 - P566_001 | sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh | da calendario PAME | 
NAR_AGGIORNA_ISTAT_ASL
NAR_AGG_CARICHI
NAR_AGGIORNA_CELIACI
NAR_AGGIORNA_MEDICI
NAR_Aggiorna_MOV37
NAR_AGGIORNA_VR_DWH
NAR_AMBITI_CARENTI
NAR_BAC_DIFF
NAR_BONIFICA_DENORM_ASS_GIORNA
NAR_BONIFICA_DENORM_MED_GIORNA
NAR_BONIFICA_DENORM_INVIO_MAIL
NAR_CRIC
NAR_DEBUG_ESITI
NAR_ELENCHI_ASL_MENSILE IMPORTANTE
NAR_ESTRAE_VARIAZIONI_ANAGRAFICHE
NAR_VARIAZIONI-ANAGRAFICHE
NAR_HR_FINEMESE
NAR_INFO_COMUNIC_NAR
NAR_LANCIA_SNAP_STAD_STAE_STAS
NAR_LOCALITA_MEF
NAR_MEF_ASLBDA
NAR_FNC_MEDICI_DWH
NAR_P564_0903
NAR_PARAMETRI_MEF_NARB
NAR_POPOLA
NAR_POPOLA_ASS_X_SIRE
NAR_POPOLA_TABELLA_CONSENSO
NAR_PREPARA_BKFM
NAR_Refresh_FAST_FLUSAMPR
P566_REFRESH_ASS.TI_DENORM_SEM
NAR_REPORT_SEMESTRALE
NAR_RIELABORA_BACHECA_MEDICI
NAR_RMED
NAR_SANTER_TRANSFER_1
NAR_SCP_TO_DDC
NAR_STAT_MED_FORM_ASSOCI
NAR_FNC_SCRIVI_VPM_PIC  
PARCHEGGI   JOB_P5640901
"Script sh si trovano in (alias : jnarsh):
/NAR/staging/JOB_NAR/SH
Tutti gli sql lanciati dagli script .sh sono in (alias : jnarsql):
/NAR/staging/JOB_NAR/Sql
i log sono in (alias : load):
/NAR/staging/LOAD"









|<nobr>NOME JOB</nobr>|<nobr>PATH</nobr>|<nobr>DATA SCHEDULAZIONE</nobr>|<nobr>START</nobr>|
|----|---------|----------------------|---------|
|<nobr>P566_000 - P566_001</nobr>|<nobr>sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh</nobr>|<nobr>da calendario PAME</nobr>|







|<nobr>NOME JOB</nobr>|<nobr>PATH</nobr>|<nobr>DATA SCHEDULAZIONE</nobr>|<nobr>START</nobr>|
|--------------|-----------------------------|--------|--------|
|<nobr>P566_000 - P566_001</nobr>|<nobr>sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh</nobr>|<nobr>da calendario PAME</nobr>|




|<nobr>NOME JOB</nobr>|<nobr>PATH</nobr>|<nobr>DATA SCHEDULAZIONE</nobr>|<nobr>START</nobr>|<nobr>CONCATENATO</nobr>|</nobr>|<nobr>SI</nobr>|</nobr>|<nobr>NO</nobr>|<nobr>NOME DEL JOB CHE RILASCIA</nobr>|
|----|---------|---------|---------|---------|---------|
|<nobr>P566_000 - P566_001</nobr>|<nobr>sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh</nobr>|<nobr>da calendario PAME</nobr>|<nobr></nobr>|










<nobr>CONCATENA</nobr>|
|<nobr>NAR_AGGIORNA_ISTAT_ASL</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcdcod.pro aggiorna_istat_asl</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>18:30</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_AGG_CARICHI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/agg_carichi.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>22:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_AGGIORNA_CELIACI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro aggiorna_celiaci</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>18:30</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_AGGIORNA_MEDICI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro aggiorna_medici_gdc</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>20:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_Aggiorna_MOV37</nobr>|<nobr>sh /NAR/staging/JOB_NAR/SH/aggiorna_37.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>03:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_AGGIORNA_VR_DWH</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_aggiorna_vr_dwh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>23:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_AMBITI_CARENTI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/Ambiti_Carenti.sh</nobr>|<nobr>Semestrale</nobr>|<nobr>19:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_BAC_DIFF</nobr>|<nobr>sh /NAR/staging/JOB_NAR/SH/differenze_aslbda.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>01:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_BONIFICA_DENORM_ASS_GIORNA</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro bonifica_denorm_ass_giorna</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>18:30</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_BONIFICA_DENORM_MED_GIORNA</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro bonifica_denorm_med_giorna</nobr>|<nobr></nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_BONIFICA_DENORM_INVIO_MAIL</nobr>|<nobr><sh /NAR/staging/MEF/script/CHECK_MED_ASS_DISA/check_MED_ASS_DISA.sh</nobr>|<nobr></nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_CRIC</nobr>|<nobr>/NAR/staging/MEF/REGIME/SETUP/JOB/lancio_jcric.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>05:00</nobr>|<nobr>CONCATENA</nobr>|
|<no</nobr>|<nobr>>NAR_DEBUG_ESITI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcconf.pro delete_debug_esiti</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>23:59</nobr>|<nobr>CONCATENA</nobr>|
|<no</nobr>|<nobr>>NAR_ELENCHI_ASL_MENSILE IMPORTANTE</nobr>|<nobr>sh /NAR/staging/JOB_NAR/SH/jelas_prod.sh</nobr>|<nobr>1 Giorno del mese</nobr>|<nobr>00:10</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_ESTRAE_</nobr>|<nobr>VARIAZIONI_ANAGRAFICHE</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro variazioni_anagrafiche</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>19:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_VARIAZIONI-ANAGRAFICH</nobr>|<nobr>sh /NAR/staging/JOB_NAR/SH/AOS/comunicaVariazioniAnagrafiche_R.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_HR_FINEMESE</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/Ass.ti_FIME.sh (hr_conta_assistiti_fine_mese.sql)</nobr>|<nobr>ogni 15 del mese</nobr>|<nobr>23:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_INFO_COMUNIC_NAR</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcconf.pro agg_info_comunicazione</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>04:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_LANCIA_SNAP_STAD_STAE_STAS</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/Snap_Stad.sh</nobr>|<nobr>1 Domenica del mese</nobr>|<nobr>14:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_LOCALITA_MEF</nobr>|<nobr>sh /NAR/staging/MEF/REGIME/SETUP/JOB/jpopnasc.sh</nobr>|<nobr>dal lunedì al sabato</nobr>|<nobr>00:01</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_MEF_ASLBDA</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro cancella_res_mef_aslbda</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>23:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_FNC_MEDICI_DWH</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro FNC_MEDICI_DWH</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>18:30</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_P564_0903</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro nar_controlla_ass</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>19:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_PARAMETRI_MEF_NARB</nobr>|<nobr>sh /NAR/staging/MEF_B/REGIME/SETUP/JOB/jagg_path_narb.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>06:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_POPOLA</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro popola_sosiacdi</nobr>|<nobr>dal lunedì al sabato</nobr>|<nobr></nobr>|<nobr>22:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_POPOLA_ASS_X_SIRE</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_popola_ass_x_sire</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>23:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_POPOLA_TABELLA_CONSENSO</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_popola_fse</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>05:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_PREPARA_BKFM</nobr>|<nobr>sh /export/home/narprod/NAR/PRODUZIONE/NAR_prepara_bkfm.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr></nobr>|<nobr>23:50</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_Refresh_FAST_FLUSAMPR</nobr>|<nobr>/export/home/ora10/schedulati/ksh/Refresh_FAST_FLUSAMPR.ksh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>04:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>P</nobr>|<nobr>566_REFRESH_ASS.TI_DENORM_SEM</nobr>|<nobr>/NAR/staging/SCRIPT/ScriptProd/refresh_assistibili_denorm_sem.sh</nobr>|<nobr>Ogni sei mesi 30/06 - 01/01</nobr>|<nobr>23:55</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_REPORT_SEME</nobr>|<nobr>STRALE</nobr>|<nobr>sh /NAR/staging/JOB_NAR/SH/jreport_semestrali.sh</nobr>|<nobr>Ogni sei mesi 02/07 - 03/01</nobr>|<nobr>21:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_RIELABORA_BACHECA_MEDICI<</nobr>|<nobr>/nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro rielabora_bacheca</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>03:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_RMED</nobr>|<nobr>sh /NAR/staging/MEF/R</nobr>|<nobr>EGIME/SETUP/JOB/lancio_jrmed.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>19:30</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_SANTER_TRANSFER_1</nobr>|<nobr>/BeaDomains/NAR/AMS/se</nobr>|<nobr>ndChange.sh</nobr>|<nobr>Gira ogni 60 minuti</nobr>|<nobr></nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_SCP_TO_DDC</nobr>|<nobr>/oradata/DCOP/script/scp_to_DDC.sh</nobr>|<</nobr>|<nobr>nobr>TUTTI I GIORNI</nobr>|<nobr>02:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_STAT_MED_FORM_ASSOCI</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/Stat_Med_Form_Ass</nobr>|<nobr>oc.sh</nobr>|<nobr>TUTTI I GIORNI</nobr>|<nobr>23:00</nobr>|<nobr>CONCATENA</nobr>|
|<nobr>NAR_FNC_SCRIVI_VPM_PIC</nobr>|<nobr>sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_scrivi_vpm_pi</nobr>|<nobr>c</nobr>|<nobr>il 5 di ogni mese</nobr>|<nobr>02:30</nobr>|<nobr>CONCATENA</nobr>|
  
 

|`          NOME JOB           `|`          PATH          `|`          DATA SCHEDULAZIONE          `|`          START          `|`          CONCATENATO          `|
|----|---------|---------|---------|---------|
|`          Value1           `|`          Value2           `|`          Value2           `|`          Value2           `|`          Value2           `|

 
 