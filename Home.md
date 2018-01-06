#!/bin/ksh
######### 
#
#########

export IFS=","
#Edited by Lakshmi to add following 2 entries 
export ALL_1H_DIMS="BOOKMARKS.TOT.UU,CONTACTS.TOT.UU,KVS.TOT.UU,BTMM.TOT.UU,MMCS.UBS.TOT.UU,ICHAT.HDP.TOT.UU,MOBILEBKP.TOT.UU,MBS.BACKUP.TOT.UU,STREAMS.TOT.UU,CALDAV.TOT.UU,UBQ.CLS.SIZE.TOT.UU,FMIP.ICLOUD.DEST.IDEVICE.UU,FMIP.ICLOUD.DEST.MAC.UU,FMIP.ICLOUD.REGISTER.UU,FMIP.FIND.FRIEND.UU,SS.WIDGET.TOT.UU,ACCT.ALL.APP.UU"
export APP_NAME="Bookmarks.Contacts.KeyValueService.BtmmRelayServer.MMCS.AOLAuth.MobileBackUp.MobileBackUpMBS.Streams.CalDAV.Ubiquity.FMiPService_0.FMiPService_00.FMiPService_5.FMiPService_2.SharedStreams.ALL_APP"

#export ALL_1H_DIMS="ACCT.ALL.APP.UU"
#export APP_NAME="ALL_APP."

export ORACLE_HOME=/oradata/orasys/11.1.0.6
export PATH=$ORACLE_HOME/bin:$PATH:/oradata/orasys/11.1.0.6/bin
export TNS_ADMIN=/home/worun/reports/common/conf/
export DB_USER_NAME=ireporter_etl_user
export TNS_NAME=irpt_prod
export TS_ENABLED=Y

#export DB_PASSWORD=nc_ir3p0rt3r_3tl_us3r
export Day1="1D"
export Day30="30D"
export Day7="7D"
export SL="SL"
export Hourly="hourly/INTERIM_PRSID"

export URI="hdfs://st11p00me-irpttesthdpma001:50001"

#export REPORT_HOME=
export MAIN_DIR_1H=daily/1HUU
export HADOOP_HOME="home/hadoop"

export JOB_FAILURE_MAILING_LIST="isdev-mars-etl-alerts@group.apple.com,4085894459@MyAirMail.com,4087079279@mycingular.net,4083189252@vtext.com,7381027016@nma.vodafone.in,7381027017@nma.vodafone.in"
#export JOB_FAILURE_MAILING_LIST="cinto@apple.com,tshrishrimal@apple.com"
export LOADER_SUCCESS_INTIMATION_LIST="harsha_rai@apple.com,samrat@apple.com,sroy@apple.com"

export RPT_SEND_TO_WARNING="sroy@apple.com,samrat@apple.com,hrai@apple.com"
#export RPT_SEND_TO="lponnapalli@apple.com,jagaran@apple.com,ptholia@apple.com,alen_paul@apple.com,abhipsa_giri@apple.com"
export RPT_SEND_TO="isdev-mars-etl-alerts@group.apple.com,4085894459@MyAirMail.com,4087079279@mycingular.net,4083189252@vtext.com,7381027016@nma.vodafone.in,7381027017@nma.vodafone.in"
#export RPT_SEND_TO="cinto@apple.com,tshrishrimal@apple.com"
export REPLY_TO="hrai@apple.com,samrat@apple.com,sroy@apple.com"
#export HADOOP_DF_TO="ptholia@apple.com,alen_paul@apple.com,abhipsa_giri@apple.com"
export HADOOP_DF_TO="harsha_rai@apple.com"
export RPT_SEND_FROM="Hadoop_DimFact_Status@st11p00me-irptproc001.com"

