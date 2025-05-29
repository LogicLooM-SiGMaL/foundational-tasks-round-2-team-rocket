Activity 1 :

codespace



Activity 2 :

codespace/workspaces



Activity 3 :

mkdir task1   #Creates directory named task1

cd task1   #Open task1 directory for changes

curl -c ./cookie -s -L "https://drive.google.com/uc?export=download&id=1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh" > /tmp/intermediate.html   #Get the confirmation token

CONFIRM=$(grep -o 'confirm=[^&]*' /tmp/intermediate.html | head -n 1 | sed 's/confirm=//')   #Extracts the confirmation token

echo $CONFIRM   #To check what i have extracted

curl -Lb ./cookie "https://drive.google.com/uc?export=download&confirm=${CONFIRM}&id=1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh" -o myfirsttask.xlsx   #This is to download the file 

file myfirsttask.xlsx   #For checking if it is downloaded successfully or not 



Activity 4 :

pip install xlsx2csv   #To install xlsx2csv

xlsx2csv -s 0 myfirsttask.xlsx scores1.csv   #Change to csv

cd scores1.csv   #Enter in Scores1 directory

awk -F, 'NR==1 {for(i=1;i<=NF;i++) if($i!="srl") printf "%s%s", $i, (i==NF?"\n":",")}; NR>1 {for(i=1;i<=NF;i++) if(i!=col) printf "%s%s", $i, (i==NF?"\n":",")}' "Scores-1.csv" > cleaned.csv   #Remove data from srl and putting it in cleaned.csv



Activity 5 :

grep -i "Tamil Nadu" cleaned.csv | wc -l   #Code

0   #Output
