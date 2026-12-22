# Essex's Army treasurers' accounts

Transcripts of financial accounts of the Earl of Essex's Army in the English Civil War.

## Contents

- [Background](#background)
	- [Further reading](#further-reading)
- [Original documents](#original-documents)
- [Files](#files)
- [Data structures](#data-structures)
	- [Transcripts](#transcripts)
		- [Markup](#markup)
	- [Indexes](#indexes)
		- [People](#people)
		- [Places](#places)
- [Transcription conventions](#transcription-conventions)
- [Important facts](#important-facts)
- [Rights statement](#rights-statement)

## Background

The Earl of Essex's army was the main parliamentarian field army in 1642, and one of several major parliamentarian field armies in 1643 and 1644. In the spring of 1645, it was amalgamated into the New Model Army.

The army's chief treasurer was Sir Gilbert Gerard, 1st Baronet, based in London. In 1642 he mostly received money from voluntary contributions under the Propositions system, and loans from the Adventurers for Irish Land (who included slave traders). From 1643 onwards, he received tax revenues. Money was paid out to the army by Gerard's two deputy treasurers:

- William Jessop, based in London.
- Francis Vernon, who travelled with the army.

In 1643, the army also had a parallel system of finance in which John Fenton levied contributions of money directly from civilians in the areas where the army was quartered, and paid it directly to the army. Fenton handled much less money than Gerard and his deputies.

Most payments to the army were authorized by warrants signed by the Earl of Essex. These stated the name of the payee, the amount, the date when payment was authorized, and usually some information about the purpose of the money. Payees include:

- army officers, for their own and their soldiers' salaries, or for standard allowances for buying equipment.
- civilian contractors, for selling commodities to the army, or hiring draught horses and wagons.
- soldiers' widows, for arrears of pay due to their late husbands.

Essex's warrants were addressed to either Gerard or Fenton. Those addressed to Gerard were paid either by Jessop in London, or by Vernon in the field. Those addressed to Fenton were paid by Fenton in the field.

When a payment was made, a receipt was written on the same sheet of paper as the warrant. This gives the date of payment, the amount paid (not always the full amount ordered to be paid), and the signature or mark of the person who received the money (not always the payee named in the warrant).

Paid warrants were usually retained by the treasury, and many survive in The National Archives. Monthly subseries are catalogued in the [pay warrant dataset](https://github.com/drgavinr/cc-by-data/tree/main/army-pay/warrants). Individual warrants and receipts have not been catalogued or transcribed.

Some payments to the army were authorized by warrants signed by the Committee of Safety. These are in [TNA, SP 28/261-264](https://discovery.nationalarchives.gov.uk/browse/r/h/C91609).

In 1642, particularly in the summer, many payments were made directly to army officers by the Propositions treasurers at Guildhall. Their account is in [TNA, SP 28/170](https://discovery.nationalarchives.gov.uk/details/r/C193248) (unfoliated) and has not been transcribed.

Many of the entries in the surviving treasurers' accounts can be matched to surviving warrants. Other entries give details of transactions for which the warrants have been lost.

### Further reading

- D. Brown, *Empire and Enterprise: Money, Power and the Adventurers for Irish Land During the British Civil Wars* (Manchester University Press, 2022).
- T. Crawshaw, 'Military Finance and the Earl of Essex's Infantry in 1642 – a Reinterpretation', *Historical Journal* 53/4 (2010), pp. 1037-48. [JSTOR](https://www.jstor.org/stable/40930368).
- T. Crawshaw, 'Military Finance and the Earl of Essex’s Regular Army: 1642–1644' (PhD thesis, York University, Toronto, 2013). [http://hdl.handle.net/10315/31705](http://hdl.handle.net/10315/31705)
- A. Turton, *Chief Strength of the Army: Essex's Horse (1642–1645)* (Leigh on Sea, Partizan Press, c. 1992). A directory of cavalry units and officers in Essex's army compiled from pay warrants.

## Original documents

No accounts of William Jessop's issues are known to survive.

The data provided here is transcribed from the surviving account books of Francis Vernon and John Fenton. These are both held by The National Archives of the UK, reference: [SP 28/143](https://discovery.nationalarchives.gov.uk/details/r/C193221) (wrongly described in the catalogue as 'Miscellaneous receipts and vouchers'). This box contains several account books but they are not identified by part or item numbers. Each book has its own sequence of folio numbers, usually starting at 1. There is no continuous numbering throughout the box.

The data provided here covers only issues of money. This is taken from:

- Vernon: ff. 5r-86r. August 1642 to March 1644. No accounts after this period are known to survive even though the army and its pay warrants continued for another year.
- Fenton: ff. 97r-102v. May to September 1643.

Both books also give details of receipts, but these have not been transcribed. This is a summary of receipts:

- Vernon: ff. 3r-4v. Mostly large amounts of money received from the central treasury in London, usually giving date and place received. Also includes some smaller amounts received from other sources.
- Fenton: ff. 4r-31v. Gives names of many individual people who contributed money, along with dates and places where money was received.

These documents are Public Records in Crown Copyright. The text is available under the [Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Files

See [delimited text documentation](https://github.com/drgavinr/cc-by-data/blob/main/delimited-text.md) for more details of file formats.

- vernon-issues: issues of money by Francis Vernon, August 1642 to March 1644.
- fenton-issues: issues of money by John Fenton, May to September 1643.
- index-of-people: copies of entries in both account books with keys to link people. Includes further data about ranks, arms and commanding officers.
- list-of-people: list unique keys for 816 people in index, 96 with Wikidata IDs.
- index-of-places: copies of entries in both account books with keys to link places. Includes further data about battles and sieges.

## Data structures

### Transcripts

The delimited text files contain the same fields for both account books:

| Field name | Description |
| --- | --- |
| RowID | Unique number to identify this row of data within this file. No other significance. |
| EntryID | Identifier for each entry in each account book. These are unique across the whole dataset and are used to link the indexes to the transcripts. |
| Markup | Codes representing the semantic structure of the document. These could be used to convert to XML, HTML, or wikitext, or to extract data into a database. See following section for more details of values. |
| Folio | Folio number. |
| Date | Date of account book entry in YYYY-MM-DD format. |
| Left column | Transcript of text entered in the left hand column of the manuscript pages. In Vernon's account, this usually includes a number for each entry. These refer to folio numbers in another book, now probably lost, which indexes entries by commanding officer and unit. During record linkage, I found discrepancies that could be my transcription errors or scribal errors in the manuscript, but I no longer have page images to check. In both accounts, this column can also include other notes. |
| Main column | Transcript of the main text of the manuscript, except that where markup is 'pb', this column contains folio numbers, which were added later by archivists and are not part of the original text. |
| Pounds | The number of pounds for this entry. |
| Shillings | The number of shillings for this entry. |
| Pence | The number of pence for this entry. |

#### Markup

The 'Markup' column contains these values:

| Value | Description |
| --- | --- |
| pb | page break. The value of 'Main column' gives the folio number. |
| head | Heading. These are usually dates. |
| open table | The start of a multi-row table. Includes the first row but no closer. Must have a matching 'close table' row later. 0 or more 'tr' rows can come in between. |
| tr | table row. A single row of a multi-row table without any opener or closer. |
| close table | the end of a multi-row table, including the last row and closer. Must have a matching 'open table' somewhere before it. |
| table (single row) | the whole of a table consisting of opener, one row, and closer. |
| p | paragraph of free text outside a table. |

### Indexes

Both indexes (people and places) share these standard fields:

| Field name | Description |
| --- | --- |
| RowID | Unique number to identify this row of data within this file. No other significance. |
| EntryID | Identifier for each entry in each account book. These are unique across the whole dataset and are used to link the indexes to the transcripts. This value can be repeated in more than one row if the entry names more than one person or place. |
| Account | Which account this entry comes from. Values: Vernon, Fenton. |
| Folio | Folio number of this entry. |
| Date | Date of account book entry in YYYY-MM-DD format. |
| EntryText | The full text of an entry, including left column, main column and amounts of money. This value can be repeated in more than one row if the entry names more than one person or place. |
| Key | Unique identifier for person or place. |
| Notes | Any other information. |

#### People

The index of people has these extra fields:

| Field name | Description |
| --- | --- |
| Rank | Person's rank in standard form. Mostly military ranks but also includes wives and widows. |
| Arm | The arm in which the person held this rank. Values: horse, foot, dragoons, artillery, pioneers, scouts. |
| SubType | A more specific subclass of arm used in some cases. Values: cuirassiers, firelocks, halberdiers. |
| Col | The colonel under whom a person served. Should be same as the colonel's key in the index. |
| Capt | The captain under whom a person served. Should be same as the captain's key in the index. |
| Status | Extra information about a person's state. Values: deceased, gent of lifeguard, late prisoner, prisoner, reformado, sick, side-changer, wounded. |

List of unique people only has RowID, Key, WikidataID and Notes, which should all be clear.

#### Places

The index of people has this extra field:

| Field name | Description |
| --- | --- |
| Event | Classifies an event at this place that the entry refers to. Values: battle, siege, raid. All references to Newbury are First Newbury (20 September 1643) as the account stops several months before Second Newbury. |


## Transcription conventions

- original capitalization and punctuation retained
- original spelling retained except:
	- i/j and u/v silently modernized where used interchangeably
	- ff at the start of a word silently modernized to F
- abbrevations expanded in square brackets: p[ai]d
- inserted text: [^John^]
- deleted text: [del: paid to]
- one or more illegible words: [...]

These transcripts were made for personal use in my own research. They have not had a full range of quality checks and are not guaranteed to be up to my professional standards.

## Important facts

Vernon's account provides strong and detailed evidence for the careers of individual officers and units in Essex's army. Some important facts may not be well known, and more widely used sources may be misleading. For example:

- The commander of the parliamentarian forces at the siege of Portsmouth in 1642 was Sir John Meldrum, not Sir William Waller. An entry for 2 September 1642 reads, 'p[ai]d S[i]r John Meldrum Commander in cheif of the forces befor Portsmouth for on months entertainm[en]t at 40s p[er] diem commencing 15 aug[us]t last' (f. 18r, Entry ID V0478).
- Philip Skippon's regiment first appears in the account on 21 November 1642, and he is already titled Major-General at this date (f. 38v, EntryIDs V1367 and V1368). The first entry in which Skippon was paid as Major-General of Essex's army is on 27 December 1642: 'for a mo[nths] pay as segeant major g[enera]ll from [th]e 15 [Decem]bre' (f. 47v, EntryID V1800). He may have been paid earlier by Jessop, and the corresponding warrant may or may not have survived.
- Henry Billingsley was paid as Lieutenant-Colonel in Denzil Holles's foot regiment (f. 12v, EntryID V0276). By 27 August 1642 he had been moved sideways to become assistant to the Major-General (f. 28r, EntryID V0878). Nehemiah Wharton's letter gives a misleading impression that Billingsley was removed from the army as well as the regiment.
- There was no Colonel Fiennes in Essex's army in 1642. Nathaniel, John, and Francis were all paid only as captains of horse. Nathaniel is first given the rank of Colonel on 2 March 1642/3: 'p[ai]d Collonell nathaneel Fines uppon accompt when he went to ward glocester' (f. 54r, EntryID V2105). Latest mentions as captain in 1642: Nathaniel, f. 46r, EntryID V1733; John, f. 46r, EntryID V1732; Francis, f. 44r, EntryID V1690. This was already suggested by a contemporary printed list of army officers, but the account book is stronger evidence.
- Anthony Allen was Scoutmaster General of Essex's army before Sir Samuel Luke. Payments to Allen as Scoutmaster appear from October to December 1642. References:
	- f. 29v, EntryID V0926
 	- f. 35v, EntryID V1220
 	- f. 39v, EntryID V1421
 	- f. 41v, EntryID V1502
 	- f. 45v, EntryID V1707


## Rights statement

The original documents are Public Records in Crown Copyright. The text is available under the [Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

The transcript provided here does not have its own copyright because it is an unoriginal copy of existing works.

This documentation does not have copyright because it does not meet the criteria for original work currently used in the UK and EU.

If Gavin Robinson holds copyright or database right in the data structures and the datasets as a whole, these rights are waived under a CC-BY licence. Database right does not apply outside the UK.
