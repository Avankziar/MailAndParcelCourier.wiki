Das Plugin ermöglich ein 3 Wege System. 
-  Elektronisch, im Sinne von "nur" Befehlen im Allgemeinen. Dabei nutzt man dann nur die E-Mails. Parcel werden auch nur mit dem Befehl */parcel send ...* verschickt.
- Physikalisch, im Sinne, dass man zwar weiterhin auf Befehle angewiesen ist, jedoch werden einzelne Elemente Physikalisch abgearbeitet. Dadurch kommen die P-Mails hinein. Dort wird neben der Versendungsgebühr auch nun Papier als Item benötigt. Erhaltene P-Mails werden dann mit einem Rechtsklick in die Luft  geöffnet.
- Physikalisch mit Mailboxen. Hier werden weitere Elemente physikalisiert. Bspw. wird dass Versenden von P-Mails und Parcel nun per Mailboxen durchgeführt. Man verpackt hier nun auch seine Parcel mit */parcel pack ...* und muss dann an eine Mailbox heran und mit leerer Hand plus Rechtsklick interagieren bevor man etwas wegschicken kann. Empfangene P-Mails und Parcel können nur durch eine eigene Mailbox erhalten werden, die man auf eine Kiste anlegen muss.

Natürlich kann man alles zusammen nutzen oder nur bestimmte bereiche für bestimmte Gruppen erlauben etc. da alles über Permission gesteuert sind, die sich in der commands.yml befinden.

In Folgenden werden die Befehle (Ohne Argumente) den jeweiligen System grob zugeordnet. (Befehle die nicht vorkommen, sind gobal gemeint)

|Befehle|Elektronisch|Physikalisch|Physikalisch+Mailboxen|Gedacht **nur** für Admins|
|-----|-----|-----|-----|-----|
|/email|X||||
|/email send|X||||
|/email read|X||||
|/email delete|X||||
|/email outgoing|X||||
|/emails|X|||X|
|/emails outgoingmail|X|||X|
||||||
|/pmail||X|X||
|/pmail write||X|X||
|/pmail send||X|||
|/pmail open||X|||
|/pmail silentopen||X|X|X|
|/pmail read||X|X||
|/pmail delete||X|X||
|/pmail outgoingmail||X|X||
|/pmail deliverincomingmail||X|||
|/pmails||X|X|X|
|/pmails outgoiningmail||X|X|X|
||||||
|/mailbox|||X||
|/mailboxs|||X|X|
|/mailboxs delete|||X|X|
|/mailboxs info|||X|X|
||||||
|/parcel||X|||
|/parcel send||X|||
|/parcel pack|||X||