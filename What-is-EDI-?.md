## Introduction

EDI documents were designed to be machine readable and therefore they must adhere to a standard format. Although the roots of EDI date back to the 50's and 60's and generally EDI can be considered a 'legacy', there are multiple EDI formats still in use today (>5000 in fact).

[[https://github.com/DonZoeggerle/ediFabric/blob/master/edistructure.png|alt=octocat]]
  
The common base for all formats is the structure of an EDI document, which can be loosely summarised  with the following rules:  

### Interchange

* EDI documents can be thought of as a collection of text lines, stacked up in sequence one after the other and distributed as text files or streams of data.
* EDI standard can be any of X12, EDIFACT, etc. governed by its own organisation.
* Each text line is called a segment and ends up with a delimiter, called segment terminator. 
* EDI documents can contain multiple interchanges.
* An interchange is a group of text lines and is usually referred to as an envelope.
* The sequence of the groups in the interchange is irrelevant.
* Each interchange begins with a header segment and ends with a trailer segment.
* Each interchange header contains information about the sender and the receiver, and the date the envelope was sent.
* Each interchange trailer contains information about how many groups it includes.
* Each interchange is uniquely identified by the combination of its control number, sender and receiver.
* On receive, each interchange can be acknowledged by sending either a TA1 (X12) or CONTRL (EDIFACT) ack.
* Each interchange contains multiple groups of transaction sets.

### Group

* A transaction set group is a grouping of identical transaction sets and can only contain transactions sets of the same type.
* Each group begins with a header segment and ends with a trailer segment.
* Groups are not mandatory for Edifact but are mandatory for X12.
* Each group header contains information about the type and version of the transaction sets it contains.
* Each group trailer contains information about how many transaction sets it includes.
* The sequence of the transaction sets in the group is irrelevant.
* Each group is uniquely identified within the interchange with a control number.
* On receive, each group can be acknowledged by sending either a 997/999 (X12) or CONTRL (EDIFACT) ack.

### Transaction set

* A transaction set (or EDI message) is the representation of a single business document, such as Purchase Order or an Invoice.
* Each transaction set is identified by its tag (or message ID) and its version.
* Each version refers to a specific implementation and format, released by the governing authorities for the standard.
* Each new version of the transaction can be viewed as a structural upgrade to the previous, with the addition of more details, as well as new system codes (or enum values). 
* Each transaction set is a collection of segments (text lines) and a specific sequence.
* Each transaction set is uniquely identified within a group by a control number.
* Each transaction set has a header segment and a trailer segment.
* Each transaction set header contains information about its type (or business function) and version.
* Each transaction set trailer contains information about how many segments are included in the message.
* Each transaction set represents a hierarchical structure, defined by its type and version, and describe in a document referred to as an EDI spec. These specs are standard across all trading partners and serve as the common format exchanged by all.
* Sometimes, as the partners grow with a different pace than the standard governing organisations can release new versions of the transaction sets, partners can amend a standard version to match their own means. This is referred to as a dialect of the standard version and the spec for the version is defined by the trading partners rather than the governing organisation.
* Each segment contains data elements, which can be composite groupings of data, or just the data, separated by delimiters. There are specific rules for inclusion, omitting and repetition.
* The hierarchy of a transaction set is achieved with the use of loops. Each loop starts with a mandatory segment.

### EDI spec excerpt

[[https://github.com/DonZoeggerle/ediFabric/blob/master/edispec.png|alt=octocat]]

 Additional info can be found here:  
[Wikipedia](https://en.wikipedia.org/wiki/Electronic_data_interchange)  
[Edi Basics](http://www.edibasics.co.uk/)  