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


**From** yoma_subscriptions/views/subscriptions_template_view.xml line 4 to line 19

1. User input recurring_interval = 1 and select recurring_rule_type = monthly
* yfl_lease_type is available to be selected by the user

2. If user input recurring_interval > 1 and select recurring_rule_type = monthly
* yfl_lease_type is selected as None and not available user to select (Read-only) 

3. If the user set recurring_interval is not 1 and selects recurring_ryle_type is not monthly
* yfl_lease_type is selected as None and not available user to select (Read-only)

**From** yoma_subscriptions/models/sale_subscriptions_template.py line 11 to line 23:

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