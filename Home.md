
#!/bin/ksh
###############################################################################
# Name			:	automate_DF_1H.ksh
#
# Description	:	generic script to Grab TOT.UU from Cluster and Load to DB
#
# Date				Person			Details
#-----------------  -----------  ----------------------------------------------
# 03/19/2012        Prakash 	 Created 
################################################################################
echo "Start of the script execution."

libfile=/Users/worun/reports/common/bin/is_util_lib.ksh
rptenv=/home/worun/reports/common/bin/rpt_env.ksh
envfile=/home/hadoop/reports/jobs/AdHoc/bin/automate_DF_1H.env
#logfile=/home/hadoop/reports/jobs/AdHoc/bin/automate_DF_1H.log
htmlfile="/home/hadoop/reports/jobs/AdHoc/bin/zero_1D_htm.txt"
emailfile="/home/hadoop/reports/jobs/AdHoc/bin/zero_1D_email.txt"
EMAIL_REPORT=/tmp/email.report.txt

DEVIATION_REPORT=/tmp/deviation.report.txt
Current_DEVIATION_REPORT=/tmp/1current.deviation.report.txt
DEVIATION_REPORT_ERROR=/tmp/deviation.error.report.txt
mail_file=/tmp/mail_file.txt
df_deviation_flag=false
# predefined tolerance for % deviation in UU numbers
DEVIATION_LIMIT=60

if [ -f "$libfile" ]
then
  . "$rptenv"
  . "$libfile"
fi

if [ -f "$envfile" ]
	then
		echo " Script ENV File Present " 
		. "$envfile"
	else
		echo "$(date): ERROR - Environmental script '$envfile' does not exist" 
		exit 1 
fi

if [ -f "$EMAIL_REPORT" ]
then
        cp ${EMAIL_REPORT} ${DEVIATION_REPORT}
        echo -n > ${EMAIL_REPORT}
fi

# Send failure mail for beyond threshold value
function f_send_alert_failure {
echo "mail_file$mail_file"$mail_file
cat > "$mail_file" << EOF2
MIME-version: 1.0
X-Mailer: Report Generator
Subject:  iCloud Widget Alert: DF  DEVIATION! : Hostname = `hostname` :  $reporting_date 
From: $Failure_RPT_SEND_FROM
To: $Failure_INTIMATION_LIST
There  is a deviation of more than $DEVIATION_LIMIT % from the previous value.
Those dim Code(s) are: 
`cat ${DEVIATION_REPORT_ERROR}`
EOF2
	/usr/sbin/sendmail -t -oi < "$mail_file"
	if [ $? != 0 ]
        	then
                	exit_if_error F "Unable to send intimation mail (sendmail failed)"
	fi
	if [ -s "$DEVIATION_REPORT_ERROR" ]
        	then
                	#cp ${EMAIL_REPORT} ${Current_DEVIATION_REPORT}
                	cp  ${DEVIATION_REPORT} ${EMAIL_REPORT}
	fi
	# clear the content of the old email content/ report file
	echo -n > ${DEVIATION_REPORT_ERROR}
}

# Calculating deviation
function deviation {
        cp ${EMAIL_REPORT} ${Current_DEVIATION_REPORT} # keeping the current data for HTML mail 
        dimfact_value_old=`cat ${DEVIATION_REPORT} | grep "$dim_codes" |awk -F'|' '{print $4}'`
        dimfact_value_new=$dim_fact_value
        percentage_limit=$DEVIATION_LIMIT
        if [ -s  ${DEVIATION_REPORT} ]
        then
                dimfact_value_old=`cat ${DEVIATION_REPORT} | grep "$dim_codes" |awk -F'|' '{print $4}'`
                dimfact_value_new=$dim_fact_value
                echo "dimfact_value_old::::::$dimfact_value_old:::::::::dimfact_value_new::::::$dimfact_value_new"
                let idiff=${dimfact_value_new}-${dimfact_value_old}
                (( d = abs(idiff) ))
                percentage_fact_deviation=`echo "scale=2 ; ($d/$dimfact_value_old*100)" | bc`
                echo "diff = $d"
                percentage_fact_deviation=$(echo $percentage_fact_deviation | awk '{printf "%.0f",$1}')
                echo "percentage_fact_deviation:::::$percentage_fact_deviation"
                if [ $percentage_fact_deviation -ge $DEVIATION_LIMIT ]
                then
                        echo  "Error : $dim_codes ::: $dim_fact_value ::: deviation $percentage_fact_deviation" | tee -a ${DEVIATION_REPORT_ERROR}
                        df_deviation_flag=true
                fi
        fi
}

if [ -f "$htmlfile" ] 
   then
      rm "$htmlfile"
fi

if [ -f "$emailfile" ]
   then
      rm "$emailfile"
fi

dir_separator="/"
dim_fact_value=0

#Calculating the start time.

#formatted_today=`perl -e '@d=localtime time(); printf "%4d%02d%02d\n", $d[5]+1900,$d[4]+1,$d[3]-1'`
#formatted_date=`perl -e '@d=localtime time(); printf "%4d-%02d-%02d\n", $d[5]+1900,$d[4]+1,$d[3]-1'`

formatted_today=$(date +%Y-%m-%d)
today=$(date +%Y%m%d)
echo "Fomatted Today = $formatted_today" 
print $formatted_today

formatted_hour_min=`perl -e '@d=localtime time(); printf "%02d:%02d\n", $d[2],$d[1]'`
hours=`perl -e '@d=localtime time(); printf "%02d\n", $d[2]'`
echo "Fomatted Hour:Min = $formatted_hour_min" 
print "Only Hours=$hours and Formated Hour:Min = $formatted_hour_min"

#echo "Date from other scripts - Calculating the dates"
formatted_day=$(date +%Y%m%d --date="1 day ago")
formatted_date=$(date +%d-%m-%Y --date="1 day ago")

echo "Fomatted Yesterday YYYYMMDD = $formatted_day"
echo "Fomatted YesterDate DD-MM-YYYY = $formatted_date" 

#formatted_hour=$(date -d'1 hour ago' '+%H')
formatted_hour=$(date '+%H' --date="1 hour ago")
echo "Formatted Hour - $formatted_hour "

echo "A Day Before - $formatted_day and Formatted Date- $formatted_date"

Data_Centre=$(hostname| cut -c1-2 | tr '[a-z]' '[A-Z]')
echo "Date Center - $Data_Centre" 

i=1
t=0

echo "Processing 1D DFs "
echo "Printing All the Variable - $ALL_1H_DIMS" 
for dim_codes in $ALL_1H_DIMS
      do
        echo "$dim_codes"
        echo $dim_codes |cut -d'.' -f1 | read dim_name
        echo "Dim App Names = $dim_name"
        echo "Inside APP NAME - $APP_NAME"
        echo $APP_NAME | cut -d'.' -f"$i" | read app_name
        echo "Real App Names = $app_name"  

        if [ "$formatted_hour" -eq "23" ]
        then
          hadoop dfs -cat $URI/$HADOOP_HOME/$Hourly/$app_name/$formatted_day/$formatted_hour/part* | wc -l | read dim_fact_value
          reporting_date="$formatted_day $formatted_hour:00:00"
        else
          hadoop dfs -cat $URI/$HADOOP_HOME/$Hourly/$app_name/$today/$formatted_hour/part* | wc -l | read dim_fact_value
          reporting_date="$today $formatted_hour:00:00"
        fi


        echo "Hadoop Command => hadoop dfs -cat $uri/$HADOOP_HOME/$Hourly/$app_name/$today/$formatted_hour/part* | wc -l" 

while [ "$dim_fact_value" -eq 0 ]
do
        if [ "$formatted_hour" -eq "23" ] 
        then
          hadoop dfs -cat $URI/$HADOOP_HOME/$Hourly/$app_name/$formatted_day/$formatted_hour/part* | wc -l | read dim_fact_value
          reporting_date="$formatted_day $formatted_hour:00:00"
        else
          hadoop dfs -cat $URI/$HADOOP_HOME/$Hourly/$app_name/$today/$formatted_hour/part* | wc -l | read dim_fact_value
          reporting_date="$today $formatted_hour:00:00"
        fi

        echo "(Inside Loop -) Dim Fact Value from Hadoop - $dim_fact_value"
        sleep 30

        if [ "$t" -ge "20" ]
        then 
          break 
        else
          ((t+=1))
        echo "Value of T = $t"
        echo "(Inside Wait Loop ) Dim Fact Value from Hadoop - $dim_fact_value" 
        fi
done

echo "$reporting_date | $dim_codes | $app_name | $dim_fact_value" | tee -a ${EMAIL_REPORT}
echo "Dim Fact Value from Hadoop - $dim_fact_value"
if [ "$dim_fact_value" -ne "0" ]
then

echo " Inside IF dim_fact not equal to zero "
db_dim_fact=$dim_fact_value

deviation
#reporting_date="$today $formatted_hour:00:00"

is_util_db_connect $TNS_NAME $DB_USER_NAME

#sqlplus -s $DB_USER_NAME/$DB_PASSWORD@$TNS_NAME <<EOF
sqlplus -s $ISU_DB_CONNECT <<EOF
        whenever sqlerror exit sql.sqlcode;
        
        MERGE INTO DF_HOURLY b
        USING DUAL
        ON (b.dim_code = '$dim_codes'
        --AND b.reporting_date = to_date('$today $formatted_hour:00:00','YYYYMMDD HH24:MI:SS'))
        AND b.reporting_date = to_date('$reporting_date','YYYYMMDD HH24:MI:SS'))
        WHEN MATCHED THEN 
              update 
              set b.dim_fact=$dim_fact_value,
                  b.modify_date=sysdate
        WHEN NOT MATCHED THEN 
              insert (b.dim_code,b.dim_fact,b.reporting_date,b.create_date,b.modify_date,b.notes) 
              values('$dim_codes',$dim_fact_value,to_date('$reporting_date','YYYYMMDD HH24:MI:SS'),
                     sysdate,sysdate,'DF Hourly Script (W$t)| '||sysdate);
        
        commit;
EOF
fi

((i+=1))
done
 
#check whether deviation flag is true if yes send an alert mail to support-group
if [ "$df_deviation_flag" == "true" ]
then
   f_send_alert_failure
fi
#let numcols=50

if [ "$db_dim_fact" -eq "0" ] 
then
	# Set Up HTML File
	echo "<html><body>
	<table border=0 width=500 cellspacing=1 cellpadding=0 text=#FFFFFF align=center>" >> $htmlfile
	echo "
	<tr valign=baseline>
    	<td align=left><font size=10 face=arial color=#2B60DE><b> DF - Hourly </b></font></td>
    	<td></td>
    	<td align=right><font size=4 face=arial color=#2B60DE>$formatted_today $formatted_hour_min</font></td>
	</tr>" >> $htmlfile
	
	echo "
	<tr>
   	<td class=headerrow bgcolor=#CFCFCF align=center width=50% NOWRAP><font size=5 face=arial>Dimension code</font></td>
   	<td class=headerrow bgcolor=#CFCFCF align=center width=25% NOWRAP><font size=5 face=arial>DF - Hadoop</font></td>
   	<td class=headerrow bgcolor=#CFCFCF align=center width=25% NOWRAP><font size=5 face=arial>DF - DB</font></td>
	</tr> " >> $htmlfile

	echo "<tr><td><font size=3 face=arial>" >> $htmlfile
	echo "$dim_codes" >> $htmlfile
	echo "</font></td><td align=center><font size=3 face=arial>" >> $htmlfile
	echo " 0 "       >> $htmlfile
	print -n "$dim_codes  "
    	print

	echo "</font></td><td align=left><font size=3 face=arial>" >> $htmlfile
	echo "$dim_fact" >> $htmlfile

    	echo "</font></td></tr>" >> $htmlfile
	echo "</table></body></html>" >> $htmlfile

	#Email the HTML File
	SUBJECT="Hourly DF - Zero DimFacts"

cat > "$emailfile" << EOF
From: $RPT_SEND_FROM
To: $RPT_SEND_TO
Subject: $SUBJECT
Mime-Version: 1.0
Content-Type: text/html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN" "http://www.w3.org/MarkUp/Wilbur/HTML32.dtd">

$(cat "$htmlfile")

EOF
	/usr/sbin/sendmail -t -oi < "$emailfile"
fi

exit 0
