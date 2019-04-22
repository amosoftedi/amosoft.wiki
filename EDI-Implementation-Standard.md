**Global Location Number (GLN)**

Walmart does require that a Global Location Number (GLN) be transmitted in the N1 ST Segment element 04, together with the proper qualifier in element 03, on ALL EDI invoices, as well as all invoices that are without purchase orders. This number is situated in the N1 ST segment element 04, the N1 BY segment element 04 or the SDQ segment of the EDI purchase order. Moreover, the GLN numbers for all of Walmart stores, warehouses and clubs can be acquired through via AS2 by extracting the GLN record from your GEM mailbox. For more information, you may check on the Walmart EDI 816 EDI Implementation Guide. The following is a brief description of Walmart EDI 816:

**EDI 816 – Organizational Relationships Document Solutions**

Information materials of the EDI 816 Organization Relationships Transaction Set for application are with reference to EDI framework. The transaction set can be utilized to transfer relevant data regarding parent company, its associates and the connection of an associate to another associate and/or to the parent company. A parent company could be an organization, a number of retail stores and a holding company, amongst others. This transaction set can be utilized to communicate the specification and connection of associates to a parent company; recognize the capacity to buy under the sales conditions arranged by a parent company in favor of its associates, and to improve program databases.


**Invoice Testing Prerequisites**

•All mapping of the EDI 810 (Invoice) document and any internal programming needs to be accomplished prior testing can commence

•Kindly examine the X12 Invoice segment and element prerequisites for particular directions on the invoice document.
 
•Off-invoice allowances or costs need to be incorporated on your electronic invoices.

•The supplier needs to be capable of returning acknowledgments back to the invoices.

•Ways for managing wrong erroneous should be defined and the supplier is required to have the capacity of amending and retransmitting these invoices automatically. 

•As soon as commencing the testing period, you are believed to be performing with EDI invoicing in two weeks. Suppliers will not be authorized to proceed to the creation of EDI invoices up to the time that all [EDI Integration](https://amosoft.com/edi-integration) and Walmart accounting demands are complied with regarding the authenticity of your invoice information.

**Invoice Testing **

•This stage of testing will commence as soon as documents in the Vendor Self-Testing Portal are transferred in Monitor Parallel status. EDI invoices will not be compensated throughout the testing stage.
 
•As soon as you have obtained a Purchase Order, handle the Order and transmit the Invoice to Walmart. Warning, do not transmit the Invoice in the same day that the Purchase Order was generated. Or else, the Invoice will decline to progress effectively. In case your business does not obtain orders for your shipments, kindly inform the Walmart team. 

•No later than two hours following sending the invoice, an EDI 997 Functional Acknowledgement will be transmitted to your mailbox. Confirm that the EDI 997 is received. In case it is not received, you are required to amend the Invoice and transmit once again. In case you do not obtain an EDI 997, something is something inaccurate with the invoice information. Get in touch with the Walmart EDI Support Team. Following obtaining your received EDI 997, hold on for 24 hours to find out if you obtain an EDI 864. In the event that you obtain an EDI 864, you are required to amend the information and transmit once again. Data for a majority of EDI 864 mistakes are at hand on Retail Link through Walmart Retail Link. In case you do not obtain an EDI 864, you have a received an approved EDI 997 and you have waited for the 24-hour progress to take place; in that case, you probably have efficiently transmitted an invoice. Get in touch you’re your EDI tester to confirm the outcome of your test.
 
•Proceed with this method up to the time that all issues are rectified, keeping in mind to look at your mailbox for EDI 997’s and EDI 864’s. It is necessary for you to transmit three good invoices, [cryptocurrency ripple](https://supdrew.com/how-mining-for-cryptocurrency-ripple-can-gain-epitome-position-in-near-future/), one deliberately wrong invoice, and one progressive invoice.  It should be a similar invoice as the deliberately wrong one, to conclude invoice testing. 

•Bear in mind, EDI invoices will not be handled to give payment in the course of the testing stage. Proceed to dispatch your hard copy invoices to Walmart’s Shared Services Department up to the time generation happens.

**EDI 997 – Invoice Functional Acknowledgement**

•Walmart will accept each invoice by the group (GS) and set (ST) control numbers posted on the invoice.
 
•Acknowledgments are set up in the mailbox normally in about two hours although can continue at the very most twenty-four hours to be transmitted. 

•In the event you do not obtain a back any later than this time limit, kindly get in touch with Walmart’s EDI Support Desk at the latest twenty-four beginning your transmittal date. 

•In case you obtain a denied or incomplete acknowledgment, you are required to rectify the problem and retransmit the invoices that were denied.

**EDI 864 – Insufficient Data Report (Text Document) **

Walmart has defined an incomplete data report through an EDI 864 text document. This document will be sent into your EDI mailbox together with your invoice acknowledgments in the event an invoice is unable to comply with Walmart's data prerequisites. This report will enumerate the invoice number and an explanation of the mistake. It is essential that you rectify the invoices and retransmit, or the invoice will not be settled. See to it that inaccurate invoices alone are resent and not the entire file. As soon as in production, all invoice should be transmitted automatically except previously approved by Walmart Accounting to transmit paper invoices. Take note that Walmart Accounting maintains the privilege to decline or hold up the settlement of an invoice due to difference.

**EDI Production **

As soon as you have efficiently complied with all EDI invoicing prerequisite, which consists of three invoices transmitted without mistake, your business will be transferred into production. All of your [Walmart EDI](https://www.kontorara.com/knowing-the-fundamental-principles-of-walmart-edi/) documents - invoices, purchase orders, 864’s and many others - in the Vendor Self-Testing Portal will as well be transferred to Complete status. All EDI data henceforth must be transmitted through AS2. As soon as in production, you must proceed to keep a strong internet connection and at all times confirm purchase orders not more than twenty-four hours. Bear in mind, all Invoices, all sections, all divisions (for instance Sam’s, Supercenters and Distribution Centers) for your supplier number must be transmitted automatically.