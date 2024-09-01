The plugin enables a 3-way system.
- Electronic, in the sense of "only" commands in general. You only use emails. Parcels are also only sent with the command */parcel send ...*.
- Physical, in the sense that you are still dependent on commands, but individual elements are processed physically. This is how the P-mails come in. In addition to the shipping fee, paper is now also required as an item. Received P-mails are then opened in the air with a right click.
- Physical with mailboxes. Here, further elements are physicalized. For example, sending P-mails and parcels is now carried out via mailboxes. You now also pack your parcel with */parcel pack ...* and then have to go to a mailbox and interact with an empty hand plus a right click before you can send something away. Received P-mails and parcels can only be received through a separate mailbox, which must be set up on a box.

Of course you can use everything together or only allow certain areas for certain groups, etc., as everything is controlled by permissions that are in the commands.yml.

In the following, the commands (without arguments) are roughly assigned to the respective system. (Commands that do not appear are meant globally)

|Commands|Electronic|Physical|Physical+Mailboxes|Intended **only** for admins|
|-----|-----|-----|-----|-----|
|/email|X||||
|/email send|X||||
|/email read|X||||
|/email delete|X||||
|/email outgoing|X||||
|/emails|X|||X|
|/emails outgoingmail|X|||X|
||||||
|/pmail||X|X|| |/pmail write||X|X||
|/pmail send||X|||
|/pmail open||X|||
|/pmail silentopen||X|X|X|
|/pmail read||X|X||
|/pmail delete||X|X||
|/pmail outgoingmail||X|X||
|/pmail deliverincomingmail||X|||
|/pmails||X|X|X|
|/pmails outgoingmail||X|X|X|
||||||
|/mailbox|||X||
|/mailboxes|||X|X|
|/mailboxes delete|||X|X|
|/mailboxes info|||X|X|
||||||
|/parcel||X|||
|/parcel send||X|||
|/parcel pack|||X||