# Generatore_Template_2

Generatore Template ha lo scopo di creare copie di un file di testo (template.txt) nelle quali vengono sostituiti i tag con i valori specificati in un file excel (data.xlsx).

Per il corretto funzionamento è necessaria la libreiria openpyxl.
i file template.txt e data.xlsx devono chiamarsi inquesto modo per poter essere riconosciuti dal programma.

il file data.xlsx deve essere formattao come di seguito:
+------+------+------+------+------+
|F_name|<TAG1>|<TAG2>|<TAG3>|<TAGN>|
+------+------+------+------+------+
|file1 |valore|valore|valore|valore|
+------+------+------+------+------+
|file2 |valore|valore|valore|valore|
+------+------+------+------+------+
|fileN |valore|valore|valore|valore|
+------+------+------+------+------+
[NOTA: questa è una rappresentazione su bloco note di un foglio di calcolo, il file va creato su excel]
[NOTA: non utilizzare formule per compilare l'excel, nelle celle devono essere presenti i valori]

i tag <TAG1>, <TAG2>, ecc... possono avere qualsiasi nome, va fatta però attenzione ad usare stringhe di caratteri non presenti in parti del testo che non vanno sostituite; per questo è consigliato includere i tag tra <>.
la colonna F_name contiene i nomi che dovranno avere i file creati con i valori inseriti nei tag corrispondenti.

il file template.txt dovrà contenere i tag nelle posizioni in cui andranno inseriti i valori:
[...]
testo testo <TAG1>
testo <TAG2>
[...]

ESEMPIO:
data.xlsx:
+------+----------+-------------+
|F_name|<IP>      |<MASK>       |
+------+----------+-------------+
|sw1   |10.22.22.1|255.255.255.0|
+------+----------+-------------+
|sw2   |10.22.22.2|255.255.255.0|
+------+----------+-------------+
template.txt:
int vlan22
 ip add <IP> <MASK>

output:
verrà creata la cartella outputs con all'interno due file:
sw1.txt:
int vlan22
 ip add 10.22.22.1 255.255.255.0

sw2.txt:
int vlan22
 ip add 10.22.22.2 255.255.255.0
