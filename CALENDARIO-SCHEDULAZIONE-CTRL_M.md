
***
# **Calendario Schedulazione 2024**

| NOME JOB | PATH | DATA_SCHEDULAZIONE | START | SI| NO | Nome del job che rilascia | NOTE | TEST PROD CLOUD |
--- | ---------------------------------------------- | --- | --- | --- | --- | --- | --- | ------------------ |
P566_000 - P566_001 | sh NAR/staging/SCRIPT/ScriptProd/HR_SCARICO_DATI_NAR.sh | da calendario PAME | | | | 
NAR_AGGIORNA_ISTAT_ASL | sh /NAR/staging/SCRIPT/ScriptProd/sqldcdcod.pro aggiorna_istat_asl | TUTTI I GIORNI | 18:30 | | X | | 
NAR_AGG_CARICHI | sh /NAR/staging/SCRIPT/ScriptProd/agg_carichi.sh | TUTTI I GIORNI | 22:00 | | X | spostato alle 3.00 del mattino in data 10/01/2022 |
NAR_AGGIORNA_CELIACI | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro aggiorna_celiaci | TUTTI I GIORNI | 18:30 | | X | RRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRR | |
NAR_AGGIORNA_MEDICI | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro aggiorna_medici_gdc | TUTTI I GIORNI | 20;00 | | X | |
NAR_Aggiorna_MOV37 | sh /NAR/staging/JOB_NAR/SH/aggiorna_37.sh | TUTTI I GIORNI | 03:00 | | X | |
NAR_AGGIORNA_VR_DWH | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_aggiorna_vr_dwh | TUTTI I GIORNI | 23:00 | | X | | 
NAR_AMBITI_CARENTI | sh /NAR/staging/SCRIPT/ScriptProd/Ambiti_Carenti.sh | Semestrale | 19:00 | | X | | 
~~NAR_BAC_DIFF~~ | ~~sh /NAR/staging/JOB_NAR/SH/differenze_aslbda.sh~~ | ~~TUTTI I GIORNI~~ | ~~01:00~~ | | ~~X~~ | **DISMESSO** |
NAR_BONIFICA_DENORM_ASS_GIORNA | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro bonifica_denorm_ass_giorna | TUTTI I GIORNI | 18:30 | X | | Rilascia quello sotto indicato | 
NAR_BONIFICA_DENORM_MED_GIORNA | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro bonifica_denorm_med_giorna | TUTTI I GIORNI | | X | | Rilascia quello sotto indicato |
NAR_BONIFICA_DENORM_INVIO_MAIL | sh /NAR/staging/MEF/script/CHECK_MED_ASS_DISA/check_MED_ASS_DISA.sh | TUTTI I GIORNI | | X| | Fine catena jobs |
NAR_CRIC | /NAR/staging/MEF/REGIME/SETUP/JOB/lancio_jcric.sh | TUTTI I GIORNI | 05:00 | | X | | |
NAR_DEBUG_ESITI | sh /NAR/staging/SCRIPT/ScriptProd/sqldcconf.pro delete_debug_esiti | TUTTI I GIORNI | 23:59 | | X | | 
NAR_ELENCHI_ASL_MENSILE IMPORTANTE | sh /NAR/staging/JOB_NAR/SH/jelas_prod.sh | 1° giorno del mese | 00:10 | | X| | 
NAR_ESTRAE_VARIAZIONI_ANAGRAFICHE | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro variazioni_anagrafiche | TUTTI I GIORNI | 19:00 | X| | Rilascia quello sotto indicato | 
NAR_VARIAZIONI-ANAGRAFICHE | sh /NAR/staging/JOB_NAR/SH/AOS/comunicaVariazioniAnagrafiche_R.sh | TUTTI I GIORNI | | X | | Fine catena jobs | 
NAR_HR_FINEMESE | sh /NAR/staging/SCRIPT/ScriptProd/Ass.ti_FIME.sh (hr_conta_assistiti_fine_mese.sql) | ogni giorno 15 del mese | 23:00 | | X | modificata da fine mese al giorno 15 del mese in data 09/03/2018 (nel pkg contenuto lancio funzione  FNC_POPOLA_CRONICI) |  
NAR_INFO_COMUNIC_NAR | sh /NAR/staging/SCRIPT/ScriptProd/sqldcconf.pro agg_info_comunicazione | TUTTI I GIORNI | 04:00 | | X | |  /export/home/dccron/schedulati/ksh/Agg_Info_Comunicazione.ksh |
NAR_LANCIA_SNAP_STAD_STAE_STAS | sh /NAR/staging/SCRIPT/ScriptProd/Snap_Stad.sh | 1 Domenica del mese | 14:00 | | X | | | 
NAR_LOCALITA_MEF | sh /NAR/staging/MEF/REGIME/SETUP/JOB/jpopnasc.sh | dal lunedì al sabato | 00:01 | | X | | | 
NAR_MEF_ASLBDA | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro cancella_res_mef_aslbda | TUTTI I GIORNI | 23:00 | | X | | |  
NAR_FNC_MEDICI_DWH | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro FNC_MEDICI_DWH | TUTTI I GIORNI | 18:30 | | | | |  
NAR_P564_0903 | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro nar_controlla_ass | TUTTI I GIORNI | 19:00 | | X | Tolto da fase dei parcheggi e |    
NAR_PARAMETRI_MEF_NARB | sh /NAR/staging/MEF_B/REGIME/SETUP/JOB/jagg_path_narb.sh | TUTTI I GIORNI | 06:00 | | X | Tolto da fase dei parcheggi e |
NAR_POPOLA | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro popola_sosiacdi | dal lunedì al sabato | 22:00 | | X | |
NAR_POPOLA_ASS_X_SIRE | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_popola_ass_x_sire | TUTTI I GIORNI | 23:00 | | X | |
NAR_POPOLA_TABELLA_CONSENSO | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_popola_fse | TUTTI I GIORNI | 05:00 | | X | | 
NAR_PREPARA_BKFM | sh /export/home/narprod/NAR/PRODUZIONE/NAR_prepara_bkfm.sh | TUTTI I GIORNI | 23:50 | | X | | 
NAR_Refresh_FAST_FLUSAMPR | /export/home/ora10/schedulati/ksh/Refresh_FAST_FLUSAMPR.ksh | TUTTI I GIORNI | 04:00 | | X | | 
P566_REFRESH_ASS.TI_DENORM_SEM | /NAR/staging/SCRIPT/ScriptProd/refresh_assistibili_denorm_sem.sh | Ogni sei mesi 30/06 - 01/01 | 23:55 | | X | |
NAR_REPORT_SEMESTRALE | sh /NAR/staging/JOB_NAR/SH/jreport_semestrali.sh | Ogni sei mesi 02/07 - 03/01 | 21:00 | |
NAR_RIELABORA_BACHECA_MEDICI | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro rielabora_bacheca | TUTTI I GIORNI | 03:00 | | X |
NAR_RMED | sh /NAR/staging/MEF/REGIME/SETUP/JOB/lancio_jrmed.sh | TUTTI I GIORNI | 19:30 | | X |
NAR_SANTER_TRANSFER_1 | /BeaDomains/NAR/AMS/sendChange.sh | Gira ogni 60 minuti | |
NAR_SCP_TO_DDC | /oradata/DCOP/script/scp_to_DDC.sh | TUTTI I GIORNI | 02:00 | | X |
NAR_STAT_MED_FORM_ASSOCI | sh /NAR/staging/SCRIPT/ScriptProd/Stat_Med_Form_Ass | TUTTI I GIORNI | 23:00 | | X | 
NAR_FNC_SCRIVI_VPM_PIC | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro fnc_scrivi_vpm_pi | 5 di ogni mese | 02:30 | 
**PARCHEGGI   JOB_P5640901** | sh /NAR/staging/SCRIPT/ScriptProd/P5640901.sh | 2° domenica del mese | 16:00 | X | |
 | | /NAR/staging/JOB_NAR/SH/parcheggi_iscritti_termine.sh |
"Script sh si trovano in (alias : jnarsh): | /NAR/staging/JOB_NAR/SH/parcheggi_scadenza_pediatria.sh |
/NAR/staging/JOB_NAR/SH | /NAR/staging/JOB_NAR/SH/parcheggi_extra.sh |
Tutti gli sql lanciati dagli script .sh sono in (alias : jnarsql): | /NAR/staging/JOB_NAR/SH/previsioni_extra.sh |
/NAR/staging/JOB_NAR/Sql | /NAR/staging/JOB_NAR/SH/extracom_no_latenza.sh |
i log sono in (alias : load): | /NAR/staging/JOB_NAR/SH/extracom_in_scadenza.sh |
/NAR/staging/LOAD" | 
| |
~~1 FASE  PARCHEGGI   JOB_P5640902  IMPORTANTE~~ | ~~sh /NAR/staging/SCRIPT/ScriptProd/P5640902.sh~~ | ~~2 domenica del mese~~ | | | | NON ESEGUITO | 
2 FASE PARCHEGGI JOB P5642501 IMPORTANTE | sh /NAR/staging/SCRIPT/ScriptProd/P5642501.sh | tutte le domeniche | 10;00 | X | |
PRE STAMPE  JOB P564_1101 | sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro lancia_pres	| il 5 del mese	| 16.00 | X | | Rilascia quello sotto indicato  (schedulazione al 5 di ogni mese SENZA CALENDARIO) | Stampe previsioni scadenza IT iscritti a termine e  Pediatri (schedulazione al 5 di ogni mese SENZA CALENDARIO) | 

| ******************* NOME JOB ***************************************** | *************************** PATH ********************* |  ********** DATA SCHEDULAZIONE ******************************* | ************** START ****************** | | SI | NO | ***************************************************************************************** NOME DEL JOB CHE RILASCIA **************** | **************************************************************************************** | *****************TEST PROD CLOUD ***************** |
  
		X		
NAR_Questura_VRAE	sh /NAR/staging/JOB_NAR/SH/lancio_jvrae.sh	31/03-30/06-30/09-31/12	01:00		X		Rilascia quello sotto indicato
NAR_Questura_VRAE2	sh /NAR/staging/JOB_NAR/SH/lancio_jvrae2.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_Questura_VRAE12	sh /NAR/staging/JOB_NAR/SH/lancio_jvrae12.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_PARCHEGGI_EXTRA	sh /NAR/staging/JOB_NAR/SH/parcheggi_extra.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_QUESTURA_IRAE	sh /NAR/staging/JOB_NAR/SH/jirae.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_QUESTURA_IRAE2	sh /NAR/staging/JOB_NAR/SH/jirae2.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_QUESTURA_IRAE12	sh /NAR/staging/JOB_NAR/SH/jirae12.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_PREVISIONI_EXTRACOM	sh /NAR/staging/JOB_NAR/SH/previsioni_extra.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_ELABORA_ASSISTITI_EXTRACOM_NO_LATENZA	/NAR/staging/JOB_NAR/SH/extracom_no_latenza.sh	31/03-30/06-30/09-31/12			X		Rilascia quello sotto indicato
NAR_ELENCO_ASSISTITI_EXTRACOM_IN_SCADENZA	/NAR/staging/JOB_NAR/SH/extracom_in_scadenza.sh	31/03-30/06-30/09-31/12					Fine catena jobs
							
NAR_ASS_CAMBIO_MED_CREG	sh /NAR/staging/SCRIPT/ScriptProd/sqldcanag.pro pkg_assistiti_cambio_med_creg	tutti i giorni	6.30				Dismesso per inutilizzo il 30/09/2022


 
