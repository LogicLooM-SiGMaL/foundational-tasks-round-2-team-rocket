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
