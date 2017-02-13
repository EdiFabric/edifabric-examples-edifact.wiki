### Overview  

An EDI acknowledgment serves as a receipt, to acknowledge that an EDI transaction, or a group of transactions, was received by the remote party. It is pivotal that the communication between business partners is reliable and audit-able, and that the exact status of the transactions is known to both parties at any moment. Without specific acknowledgement of receipt and acceptance, subsequent processing of the transactions is usually delayed until their status is confirmed.  By incorporating EDI acknowledgements into your business process, most or all status inquiries can be eliminated and trading partners are automatically notified that their transactions have indeed been received and then confirmed, rejected or partially accepted.  

ediFabric provides a commercial plugin (AckMan) that can be used in conjunction with the framework, to produce technical, functional and implementation acknowledgments. It can be easily attached to the reader, without having an impact on the core process, to analyse transactions on the fly and generate acknowledgments by raising them as events. This allows the consumer application to process the acknowledgments asynchronously if needed and to have full control over the state of the currently read item at any given point.  

### Acknowledgment types  

AckMan currently supports X12 acknowledgments only:
* TA1   
The X12 TA1 technical acknowledgment reports the status of the processing of an interchange header and trailer. AckMan raises TA1 automatically and only if they had been requested by the sender (ISA14 was set to a positive number). Every interchange header will be analysed and if a problem is found a TA1 will be raised immediately. The contents of the interchange will still be processed, however each message context will contain the faulty interchange header. This allows the reading application to inspect the context and decide whether to carry on with the message or suppress it.  
Upon reaching the interchange trailer (or improper end of file or a new interchange header) it will be analysed and TA1 will be raised if necessary. Trailer faults does not trigger interchange rejection and are only informational.  

For full details please read [TA1 Codes](http://edifabric.com/files/ta1.pdf)