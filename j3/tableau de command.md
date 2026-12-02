

|#|Commande|Ce qu'elle fait|Ce que j'ai observé|
|-|-|-|-|
|1|pwd|Affiche le dossier courant|/home/karim|
|2|ls -lah|lister|drwxr-x--- 4 karim 4,OK nov. 30 17:03 .<br />drwxr-xr-x 3 root 4,OK nov. 30 13:17..<br />-rw-r--r-- 1 karim karim  220 janv.  6 2022 .bash\_logout<br />-rw-r--rr 1 karim karim 3, 7K janv. 6  2022 .bashrc<br />drwx------ 2 karim karim 4,OK nov. 30 17;00 .cache<br />-rw-r--rr 1 karim karim  807 janv. 6  2022 .profile<br />drwx------ 2 karim karim 4,OK nov. 30 14:17  .ssh<br />-rw-r--r-- 1 karim karim   0 nov.  30 17:03  .sudo\_as\_admin\_successful<br /><br /><br />|
|3|cd /etc|se déplacer|karim@karim:/etc$|
|4|cat /etc|afficher un fichier|cat: /etc: Is a directory|
|5|less /var|lire un long fichier|\*/var is a directory|
|6|cp fichier.txt|copier|cp: missing destination file operand after 'fichier.txt' Try 'cp --help' for more information.|
|7|mv ancien.txt|déplacer ou renommer|mv: missing destination file operant after 'ancien.txt'<br />Try 'mv --help' for more information|
|8|rm fichier.txt|Supprimer|rm: cannot remove 'fichier.txt': No such file or directory|
|9|mkdir -p|Créer un dossier|mkdir: missing operand<br />Try 'mkdir --help' for more information|
|10|find /etc|Rechercher un fichier|/etc/needrestart/notify.conf|
|11|grep -i|Rechercher dans un fichier|Usage: grep \[OPTION]… PATTERNS \[FILE]…<br />Try 'grep --help' for more information.|
|12|sudo apt|Exécuter un administrateur|\[sudo] password for karim|



