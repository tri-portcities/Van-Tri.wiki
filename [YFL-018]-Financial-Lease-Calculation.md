[YFL-018] - Financial Lease Calculation

- **Application**: yoma_subscriptions

**5. Use cases**
**5.1 Use Case 01: Configure Subscription Templates**

+++++++++++++++++++++++++++++++++++++++++++++++++++

**Models:** sale.subscription.template


<a style="font-weight:normal;" id="docs-internal-guid-99bb93f1-7fff-12cf-5ddb-572f2576fc4f">
<div dir="ltr" style="margin-left:0pt;" align="left">

**Description** | Configure Subscription Templates
-- | --
**Preconditions** | N/A
**Trigger** | Create / Edit Subscription Template
**Customisation** |  
**Traceability** | Yes

</div></a>




1. User input recurring_interval = 1 and select recurring_rule_type = monthly
* yfl_lease_type is available to be selected by the user

2. If user input recurring_interval > 1 and select recurring_rule_type = monthly
* yfl_lease_type is selected as None and not available user to select (Read-only) 

3. If the user set recurring_interval is not 1 and selects recurring_ryle_type is not monthly
* yfl_lease_type is selected as None and not available user to select (Read-only)



4. Default Rates will be available when yfl_lease_type = financial or operational
* If yfl_lease_type = None → then Default Rates = 0% and it’s Read-only

5. The user click Save the Sale Subscription, before saving the record
* Checking recurring_interval and recurring_rule_type if:
> * recurring_interval = 1 
> * recurring_rule_type = monthly
> * Save the Record

* Checking recurring_interval and recurring_rule_type if:
> * recurring_interval is not 1
> * recurring_rule_type is not monthly
> * Change the yfl_lease_type to None
> * Return the yfl_default_rates to 0
> * Save the Record

**yoma_subscriptions/views/subscriptions_template_view.xml** line 4 to line 19
handle points 1, 2, 3 

**yoma_subscriptions/models/sale_subscriptions_template.py** line 11 to line 23
handle points 4, 5

<b style="font-weight:normal;" id="docs-internal-guid-e71d0be9-7fff-9505-b9b9-6bebc6ba3b9f"><h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">5.2 Use Case 02: Select Product within Sales Order Line</span></h2><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Description | Enable to input the information when select the product with Subscription Template that is Financial Lease in Lease TypeOdoo will pop up the a pop up window for user to input information for Financial Lease and calculate details for the financial leaseAfter that Odoo will input the unit price to the sales order line after confirming Financial Lease Information.
-- | --
Preconditions | Product withType = Service Subscription Template is set Subscription Template select with Lease Type = Financial
Trigger | Create Sales Order
Customisation | N/A
Traceability | Yes

</div><br /><h3 dir="ltr" style="line-height:1.3800000000000001;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:12pt;font-family:Raleway,sans-serif;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Sequence</span></h3><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Adding Product within the Sales Order Line</span></p></li><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sale.order.line.yfl_financial_type</span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> will be inherited from </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sales.order.line.product_id.subscription_template_id.yfl_lease_type</span></p></li><li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sale.order.line.price_unit</span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> will be&nbsp;</span></p></li><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">read only if yfl_financial_type = financial or operation</span></p></li><li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">editable as Odoo base if yfl_financial_type = none</span></p></li></ol><li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Create a button within </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sale.order.line</span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p></li><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Available to click when </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">yfl_financial_type</span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> = </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">financial </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">or </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">operation</span></p></li><li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3"><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">When </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">yfl_financial_type</span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> = none → button is </span><span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">invisible</span></p></li></ol></ol></ol></b>