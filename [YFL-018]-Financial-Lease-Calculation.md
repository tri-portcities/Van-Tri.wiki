[YFL-018] - Financial Lease Calculation

- **Application**: yoma_subscriptions
<br/>

***

<br/>
<b>USE CASE 01: Configure Subscription Templates</b>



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




1. User input **recurring_interval** = 1 and select **recurring_rule_type** = _monthly_
* **yfl_lease_type** is available to be selected by the user

2. If user input recurring_interval > 1 and select **recurring_rule_type** = _monthly_
* **yfl_lease_type** is selected as None and not available user to select (Read-only) 

3. If the user set recurring_interval is not 1 and selects **recurring_ryle_type** is not monthly
* **yfl_lease_type** is selected as None and not available user to select (Read-only)

4. Default Rates will be available when **yfl_lease_type** = financial or operational
* If **yfl_lease_type** = None → then Default Rates = 0% and it’s Read-only

5. The user click **Save** the Sale Subscription, before saving the record
* Checking recurring_interval and recurring_rule_type if:
> * **recurring_interval** = 1 
> * **recurring_rule_type** = _monthly_
> * Save the Record

* Checking recurring_interval and recurring_rule_type if:
> * **recurring_interval** is not 1
> * **recurring_rule_type** is not monthly
> * Change the **yfl_lease_type** to None
> * Return the **yfl_default_rates** to 0
> * Save the Record

**CODE: yoma_subscriptions/views/subscriptions_template_view.xml**

```xml
    <record id="sale_subscription_template_inherit_view_form" model="ir.ui.view">
        <field name="name">sale.subscription.template.view.form.inherit</field>
        <field name="model">sale.subscription.template</field>
        <field name="inherit_id" ref="sale_subscription.sale_subscription_template_view_form"/>
        <field name="arch" type="xml">
            <xpath expr="//div[@class='o_row']" position="after">
                    <field name="yfl_lease_type" 
                    widget='radio' 
                    attrs="{'readonly': ['|',
                                            ('recurring_rule_type','!=','monthly'),
                                            '&#38;',('recurring_interval','>',1),('recurring_rule_type','=','monthly')]}" 
                    options="{'horizontal':true}"/>
                <field name="yfl_default_rates" attrs="{'readonly': [('yfl_lease_type','=','none')]}" />
            </xpath>
        </field>
    </record>
```

**CODE: yoma_subscriptions/models/sale_subscriptions_template.py**

```python

    @api.onchange('recurring_interval', 'recurring_rule_type')
    def _onchange_lease_type(self):
        for record in self:
            if not (record.recurring_interval == 1 and record.recurring_rule_type == 'monthly'):
                record.yfl_lease_type = 'none'

    @api.onchange('yfl_lease_type')
    def _onchange_default_rate(self):
        for record in self:
            if record.yfl_lease_type == 'none':
                record.yfl_default_rates = 0


```
<br/>
<br/>

***

<br/>
<b style="font-weight:normal;" id="docs-internal-guid-e71d0be9-7fff-9505-b9b9-6bebc6ba3b9f">
<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;">
<span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
<b>Use Case 02: Select Product within Sales Order Line</b>
</span>
</h2>
</b>
<br />
<b>Models</b>: sale.order.line
<div dir="ltr" style="margin-left:0pt;" align="left">

Description | Enable to input the information when select the product with Subscription Template that is Financial Lease in Lease TypeOdoo will pop up the a pop up window for user to input information for Financial Lease and calculate details for the financial leaseAfter that Odoo will input the unit price to the sales order line after confirming Financial Lease Information.
-- | --
Preconditions | Product withType = Service Subscription Template is set Subscription Template select with Lease Type = Financial
Trigger | Create Sales Order
Customisation | N/A
Traceability | Yes

</div>
<br />

<ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Adding Product within the Sales Order Line
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    The <b>sale.order.line.yfl_financial_type</b> will be inherited from <b>sales.order.line.product_id.subscription_template_id.yfl_lease_type</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>sale.order.line.price_unit</b> will be
                </span>
            </p>
        </li>
        <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        read only if yfl_financial_type = financial or operation
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        editable as Odoo base if yfl_financial_type = none
                    </span>
                </p>
            </li>
        </ol>
    </ol>
<ol>

<b>CODE</b>: yoma_subscriptions/views/sale_order_line.xml
```xml
            <xpath expr="//page[@name='order_lines']//tree//field[@name='price_unit']" position="attributes">
                <attribute name="attrs">{'readonly': [('yfl_financial_type','!=','none')]}</attribute>
            </xpath>
```
</ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span
                    style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Create a button within <b>sale.order.line</b>
                </span>
            </p>
        </li>
        <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Available to click when <b>yfl_financial_type</b> = financial or operation
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        When <b>yfl_financial_type</b> = none → button is invisible
                    </span>
                </p>
            </li>
        </ol>
<ol>

<b>CODE</b>: yoma_subscriptions/views/sale_order_line.xml

```xml
            <xpath expr="//page[@name='order_lines']//tree//field[@name='name']" position="after">
                <field name='yfl_financial_lease_id' invisible='1'/>
                <field name="yfl_financial_type" invisible='1'/>
                <field name="opportunity_sale_id" invisible='1' />
                <field name='vehicle_id' readonly='1' force_save='1'/>
                <field name='vehicle_model_id' attrs="{'readonly': [('state','!=','draft')]}"/>
                <button string="Configure" 
                name="configure_button" 
                type="object" class="oe_highlight" 
                attrs="{'invisible':[('yfl_financial_type','not in',['financial','operation'])]}"/>
            </xpath>
```

</ol>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User select vehicle within sale.order.line.vehicle_id
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When user click on <b>Configure</b> button → a popup formview will appear for user to inputting value
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Create new <b>yfl_financial_lease.id</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease.order_line_id</b> = <b>sale.order.line.id</b> when click on the <b>Configure</b> button
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease.vehicle_id</b> = <b>sales.order.line.id.vehicle_id</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get the <b>sale.order.line.order_id.partner_id</b> → input the <b>partner_id</b> into <b>yfl_financial_lease.partner_id</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_financial_lease.state = draft
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    User will input the information as per figure below
                </span>
            </p>
        </li>
    </ol>
<ol>

<b>CODE</b>: yoma_subscriptions/views/yfl_financial_lease_view.xml
```xml
<record id="yfl_financial_lease_view_form" model="ir.ui.view">
        <field name="name">yfl.financial.lease.view.form</field>
        <field name="model">yfl.financial.lease</field>
        <field name="arch" type="xml">
            <form attrs="{'readonly': [('has_invoice', '=', True)]}">
            <header>
                <field name="state" widget="statusbar" statusbar_visible="draft,running,close,cancelled"/>
            </header>
                <sheet>
                    <div class="oe_title">
                        <h1>
                            <field name="name" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                        </h1>
                    </div>
                    <group>
                        <group>
                            <field name="calculate_check" invisible='1' force_save='1'/>
                            <field name="has_invoice" invisible='1'/>
                            <field name="start_date" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="end_date" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="currency_id" readonly='1' force_save='1'/>
                        </group>
                        <group>
                            <field name="partner_id" readonly='1'/>
                            <field name="vehicle_id" 
                                domain="[('model_id','=',vehicle_model_id)]" 
                                options="{'no_create': True, 'no_create_edit': True}" 
                                attrs="{'readonly': [('state','!=','draft')]}"/>
                            <field name='vehicle_model_id' readonly='1'/>
                            <field name='salesman_id' readonly='1' force_save="1"/>
                        </group>
                        <group>
                            <field name="rates" widget='percentage' attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="tenor" attrs="{'readonly': [('has_invoice', '=', True)]}"/> 
                            <field name="asset_cost" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="assessed_per_annum" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="gps_cost" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="admin_fee" widget='percentage' attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="down_payment" widget='percentage' attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="residual_value" widget='percentage' attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                            <field name="remark" attrs="{'readonly': [('has_invoice', '=', True)]}"/>
                        </group>
                        <group name='payment_amount'>
                            <field name="down_payment_amount" readonly='1'/> 
                            <field name="fl_value" readonly='1'/> 
                            <field name="residual_value_amount" readonly='1'/>
                            <field name="monthly_payment" readonly='1'/>
                            <field name="admin_fee_amount" readonly='1'/>
                            <field name="total_monthly_payment" readonly='1'/>
                        </group>
                        <group name="total">
                            <field name="total_repayment" readonly='1'/>
                            <field name="total_interest" readonly='1'/>
                            <field name="total_principal" readonly='1'/>
                            <field name="total_admin_fee" readonly='1'/>
                            <field name="total_amount_paid" readonly='1'/>
                        </group>
                        <group>
                            <button string="Calculate" name="button_calculate" type="object" class="btn-primary" attrs="{'invisible': [('has_invoice', '=', True)]}"/>
                        </group>
                    </group>
                    <notebook>
                        <page name="lines" string="Details">
                            <field name="financial_lease_line_ids" attrs="{'readonly': [('has_invoice', '=', True)]}">
                                <tree delete="false" create="false">
                                    <field name='invoice_id' invisible='1'/>
                                    <field name="sequence" invisible='1'/>
                                    <field name="month" />
                                    <field name="monthly_repayment"/>
                                    <field name="interest" />
                                    <field name="principal" />
                                    <field name="loan_balance" />
                                    <field name="admin_fee"/>
                                </tree>
                            </field>
                        </page>
                        <page name='early_termination' string='Early Termination'>
                            <group>
                                <field name="early_termination"/>
                                <field name='early_termination_id'/>
                            </group>
                        </page>
                    </notebook>
                </sheet>
                <footer invisible="not context.get('show_button')">
                    <button name="save_button" string="Save" type="object" class="btn-primary"/>
                    <button string="Cancel" class="btn-secondary" special="cancel" data-hotkey="z" invisible="not context.get('have_fl_ol')"/>
                    <button string='Cancel' name='cancel_button' type='object' class='btn-secondary' invisible="context.get('have_fl_ol')"/>
                </footer>
            </form>
        </field>
    </record>
```

</ol>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                After inputting the numbers and press <b>Calculate</b> button → the Calculation will follow the [5.3 Use Case 03: Calculation function for Financial Lease]
            </span>
        </p>
    </li>
<ol>

<b>CODE</b>: yoma_subscriptions/models/yfl_financial_lease.py

```python
def button_calculate(self):
        self.ensure_one()
        # Calculate Financial Lease
        if self.tenor and self.rates:
            self.compute_financial_lease()
            self.compute_financeal_lease_line()
        else:
            raise ValidationError('Tenor and Interest Rates must be different from 0')
        # end calculate
        self.calculate_check = True
        return {
            'view_mode': 'form',
            'res_model': self._name,
            'res_id': self.id,
            'type': 'ir.actions.act_window',
            'target': 'new',
            'context': {
                'show_button': True
            }
        }

```

</ol>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User click on <b>Cancel</b> button
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    The <b>yfl_financial_lease.id</b> will be deleted
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User click on <b>Save</b> button
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Check if the <b>yfl_financial_lease.monthly_payment</b> has been computed or not → Raise Notification Wizard: “You will need to calculate the Financial Lease Information before saving”
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease.id</b> will be saved and <b>yfl_financial_lease.id.state</b> = draft
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease.id.monthly_payement</b> will be copied into <b>sale.order.line.price_unit</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If user click on <b>Configure</b> again and repeat step#3
                </span>
            </p>
        </li>
        <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If the user doesn’t follow #4 and click <b>Save</b> → Raise Notification Wizard: <b>“You will need to calculate the Financial Lease Information before saving”</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If the user follows step #4 → update the <b>sales.order.line.price_unit</b> 
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Update the sale.order.line.yfl_financial_lease_id with the record created
                </span>
            </p>
        </li>
    </ol>
<ol>

<b>CODE</b>: yoma_subscriptions/models/yfl_financial_lease.py

```python
def save_button(self):
        self.ensure_one()
        if not self.calculate_check:
            raise ValidationError('You will need to calculate the Financial Lease Information before saving')
        else:
            final_price = self.monthly_payment + self.admin_fee_amount
            self.order_line_id.opportunity_sale_id.write({
                'balance': 100 - (self.down_payment*100),
                'sale_order_id': self.order_line_id.order_id.id
            })
            self.order_line_id.write({
                'price_unit': final_price,
                'yfl_financial_lease_id': self.id,
                'vehicle_id': self.vehicle_id.id,
            })
```

</ol>
    <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User click on <b>Save</b> the Sales Order for Quotation or click on <b>Submit for Approval</b>
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-roman;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="3">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If the Sales Order is saved but there’s no price_unit for any Sales Order line → raise the notification as per base Odoo
                </span>
            </p>
        </li>
    </ol>
</ol>

***

<h2><b>Use Case 03: Select Product within Sales Order Line</b></h2>
<br />
<b>Models</b>: yoma_subscriptions/models/yfl_financial_lease.py
<div dir="ltr" style="margin-left:0pt" align="left">

Description | Calculation for Financial Lease and Financial Lease Line
-- | --
Trigger | Click on <b>Calculate</b> button
Traceability | Yes

</div>

<ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Compute the following fields as
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Calculate <b>monthly_rate</b> = (1 + (<b>self.rates</b> / 12)) ** <b>self.tenor</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>monthly_payment</b> = ((<b>fl_value</b> x <b>result of a</b> - <b>residual_value_amount</b>) x (<b>rates</b> /12)) / (<b>result of a</b> - 1)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>down_payment_amount</b> = <b>asset_cost</b> x <b>down_payment</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>fl_value</b> = <b>asset_cost</b> + <b>gps</b> - <b>down_payment_amount</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>residual_value_amount</b> = <b>residual_value</b> x <b>fl_value</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>admin_fee_amount</b> = <b>monthly_payment</b> x <b>admin_fee</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_monthly_payment</b> = <b>monthly_payment</b> + <b>admin_fee_amount</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_repayment</b> = <b>monthly_payment</b> x <b>tenor</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_interest</b> = <b>total_repayment</b> - (<b>fl_value</b> - <b>residual_value_amount</b>)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_principal</b> = <b>total_repayment</b> - <b>total_interest</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_admin_fee</b> = <b>admin_fee_amount</b> x <b>tenor</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>total_amount_paid</b> = <b>total_repayment</b> + <b>total_admin_fee</b>
                </span>
            </p>
        </li>
    </ol>
<ol>
<br/>

<b>CODE:</b>

```python
def compute_financial_lease(self):
        self.down_payment_amount = self.asset_cost * self.down_payment
        self.fl_value = self.asset_cost + self.gps_cost - self.down_payment_amount
        self.residual_value_amount = self.residual_value * self.fl_value
        _monthly_rate = (1 + (self.rates / 12)) ** self.tenor
        self.monthly_payment = ((self.fl_value * _monthly_rate - self.residual_value_amount) * (self.rates / 12)) / (_monthly_rate - 1)
        self.admin_fee_amount = self.monthly_payment * self.admin_fee
        self.total_monthly_payment = self.monthly_payment + self.admin_fee_amount
        self.total_repayment = self.monthly_payment * self.tenor
        self.total_admin_fee = self.admin_fee_amount * self.tenor
        self.total_amount_paid = self.total_repayment + self.total_admin_fee
        self.total_interest = self.total_repayment - (self.fl_value - self.residual_value_amount)
        self.total_principal = self.total_repayment - self.total_interest
```

</ol>
    <li dir="ltr" style="list-style-type:decimal;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Compute for the <b>yfl_financial_lease_line</b>
            </span>
        </p>
    </li>
        <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Line #1, <b>yfl_financial_lease_line.sequence</b> = 0, <b>yfl_financial_lease_line.month</b> = 1
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <div>Get End Date the month of yfl_financial_lease.start_date → get the day of this date</div>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <div>Get the day of yfl_financial_lease.start_date</div>
                    </span>
                </p>
            </li>
            <ol>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            <div>If day of yfl_financial_lease_start_date = 1 → then following point iic</div>
                        </span>
                    </p>
                </li>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            <div>If day of yfl_financial_lease_start_date > 1 → following next step</div>
                        </span>
                    </p>
                </li>
            </ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Compute  (( <b>result in point a</b> ) - (<b>result in point b</b> ) + 1) / (total day of month of <b>yfl_financial_lease.start_date</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Compute <b>yfl_financial_lease_line.monthly_repayment</b> = <b>yfl_financial_lease.monthly_payment</b> x <b>result of c</b> computation
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>yfl_finanacilal_lease_line.interest</b> = <b>yfl_financial_lease.fl_value</b> x (<b>yfl_finacial_lease.rates</b> / 12) x <b>result of c</b> computation
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>yfl_financial_lease_line.principal</b> = <b>yfl.financial_lease_line.monthly_repayment</b> - <b>yfl.financial_lease_line.interest</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>yfl_financial_lease_line.loan_balance</b> = <b>yfl_finacial_lease.fl_value</b> - <b>yfl_financial_lease_line.principal</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Compute <b>yfl_financial_lease.admin_fee</b> x <b>result of d</b>
                    </span>
                </p>
            </li>
        </ol>
<ol>
<b>CODE:</b>

```python
def compute_financeal_lease_line(self):
        end_date_of_month = calendar.monthrange(self.start_date.year, self.start_date.month)[1]
        start_date = self.start_date.day
        monthrange_start_date = calendar.monthrange(self.start_date.year, self.start_date.month)[1]
        compute_date = ((end_date_of_month - start_date + 1) /  monthrange_start_date)
        if start_date == 1:
            tenor = self.tenor
        else:
            tenor = self.tenor + 1
        datas = [(5, 0, 0)]
        for sequence in range(0, tenor):
            if sequence == 0:
                data = self.compute_financial_lease_line_first_sequence(sequence, start_date, compute_date)
                previous_line_month_loan_balance = data['loan_balance']
                first_monthly_repayment = data['monthly_repayment']
                datas.append((0, 0, data))
            elif 1 <= sequence < tenor - 1:
                data = self.compute_financial_lease_line_sequence(sequence, previous_line_month_loan_balance)
                previous_line_month_loan_balance = data['loan_balance']
                datas.append((0, 0, data))
            else:
                data = self.compute_financial_lease_line_last_sequence(sequence, start_date, previous_line_month_loan_balance, first_monthly_repayment)
                datas.append((0, 0, data))
        self.write({'financial_lease_line_ids': datas})

def compute_financial_lease_line_first_sequence(self, sequence, start_date, compute_date):
        if start_date > 1:
            monthrange_start_date = calendar.monthrange(self.start_date.year, self.start_date.month)[1]
            monthly_repayment = ((monthrange_start_date - start_date +1) / monthrange_start_date) * self.monthly_payment
            interest = self.fl_value * (self.rates / 12) * compute_date
        elif start_date == 1:
            monthly_repayment = self.monthly_payment
            interest = self.fl_value * (self.rates / 12)
        principal = monthly_repayment - interest
        loan_balance = self.fl_value - principal
        admin_fee = self.admin_fee * monthly_repayment
        data = {'sequence': sequence,
                'month': sequence + 1,
                'monthly_repayment': monthly_repayment,
                'interest': interest,
                'principal': principal,
                'loan_balance': loan_balance,
                'admin_fee': admin_fee}
        return data
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                From line #2 → Line sequence. <b>yfl_financial_lease.tenor</b> - 1 
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.sequence</b> automatically added on next line compute
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.month</b> = previous line month + 1
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.monthly_repayment</b> = <b>yfl_financial_lease.monthly_payment</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.interest</b> = <b>yfl_financial_lease_line.loan_balance</b> of the <b>yfl_financial_lease_line.id with sequence</b> - 1 x (<b>yfl_financial_lease.rates</b>/12)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.principal</b> = <b>yfl_financial_lease_line.monthly_repayment</b> - <b>yfl_financial_lease_line.interest</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.loan_balance</b> = <b>yfl_finacial_lease_line.loan_balance</b> (of the previous sequence)  - <b>yfl_financial_lease_line.principal</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.admin_fee</b> = <b>yfl_financial_lease.admin_fee_amount</b>
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE:</b>

```python
def compute_financial_lease_line_sequence(self, sequence, previous_line_month_loan_balance):
        monthly_repayment = self.monthly_payment
        interest = previous_line_month_loan_balance * (self.rates / 12)
        principal = monthly_repayment - interest
        loan_balance = previous_line_month_loan_balance - principal
        admin_fee = self.admin_fee_amount
        data = {'sequence': sequence,
                'month': sequence + 1,
                'monthly_repayment': monthly_repayment,
                'interest': interest,
                'principal': principal,
                'loan_balance': loan_balance,
                'admin_fee': admin_fee}
        return data
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Final Line (only calculate if <b>date of yfl_financial_lease.start_date</b> > 1 ) → <b>yfl_financial_lease_line.sequence</b> = <b>yfl_financial_lease.tenor</b> - 1 , <b>month</b> = <b>yfl_financial_lease.tenor</b>
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get Date of <b>yfl_financial_lease.start_date</b> → get the day of this date
                </span>
            </p>
        </li>
        <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If day of <b>yfl_financial_lease_start_date</b> = 1 → the calculation for last line will same as ii
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If day of <b>yfl_financial_lease_start_date</b> > 1 → following next step
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute  (result in <b>point a</b>  x <b>yfl_financial_lease_start_date</b> / <b>monthrange</b> of <b>yfl_financial_lease_start_date</b>)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Compute <b>yfl_financial_lease_line.monthly_repayment</b> = <b>yfl_financial_lease.monthly_payment</b> - <b>yfl_financial_lease_line.monthly_repayment</b> of the <b>yfl_financial_lease.id</b> with <b>sequence</b> = 0 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.interest</b> = <b>yfl_financial_lease_line.loan_balance</b> of the <b>yfl_financial_lease_line.id</b> with <b>sequence - 1 x (<b>yfl_financial_lease.rates</b> x <b>result of b</b>)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.principal</b> = <b>yfl.financial_lease_line.monthly_repayment</b> - <b>yfl.financial_lease_line.interest</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.loan_balance</b> = <b>yfl_finacial_lease_line.loan_balance</b> (of the <b>previous sequence</b>)  - <b>yfl_financial_lease_line.principal</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_line.admin_fee</b> Compute <b>yfl_financial_lease_line.monthly_repayment</b> x <b>yfl_financial_lease.admin_fee</b>
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE:</b>

```python
def compute_financial_lease_line_last_sequence(self, sequence, start_date, previous_line_month_loan_balance, first_monthly_repayment):
        date_compute = (start_date * 12) / 365
        monthrange_start_date = calendar.monthrange(self.start_date.year, self.start_date.month)[1]
        if start_date == 1:
            data = self.compute_financial_lease_line_sequence(sequence, previous_line_month_loan_balance)
        elif start_date > 1:
            monthly_repayment = self.monthly_payment - first_monthly_repayment
            interest = previous_line_month_loan_balance * (self.rates * start_date/monthrange_start_date) * date_compute
            principal = monthly_repayment - interest
            loan_balance = previous_line_month_loan_balance - principal
            admin_fee = monthly_repayment * self.admin_fee
            data = {'sequence': sequence,
                    'month': sequence + 1,
                    'monthly_repayment': monthly_repayment,
                    'interest': interest,
                    'principal': principal,
                    'loan_balance': loan_balance,
                    'admin_fee': admin_fee}
        return data
```
</ol>
</ol>
</ol>

***


<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;">
    <b>Use Case 04: Confirm Sales Order</b>
</h2>
<br />
<div dir="ltr" style="margin-left:0pt;" align="left">
<b>Models</b>: yoma_subscriptions/models/sale_order_line.py

<b>Description</b> | <b>When confirming the Sales Order after Use Case 5.2 → Base Odoo will generate Subscription and there must be a link from Subscription with Financial Lease model</b>
-- | --
Preconditions | Use Case 5.2
Trigger | Confirm the Sales Order
Customisation |  
Traceability |  


</div>
<br />

<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                <b>subscription_id</b> will be generated as per current workflow
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                <b>sale.subscription.line.lease_type</b> will be inserted related to <b>product_id.sale.subscription.template.id.lease_type</b>
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Update the following within the <b>sale.subscription.line.id</b> generated along with base Odoo function
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    <b>yfl_financial_lease_id</b> = <b>sale.order.line.id.yfl_financial_lease_id</b> within Use Case 5.2
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                <b>sale.subscription.start_date</b> & <b>sale.subscription.end_date</b> will be input by user
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User can click on the <b>sale.subscription.line.yfl_financial_lease_id</b> to view the model calculation within <b>Use Case 03: Calculation function for Financial Lease</b>
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Invoice Generate for <b>sale.subscription.id</b> as per base Odoo
            </span>
        </p>
    </li>
    <ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;">
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Invoice generating by click on <b>Create Invoice</b> button
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    invoice generating as Draft with sale.subscription.template.id.payment_mode = draft
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Invoice generating as Post with sale.subscription.template.id.payment_mode = Post or Send after successful payment
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    When generating invoice, we need additional flow as per next step
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Logic for generating account.move.id
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Check if <b>sale.subscription.line.yfl_lease_type</b> is not financial then following base Odoo invoice generating
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        If the <b>sale.subscription.line.yfl_lease_type</b> = financial then continue on next step
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Check <b>sale.subscription.line.id.yfl_financial_id</b> → get all the <b>yfl_financial_line.id (with yfl_financial_line.invoice_no</b> is null) of the smallest <b>yfl_financial_line.sequence</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get the value of <b>yfl_financial_line.id.monthly_repayment</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get the value of <b>yfl_financial_line.id.admin_fee</b>
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If there’s more than 1 <b>sale.subscription.line.id</b> → do the same for every line 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Generate <b>account.move.id</b> with:
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>account.move.line.price_unit</b> = <b>result of point iii</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Add another <b>account.move.line.id</b> with:
                    </span>
                </p>
            </li>
            <ol>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            <b>account.move.line.product_id</b> = <b>res.config.settings.admin_fee.product_id</b>
                        </span>
                    </p>
                </li>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            <b>account.move.line.name</b> = join text of “Admin fee ” + <b>res.config.settings.admin_fee.product_id.name</b>
                        </span>
                    </p>
                </li>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            <b>account.move.line.price_unit</b> = <b>result of iv</b>
                        </span>
                    </p>
                </li>
                <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                    <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                        <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                            Other field following base Odoo 
                        </span>
                    </p>
                </li>
            </ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Insert the <b>account.move.id</b> into the <b>yfl_financial_line.id</b> get within point i (if we have multiple <b>sale.subscription.line.id</b> we do the same from <b>i → iv</b> )
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Repeat the same until the end the last Invoice for <b>sale.subscription.id.end_date</b>
                </span>
            </p>
        </li>
    </ol>
</ol>

<b>CODE:</b>

```python

    def _prepare_invoice_line(self, line, fiscal_position, date_start=False, date_stop=False):
        res = super(SaleSubscription, self)._prepare_invoice_line(
            line, fiscal_position, date_start, date_stop)
        if not (line.yfl_lease_type != 'none' and line.price_unit == 0):
            if line.yfl_lease_type == 'financial' and line.financial_lease_id:
                financial_line_id = self.env['yfl.financial.lease.line'].search([
                    ('financial_lease_id', '=', line.financial_lease_id.id),
                    ('invoice_id', '=', False)], limit=1)
                if financial_line_id:
                    monthly_payment = financial_line_id.monthly_repayment + financial_line_id.admin_fee
                    res.update({
                        'price_unit': monthly_payment,
                    })
            elif line.yfl_lease_type == 'operation' and line.yfl_ol_id:
                res.update({
                    'partner_id': self.ol_termination_id.partner_id.id,
                    'journal_id': self.ol_termination_id.subscription_id.template_id.journal_id.id,
                })
        return res

    def _prepare_invoice_lines(self, fiscal_position):
        self.ensure_one()
        revenue_date_start = self.recurring_next_date
        revenue_date_stop = revenue_date_start + \
            relativedelta(**{PERIODS[self.recurring_rule_type]
                          : self.recurring_interval}) - relativedelta(days=1)
        recurring_invoice_line_ids = self.recurring_invoice_line_ids.filtered(
            lambda l: not float_is_zero(
                l.quantity, precision_rounding=l.product_id.uom_id.rounding)
        )
        if self.lease_type != 'none':
            recurring_invoice_line_ids = recurring_invoice_line_ids.filtered(
                lambda l: (not (l.yfl_lease_type !=
                           'none' and l.price_unit == 0))
                and ((l.financial_lease_id.state == 'running') or (l.yfl_ol_id.state == 'running'))
            )
        res = [(0, 0, self._prepare_invoice_line(line, fiscal_position, revenue_date_start, revenue_date_stop)) for line in recurring_invoice_line_ids]
        return res

    def _recurring_create_invoice(self, automatic=False, batch_size=20):
        recurring_next_date = self.recurring_next_date.replace(day=1) #get recurring_next_date before create invoice
        end_date_of_month = monthrange(recurring_next_date.year, recurring_next_date.month)[1]
        res = super(SaleSubscription, self)._recurring_create_invoice(
            automatic, batch_size)
        if res:
            business_type = 'out_invoice'
            if self.lease_type == 'financial':
                business_type = 'out_lease'
            elif self.lease_type == 'operation':
                business_type = 'easy_car_share_invoice'
            res.write({
                'move_type': 'out_invoice',
                'invoice_date': date.today(),
                'business_type': business_type,
                'inv_start_date': recurring_next_date,
                'inv_end_date': recurring_next_date.replace(day=end_date_of_month)
            })
            for subscription_line in self.recurring_invoice_line_ids:
                if subscription_line.yfl_lease_type == 'financial' and not subscription_line.early_termination:
                    financial_lease_line_no_invoice = subscription_line.financial_lease_id.financial_lease_line_ids.filtered(
                        lambda l: not l.invoice_id)
                    if financial_lease_line_no_invoice:
                        financial_lease_line_smallest_sequence = financial_lease_line_no_invoice[
                            0]
                        financial_lease_line_smallest_sequence.write(
                            {'invoice_id': res.id})
                        if len(financial_lease_line_no_invoice) == 1:
                            subscription_line.financial_lease_id.write(
                                {'state': 'close'})
                if not self.date:
                    raise ValidationError(
                        'You must input End Date before create Invoice')
                if self.recurring_next_date >= self.date:
                    subscription_line.yfl_ol_id.write({'state': 'close'})
                    subscription_line.financial_lease_id.write(
                        {'state': 'close'})
        return res
```

***


<h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:18pt;margin-bottom:6pt;">
<span style="font-size:16pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
<b>Use Case 05: Early Termination for Financial Lease</b>
</span>
</h2>
<br />
<b>CODE:</b> yoma_subscriptions/models/yfl_early_termination.py

<b>Description</b> | <b>Early Termination function for Financial Lease</b>
-- | --
Preconditions | Subscription is running, generate several invoices over periods
Trigger | N/A
Customisation |  
Traceability | Trace on Early Termination date and details record within Log Note

<br />

<ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User clicks on the Early Termination button on sale.subscription form view
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                A new yfl_early_termination.id will be created
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Get the sale.subscription.id when user clicks on the button → Insert into yfl_early_termination.sub_id
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Select vehicle_id with domain from sale.subscription.line.id of the sale.subscription.id that has sales.subscription.line.yfl_lease_type = financial or operation
            </span>
        </p>
    </li>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Copy the value of sales.subscription.line.yfl_lease_type to yfl_early_termination.lease_type
            </span>
        </p>
    </li>

<ol>
<b>CODE:</b> yoma_subscriptions/models/sale_subscription.py

```python
    def early_termination_financial_action(self):
        self.ensure_one()
        subscription_lines = self.env['sale.subscription.line'].search(
            [('yfl_lease_type', 'in', ('financial', 'operation')), ('analytic_account_id', '=', self.id)])
        action = {
            'name': 'Early Termination',
            'view_mode': 'form',
            'res_model': 'yfl.early.termination',
            'view_id': self.env.ref('yoma_subscriptions.yfl_early_termination_view_form').id,
            'type': 'ir.actions.act_window',
            'context': {
                'show_button': True,
                'default_sub_id': self.id,
                'default_vehicle_id': subscription_lines.mapped('vehicle_id').ids,
            },
            'target': 'new',
        }
        return action
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When user select yfl_early_termination.type
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If yfl_early_termination.type = purchase → yfl_early_termination.disposition_fee is read-only
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    If yfl_early_termination.type = return → yfl_early_termination.disposition_fee is available for input
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Select financial_lease_id with financial_lease_id.vehicle_id = vehicle_id selected on #4
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    currency_id = financial_lease_id.curency_id
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    tenor = financial_lease_id.tenor
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Within the yfl_early_termination_line, compute as per following when user click on Calculate button
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get every yfl_financial_lease_line.id that yfl_financial_lease_line.invoice_no is not set → Insert those ids into yfl_early_termination_line.id 
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.line_sequence & yfl_early_termination_line.line_interest & yfl_early_termination_line.current_month will be populated as per financial_lease_line_id
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Sort every on yfl_early_termination_line.line_sequence as ascending
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.interest = accumulated sum of all of yfl_early_termination_line.line_interest of current line until the last line 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Example: if we have 5 lines
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        1st line interest = sum of line_interest of all 5 line
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        2nd line interest = sum of line_interest of 4 lines (except 1st line)
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Continue until the last one
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.principal = yfl_early_termination_line.financial_lease_line_id.loan_balance + yfl_early_termination_line.financial_lease_line_id.principal + yfl_early_termination_line.financial_lease_line_id.principal of every financial_lease_line_id with sequence > current line sequence
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.outstanding calculation:
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Get the yfl_early_termination.financial_lease.id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Query all yfl_financial_lease_line.id with the financial_lease.id in i
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Query on all yfl_financial_lease_line.id the invoice_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Get the invoice_id with invoice_id.payment_state = not_paid
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Get the invoice_id.amount_total_signed of the invoice_id from iv
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Sum all the amount_total_signed of v
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        yfl_early_termination_line.outstanding = Result of vi + yfl_early_termination.financial_lease_line_id.monthly_payment
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.late_fee will be input by user
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.buy_out = early_termination_id.processing_fee + ((remaining_month/financial_lease_line_id.finanicial_lease.id.tenor) x early_termination_id.cost_recovery) + principal + outstanding + late_fee
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.early_fee = buy_out - (principal + outstanding + late_fee)
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termination_line.final_price = sum of buy_out + early_fee
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE:</b> yoma_subscriptions/models/yfl_early_termination.py

```python
def button_calculate(self):
        self.ensure_one
        if self.vehicle_id:
            self._calculate()
            self.calculate_check = True
            return {
                'view_mode': 'form',
                'res_model': self._name,
                'res_id': self.id,
                'type': 'ir.actions.act_window',
                'target': 'new',
                'view_id': self.env.ref('yoma_subscriptions.yfl_early_termination_view_form').id,
                'context': {
                    'show_button': True
                }
            }
        else:
            raise ValidationError('You must select Vehicle first')

    def _calculate(self):
        self.ensure_one()
        total_months = len(self.financial_lease_id.financial_lease_line_ids)
        subscription_line = self.env['sale.subscription.line'].search(
            [('analytic_account_id', '=', self.sub_id.id), ('vehicle_id', '=', self.vehicle_id.id)])
        if subscription_line.vehicle_id:
            financial_lease_lines = self.financial_lease_id.financial_lease_line_ids.filtered(
                lambda l: l.financial_lease_id.id == self.financial_lease_id.id and (not l.invoice_id))
            datas = [(5, 0, 0)]
            list_interest = []
            total_aggregate_principal_lease_line = financial_lease_lines.mapped('principal')
            fl_line_has_draft_invoices = financial_lease_lines.filtered(lambda l: l.invoice_id and l.invoice_id.payment_state == 'not_paid')
            amount_total_signed_list = []
            for fl_line_has_draft_invoice in fl_line_has_draft_invoices:
                amount_total_signed_list.append(fl_line_has_draft_invoice.invoice_id.amount_total_signed)
            sum_amount_total_signed = sum(amount_total_signed_list)
            for financial_lease_line in financial_lease_lines:
                remaining_months = total_months - financial_lease_line.month + 1
                recovery_cost_line = (remaining_months/self.tenor) * self.cost_recovery
                line_interest = financial_lease_line.interest
                list_interest.append(line_interest)
                aggregate_principal_lease_line = total_aggregate_principal_lease_line[financial_lease_line.sequence:]
                principal = financial_lease_line.loan_balance + sum(aggregate_principal_lease_line)
                outstanding = financial_lease_line.monthly_repayment + sum_amount_total_signed
                data = {
                    'principal': principal,
                    'outstanding': outstanding,
                    'financial_lease_line_id': financial_lease_line.id,
                    'current_month': financial_lease_line.month,
                    'line_sequence': financial_lease_line.sequence,
                    'line_interest': line_interest,
                    'recovery_cost': recovery_cost_line
                }
                datas.append((0, 0, data))
            self.write({'termination_line_ids': datas})
            # TODO all sequence termination line is 0 -> need fix, data is correct
            for early_termination_line in self.termination_line_ids:
                early_termination_line.update(
                    {'interest': sum(list_interest[early_termination_line.line_sequence:])})
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                Save button clicked and User can view it on Smart Button of yfl_financial_lease form view
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termintation.state = draft
                </span>
            </p>
        </li>
    </ol>
    <ol>
<b>CODE:</b> yoma_subscriptions/models/yfl_early_termination.py

```python
def save_button(self):
        self.ensure_one()
        if not self.vehicle_id:
            raise ValidationError('You must select Vehicle first')
        elif not self.calculate_check:
            raise ValidationError(
                'You will need to calculate the Financial Lease Information before saving')
        else:
            for rec in self:
                rec.sub_id.write({
                    'early_termination_id': rec.id
                })
```

</ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                When user click on Generate Invoice button from the yfl_early_termination form view
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    A wizard will pop up for user with yfl_early_termination model as these field copied from the yfl_early_termination.id 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>processing_fee</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>cost_recovery</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        <b>Disposition_fee</b>
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        These field are enable to be changed
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    A m2m list view for yfl_early_termination_line will be populated from the  yfl_early_termination_line.early_termination_id
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termintation_line.select will be visible for user to choose
                </span>
            </p>
        </li>
    </ol>
    <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
        <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
            <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                User selects the yfl_early_termintation_line.select → Press Confirm button
            </span>
        </p>
    </li>
    <ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Get the yfl_early_termintation_line.financial_lease_id & Get the yfl_early_termination_line.financial_lease_line_id of the line with yfl_early_termintation_line.select = true 
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Within the financial_lease_Id → delete the financial_lease_line_id selected and all of the financial_lease_line_id with sequence > the financial_lease_line_id.sequence selected
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        Example: if the sequence of financial_lease_line_id selected = 20 and there’s other financial_lease_line_id until 36 → delete the financial_lease_line_id with sequence from 20 to 36
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Generate the account.move.id with move_type = in_invoice
                </span>
            </p>
        </li>
        <ol>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.partner = yfl_early_termination.sub_id.partner
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.product_id = yfl_early_termination.financial_lease_id.sub_line_id.product_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.name = join <b>Early Termination</b> & yfl_early_termination.financial_lease_id.name
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.journal_id following base Odoo
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.currency_id = yfl_early_termination.currency_id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.analytic_account_id.id = yfl_early_termination.financial_lease_id.sub_line_id.analytic_acc_id.id
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.quantity = 1
                    </span>
                </p>
            </li>
            <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
                <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                    <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                        account.move.line.price_unit = sum of yfl_early_termination.processing_fee , yfl_early_termination.cost_recovery , yfl_early_termination.disposition_fee, yfl_early_termination_line.
                    </span>
                </p>
            </li>
        </ol>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Update yfl_early_termination.financial_lease_id.early_termination = true
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    yfl_early_termintation.state = done
                </span>
            </p>
        </li>
        <li dir="ltr" style="list-style-type:lower-alpha;font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="2">
            <p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;" role="presentation">
                <span style="font-size:10pt;font-family:Raleway,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">
                    Adding relationship between account.move.id created with sale.subscription.id → user can view it through sale.subscription smart button Invoice
                </span>
            </p>
        </li>
    </ol>
<ol>
<b>CODE</b>: yoma_subscriptions/models/yfl_early_termination.py

```python
def button_generate_invoice(self):
        self.ensure_one()
        if self.calculate_check:
            action = self.env["ir.actions.act_window"]._for_xml_id(
                'yoma_subscriptions.early_termination_wizard_action')
            action.update({
                'context': {
                    'default_id': self.id,
                    'default_state': 'draft'},
                'res_id': self.id
            })
            return action
        else:
            raise ValidationError(
                'You will need to calculate the Financial Lease Information first')

def button_confirm(self):
        self.ensure_one()
        termination_lines = self.termination_line_ids
        select_termination_line = termination_lines.filtered(
            lambda l: l.select)
        financial_lease_id = self.financial_lease_id
        if len(select_termination_line) > 1:
            raise ValidationError('You only can select 1 record')
        if select_termination_line:
            delete_termination_lines = termination_lines.filtered(
                lambda l: not l.select)
            delete_termination_lines.unlink()
            financial_lease_lines = financial_lease_id.financial_lease_line_ids
            select_month_financia_lease_line = financial_lease_lines.filtered(lambda l: l.month == select_termination_line.current_month).month
            delete_fl_lines = financial_lease_lines.filtered(lambda l: l.month >= select_month_financia_lease_line and l.invoice_id != True)
            delete_fl_lines.unlink()
            select_termination_line.select = False
            price_unit = self.processing_fee + self.cost_recovery + \
                self.disposition_fee + select_termination_line.final_price
            move = self.env['account.move'].create({
                'move_type': 'out_invoice',
                'business_type' : 'out_lease',
                'state': 'draft',
                'date': date.today(),
                'invoice_date': date.today(),
                'partner_id': self.sub_id.partner_id.id,
                'currency_id': self.sub_id.currency_id.id,
                'invoice_line_ids': [(0, 0, {
                        'name': 'Early Termination ' + str(financial_lease_id.name),
                        'product_id': financial_lease_id.sub_line_id.product_id.id,
                        'analytic_account_id': financial_lease_id.sub_line_id.analytic_acc_id.id,
                        'quantity': 1.0,
                        'price_unit': price_unit,
                        'analytic_tag_ids': self.sub_id.tag_ids,
                        'subscription_id': self.sub_id.id,
                        }),
                    ]
                })
            financial_lease_id.write({'state': 'terminate',
                                      'early_termination': True})
            financial_lease_id.sub_line_id.write({'early_termination': True})
            if set(self.sub_id.recurring_invoice_line_ids.mapped('early_termination')) == {True}:
                self.sub_id.set_close()
            self.write({
                'early_termination': True,
                'state': 'done'
            })
            return move
        else:
            raise ValidationError(
                'You must select Termination line before press Confirm')
```

</ol>
</ol>

