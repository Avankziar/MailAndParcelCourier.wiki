Das Plugin ermöglicht ein 3-Wege-System:

Elektronisch: Im Sinne von "nur" Befehlen im Allgemeinen. Dabei nutzt man dann ausschließlich E-Mails. Pakete werden auch nur mit dem Befehl /parcel send ... verschickt.

Physikalisch: Im Sinne dessen, dass man zwar weiterhin auf Befehle angewiesen ist, jedoch werden einzelne Elemente physisch abgearbeitet. Dadurch kommen die P-Mails ins Spiel. Neben der Versendungsgebühr wird hier auch Papier als Item benötigt. Erhaltene P-Mails werden dann mit einem Rechtsklick in die Luft geöffnet.

Physikalisch mit Mailboxen: Hier werden weitere Elemente physisch umgesetzt. Beispielsweise wird das Versenden von P-Mails und Paketen nun über Mailboxen durchgeführt. Man verpackt seine Pakete mit /parcel pack ... und muss dann zu einer Mailbox gehen und mit leerer Hand per Rechtsklick interagieren, bevor man etwas verschicken kann. Empfangene P-Mails und Pakete können nur über eine eigene Mailbox empfangen werden, die man an eine Kiste anschließen muss.

Natürlich kann man alles zusammen nutzen oder nur bestimmte Bereiche für bestimmte Gruppen erlauben, da alles über Berechtigungen gesteuert wird, die in der commands.yml konfiguriert sind.

Im Folgenden werden die Befehle (ohne Argumente) den jeweiligen Systemen grob zugeordnet. (Befehle, die nicht vorkommen, sind global gemeint).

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